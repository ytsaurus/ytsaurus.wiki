
YTsaurus 25.1.0 release notes:

_To install YTsaurus Server 25.1.0 [update](https://github.com/ytsaurus/ytsaurus-k8s-operator/releases/tag/release%2F0.22.0) the k8s-operator to version 0.22.0._ (TODO: поправить ссылку и версию)

### Scheduler and GPU
New Features & Changes:
- Add alert for unrecognized options in pool tree config (Commit: 6b2770b65a51766fbd1ad53d81d6b409a2115f00)
- Add option to scheduler config and operation spec that fails operation if specified pools don't exist. (Commit: 30eebf36d03c9285c57101e8d7db8e85cd9b6eb7)
- Add the ability to issue temporary tokens valid during the lifetime of an operation and place them into the operation's secure vault. (Commit: c91fd057421160254f41d6c394673bf654fc358d)
- Add option to allow starting gang operations only in FIFO pools. (Commit: edcac9a3e348b18fd03cb82fb9e15e782b1b4a58)
- Add operations permission validation via access control objects. (Commit: bd64281b11d8fef1a8f497c07ee1a0c5372073d9)

### Queue Agent
New Features & Changes:
- Add flag to select queue export implementation. (Commit: 1aa6e3749839da9451dadfbc094853810f8e0754)
- Adds "controller_info" field to queue agent orchid. Currently it is used to determine stuck controller passes, and only this functionality was implemented (along with counters for controllers with errors). (Commit: 74be9b4ab44689d56f8110dc2313e1dc7c1e3057)
- Add sum aggregation for lag metrics for consumer partitions. (Commit: e37cd2739c99c6a0c6a6f9fde9ca82205328c224)
- Add info about last export iteration in export progress (for queue agent exports) (Commit: 6ec743a21e4f4ed8e917fc17e822875367709ad3)
- Take queue exports into account when trimming for replicated table and chaos replicated table queues. (Commit: c016ca9c458fa2cc4f06b93e9ed2db009fc49a6c)
- Add queue agent alert metrics aggregation (Commit: d2bf505c9b3bafa8f0966cdd0234c4929416c293)
- Refactor and improve queue static table exports:
  - Add retries.
  - Limit RPS to master.
  - Change exporting mechanics: exported table (in most cases) contains data for some time interval [T; T+period). Previously, that was not the case for newly setup exports, all rows were combined in a single table. (Commit: 6bb4caa0a16d2e2d9a47e89c41bdb7ecb36bc2d9)

Fixes & Optimizations:
- Add retry backoffs to slow down misconfigured exports and improve some other minor things. (Commit: ae4ead4a1e9e5b86bbc9ffde2637488fb1dbe6ff)
- Previously in case queue was re-created, and export directory was re-used without clearing export progress, queue agent would crash, because export progress would advance backwards. The behavior is fixed in this commit. (Commit: 49826ed8d9872d3d094224e0811335a2647ef7c3)
- Fix recreation of federated clients in queue agent client directory (Commit: 9d9ce426db65124508f1eb6fc1087f904d22a2bd)
- Fix possible queue controller suspension: add timeout on `GetOrderedTabletSafeTrimRowCount` requests. (Commit: caf2de540183252c620cec1d5e4d23e1c68c30d2)
- Wrong lock options were supplied when taking shared lock for export directory. (Commit: c45974601aa021585eff787235689ea19d9235cd)
- Fix expiration of clients for chaos queues and consumers when cluster connection is changed. (Commit: bb4233226bcdcbc90ee8784dc741b17e6b543794)


### Proxy
New Features & Changes:
- Support HTTP proxies in `discover_proxies` handler (Commit: 830e543c1bbde6069180bdf451c807ff0175bdb6)
- Preserve original column types (e.g., `timestamp`) in `web_json` format of `select_rows` responses. (Commit: f4eb42d1b4e8521b8d70d83ec19ef50cb63647c5)
- Support signature generation and validation in HTTP Proxy via Cypress public keys (Commit: f8d0c7d4f096d335b7fc5313f360dcab6d47ceb2)
- Introduce heavy/light request memory tracking (Commit: 06f7aeb2a484a802b4a401fcfd0c3216c9cdc33f)
- Add `require_sync_replica` parameter in `push_queue_producer` handler (Commit: 1324b1bb4aa2ec33249447dcc38257836b9e5ca0)
- Run discover_versions to multiple components in parallel. (Commit: f06afce8d73c34082343b85f577f8ae3edcb114d)
- Add a flag `create_user_if_not_exists` in config to disable new user creation during oauth authentication. Issue #930 (Commit: 8470ed63a46beb3c483c885d62a195fbfd4ac77f)
- Add `require_password_in_authentication_commands` driver flag to allow skipping password check in authentication commands. (Commit: 723db18f80a3ceff00ed67d6a9cb5872b9c1ffda)
- Add cache_key_mode to control the granularity of credential caching. (Commit: df66eb5a00ab7d338fb0972f618ad28862a2a440)
- Introduce new `EnableCookies` option for PartitionTable request. When option is enabled PartitionTable returns opaque object TTablePartitionCookiePtr that can be passed to CreateTablePartitionReader. (Commit: f2f1ce6039fd84e6cd13341e90db0a834ea1580e)
- New CreateTablePartitionReader (read_table_partition) method that allows to read table partition without master requests. (Commit: f2f1ce6039fd84e6cd13341e90db0a834ea1580e)
- Support signature generation and validation via Cypress public keys (Commit: 12c85321bfd4fd41f32db7ee356345e0aee9c2b0)
- Support YAML format for structured data. See more details in RFC: https://github.com/ytsaurus/ytsaurus/wiki/%5BRFC%5D-YAML-format-support (Commit: 7ac71a0404544f9cfcbf18bade54f0ed4712a612)
- Add the handler that gets the job’s trace events. (Commit: 8ee855ef01ae55a6c500d6ec6029bac3b3c8260c)

Fixes & Optimizations:
- Use compression thread pool for compression of streams in HTTP proxy (Commit: 4f61857cbabea72e403b269f361de5b01bb6d746)
- Add a type compatibility check by adding YT type to complex visitor in arrow parser (Commit: bd0a6ff376a1c2ec28e10d4ee4d476d70bb8a131)
- Default UploadTransactionTimeout is 15 seconds. Default ping period is calculated as (tx.Timeout / 2). If tx.Timeout is unknown then default transaction timeout (common for all transaction types) is used which is 30 seconds. Therefore, default upload transaction ping period is equal to default upload transaction timeout. In order to fix it a new config parameter UploadTransactionPingPeriod with sane default value is introduced. (Commit: f10f749527d924fece0e52a0248cf0c58ed8d313)
- Embed arrow writer from http proxy in arrow encoder to avoid code duplication. (Commit: 99293b6cf4c9a157209d556bc8e6f128be3832e1)
- Fix heap buffer overflow in arrow parser. (Commit: 40def5623bcb9880f82c9cac5a6cfe3816146db3)
- If there is no enough memory to handle RPC responses, retryable error (`Unavailable`) will be returned (instead of non-retryable error `*MemoryPressure`). (Commit: db04463b87f6e0256d8d61dcd1f453d6897151fe)
- Add the ability to read tables with different number of columns in chunk meta in arrow format. (Commit: 6210035056c12e3b078f7a3e01b562030f946192)
- Fix `push_queue_producer` input data type in driver (Commit: ebffb746ada4d63b768c7627e9bdee110b686cbd)
- Some fixes in decimal:
  - Support parsing of nested `decimal128`/`decimal256` in Arrow.
  - Fix bug in `decimal256` unversioned value representation -- before this change, Arrow parser for `decimal256(n, p)` was always emitting strings of length 256 bits, event for n \<= 38, which is incorrect in the representation of YT `decimal(n, p)` type. Now it produces strings of variadic length (32, 64, 128 or 256 bits) depending on n, similar to `decimal128(n, p)`. (Commit: 58c6c6590919a2bfbb88c9f5b833324b86623ead)
- Optimizations in concatenate method (Commit: 0f943c544db7d09c9a0a30b667e1eaef701121bf)


### Dynamic Tables
New Features & Changes:
- Added poisoning of row-cache for better memory error detection. (Commit: 4933fe97dd68a40b2c5cdce4d2aa77000fdfb8dc)
- Added "allow_async_replica" hint to table descriptors in QL, which permits fallbacks to asynchronous replicas in selects. (Commit: 27ac9b90f5d50dfc63490d86f24fb88bc042e74b)
- Add a method to return freezing or unmounting tables back to mounted state. (Commit: cdb2027bf1b1de28a9a025a14375da5cd29bcd75)
- Lookups are permitted to use fair-share thread pool. (Commit: b19ecb34beae00c66f1c11ad3e6a19681f711087)
- Introduce a protocol that allows writing to the tablet during smooth movement. (Commit: 3ab47cd930accca3d38fac269e67b8ae8862d29b)
- Allowed bundle controller to control Query memory limits. (Commit: c6c6de47a8a8f0d64668a6a219e369f5c20a73ed)
- Timestamp-related functions in QL now support localtime and make use of lookup tables for improved performance. (Commit: 265160e382062e7e19673da27f0242a636b7c51f)
- AVG function in QL supports doubles and unsigned integers now. (Commit: d597f37096f44c7cc418da5cb986e06ed4377625)
- QL functions 'list_contains' and 'list_has_intersection' now support strongly typed composite values. 'list_contains' now also supports nulls. (Commit: aeb6b24220a07385ab1975b610a6af06a75ed9fc)
- Add profiling counters in tablet nodes for `pull_queue`/`pull_queue_consumer` commands. (Commit: 6aebfc1a758092864dae6b25177ec4339bc1c2db)
- Explain query now supports replicated tables. (Commit: fcb3dbab1a50858856e5aa52977a185620bb4b56)
- Scan format is the new default for dynamic tables (Commit: f2ccc73dbd5b2883d733b16145ae16f55e7fe272)
- Select queries now properly choose a random in-sync replica even if candidates belong to the same cluster. (Commit: efdf083a7d8cc0e7345f8b7705b87c0ec6a7ee47)
- Added total_qrouped_row_count to QL statistics. (Commit: e37b81f5199263dd9d15ef1116cd0be0463f8145)
- Supported row cache in selects. Useful for joins with dictionary tables on full key. (Commit: bba767b3f8671bddb8f6aed77d0ee25eed16d056)
- Add dynamic tables chunk reincarnation - global gradual compaction (Commit: 6d405af0192ab66acf71bccbf38f2f02fda966bc)
- Add lookup format with timestamp columns (Commit: 180af7c4b45cacaa66783809c9c7b4759c385348)
- Add allow_reign_change parameter to tablet node config for testing
purposes. Any attempt to recover a tablet cell with the different reign will crash the node. (Commit: 3754c50c141d89ef9ce6fe6a40df24e941d900ba)
- Introduced states for secondary indices - 'invalid', 'bijective', 'injective' and 'unknown'. (Commit: 81068e0145fcb6899cc8e351fcd72398ca55a763)
- Enable versioned remote copy by default (Commit: 08627486d980cc99aa0e8ec14104c7c6fbf43dea)
- Enable hunks remote copy by default (Commit: 13fffaa590fda213986ba7290f2f570f84d95254)
- Support erasure hunk chunks remote copy (Commit: 2b783b04de6e5ade76d159ce05e674bb9545b50f)
- GROUP BY + LIMIT without ORDER BY is now executed in parallel, unless group key has common prefix with table key or all aggregate functions are ‘first‘. This change affects the behaviour of WITH TOTALS operator - in the aforementioned scenarios the totals are now calculated irrespective of LIMIT. (Commit: c296f24846653dff7b7e6bc2b3c913e05fa479ce)
- Support remote copy for dynamic table with hunk chunks
  - Still doesn't work for tables with compression dictionaries.
  - Still doesn't work for tables with erasure encoded hunks, mainly due to unsupported remote copy for tables with striped erasure. (Commit: 34f16d0fd4c307134608f27cfb5cc028b3cbc771)
- For master and tablet node `dump-snapshot` CLI command now accepts `snapshot-dump-mode` which could be either `content` (as usual) and `checksum` (a new option). In the latter case the binary dumps checksums for various (hierarchically nested) _scopes_ of snapshot. This mode could be used to aid diagnosing snapshot mismatch issues. (Commit: 5daa91303d7210689ecb117614b908523bd429af)

Fixes & Optimizations:
- Fixed floating point corruption when reading dynamic tables in scan format via new reader by serializing floats as doubles. (Commit: 0b78e7ad5b4a4ec48ece1f92501172bbeff8ec6d)
- Timestamp_floor_*_localtime functions did not respect non-Moscow timezones. That is now fixed. (Commit: 17f3dd1debf37d5b2a0222cf3d906b40e523ae12)
- Use physical chunk count instead of logical one in ordered dynamic tablet chunk lists. (Commit: 2efe013a9ba51a105c3ce490b6cffdcdcc415c36)
- Use lookup join when left subplan is selective (Commit: 4b8b207a6ea179d480bc05f5478a226d31c3da99)
- Fixed bug leading to segfaults in table with nested columns (Commit: 45cb542f8c883e7d559fee880065ddc5abde2e34)
- bundle controller ignores faulty bundles to make progress (Commit: dc149b27843635d16d2416f09a21ffba8b4de702)

### MapReduce
New Features & Changes:
- Support ability to create separate volume to run GPU check. Add ability to configure GPU checks through operation options. (Commit: 631f3288fa3eb07176c777c93bcf3afddfaf30dc)
- Add various job splitter options to spec (Commit: e2998a41e1794bfc139709f1df6cfd282cf82e33)
- Preserve job cookie for allocation in case of gang operation job restart and restart already completed jobs on incarnation switch (Commit: e3f7655698256ea6c257171d17ba8af7f130a299)
- Inroduced operation incarnation controller that restart all jobs of operation on one job terminated (useful for distributed machine learning) (Commit: fb9c7d3d97563cb4e7d8d80270fe1be4739606d3)
- Introduce job shell for CRI job environment (Commit: 6b18f2f3d836bc63e6e89d44dcce328a5bc2d958)
- Allow to change job_count on-the-fly for vanilla tasks (Commit: 3a5cfef7f0a2a87cd5b48637d03467dc49f82f91)
- New PatchSpec API call can be used to tweak spec at runtime. Now it only supports changing max_failed_job_count, but more spec options are on the way! (Commit: 3a5cfef7f0a2a87cd5b48637d03467dc49f82f91)
- RemoteCopy operations now set some system attributes on destination table, even if `copy_attributes` is set to false in spec.
These attributes are copied:
  - `compression_codec`
  - `erasure_codec`
  - `optimize_for` (Commit: 25be3785e95e49e1639ccef1ff49fc7077f1e1c7)
- Take into account inter cluster bandwidth usage when scheduling remote copy jobs. (Commit: e0af4fdbdea4fcab2561b803364f153078195223)
- Now controller agents always fetch schema from secondary cells, and they do so using schema ID. (Commit: af0068716ea05530aade3474f15e59c7b2ab9d16)
- CAs now fetch schema from external cells by default (Commit: b5932ab6a734f01717bfde46812305fcef54ed81)

Fixes & Optimizations:
- Fix teleportation of a single chunk in unordered pool. (Commit: 897ffff6c1ed4f7d21d52b3fb456ff8fa8b7023b)

### Master Server
New Features & Changes:
- Add user_read_request_rate_limit, user_write_request_rate_limit, and user_request_queue_size_limit metrics. (Commit: 0052341c563cc3c9eb2a3bdca11aaf7d36eabce4)
- Prohibit prerequisite paths to differ from execution paths (Commit: 50156f0aa5382824a725ab27d3d1b2dc6210293b)
- Made @schema opaque (Commit: 4f2c6ad11f2bc951642546e33b790705911cee3d)
- Drop `EnableExtraRefExportedObjects` in transaction server (Commit: 1f6a4cac4292f7fbc3417a66c098889e96d8cdca)
- Removing of master cell without others components downtime (except for masters) (Commit: 16bd5baf39e018085f42d8776dffefe16e648d27)
- Introduced new pipeline for cross-cell copy (Commit: e7eea1ed49fb49d12d64639161e33943a4e06fa4)
- Added TSnapshotLoadContextGuard to store context and have access to readonly mode while loading snapshot (Commit: ee9402746c38adf4b23d5166cc4f41fdc01c4f20)
- Added meta aggregated writer chunk extensions validation into master merge jobs (Commit: de86b64ca13ed72993e83e5e6bccedcb25fff0ef)
- Reduction of TTableNode’s size via reduction of some enums & chunk requisition (Commit: 90226b0af60dffa15565e7f4642c0e0482038c96)
- Local read executor is now always enabled. (Commit: 521af696a57c69c7b19855b310dacae1fce7e6a9)
- Attributes `@hunk_primary_medium` and `@hunk_media` have been reworked, are now nullable and allow placing hunk chunks on a medium different from the one the rest of a table's chunks are placed on. These attributes are now respected by both chunk replicator and the initial writer. By default, there're null (absent) which places chunks on the media dictated by `@primary_medium` and `@media`. `@hunk_media` is not empty when and only when `@hunk_primary_medium` is not null; setting (non-empty) `@hunk_media` is impossible until `@hunk_primary_medium` is set, and removing `@hunk_primary_medium` empties `@hunk_media`. Changing `@hunk_primary_medium` from null to some medium adds that medium to `@hunk_media` with default replication factor. (Commit: 508e000430a6637a030c1575c7963efe1e37723a)
- Enable dump scope filtering for master snapshots: add `snapshot-dump-scope-filter` option which accepts a list of space-separated scopes to be printed during snapshot dump. (Commit: 8a734741b3b893596562e8b0968a82983679ea41)
- Enable two random choices write target allocation by default (Commit: 1a153fb75b539f97bb3534cbd2a24b5405c4c91c)
- Introduce Sequoia response keeper (Commit: f886fa13b8efa2c0959587a6e0bc6f5a5541a846)
- For master and tablet node `dump-snapshot` CLI command now accepts `snapshot-dump-mode` which could be either `content` (as usual) and `checksum` (a new option). In the latter case the binary dumps checksums for various (hierarchically nested) _scopes_ of snapshot. This mode could be used to aid diagnosing snapshot mismatch issues. (Commit: 5daa91303d7210689ecb117614b908523bd429af)
- Computations of non-materialized computed columns in static tables (Commit: 221672d07a7b81987beff311ec22319d631a8278)

Fixes & Optimizations:
- Fix of validation revisions paths differ from execution paths (Commit: 76ceba0c03c5fce8bc042dcb3726a3997a2153d5)
- Forbid users create tables that are indices to themselves. (Commit: f384a9f9ea286f4cc4b018498bca6596664c0c85)
- Fix chunk replicator failure to respect medium specific replication factor override in certain scenarios. (Commit: 2e0ca6446ad66eeba31e4c3a2b91d56bf11c0293)
- Fix careful chunk requisition update in chunk merger (Commit: 29cc4968ed660253c6b8167993a67684a716eb9f)
- Fix of validation revisions paths differ from execution paths (Commit: 3beea00256a370a74e5a9c1cb4b56e437a4159ad)
- Fix statistics check while master removal (Commit: 2e9399802d02177cc0cd82069da18e09f5ade73a)
- Fix chunk replicator failure to respect medium specific replication factor override in certain scenarios. (Commit: 8c711f8b07d3f3ee55b7b4fb503b736072b66cdb)
- Fix id for builtin group admins (Commit: f687614331b358448d59af9438dfb7398a4909e0)
- Fix nullptr dereference in HydraCreateForeignObject (Commit: 8ba1cabb0ccf6c958374ea2fe4948762609a1823)
- Drop legacy zookeper shard (Commit: c0482a74746e10d16900608dfdf7c4455a81a751)
- Fix of change of master cell reliability status for exec node (Commit: 4e9becf2dc2992ad8a714dcdcf404f1ba40758bf)
- Fix for race between tx coordinator tx commit & cell with exported object unref exported object (Commit: 5b72aad7cafe1f0b44dd76acced1a52ecd4e7264)
- It wasn't a dangerous bug, but it produced false alert. (Commit: 8a80023a50661a42abba895aacda70d118adf845)
- Fix master crash on setting YSON dictionary with duplicated keys into custom attribute. (Commit: 867354bffa92a4a9991d360c770e1219c4c12f81)
- Fix row comparison in shallow merge validation, so that it does not fail the job (Commit: 404a790b962ee26f1a4c2085d5bfc8b223ff6199)
- Added clear of pending restart containers (Commit: 1f0d9f7bccc8faae5302f68e32589f1d1a963068)
- Fix crash on reading `@local_scan_flags` attribute. (Commit: d8743cbae113dc99a3c53612f253e45c8eab4b08)
- Non-deterministic order of YSON struct field loading leads leads to non-deterministic error in case of absence of two or more required fields. Since error message is a part of response for master mutation this could lead to "state hashes differ" alert on master. (Commit: d907ada9984b6b711e4d5dd02d36d9e333df5dbb)
- Fix imaginary chunk locations compat (Commit: f591951182e9555c7ca58173ec14a75e7b6d41a7)

### Other
New Features & Changes:
- Implemented tracking of memory used for logging. (Commit: f0351fa2aa2278c7ac804c93074e91d70e724138)
- Implemented memory tracking for chunk replica cache. (Commit: aa5053d5b243a3356d95388fb51094e2ed43ea68)
- Implemented memory tracking for sensors. (Commit: 8396ecddde795abc6b52642c07fbe56b5b76581d)
- Enables running several server instances (**daemons**) inside a single `ytserver` process (colloquially named **multidaemon**). These deamons will, of course, use a shared pool of singletons but will stay incompletely independent otherwise. Each daemon instance is tagged with a unique **daemon id**. Multiple instances of the same type are possible. (Commit: 2986da8386705b72d1f2de8b4a6a9de21b4c05ea)
- Add sanitization for monitoring labels. (Commit: 5bebc7aabdc9439f49e63b8a9104e8256a273940)
- Support `decimal256` (decimals with precision up to 76). Additionally `decimal256` is supported in skiff as `int256`.
- Add `message_level_overrides` option to logging config for better run-time tuning. (Commit: 4e13e2a32db1cb46272330c131c1c4ca3f50994d)

Fixes & Optimizations:
- Fix a bug in RPC service where a heavy request which had been queued would use propagating storage (e.g. a trace context) from another request. (Commit: 6bd19a014d512d4d5f2bcac54ae2087f65cce3f9)
- Improved tracking of memory used for row cache. (Commit: 122fd89ce22e6eb1f6cb48672463a0c264af9069)
- Store 64-bit counters for histogram buckets (Commit: 94fe6d36acebe32f2609ff1b7be7547dbeeaa446)



### data node (Todo: унести куда-то)
Fixes:
- Fix propagating TLargeColumnarStatisticsExt in MAW (Commit: bee2ba31007789d05a6799a7e38add72dab6a8b7)
- Fix handling unexpected state for data node hb (Commit: 2e16721f4f2aec16089ee6eae580e8bca03347ba)

### exe_nodes (Todo: унести куда-то)
Other:
- Properly handle peer’s disconnect in NBD server. (Commit: b1f2acf7363a9e5dfc123f2cdf60483d3e9a37cb)
- Use thread pool for NBD queue that can be adjusted via dynamic config. (Commit: 5e9c7fe3167aa81403b0b4f8ced3cafd0ad544a2)
- Pass specific error instead of `Job failed by external request` (Commit: 703aae58eb1b2a515c2aa9e49d4e9ae63bc3a39e)

---
# OLD 24.2.0 Release log

_To install YTsaurus Server 24.2.0 [update](https://github.com/ytsaurus/ytsaurus-k8s-operator/releases/tag/release%2F0.22.0) the k8s-operator to version 0.22.0._

### Scheduler and GPU
New Features & Changes:
- Added support for ACO-based access control in operations.
- Added an option to fail an operation if started in a non-existent pool.
- Enriched configuration options for offloading operations to pool trees.

Fixes & Optimizations:
- Fixed scheduling issues with new allocations immediately after operation suspension.
- Optimized fair share updates within the control thread.

### Queue Agent
New Features & Changes:
- Queue exports are now considered when trimming replicated and chaos replicated table queues.
- Introduced sum aggregation for lag metrics in consumer partitions.

Fixes & Optimizations:
- Fixed a possible queue controller suspension by adding a timeout to `GetOrderedTabletSafeTrimRowCount` requests.
- Corrected lock options when acquiring a shared lock for the export directory.
- Resolved expiration issues of clients for chaos queues and consumers when the cluster connection changes.

### Proxy
New Features & Changes:
- Supported YAML format for structured data. See details in the RFC: [YAML-format support](https://github.com/ytsaurus/ytsaurus/wiki/%5BRFC%5D-YAML-format-support).
- Introduced create_user_if_not_exists config flag to disable automatic user creation during OAuth authentication. [Issue](https://github.com/ytsaurus/ytsaurus/issues/930).
- Added `cache_key_mode` parameter for controlling credential caching granularity.

Fixes & Optimizations:
- The `discover_proxies` handler now returns an error when the proxy type is `http`.
- Fixed a heap buffer overflow in the Arrow parser.
- If insufficient memory is available to handle RPC responses, a retryable `Unavailable` error will now be returned instead of the non-retryable `MemoryPressure` error.
- Optimized the `concatenate` method.

### Kafka proxy
Introduce a new component: the Kafka Proxy. This MVP version enables integration with YTsaurus queues using the Kafka protocol. It currently supports a minimal API for writing to queues and reading with load balancing through consumer groups.

### Dynamic Tables
New Features & Changes:
- Introduced Versioned Remote Copy for tables with hunks.

Fixes & Optimizations:
- Fixed issues with secondary indices in multi-cell clusters (especially large clusters).
- Improved stability and performance of chaos replication.
  
### MapReduce
New Features & Changes:
- Disallowed cluster_connection in remote copy operations.
- Introduced single-chunk teleportation for auto-merge operations.
- Merging of tables with compatible (not necessarily matching) schemas is supported.
- Refactored code in preparation for gang operation introduction.
- Refactored code to enable job-level allocation reuse.
- Improved per-job directory logging in job-proxy mode.

Fixes & Optimizations:
- Optimized job resource acquisition in exec nodes.
- Fixed cases of lost metrics in exec nodes.

### Master Server
New Features & Changes:
- Added an option to fetch input/output table schemas from an external cell using a schema ID.
- Deprecated the list node type; its creation is now forbidden.
- Introduced a new write target allocation strategy using the “two random choices” algorithm.
- Implemented an automatic mechanism to disable replication to data nodes in failing data centers. This can be configured in `//sys/@config/chunk_manager/data_center_failure_detector`.
- Introduced pessimistic validation for resource usage increases when changing the primary medium.
- Forbidden certain erasure codecs in remote copy operations.
- Added node groups attribute for node

Fixes & Optimizations:
- Fixed a race condition between transaction coordinator commit and cell unref for exported objects, [8d6721a](https://github.com/ytsaurus/ytsaurus/commit/8d6721a16bb6a1bc26c9f0d1dc5506f32635e6b6).
- Fixed manual Cypress node merging for Scheduler transactions, [f87a2ad](https://github.com/ytsaurus/ytsaurus/commit/f87a2ad466c2352be9ba7bfee6e7d93796a9eb6a).
- Fixed master crash when setting a YSON dictionary with duplicate keys in a custom attribute, [0cfad80](https://github.com/ytsaurus/ytsaurus/commit/0cfad80f415c23233ca748e345cd9af91169f4c3).
- Fixed row comparison in shallow merge validation to prevent job failures, [3c282d4](https://github.com/ytsaurus/ytsaurus/commit/3c282d4e9f50aa00d861b7a6f1ca388fea18e51d).
- Fixed a crash when reading `@local_scan_flags` attribute, [5b4c954](https://github.com/ytsaurus/ytsaurus/commit/5b4c954c09ac6e1adc55aa6a5d7baff8f894fb61).
- Fixed non-deterministic YSON struct field loading that could cause a “state hashes differ” alert due to inconsistent error messages when multiple required fields were missing, [0553e21](https://github.com/ytsaurus/ytsaurus/commit/0553e2182a0df502592abdd1fcd8ac3c6afd64ad).
- Fixed an issue where nodes held by transactions interfered with cleanup triggered by `expiration_time` attribute.
- Fixed a bug that caused account metrics to break when adding a new account.
- Fixed a bug in attribute-based access control that caused the first entry to always be evaluated.
- Fixed an issue where Hydra followers could become indefinitely stuck after a lost mutation.
- Limited chunk list count per chunk merger session to prevent master overload.
- Fixed an incorrect check for the state of a node during the removal process.
- Improved incremental heartbeat reporting to prevent chunks from getting stuck in the destroyed queue.
- Optimized chunk merger by reducing unnecessary requisition updates.

Known Issue:
- Expanding a cluster with new master cells is temporarily disabled due to a bug. This issue will be resolved in the upcoming 25.1 version.
