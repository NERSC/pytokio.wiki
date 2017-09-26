Connectors are stateful connections to metrics providers.  Each connector module has a class that contains all of the state necessary to describe the underlying provider, and these connector classes must define, at minimum,

- `__init__()`
- `__repr__()`
- `save_cache()` - serialize the state of the object into a file that can be re-loaded later

Connector classes may optionally provide the following generic methods as well:

- `to_json()` - serialize the state of the object into a json string
- `to_dataframe()` - convert the state of the object into a dataframe
- `cache_file=...` as an optional argument to `__init__()` to re-load the product of the `save_cache()` method

## Existing Connectors

Here are the connectors currently (as of September 26, 2017) implemented:

connector           | class           | derived from
--------------------|-----------------|----------------------------------
`craysdb.py`        | `CraySdb        | `dict`
`slurm.py`          | `Slurm`         | `dict`
`cachingdb.py`      | `CachingDb`     | none
`darshan.py`        | `Darshan`       | `dict`
`nersc_lfsstate.py` | `NerscLfsState` | `dict`
`nersc_isdct.py`    | `NerscIsdct`    | `dict`
`nersc_jobsdb.py`   | `NerscJobsDb`   | `tokio.connectors.CachingDb`
`hdf5.py`           | `Hdf5`          | `h5py.File`
`lmt.py`            | `LmtDb          | none (this is changing to `CachingDb`)
`nersc_bb.py`       | `NerscCollectd` | none (this connetor will be deprecated)