## Design

The pytokio framework is composed of **connectors** and **tools**.

[[pytoktio2-high-level-architecture.png]]

**Connectors** interact with component-level characterization tools using each tool's native interface and data formats and translates these into semantically normalized data in standard Python data objects--dictionaries, Pandas dataframes, and numpy arrays.  Connectors are implemented as classes in the pytokio implementation.

**Tools** provide convenient abstractions and site-specific configuration to simplify the process of running TOKIO analyses.  These tools interact with connectors, combine their data, and present the results to upstream applications such as analysis tools or REST-based web services.  `tokio.tool` API calls strive to be stateless and return initialized connector objects or simpler data (dictionaries, lists, etc) where appropriate.

All connectors are able to serialize their in-memory representations of their data structures into files that can be fed back into connectors (e.g., to cache the results of expensive SQL queries of immutable data) or transferred elsewhere for offline analysis.  The specific serialized format for each connector varies, but they strive to use common, self-describing formats where possible.