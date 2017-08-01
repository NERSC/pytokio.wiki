## Design

**NOTE** The following diagram is **OUT OF DATE**.  We have decided to merge _connectors_ and _grabbers_ into a single _connector_ entity.  Grabbers that used to return a dict are now represented by dict-derived classes.

[[pytoktio2-high-level-architecture.png]]

## API Conventions

At present, the pytokio API is *not* stable and is subject to change.  That said, the basic API calls to load a dataset as a DataFrame are unlikely to change rapidly, as the functionality exists and development effort is being focused on new functionality, not refining API naming conventions.

In brief, 

- __stateful connectors__ (__connectors__) are classes that wrap other stateful access mechanisms (MySQL, ElasticSearch, etc) and are not meant to be managed directly by pytokio users.
- __stateless interfaces__ (__grabbers__) provide functions that directly access data sources and return data without maintaining any state.  
- __summarization__ API calls might be backend-specific and produce just high-level summary metrics (scalar quantities) that are easier to feed directly into large-scale correlation metrics.
- the __tools__ API is the "easy," user-facing API that combines site-specific information about where different sources of data are stored with connectors and grabbers to provide simple, high-level data access calls

Let's take a look at a few examples.

- Accessing Lustre server-side data
    - The __connector__ API provides an `HDF5` class which is derived from the `h5py.File` class.  It can be used to extract datasets from HDF5 files, but has no knowledge of anything outside of one specific file.
    - The __grabber__ API does not exist for `HDF5`
    - The __tools__ API provides tools to convert broad time ranges, which may span multiple HDF5 files, into dataframes
- Determining job topology
    - The __connector__ API provides a `CraySDBProc` class which does several things:
        - it loads the Cray SDB processor table into memory via either the `xtd2proc` command or a cached copy of this table
        - it then behaves as a dictionary that is keyed by the node id (nid) and contains key-value pairs pertaining to that node
    - The __grabber__ API provides the `slurm` grabber, which issues a `sacct -j` command to find the node list for a job
    - The __tools__ API provides the `tools.topology` package which
        - retrieves the nodelist for a specific Slurm jobid from the `slurm` grabber
        - retrieves the node positions from the `CraySDBProc` class 
        - finds the position of each node used by a slurm job and calculates its center of mass

In general,

- if a data source is probed by simply issuing a subprocess, parsing its output, and returning a few scalar values, it should be a __grabber__
- if a data source is probed by establishing a stateful connection over which queries are issued, it should be a __connector__
- if a data source requires loading an entire file into cache and then querying that cache, it should _probably_ be a __connector__.  As of June 2017, there are a few grabbers that violate this.
    - `darshan` should probably be a connector that loads and caches a darshan log, like the HDF5 connector
    - `nersc_lustate` should also probably be a connector
    - `nersc_jobsdb` should also probably be a connector
- if an imperative function requires accessing multiple data sources _or_ multiple files from the same data source, it should be implemented as a __tool__
- if a function knows anything about how data files are stored on a site-specific file system, it should be implemented as a __tool__.  All site-specific configurations should be restricted to tools.
    - For example, HDF5 files at NERSC are stored in `/global/project/projectdirs/pma/www/daily`, so any function that needs to know how to find an HDF5 file corresponding to a specific date should be a tool, not a connector or grabber
    - Darshan logs at NERSC are stored in `/global/cscratch1/sd/darshanlogs`, so any function that needs to know how to find a specific Darshan log should be a tool