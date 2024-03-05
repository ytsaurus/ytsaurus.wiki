YTsaurus 23.2 release notes:


### Scheduler

Many internal changes driven by developing new scheduling mechanics that separate jobs from resource allocations at exec nodes. These changes include modification of the protocol of interaction between schedulers, controller agents and exec nodes, and adding tons of new logic for introducing allocations in exec nodes, controller agents and schedulers.

List of significant changes and fixes: 
  - Optimize performance of scheduler's Control and NodeShard threads.
  - Optimize performance of the core scheduling algorithm by considering only a subset of operations in most node heartbeats.
  - Optimize operation launch time overhead by not creating debug transaction if neither stderr or core table have been specified.
  - Add priority scheduling for pools with resource guarantees.
  - Consider disk usage in job preemption algorithm.
  - Add operation module assignment preemption in GPU segments scheduling algorithm.
  - Add fixes for GPU scheduling algorithms.
  - Add node heartbeat throttling by scheduling complexity.
  - Add concurrent schedule job exec duration throttling.
  - Reuse job monitoring descriptors within a single operation.
  - Support monitoring descriptors in map operations.
  - Support filtering jobs with monitoring descriptors in `list_jobs` command.
  - Fix displaying jobs which disappear due to a node failure as running and "stale" in UI.
  - Improve ephemeral subpools configuration.
  - Hide user tokens in scheduler and job proxy logs.
  - Support configurable max capacity for pipes between job proxy and user job.

### Queue Agent

Aside small improvements, the most significant features include the ability to configure periodic exports of partitioned data from queues into  static tables and the support for using replicated and chaos dynamic tables as queues and consumers.

Features: 
- Support chaos replicated tables as queues and consumers.
- Support snapshot exports from queues into static tables.
- Support queues and consumers that are symbolic links for other queues and consumers.
- Support trimming of rows in queues by lifetime duration.
- Support for registering and unregistering of consumer to queue from different cluster.

Fixes:
- Trim queues by its `object_id`, not by `path`.
- Fix metrics of read rows data weight via consumer.
- Fix handling frozen tablets in queue.

### Proxy
Features:
- Add ability to call `pull_consumer` without specifying `offset`, it will be taken from `consumer` table.
- Add `advance_consumer` handler for queues.
- Early implementation of `arrow` format to read/write static tables.
- Support type conversions for inner fields in complex types.
- Add new per user memory usage monitoring sensors in RPC proxies.
- Use ACO for RPC proxies permission management.
- Introduce TCP Proxies for SPYT.
- Support of OAuth authorisation.

Fixes:
- Fix returning requested system columns in `web_json` format.


### Dynamic Tables
Features:
- DynTables Query language improvments:
    - New range inferrer.
    - Add various SQL operators (<>, string length, ||, yson_length, argmin, argmax, coalesce).
- Add backups for tables with hunks.
- New fair share threadpool for select operator and network.
- Add partial key filtering for range selects.
- Add overload controller.
- Distribute load among rpc proxies more evenly.
- Add per-table size metrics.
- Store heavy chunk meta in blocks.


### MapReduce

Features:
- RemoteСopy now supports cypress file objects, in addition to tables.
- Add support for per job experiments.
- Early implementation of CRI (container runtime interface) job environment & support for external docker images.
- New live preview for MapReduce output tables.
- Add support for arrow as an input format for MapReduce.
- Support GPU resource in exec-nodes and schedulers.

Enhancements:
- Improve memory tracking in data nodes (master jobs, blob write sessions, p2p tracking).
- Rework memory acccounting in controller agents.

### MapReduce

Features:
- RemoteСopy now supports cypress file objects, in addition to tables.
- Add support for per job experiments.
- Early implementation of CRI (container runtime interface) job environment & support for external docker images.
- New live preview for MapReduce output tables.
- Add support for arrow as an input format for MapReduce.
- Support GPU resource in exec-nodes and schedulers.

Enhancements:
- Improve memory tracking in data nodes (master jobs, blob write sessions, p2p tracking).
- Rework memory acccounting in controller agents.


### MapReduce

Features:
- RemoteСopy now supports cypress file objects, in addition to tables.
- Add support for per job experiments.
- Early implementation of CRI (container runtime interface) job environment & support for external docker images.
- New live preview for MapReduce output tables.
- Add support for arrow as an input format for MapReduce.
- Support GPU resource in exec-nodes and schedulers.

Enhancements:
- Improve memory tracking in data nodes (master jobs, blob write sessions, p2p tracking).
- Rework memory acccounting in controller agents.


Master - Amir:
- Execute reads from master in multithreaded manner by default (Enable local read executor by default)
- Add support for mirroring chunk replica location info to Dynamic Tables (Sequoia replicas)
- [?] Introduce helper script for enabling/disabling master chunk merger
- [?] Report cluster node state changes from secondary to primary masters immediately
- Add support for non-voting peers to master configs
- [?] Remove previously deprecated Hydra v1 
- Enable persistent response keeper by default
- Add support for resource_limits_overrides in node's dynconfig
- Make @chunk_merger_mode transactional
- Introduce @last_seen for user object, [?] add script to cleanup long inactive users
- Improve limits and accounting for chunk merger
- [?] In chunk service, introduce individual methods that previously have been a part of execute_batch call
- [?] Replace batching chunk service (to be removed later) with proxying chunk service 
- Fix copy-on-write optimization for TMapNode
- Introduce @effective_expiration_time & @effective_expiration_timeout for cypress nodes
- Introduce @pending_restart attribute for cluster nodes
- Add support for updating cluster without read downtime, make read-only mode persistent, introduce master-exit-read-only command to yt-
- Load chunks and chunklists from snapshot in parallel, tweak snapshot format
- Optimize removal jobs on data nodes
- Add individual snapshot checksums for automaton parts 
- Fix negative master memory usage 
- Use new RPC request compression format, the old format is deprecared and will be removed in the next release
- Fix table statistics being inconsitent on native and external cells when a table has been copied mid statistics update
- Various fixes related to master table schemas
- Chunk metadata now include schemas
- Introduce new transaction object types: system transaction, nested system transaction. Support for transaction actions in regular Cypress transactions is now deprecated. Introduce Cypress transaction service, regular Cypress transactions from now on should be started via this service.
- read_table command no longer updates the table's access time when suppress_access_tracking is specified.
- Cell tag 0 is now banned.
- Transactions now have sane ACLs by default.
- @resource_limits is now present on offline cluster nodes.
- Data node heartbeat size has been reduced
- Introduce single_dc parameter to medium balancer's config.
- Add a histogram of chunks by creation time.
- Rework accounting code to properly handle unlimited quotas (especially relevant in the context of per-cell limits).
- Add various monitoring sensors.
- Support add_maintenance command for http- and rpc-proxies.
- Deprecate list_nodes. The users are advised to use document nodes instead.
- Fix excessive memory consumption in multicell configuration.
- Introduce new 'ex_transaction_coordinator' master cell role to support deprecating transaction coordinators. These cells are still synced with but no longer manage transaction lifetimes.
- Introduce 'max_erasure_journal_replicas_per_rack' parameter to media configs.
- Fix leaking request processing callbacks in rpc request queue.
- Introduce two new master server-related dashboard to dashboard generator.
- Fix a potential crash in snapshot loading related to zombie access_control_objects and access_control_object_namespaces.
- Attribute-based access control (ABAC): from now on, a user may be annotated with a set of tags, while an access-control entry (ACE) may be annotated with a tag filter.
- Add cache-related options to MasterReadOptions in Go YT API.
- Optimize automaton thread CPU consumption by offloading setting response keeper's promises (and some more) to a non-automaton thread.

### Misc

Enhancements:
- Add rpc server config dynamization.
- Add support for peer alternative hostname for Bus TLS.
- Properly handle Content-Encoding in monitoring web-server.
- Bring back "host" attribute to errors.
- Add support for --version option in ytserver binaries.
- Add additional metainformation in yson/json server log format (fiberId, traceId, sourceFile).
