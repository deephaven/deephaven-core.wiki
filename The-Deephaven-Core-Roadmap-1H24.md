Our roadmap for the first half of 2024 is centered around Deephaven’s core usage patterns as (1) a UI framework for live data (and batch data, too), (2) a versatile query engine for live workloads in Python and Java, and (3) a live data pipeline utility.

Annotations:


| Mark  | Status |
| ------------- | ------------- |
| * | work not yet started  |
| :runner:  | work in progress  |
| :white_check_mark:  | work completed |
| :muscle: | stretch goal |
| :bulb:  | needs research |
| :yellow_circle: | particularly important |


# Project organization
We intend to release new versions of the project at the end of each month. At any time, deliveries intended for the subsequent two months should be found in the appropriate GitHub Milestone, respectively.


# Themes
Work will fall into the following categories:
* UI UX framework capabilities. (To be delivered in this deephaven-core project, as well as [web-client-ui](https://github.com/deephaven/web-client-ui), [plugins](https://github.com/deephaven/deephaven-plugins), [ipywidgets](https://github.com/deephaven/deephaven-ipywidgets) and other complementary projects.)
* Live ingestion.
* Data lake interoperability.
* Engine capabilities, Python interoperability.
* Client APIs and the “Barrage” wire protocol (as found in this repo and [github/barrage](https://github.com/deephaven/barrage).
* Gen-AI integrations



# UI UX framework

- [ ] :yellow_circle: :runner: MVP version of deephaven.ui, a complete framework for live dashboards and widgets.
   - [ ] :runner:  Integration of [React Spectrum](https://react-spectrum.adobe.com/) library of UI interactive and adaptive experiences.
   - [ ] :runner: A rich interface for client-side callbacks and interactivity.
   - [ ] :runner: Programmatic layouts via Python scripts.
<br/><br/>

- [ ] :yellow_circle: :runner: Ease-of-deployment related to Deephaven’s [plug-in infrastructure](https://github.com/deephaven/deephaven-plugins).
   - [ ] :runner: Deephaven’s integration with PlotlyExpress (“Deephaven Express”)
      - Integrate Deephaven’s smart-downsampler to line plots (- including real-time, ticking ones)
      - Comprehensive documentation of Deephaven Express, plotly. Matplotlib, seaborn, and Java plotting.

- [ ] :muscle: An interactive SQL UX (similar to the Python and Java Groovy exploratory and development IDEs provided today).

- [ ] :bulb: :yellow_circle: UI/UX for writing queries using natural language.
   - [ ] Slick integration of LLM-to-SQL utilities, leveraging Deephaven’s declarative Query Syntax Tree (QST) API and Apache Calcite.
   - [ ] GUI experiences for typing English and inheriting tables, plots, widgets, and visualizations that update in real time.
<br/><br/>

# Live ingestion

- [ ] :yellow_circle: Packaging of powerful, general-purpose abstractions for ingesting live data from a variety of sources.
- [ ] :runner: Live mapping of 1-to-N and streaming data with nested formats into live Deephaven tables. 
- [ ] :runner: Improved Kafka support: Payload coverage and performance.
- [ ] :runner: Improved JSON capabilities:
   - [ ] Support metadata and common _metadata files in Parquet (-- this supports adding partitions to Parquet).
   - [ ] :strong: :bulb: Integrate with Iceberg’s dynamic capabilities.
<br/><br/>

# Data lake interoperability
- [ ] :yellow_circle: :runner: Efficient reading of Parquet files from S3.
   - [ ] :yellow_circle: :runner: Continued Parquet feature coverage; predicate pushdown.
   - [ ] :yellow_circle: :bulb: Iceberg integration.
      - [ ] Metadata management.
      - [ ] Data cataloging and discovery.
<br/><br/>

# Engine capabilities & Python interoperability
- [ ] :yellow_circle: :runner: Multi-key indexes for batch and live data.
- [ ] :runner: A multi-dimensional integration with NumPy.
- [ ] Data exhaust utilities:
   - [ ] More elegant publishing of cell-, array-, and chunk-data to client applications.
   - [ ] General-purpose abstraction for streaming egress.

- [ ] :yellow_circle: Formula decomposition and improved parsing to accelerate the processing of UDFs.

- [ ] :yellow_circle: :bulb: Battle-hardening of the [deephaven.learn library](https://deephaven.io/core/pydoc/code/deephaven.learn.html) to support bidirectional support of live (real-time, updating) arrays into and out of NumPy, Torch, Tensor Flow, and RAG-related libraries.

- [ ] Increased concurrency for more sophisticated uses of Deephaven’s select() and where() operations.
<br/><br/>

# Deephaven's wire format & client APIs
- [ ] The JavaScript API:
   - [ ] Refactor the JS API’s Barrage subscription.
   - [ ] Better documentation of the JS API.
   - [ ] More examples of JS applications.

- [ ] Greater coverage of operating systems for the C++ API.
<br/><br/>

# Leading possibilities for the remainder of 2024
- [ ] Support for custom data types.
- [ ] 💡 Direct-from-CDC connector (without a Debezium translation).
- [ ] Support for multi-dimensional arrays for Python data science and Gen-AI-integrated use cases.
- [ ] 💡 Integration with RAG-frameworks to deliver Deephaven’s live arrays into best-of-breed, enterprise-grade “LLM-meets-proprietary-data-sets” solution.

The Deephaven team is excited by the strategic and tactical initiatives underway. Please help us imagine, design, and prioritize work by tracking our GitHub [milestones](https://github.com/deephaven/deephaven-core/milestones?direction=asc&sort=title&state=open), filing [issues](https://github.com/deephaven/deephaven-core/issues/new/choose), and communicating with us on [Slack](https://deephaven.io/slack).

Deephaven’s live dataframes offer unique, broad, and exciting capabilities at the intersection of modern data-driven workloads, analytics, and applications – particularly those driven by live, real-time data.
