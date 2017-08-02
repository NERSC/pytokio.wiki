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

## Example Counter Values

### POSIX Module

- `BYTES_READ` and `BYTES_WRITTEN` - number of bytes read/written to the file
- `MAX_BYTE_WRITTEN` and `MAX_BYTE_READ` - highest byte written/read; useful if an application re-reads or re-writes a lot of data
- `WRITES` and `READS` - number of write and read ops issued
- `F_WRITE_TIME` and `F_READ_TIME` - amount of time spent inside write and read calls (in seconds)
- `F_META_TIME` - amount of time spent in metadata (i.e., non-read/write) calls

### Lustre Module
- `MDTS` - number of MDTs in the underlying file system
- `OSTS` - number of OSTs in the underlying file system
- `OST_ID_0` - the OBD index for the 0th OST over which the file is striped
- `STRIPE_OFFSET` - the setting used to define stripe offset when the file was created
- `STRIPE_SIZE` - the size, in bytes, of each stripe
- `STRIPE_WIDTH` - how many OSTs the file touches