## Design

**NOTE** The following diagram is **OUT OF DATE**.  We have decided to merge _connectors_ and _grabbers_ into a single _connector_ entity.  Grabbers that used to return a dict are now represented by dict-derived classes.

[[pytoktio2-high-level-architecture.png]]

## API Conventions

At present, the pytokio API is *not* stable and is subject to change.

In brief, 

- __connectors__ are classes that wrap access mechanisms (MySQL, ElasticSearch, etc)
- __tools__ provide wrappers around __connectors__ that make using pytokio easier.  They may use site-specific configuration to simplify the process of knowing where to find specific data sources.