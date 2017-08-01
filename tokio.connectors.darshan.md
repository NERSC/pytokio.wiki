`tokio.connectors.darshan` defines the `Darshan` which is initialized with a path to a darshan log file and defines the following public methods:

- `Darshan.darshan_parser_base()` which populates the per-file records
- `Darshan.darshan_parser_perf()` which populates the `_perf` record with performance summary values
- `Darshan.darshan_parser_total()` which populates the `_total` record with aggregate file summary values

The `Darshan` class is derived from `dict` and contains the following structure:

- `header` which contains key:value pairs corresponding to each line in the header.  `exe` and `metadata` are lists; the other keys correspond to a single scalar value.
  - `compression`, `end_time`, `end_time_string`, `exe`, etc
- `counters`
  - modulename which is `posix`, `lustre`, `stdio`, etc
    - recordname which is usually the full path to a file opened by the profiled application _or_ `_perf` (contains performance summary metrics) _or_ `_total` (contains aggregate file statistics)
      - ranknum which is a string (`0`, `1`, etc or `-1`)
        - counternames which depends on the Darshan module defined by modulename above
- `mounts` which is the mount table with keys of a path to a mount location and values of the file system type