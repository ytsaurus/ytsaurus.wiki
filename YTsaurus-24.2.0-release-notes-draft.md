
YTsaurus 24.2.0 release notes:

### Scheduler and GPU
Features and changes:
- Support ACO for access control in operations.
- Add `get_job_trace` method to jobs API.
- Add option to fail an operation if it is started in a pool which does not exist.
- Enrich configuration of offloading operations to pool trees.

Fixes and optimizations:
- Fix scheduling new allocations just after operation suspension.
- Optimize fair share update in control thread.

### Queue Agent
Features and changes:
- Take queue exports into account when trimming for replicated table and chaos replicated table queues.
- Add sum aggregation for lag metrics for consumer partitions.

Fixes and optimizations:
- Fix possible queue controller suspension: add timeout on `GetOrderedTabletSafeTrimRowCount` requests.
- Fix wrong lock options when taking shared lock for export directory.
- Fix expiration of clients for chaos queues and consumers when cluster connection is changed.

### Proxy
Features and changes:
- Support YAML format for structured data. See more details in RFC: https://github.com/ytsaurus/ytsaurus/wiki/%5BRFC%5D-YAML-format-support.
- Add a flag `create_user_if_not_exists` in config to disable new user creation during oauth authentication (Issue #930).
- Add cache_key_mode to control the granularity of credential caching.
- Add the handler that gets the job’s trace events.

Fixes and optimizations:
- Return error in `discover_proxies` handler if proxy type is `http`.
- Fix heap buffer overflow in arrow parser.
- If there is no enough memory to handle RPC responses, retryable error (`Unavailable`) will be returned (instead of non-retryable error `MemoryPressure`).
- Optimizations in `concatenate` method.

### Kafka proxy
Introduce a new component: the Kafka Proxy. This MVP version enables integration with YTsaurus queues using the Kafka protocol and Kafka SDK. It currently supports a minimal API for writing to queues and reading with load balancing through consumer groups.

### Dynamic Tables
Features and changes:
- Add Versioned Remote Copy for tables with hunks.

Fixes and optimizations:
- Fix secondary indices for multi-cell clusters (usually very large).
- Fix chaos replication stability and performance.
  
### MapReduce
Features and changes:
- Disallow cluster_connection in remote copy operations.
- Introduce single chunk teleportation for auto_merge.
- Code refactoring as prerequisites for gang operation introduction.
- Code refactoring as prerequisites for allocation reusing by jobs.
- Some improvements of per job directory job-proxy logging mode

Fixes and optimizations:
- Optimizations of job resource acquisition on node.
- Fix node metrics loss in some cases.

### Master Server
Features:
- When fetching input / output table schemas, now there is an option to fetch it from external cell + fetch it by schema id.
- List node type is now deprecated, and it's creation is forbidden.
- Introduced new write target allocation strategy using two random choices algorithm.
- Introduced automatic mechanism for disabling replication to data nodes in failing data center. It can be enabled and cofigured in `//sys/@config/chunk_manager/data_center_failure_detector`
- Added pessimistic validation for resource usage increase on primary medium change
- Forbid forbidden erasure codecs for remote copy
- Added node groups attribute for node

Fixes:
- Fix for race between tx coordinator tx commit & cell with exported object unref exported object (Commit: 8d6721a16bb6a1bc26c9f0d1dc5506f32635e6b6)
- Fix manual Cypress node merging for Scheduler transactions. (Commit: f87a2ad466c2352be9ba7bfee6e7d93796a9eb6a)
- Fix master crash on setting YSON dictionary with duplicated keys into custom attribute. (Commit: 0cfad80f415c23233ca748e345cd9af91169f4c3)
- Fix row comparison in shallow merge validation, so that it does not fail the job (Commit: 3c282d4e9f50aa00d861b7a6f1ca388fea18e51d)
- Added clear of pending restart containers (Commit: 33a82635a4fc15b208665f3ced468b75bbd7c2ac)
- Fix crash on reading @local_scan_flags attribute. (Commit: 5b4c954c09ac6e1adc55aa6a5d7baff8f894fb61)
- Non-deterministic order of YSON struct field loading leads leads to non-deterministic error in case of absence of two or more required fields. Since error message is a part of response for master mutation this could lead to "state hashes differ" alert on master. (Commit: 0553e2182a0df502592abdd1fcd8ac3c6afd64ad)
- Fixed an issue, when nodes, held by transactions, would interfere with expiration_time cleanup.
- Fix account metrics breaking when adding a new account.
- Fixed a bug in attribute based access control, that resulted in the first entry always being evaluated.
- Fix Hydra follower being infinitely stuck after a lost mutation
- Limit chunk list count per chunk merger session to prevent master overload
- Fix checking node is offline on node removal
- Report nonexistent chunks removal in incremental heartbeats to prevent chunk being stuck in destroyed queue forever
- Only call requisition update for chunks than need in in chunk merger to reduce

Extending a cluster with new master cells is temporarily disabled due to a bug. This will be fixed and enabled again in the upcoming 25.1 version.










=== OLD 24.1.0 VERSION ===

### Scheduler and GPU
Features and changes:
- Support prioritization of pools during strong guarantee adjustment due to insufficient total cluster resources.
- Support prioritization of operations during module assignment stage of the GPU scheduling algorithm.
- Support job resource demand restrictions per pool tree.
- Add custom TTL for jobs in operation archive.
- Add user job trace collection in Trace Event Format.
- Refactor exec node config and Orchid.
- Logically separate jobs and allocations.
- Add configurable input data buffer size in jobs for more efficient interrupts.

Fixes and optimizations:
- Fix exec node heartbeat tracing throughout scheduler and controller agents.
- Optimize general allocation scheduling algorithm and fair share computation.
- Optimize scheduler <-> CA and exec node <-> CA heartbeats processing.

### Queue Agent
Features:
- Treat static queue export the same way as vital consumer during queues trimming, so not exported rows will not be trimmed.
- Add functionality for banning queue agent instances via cypress attribute.
- Take cumulative data weight and timestamp from consumer meta for consumer metrics.


Fixes:
- Fix bug in handling of queues/consumers with invalid attributes (e.g. `auto_trim_config`).
- Fix alerts visibility from `@queue_status` attribute.
- Do not ignore consumers higher than queue size.
- Rename `write_registration_table_mapping` -> `write_replicated_table_mapping` in dynamic config.
- Take shared lock instead of exclusive lock on static export destination directories.

### Proxy
Features:
- Implement queue producer handlers for exactly once pushing in queues (`PushQueueProducer`, `CreateQueueProducerSession`).
- Add `queue_consumer` and `queue_producer` object type handler, so they can be created without explicitly schema specification. Example: `yt create queue_consumer <path>`.
- Support retries of cross cell copying.
- Add float and date types in Arrow format.
- Add memory tracking for `read_table` requests.
- Drop heavy requests if there is no more memory.
- Send `bytes_out` and `bytes_in` metrics during request execution.
- Store `cumulative_data_weight` and `timestamp` in consumer meta.
- Rename `PullConsumer` -> `PullQueueConsumer` and `AdvanceConsumer` -> `AdvanceQueueConsumer`. Old handlers continue to exists for now for backward compatibility reasons.

CHYT:
- Add authorization via X-ClickHouse-Key HTTP-header.
- Add sticky query distribution based on session id/sticky cookie.
- Add a new "/chyt" http handler for chyt queries ("/query" handler is deprecated but still works for backward compatibility).
- Add ability to allocate a separate port for the new http handler to support queries without a custom URL path.
- The clique alias may be specified via "chyt.clique_alias" or "user" parameters (only for new handlers).
- Make HTTP GET requests read-only for compatibility with ClickHouse  (only for new handlers).

Fixes:
- Fill dictionary encoding index type in Arrow format.
- Fix null, void and optional composite columns in Arrow format.
- Fix `yt.memory.heap_usage` metrics.

### Dynamic Tables
Features:
- Secondary Indexes: basic, partial, list, and unique indexes.
- Optimize queries which group and order by same keys.
- Balance tablets using load factor (requires standalone tablet balancer).
- Shared write lock - write to same row from different transactions without blocking.
- Rpc proxy client balancer based on power of two choices algorithm.
- Compression dictionary for Hunks and Hash index.
  
### MapReduce
Features:
- Support input tables from remote clusters in operations.
- Improve control over how data is split into jobs for ML training applications.
- Support read by latest timestamp in MapReduce operations over dynamic tables.
- Disclose less configuration information to a potential attacker.

Fixes:
- Fix teleportation of a single chunk in an unordered pool.
- Fix agent disconnect on removal of an account.
- Fix the inference of intermediate schemas for inputs with column filters.
- Fix controller agent crash on incompatible user statistic paths.

Optimizations:
- Add JobInputCache: in-memory cache on exe nodes, storing data read by multiple jobs running on the same node.

### Master Server

Features:
- Tablet cells Hydra persistence data is now primarily stored at the new location `//sys/hydra_persistence` by default. The duality with the previous location (`//sys/tablet_cells`) will be resolved in the future releases.
- Support inheritance of `@chunk_merger_mode` after copy into directory with set `@chunk_merger_mode`.
- Add backoff rescheduling for nodes merged by chunk merger in case of a transient failure to merge them.
- Add an option to use the two random choices algorithm when allocating write targets.
- Add the add-maintenance command to CLI.
- Support intra-cell cross-shard link nodes.
- Propagate transaction user to transaction replicas for the sake of proper accounting of the cpu time spent committing or aborting them.
- Propagate knowledge of new master cells dynamically to other cluster components and shorten downtime when adding new master cells.

Optimizations:
- Reduce master server memory footprint by reducing the size of table nodes.
- Speed up removal jobs on data nodes.
- Move exec node tracker service away from automaton thread.
- Non-data nodes are now disposed immediately (instead of per location disposal) and independently from data-nodes.
- Offload invoking transaction replication requests from automaton thread.

Fixes:
- Fix nullptr dereferencing in resolution of queue agent and yql agent attributes.
- Respect medium override in IO engine on node restart.
- Fix rebalancing mode in table's chunk tree after merging branched tables.
- Fix sanitizing hostnames in errors for cellar nodes.
- Fix losing trace context for some callbacks and rpc calls.
- Fix persistence of `@last_seen_time` attribute for users.
- Fix handling unknown chunk meta extensions by meta aggregating writer.
- Fix nodes crashing on heartbeat retries when masters are down for a long time.
- Fix table statistics being inconsistent between native and external cells after copying the table mid statistics update.
- Fix logical request weight being accidentally dropped in proxying chunk service.
- Fix a crash that occasionally occurred when exporting a chunk.
- Fix tablet cell lease transactions getting stuck sometimes.
- Native client retries are now more reliable.
- Fix primary cell chunk hosting for multicell.
- Fix crash related to starting incumbency epoch until recovery is complete.
- Restart elections if changelog store for a voting peer is locked in read-only (Hydra fix for tablet nodes).
- Fix crashing on missing schema when importing a chunk.
- Fix an epoch restart-related crash in expiration tracker.
- In master cell directory, alert on an unknown cell role instead of crashing.

### Misc
Features:
- Add ability to redirect stdout to stderr in user jobs (`redirect_stdout_to_stderr` option in operation spec).
- Add dynamic table log writer.