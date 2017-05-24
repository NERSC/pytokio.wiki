# pytokio

## Getting Started

The [examples subdirectory](../../blob/master/examples/) will contain Jupyter notebooks that demonstrate the basics of using the pytokio API to retrieve data.  Because pytokio uses existing data sources, **these notebooks must be run on a system that has access to the data source(s) you want**.  Specifically,

- NERSC's Lustre data stored in HDF5 is saved to the NERSC Global File System, so accessing it requires access to an NGF mount (e.g., from https://jupyter.nersc.gov/)
- The job accounting and diameter data relies on Slurm accounting database access via the `sacct` command.  Thus, it must be run from a system that can run `sacct -j 12345` and get the correct job information for job `12345`.

## Design

[[pytoktio2-high-level-architecture.png]]

## API Conventions

TBD

## Contributing

Please don't commit directly to master.  Instead, make a branch of the form `yourname/yournewfeature` and issue a pull request so that a second party can review your changes.