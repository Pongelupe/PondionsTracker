# PondionsTracker

A program that turns a file of vehicle positions into TIDES tables for one source and one service day.

## Language

**Position**:
One report of where one vehicle was at one moment, as a line of the positions file. It carries a `ping_id`, a vehicle, a timestamp and a latitude and longitude.
_Avoid_: entry, ping, record

**Producer**:
The program that prepares PondionsTracker's input directory: the positions file and `run.json`. It may be written in any language.
_Avoid_: provider, collector, client

**Consumer**:
The program that uses the files in PondionsTracker's output directory. It may be written in any language.
_Avoid_: client, downstream, reader

**Run**:
One execution of PondionsTracker over one input directory, for one source and one service day, producing one output directory.
_Avoid_: execution, batch, invocation

**Service day**:
The one date a run covers, given in `run.json`. A position belongs to it when the local date of its timestamp, in the source's time zone, is that date.
_Avoid_: day, operating day, date window

**Row**:
A position that a run accepted into the output tables: it is valid and belongs to the service day. Every other position is counted, not written.
_Avoid_: record, entry, line

**Contract**:
A versioned description of one file PondionsTracker reads or writes, together forming its only public interface. A breaking change to any contract is a new major version.
_Avoid_: API, interface, plug point

**Manifest**:
The `manifest.json` file a run writes last, listing the inputs, the output files and the counts. Its presence means the output directory is complete.
_Avoid_: receipt, index, summary

**Extras**:
The `pt_position_extras` table: one table row for each row (a position the run accepted), keyed by `location_ping_id`, holding the position fields TIDES has no column for.
_Avoid_: extensions, side table, metadata

**Vehicle block**:
All positions of one vehicle in the positions file, which must appear together as one contiguous sequence of lines. A line whose `vehicle_id` is missing (absent, `null`, `""`, `NA` or `NaN`) neither starts nor ends a vehicle block.
_Avoid_: group, chunk, partition

**Source**:
The origin of the vehicle positions in a run, such as one city's real-time system, described in `run.json` by an id, a title, an optional description, a time zone, licenses, an attribution and a URL.
_Avoid_: provider, agency, feed

**Bad record**:
A position that fails a check on its own values, such as a missing required field (absent, `null`, or for a string field `""`, `NA` or `NaN`), a value out of range or a timestamp with an offset other than `Z`. It is not a row and is counted under the first check it fails, in the fixed order of the HLD's bad-record table; the manifest counts bad records as `rejected`. The checks run before the service-day check, so each position is counted once.
_Avoid_: invalid row, error

**Broken input**:
Input that fails the whole run, such as a line that is not a JSON object, a field of the wrong JSON type, an unknown field, a repeated `ping_id` (a missing `ping_id` is a bad record and is not checked for repeats) or a newer minor `contract_version`.
_Avoid_: bad record, corrupt file, error
