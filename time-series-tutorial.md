# Row-per-Point vs. Array-per-Series: A Hands-On Guide to Storing Time-Series Data in Postgres

*Build both schemas yourself, load real data into each, and benchmark them head-to-head. Everything runs locally in Docker — no cloud account, no setup beyond Docker and a terminal.*

---

> *Disclaimer: The views and opinions expressed in this article are my own and do not necessarily reflect those of my employer. This is a generic engineering tutorial; all examples are synthetic.*

---

## Why this matters

If you store time-series data — metrics, sensor readings, stock ticks, anything that's "a value at a timestamp" — the very first modeling decision you make has an outsized effect on performance, storage, and how painful it is to evolve your schema later.

There are two common ways to store it in a relational database:

1. **Row-per-point** — every single data point is its own row. Intuitive, normalized, textbook.
2. **Array-per-series** — an entire time series is folded into one row using array columns.

This tutorial walks you through building **both** in Postgres, loading identical data into each, and measuring the difference yourself. By the end you'll have hard numbers — row counts, table sizes, query timings, write timings — and a clear intuition for when each design wins.

**Time to complete:** ~30 minutes. **Prerequisites:** Docker installed, and comfort with a terminal and basic SQL.

---

## The scenario

To keep it concrete, we'll model a **smart building full of sensors**. The exact same shape applies to IoT fleets, stock tickers, server metrics — anything that's "readings over time."

- We have a set of **sensors** (devices) in a building.
- Each sensor reports several **reading types**: `TEMPERATURE`, `HUMIDITY`, `CO2`, `POWER`, `LUX` (light level).
- Each reading is recorded every **30 minutes**.
- We collect data from **2026-01-01 → 2027-06-30** (~18 months). At 48 readings/day that's **~26,161 timestamps**.
- We'll use **10 sensors** and **5 reading types**.

In the row-per-point world (where one row holds all 5 reading columns for a timestamp) that's `26,161 × 10 ≈ 261,610 rows`. In the array-per-series world it's **50 rows** (10 sensors × 5 reading types, each reading's whole series in one row). Let's prove out what that difference actually costs.

> **Every number, query result, and timing in this article was produced by running these exact steps against Postgres 16 in Docker.** Your machine will produce slightly different timings, but the same shape of results.

---

## Step 1 — Start Postgres in Docker

You don't need to install Postgres. One command gives you a throwaway instance:

```bash
docker run --name ts-demo \
  -e POSTGRES_PASSWORD=demo \
  -e POSTGRES_DB=tsdemo \
  -p 5432:5432 \
  -d postgres:16
```

What this does:

- `--name ts-demo` — names the container so you can stop/remove it later.
- `-e POSTGRES_PASSWORD=demo` — sets the superuser (`postgres`) password.
- `-e POSTGRES_DB=tsdemo` — creates a database called `tsdemo` on first boot.
- `-p 5432:5432` — maps the container's Postgres port to your machine.
- `-d postgres:16` — runs Postgres 16 in the background.

Give it a few seconds to initialize, then confirm it's healthy:

```bash
docker exec -it ts-demo pg_isready -U postgres
# /var/run/postgresql:5432 - accepting connections
```

Now open a `psql` shell inside the container. **We'll run everything from here** unless noted otherwise:

```bash
docker exec -it ts-demo psql -U postgres -d tsdemo
```

You should see the `tsdemo=#` prompt. Turn on timing so every query reports how long it took — we'll lean on this heavily:

```sql
\timing on
```

> **If you prefer a host-side client**, connect with:
> `psql "postgresql://postgres:demo@localhost:5432/tsdemo"`
> Everything below is identical either way.

---

## Step 2 — Design A: the row-per-point schema

This is the "obvious" design. Every data point is a row. Every reading type is its own column. Run this:

```sql
CREATE TABLE sensor_points (
    id           BIGSERIAL PRIMARY KEY,
    building_id  TEXT        NOT NULL,
    sensor_id    TEXT        NOT NULL,
    reading_time TIMESTAMPTZ NOT NULL,
    temperature  DOUBLE PRECISION,
    humidity     DOUBLE PRECISION,
    co2          DOUBLE PRECISION,
    power        DOUBLE PRECISION,
    lux          DOUBLE PRECISION
);

-- The index you'd realistically need to query a reading over a time range
CREATE INDEX idx_points_lookup
    ON sensor_points (building_id, sensor_id, reading_time);
```

Note the two structural traits, because they're the whole point of this comparison:

1. **One row per timestamp.** A single (building, sensor) generates ~26,161 rows.
2. **One column per reading type.** Tracking a *new* reading type means `ALTER TABLE sensor_points ADD COLUMN ...` — a schema migration in production.

---

## Step 3 — Design B: the array-per-series schema

Here we treat a time series as the single logical object it actually is. One row holds an entire reading's series for one (building, sensor), with the timestamps and values stored as parallel arrays.

```sql
CREATE TABLE sensor_series (
    id           BIGSERIAL PRIMARY KEY,
    building_id  TEXT        NOT NULL,
    sensor_id    TEXT        NOT NULL,
    reading_type TEXT        NOT NULL,   -- 'TEMPERATURE', 'HUMIDITY', ...
    timestamps   BIGINT[]    NOT NULL,   -- epoch-millis, one per reading
    values       DOUBLE PRECISION[] NOT NULL,  -- parallel to timestamps
    location     JSONB,                  -- site/floor/room metadata, optional
    UNIQUE (building_id, sensor_id, reading_type)
);

CREATE INDEX idx_series_lookup
    ON sensor_series (building_id, sensor_id, reading_type);
```

The contract that makes this work: **`timestamps[i]` corresponds to `values[i]`.** The two arrays are always the same length and always in the same order. That positional pairing is the entire trick.

Two structural traits, mirror images of Design A:

1. **One row per series.** A (building, sensor, reading type) is *one* row, regardless of how many timestamps it spans.
2. **Reading type is data, not schema.** A new reading type is a new *row* with a new `reading_type`. No `ALTER TABLE`, ever.

The `location` JSONB column is a bonus: it shows how you attach dimensional metadata (site, floor, room, labels) to a series without extra columns. We'll populate and query it later.

---

## Step 4 — Generate identical data into both tables

We'll use Postgres's `generate_series` to fabricate 18 months of 30-minute readings for 10 sensors × 5 reading types — the *same* logical data in both schemas. No external files, no scripts; it's all SQL.

### 4a — Load the row-per-point table

```sql
INSERT INTO sensor_points
    (building_id, sensor_id, reading_time,
     temperature, humidity, co2, power, lux)
SELECT
    'bldg1',
    'sensor_' || g,
    ts,
    -- deterministic-ish synthetic values so both tables match in spirit
    20 + 5  * sin(extract(epoch FROM ts) / 86400.0),          -- temperature (°C)
    0.45 + 0.10 * sin(extract(epoch FROM ts) / 3600.0),       -- humidity (fraction)
    600 + 200 * cos(extract(epoch FROM ts) / 86400.0),        -- co2 (ppm)
    100 + 40 * cos(extract(epoch FROM ts) / 86400.0),         -- power (watts)
    300 + 250 * sin(extract(epoch FROM ts) / 7200.0)          -- lux (light)
FROM
    generate_series(1, 10) AS g,
    generate_series(
        TIMESTAMPTZ '2026-01-01 00:00:00+00',
        TIMESTAMPTZ '2027-06-30 00:00:00+00',
        INTERVAL '30 minutes'
    ) AS ts;
```

Check what you built:

```sql
SELECT count(*) FROM sensor_points;
```

You'll see **261,610 rows** (10 sensors × 26,161 timestamps). Note the insert time that `\timing` printed — in my run, ~650 ms.

> We loaded one reading set per row here (all 5 reading types share a row because they share a column layout), so it's 10 × timestamps, not 10 × 5 × timestamps. That's the *best case* for row-per-point — and it still loses on storage and row count, as you'll see. If each reading type arrived as a separate row (common when readings stream in independently), it'd be 5× worse.

### 4b — Load the array-per-series table

Now the same data, folded. For each (sensor, reading type) we aggregate every reading into two arrays. The `VALUES` block below lists one row per reading type, so each becomes its own `reading_type` row.

```sql
INSERT INTO sensor_series
    (building_id, sensor_id, reading_type, timestamps, values, location)
SELECT
    'bldg1',
    'sensor_' || g,
    m.reading_type,
    array_agg( (extract(epoch FROM ts) * 1000)::bigint ORDER BY ts ),
    array_agg( m.val ORDER BY ts ),
    jsonb_build_object(
        'site',  'HQ',
        'floor', '3',
        'room',  'room-' || g
    )
FROM
    generate_series(1, 10) AS g,
    generate_series(
        TIMESTAMPTZ '2026-01-01 00:00:00+00',
        TIMESTAMPTZ '2027-06-30 00:00:00+00',
        INTERVAL '30 minutes'
    ) AS ts
CROSS JOIN LATERAL (
    VALUES
        ('TEMPERATURE', 20 + 5  * sin(extract(epoch FROM ts) / 86400.0)),
        ('HUMIDITY',    0.45 + 0.10 * sin(extract(epoch FROM ts) / 3600.0)),
        ('CO2',         600 + 200 * cos(extract(epoch FROM ts) / 86400.0)),
        ('POWER',       100 + 40 * cos(extract(epoch FROM ts) / 86400.0)),
        ('LUX',         300 + 250 * sin(extract(epoch FROM ts) / 7200.0))
) AS m(reading_type, val)
GROUP BY g, m.reading_type;
```

Check the row count:

```sql
SELECT count(*) FROM sensor_series;
```

**50 rows.** Ten sensors × five reading types. Each row holds an array of ~26,161 timestamps and ~26,161 values. (This insert is *slower* than the row-per-point one — in my run ~1.4 s vs ~0.65 s — because `array_agg(... ORDER BY ts)` has to sort and fold each series. Hold that thought; we'll return to write cost in Step 9, because it's the most surprising result in this tutorial.)

Sanity-check that the arrays actually carry the full series:

```sql
SELECT sensor_id, reading_type,
       array_length(timestamps, 1) AS n_points,
       values[1] AS first_value,
       values[array_length(values,1)] AS last_value
FROM sensor_series
WHERE sensor_id = 'sensor_1' AND reading_type = 'TEMPERATURE';
```

You'll see `n_points = 26161` in a single row.

---

## Step 5 — Compare what you just built

This is the moment the difference becomes concrete.

### Row counts

```sql
SELECT 'sensor_points' AS table, count(*) FROM sensor_points
UNION ALL
SELECT 'sensor_series', count(*) FROM sensor_series;
```

```
     table     |  count
---------------+--------
 sensor_points | 261610
 sensor_series |     50
```

### Storage size

```sql
SELECT
    relname AS table,
    pg_size_pretty(pg_total_relation_size(relid))   AS total_size,
    pg_size_pretty(pg_relation_size(relid))         AS heap_only,
    pg_size_pretty(pg_indexes_size(relid))          AS indexes,
    pg_size_pretty(pg_total_relation_size(relid)
                   - pg_relation_size(relid)
                   - pg_indexes_size(relid))        AS toast
FROM pg_catalog.pg_statio_user_tables
WHERE relname IN ('sensor_points', 'sensor_series')
ORDER BY pg_total_relation_size(relid) DESC;
```

In my run:

```
     table     | total_size | heap_only | indexes  |  toast
---------------+------------+-----------+----------+----------
 sensor_points | 42 MB      | 25 MB     | 17 MB    | ~32 kB
 sensor_series | ~15-17 MB  | ~8 kB     | ~48 kB   | ~15-17 MB
```

> A note on the query: a common shortcut for "index size" is `pg_total_relation_size - pg_relation_size`, but `pg_relation_size` excludes TOAST, so for an array table that shortcut lumps **TOAST and indexes together** and makes the indexes look enormous. They aren't. We use `pg_indexes_size` to measure the indexes directly and back out TOAST as the remainder — which is where the array data actually lives.

(The array table's exact total wobbles a megabyte or two between runs depending on how TOAST compresses — that's normal.) `sensor_points` is ~2.5–3× larger overall. Two things to notice:

- The row-per-point **index alone (17 MB)** is bigger than the *entire* array table — heap, indexes, and TOAST combined — because it carries an entry for every one of the 261K rows. The array table's index has **50 entries** and weighs in at tens of **kilobytes**.
- The array table's `heap_only` is a tiny **few kB** and its indexes are tiny too — but its total is ~15-17 MB. Where did the data go? Into **TOAST**.

> **TOAST is the asterisk you must understand.** Postgres stores large values (like our big arrays) out-of-line in a side table called TOAST, often compressed. `pg_relation_size` (the `heap_only` column) doesn't count it; `pg_total_relation_size` does. So the array data is real and accounted for — it's just stored compactly out-of-line. If you want to see it explicitly:
>
> ```sql
> SELECT c.relname,
>        pg_size_pretty(pg_relation_size(c.oid))            AS heap,
>        pg_size_pretty(pg_relation_size(c.reltoastrelid))  AS toast,
>        pg_size_pretty(pg_total_relation_size(c.oid))      AS total
> FROM pg_class c
> WHERE c.relname IN ('sensor_points','sensor_series');
> ```
>
> You'll see the array data sitting in TOAST, compressed — which is a big part of *why* the total is smaller. Meanwhile, every row in `sensor_points` pays a ~23-byte tuple header plus per-column overhead, 261,610 times over. Arrays amortize that per-row tax across the whole series.

---

## Step 6 — Read it back: querying arrays with `unnest`

The obvious objection to Design B: *"You've made the data unqueryable. How do I get the value at a specific timestamp out of an array?"*

Answer: `unnest()`. It expands array elements back into rows, on demand, **only for the rows the query touches.** You pair the two arrays positionally with the `unnest(a, b)` multi-array form.

Here's the canonical "explode a series back into point rows" query:

```sql
SELECT
    building_id,
    sensor_id,
    reading_type,
    to_timestamp(ts / 1000.0)  AS reading_time,
    val                        AS value
FROM sensor_series,
     unnest(timestamps, values) AS u(ts, val)
WHERE sensor_id    = 'sensor_1'
  AND reading_type = 'TEMPERATURE'
ORDER BY reading_time
LIMIT 5;
```

That returns exactly the same shape Design A stores natively — but you only un-nested **one row's** arrays to get it.

### Apples-to-apples: the same question, both schemas

**Question:** *"What's the average temperature for sensor_1 over a one-week window?"*

Design A (row-per-point):

```sql
SELECT avg(temperature)
FROM sensor_points
WHERE building_id   = 'bldg1'
  AND sensor_id     = 'sensor_1'
  AND reading_time >= TIMESTAMPTZ '2026-03-01 00:00:00+00'
  AND reading_time <  TIMESTAMPTZ '2026-03-08 00:00:00+00';
```

Design B (array-per-series):

```sql
SELECT avg(val)
FROM sensor_series,
     unnest(timestamps, values) AS u(ts, val)
WHERE building_id   = 'bldg1'
  AND sensor_id     = 'sensor_1'
  AND reading_type  = 'TEMPERATURE'
  AND to_timestamp(ts / 1000.0) >= TIMESTAMPTZ '2026-03-01 00:00:00+00'
  AND to_timestamp(ts / 1000.0) <  TIMESTAMPTZ '2026-03-08 00:00:00+00';
```

Both queries return the **identical** answer — proof the two schemas hold equivalent data. Run each a couple of times (the second run is warm-cache) and compare the `\timing` output.

**Here's the result that surprises people, and the honest trade-off.** You might expect the array table to win every read. It doesn't. Measure both *time* and *I/O*, because they tell different stories:

Prefix either query with `EXPLAIN (ANALYZE, BUFFERS)` to see what Postgres actually does:

```sql
-- whole-series read, Design B
EXPLAIN (ANALYZE, BUFFERS)
SELECT avg(val)
FROM sensor_series, unnest(timestamps, values) AS u(ts, val)
WHERE sensor_id = 'sensor_1' AND reading_type = 'TEMPERATURE';

-- whole-series read, Design A
EXPLAIN (ANALYZE, BUFFERS)
SELECT avg(temperature)
FROM sensor_points
WHERE building_id = 'bldg1' AND sensor_id = 'sensor_1';
```

In my run, for the **whole-series read**:

| | Buffers touched (`shared hit`) | Execution time |
|---|---|---|
| Design A (row-per-point) | **455** | ~4 ms |
| Design B (array-per-series) | **~50** | ~6–12 ms |

(The exact Design B buffer count moves a little with how the arrays get TOASTed — I saw 48 — but it's always *roughly an order of magnitude* below Design A's 455, never close to it.)

Read that carefully, because it's the crux of the whole tutorial:

- **On I/O, Design B wins big** — ~50 pages vs 455, nearly 10× fewer. It fetches *one row* and unnests it, versus a bitmap scan over hundreds of heap pages. On a cold cache or a network-attached disk, fewer buffers is a real, large advantage.
- **On warm-cache wall-clock, Design A can be faster** — because `unnest` is a CPU-bound function scan that materializes 26K rows in memory, while Design A's bitmap index scan is extremely well-optimized when the pages are already cached.

**So "arrays are faster to read" is a myth as stated.** The accurate version: *arrays read far less data (fewer buffers/less I/O), which matters most when data isn't already in RAM; row-per-point can win on CPU-bound, warm-cache scans.* Which one is faster in *your* system depends on cache hit rate, disk type, and row width.

For a **narrow point/range filter** like the week-window above, Design A has a cleaner advantage: its B-tree index on `reading_time` seeks directly to the slice, while Design B must unnest the *entire* series and then filter the in-memory rows. **This is the key structural trade-off of the array model:** you give up cheap per-point indexing in exchange for tiny storage, low I/O on whole-series reads, and (as we'll see) drastically fewer rows and events.

That's why the array model shines for **bulk transfer and full-series analytics** (touch the whole curve at once, minimize I/O and event volume) and why you'd keep row-per-point if your dominant access pattern is "fetch or update one arbitrary reading by timestamp."

### Optional: measure the cold-cache case (where the I/O win becomes a time win)

The warm-cache timings above flatter Design A, because the data is already sitting in RAM — Postgres's shared buffers *and* the OS page cache. In production, the data you want often *isn't* cached, and that's exactly when "touch ~10× fewer pages" turns into "finish much sooner." Let's approximate a cold read.

First, note that `DISCARD ALL` does **not** do this — it resets your session, but the pages stay in shared buffers (you'll still see `shared hit=...` in the plan). To actually cold-start the buffer pool, **restart Postgres**, which flushes its shared buffers:

```bash
docker restart ts-demo
# wait for it to come back
docker exec ts-demo pg_isready -U postgres
```

Then immediately run each whole-series read **once** (the *first* run after restart is the cold one) with `EXPLAIN (ANALYZE, BUFFERS)`:

```sql
-- first run after restart = cold buffers. Look for `read=` (disk) vs `hit=` (cache).
EXPLAIN (ANALYZE, BUFFERS)
SELECT avg(temperature) FROM sensor_points
WHERE building_id='bldg1' AND sensor_id='sensor_1';

EXPLAIN (ANALYZE, BUFFERS)
SELECT avg(val) FROM sensor_series, unnest(timestamps, values) AS u(ts, val)
WHERE sensor_id='sensor_1' AND reading_type='TEMPERATURE';
```

On a cold buffer pool you'll see `Buffers: shared read=N` (pages fetched from disk) instead of `shared hit=N`. Design A has to `read` far more pages than Design B, and the execution-time gap narrows or flips in Design B's favor — because now I/O, not CPU, is the bottleneck.

> **Caveat (be honest about your measurement):** a container restart flushes Postgres's shared buffers, but the OS page cache inside the Docker VM may still hold the files, so this is "cooler," not truly cold. For a fully cold read you'd need to drop the OS cache too (`echo 3 > /proc/sys/vm/drop_caches` on bare-metal Linux) — out of scope here. The takeaway stands: **the array model's advantage grows as your cache hit rate drops**, which is the regime real systems live in.

---

## Step 7 — Weighted aggregations (the real-world analytics)

Plain averages can mislead. Often you want a **weighted average** — e.g., the average temperature *weighted by power draw*, so the hours when a room is actually being used count more than the idle ones. This is where the array model's "one row per reading type" pays off, because you join two series by position.

Here's power-weighted temperature for sensor_1, computed entirely from the array table by un-nesting both series and pairing them on timestamp:

```sql
WITH temp AS (
    SELECT to_timestamp(ts/1000.0) AS t, val
    FROM sensor_series, unnest(timestamps, values) AS u(ts, val)
    WHERE sensor_id = 'sensor_1' AND reading_type = 'TEMPERATURE'
),
pwr AS (
    SELECT to_timestamp(ts/1000.0) AS t, val
    FROM sensor_series, unnest(timestamps, values) AS u(ts, val)
    WHERE sensor_id = 'sensor_1' AND reading_type = 'POWER'
)
SELECT
    sum(temp.val * pwr.val) / NULLIF(sum(pwr.val), 0) AS power_weighted_temp
FROM temp
JOIN pwr ON temp.t = pwr.t;
```

This is the exact pattern analytics layers (e.g., a BI/semantic layer) generate over array-backed tables: `unnest` each series, join the weight series on the timestamp, then compute `Σ(value × weight) / Σ(weight)`.

---

## Step 8 — Adding a new reading type: migration vs. insert

This is the extensibility lesson, and it's worth feeling the difference in your hands. Say a new firmware update means sensors now also report `PRESSURE`.

**Design A — adding `PRESSURE` means a schema migration:**

```sql
ALTER TABLE sensor_points ADD COLUMN pressure DOUBLE PRECISION;
-- ...then a deploy, then a backfill UPDATE over 261K rows, then
-- every query/ORM/view that referenced the table may need updating.
```

`ALTER TABLE ... ADD COLUMN` is cheap in modern Postgres *if* the default is null, but the surrounding cost is not: coordinated deploys, ORM model changes, backfills, and downstream consumers. Schema changes are operational events.

**Design B — adding `PRESSURE` is just data:**

```sql
INSERT INTO sensor_series
    (building_id, sensor_id, reading_type, timestamps, values)
SELECT
    'bldg1', 'sensor_1', 'PRESSURE',
    array_agg((extract(epoch FROM ts)*1000)::bigint ORDER BY ts),
    array_agg((1013 + 5*sin(extract(epoch FROM ts)/3600.0)) ORDER BY ts)
FROM generate_series(
    TIMESTAMPTZ '2026-01-01 00:00:00+00',
    TIMESTAMPTZ '2027-06-30 00:00:00+00',
    INTERVAL '30 minutes') AS ts;
```

(We skip the optional `location` column here, so this row's `location` is simply null — it's nullable by design. Populate it too if you want this series to carry the same metadata as the others.)

New reading type, zero DDL, zero deploy, zero downstream coordination. The schema didn't change — the data grew. That decoupling of *what you measure* from *how you store it* is the single most underrated benefit of the array model.

---

## Step 9 — Write/ingest cost: the result that breaks the naïve story

Here's where many write-ups (and intuitions) go wrong, so let's measure instead of assume. You'd expect "50 rows beats 261,610 rows" to mean the array insert is faster. **It isn't — not as a raw `INSERT`.** Let's prove it, then explain why, then find where the real write-side win actually lives.

Run each block on its own and read the `\timing` result. (We use a second building id, `bldg2`, so we're timing a clean insert.)

**Design A — write a full building, row-per-point:**

```sql
\timing on
INSERT INTO sensor_points
    (building_id, sensor_id, reading_time,
     temperature, humidity, co2, power, lux)
SELECT 'bldg2', 'sensor_' || g, ts,
    20, 0.45, 600, 100, 300
FROM generate_series(1,10) AS g,
     generate_series(TIMESTAMPTZ '2026-01-01 00:00:00+00',
                     TIMESTAMPTZ '2027-06-30 00:00:00+00',
                     INTERVAL '30 minutes') AS ts;
```

**Design B — write the same building, array-per-series:**

```sql
\timing on
INSERT INTO sensor_series
    (building_id, sensor_id, reading_type, timestamps, values)
SELECT 'bldg2', 'sensor_' || g, m.reading_type,
    array_agg((extract(epoch FROM ts)*1000)::bigint ORDER BY ts),
    array_agg(m.val ORDER BY ts)
FROM generate_series(1,10) AS g,
     generate_series(TIMESTAMPTZ '2026-01-01 00:00:00+00',
                     TIMESTAMPTZ '2027-06-30 00:00:00+00',
                     INTERVAL '30 minutes') AS ts
CROSS JOIN LATERAL (VALUES
    ('TEMPERATURE',20::double precision),('HUMIDITY',0.45),
    ('CO2',600),('POWER',100),('LUX',300)
) AS m(reading_type,val)
GROUP BY g, m.reading_type;
```

In my run, the result is the opposite of the naïve expectation:

| | Rows inserted | Insert time |
|---|---|---|
| Design A (row-per-point) | 261,610 | **~410 ms** |
| Design B (array-per-series) | 50 | **~1,210 ms** |

**The array insert is ~3× *slower*.** Why? Because building those 50 rows isn't free: `array_agg(... ORDER BY ts)` must **sort** every series and **fold** ~26K values into each array. Raw row inserts skip all of that — Postgres is exceptionally good at shoving tuples into a heap. So for a single bulk `INSERT ... SELECT`, row-per-point wins on wall-clock.

This is the honest, measured nuance most "use arrays, it's faster!" posts skip. **The array model's write advantage is not raw insert speed.** It shows up in the things that scale with row *count* rather than data *volume*:

1. **Index maintenance.** Design A maintains a B-tree over 261,610 entries; Design B over 50. As the table grows to millions of rows and the index no longer fits in cache, A's per-insert index cost climbs while B's stays flat.
2. **Change-event volume.** This is the big one. If each inserted row emits a change event (the transactional-outbox pattern, logical replication, Debezium-style CDC), Design A produces **261,610 events per building** and Design B produces **50** — a ~5,000× difference that is what turns a multi-hour downstream sync into a multi-minute one, *not* the local insert speed. (One caveat to keep the comparison honest: this counts Design A's *best case*, where all five reading types share a row. If reading types stream in independently — one row each — Design A emits 5× more still, and the gap widens further. The point isn't the exact multiplier; it's that B's event count tracks *series*, not *points*.)
3. **Update/upsert churn.** Re-ingesting a building in Design A touches up to 261,610 rows (and emits that many events again). In Design B it touches 50.

So the real-world "hours → minutes" win from array storage isn't "the `INSERT` got faster." It's "we stopped generating a quarter-million rows and a quarter-million downstream events per dataset." Measure the *system*, not just the statement.

> **Want the array insert to be fast too?** Drop the `ORDER BY` inside `array_agg` if your source is already ordered, prepare the arrays application-side, or `COPY` them in. The sort is the cost — not the array storage itself.

---

## Step 10 — Clean up

When you're done experimenting:

```sql
\q
```

```bash
docker stop ts-demo && docker rm ts-demo
```

That removes the container and all data. Nothing was installed on your host.

---

## Scorecard: what you measured

These are the *measured* results from the run above, not hand-waving:

| Dimension | Row-per-point (Design A) | Array-per-series (Design B) | Winner |
|---|---|---|---|
| Rows for 1 dataset | 261,610 | 50 | **B** (~5,000×) |
| Total size (incl. TOAST) | 42 MB | ~15-17 MB | **B** (~3×) |
| Index size | 17 MB (261K entries) | ~48 kB (50 entries) | **B** |
| Whole-series read — **I/O** | 455 buffers | ~50 buffers | **B** (~10×) |
| Whole-series read — **warm-cache time** | ~4 ms | ~12 ms | **A** |
| Narrow point/range read | B-tree seek to slice | unnest whole series, then filter | **A** |
| Bulk `INSERT` wall-clock | ~410 ms | ~1,210 ms (sort + fold) | **A** |
| Change-event volume | 261,610 per dataset | 50 per dataset | **B** (~5,000×) |
| Add a new reading type | `ALTER TABLE` + deploy + backfill | `INSERT` a row | **B** |
| Per-point update | `UPDATE ... WHERE` (easy) | rewrite the whole array | **A** |

Notice it's genuinely **split**. This isn't "new design good, old design bad." Each schema wins the dimensions it was shaped for.

---

## How to choose (the actual takeaway)

Neither schema is "correct" — they optimize for opposite access patterns. Use this rule of thumb:

**Reach for array-per-series when:**
- Your dominant operation is reading or replacing *whole series* at once (sync, bulk load, full-curve analytics, charting) — especially when minimizing I/O matters more than warm-cache CPU time.
- Downstream **event volume** dominates (outbox, CDC, logical replication) — fewer rows means proportionally fewer events, which is usually the real bottleneck.
- You add or remove reading types over time and don't want migrations.
- Storage footprint is a real cost.
- Series are mostly written once / appended, not surgically edited point-by-point.

**Stick with row-per-point when:**
- Your dominant operation is fetching or updating *individual points* by timestamp.
- You need rich per-point indexing, constraints, or per-point foreign keys.
- Points arrive and mutate independently and unpredictably.

**And know the hybrids exist:** Postgres `BRIN` indexes for huge append-only point tables, native **partitioning** by time range, or a purpose-built extension like **TimescaleDB** (hypertables + columnar compression) that gives you point-level ergonomics with array-like storage efficiency. The array trick in this tutorial is the simplest version of an idea those tools formalize: *amortize per-row overhead by storing the series, not the point.*

---

## What you should walk away with

1. **The shape of your data is a performance decision** — often a bigger one than indexes or query tuning. You watched 261,610 rows become 50 with no loss of information (same averages, same answers).
2. **`unnest` makes array columns fully queryable** — fold on write, expand on read, scoped to only the rows you touch.
3. **Decoupling "what you measure" from "how you store it"** turns schema changes into ordinary inserts.
4. **Measure the system, not the statement — and don't trust the hype.** This tutorial deliberately produced two results that contradict the usual "arrays are just faster" narrative: the array `INSERT` was *slower* (sorting cost), and the array whole-series read was *slower on warm-cache wall-clock* (CPU-bound unnest) even while touching **~10× fewer buffers**. The array model's real wins are **row count, storage, and especially downstream event volume** — which is exactly what dominates a real ingest/sync/CDC pipeline. The local microbenchmark and the production bottleneck are not the same thing.
5. **Every model is a trade-off.** Pick the one that matches your real access pattern — and now you can *prove* which that is, because you've measured both on your own machine.

That intuition — earned from real numbers you generated yourself, including the counterintuitive ones — is worth far more than any rule of thumb or blog headline.

---

*Tried this and got interesting numbers, or have a workload where the trade-off flips? I'd love to hear about it in the comments.*
