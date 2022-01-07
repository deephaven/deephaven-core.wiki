Our 2022 roadmap is centered around Deephaven’s core usage patterns as (1) a leading solution for working with real-time data (alone and with periodically-updating or static loads), (2) ELT (or as a link in ETL) of streams and batches at scale, and (3) an evolving peer-to-peer network of “streaming-table” publishers and consumers.

It contemplates development over the next 12-24 months.  As the community engages (on [GitHub](https://github.com/deephaven/deephaven-core/discussions), [Gitter](https://gitter.im/deephaven/deephaven), [Twitter](https://twitter.com/deephaven), [Reddit](https://www.reddit.com/user/DeephavenDataLabs/)), evolving its interests and priorities, we will update the roadmap accordingly.  Further, some themes or intentions relate to research.  The result of those efforts may add or remove topics from the roadmap.

We will follow VS Code's choices for annotations:

| Mark  | Status |
| ------------- | ------------- |
| * | work not yet started  |
| :runner:  | work in progress  |
| :white_check_mark:  | work completed |
| :muscle: | stretch goal |
| :bulb:  | needs research |
| :yellow_circle: | particularly important |


# Project organization
We intend to release new versions of the project at the end of each month. At any time, deliveries intended for the then-subsequent two months should be found in the appropriate GitHub Milestone, respectively.  

The itemization below is by category. Within a particular generation of a theme, the ordering represents relative priority and possible chronology. 


# Themes
Work will fall into the following categories: 

* General ease of use.
* Query engine capabilities.
* Python, AI, ML, and Data Science integrations and tooling.
* UI/UX features. (To be released in this project or web-client-ui.)
* Data sources and sinks.
* Client APIs.
* “Barrage” wire protocol.


# General ease of use

- [ ] :yellow_circle: Provide Deephaven as a library to be integrated naturally into Python clients.  

- [ ] :yellow_circle: Support Jupyter-Deephaven interoperability. 
   - [ ] :yellow_circle: Make using Jupyter as a Deephaven Python-client easy.
   - [ ] :yellow_circle: Support use of Deephaven library for server experience in Jupyter.
   - [ ] Integrate Deephaven (Barrage) widgets in Jupyter client- and as-a-library experiences.
   - [ ] Ensure users can use the Jupyter Console experience productively with Deephaven (including widget use).  
<br/><br/>

- [ ] :yellow_circle: Improve the development experience.
   - [ ] Improve the language server for embedding query strings -- in support of improved auto-complete.
   - [ ] Provide easy ability to publish jars.
   - [ ] :bulb: :yellow_circle: Research and deliver a first-class integration with VS Code.
   - [ ] :bulb: Research and deliver a first-class integration with PyCharm.
   - [ ] :bulb: Research and deliver a first-class integration with IntelliJ.
      - [ ] Understand relevance for IntelliJ IDEA database integration for Deephaven users.   
   - [ ] Provide a framework for unit testing DH scripts and code.
<br/><br/>

- [ ] Dev-rel: Host training notebooks on Colab.
<br/><br/>

- [ ] Enhance “app-mode” capabilities.
<br/><br/>

- [ ] Improve developers' ability to deliver updating data to the server:
   - [ ] Write a QST-wrapper that provides single-row-oriented publishing using the input-table API.
   - [ ] Improve StreamPublisher chunk-oriented interface.
   - [ ] Dev-rel: Provide examples and implementation-guidance related to the stream-utility that consumes chunks and employs the stream-to-table adapter (using Kafka-ingestion-styled code).
<br/><br/>

- [ ] :runner: Make DH-tables-via-Barrage publishers very simple to create:
   - [ ] :runner: Provide a simple script that accesses a data source and publishes it for remote consumers:
      - [ ] For static sources, from Parquet, CSV, Orc, etc.
      - [ ] Dev-rel: Create a plug-in for publishing a CSV or Parquet file from S3 or Google Cloud.
      - [ ] For dynamic sources, from DH applications, Kafka, RedPanda, CDC.
   - [ ] :runner: Enhance the implementation to designate the API calls that are permitted via clients (filter, sort, custom columns, etc.)
   - [ ] Provide analytics interface for resource consumption of simple data-publishing servers.
<br/><br/>

- [ ] :runner: Dev-rel:  Support instances of Deephaven-as-a-public-publisher of table data to (i) serve as an example, and (ii) provide value to chosen vertical(s).

- [ ] Make DH-tables-via-Barrage consumers very simple to create:
   - [ ] Provide a web-frame with a DH table that can be simply configured to provide viewports of a configured, accessible table.
   - [ ] Provide a web-frame with an interactive DH-plot that can be simply configured to connect to a server.
   - [ ] Provide simple QST table as (i) remote, and/or (ii) stream consumer.
   - [ ] Support authentication in simple clients.
   - [ ] Support access controls from simple clients.

- [ ] :runner: Deployment and distribution.
   
   - [ ] :runner: Support straight-forward non-Dockerized, Envoy-independent builds.
      - [ ] Support “secure sockets” over Jetty.
      - [ ] Provide wheel-building for various platforms, and Python versions.
   - [ ] Other deployment-related items.
      - [ ] Expand jar distribution.
      - [ ] Provide a thin-jar for communicating with dynamic tables off the wire.
<br/><br/>

- [ ] Streamline the production of a custom Java server application (by a user).
   - [ ] Make dagger modules more reusable so Java apps can start things their own way.
   - [ ] Support run-and-done use cases that dump derived output to a sink.
<br/><br/>

- [ ] :bulb:Research, design, implement multi-node concurrency and map-reduce workflows.

- [ ] :bulb:Research, design, implement Deephaven-as-a-cloud-service.

- [ ] Improve errors, generally, and their translation in Python, specifically.
<br/><br/><br/>

# Query Engine Capabilities

- [ ] :runner: Rewrite the primitives library. 

- [ ] Continue investing in table operations’ engineering:
   - [ ] :runner: Improve performance of static operations:
      - [ ] :runner: Aggregations.
      - [ ] :runner: Multi-column sort.
      - [ ] Select() and update().
      - [ ] NaturalJoin(), leftJoin()
   - [ ] :runner: Improve performance of update operations.
      - [ ] :runner: Aggregations.
      - [ ] :runner: Multi-column sort.
      - [ ] Select() and update().
   - [ ] Add an updateBy() operation – static and incremental. 
   - [ ] Support outerJoin() – static and incremental.
   - [ ] Multi-threading:
      - [ ] Provide multi-threaded where().
      - [ ] :runner: Provide multi-threaded update().
      - [ ] :bulb:Research using fetching and initializing the Python globals in a GIL-safe way to avail Python users of concurrent operations.
<br/><br/>

- [ ] :yellow_circle: Support smart-keys to enable tableMaps() and popular aggregated structures:
   - [ ] Enhance Query Syntax Tree (“QST”) to support smart-key structures.
   - [ ] Plumb through tree tables.
   - [ ] Plumb through aggregated tables and roll-ups.
   - [ ] Plumb through pivot tables. 
<br/><br/>

- [ ] :bulb:Research replacing the Java array implementation of chunks with Apache Arrow ValueVectors instead as a POC.
<br/>

- [ ] :runner: Complete support for recent Java versions.

- [ ] Improve support for data types as it relates to popular open formats.
   - [ ] Support a decimal(precision, scale) "proper" type (# 1734).
   - [ ] Visit “Date”, “Time”, and “Duration” types to ensure maximum compatibility with open formats; contemplate time as nanos, improve local time.
   - [ ] Support “Half-Float” 2-byte floating point type as defined by the IEEE 754 extension.
   - [ ] Support “unsigned x {short, int, long}” types.
   - [ ] :bulb:Research the implications of supporting nulls as a separate Index (rowset) (# 1733).
<br/><br/>

- [ ] Dev-rel: Provide examples related to atomicity and transactions….. i.e. reconstruct consistent states for synchronizing tables when correlated sequence numbers do not exist.
<br/>

- [ ] Parameterized (on-demand) queries. 
   - [ ] Support URI-format that is higher level than a Barrage ticket in support of parameterized queries.
   - [ ] Extend app-mode to support parameterized queries and remote URI-calls.
<br/>

- [ ] Support popular authentication technologies.

- [ ] Support access controls in the engine once Barrage supports it in the API.

- [ ] Improve functions for easily analyzing query performance; i.e. performanceOverview(). 

- [ ] Contemplate efforts to align Deephaven software with core technology innovations:
   - [ ] Explore alternative bytecode-generation strategies.
   - [ ] Investigate a GraalVM compilation option.
<br/><br/><br/>


# Python, AI, ML, and Data Science Capabilities

- [ ] :runner: Improve server-side Python table-interface to be more native and extendable.
   - [ ] Release already-developed improvements.
   - [ ] Refactor away the TableTools module.
<br/><br/>

- [ ] :yellow_circle: :runner: Provide dockerized versions of Deephaven packaged with Python AI libraries.
<br/>

- [ ] Improve Python formula interface
   - [ ] Address mismatch between Java and Python in terms of syntax and errors.
   - [ ] Amortize and chunk to improve performance of formulas.
   - [ ] Make Java collections iterable in Python.
<br/><br/>

- [ ] Other Python workflow items
   - [ ] Support Python debuggers.
   - [ ] Allow users to save and load tables with pickled Python.
   - [ ] Enable query scope variables to work inside Python packages.
<br/><br/>

- [ ] :runner: Improve deephaven.learn to make AI real-time easier.
   - [ ] Restore Python tooling related to deephaven-learn.

- [ ] :runner: Assign and manage Tensors more elegantly.

- [ ] Tidy and extend the NumPy-integration.
   - [ ] Visit mapping of NumPy to Java types.
   - [ ] Provide NumPy array support in ungroup(). 
<br/>

- [ ] Increase coverage of AI library integration tests.


# UI/UX and JS-API Features

- [ ] :runner: Deliver UI-driven table conditional formatting.

- [ ] :runner: Support and evolve a Plug-In framework.
   - Enable users to deliver enhanced functionality server-side.
     - [ ] Rendering matplotlib as a first example.
     - [ ] Render seaborn.
     - [ ] Contemplate extensions for ggplot, etc.; potentially via new contributors.
   - Enables users to extend UI capabilities, outright or as coupled with server-side Plug-Ins.
     - [ ] Support App-level Plug-Ins.
     - [ ] Support Dashboard-level Plug-Ins.
     - [ ] Support Table-level Plug-Ins.
<br/><br/>

- [ ] :yellow_circle: Deliver widgets
   - [ ] Write software to support widgets that are (i) natively Barrage tables, (ii) deployable independent of server-side code, (iii) plumbed for easy development by the community, and (iv) able to be nicely embedded in third party applications.
   - [ ] Release the Deephaven table and plot widgets as first examples.
   - [ ] Add to the suite of available widgets.  
<br/><br/>

- [ ] :yellow_circle: :runner: Implement and extend Playwright testing suite.

- [ ] :yellow_circle: Render Pandas with full table-interactions in web UI.

- [ ] Research more native plotting and visualization integrations to avail users of even greater flexibility:
   - [ ] Plot.ly
   - [ ] D3
<br/><br/>

- [ ] :yellow_circle: :runner: Support plotBy() (-- i.e. UI-driven keyed filtering for plots).

- [ ] :yellow_circle: Research improved dashboarding experiences:
   - [ ] Consider a Deephaven builder API to provide declarative development of widgets, layouts, input and parameterized-query experiences. 
   - [ ] :bulb: Potentially integrate with Dash or Streamlit.
<br/><br/>

- [ ] Provide API support and UI integration for authentication.

- [ ] Support rendering of scripted aggregation views:
   - [ ] Deliver tree tables.
   - [ ] Deliver roll-ups.
   - [ ] Design and implement rendering programmatically-created pivot tables.
   - [ ] Support creation of pivot tables from the web UI. 

- [ ] :bulb: Research dashboard and website builder workflows (a la R-Shiny).
<br/><br/><br/>

# Client APIs and the DH-gRPC-API

- [ ] Invest in client workflows generally:
   - [ ] Improve set of control features for clients to impose on DH server.
   - [ ] Support debugger workflows, breakpoints.
   - [ ] Ensure auto-complete is smooth for client libraries in remote IDEs.
<br/><br/>

- [ ] Java
   - [ ] Improve packaging and deployment.
   - [ ] Improve experience of delivering the UpdateGraphProcessor (-- the updating, Barrage client) model into Java clients.
<br/><br/>

- [ ] C++
   - [ ] :runner: Support getting updating data from a DH server; doExchange().
   - [ ] :runner: Support delivering updating data to a SH server; doPush().
   - [ ] Provide client-R integration of snapshotted tables-to/from-R-data frames using C++.
<br/><br/>

- [ ] Python
   - [ ] Wrap C++-client for doPush() and doExchange().
   - [ ] Continue to evolve the client experience to emulate the Python server experience.
<br/>

- [ ] :muscle: Consider other language APIs.
   - [ ] Prototype of Julia client API.
   - [ ] Prototype of Rust client API.
   - [ ] Prototype of Go client API.
   - [ ] Prototype of server-side R.
<br/><br/><br/>


# Data Sources and Sinks

- [ ] :runner: Accelerate CSV and other file reading and parsing.

- [ ] :yellow_circle: Expand use cases for URI-driven data access and ingestion using DH’s resolve() library.

- [ ] Integrate with SQL warehouses:
   - [ ] :yellow_circle: Read ODBC/JDBC support.
   - [ ] CDC ingestion.
   - [ ] Write ODBC/JDBC support.
   - [ ] DevRel: Example Debezium integration.
<br/><br/>

- [ ] Improve the Kafka integration
   - [ ] DevRel: Document Deephaven worker-to-worker with Kafka.
   - [ ] Ingest: Windowing on append-ingestion (#1054).
   - [ ] Improve Avro integration:
      - [ ] Support nested Avro data structures.
      - [ ] Provide direct-to-chunk ingestion for Avro (#1040).
      - [ ] Support Arrays in Avro schemes (#994).

   - [ ] Other consume-Kafka improvements:
      - [ ] Key/value marker interface (#1037).
      - [ ] In-memory SymbolTableSource to improve enum and reduce duplication overhead. (#1236).
      - [ ] Enforcement of stream assumptions and attributes on ingest (#1322).
      - [ ] Improved error handling (#1025).

   - [ ] Support Kafka-exhaust of POJOs.
<br/><br/>

- [ ] Refine the Parquet integration
   - [ ] Support nested definitions and complex types.
   - [ ] Custom-form indexes.
   - [ ] Reading:  Support predicate pushdown related to (i) metadata per partition; and (ii) indexes and groups.
   - [ ] Writing: Write multiple partitions with proper tooling (#958).
   - [ ] Writing: Beef up encoding statistics (#949).
<br/><br/>

- [ ] Arrow and Flight
   - [ ] Static data: doGet() and doPut() supported from Deephaven IDE.
   - [ ] Dynamic data: doPush() and doExchange() supported from Deephaven IDE.
   - [ ] :bulb: Support on-disk, persisted Arrow.
<br/>

- [ ] :bulb: Deliver In-line, real-time persistence.
   - [ ] DevRel:  Document snapshot writing to Kafka and Parquet.
   - [ ] Research append-only persistence:
      - [ ] Consider designs for one-time persistence of input tables.
      - [ ] Consider designs for chunked persistence, using Parquet partitions or Arrow chunks. 
      - [ ] Consider key-value persistence of append-only tables.
   - [ ] Support replay from checkpoints.
   - [ ] Research, design, and potentially implement proper real-time persistence, using open formats, with spills and robust recovery in mind.
   - [ ] Consider CDN-like models that leverage key-value engines as a backing store, and allow passing huge data, and updates thereof, to the edge.
<br/><br/>

- [ ] Other data source and sinks:
   - [ ] Streaming:
      - [ ] AWS pub-sub.
      - [ ] Google pub-sub.
      - [ ] Solace.
      - [ ] Confluent queues.
<br/>

   - [ ] Batch and hybrids:
      - [ ] :yellow_circle: Orc.
      - [ ] Iceberg.
      - [ ] Delta lakes (-- integration with commercial offerings). 
      - [ ] Apache Kudu.
      - [ ] Spark dataframes.
<br/>

   - [ ] Platforms:
      - [ ] Confluent Platform.
      - [ ] Databricks Lakehouse.
      - [ ] AWS.
      - [ ] GCP.
      - [ ] Azure.
      - [ ] Dremio Lakehouse.
<br/><br/><br/>

# “Barrage” Wire Protocol

- [ ] :runner: Devrel: Document examples of Deephaven worker-to-worker use cases and example implementations, using Barrage.
- [ ] :yellow_circle: :runner: Support Deephaven-extensions via Barrage.
- [ ] Make stream-table semantics available directly via Barrage.

- [ ] Extend (non-Java) data types supported by Barrage.
- [ ] Make a publicly-available performance-measurement suite for Barrage.
<br/><br/>

- [ ] :yellow_circle: Contribute to Arrow Flight:
   - [ ] :runner: Deliver the schema-evolution code as to Arrow Flight.
   - [ ] Deliver column-backed implementation to Arrow Flight.
<br/><br/>

- [ ] :yellow_circle: Provide flow control for the Barrage API.
- [ ] Worker-to-worker table and update communications via Barrage
- [ ] Govern access control to raw and derived data via Barrage:
   - [ ] At the source level
   - [ ] At the table level
   - [ ] At the row level
<br/><br/>

- [ ] Consider having Barrage replay support remote replication, allowing Deephaven to serve as a caching layer for a key-value store.
