## Design

[[pytoktio2-high-level-architecture.png]]

## API Conventions

At present, the pytokio API is *not* stable and is subject to change.  That said, the basic API calls to load a dataset as a DataFrame are unlikely to change rapidly, as the functionality exists and development effort is being focused on new functionality, not refining API naming conventions.

In brief, 

- __stateful connectors__ are classes that wrap other stateful access mechanisms (MySQL, ElasticSearch, etc) and are not meant to be managed directly by pytokio users
- __stateless interfaces__ (getters, e.g., `hdf5.get_dataframe_from_time_range()`) are the most convenient way to get data of interest, and this may or may not implement the stateful API under the hood.
- __summarization__ API calls might be backend-specific and produce just high-level summary metrics (scalar quantities) that are easier to feed directly into large-scale correlation metrics