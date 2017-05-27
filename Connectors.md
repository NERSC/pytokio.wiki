Connectors are stateful connections to metrics providers.  Each connector module has

1. a class that contains all of the state necessary to describe the underlying provider
    - `__init__()`
    - `__repr__()` - only `CraySDBProc` correctly implements this, but _all_ connectors should
    - `__enter__()` - not committed to keeping this, and it only exists for the `LMTDB` class
    - `__exit__()` - not committed to keeping this, and it only exists for the `LMTDB` class
    - `__die__()` - not committed to keeping this, and it only exists for the `LMTDB` class
    - `close()` - nominally a clean way to destroy the stateful connection
    - private and public methods as necessary
2. a `connect()` function - this just wraps the initialization of the connector's class.  I'm not keen on keeping this since some connectors (like `craysdb.py`) may contain multiple connectors (or something)

## Existing Connectors

Here are the connectors currently (as of May 26, 2017) implemented:

connector    | class         | derived from
-------------|---------------|----------------------------------
`hdf5.py`    | `HDF5`        | `h5py.File`
`lmt.py`     | `LMTDB`       | none (though relies on `MySQLdb`)
`craysdb.py` | `CraySDBProc` | `dict`