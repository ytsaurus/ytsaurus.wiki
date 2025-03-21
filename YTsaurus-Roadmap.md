

## Master & Cypress
- [ ] Sequoia: Cypress metadata in Dynamic Tables.
- [ ] S3 Support as a Medium: Introduce S3 support as a storage medium, expanding storage flexibility and options.
- [ ] Develop support for time zones in the YTsaurus type system.
- [ ] Delta lake
- [ ] Row Level Security

## Scheduler
- [X] Support for ACO in Operations (24.2)
- ???

## MapReduce
- [ ] **API for Modifying Operation Parameters**: Develop an API that allows for the modification of operation parameters during execution, enhancing flexibility and control over dynamic operations.
- [ ] Shuffle service
- [ ] **Inter-Cluster Bandwidth Limiting Mechanism**: Develop a mechanism to limit inter-cluster bandwidth during operations to optimize network resource usage and prevent overloads.
- [ ] **IO Scheduler**: Implement an IO scheduler to optimize input/output operations, improve resource allocation, and enhance overall system performance.

## Queues
- [ ] Support for Kafka proxy
- [ ] Debezium integration
- [ ] Implement exactly once write semantics for YT queues

## Dynamic Tables
- [ ] **Seamless Tablet Migration **: Develop and implement a protocol for seamless tablet migration to prevent memory and load imbalances on nodes. The goal is to minimize downtime to a few seconds by maintaining dual copies of tablets with consistent write support during migration. This includes achieving zero-downtime migration, implementing resharding, and devising a strategy for supporting write retries, potentially initiating development in this area.
- [ ] **Dynamic Table Backups Enhancement **: Improve the stability and usability of native backups for dynamic tables, addressing existing issues. 
- [ ] Remote copy support
- [ ] Bundle Controller available in OS
- [ ] **Versioned Select/Map-Reduce/Lookup**: Ensure data timestamps are preserved during significant table alterations via map-reduce operations to maintain TTL-based row deletions and support user-specific logic relying on native YT timestamps. This includes enabling different methods to read and write data with timestamps (select-rows, lookup-rows, map-reduce). 
- [ ] **Display Dynamic Table Errors in YT Interface**: Implement an interface feature to display errors from dynamic tables with a selectable time range. The initial version is almost ready, and in the upcoming semesters, we will evaluate its performance and incorporate new error types.
- [ ] **UDF Development**: Enable support for YQL UDFs in dynamic tables, allowing users to leverage existing UDFs. The execution engine will utilize WebAssembly technology to ensure adequate isolation for running arbitrary code.
- [ ] **Secondary Indexes**: 
  - Integrate existing secondary indexes into the ORM.
  - Address technical debt on the master related to Sequoia support.
- [ ] Chaos




## Query Tracker
- [X] Support for SparkSQL in Query Tracker
- [ ] CHYT integration: support for multiple queries
- [X] Autocomplete of paths and function names
- [X] Added execution progress and timeline tracking in UI
- [X] Enabled file upload support


## CHYT
- [ ] Improvments in YT transaction support
- [ ] Update ClickHouse version to 24.8

## YQL
- [ ] Support for DQ integration
- [X] Introduced new UDFs in the Open Source version (?)

## CLI & APIs
- [ ] Support of https in python and CLI
- [ ] Support for descending sort order in python SDK
- [ ] Add retries on write in Python dataclass-api
- [ ] Support for  BigDate and BigTimestamp types
- [ ] **Go Diagnostic Tools**: Enhance logging, tracing, and metrics for better diagnostics.
- [ ] **RPC Security in Go SDK**: Explore RPC encryption for enhanced security.
- [ ] **RPC Streaming in Go SDK**: Evaluate and potentially implement RPC streaming.
- [ ] **Complex Type Interoperability in Go SDK**: 
- [ ] **Skiff Support in Go SDK**: Integrate Skiff into supported operations.
- [ ] **Queue Handling in Go SDK**: Add capabilities to work with queues.

## Microservices
- [ ] Open Source Release of Resource Usage: Provides visibility into account resource consumption.
- [ ] Open Source Release of Access Log Viewer: Enables viewing of all operations on objects in the UI.

## Other
- [ ] Airflow provider





---

## UI
- [X] Improvements on the ACL page: filters and ability to manage ACL from UI
- [X] Support for Graphana dashboard links in UI
- [X] Improvements in the queue and consumer objects representation
- [X] CHYT clique pages
    - [X] Ability to see all CHYT cliques on the cluster
    - [X] Ability to create CHYT clique from the UI
    - [X] Ability to manage ACL of clique from UI
- [ ] Queries page
    - Syntax highlighting
    - Support for autocomplete of paths and function names
    - Visualization of progress bar for YQL queries
    - Show statistics for YQL queries
    - Support for adding files and improvments of settings dialog
    - Enhancement of tutorials
- [ ] New dashboard page - flexible cards which allows you to customize dashboard at your own needs
- [ ] New page for dynamic table and bundle diagnostics


---
## K8s-operator
- [ ] Support of update scenario through snapshots and deleting tablet cells
- [ ] Support of some cluster reconfiguration scenarios (change volume mounts, instances count, etc)
- [+] Ability to configure logs in Ytsaurus spec
- [ ] Logs rotation
- [+] Ability to create instance groups of proxies with different specification
- [ ] Ability to create instance groups of nodes with different specification
- [ ] Namespace-scoped deploy mode
- [ ] Support of the porto job environment
- [ ] Release SPYT as a separate CRD
- [ ] Automated end-to-end tests
- [ ] Timbertruck Support for YTsaurus Log Delivery: Implement support for timbertruck to facilitate the delivery of YTsaurus logs into YTsaurus queues.