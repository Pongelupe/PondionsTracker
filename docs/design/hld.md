# PondionsTracker v2: high-level design

**Status:** momus-gated (2026-12-09); pending operator acceptance at merge
**Decided by:** the author, 2026-12-09
**Author:** Pongelupe
**Date:** 2026-12-09

## Context

PondionsTracker v1 (tag `v1.0.3`, `io.github.pongelupe` on Maven Central) is
a Java framework that enriches a GTFS schedule with real-time vehicle
positions. Its users implement Java interfaces and receive a `Route` object in
memory, so every user is in Java and defines its own output (§2). v2 keeps the
purpose and changes the shape: a standalone program with file contracts and a
standard output, the [TIDES](https://github.com/TIDES-transit/TIDES/tree/v1.0)
tables.

Facts the decisions rest on:

- **TIDES v1.0** was released on 2025-12-26
  ([release](https://github.com/TIDES-transit/TIDES/releases/tag/v1.0)). In
  [`vehicle_locations.schema.json`](https://raw.githubusercontent.com/TIDES-transit/TIDES/v1.0/spec/vehicle_locations.schema.json)
  only `location_ping_id` (required, unique), `event_timestamp` and
  `vehicle_id` are required. `speed` is in m/s, `heading` is 0 to 360,
  `odometer` is in metres and at least 0.
- **GeoParquet 2.0.0** was released on 2026-11-05
  ([release page](https://github.com/opengeospatial/geoparquet/releases/tag/v2.0.0)).
  It uses the native Parquet GEOMETRY logical type.
  [GeoParquet 1.1](https://geoparquet.org/releases/v1.1.0/) stores geometries
  as WKB or GeoArrow encodings, in a column described by a `geo` key in the
  file metadata. PT writes WKB.
- **Readers lag the native type.** DuckDB reverted native GEOMETRY as its
  write default because "lots of readers throw errors instead of ignoring the
  logical type annotation"
  ([duckdb/duckdb pull request 19244](https://github.com/duckdb/duckdb/pull/19244),
  merged 2025-10-03).
- **GDAL** reads files that carry only the native type from 3.12 with
  libarrow 21 or later
  ([Parquet driver](https://gdal.org/en/stable/drivers/vector/parquet.html),
  `USE_PARQUET_GEO_TYPES`).
- **QGIS.** The current LTR is 3.44.16. At 4.6.0, scheduled for 2027-03-26,
  4.4 replaces it in the LTR repositories
  ([QGIS roadmap](https://www.qgis.org/resources/roadmap/), read 2026-12-09).
- **Observed on 2026-12-09** (operator, macOS, QGIS 4.2.3 with its bundled
  GDAL 3.13.3): a file carrying only the native type, with a geometry column
  named `pos`, opened as Point geometry even with `GEOM_POSSIBLE_NAMES=zzz`.
  This is one platform and one QGIS version, not the LTR.
- **Go Parquet libraries.**
  [apache/arrow-go](https://pkg.go.dev/github.com/apache/arrow-go/v18)
  v18.9.0 (2026-11-16, an Apache project) and
  [parquet-go/parquet-go](https://pkg.go.dev/github.com/parquet-go/parquet-go)
  v0.33.1 (2026-12-08, pre-1.0). No Go GeoParquet library exists;
  [gpq](https://github.com/planetlabs/gpq/releases/tag/v0.24.0) keeps its code
  in `internal/` and writes GeoParquet 1.0.0 (read from its code, not
  observed).
- **Volume.** A vehicle reporting every 15 s makes 5,760 positions a day.
- **Frictionless and a geometry column.** Observed on 2026-12-09 with
  `frictionless validate` 5.21.0 against the TIDES v1.0 `vehicle_locations`
  schema: a Parquet file with a `geometry` column fails with `extra-label`;
  the same file without it is valid.
- **TIDES missing values.** The TIDES schemas set `missingValues` to `NA`,
  `NaN` and the empty string, so a reader of the output reads those values as
  null.

## Decision

| id | decision | section |
|---|---|---|
| D1 | PT v2 is a self-contained program: one input directory, one output directory, no database, no network | 1 |
| D2 | v1's Providers become input contracts, its Steps stay inside PT, its in-memory `Route` gives way to a standard output | 2 |
| D3 | The public interface is the contracts; semantic versioning applies to them; all Go code is internal | 3 |
| D4 | Input: `positions.ndjson[.gz]`, one vehicle block per vehicle, trip fields optional and carried through | 4 |
| D5 | Input: `run.json` gives the service date, the source and output options | 5 |
| D6 | Service day by local date; no deduplication; broken input fails the run; bad records are counted; flags pass through untouched | 6 |
| D7 | Output: TIDES `vehicle_locations`, `pt_position_extras`, `datapackage.json`, and `manifest.json` written last | 7 |
| D8 | Parquet with zstd; GeoParquet 1.1 by default, 2.0 by a stated rule; CSV gzip | 8 |
| D9 | Go, module `github.com/Pongelupe/PondionsTracker/v2`; Parquet through apache/arrow-go, measured against parquet-go in a spike | 9 |
| D10 | Static binaries and a container image on GitHub | 10 |
| D11 | v1 frozen on a `1.x` branch; `main` becomes v2; MIT `LICENSE` added | 11 |
| D12 | Trips and `stop_visits` later, as a minor version, from PT's own output | 12 |
| D13 | `vehicle_locations` has the TIDES columns, names, types and order; the Parquet adds one `geometry` column; the CSV is strictly TIDES | 7, 8 |
| D14 | The bad-record check runs before the service-day check; new bad-record reasons; broken input defined line by line | 6 |
| D15 | `contract_version` is `"MAJOR.MINOR"`; a newer minor is refused; an unknown field is broken input | 3 |
| D16 | Contract details: timestamps, column types, row order, zero rows, package fields, input files; its tzdata part is replaced by D20 | 4, 7, 8 |
| D17 | Outputs go to a temporary directory renamed to the output directory on success; a non-empty output directory is refused; exit codes 0, 1, 2 | 1, 6, 7 |
| D18 | The repeated-`ping_id` check is exact | 4, 6 |
| D19 | No stale label in 2.0; detecting vehicles not in service belongs to the trips work, through `trip_type` or a verdict table keyed by trip | 12 |
| D20 | Time zones come only from a pinned, embedded `zoneinfo.zip` through `time.LoadLocationFromTZData`; the manifest records its tzdata version; a newer tzdata is a PT release | 7, 10 |
| D21 | `null` or `""` in a required field means missing (a bad record); a missing `ping_id` does not enter the uniqueness set, every other valid `ping_id` does | 6 |
| D22 | `datapackage.json` `name` is `<source.id>-<service_date>`; `description` copied from an optional `run.json` field; `agency`, `ntd_id`, `contributors`, `maintainers` left out | 5, 7 |

```mermaid
flowchart LR
    P[Producer<br/>any language] -->|writes| I[(input directory<br/>positions.ndjson.gz<br/>run.json)]
    I --> R["pt run input-dir output-dir"]
    R -->|writes| O[(output directory<br/>vehicle_locations.*<br/>pt_position_extras.*<br/>datapackage.json<br/>manifest.json)]
    O --> C[Consumer<br/>any language]
```

### 1 Purpose and boundary

PT v2 turns a file of vehicle positions into TIDES tables for one source and
one service day. It reads only its input directory and writes only its output
directory, through a temporary directory beside it (D17, §6). It opens no
database and no network connection. PT holds the data model and the TIDES
rules. Its plug points are data contracts (files), not code interfaces, so
producers and consumers can be written in any language.
Reason: PT is meant to be a standalone, language-agnostic public tool. It
continues PondionsTracker v1.

### 2 What v2 keeps from v1

Read from v1's code at `v1.0.3`:

- **Providers.** `GTFSService` gives a route, its trips and service ids for a
  date, and stop intervals. `RealTimeService` gives positions
  (`RealTimeBusEntry`: time, point, vehicle id, line id,
  `currentDistanceTraveled`) grouped by vehicle. The default implementations
  query PostGIS (`GET_ENTRIES.sql` uses `SELECT DISTINCT`). In v2 these become
  input contracts: positions now, a GTFS zip later.
- **Steps.** `TripExtractor`, `TripMatcher`, `TripSelector`,
  `TripBusStopLinker`, `TripMissingEntriesGenerator` (with `EntryMerger`) and
  `TripExpectedTimeGenerator` stay inside PT. `TripExtractor` cuts trips
  where `currentDistanceTraveled` drops (v2's `trip_distance_m`). Their
  tolerances, defaults in `IntegrationDriver`, overridable through its
  builder, are a ±5 min initial delay, an 85% minimum share of trip length
  travelled, and a 0.0005° stop distance (commented as 50 m).
  They become `run.json` parameters when trips arrive (§12).
- **Driver.** `IntegrationDriver.integrate(routeShortName, date)` returns a
  `Route` in memory, and each program defines its own output (for example,
  PondionsTracker-BH serialised its own DTOs to JSON files). v2 adds a
  standard output, the TIDES tables. A consumer can still derive its own
  outputs from those files.

Rejected: keeping Java-level plug points. They force producers to be Java.

```mermaid
flowchart LR
    subgraph v1 [v1, Java library]
        GS[GTFSService]
        RS[RealTimeService]
        ST[Steps:<br/>TripExtractor, TripMatcher,<br/>TripSelector, TripBusStopLinker,<br/>TripMissingEntriesGenerator,<br/>TripExpectedTimeGenerator]
        DR[IntegrationDriver<br/>returns Route in memory]
    end
    subgraph v2 [v2, program]
        IC1[input contract:<br/>positions.ndjson]
        IC2[input contract:<br/>GTFS zip, later]
        IR[internal rules,<br/>tolerances in run.json]
        OC[output contract:<br/>TIDES tables + manifest]
    end
    RS --> IC1
    GS --> IC2
    ST --> IR
    DR --> OC
```

### 3 Interface and versioning

The public interface is the contracts: the positions file, `run.json`, the
output files and `manifest.json`. Semantic versioning applies to the
contracts, not to the code. A breaking change to any contract is a new major
version. `run.json` and `manifest.json` carry `contract_version`; PT refuses a
major version it does not know. All Go code sits under `internal/`, so no one
can import it and the contracts stay the only interface.
Reason: producers and consumers in other languages depend on the files, not
the code. Rejected: versioning the Go API.

**Version format and unknown fields (D15).** `contract_version` is
`"MAJOR.MINOR"`, for example `"2.0"`. PT accepts a major it knows with a
minor no higher than its own. It refuses a newer minor. An unknown field in a
position line or in `run.json` is broken input (§6). The manifest records the
contract version of the output it describes.
Reason: ignoring a newer minor's fields would drop data without notice.

### 4 Input contract: positions

File `positions.ndjson` or `positions.ndjson.gz` (gzip allowed), one JSON
object per line.

**Input files (D16).** The input directory holds exactly one of
`positions.ndjson` and `positions.ndjson.gz`. Finding both, or neither, is
broken input. PT ignores any other file in the input directory, apart from
`run.json`. The manifest's sha256 of the positions file covers its bytes as
stored (for `.gz`, the compressed bytes). Blank lines are skipped and not
counted. A 0-byte `positions.ndjson.gz` is not valid gzip, so it is broken
input (exit 1). A 0-byte `positions.ndjson` is an empty input: the run has
zero rows (§7). A missing or unreadable input directory is a wrong argument
(exit 2).

**Timestamps (D16).** `event_timestamp` and `received_at` are RFC 3339.
Fractional seconds are accepted. An offset other than `Z` makes the position
a bad record (§6).
Reason: UTC with `Z` is the Frictionless default datetime and removes offset
arithmetic. Rejected: accepting any offset and converting it.

| field | req. | type, unit | what PT uses it for |
|---|---|---|---|
| `ping_id` | yes | string, made by the producer, unique in the file, stable across reruns | TIDES `location_ping_id`; join key to the extras |
| `vehicle_id` | yes | string | TIDES `vehicle_id`; the vehicle block |
| `event_timestamp` | yes | UTC, RFC 3339 with `Z` | TIDES `event_timestamp`; the service-day rule (§6) |
| `latitude` | yes | WGS-84 degrees | TIDES `latitude`; the geometry |
| `longitude` | yes | WGS-84 degrees | TIDES `longitude`; the geometry |
| `received_at` | no | UTC, RFC 3339 with `Z`; when the producer received the position | extras |
| `speed_kmh` | no | km/h | TIDES `speed` = `speed_kmh` / 3.6 (m/s) |
| `heading_deg` | no | degrees | TIDES `heading` |
| `odometer_m` | no | metres | TIDES `odometer` |
| `trip_distance_m` | no | metres since the vehicle's current trip started; reset at trip boundaries; not an odometer | extras; trips later (v1 cut trips where it drops) |
| `route_ref` | no | string, as the source sent it, unresolved | extras; trips later |
| `direction_ref` | no | string, as sent, unresolved | extras; trips later |
| `trip_ref` | no | string, as sent, unresolved | extras; trips later |
| `flags` | no | array of strings set by the producer | extras, copied as given (§6) |

The trip fields are optional from 2.0 and carried into every output. Trips
will be built from PT's own output (§12), and a consumer may by then have no
other copy of these fields. Without them, data a producer cannot fetch again
would be lost for trips.

Example line:

```json
{"ping_id":"p-000001","vehicle_id":"v-001","event_timestamp":"2026-12-05T10:00:00Z","latitude":-10.5,"longitude":-50.25,"received_at":"2026-12-05T10:00:04Z","speed_kmh":32.4,"heading_deg":90,"trip_distance_m":1520,"route_ref":"101","flags":[]}
```

**Order.** All positions of one vehicle form one contiguous block; inside a
block, any order. PT holds one vehicle block in memory and sorts it. Memory
is bounded by the largest vehicle block plus the set of `ping_id` values in
the file (D18, §6), not by the block alone. A vehicle that
appears again after another vehicle's block has started fails the run.
Only a position that passes the bad-record checks joins or breaks a vehicle
block (§6). A line with no `vehicle_id` is a bad record, so it neither starts
nor ends a vehicle block.

**Row order (D16).** The outputs keep the vehicle blocks in input order.
Inside a block, rows are sorted by `event_timestamp`, then `ping_id`.
Reason: a stable order makes reruns byte-comparable. Rejected: input order
only.

Rejected: CSV input in 2.0. NDJSON carries nulls and the `flags` array
without a quoting convention.

### 5 Input contract: run.json

```json
{
  "contract_version": "2.0",
  "service_date": "2026-12-05",
  "source": {
    "id": "example-city",
    "title": "Example City bus positions",
    "description": "Bus positions from Example City's real-time feed",
    "timezone": "America/Sao_Paulo",
    "licenses": ["CC-BY-4.0"],
    "attribution": "Example City transit agency",
    "url": "https://example.org/positions"
  },
  "output": { "geoparquet_version": "1.1" }
}
```

`service_date` is `YYYY-MM-DD`, the one service day of the run.
`source.timezone` is an IANA time zone, used by the service-day rule.
`source.licenses` holds [Open Definition](https://opendefinition.org/licenses/)
ids. The `source` fields go into `datapackage.json`.
`source.id` must match `^([-a-z0-9._/])+$`, the TIDES profile's pattern for
`name`, because the package `name` is built from it (D22, §7); a `source.id`
that does not match makes `run.json` invalid (broken input).
`source.description` is optional and copied into the package `description`
when present (D22).
`output.geoparquet_version` defaults to `"1.1"` (§8).
Trip tolerances arrive with trips, as a minor version.

`source.licenses` must hold at least one item: the TIDES profile sets
`minItems: 1` on `licenses`
([`tides-datapackage-profile.json`](https://github.com/TIDES-transit/TIDES/blob/v1.0/spec/tides-datapackage-profile.json)).
The nesting of `geoparquet_version` under `output` is a proposal, not part
of the decision, which lists it beside the source fields (open question 12).

Reason: the package metadata a consumer needs comes from the producer.
Rejected: PT inventing license or attribution defaults.

### 6 Rules

**Service day.** A position is a row when the local date of its
`event_timestamp`, in `run.json`'s time zone, equals `service_date`. Positions
stamped with other dates are not rows; the manifest counts them per date.
The producer chooses which positions go into the input.
Reason: without trips, the local calendar date is the only service day a
position has. Rejected: the UTC date.

Worked example, `service_date` 2026-12-05, `America/Sao_Paulo` (UTC−3):

| `event_timestamp` | local time | result |
|---|---|---|
| 2026-12-05T10:00:00Z | 12-05 07:00 | row |
| 2026-12-06T02:30:00Z | 12-05 23:30 | row |
| 2026-12-06T03:10:00Z | 12-06 00:10 | counted under 2026-12-06 |
| 2026-04-14T08:00:00Z | 04-14 05:00 | counted under 2026-04-14 (a wrong device clock) |

This rule is reopened when trips arrive: in GTFS, a trip that runs past
midnight keeps its service day.

**No deduplication.** Each position is one row. PT checks that `ping_id` is
unique. (v1's default query used `SELECT DISTINCT`; v2 does not merge.)
Reason: the producer knows what a duplicate is. Rejected: deduplicating in
PT.

**Broken input fails the run, and the run writes nothing:** the file is not
NDJSON or not valid gzip; a vehicle block appears twice; a valid `ping_id`
repeats (D21); `run.json` is invalid or its major `contract_version` is
unknown.
Broken input also includes (D14, D15, D16): a line that is not valid JSON; a
line that is not a JSON object; a field of the wrong JSON type; an unknown
field in a position line or in `run.json`; a newer minor `contract_version`;
both positions files in the input directory, or neither. A JSON `null` is
never a wrong JSON type (D21).

**How a run writes nothing (D17).** PT writes every output into a temporary
directory on the same filesystem as the output directory. Its name has a
fixed pattern, `.<output-dir-name>.pt-tmp-<random>`, and it sits in the same
parent as the output directory. When the run succeeds, PT writes
`manifest.json` last inside the temporary directory, fsyncs every file and
the temporary directory, renames the temporary directory to the output
directory, then fsyncs the parent directory. When the run fails, PT removes
the temporary directory. PT refuses an output directory that exists and is
not empty, before it reads any input. If the rename fails because the output
directory became non-empty after that check, PT removes the temporary
directory and exits 2. After a crash or a SIGKILL, PT cannot clean up, and
the temporary directory stays behind. A leftover directory that matches the
pattern is safe to delete: nothing reads it, and a run's output appears only
through the rename. Exit codes:

| code | meaning |
|---|---|
| 0 | the run succeeded |
| 1 | the input is broken |
| 2 | wrong arguments (a missing or unreadable input directory, a non-empty output directory, a failed rename onto an output directory that became non-empty) or an internal error |

Reason: a rename on one filesystem is atomic, so the output directory appears
complete or not at all, and a producer cannot publish a half-written run.
The fsyncs make the renamed directory and its files survive a power loss.
Rejected: writing in place and deleting on failure, because a crash leaves
partial files.

**Exact `ping_id` check (D18).** The repeated-`ping_id` check is exact. PT
keeps the real ids, or keeps hashes and re-checks the real ids when two
hashes match. Memory is therefore bounded by the largest vehicle block plus
the set of ids in the file. The spike measures that set on one real day
(open question 1).
Reason: a plain 64-bit hash check would fail about 8 in a million valid runs
at 17 million ids (n²/2^65). Rejected: a probabilistic check.

**A bad record is not a row and is counted under its reason (D14).** PT
applies the bad-record checks in the fixed order of this table. A position
is counted under the first check it fails, so it is counted once and the
counts are deterministic. The reason names in the manifest are open
question 13.

| order | the position is a bad record when |
|---|---|
| 1 | a required field is missing (D21): a required string field (`ping_id`, `vehicle_id`, `event_timestamp`) is absent, `null`, `""`, `NA` or `NaN`; a required numeric field (`latitude`, `longitude`) is absent or `null` |
| 2 | `event_timestamp` or `received_at` does not parse as RFC 3339 |
| 3 | `event_timestamp` or `received_at` has an offset other than `Z` |
| 4 | `latitude` is out of range |
| 5 | `longitude` is out of range |
| 6 | `speed_kmh` is negative |
| 7 | `heading_deg` is outside 0 to 360 |
| 8 | `odometer_m` is negative |
| 9 | `trip_distance_m` is negative |

**Missing values (D21).** A JSON `null` or `""` in a required field means
the field is missing, so the position is a bad record, not broken input.
A position whose `ping_id` is missing (absent, `null`, `""`, `NA` or `NaN`)
is a bad record, and its `ping_id` does not enter the uniqueness set. Every
other position's `ping_id`, rejected or not, enters the set, so a rejected
line with a valid `ping_id` still counts for the uniqueness check.
Reason: every position that is not a row is counted. TIDES requires the
heading and odometer ranges, and the TIDES schema's `missingValues` read
`NA`, `NaN` and `""` as null, so such a value in a required field would reach
a consumer as missing. If a missing `ping_id` entered the uniqueness set, two
lines with `ping_id: "NA"` would fail a whole run.
Rejected: treating `null` as a wrong JSON type (broken input).

**Order of checks (D14, D21).** PT checks each line in this order:

1. Broken-input checks: the line is valid JSON, is a JSON object, has fields
   of the right JSON types (`null` is accepted for any field) and has no
   unknown field. A failure fails the run.
2. The repeated-`ping_id` check, only when `ping_id` is not missing (D21). A
   repeat fails the run. A missing `ping_id` skips this check and is
   classified by step 3.
3. The bad-record checks, in the order of the table above. A bad record is
   counted and goes no further.
4. Block membership. Only a position that passed the bad-record checks joins
   the current vehicle block or breaks it by starting a new one. A vehicle
   whose block was already closed is broken input.

When a vehicle block ends (a new vehicle or the end of the file), PT sorts
the block's valid positions (§4), then applies the service-day rule and the
unit conversions, and writes the rows. Because the bad-record checks come
before the service-day rule, a position is counted once, under one heading.

**`NA` as a `vehicle_id`.** This follows from D14 and D21 and is not a new
decision. A `vehicle_id` that is `null`, `""`, `NA` or `NaN` is missing, so
the position is a bad record. It is treated like a line with no
`vehicle_id`: it neither starts nor ends a vehicle block.

**Flags.** PT is transparent to flags. It never computes, checks or
interprets them. It copies `flags` as given into `pt_position_extras`. A
flagged position is still a row. Quality flags belong to the producer.

```mermaid
flowchart TD
    S{arguments valid?<br/>input directory readable?<br/>output directory absent<br/>or empty?} -- no --> X[exit 2, nothing written]
    S -- yes --> T[create the temporary directory<br/>.output-dir-name.pt-tmp-random<br/>in the same parent]
    T --> A[read run.json]
    A --> B{valid, known major,<br/>minor not newer,<br/>no unknown field?}
    B -- no --> F[fail: remove the<br/>temporary directory, exit 1]
    B -- yes --> C[read the next line,<br/>skip blank lines]
    C --> D{1 broken input:<br/>valid gzip and JSON?<br/>a JSON object?<br/>right JSON types,<br/>null allowed?<br/>no unknown field?}
    D -- no --> F
    D -- yes --> U{2 ping_id missing:<br/>absent, null, empty,<br/>NA or NaN?}
    U -- no --> UR{ping_id seen before?}
    UR -- yes --> F
    UR -- no, add it to the set --> Q
    U -- yes, skip the set --> Q
    Q{3 passes the<br/>bad-record checks,<br/>in table order?}
    Q -- no --> R[count it under the<br/>first check it fails]
    R --> C
    Q -- yes --> V{4 same vehicle as<br/>the current block?}
    V -- yes --> W[add it to the<br/>current block]
    W --> C
    V -- no --> Y{vehicle's block<br/>seen before?}
    Y -- yes --> F
    Y -- no --> E[close the current block:<br/>sort its valid positions,<br/>service-day rule, units,<br/>write rows and extras,<br/>then start a block for the<br/>new vehicle]
    E --> C
    C -- end of file --> Z[close the last block<br/>the same way]
    Z --> K{rows + other-date + rejected<br/>= positions read?}
    K -- no, internal error --> F2[remove the temporary<br/>directory, exit 2]
    K -- yes --> L[write datapackage.json]
    L --> M[write manifest.json,<br/>fsync the files and<br/>the temporary directory]
    M --> N{rename to the<br/>output directory?}
    N -- fails, output directory<br/>no longer empty --> F2
    N -- succeeds --> P[fsync the parent<br/>directory, exit 0]
```

### 7 Output contract

The output directory holds `vehicle_locations.parquet` and `.csv.gz`,
`pt_position_extras.parquet` and `.csv.gz`, `datapackage.json` and
`manifest.json`.

**`vehicle_locations`** is exactly TIDES v1.0 `vehicle_locations`. The schema
and the data-package profile are pinned to the TIDES `v1.0` tag:
[`vehicle_locations.schema.json`](https://raw.githubusercontent.com/TIDES-transit/TIDES/v1.0/spec/vehicle_locations.schema.json),
[`tides-datapackage-profile.json`](https://raw.githubusercontent.com/TIDES-transit/TIDES/v1.0/spec/tides-datapackage-profile.json).

| TIDES column | from |
|---|---|
| `location_ping_id` | `ping_id` |
| `service_date` | `run.json` `service_date` |
| `event_timestamp` | `event_timestamp` (UTC, `Z`) |
| `vehicle_id` | `vehicle_id` |
| `latitude`, `longitude` | `latitude`, `longitude` |
| `heading` | `heading_deg` |
| `speed` | `speed_kmh` / 3.6 (m/s) |
| `odometer` | `odometer_m` |
| every other column | null |

**Geometry column (D13).** "Exactly TIDES" means the TIDES v1.0
`vehicle_locations` columns, with their names, types and order. The Parquet
file adds one column, `geometry` (GDAL's default geometry column name), after
the TIDES columns. The CSV is strictly TIDES and has no geometry column.
Reason: a GeoParquet file needs a geometry column and TIDES has none.

**Column types (D16).** `service_date` is a Parquet DATE.
`event_timestamp` and `received_at` are stored in microseconds, adjusted to
UTC. `flags` is LIST<STRING> in Parquet and a JSON array, as text, in CSV.
Reason: DATE and LIST<STRING> keep the values typed in Parquet. Rejected:
strings everywhere.

**Zero rows (D16).** A run with no rows succeeds and writes every table
empty, with its schema. An empty `positions.ndjson` (0 bytes, or only blank
lines) is the same case. A 0-byte `positions.ndjson.gz` is not valid gzip, so
it is broken input (§4).
Reason: a day with no positions is a valid answer, and a consumer can tell it
from a failed run. Rejected: failing the run.

**`pt_position_extras`.** `location_ping_id`, `received_at`,
`trip_distance_m`, `route_ref`, `direction_ref`, `trip_ref`, `flags`.
Reason: `vehicle_locations` stays exactly TIDES and passes the official
schema, nothing is lost, and consumers join on `location_ping_id`. Rejected:
extra columns in `vehicle_locations`, because the package would then point at
a PT-made superset schema instead of TIDES's.
The Parquet's one `geometry` column is the single exception (D13). The
package still points at the TIDES schema, and CI checks that `geometry` is
the only extra column.

**`datapackage.json`.** A [Frictionless data
package](https://datapackage.org/standard/data-package/) following the TIDES
profile: one resource per table file, `licenses` and sources from
`run.json`.

**Package fields (D13, D16).**

- `title` is the source's title plus the service date, because the TIDES
  profile requires `title`.
- The package `profile` is the TIDES v1.0 profile URL. Each resource's
  `profile` is `tabular-data-resource`.
- One resource per file. The Parquet and the CSV of `vehicle_locations` are
  both described with `tides-table: vehicle_locations`. The extras resources
  leave `tides-table` out: in the TIDES profile it is an optional enum with
  no value for the extras table. Resource names match `^[-a-z0-9._/]+$`.
- The extras schema is published in the repo at
  `contracts/pt_position_extras.schema.json` and referenced by its URL at the
  release tag.

**Optional package fields (D22).**

- `name` is `<source.id>-<service_date>`, for example
  `example-city-2026-12-05`. It matches the profile's `name` pattern
  `^([-a-z0-9._/])+$`: `service_date` holds only digits and `-`, and
  `run.json` validation refuses a `source.id` outside the pattern (§5).
- `description` is copied from `run.json`'s optional `source.description`
  when present, and left out otherwise.
- `agency`, `ntd_id` (a US National Transit Database id), `contributors` and
  `maintainers` are left out. They can be added later as a minor contract
  version.

Reason: those four fields need values no producer supplies today.
Rejected: inventing defaults for them.

**`manifest.json`** is written last, as the sign that the directory is
complete. It is written inside the temporary directory, before the rename
(D17, §6). It holds `contract_version` (the output's contract version), the
PT version, the pinned tzdata version embedded in PT (D20, §10), the sha256 of the
positions file and of `run.json`, the service date, the source id, per output
file (name, bytes, sha256, table rows), and counts (positions read, rows,
positions per other date, rejected per reason, vehicles).

PT checks rows + other-date + rejected = positions read before it writes the
manifest, and fails the run otherwise, as an internal error (exit 2, D17).

Example counts for one vehicle (field names not final, see open questions):
`{"positions_read": 5760, "rows": 5758, "other_dates": {"2026-12-06": 1},
"rejected": {"latitude_out_of_range": 1}, "vehicles": 1}`.

### 8 Formats

**Parquet** with zstd. `vehicle_locations.parquet` is
[GeoParquet 1.1](https://geoparquet.org/releases/v1.1.0/): a `geo` key in the
file metadata (`version`, `primary_column` = `geometry`, `columns` with
`encoding: "WKB"`, `geometry_types: ["Point"]`, optional `bbox`), WKB points,
CRS left out (which means OGC:CRS84, longitude then latitude). The bbox
covering column, optional in 1.1, is not written.

**CSV**: a header as the first table row, empty field for null, timestamps
UTC with `Z`, gzip. `flags` is a JSON array as text (§7).

**GeoParquet version rule.**

1. Default `"1.1"`.
2. `geoparquet_version: "2.0"` (native Parquet GEOMETRY type) becomes an
   option, as a minor version, once a real PT-written 2.0 file is opened by
   GDAL with its geometry. Until then a `run.json` with
   `geoparquet_version: "2.0"` is invalid and fails the run.
3. The default moves to 2.0, as a new major contract version, when the
   current QGIS LTR's official Windows and macOS installers are confirmed to
   read files that carry only the native type.

The rule is checked at each PT release and on 2027-03-26, when QGIS 4.4
becomes the LTR.

Reason: GeoParquet 2.0 is about five weeks old, and readers lag (see Context).
Published outputs keep their format; a producer that wants old days in 2.0
runs PT again.

**Validation in CI.**
[`gpq validate`](https://github.com/planetlabs/gpq/releases/tag/v0.24.0)
(v0.24.0) and GDAL's `validate_geoparquet.py`
([GDAL Parquet driver](https://gdal.org/en/stable/drivers/vector/parquet.html))
on the Parquet;
[`frictionless validate`](https://pypi.org/project/frictionless/5.21.0/)
(5.21.0) on the CSV and the data package.
The CSV is validated strictly. The Parquet is validated with
`frictionless validate --skip-errors extra-label`, plus a check that
`geometry` is the only extra column (D13). Reason: Frictionless 5.21.0
reports `geometry` as `extra-label` (see Context).
gpq v0.24.0 checks `version` only as a non-empty string and writes
`"1.0.0"`; it applies no 1.1-specific rule (read from its code). GDAL's
`validate_geoparquet.py` checks the 1.1 rules through the schema. Read on
GDAL `master`, not a release tag, it downloads the schema for the file's `geo.version` from
`github.com/opengeospatial/geoparquet/releases/download/v<version>/schema.json`,
so it checks the 1.1.0 schema when `geo.version` is `"1.1.0"`. PT writes
`geo.version` `"1.1.0"`. CI pins the GDAL version, and this check needs
network access.

### 9 Program structure and build

Go. Module `github.com/Pongelupe/PondionsTracker/v2`; Go requires the `/v2`
suffix for v2+ tags
([Go modules reference](https://go.dev/ref/mod#major-version-suffixes)).

```text
cmd/pt/              pt run <input-dir> <output-dir>
internal/contract/   read and check inputs; write Parquet, CSV, datapackage, manifest
internal/model/      positions, vehicles (trips later)
internal/steps/      service day, ping id checks, units (v1's trip steps later)
contracts/           contract documents and JSON Schemas
docs/design/hld.md   this document
```

Everything sits under `internal/` so the contracts stay the only interface.

**Parquet library.** PT uses apache/arrow-go; a spike measures it against
parquet-go/parquet-go (versions in Context). PT writes the `geo` metadata
and the WKB points itself (no Go GeoParquet library; gpq's is internal and
writes 1.0.0).
Lost: the optional bbox covering column.

**Spike**, on one real day of positions from a large city's feed: memory
under a container cap; the memory of the set of `ping_id` values (D18);
arrow-go against parquet-go; a real PT-written GeoParquet 2.0 file opened by
GDAL. Its time limit and the cap are open
questions.

### 10 Release and distribution

Static binaries (`CGO_ENABLED=0`) for linux and darwin, amd64 and arm64, on
GitHub Releases with sha256 sums. A container image
`ghcr.io/pongelupe/pondionstracker:<version>` on a minimal static base;
consumers pin it by digest. Nothing on Maven Central for v2.
Reason: a static binary has no runtime to install. Rejected: Maven Central
and a JRE image.

**Time zones (D20, replaces the tzdata part of D16).** PT embeds a pinned
`zoneinfo.zip` with `go:embed`, with its tzdata version (for example
`2026a`) stored beside it in the repo. PT reads the zone named by
`source.timezone` from that zip and loads it only through
`time.LoadLocationFromTZData`. It never calls `time.LoadLocation` and never
reads the host's zoneinfo or the `ZONEINFO` variable. A `source.timezone`
missing from the embedded zip makes `run.json` invalid (broken input, exit
1). The manifest records the pinned tzdata version. Moving to a newer tzdata
is a PT release, and its release notes say so.
Reason: a static binary on a minimal base may have no zoneinfo, and a
different tzdata version can move rows between days. Importing `time/tzdata`
only adds a fallback: in Go 1.27.4, `time.LoadLocation` first tries the
directory or zip named by `ZONEINFO` (`src/time/zoneinfo.go`, lines 676 to
690), then `loadLocation` tries the host's zoneinfo directories before the
embedded copy (`src/time/zoneinfo_read.go`, lines 531 to 552; the embedded
copy is tried at line 543). `time/tzdata` also exposes no version. A host's
tzdata could therefore move rows between days without the manifest showing
it.
Rejected: relying on `time/tzdata` or on the host's zoneinfo.

### 11 v1

v1's Java code moves to a `1.x` branch; `main` becomes v2. Tag `v1.0.3` and
the `io.github.pongelupe` artifacts on Maven Central stay. v2 uses new names,
so v1 users are not affected. The README says v1 is frozen and where it
lives. A `LICENSE` file (MIT, as v1's `pom.xml` declares; the repo has none
today) is added before v2's first release.
Reason: v1 users pin 1.0.3 and must not break. Rejected: rewriting v1 in
place under the same artifacts.

### 12 Later work

Trips and `stop_visits`: v1's steps ported onto v2's model, reading
`vehicle_locations` and `pt_position_extras` back as input plus a GTFS zip,
with tolerances in `run.json`; a minor version. The GeoParquet 2.0 default,
per the rule in §8. Quality flags stay the producer's.

**Vehicles not in service (D19).** Some feeds report vehicles that are
parked, off duty or not running a real trip. Earlier systems labelled such
trips "stale" after cutting and matching them, by the trip's coverage of the
shape, its duration and its spatial overlap with the shape. TIDES has no
stale label. A movement not in service is expressed by `trip_type`, whose
enum in TIDES v1.0
[`vehicle_locations.schema.json`](https://raw.githubusercontent.com/TIDES-transit/TIDES/v1.0/spec/vehicle_locations.schema.json)
holds `In service`, `Deadhead`, `Layover`, `Pullout`, `Pullin`,
`Extra Pullout`, `Extra Pullin`, `Deadhead To Layover`,
`Deadhead From Layover` and `Other not in service` (read 2026-12-09).
[`trips_performed.schema.json`](https://raw.githubusercontent.com/TIDES-transit/TIDES/v1.0/spec/trips_performed.schema.json)
has a `trip_type` field with the same enum (read 2026-12-09). In 2.0 such
positions are ordinary rows with `trip_type` null; nothing is removed.
Detecting them needs trips and GTFS shapes, so it belongs to the trips work,
as a `trip_type` value or a derived verdict table keyed by trip, never as a
separate dataset.
Reason: without trips and shapes, PT has nothing to judge a position against.
Rejected: removing such positions or publishing them as a separate dataset.

```mermaid
flowchart LR
    VL[(vehicle_locations)] --> T[pt run, trips<br/>v1 steps on v2 model]
    EX[(pt_position_extras)] --> T
    G[(GTFS zip)] --> T
    RJ[run.json<br/>with trip tolerances] --> T
    T --> TP[(trips_performed)]
    T --> SV[(stop_visits)]
    T --> M[manifest.json]
```

## Alternatives considered

| option | for | against | why not chosen |
|---|---|---|---|
| Keep Java-level plug points (v1's interfaces) | no rewrite of the plug model | every producer must be Java | PT is meant to be language-agnostic |
| CSV input | simple for producers | nulls and the `flags` array need a quoting convention | NDJSON carries both natively |
| Extra columns in `vehicle_locations` | one table to read | the package must point at a PT-made superset schema | `vehicle_locations` must pass the official TIDES schema |
| GeoParquet 2.0 as default now | newer standard | many readers fail on the native type (DuckDB pull request 19244) | default moves only by the §8 rule |
| Rust | the [`geoparquet` crate](https://crates.io/crates/geoparquet) 0.10.0 writes 1.1 with covering | pre-1.0 and changes often; zstd through a C binding complicates static builds | Go builds static binaries with pure-Go Parquet |
| Write outputs in place, delete on failure | no temporary directory | a crash leaves partial files | a rename on one filesystem is atomic (D17) |
| Probabilistic `ping_id` check (64-bit hashes only) | less memory | about 8 in a million valid runs fail at 17 million ids | the check must be exact (D18) |
| A separate dataset of stale vehicles | easy to drop | TIDES has no stale label; detection needs trips and shapes | `trip_type` or a verdict table keyed by trip, later (D19) |
| Java (v1's language) | v1's code reused directly | needs a JRE; parquet-java 1.18.2 needs hadoop-common and hadoop-mapreduce-client-core at runtime (not checked for this draft) | heavy runtime for a standalone tool |

## Consequences

- **Easier.** A producer or consumer in any language. Outputs that TIDES and
  GeoParquet tools can read and validate. A run checked from its manifest
  alone, whose input hashes show which inputs it used. An output directory
  that is complete or absent, never half-written (D17).
- **Harder.** A producer must write NDJSON in vehicle blocks and make stable
  `ping_id` values. A consumer must join two tables to get every field.
  PT writes the GeoParquet metadata itself, so its correctness rests on CI
  validation, not on a library.
- **Expensive to undo.** The input and output field names, once 2.0 is
  released: changing them is a new major version. The GeoParquet default:
  moving to 2.0 is a new major version.
- **Lost.** The optional bbox covering column. v1's Java API on `main`.
- **Memory.** Bounded by the largest vehicle block plus the set of `ping_id`
  values in the file (D18), not by the block alone. The spike measures the
  id set (open question 1).

## Adversarial review caveats

- **Round 1, 2026-12-09.** Verdict SOUND WITH FIXES. Every finding was
  fixed in this draft or decided by the author.
- **Round 2, 2026-12-09.** Verdict SOUND WITH FIXES. The reviewer's fixes
  that needed no decision are applied in this draft.
- **Decided after round 2.** How time zone data is loaded and versioned is
  decided by D20 (§10). JSON `null` and `""` in a required field, and which
  `ping_id` values enter the uniqueness set, are decided by D21 (§6). The
  optional package fields are decided by D22 (§7). No review item is still
  open.

## Open questions

Each needs an operator decision before the 2.0 contracts are frozen. Closed
questions keep their numbers, so references to them stay valid.

1. **Spike limits.** The spike's time limit and the container memory cap.
   Also open: the memory of the set of `ping_id` values (D18), measured on
   one real day.
2. **Geometry column.** Closed 2026-12-09 by D13 (§7, §8).
3. **Parquet resources in `datapackage.json`.** Closed 2026-12-09 by D13 and
   D16 (§7, §8).
4. **Extras schema URL.** Closed 2026-12-09 by D16 (§7).
5. **TIDES constraints outside the bad-record list.** Closed 2026-12-09 by
   D14 (§6).
6. **Memory of the `ping_id` check.** Uniqueness is file-wide, so the set of
   seen ids grows with the file, not the largest block. E.g. 3,000 vehicles ×
   5,760 positions is about 17 million ids, about 140 MB at 8 bytes per hash
   before overhead. Closed 2026-12-09 by D18 (§4, §6) for the method; the
   measurement stays open under open question 1.
7. **Timestamps.** Closed 2026-12-09 by D16 (§4, §7).
8. **Column types.** Closed 2026-12-09 by D16 (§7).
9. **"Writes nothing" on failure.** Closed 2026-12-09 by D17 (§6).
10. **Row order.** Closed 2026-12-09 by D16 (§4).
11. **Zero rows.** Closed 2026-12-09 by D16 (§7).
12. **`contract_version` and file shapes.** The format and the newer-minor
    rule are closed by D15 (§3). Still open: how the contract version
    relates to PT's release version, and the exact JSON shape of `run.json`
    (the nesting in §5 is illustrative).
13. **Manifest names.** Field names, the keys for other dates and rejection
    reasons, and whether "vehicles" counts input vehicles or vehicles with a
    row.
14. **TIDES recommended package fields.** Closed: `title` 2026-12-09 by D16
    (§7), from the source's title and the service date; `name`,
    `description`, `agency`, `ntd_id`, `contributors` and `maintainers`
    2026-12-09 by D22 (§5, §7).
