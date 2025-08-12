YTsaurus 25.2.0 release notes:

_To install YTsaurus Server 25.2.0 [update](https://github.com/ytsaurus/ytsaurus-k8s-operator/releases/tag/release%2F0.22.0) the k8s-operator to version 0.22.0._ (TODO: поправить ссылку и версию)

## Significant changes


### exec-node
- Support dynamic reconfiguration of signature subsystem in exec node, [029f6ce](https://github.com/ytsaurus/ytsaurus/commit/029f6ce8c1eb5c3254c336129e2d616c60337b4b).

### scheduler
Features:
- Add validation of exe node resource limits. If a node does not meet configured limit scheduler raises an alert, [c4b5dcd](https://github.com/ytsaurus/ytsaurus/commit/c4b5dcd1c275f05cd5559b155825a80e04b7bd7e).
- The scheduler event log now includes the amount of accumulated fair resource usage and the accumulated usage deficit, along with the previously collected resource usage, [6f1dd5e](https://github.com/ytsaurus/ytsaurus/commit/6f1dd5edb26f3906dbe7ae9f628d961db986de5f).
- Allow dot by default in pool name validation regexp, [93cf17a](https://github.com/ytsaurus/ytsaurus/commit/93cf17a715b6a73cc04932a0f712785898a37853).
- Added `type`, `user` and `title` to operation orchid (i.e. `//sys/scheduler/orchid/scheduler/scheduling_info_per_pool_tree/default/fair_share_info/operations/<op_id>/type`), [ffda123](https://github.com/ytsaurus/ytsaurus/commit/ffda12318037149b5828a40e8d9ab3d16c0278d1).
- Add support for managing operations within `manage` right on pool, [177380e](https://github.com/ytsaurus/ytsaurus/commit/177380edfedab506cd23435539586557d6932a6d).
- Add alert for unrecognized options in pool tree config, [9770034](https://github.com/ytsaurus/ytsaurus/commit/97700340bb131d395dbbac338a74032166ba1ecc).
- Add option to scheduler config and operation spec that fails operation if specified pools don't exist, [30eebf3](https://github.com/ytsaurus/ytsaurus/commit/30eebf36d03c9285c57101e8d7db8e85cd9b6eb7).
- Add the ability to issue temporary tokens valid during the lifetime of an operation and place them into the operation's secure vault, [c91fd05](https://github.com/ytsaurus/ytsaurus/commit/c91fd057421160254f41d6c394673bf654fc358d).
- Add option to allow starting gang operations only in FIFO pools, [edcac9a](https://github.com/ytsaurus/ytsaurus/commit/edcac9a3e348b18fd03cb82fb9e15e782b1b4a58).
Other:
- Remove legacy method to configure pool trees with explicit attributes, [7573bd6](https://github.com/ytsaurus/ytsaurus/commit/7573bd68c58705f890da786ed617fe4b6af87aa6).
Other:
- Add operations permission validation via access control objects, [bd64281](https://github.com/ytsaurus/ytsaurus/commit/bd64281b11d8fef1a8f497c07ee1a0c5372073d9).

### node
Fixes:
- Fix `yt.exec_node.rpc_proxy_in_job_proxy_count` metric, add `host` label, [416d8bf](https://github.com/ytsaurus/ytsaurus/commit/416d8bf1c4c3be290f522d3472e80e7a0ca3f020).
- Add config for master cell directory synchronizer into cluster node dynamic config, [d049363](https://github.com/ytsaurus/ytsaurus/commit/d04936326ce00b11022cb5d029b4094c818dfcbd).
- Fixed start of node heartbeats before actual registration, [58e442b](https://github.com/ytsaurus/ytsaurus/commit/58e442baa20350412949b31072a9f8aa1585d4b3).
- Fix core in meta aggregated writer on corrupted chunks, [5653dfb](https://github.com/ytsaurus/ytsaurus/commit/5653dfbae6192331c3312fbe0e8cc714ae3e7c2e).
- Reusal of node lease transaction during reregistration, [d0eb92b](https://github.com/ytsaurus/ytsaurus/commit/d0eb92b986f8993e7c8b223bc85e3ffb73e5059f).
- Stop aborting node lease transaction when reregister, [6da69bd](https://github.com/ytsaurus/ytsaurus/commit/6da69bd2b67e34e99d360d91200bb1f262b8a99f).
- Fixed core of node disconnecting while starting heartbeat report, [66efd89](https://github.com/ytsaurus/ytsaurus/commit/66efd898cb7ffb68b263498ffae7d29952204aa9).

### master
Features:
- Better compact table schema & yson schema caching, [daa610b](https://github.com/ytsaurus/ytsaurus/commit/daa610b99832be971a70298f9687e6557b1c3139).
- Introduced hard limit for //sys/chunks. It can be configured using "virtual_chunk_map_read_result_limit", [61eb1f5](https://github.com/ytsaurus/ytsaurus/commit/61eb1f5af55f3ac4857a32972116be9b7569360f).
- Continuing the process of list nodes deprecation. Now master will produce an alert after loading if a list node is present in snapshot. This can be turned off using `alert_on_list_node_load` option. Please consider switching to other types and remove or replace all remaining list nodes. You can read how to do it and our reasoning for deprecating this type in a blog post. (We should probably write a blog post first), [33e7683](https://github.com/ytsaurus/ytsaurus/commit/33e7683503a513f5eff031f4905149702758d08c).
- Read requests to external attributes (typically served at secondary cells) are now annotated with proper user identity, [49fd63b](https://github.com/ytsaurus/ytsaurus/commit/49fd63bbd6d97e3ba54ee2971e1bd76d1092058f).
- Add per chunk replicas throttling of data node heartbeat processings, [5ca5f62](https://github.com/ytsaurus/ytsaurus/commit/5ca5f62d7a1250897c44ae32c00caa391083274b).
- Default optimize_for is now configurable for static and dynamic tables, [9e5d4a8](https://github.com/ytsaurus/ytsaurus/commit/9e5d4a8c66c3956bf7d9a2d30a7266590294778e).
- Add user_read_request_rate_limit, user_write_request_rate_limit, and user_request_queue_size_limit metrics, [4fed273](https://github.com/ytsaurus/ytsaurus/commit/4fed273e8542db023c50142f8222328971a7ebe6).
- More information about secondary indices is included in table's attributes, [cd9ebbe](https://github.com/ytsaurus/ytsaurus/commit/cd9ebbe551ac93b6e93e585e598db354cbfd1d16).
- Introduce prerequisite transactions for read & write requests in Sequoia, [cdad63a](https://github.com/ytsaurus/ytsaurus/commit/cdad63afe34631dbf054d999dbf3b477c092329d).
- Introduce TCompactTableSchema, that holds wire protobuf schema representation and lighter than TTableSchema, [666861a](https://github.com/ytsaurus/ytsaurus/commit/666861ab1251db2d645bfc5120564bf49266381e).
- Prohibit prerequisite paths to differ from execution paths, [1b244a9](https://github.com/ytsaurus/ytsaurus/commit/1b244a920a61c2771c8bd3f95eb5a5356bae883c).
- Made @schema opaque, [b353761](https://github.com/ytsaurus/ytsaurus/commit/b3537616f34b3cbac26d09f039ab4f2e8dddca9c).
- Drop `EnableExtraRefExportedObjects` in transaction server, [1f6a4ca](https://github.com/ytsaurus/ytsaurus/commit/1f6a4cac4292f7fbc3417a66c098889e96d8cdca).
- Removing of master cell without others components downtime (except for masters), [16bd5ba](https://github.com/ytsaurus/ytsaurus/commit/16bd5baf39e018085f42d8776dffefe16e648d27).
- Introduced new pipeline for cross-cell copy, [e7eea1e](https://github.com/ytsaurus/ytsaurus/commit/e7eea1ed49fb49d12d64639161e33943a4e06fa4).
- Added TSnapshotLoadContextGuard to store context and have access to readonly mode while loading snapshot, [ee94027](https://github.com/ytsaurus/ytsaurus/commit/ee9402746c38adf4b23d5166cc4f41fdc01c4f20).
- Added meta aggregated writer chunk extensions validation into master merge jobs, [de86b64](https://github.com/ytsaurus/ytsaurus/commit/de86b64ca13ed72993e83e5e6bccedcb25fff0ef).
- Reduction of TTableNode’s size via reduction of some enums & chunk requisition, [90226b0](https://github.com/ytsaurus/ytsaurus/commit/90226b0af60dffa15565e7f4642c0e0482038c96).
- Local read executor is now always enabled, [521af69](https://github.com/ytsaurus/ytsaurus/commit/521af696a57c69c7b19855b310dacae1fce7e6a9).
Fixes:
- Stop generating mutation ID for read requests. Since mutation ID is considered as part of request message generating unique mutation ID for every requests breaks object service cache, [3d1d9eb](https://github.com/ytsaurus/ytsaurus/commit/3d1d9eb212e72897130481967be753def5037315).
- Fix ids for some builtin users that were introduced in 25.2, [3750277](https://github.com/ytsaurus/ytsaurus/commit/37502779649768fed4cd392ff7e8f02805f13bb1).
- Replace TCompactTableSchema with TCompactTableSchemaPtr in table schema caches, [5e38c89](https://github.com/ytsaurus/ytsaurus/commit/5e38c89a64d6792121c17f0aea28267b8a8a4ff0).
- Use persistent response keeper for commit/abort ypress transaction, [b6da7ab](https://github.com/ytsaurus/ytsaurus/commit/b6da7abb213c375607680cec4de2bc4cfaca5cc9).
- Fix core in HydraUpdateMasterCellChunkStatistics when ChunkScanExecutor\_ makes more than one call of OnChunkScan before actual execution of commited HydraUpdateMasterCellChunkStatistics mutation, [0c2d095](https://github.com/ytsaurus/ytsaurus/commit/0c2d095bd4159c11139085e4a4e1c9b89c1262d7).
- Fix snapshot divergence in Cypress proxy tracker, [1ff5684](https://github.com/ytsaurus/ytsaurus/commit/1ff5684045afb23fa02de9dfe24897916773af43).
- Fix "list node creation is forbidden" error when setting list to attribute of unexisting node, [bca5761](https://github.com/ytsaurus/ytsaurus/commit/bca5761ce7fbc723553633961f16f06af41b348b).
- Removed full broadcast from DoGetMulticellOwningNodes, [75a99bd](https://github.com/ytsaurus/ytsaurus/commit/75a99bd4d499ac660d031e93520bead4ec8cd5d0).
- Access to exired cached table schema fix in TCompactTableSchema, [a867618](https://github.com/ytsaurus/ytsaurus/commit/a867618f451fa72293377ef5d08e55a2c9518236).
- Fixed an issue when a node could be missing some inherited attributes, if it was created with the "force" flag and overwrote another node, [86d07f9](https://github.com/ytsaurus/ytsaurus/commit/86d07f9894a3c3f98a5631b64cc7ed1145057776).
- Fix of validation revisions paths differ from execution paths, [f39e9e8](https://github.com/ytsaurus/ytsaurus/commit/f39e9e8718b08a86cf2eec60faff37f2e1eb485f).
- Forbid users create tables that are indices to themselves, [f6404a8](https://github.com/ytsaurus/ytsaurus/commit/f6404a8c9be898caea87a29ef7bd618221f9b183).
- Fixed creation of secondary indices beyond portal, [96ad84e](https://github.com/ytsaurus/ytsaurus/commit/96ad84e8567a5a017c4e73f1c4dbb3e271f21b1a).
- Drop chunk merger compats, [675d6b8](https://github.com/ytsaurus/ytsaurus/commit/675d6b8839e44677d2952c141c58fa43b0bc0268).
- Fix careful chunk requisition update in chunk merger, [996e11c](https://github.com/ytsaurus/ytsaurus/commit/996e11c7c05ea48caa519665cdb6a4a9a8a9ef99).
- Prohibit to revoke chunk\_host from cells with chunks & cypress\_node\_host from cells with portals, [5d802d7](https://github.com/ytsaurus/ytsaurus/commit/5d802d75f50c35fdf5e47b891cded0adb1b273ec).
- Fix of validation revisions paths differ from execution paths, [1663a23](https://github.com/ytsaurus/ytsaurus/commit/1663a2392a39e5f7a6ca8047145c8f031bfed64a).
- Added restriction to validate as prerequisites only mirrored cypress txs, [c5b00fa](https://github.com/ytsaurus/ytsaurus/commit/c5b00fa10a691d13c924428da75a8a93638e9e31).
- Fix statistics check while master removal, [b558b10](https://github.com/ytsaurus/ytsaurus/commit/b558b10581fe97ec9a9ef119be7424fec0ba65d5).
- Fix processing job heartbeat on not registered new cell, [4733cbb](https://github.com/ytsaurus/ytsaurus/commit/4733cbbcafd2cf4b73d59ae80938353664b0fefd).
- Secondary indices being dropped during copy/move is made explicit and requires a flag to complete, [0668453](https://github.com/ytsaurus/ytsaurus/commit/06684533f35295172063265d697ac37afe61b02f).
- Fix chunk replicator failure to respect medium specific replication factor override in certain scenarios, [d6bab2f](https://github.com/ytsaurus/ytsaurus/commit/d6bab2f7f251418db1fda526a729cb9aff735de9).
- Fix id for builtin group admins, [29529ec](https://github.com/ytsaurus/ytsaurus/commit/29529ec69ce454c03e97290c435150225e5ea36b).
- Fix nullptr dereference in HydraCreateForeignObject, [a30d422](https://github.com/ytsaurus/ytsaurus/commit/a30d422999fe9224c1bcd678b4f5aeb3a1160cd5).
- Drop legacy zookeper shard, [558b7b5](https://github.com/ytsaurus/ytsaurus/commit/558b7b5fac04c1bb6c99a7132e4ddc115e9cf0dc).
- Fix of change of master cell reliability status for exec node, [4e9becf](https://github.com/ytsaurus/ytsaurus/commit/4e9becf2dc2992ad8a714dcdcf404f1ba40758bf).
- Fix for race between tx coordinator tx commit & cell with exported object unref exported object, [5b72aad](https://github.com/ytsaurus/ytsaurus/commit/5b72aad7cafe1f0b44dd76acced1a52ecd4e7264).
- It wasn't a dangerous bug, but it produced false alert, [8a80023](https://github.com/ytsaurus/ytsaurus/commit/8a80023a50661a42abba895aacda70d118adf845).
- Fix master crash on setting YSON dictionary with duplicated keys into custom attribute, [867354b](https://github.com/ytsaurus/ytsaurus/commit/867354bffa92a4a9991d360c770e1219c4c12f81).
- Fix row comparison in shallow merge validation, so that it does not fail the job, [404a790](https://github.com/ytsaurus/ytsaurus/commit/404a790b962ee26f1a4c2085d5bfc8b223ff6199).
- Added clear of pending restart containers, [1f0d9f7](https://github.com/ytsaurus/ytsaurus/commit/1f0d9f7bccc8faae5302f68e32589f1d1a963068).
- Fix crash on reading `@local_scan_flags` attribute, [d8743cb](https://github.com/ytsaurus/ytsaurus/commit/d8743cbae113dc99a3c53612f253e45c8eab4b08).
- Non-deterministic order of YSON struct field loading leads leads to non-deterministic error in case of absence of two or more required fields. Since error message is a part of response for master mutation this could lead to "state hashes differ" alert on master, [d907ada](https://github.com/ytsaurus/ytsaurus/commit/d907ada9984b6b711e4d5dd02d36d9e333df5dbb).

### data node
Fixes:
- Fixed chunk meta extensions absorption in meta aggregated writer, [677d2d4](https://github.com/ytsaurus/ytsaurus/commit/677d2d4d6665f87c9bd25a7e1ae6a6ca86f67a9d).
- Fix propagating TLargeColumnarStatisticsExt in MAW, [df7bc53](https://github.com/ytsaurus/ytsaurus/commit/df7bc53e516aca5eed6a34cd1e76c6b48cddc0cf).
- Fix handling unexpected state for data node hb, [5c8f8f9](https://github.com/ytsaurus/ytsaurus/commit/5c8f8f99373190429142fba6914cf196f22104d4).

### queue-agent
Features:
- Add `enable_verbose_logging` option in the dynamic config which enables verbose logging for specific objects from `verbose_logging_objects`, [67efedf](https://github.com/ytsaurus/ytsaurus/commit/67efedf6eb175baa61a2431482dbd99d3fb40689).
- Add flag to select queue export implementation, [29f63ac](https://github.com/ytsaurus/ytsaurus/commit/29f63acd14c234101a4f3b7bbab47cc8b045efad).
- Adds "controller_info" field to queue agent orchid. Currently it is used to determine stuck controller passes, and only this functionality was implemented (along with counters for controllers with errors), [528efe9](https://github.com/ytsaurus/ytsaurus/commit/528efe94acdbd618b0656d25b7ea58ed46d08f32).
- Add sum aggregation for lag metrics for consumer partitions, [e37cd27](https://github.com/ytsaurus/ytsaurus/commit/e37cd2739c99c6a0c6a6f9fde9ca82205328c224).
- Add info about last export iteration in export progress (for queue agent exports), [6ec743a](https://github.com/ytsaurus/ytsaurus/commit/6ec743a21e4f4ed8e917fc17e822875367709ad3).
- Take queue exports into account when trimming for replicated table and chaos replicated table queues, [c016ca9](https://github.com/ytsaurus/ytsaurus/commit/c016ca9c458fa2cc4f06b93e9ed2db009fc49a6c).
- Add queue agent alert metrics aggregation, [d2bf505](https://github.com/ytsaurus/ytsaurus/commit/d2bf505c9b3bafa8f0966cdd0234c4929416c293).
Fixes:
- Fix init_queue_agent_state in case directory already exists (occurs in k8s operator), [8aca0e2](https://github.com/ytsaurus/ytsaurus/commit/8aca0e254ac149a193f2b1e3b987271ef80e87fb).
- Fix write_data_weight_rate for empty partitions, [3e1dd6d](https://github.com/ytsaurus/ytsaurus/commit/3e1dd6d0daa72bef4928d0a227eaa0748d2a6751).
- Change cypress synchronizer logic such that all tables are taken into account, e.g. replicated_table_mapping table rows are checked to be correct, [8e4d941](https://github.com/ytsaurus/ytsaurus/commit/8e4d941c079e5ccfb056eac5a213f27bca6e7d86).
- Add retry backoffs to slow down misconfigured exports, [619c7dd](https://github.com/ytsaurus/ytsaurus/commit/619c7ddfb8063b5b2068bc894328a44e961b66d6).
- Prevent catastrophic split-brain between queue agent instances leading to orchid redirect loop by limiting the number of redirection and add retries, [39b014d](https://github.com/ytsaurus/ytsaurus/commit/39b014d2a51395b9d360772c2de1cd595e9e9a8e).
- Previously in case queue was re-created, and export directory was re-used without clearing export progress, queue agent would crash, because export progress would advance backwards. The behavior is fixed in this commit, [133b109](https://github.com/ytsaurus/ytsaurus/commit/133b1095f53027f51fd1df28fcdfc52c8b3071aa).
- Fix possible queue controller suspension: add timeout on `GetOrderedTabletSafeTrimRowCount` requests, [caf2de5](https://github.com/ytsaurus/ytsaurus/commit/caf2de540183252c620cec1d5e4d23e1c68c30d2).
- Wrong lock options were supplied when taking shared lock for export directory, [c459746](https://github.com/ytsaurus/ytsaurus/commit/c45974601aa021585eff787235689ea19d9235cd).
- Fix expiration of clients for chaos queues and consumers when cluster connection is changed, [bb42332](https://github.com/ytsaurus/ytsaurus/commit/bb4233226bcdcbc90ee8784dc741b17e6b543794).

### controller-agent
When the job count is explicit and an unordered map is used, early completion of job input building based on the `max_data_slice_count`, `max_data_weight_per_job`, or `max_compressed_data_size_per_job` constraints was only possible for all jobs except the last one. For the last job, these constraints were not applied because the unordered chunk pool had to guarantee the specified job count and could not form more jobs. As a result, the last job could become significantly larger, and situations where the number of data slices exceeded `max_data_slice_count` were silently ignored.
This PR skips early completion of job input building by the `max_data_slices_per_job` constraint when the job count is explicit, which helps to balance job sizes more evenly. Additionally, an alert is now raised if the number of data slices exceeds `max_data_slice_count`, correcting the previous silent behavior for the last job.
Fixes:
- Finally, this PR also skips the checks for `max_data_weight_per_job` and `max_compressed_data_size_per_job` when the job count is explicit, as there is no reason to fail the operation later when the last job is formed, [3bb3594](https://github.com/ytsaurus/ytsaurus/commit/3bb35948bb3ea1d2cc4fcc55a01231fe1e8aca65).

### proxy
Features:
- Support MutationId in CreateQueueProducerSession, [591d500](https://github.com/ytsaurus/ytsaurus/commit/591d500df1c7d88cfacb16079f821c6067b8faea).
- Add the ability to configure a user limit for a specific proxy role, [14d49a0](https://github.com/ytsaurus/ytsaurus/commit/14d49a09cad2609bc23911a6899213a2b1fa5dc8).
- Support HTTP proxies in `discover_proxies` handler, [4faac50](https://github.com/ytsaurus/ytsaurus/commit/4faac501e4a0345fd4a5ebb209673e9733e7fb3c).
- Extend impersonation functionality in HTTP protocol. It is now allowed for all unbanned superusers, [9eee43d](https://github.com/ytsaurus/ytsaurus/commit/9eee43d28df59c4b2090aa0437ced6bf225e6a3e).
- Add memory tracker for http user traffic, [3951df4](https://github.com/ytsaurus/ytsaurus/commit/3951df4f6b39503d8ad132a2bd1f12ccac4eec16).
- Allow sending/reading values larger than 16MB to RPC proxy via wire protocol to/from methods dealing with static tables, [df8fb64](https://github.com/ytsaurus/ytsaurus/commit/df8fb64910e8423e444a1694391ed21ac4fa2f55).
- Add to_lower and to_upper option to OAuth login_transformations, [0245614](https://github.com/ytsaurus/ytsaurus/commit/0245614f4647d9f409f3855c716cd920bd8f02de).
- Support native date types in arrow parser, [ecef747](https://github.com/ytsaurus/ytsaurus/commit/ecef74702e7bf47fa56befe33254816889eb2624).
- Preserve original column types (e.g., `timestamp`) in `web_json` format of `select_rows` responses, [52a927f](https://github.com/ytsaurus/ytsaurus/commit/52a927f16d1ac2c2a2e8b7c51654018cde8abb96).
- Introduce heavy/light request memory tracking, [ef3501f](https://github.com/ytsaurus/ytsaurus/commit/ef3501f25a12d227c1d1f042a059d41eb677a4f1).
- Support signature generation and validation in HTTP Proxy via Cypress public keys, [0e277d2](https://github.com/ytsaurus/ytsaurus/commit/0e277d2b95d962d3db7d5f23956ba09909b6eaaf).
- Add `require_sync_replica` parameter in `push_queue_producer` handler, [fb69207](https://github.com/ytsaurus/ytsaurus/commit/fb692076648c3607341ed4729f399f06b8492982).
- Run discover_versions to multiple components in parallel, [19409ec](https://github.com/ytsaurus/ytsaurus/commit/19409ec6b054d60e02fd953487f79a546cb09d9a).
- Add a flag `create_user_if_not_exists` in config to disable new user creation during oauth authentication. Issue #930, [8470ed6](https://github.com/ytsaurus/ytsaurus/commit/8470ed63a46beb3c483c885d62a195fbfd4ac77f).
- Add `require_password_in_authentication_commands` driver flag to allow skipping password check in authentication commands, [723db18](https://github.com/ytsaurus/ytsaurus/commit/723db18f80a3ceff00ed67d6a9cb5872b9c1ffda).
- Add cache_key_mode to control the granularity of credential caching, [df66eb5](https://github.com/ytsaurus/ytsaurus/commit/df66eb5a00ab7d338fb0972f618ad28862a2a440).
Fixes:
- Fix passing mutating options in CreateQueueProducerSession in RPC proxy, [a706adb](https://github.com/ytsaurus/ytsaurus/commit/a706adbe9e7281e15c2b672ce700fb5d07879a3d).
- Fix possible deadlock in the chunk meta cache, [7c68dbe](https://github.com/ytsaurus/ytsaurus/commit/7c68dbe45457d1254046e1d9c22c6bff55cf3138).
- Fixing the calculation of state\_counts and type\_counts in list\_jobs, [84d7713](https://github.com/ytsaurus/ytsaurus/commit/84d7713a74b8f7c311ea523408d8d42d51eb8fa6).
- Set attribute `treat_as_queue_producer=%true` during queue_producer creation, [88eac20](https://github.com/ytsaurus/ytsaurus/commit/88eac20c53b28015773e0f854ac2f62ded5fcf56).
- Send the cumulative cpu metric during the request, [0a1b5fc](https://github.com/ytsaurus/ytsaurus/commit/0a1b5fc21634c4f0283b1f8db7555bd4b3b52e85).
- Fixing the reading of tables with date type columns in arrow format, [1a23993](https://github.com/ytsaurus/ytsaurus/commit/1a239934462e269550c103cf81b813997ce473cc).
- Fix memory tracking per user, [35bbf61](https://github.com/ytsaurus/ytsaurus/commit/35bbf61052ea29a31cb104eb76f4843c41edd0e2).
- Use compression thread pool for compression of streams in HTTP proxy, [4679206](https://github.com/ytsaurus/ytsaurus/commit/4679206e05a3a1b25fdb998664c561aeeac4a995).
- Support json in arrow writer, [9f3a349](https://github.com/ytsaurus/ytsaurus/commit/9f3a34994e0a5ffe879e250540a21b9630bc5f61).
- Default UploadTransactionTimeout is 15 seconds. Default ping period is calculated as (tx.Timeout / 2). If tx.Timeout is unknown then default transaction timeout (common for all transaction types) is used which is 30 seconds. Therefore, default upload transaction ping period is equal to default upload transaction timeout. In order to fix it a new config parameter UploadTransactionPingPeriod with sane default value is introduced, [4070994](https://github.com/ytsaurus/ytsaurus/commit/40709947fa96173772f04c18189d2bba5a24badb).
- Add a type compatibility check by adding YT type to complex visitor in arrow parser, [efc5218](https://github.com/ytsaurus/ytsaurus/commit/efc5218792e83f23e1ce06b4e1f69847bb67c907).
- Embed arrow writer from http proxy in arrow encoder to avoid code duplication, [99293b6](https://github.com/ytsaurus/ytsaurus/commit/99293b6cf4c9a157209d556bc8e6f128be3832e1).
- Fix heap buffer overflow in arrow parser, [40def56](https://github.com/ytsaurus/ytsaurus/commit/40def5623bcb9880f82c9cac5a6cfe3816146db3).
- If there is no enough memory to handle RPC responses, retryable error (`Unavailable`) will be returned (instead of non-retryable error `*MemoryPressure`), [db04463](https://github.com/ytsaurus/ytsaurus/commit/db04463b87f6e0256d8d61dcd1f453d6897151fe).
- Add the ability to read tables with different number of columns in chunk meta in arrow format, [6210035](https://github.com/ytsaurus/ytsaurus/commit/6210035056c12e3b078f7a3e01b562030f946192).
- Fix `push_queue_producer` input data type in driver, [ebffb74](https://github.com/ytsaurus/ytsaurus/commit/ebffb746ada4d63b768c7627e9bdee110b686cbd).
Other:
- Add the handler that gets the job’s trace events, [8ee855e](https://github.com/ytsaurus/ytsaurus/commit/8ee855ef01ae55a6c500d6ec6029bac3b3c8260c).

### dynamic-tables
Features:
- Consider primary key prefix constrained by predicate in ORDER BY and use ordered execution if it is sufficient, [f8dbc00](https://github.com/ytsaurus/ytsaurus/commit/f8dbc005ba504073faed4dafd62406abd60fd85a).
- Add bundle controller mode without spare node assignments, [51c6b39](https://github.com/ytsaurus/ytsaurus/commit/51c6b39baeeb5686636aff8f67c610f0b752d42d).
- Allow background compaction and partition tasks to be executed within the two-level-fair-share thread pool, [55c2dfd](https://github.com/ytsaurus/ytsaurus/commit/55c2dfdd05a0529f92d384a0b1cfa0534645a000).
- `cardinality_state` and `cardinality_merge` functions for QL, [a267e20](https://github.com/ytsaurus/ytsaurus/commit/a267e20d0c744f3d048f6f5a98f21fa6a62265ca).
- Timestamp functions for arbitrary time zones are added to QL, [55178fe](https://github.com/ytsaurus/ytsaurus/commit/55178fe4ad5c92624f84d34268f1a0cb6b7eb72b).
- Support RegisterChunkReplicasOnStoresUpdate for ordered tables. Reduces the number of master requests required for reading flushed chunks via tablet node API, [155fe69](https://github.com/ytsaurus/ytsaurus/commit/155fe694477bf6d59fb3c8120cb2ee17bb34c96a).
- Casts double->(unsigned) integer now avoid undefined behaviour and function the same regardless of execution engine by clamping values and converting NaNs to zero, [8c492fa](https://github.com/ytsaurus/ytsaurus/commit/8c492fa46268add942182ea52e9ea9827af1d07c).
- Optimized writes into tables with secondary indices under certain conditions, [4066880](https://github.com/ytsaurus/ytsaurus/commit/4066880b1752a211c0909a98a978a6238a6ceb85).
- Enable decommission_through_extra_peers by default. This option significantly reduces downtime of tablet node maintenance, [c34ff21](https://github.com/ytsaurus/ytsaurus/commit/c34ff216c3d2e2454a282d01272f07475b6e7ec1).
- Implemented `array_agg` function for QL, [d656eec](https://github.com/ytsaurus/ytsaurus/commit/d656eec732e41d14fe1912a27e1f48ff9f71e216).
- Hydra changelogs may now optionally be checksummed before being sent to storage layer, [6e4a84a](https://github.com/ytsaurus/ytsaurus/commit/6e4a84a1d35cc1372939a88dbdb83cd0ab631b93).
- Allow columns with type Any to be unfolded via indices. Their contents are checked in runtime, [d0eb7ad](https://github.com/ytsaurus/ytsaurus/commit/d0eb7ad2c0e44cd0cab9a71a524a5be96a3ca942).
- Added poisoning of row-cache for better memory error detection, [178b76f](https://github.com/ytsaurus/ytsaurus/commit/178b76f813a9df7232aab85fea0f92a636f80b0c).
- Use key bounds instead of legacy keys in reshard implementation, [de94ef1](https://github.com/ytsaurus/ytsaurus/commit/de94ef12f5acb131585d3fdd67bbd76b4a9f7486).
- Smooth movement for tablets with hunks, [d5357ea](https://github.com/ytsaurus/ytsaurus/commit/d5357eaade428ed8abe2a8091d5ab04bb1bb037e).
- Add option to decrease serialization time by serializing transaction within each lock group in each row separately, [fe90e97](https://github.com/ytsaurus/ytsaurus/commit/fe90e97c3cb519298d57dc66136426db027736a1).
- An optimization - SELECT queries with GROUP BY and JOIN group rows BEFORE joining when possible, [75e8e64](https://github.com/ytsaurus/ytsaurus/commit/75e8e6439fdc8f8ea182dfcc2051f1e239e9801c).
- Added "allow_async_replica" hint to table descriptors in QL, which permits fallbacks to asynchronous replicas in selects, [62019d3](https://github.com/ytsaurus/ytsaurus/commit/62019d3da906d95aa9717a909bba16690c49ebc8).
- Add a method to return freezing or unmounting tables back to mounted state, [bbf1101](https://github.com/ytsaurus/ytsaurus/commit/bbf110130c07de7091e7f927ca5838209f1d99d7).
- Add ability to run bundle controller without instance allocator service, [46ad173](https://github.com/ytsaurus/ytsaurus/commit/46ad173713b11b8e0cd655dd1ed0e8785a4896bd).
- Simple subqueries for YTQL, [a7e0701](https://github.com/ytsaurus/ytsaurus/commit/a7e0701609febe6881d3eb078baf4c0af0878e73).
- Tablet nodes are now susceptible to Query memory limit, [13b82fe](https://github.com/ytsaurus/ytsaurus/commit/13b82fe05f8a034ce588979d6077eda4e1b1c0df).
- Introduce a protocol that allows writing to the tablet during smooth movement, [e72b84d](https://github.com/ytsaurus/ytsaurus/commit/e72b84df74d9c6c92032b94a7cda6846b34d58ee).
- Allowed bundle controller to control Query memory limits, [c6c6de4](https://github.com/ytsaurus/ytsaurus/commit/c6c6de47a8a8f0d64668a6a219e369f5c20a73ed).
- Timestamp-related functions in QL now support localtime and make use of lookup tables for improved performance, [265160e](https://github.com/ytsaurus/ytsaurus/commit/265160e382062e7e19673da27f0242a636b7c51f).
- AVG function in QL supports doubles and unsigned integers now, [d597f37](https://github.com/ytsaurus/ytsaurus/commit/d597f37096f44c7cc418da5cb986e06ed4377625).
- QL functions 'list_contains' and 'list_has_intersection' now support strongly typed composite values. 'list_contains' now also supports nulls, [aeb6b24](https://github.com/ytsaurus/ytsaurus/commit/aeb6b24220a07385ab1975b610a6af06a75ed9fc).
- Add profiling counters in tablet nodes for `pull_queue`/`pull_queue_consumer` commands, [6aebfc1](https://github.com/ytsaurus/ytsaurus/commit/6aebfc1a758092864dae6b25177ec4339bc1c2db).
- Explain query now supports replicated tables, [fcb3dba](https://github.com/ytsaurus/ytsaurus/commit/fcb3dbab1a50858856e5aa52977a185620bb4b56).
- Scan format is the new default for dynamic tables, [f2ccc73](https://github.com/ytsaurus/ytsaurus/commit/f2ccc73dbd5b2883d733b16145ae16f55e7fe272).
- Select queries now properly choose a random in-sync replica even if candidates belong to the same cluster, [efdf083](https://github.com/ytsaurus/ytsaurus/commit/efdf083a7d8cc0e7345f8b7705b87c0ec6a7ee47).
- Added total_qrouped_row_count to QL statistics, [e37b81f](https://github.com/ytsaurus/ytsaurus/commit/e37b81f5199263dd9d15ef1116cd0be0463f8145).
- Supported row cache in selects. Useful for joins with dictionary tables on full key, [bba767b](https://github.com/ytsaurus/ytsaurus/commit/bba767b3f8671bddb8f6aed77d0ee25eed16d056).
Fixes:
- Fix per-category tablet dynamic memory accounting at followers, [d147efd](https://github.com/ytsaurus/ytsaurus/commit/d147efd923a71ccad4676bf701804b94fc4b9a26).
- Signal handler stack enlarged. Enabled memory protection for signal handler stack to avoid memory corruption due to stack overflow during signal handler execution, [7ba96aa](https://github.com/ytsaurus/ytsaurus/commit/7ba96aa4b515beedb479b14ba7c0d8e4dbc81c6e).
- Fixed accounting of row cache memory, [bcadf28](https://github.com/ytsaurus/ytsaurus/commit/bcadf2893913a6743debc7012f83d6dd6fda75a4).
- Bundle controller releases spare nodes on gnd clusters correctly, [907525b](https://github.com/ytsaurus/ytsaurus/commit/907525b29183b16887eac1640e05bbe09c220743).
- Fix incorrect labels in bundle controller alerts, [4e778a7](https://github.com/ytsaurus/ytsaurus/commit/4e778a78d8dbb662d40aa9f32321b173ebef1c00).
- Bundle controller does not fail even if some bundles are configured incorrectly, [71da9d3](https://github.com/ytsaurus/ytsaurus/commit/71da9d3918e4d70567bc458fc826ae289378094a).
- Fixed `to_any` function - cast of `EValueType::Composite` to `EValueType::Any` now works as expected. Allowed some functions to work with both of these types, [20f22b7](https://github.com/ytsaurus/ytsaurus/commit/20f22b77cbfde756cf23ad13a3a11ecba1e586de).
- Fixed a bug involving unfolding secondary indices that lead to crashes when query predicate contained list_contains(expr) where expr was not a reference, [61b2b4e](https://github.com/ytsaurus/ytsaurus/commit/61b2b4e40869ef7c70a5c37a90002aee4221ff15).
- Fixed crashes in proxies when selecting from a table with a malformed computed column, [913edd3](https://github.com/ytsaurus/ytsaurus/commit/913edd308dddca0fe204cefc6269579f42b87474).
- Fixed select_rows not waiting on locks when reading via lookup, [336ab90](https://github.com/ytsaurus/ytsaurus/commit/336ab9054e164941f8e00bb7a7a65e7f7c2d555b).
- Fixed bad invoker choice when migrating to query thread pool, [8d93be7](https://github.com/ytsaurus/ytsaurus/commit/8d93be71145d5f1184451e482bc878d931c65562).
- Misconfiguration of row cache no longer leads to OOM, [7db2519](https://github.com/ytsaurus/ytsaurus/commit/7db25191b60baa3b3db0a163aa6dd881a7b96a15).
- Fixed a bug with incorrect meta size estimation in scan format which caused overzealous chunk fragmentation during compaction, [11a59e3](https://github.com/ytsaurus/ytsaurus/commit/11a59e379bb49e2ce7b4b0db975e93a08cb2b821).
- Fixed the bug where range inference produced mishapen keys and ranges, [aa7597d](https://github.com/ytsaurus/ytsaurus/commit/aa7597d67ff43009fd8f271b95b7e275df1c0344).
- Improved performance of timestamp\_floor\_week() function, [06a643c](https://github.com/ytsaurus/ytsaurus/commit/06a643c45e9df782755e7202a4ded36e0626e794).
- Fixed data corruption of floating point values in dynamic tables in scan format, [8fcbf50](https://github.com/ytsaurus/ytsaurus/commit/8fcbf507d8e1f02698058c3bbec4355d8e385ce2).
- Just noticed pdgb doesn't work for replicated tables, [cb64762](https://github.com/ytsaurus/ytsaurus/commit/cb64762aa5d4d331e1ab3f0d388d4695686ade8a).
- Timestamp_floor_*_localtime functions did not respect non-Moscow timezones. That is now fixed, [07f30b0](https://github.com/ytsaurus/ytsaurus/commit/07f30b07c73740ff7034592765195febf7277d53).
- Use physical chunk count instead of logical one in ordered dynamic tablet chunk lists, [96c1a7f](https://github.com/ytsaurus/ytsaurus/commit/96c1a7fbff6493e44f40476d3743255703164407).
- Eliminate a memory leak caused by cancelled selects, [75521e1](https://github.com/ytsaurus/ytsaurus/commit/75521e1cd3e86f6f21dfef8915c85c1e6f9fac0e).
- Join-predicate is now used in range inference for subqueries that fetch data from dictionaries, [d62d232](https://github.com/ytsaurus/ytsaurus/commit/d62d2329eed6c057e004a20eeacc29e0c9aab82b).
- Fixed bug leading to segfaults in table with nested columns, [45cb542](https://github.com/ytsaurus/ytsaurus/commit/45cb542f8c883e7d559fee880065ddc5abde2e34).
- bundle controller ignores faulty bundles to make progress, [dc149b2](https://github.com/ytsaurus/ytsaurus/commit/dc149b27843635d16d2416f09a21ffba8b4de702).
Other:
- Offload building replication card outside of main chaos slot thread. This should allow hosting large collocations of large tables inside single chaos cell, [aad9921](https://github.com/ytsaurus/ytsaurus/commit/aad9921a75ef590fef709993ee5424f9070bea02).

### queue-agent

Fix potential data loss in case of multiple exports per queue
Fixes:
- due to incorrect merging of queue export progresses, [f51f9fa](https://github.com/ytsaurus/ytsaurus/commit/f51f9fa222507243a8e7cab58b1dd8455290cd45).

### scheduler/exe_nodes

[non-opensource]
Features:
- Support setting the level of quality of service in InfiniBand networks based on the size of an operation within the module, [8687c14](https://github.com/ytsaurus/ytsaurus/commit/8687c14ad76683c018c78407761bb172c5a2c51a).

### master, controller agent
Features:
- Add bulk insert under user transaction, [3fe8c73](https://github.com/ytsaurus/ytsaurus/commit/3fe8c7325d761b81783997b5cf7bb694ff72c8c6).

### overload controller
Features:
- Add log drop tracker in overload controller, [8cd772d](https://github.com/ytsaurus/ytsaurus/commit/8cd772d009304ea80fa70fe9b562036c2e2e83a5).

### core
Features:
- Add default type for TPolymorphicYsonStruct, [f8d961e](https://github.com/ytsaurus/ytsaurus/commit/f8d961ed8041b098a0451e43bac929e24a69c0c1).
- Add slots overdraft into TAsyncSemaphore, [10ed481](https://github.com/ytsaurus/ytsaurus/commit/10ed4813f622b1d1649994d763c8635f7de3b84e).
- Add IsSet method to TYsonStruct to know which fields were actually loaded, [9db6e78](https://github.com/ytsaurus/ytsaurus/commit/9db6e7833068f8dee540972697fefe8144d2c8f1).
Fixes:
- Overdraft of async semaphore fixes, [dcf8e97](https://github.com/ytsaurus/ytsaurus/commit/dcf8e977808fafb5ff2a36d7ec77ab0d5253e653).

### map-reduce
Features:
- Add option for lower bound of user job CPU limit, [c4675d4](https://github.com/ytsaurus/ytsaurus/commit/c4675d4b55fd8a58c91d8626c13958e0f72f4e6c).
- Support ability to create separate volume to run GPU check. Add ability to configure GPU checks through operation options, [438023e](https://github.com/ytsaurus/ytsaurus/commit/438023e907174c3f2907d024f8dea8900a6ca0b2).
- Add support for NBD network disks to disk\_request, [a83d345](https://github.com/ytsaurus/ytsaurus/commit/a83d34522c977e7a712462c909fde5ab5dff6310).
- Add various job splitter options to spec, [dbcf4f2](https://github.com/ytsaurus/ytsaurus/commit/dbcf4f2a008d182deddc13b4c20a36fcd0701531).
- Remote operations are now allowed for everyone from any remote cluster, [5b24a57](https://github.com/ytsaurus/ytsaurus/commit/5b24a57a9755cf7cf99688d56d54c213d3bfc15e).
- Allow to change job_count on-the-fly for vanilla tasks, [db38272](https://github.com/ytsaurus/ytsaurus/commit/db38272c1b0402ff5c192e8a1293653904a5d401).
- Preserve job cookie for allocation in case of gang operation job restart and restart already completed jobs on incarnation switch, [e7c8ce5](https://github.com/ytsaurus/ytsaurus/commit/e7c8ce57626a7a8dd1e0b48ad0f39b2847cd5656).
- Inroduced operation incarnation controller that restart all jobs of operation on one job terminated (useful for distributed machine learning), [fb9c7d3](https://github.com/ytsaurus/ytsaurus/commit/fb9c7d3d97563cb4e7d8d80270fe1be4739606d3).
- Introduce job shell for CRI job environment, [6b18f2f](https://github.com/ytsaurus/ytsaurus/commit/6b18f2f3d836bc63e6e89d44dcce328a5bc2d958).

### controller-agent
Features:
- This commit unifies the logic for slicing by compressed data size and by data weight in the unordered chunk pool. Previously, max compressed data size per job was used to slice by compressed size, and its semantics differed from that of max data weight per job, [73ab4d8](https://github.com/ytsaurus/ytsaurus/commit/73ab4d8741e49ed462fecd6f4abd4b613f1cd258).
- Support extra jobs for gang operations. Introduce gang ranks, [d45f1f7](https://github.com/ytsaurus/ytsaurus/commit/d45f1f73d306dde623bdf432109d527c0a6fd46b).
- Add new delivery fenced connection that works on vanilla linux kernel. It may be used for cpu intensive or gpu jobs to prevent job abort on interruption, [d7861cd](https://github.com/ytsaurus/ytsaurus/commit/d7861cd3a6ad67144d7e1ec2bf508d52850ee3e8).
- Add new delivery fenced connection that works on vanilla linux kernel. It may be used for cpu intensive or gpu jobs to prevent job abort on interruption, [a2c5ef1](https://github.com/ytsaurus/ytsaurus/commit/a2c5ef13f0f305fd6cef5381dc7cd50268a28172).
- Enhance input compressed size estimation for operations with columnar statistics, [68474e7](https://github.com/ytsaurus/ytsaurus/commit/68474e7ceba85788a169b37b56421557d26a6f8f).
- Take into account inter cluster bandwidth usage when scheduling remote copy jobs, [e0af4fd](https://github.com/ytsaurus/ytsaurus/commit/e0af4fdbdea4fcab2561b803364f153078195223).
- Now controller agents always fetch schema from secondary cells, and they do so using schema ID, [af00687](https://github.com/ytsaurus/ytsaurus/commit/af0068716ea05530aade3474f15e59c7b2ab9d16).
- CAs now fetch schema from external cells by default, [b5932ab](https://github.com/ytsaurus/ytsaurus/commit/b5932ab6a734f01717bfde46812305fcef54ed81).
Other:
- Fix teleportation of a single chunk in unordered pool, [897ffff](https://github.com/ytsaurus/ytsaurus/commit/897ffff6c1ed4f7d21d52b3fb456ff8fa8b7023b).

### dynamic-tables

Tablet resource accounting (tablet count and tablet static memory) is now
by default performed on per-bundle basis instead of per-account. This is only
applied to newly deployed clusters. Configs of the existing clusters will
not be modified during the update.

To enable per-bundle accounting on the existing cluster, set the following
options:
- //sys/@config/tablet_manager/enable_tablet_resource_validation = %true
Features:
- - //sys/@config/security_manager/enable_tablet_resource_validation = %false, [4f78e41](https://github.com/ytsaurus/ytsaurus/commit/4f78e419a8eb11a7929028b9171c87206d35ef2f).

### dynamic-tables

The @resource_quota attribute for tablet cell bundles is now interned and
Features:
- mirrored with @resource_limits. The usage of the latter is preferable, [27ed1ef](https://github.com/ytsaurus/ytsaurus/commit/27ed1ef4516b0ee1c089bc107be5f3103365977a).

### master, proxy
Fixes:
- Make HTTP proxy work when master in read-only mode, [ccb0228](https://github.com/ytsaurus/ytsaurus/commit/ccb0228011eb203b079e1c544ea984dd5123712d).

### proxy/rpc-proxy
Features:
- Introduce get_current_user method in rpc and http proxies, [ab3f903](https://github.com/ytsaurus/ytsaurus/commit/ab3f903e5708a0998ff565e6f25fd4ea95e8b7fb).

### rpc-proxy

Multiproxy mode in rpc-proxy. Client can use multiproxy of one cluster
Features:
- to operate other connected clusters, [e0f98d7](https://github.com/ytsaurus/ytsaurus/commit/e0f98d75284d123ea87bbbf1abb2fc2977e03a82).
- Support dynamic reconfiguration of signature subsystem in HTTP and RPC proxy, [029f6ce](https://github.com/ytsaurus/ytsaurus/commit/029f6ce8c1eb5c3254c336129e2d616c60337b4b)

### misc-server
Features:
- Sensors and logs for the result of mlock calls, [085a74c](https://github.com/ytsaurus/ytsaurus/commit/085a74cac407e46117cae0a4f536693eab21a45c).
- Implemented stockpile relative to user-jobs memory limit (necessary for exe nodes in dynamic-tables-oriented clusters), [8b7c91b](https://github.com/ytsaurus/ytsaurus/commit/8b7c91b9bebc99d685559687145347c999707059).
- Implemented tracking of memory used for logging, [f0351fa](https://github.com/ytsaurus/ytsaurus/commit/f0351fa2aa2278c7ac804c93074e91d70e724138).
- Implemented memory tracking for chunk replica cache, [aa5053d](https://github.com/ytsaurus/ytsaurus/commit/aa5053d5b243a3356d95388fb51094e2ed43ea68).
- Implemented memory tracking for sensors, [8396ecd](https://github.com/ytsaurus/ytsaurus/commit/8396ecddde795abc6b52642c07fbe56b5b76581d).
Fixes:
- Tablet nodes used to not validate erasure coding. This is now fixed, [ae194de](https://github.com/ytsaurus/ytsaurus/commit/ae194deef92ab585ae2b75b94404530e3aa32891).
- Data nodes used to not validate block checksums before writing them on disk. This is now fixed, [f9cf7c0](https://github.com/ytsaurus/ytsaurus/commit/f9cf7c0be08354dcd77adab575fa7447e64a1e40).
- Fix UB in chunked memory pool, [ec99700](https://github.com/ytsaurus/ytsaurus/commit/ec997008c02ff7b9e934698512d07fcfd5778690).
- Fix UB in logging zstd compression, [870ca53](https://github.com/ytsaurus/ytsaurus/commit/870ca53f9a19697d1a86f9462ce3bfdfec9738b3).
- Fix a bug in RPC service where a heavy request which had been queued would use propagating storage (e.g. a trace context) from another request, [7745b84](https://github.com/ytsaurus/ytsaurus/commit/7745b84081672cfbe5ccd8c2f50498a44081ba3f).
- Improved tracking of memory used for row cache, [122fd89](https://github.com/ytsaurus/ytsaurus/commit/122fd89ce22e6eb1f6cb48672463a0c264af9069).
- Store 64-bit counters for histogram buckets, [94fe6d3](https://github.com/ytsaurus/ytsaurus/commit/94fe6d36acebe32f2609ff1b7be7547dbeeaa446).

### controller-agents, dynamic-tables
Features:
- Support remote copy for dynamic table with compression dictionaries, [0791aea](https://github.com/ytsaurus/ytsaurus/commit/0791aea8bf67e71fd2cef192116cf191bb3ea9f5).


### controller agent, native protocol
Features:
- Move operation locking output dynamic tables from controller to native protocol, [9ac2870](https://github.com/ytsaurus/ytsaurus/commit/9ac2870a4835ec47a67dffc185d57c741e5255b4).


### native-cpp-api

TClientOptions used to be typedef to NAuth::TAuthenticationOptions.
Now it is struct inherited from TAuthenticationOptions.
Other:
- Designated initializers might fail to compile, [a63d0b7](https://github.com/ytsaurus/ytsaurus/commit/a63d0b71600430fe30ee02b29a5ea340b86ef42f).

### master

Fix handling TAttributeFilter
Fixes:
- [nodiff:caesar], [488b343](https://github.com/ytsaurus/ytsaurus/commit/488b34393bb091a92befc8f6e4a6bc700da0d670).

### native api
Fixes:
- Fixed lock for concatenation with append mode, [c1f5c7e](https://github.com/ytsaurus/ytsaurus/commit/c1f5c7ed4454d1637303ad5ae4843b25ca611e04).

### dynamic-tables.
Features:
- Introduced "evaluatable schema" extension for secondary indices, which allows indexation of expressions, [bf45155](https://github.com/ytsaurus/ytsaurus/commit/bf451559e91b05f8c4136d9364c8d9d6a60a7db0).
- Introduced states for secondary indices - 'invalid', 'bijective', 'injective' and 'unknown', [81068e0](https://github.com/ytsaurus/ytsaurus/commit/81068e0145fcb6899cc8e351fcd72398ca55a763).

### core/logging
Features:
- Statically check for restricted structured log tags, [ba4146f](https://github.com/ytsaurus/ytsaurus/commit/ba4146f6489c4b7aac1a60b10fca3bbc4fe9d936).

### http-proxy/rpc-proxy

Introduce new `EnableCookies` option for PartitionTable request.
When option is enabled PartitionTable returns opaque object
TTablePartitionCookiePtr that can be passed to
CreateTablePartitionReader.

New CreateTablePartitionReader (read_table_partition) method that allows
Features:
- to read table partition without master requests, [bbfd7b6](https://github.com/ytsaurus/ytsaurus/commit/bbfd7b6ed77b83d32deaf045cd9bfd46499fb178).

### http-proxy
Features:
- Start measuring the memory usage of write-table queries, [2f2fb5d](https://github.com/ytsaurus/ytsaurus/commit/2f2fb5d20e2e1fba0eb569d85612b12a8227a09c).
- Adding the ability to track memory and drop requests for specific users, [5685b25](https://github.com/ytsaurus/ytsaurus/commit/5685b2509fcc5c5b34797d56a7d248bf7b318120).
Fixes:
- Drop only heavy request during memory overcommit, [646071a](https://github.com/ytsaurus/ytsaurus/commit/646071ac381adcf90cd4567428aa911ef6266e23).

### map-reduce

Exec node can not start multiple jobs in one allocation if told so by the spec option.
Features:
- Note that this feature must also be enabled in exec node's dynamic config to work, [ee037ac](https://github.com/ytsaurus/ytsaurus/commit/ee037ac8352969e6a43c3d087573e986e1937032).

### map-reduce

Scheduler does not publish nested_transaction_ids in operation's attributes.
Fixes:
- Please, use input_transaction_ids instead, [f230430](https://github.com/ytsaurus/ytsaurus/commit/f230430705edd51633d8603792253cb101925290).

### tools
Features:
- Adding the ability to upload files in ORC format to YT tables, [80afe15](https://github.com/ytsaurus/ytsaurus/commit/80afe15efb7226f9ceb7cd75a5c25bf851f8d587).

### core/logging

    Adds a new structured logging macro (`YT_SLOG_EVENT`) which enables convenient logging of structured messages with metadata, for example:

    ```c++
    YT_SLOG_EVENT(logger, ELogLevel::Info, "finished processing request",
                 ("response_time", resp.delta()), ("status", resp.status_code()));
Features:
- ```, [7361ff4](https://github.com/ytsaurus/ytsaurus/commit/7361ff4a4e1c5b2f6b060011d9b280a39be0c468).

### controller
Features:
- Add restart command to controller, [7eef7be](https://github.com/ytsaurus/ytsaurus/commit/7eef7be610082c92ab7608fbebe58f64bf4db42d).

### query-tracker
Features:
- Support for isTruncated flag in Query Tracker SPYT engine, [02081b4](https://github.com/ytsaurus/ytsaurus/commit/02081b43e4a71bc6e4e5730f288e96d6f755b177).
- Support for unicode symbols in SPYT engine, [d180af6](https://github.com/ytsaurus/ytsaurus/commit/d180af62e094304af36de1bd73fe7bcd3a5cb3f0).
Fixes:
- Don't throw an exception when the CHYT clique doesn't implement progress polling, [0989d61](https://github.com/ytsaurus/ytsaurus/commit/0989d614a68848ba8cc6e07a57c5786f651efef1).

### tablet-balancer
Features:
- Add `tablet-balancer` into YTsaurus `Dockerfile`. This also should be added into stable branches, [2f20462](https://github.com/ytsaurus/ytsaurus/commit/2f20462d3bf24b8c777cdf2e6040f6d78649f87d).

### map-reduce

New PatchSpec API call can be used to tweak spec at runtime.
Features:
- Now it only supports changing max_failed_job_count, but more spec options are on the way!, [f2658e3](https://github.com/ytsaurus/ytsaurus/commit/f2658e3321f06ebc30f6a39c8481cf2ed827534d).

### controller-agent, data-node

1. Support erasure encoding in read size estimation.

2. Add flag `enable_read_size_estimation` to disable read size estimation (`true` by default).
Fixes:
- 3. Fix bug in computing compression ratio in read size estimation based on heavy columnar statistics, add unit tests to address such kind of bugs, [4b3a28e](https://github.com/ytsaurus/ytsaurus/commit/4b3a28e1089de7d9bf790d912cd874b092f16696).

### master
Features:
- Enables users to authenticate with their aliases. This is a preliminary compatibility step towards migrating system users to a new naming scheme (e.g. `job` -> `yt-job`), [b52bbb5](https://github.com/ytsaurus/ytsaurus/commit/b52bbb5ffc4ff917d26b87559700f8601cdb93ec).
- Attributes `@hunk_primary_medium` and `@hunk_media` have been reworked, are now nullable and allow placing hunk chunks on a medium different from the one the rest of a table's chunks are placed on. These attributes are now respected by both chunk replicator and the initial writer. By default, there're null (absent) which places chunks on the media dictated by `@primary_medium` and `@media`. `@hunk_media` is not empty when and only when `@hunk_primary_medium` is not null; setting (non-empty) `@hunk_media` is impossible until `@hunk_primary_medium` is set, and removing `@hunk_primary_medium` empties `@hunk_media`. Changing `@hunk_primary_medium` from null to some medium adds that medium to `@hunk_media` with default replication factor, [9b877fa](https://github.com/ytsaurus/ytsaurus/commit/9b877fac2fe93be06d2b731eef573979a393cf02).


### map-reduce

Hostname in containers is now built using
Fixes:
- `slot-{slot_index}.{exec_node_hostname}` format, [fe028ee](https://github.com/ytsaurus/ytsaurus/commit/fe028eebfcd8239f7d08492474e4b95a5a90dc35).

### dynamic-tables

Fixed incompatability of AVG function in QL for the following case
1. old tablet nodes
2. new proxies
Fixes:
- 3. zero non-null aggregated values, [ef7e062](https://github.com/ytsaurus/ytsaurus/commit/ef7e062df0da5dad3efe10f6a099208aabb9da2d).

### queue-agent

Refactor and improve queue static table exports:
- Add retries.
- Limit RPS to master.
Features:
- - Change exporting mechanics: exported table (in most cases) contains data for some time interval [T; T+period). Previously, that was not the case for newly setup exports, all rows were combined in a single table, [d672221](https://github.com/ytsaurus/ytsaurus/commit/d672221167f74a72a069ab9cf9bcb9761fa45b05).

### # master
Features:

### tablet node
Features:
- Add dynamic tables chunk reincarnation - global gradual compaction, [821bb95](https://github.com/ytsaurus/ytsaurus/commit/821bb9525568bf858c63c230badf82d399693feb).
- Add lookup format with timestamp columns, [f9b5366](https://github.com/ytsaurus/ytsaurus/commit/f9b5366063f63558765708ef5b77422d8c0481f8).

### master dynamic-tables
Features:
- For master and tablet node `dump-snapshot` CLI command now accepts `snapshot-dump-mode` which could be either `content` (as usual) and `checksum` (a new option). In the latter case the binary dumps checksums for various (hierarchically nested) _scopes_ of snapshot. This mode could be used to aid diagnosing snapshot mismatch issues, [c05c317](https://github.com/ytsaurus/ytsaurus/commit/c05c3175ab646922d5e9520e6e96b215582f41ea).

### dynamic-tables

Add allow_reign_change parameter to tablet node config for testing
purposes. Any attempt to recover a tablet cell with the different
Features:
- reign will crash the node, [97d944b](https://github.com/ytsaurus/ytsaurus/commit/97d944b50be87c72369e8b675f7a1115daf332ce).

### rpc-proxy
Features:
- Support signature generation and validation via Cypress public keys, [12c8532](https://github.com/ytsaurus/ytsaurus/commit/12c85321bfd4fd41f32db7ee356345e0aee9c2b0).
Fixes:
- Fix heap use after free in arrow encoder, [7bb2920](https://github.com/ytsaurus/ytsaurus/commit/7bb2920e85a1982b1c48e751fe5cb945110b4c16).

### misc-server

Enables running several server instances (**daemons**) inside a single `ytserver` process (colloquially named **multidaemon**). These deamons will, of course, use a shared pool of singletons but will stay incompletely independent otherwise. Each daemon instance is tagged with a unique **daemon id**. Multiple instances of the same type are possible.

A good usecase for such a feature is local YT or integration testing.

Just start `ytserver-multi --config multi.yson` and enjoy. Here `multi.yson` is something like
```
{
    tcmalloc = { ... };
    tcp_dispatcher = { ... };
    logging = { ... };
    ... (other singleton configs)

    daemons = {
         master_0 = { type = master; config = { .... }; };
         master_1 = { type = master; config = { .... }; };
         master_1 = { type = master; config = { .... }; };
         http_proxy = { type = http_proxy; config = { .... }; };
         scheduler = { type = scheduler; config = { .... }; };
         controller_agent = { type = controller_agent; config = { .... }; };
    };
}
```

The full list of currently supported daemons is as follows:
- `master`
- `node`
- `scheduler`
- `http_proxy`
- `rpc_proxy`
- `cell_balancer`
- `clock`
- `controller_agent`
- `cypress_proxy`
- `discovery_server`
- `kafka_proxy`
- `master_cache`
- `queue_agent`
- `replicated_table_tracker`
- `tablet_balancer`
- `tcp_proxy`
Features:
- - `timestamp_provider`, [2986da8](https://github.com/ytsaurus/ytsaurus/commit/2986da8386705b72d1f2de8b4a6a9de21b4c05ea).

### profiling
Features:
- Add sanitization for monitoring labels, [5bebc7a](https://github.com/ytsaurus/ytsaurus/commit/5bebc7aabdc9439f49e63b8a9104e8256a273940).

### static tables
Features:
- Computations of non-materialized computed columns in static tables, [221672d](https://github.com/ytsaurus/ytsaurus/commit/221672d07a7b81987beff311ec22319d631a8278).

### map-reduce

RemoteCopy operations now set some system attributes on destination table, even if `copy_attributes` is set to false in spec.
These attributes are copied:
- `compression_codec`
- `erasure_codec`
Features:
- - `optimize_for`, [25be378](https://github.com/ytsaurus/ytsaurus/commit/25be3785e95e49e1639ccef1ff49fc7077f1e1c7).

### proxy

Support YAML format for structured data.

See more details in RFC:
Features:
- https://github.com/ytsaurus/ytsaurus/wiki/%5BRFC%5D-YAML-format-support, [7ac71a0](https://github.com/ytsaurus/ytsaurus/commit/7ac71a0404544f9cfcbf18bade54f0ed4712a612).

### proxies
Features:
- Optimizations in concatenate method, [0f943c5](https://github.com/ytsaurus/ytsaurus/commit/0f943c544db7d09c9a0a30b667e1eaef701121bf).

### proxy

Some fixes in decimal:

* Support parsing of nested `decimal128`/`decimal256` in Arrow.
* Fix bug in `decimal256` unversioned value representation --
  before this change, Arrow parser for `decimal256(n, p)` was
  always emitting strings of length 256 bits, event for n \<= 38,
  which is incorrect in the representation of YT `decimal(n, p)`
  type. Now it produces strings of variadic length (32, 64, 128
Fixes:
- or 256 bits) depending on n, similar to `decimal128(n, p)`, [58c6c65](https://github.com/ytsaurus/ytsaurus/commit/58c6c6590919a2bfbb88c9f5b833324b86623ead).

### exe_nodes
Other:
- Properly handle peer’s disconnect in NBD server, [b1f2acf](https://github.com/ytsaurus/ytsaurus/commit/b1f2acf7363a9e5dfc123f2cdf60483d3e9a37cb).
Other:
- Use thread pool for NBD queue that can be adjusted via dynamic config, [5e9c7fe](https://github.com/ytsaurus/ytsaurus/commit/5e9c7fe3167aa81403b0b4f8ced3cafd0ad544a2).

### type system

Support for decimals with precision from 35 to 76.

This PR adds decimal256 support to YT.
Additionally:
  - Decimal256 is supported in skiff as int256.
Features:
- - ClickHouse decimal precisions from 35 to 76 are supported in CHYT, [28daac5](https://github.com/ytsaurus/ytsaurus/commit/28daac5133b7df310a4873ae04bf06453334e4a6).


### UNPARSED
- Add DefaultlUserTags for user creation in YC IAM/OAuth authenticator + some refactoring.

1. Unify user creation in YC IAM & OAuth authenticators.

2. Use AsyncExpiringCache instead of AuthCache in CypressUserManager.

3. Do not cache mutating requests, e.g. CreateUser in CypressUserManager.

4. Introduced compat cache config, to migrate from TAuthCache config, to TAsyncExpiringCache config.

5. Converted TString -\> std::string around those changes.

### Changelog entry

Changed caching options in config  of CypressUserManager for OAuthAuthenticator.

Migrate to options compatible with AsyncExpiringCache ("expire\_after\_\*\_time"). Older options ("cache\_ttl", "optimistic\_cache\_ttl") are deprecated and wiil be removed in future versions.
, [1ecabbc](https://github.com/ytsaurus/ytsaurus/commit/1ecabbc9831fb6fd8b41b12feb5173309a70d21b).

- Fix for CVE-2023-33460: Memory leak in yajl 2.1.0 with use of yajl_tree_parse function

### Changelog entry

...

### Changelog category

* Bugfix

### Description for reviewers

This PR fixes a security vulnerability in yajl\_tree\_parse() that was cloned from yaml but did not receive the security patch. The original issue was reported and fixed under [likema/yajl@31531a6](https://github.com/likema/yajl/commit/31531a6e6b5641398237ce15b7e62da02d975fc6).
This PR applies the same patch to eliminate the vulnerability.

References
[GHSA-cqgm-m7h3-xgwm](https://github.com/advisories/GHSA-cqgm-m7h3-xgwm "GHSA-cqgm-m7h3-xgwm")
<https://nvd.nist.gov/vuln/detail/CVE-2023-33460>
[likema/yajl@31531a6](https://github.com/likema/yajl/commit/31531a6e6b5641398237ce15b7e62da02d975fc6)

, [f7b9064](https://github.com/ytsaurus/ytsaurus/commit/f7b9064f099d977cdfb2644f4ef11a57745049f7).

- Enable dump scope filtering for master snapshots

Add `snapshot-dump-scope-filter` option which accepts a list of space-separated scopes to be printed during snapshot dump.

Example:
```
./ytserver-master --config ytserver-master.yson --dump-snapshot 000016996.snapshot --snapshot-dump-mode content --snapshot-dump-scope-filter /part:ChunkManager.Values/values:NYT::NChunkServer::TChunk/4027-2c5500-88ce0064-b1322500
```

* Changelog entry
Type: feature
Component: master
, [cfa7aba](https://github.com/ytsaurus/ytsaurus/commit/cfa7abaef2ff719900b96c6bc3513aeaf11c2d5e).

- Enable versioned remote copy by default

### Changelog entry

Type: feature

Component: controller-agents, dynamic-tables
, [5b2ef91](https://github.com/ytsaurus/ytsaurus/commit/5b2ef9197dad1556ac75aca665f67104a8e372a3).

- YT-20044: Enable hunks remote copy by default

### Changelog entry

Type: feature

Component: controller-agents, dynamic-tables
, [9f2c5f4](https://github.com/ytsaurus/ytsaurus/commit/9f2c5f4fe77adc6498c3a61c2c44019f3c6fecde).

- Enable two random choices write target allocation by default

### Changelog entry
Type:      feature
Component: master
, [0864665](https://github.com/ytsaurus/ytsaurus/commit/0864665cc5c1be0b5a9f66632cead85f39f2c8e9).

- YT-24027 Pass error to job proxy in job fail request

### Changelog entry

Pass specific error instead of `Job failed by external request`
, [bc9b656](https://github.com/ytsaurus/ytsaurus/commit/bc9b6564a4248f955d8efe2668fac0262d58dfc8).

- YT-24060: Use lookup join when left subplan is selective

\* Changelog entry
Type: Use lookup join when left subplan is selective
Component: dynamic-tables
, [03d25a9](https://github.com/ytsaurus/ytsaurus/commit/03d25a9e8cdd11912ffc2918a97f437b0278ada4).

- YT-20044: Support erasure hunk chunks remote copy

### Changelog entry

Type: feature

Component: controller-agents, dynamic-tables
, [2b783b0](https://github.com/ytsaurus/ytsaurus/commit/2b783b04de6e5ade76d159ce05e674bb9545b50f).

- add paps to dsp event link factors

### Changelog entry

Add new method to SensorOwner
, [821c7bf](https://github.com/ytsaurus/ytsaurus/commit/821c7bfca6a47065c51c696828e9311cd2398f65).

- YT-22937: Group by with LIMIT and without ORDER BY is done in parallel

\* Changelog entry

Type: fix

Component:dynamic-tables

GROUP BY \+ LIMIT without ORDER BY is now executed in parallel, unless group key has common prefix with table key or all aggregate functions are ‘first‘. This change affects the behaviour of WITH TOTALS operator - in the aforementioned scenarios the totals are now calculated irrespective of LIMIT.
, [c296f24](https://github.com/ytsaurus/ytsaurus/commit/c296f24846653dff7b7e6bc2b3c913e05fa479ce).

- Fix imaginary chunk locations compat

* Changelog entry
  Type: fix
  Component: master
, [f591951](https://github.com/ytsaurus/ytsaurus/commit/f591951182e9555c7ca58173ec14a75e7b6d41a7).


- YT-20044: Remote copy for dynamic tables with hunk chunks

Support remote copy for dynamic table with hunk chunks.

- Still doesn't work for tables with compression dictionaries.

- Still doesn't work for tables with erasure encoded hunks, mainly due to unsupported remote copy for tables with striped erasure.

Remote copy scheme:

* fetch hunk chunk specs (same as for regular chunks);

* remote copy hunk chunks (TRemoteCopyHunkTask), each job returns HunkChunkIdMapping (old -\> new);

* add HunkChunkIdMapping to remote copy spec to patch chunk meta;

* remote copy chunks (TRemoteCopyTask);

* get hunk chunk list ids for output table;

* attach hunks to chunk lists in which tablets they are used.

Throw an error if the table has compression dictionary config in `@mount_config`.

Throw an error if a static table somehow has a non-empty HunkChunks list.

### Changelog entry

Type: feature

Component: controller-agents, dynamic-tables
, [34f16d0](https://github.com/ytsaurus/ytsaurus/commit/34f16d0fd4c307134608f27cfb5cc028b3cbc771).



- YT-18541: Sequoia response keeper & cypress dyn config in tests

* Changelog entry
  Type: introduce Sequoia response keeper
  Component: master
, [f886fa1](https://github.com/ytsaurus/ytsaurus/commit/f886fa13b8efa2c0959587a6e0bc6f5a5541a846).




---
# OLD YTsaurus 25.1.0 release notes:

_To install YTsaurus Server 25.1.0 [update](https://github.com/ytsaurus/ytsaurus-k8s-operator/releases/tag/release%2F0.22.0) the k8s-operator to version 0.22.0._ (TODO: поправить ссылку и версию)

## Significant changes

### API
  - Enhancement of operations/jobs API.
  - Introduced requests memory tracking in HTTP proxies.

### Compute
  - Implemented permission validation for operations using access control objects.
  - Gang-operations gone production.
  - Introduced PatchSpec API to modify operation spec at runtime.
  - [experimental] Remote copy scheduler now considers inter-cluster bandwidth limits.
  - Introduced job shell for CRI-based job environments.

### Storage
  - Supported `decimal256` type.
  - Support non-materialized computed column evaluation in static tables.

### Queues
  - [experimental] Support more efficient queue export.

### Query language features
  - Added `allow_async_replica` hint to QL table descriptors to enable fallback to async replicas in selects.
  - Timestamp functions in QL now support localtime  and use lookup tables for better performance.
  - QL AVG  function now supports doubles and unsigned integers.
  - Functions list_contains  and list_has_intersection  in QL now support strongly typed composite values and nulls.
  - `EXPLAIN` query now works with replicated tables.

### Dynamic tables
  - Implemented gradual global compaction ("chunk reincarnation") for dynamic tables.
  - Supported remote copy for dynamic tables with hunk chunks.

### Default values
 - Changed default read format to scan  for dynamic tables.
 - Enabled versioned remote copy by default.
 - Enabled remote copy of hunk chunks by default.
 - Enabled two-random-choices allocation strategy for write targets by default.

## Full changelog

### Scheduler and GPU

#### New Features & Changes:
- Added alert for unrecognized options in the pool tree config, [6b2770b](https://github.com/ytsaurus/ytsaurus/commit/6b2770b65a51766fbd1ad53d81d6b409a2115f00).
- Added support for generating temporary tokens valid for the duration of an operation, stored in the operation’s secure vault, [c91fd05](https://github.com/ytsaurus/ytsaurus/commit/c91fd057421160254f41d6c394673bf654fc358d).
- Added an option to only allow gang operations to start in FIFO pools, [edcac9a](https://github.com/ytsaurus/ytsaurus/commit/edcac9a3e348b18fd03cb82fb9e15e782b1b4a58).
- Implemented permission validation for operations using access control objects, [bd64281](https://github.com/ytsaurus/ytsaurus/commit/bd64281b11d8fef1a8f497c07ee1a0c5372073d9).
- Enhancement of operations/jobs API:
  - Introduced `attributes` and `events` in `list_jobs`  [25a405d0c88](https://github.com/ytsaurus/ytsaurus/commit/25a405d0c88).
  - Access to operations archive and `//sys/operations` is closed by default.
  - Added operation incarnations to archive and supported corresponding filter in API [6601c8dbbb1](https://github.com/ytsaurus/ytsaurus/commit/6601c8dbbb1).
- Added support for managing operations within `manage` right on pool [177380edfed](https://github.com/ytsaurus/ytsaurus/commit/177380edfed). 
- Supported new logic for calculating cpu limit overcommit [d6d1d08a91f](https://github.com/ytsaurus/ytsaurus/commit/d6d1d08a91f).
- Added ability to run GPU checks in isolated volumes and configure them via operation options, [631f328](https://github.com/ytsaurus/ytsaurus/commit/631f3288fa3eb07176c777c93bcf3afddfaf30dc).

#### Fixes & Optimizations:
- Fixed bug when `offloading` and `schedule_in_single_tree` options specified simultaneously [e36e910b718](https://github.com/ytsaurus/ytsaurus/commit/e36e910b718)
- Fixed fair share truncation in FIFO pools for single allocation vanillas [5d8e22b67fa](https://github.com/ytsaurus/ytsaurus/commit/5d8e22b67fa).
- Dropped some scheduler compats and legacy options.

### Queue Agent

#### New Features & Changes:
- [experimental] Supported more efficient queue export, [1aa6e37](https://github.com/ytsaurus/ytsaurus/commit/1aa6e3749839da9451dadfbc094853810f8e0754).
- Added `controller_info` field to queue agent Orchid for detecting stuck controller passes and tracking error counters, [74be9b4](https://github.com/ytsaurus/ytsaurus/commit/74be9b4ab44689d56f8110dc2313e1dc7c1e3057).
- Export progress now includes details about the last export iteration, [6ec743a](https://github.com/ytsaurus/ytsaurus/commit/6ec743a21e4f4ed8e917fc17e822875367709ad3).
- Aggregated alert metrics for the queue agent have been added, [d2bf505](https://github.com/ytsaurus/ytsaurus/commit/d2bf505c9b3bafa8f0966cdd0234c4929416c293).
- Refactored static table export logic:
  - Added retries.
  - Introduced RPS limits for master.
  - Changed export window logic to [T; T+period) instead of exporting all rows at once, [6bb4caa](https://github.com/ytsaurus/ytsaurus/commit/6bb4caa0a16d2e2d9a47e89c41bdb7ecb36bc2d9).

#### Fixes & Optimizations:
- Added retry backoffs to avoid overloading in case of misconfigured exports, [ae4ead4](https://github.com/ytsaurus/ytsaurus/commit/ae4ead4a1e9e5b86bbc9ffde2637488fb1dbe6ff).
- Fixed crash when reusing an export directory after recreating a queue without resetting export progress, [49826ed](https://github.com/ytsaurus/ytsaurus/commit/49826ed8d9872d3d094224e0811335a2647ef7c3).

### Proxy

#### New Features & Changes:
- Added support for HTTP proxies in the `discover_proxies` handler, [830e543](https://github.com/ytsaurus/ytsaurus/commit/830e543c1bbde6069180bdf451c807ff0175bdb6).
- Preserved original column types (e.g., `timestamp`) in `web_json` responses from `select_rows`, [f4eb42d](https://github.com/ytsaurus/ytsaurus/commit/f4eb42d1b4e8521b8d70d83ec19ef50cb63647c5).
- Enabled signature generation and verification in HTTP proxy using Cypress public keys, [f8d0c7d](https://github.com/ytsaurus/ytsaurus/commit/f8d0c7d4f096d335b7fc5313f360dcab6d47ceb2).
- Introduced memory tracking for light/heavy HTTP requests, [06f7aeb](https://github.com/ytsaurus/ytsaurus/commit/06f7aeb2a484a802b4a401fcfd0c3216c9cdc33f).
- Added `require_sync_replica` parameter to the `push_queue_producer` handler, [1324b1b](https://github.com/ytsaurus/ytsaurus/commit/1324b1bb4aa2ec33249447dcc38257836b9e5ca0).
- Enabled parallel execution of `discover_versions` across components, [f06afce](https://github.com/ytsaurus/ytsaurus/commit/f06afce8d73c34082343b85f577f8ae3edcb114d).
- Added `create_user_if_not_exists` config option to prevent user creation during OAuth authentication (Issue #930), [8470ed6](https://github.com/ytsaurus/ytsaurus/commit/8470ed63a46beb3c483c885d62a195fbfd4ac77f).
- Added `require_password_in_authentication_commands` flag to allow skipping password checks in auth commands, [723db18](https://github.com/ytsaurus/ytsaurus/commit/723db18f80a3ceff00ed67d6a9cb5872b9c1ffda).
- Introduced `cache_key_mode` to control the granularity of credential caching, [df66eb5](https://github.com/ytsaurus/ytsaurus/commit/df66eb5a00ab7d338fb0972f618ad28862a2a440).
- Added `EnableCookies` option to `PartitionTable` request, which returns an opaque cookie for `CreateTablePartitionReader`, [f2f1ce6](https://github.com/ytsaurus/ytsaurus/commit/f2f1ce6039fd84e6cd13341e90db0a834ea1580e).
- Added `CreateTablePartitionReader` method to read a table partition without master requests, [f2f1ce6](https://github.com/ytsaurus/ytsaurus/commit/f2f1ce6039fd84e6cd13341e90db0a834ea1580e).
- Added support for signature validation using Cypress public keys, [12c8532](https://github.com/ytsaurus/ytsaurus/commit/12c85321bfd4fd41f32db7ee356345e0aee9c2b0).
- Added a handler to retrieve job trace events, [8ee855e](https://github.com/ytsaurus/ytsaurus/commit/8ee855ef01ae55a6c500d6ec6029bac3b3c8260c).

#### Fixes & Optimizations:
- Switched to using a dedicated thread pool for HTTP stream compression, [4f61857](https://github.com/ytsaurus/ytsaurus/commit/4f61857cbabea72e403b269f361de5b01bb6d746).
- Added type compatibility checks in the Arrow parser using YT-specific types, [bd0a6ff](https://github.com/ytsaurus/ytsaurus/commit/bd0a6ff376a1c2ec28e10d4ee4d476d70bb8a131).
- Introduced `UploadTransactionPingPeriod` config to correctly handle upload transaction timeouts, [f10f749](https://github.com/ytsaurus/ytsaurus/commit/f10f749527d924fece0e52a0248cf0c58ed8d313).
- Embedded HTTP proxy Arrow writer directly into the Arrow encoder to remove duplication, [99293b6](https://github.com/ytsaurus/ytsaurus/commit/99293b6cf4c9a157209d556bc8e6f128be3832e1).
- Enabled reading of Arrow tables with different column counts in chunk metadata, [6210035](https://github.com/ytsaurus/ytsaurus/commit/6210035056c12e3b078f7a3e01b562030f946192).
- Fixed incorrect data type in driver for `push_queue_producer` input, [ebffb74](https://github.com/ytsaurus/ytsaurus/commit/ebffb746ada4d63b768c7627e9bdee110b686cbd).
- Decimal improvements:
  - Added support for nested `decimal128` and `decimal256` in Arrow.
  - Fixed incorrect fixed-length encoding of `decimal256(n, p)` for small precisions, now variable length like `decimal128`, [58c6c65](https://github.com/ytsaurus/ytsaurus/commit/58c6c6590919a2bfbb88c9f5b833324b86623ead).

### Dynamic Tables

#### New Features & Changes:
- Added row-cache poisoning to help detect memory errors, [4933fe9](https://github.com/ytsaurus/ytsaurus/commit/4933fe97dd68a40b2c5cdce4d2aa77000fdfb8dc).
- Added `allow_async_replica` hint to QL table descriptors to enable fallback to async replicas in selects, [27ac9b9](https://github.com/ytsaurus/ytsaurus/commit/27ac9b90f5d50dfc63490d86f24fb88bc042e74b).
- Added a method to return freezing or unmounting tables to the mounted state, [cdb2027](https://github.com/ytsaurus/ytsaurus/commit/cdb2027bf1b1de28a9a025a14375da5cd29bcd75).
- Enabled lookups to use the fair-share thread pool, [b19ecb3](https://github.com/ytsaurus/ytsaurus/commit/b19ecb34beae00c66f1c11ad3e6a19681f711087).
- Introduced a protocol that allows writing to tablets during smooth movement, [3ab47cd](https://github.com/ytsaurus/ytsaurus/commit/3ab47cd930accca3d38fac269e67b8ae8862d29b).
- Bundle controller can now manage memory limits for queries, [c6c6de4](https://github.com/ytsaurus/ytsaurus/commit/c6c6de47a8a8f0d64668a6a219e369f5c20a73ed).
- Timestamp functions in QL now support `localtime` and use lookup tables for better performance, [265160e](https://github.com/ytsaurus/ytsaurus/commit/265160e382062e7e19673da27f0242a636b7c51f).
- QL `AVG` function now supports doubles and unsigned integers, [d597f37](https://github.com/ytsaurus/ytsaurus/commit/d597f37096f44c7cc418da5cb986e06ed4377625).
- Functions `list_contains` and `list_has_intersection` in QL now support strongly typed composite values and nulls, [aeb6b24](https://github.com/ytsaurus/ytsaurus/commit/aeb6b24220a07385ab1975b610a6af06a75ed9fc).
- Added profiling counters for `pull_queue` and `pull_queue_consumer` commands on tablet nodes, [6aebfc1](https://github.com/ytsaurus/ytsaurus/commit/6aebfc1a758092864dae6b25177ec4339bc1c2db).
- `EXPLAIN` query now works with replicated tables, [fcb3dba](https://github.com/ytsaurus/ytsaurus/commit/fcb3dbab1a50858856e5aa52977a185620bb4b56).
- Changed default read format to `scan` for dynamic tables, [f2ccc73](https://github.com/ytsaurus/ytsaurus/commit/f2ccc73dbd5b2883d733b16145ae16f55e7fe272).
- Select queries now choose random in-sync replicas even from the same cluster, [efdf083](https://github.com/ytsaurus/ytsaurus/commit/efdf083a7d8cc0e7345f8b7705b87c0ec6a7ee47).
- Added `total_grouped_row_count` to QL statistics, [e37b81f](https://github.com/ytsaurus/ytsaurus/commit/e37b81f5199263dd9d15ef1116cd0be0463f8145).
- Enabled row-cache support for selects, useful for dictionary-style joins, [bba767b](https://github.com/ytsaurus/ytsaurus/commit/bba767b3f8671bddb8f6aed77d0ee25eed16d056).
- Implemented gradual global compaction ("chunk reincarnation") for dynamic tables, [6d405af](https://github.com/ytsaurus/ytsaurus/commit/6d405af0192ab66acf71bccbf38f2f02fda966bc).
- Added support for lookup format with timestamp columns, [180af7c](https://github.com/ytsaurus/ytsaurus/commit/180af7c4b45cacaa66783809c9c7b4759c385348).
- Added `allow_reign_change` parameter to tablet node config for crash-on-reign-change testing, [3754c50](https://github.com/ytsaurus/ytsaurus/commit/3754c50c141d89ef9ce6fe6a40df24e941d900ba).
- Introduced states for secondary indices: `invalid`, `bijective`, `injective`, and `unknown`, [81068e0](https://github.com/ytsaurus/ytsaurus/commit/81068e0145fcb6899cc8e351fcd72398ca55a763).
- Enabled versioned remote copy by default, [0862748](https://github.com/ytsaurus/ytsaurus/commit/08627486d980cc99aa0e8ec14104c7c6fbf43dea).
- Added support for remote copy of erasure-coded hunk chunks, [2b783b0](https://github.com/ytsaurus/ytsaurus/commit/2b783b04de6e5ade76d159ce05e674bb9545b50f).
- `GROUP BY + LIMIT` without `ORDER BY` is now executed in parallel unless certain conditions apply. Affects behavior of `WITH TOTALS`, [c296f24](https://github.com/ytsaurus/ytsaurus/commit/c296f24846653dff7b7e6bc2b3c913e05fa479ce).
- Remote copy for dynamic tables with hunk chunks is now supported (except with compression dictionaries and striped erasure), [34f16d0](https://github.com/ytsaurus/ytsaurus/commit/34f16d0fd4c307134608f27cfb5cc028b3cbc771).
- `dump-snapshot` command now supports `checksum` mode to help debug snapshot mismatches, [5daa913](https://github.com/ytsaurus/ytsaurus/commit/5daa91303d7210689ecb117614b908523bd429af).

#### Fixes & Optimizations:
- Fixed float precision issues in scan reads by serializing floats as doubles, [0b78e7a](https://github.com/ytsaurus/ytsaurus/commit/0b78e7ad5b4a4ec48ece1f92501172bbeff8ec6d).
- Fixed incorrect timezone behavior in `timestamp_floor_*_localtime` functions, [17f3dd1](https://github.com/ytsaurus/ytsaurus/commit/17f3dd1debf37d5b2a0222cf3d906b40e523ae12).
- Switched from logical to physical chunk count in ordered dynamic tablet chunk lists, [2efe013](https://github.com/ytsaurus/ytsaurus/commit/2efe013a9ba51a105c3ce490b6cffdcdcc415c36).
- Use lookup joins automatically when the left subplan is selective, [4b8b207](https://github.com/ytsaurus/ytsaurus/commit/4b8b207a6ea179d480bc05f5478a226d31c3da99).
- Fixed segfaults when reading tables with nested columns, [45cb542](https://github.com/ytsaurus/ytsaurus/commit/45cb542f8c883e7d559fee880065ddc5abde2e34).
- Bundle controller now skips faulty bundles instead of blocking progress, [dc149b2](https://github.com/ytsaurus/ytsaurus/commit/dc149b27843635d16d2416f09a21ffba8b4de702).

### MapReduce

#### New Features & Changes:
- Added various job splitter options to operation specs, [e2998a4](https://github.com/ytsaurus/ytsaurus/commit/e2998a41e1794bfc139709f1df6cfd282cf82e33).
- Preserved job cookies during gang operation restarts and allowed restarting already completed jobs on incarnation switch, [e3f7655](https://github.com/ytsaurus/ytsaurus/commit/e3f7655698256ea6c257171d17ba8af7f130a299).
- Added operation incarnation controller that restarts all jobs if one terminates (useful for distributed ML), [fb9c7d3](https://github.com/ytsaurus/ytsaurus/commit/fb9c7d3d97563cb4e7d8d80270fe1be4739606d3).
- Introduced job shell for CRI-based job environments, [6b18f2f](https://github.com/ytsaurus/ytsaurus/commit/6b18f2f3d836bc63e6e89d44dcce328a5bc2d958).
- Allowed dynamic updates to `job_count` for vanilla tasks, [3a5cfef](https://github.com/ytsaurus/ytsaurus/commit/3a5cfef7f0a2a87cd5b48637d03467dc49f82f91).
- Introduced `PatchSpec` API to modify operation spec at runtime (initially supports `max_failed_job_count`), [3a5cfef](https://github.com/ytsaurus/ytsaurus/commit/3a5cfef7f0a2a87cd5b48637d03467dc49f82f91).
- `RemoteCopy` operations now always copy key system attributes (`compression_codec`, `erasure_codec`, `optimize_for`) even if `copy_attributes` is false, [25be378](https://github.com/ytsaurus/ytsaurus/commit/25be3785e95e49e1639ccef1ff49fc7077f1e1c7).
- Remote copy scheduler now considers inter-cluster bandwidth limits, [e0af4fd](https://github.com/ytsaurus/ytsaurus/commit/e0af4fdbdea4fcab2561b803364f153078195223).
- Controller agents now always fetch schemas from secondary cells using schema IDs, [af00687](https://github.com/ytsaurus/ytsaurus/commit/af0068716ea05530aade3474f15e59c7b2ab9d16).

#### Fixes & Optimizations:
- Fixed a bug where teleportation of a single chunk in unordered pool could fail, [897ffff](https://github.com/ytsaurus/ytsaurus/commit/897ffff6c1ed4f7d21d52b3fb456ff8fa8b7023b).

### Master Server

#### New Features & Changes:
- Added metrics for read/write request rate limits and request queue size per user, [0052341](https://github.com/ytsaurus/ytsaurus/commit/0052341c563cc3c9eb2a3bdca11aaf7d36eabce4).
- Prevented prerequisite paths from differing from execution paths, [50156f0](https://github.com/ytsaurus/ytsaurus/commit/50156f0aa5382824a725ab27d3d1b2dc6210293b).
- Support opaqueness for `@schema` attribute, [4f2c6ad](https://github.com/ytsaurus/ytsaurus/commit/4f2c6ad11f2bc951642546e33b790705911cee3d).
- Allowed master cell removal without downtime of other components (except masters), [16bd5ba](https://github.com/ytsaurus/ytsaurus/commit/16bd5baf39e018085f42d8776dffefe16e648d27).
- Introduced a new pipeline for cross-cell copy operations, [e7eea1e](https://github.com/ytsaurus/ytsaurus/commit/e7eea1ed49fb49d12d64639161e33943a4e06fa4).
- Added `TSnapshotLoadContextGuard` to provide access to readonly mode during snapshot loading, [ee94027](https://github.com/ytsaurus/ytsaurus/commit/ee9402746c38adf4b23d5166cc4f41fdc01c4f20).
- Added validation of meta aggregated writer chunk extensions during master merge jobs, [de86b64](https://github.com/ytsaurus/ytsaurus/commit/de86b64ca13ed72993e83e5e6bccedcb25fff0ef).
- Reduced `TTableNode` memory usage by optimizing enums and chunk requisition fields, [90226b0](https://github.com/ytsaurus/ytsaurus/commit/90226b0af60dffa15565e7f4642c0e0482038c96).
- Always enabled the local read executor, [521af69](https://github.com/ytsaurus/ytsaurus/commit/521af696a57c69c7b19855b310dacae1fce7e6a9).
- Reworked `@hunk_primary_medium` and `@hunk_media` attributes:
  - They are now nullable.
  - Hunk chunks can be placed on a different medium than table chunks.
  - Replication is respected by the chunk replicator and initial writer.
  - Setting and clearing behavior is now well-defined, [508e000](https://github.com/ytsaurus/ytsaurus/commit/508e000430a6637a030c1575c7963efe1e37723a).
- Added `snapshot-dump-scope-filter` option to limit output during master snapshot dumps, [8a73474](https://github.com/ytsaurus/ytsaurus/commit/8a734741b3b893596562e8b0968a82983679ea41).
- Enabled two-random-choices allocation strategy for write targets by default, [1a153fb](https://github.com/ytsaurus/ytsaurus/commit/1a153fb75b539f97bb3534cbd2a24b5405c4c91c).
- Introduced Sequoia response keeper for tracking responses, [f886fa1](https://github.com/ytsaurus/ytsaurus/commit/f886fa13b8efa2c0959587a6e0bc6f5a5541a846).
- Added `checksum` mode to `dump-snapshot` CLI command for debugging snapshot mismatches, [5daa913](https://github.com/ytsaurus/ytsaurus/commit/5daa91303d7210689ecb117614b908523bd429af).
- Enabled non-materialized computed column evaluation in static tables, [221672d](https://github.com/ytsaurus/ytsaurus/commit/221672d07a7b81987beff311ec22319d631a8278).

#### Fixes & Optimizations:
- Fixed validation error when prerequisite and execution paths differ, [76ceba0](https://github.com/ytsaurus/ytsaurus/commit/76ceba0c03c5fce8bc042dcb3726a3997a2153d5).
- Prevented users from creating tables that are indices to themselves, [f384a9f](https://github.com/ytsaurus/ytsaurus/commit/f384a9f9ea286f4cc4b018498bca6596664c0c85).
- Fixed chunk replicator to correctly handle medium-specific replication overrides, [2e0ca64](https://github.com/ytsaurus/ytsaurus/commit/2e0ca6446ad66eeba31e4c3a2b91d56bf11c0293).
- Fixed chunk requisition updates during merging, [29cc496](https://github.com/ytsaurus/ytsaurus/commit/29cc4968ed660253c6b8167993a67684a716eb9f).
- Fixed duplicate validation issue on paths, [3beea00](https://github.com/ytsaurus/ytsaurus/commit/3beea00256a370a74e5a9c1cb4b56e437a4159ad).
- Fixed master statistics check on cell removal, [2e93998](https://github.com/ytsaurus/ytsaurus/commit/2e9399802d02177cc0cd82069da18e09f5ade73a).
- Fixed handling of replication override in chunk replicator (duplicate fix), [8c711f8](https://github.com/ytsaurus/ytsaurus/commit/8c711f8b07d3f3ee55b7b4fb503b736072b66cdb).
- Fixed group ID for built-in `admins` group, [f687614](https://github.com/ytsaurus/ytsaurus/commit/f687614331b358448d59af9438dfb7398a4909e0).
- Fixed crash caused by null pointer dereference in `HydraCreateForeignObject`, [8ba1cab](https://github.com/ytsaurus/ytsaurus/commit/8ba1cabb0ccf6c958374ea2fe4948762609a1823).
- Removed legacy ZooKeeper shard code, [c0482a7](https://github.com/ytsaurus/ytsaurus/commit/c0482a74746e10d16900608dfdf7c4455a81a751).
- Fixed reliability status updates for exec nodes, [4e9becf](https://github.com/ytsaurus/ytsaurus/commit/4e9becf2dc2992ad8a714dcdcf404f1ba40758bf).
- Fixed race between transaction commit and exported object cleanup, [5b72aad](https://github.com/ytsaurus/ytsaurus/commit/5b72aad7cafe1f0b44dd76acced1a52ecd4e7264).
- Eliminated false alerts caused by harmless exported object races, [8a80023](https://github.com/ytsaurus/ytsaurus/commit/8a80023a50661a42abba895aacda70d118adf845).
- Fixed crash when setting a YSON dictionary with duplicate keys into a custom attribute, [867354b](https://github.com/ytsaurus/ytsaurus/commit/867354bffa92a4a9991d360c770e1219c4c12f81).
- Fixed row comparison logic in shallow merge validation, [404a790](https://github.com/ytsaurus/ytsaurus/commit/404a790b962ee26f1a4c2085d5bfc8b223ff6199).
- Cleared pending container restarts to avoid reinitialization issues, [1f0d9f7](https://github.com/ytsaurus/ytsaurus/commit/1f0d9f7bccc8faae5302f68e32589f1d1a963068).
- Fixed crash when reading `@local_scan_flags` attribute, [d8743cb](https://github.com/ytsaurus/ytsaurus/commit/d8743cbae113dc99a3c53612f253e45c8eab4b08).
- Fixed non-deterministic error messages caused by unordered YSON fields, [d907ada](https://github.com/ytsaurus/ytsaurus/commit/d907ada9984b6b711e4d5dd02d36d9e333df5dbb).
- Fixed compatibility issue with imaginary chunk locations, [f591951](https://github.com/ytsaurus/ytsaurus/commit/f591951182e9555c7ca58173ec14a75e7b6d41a7).

### Other

#### New Features & Changes:
- Added memory usage tracking for logging, [f0351fa](https://github.com/ytsaurus/ytsaurus/commit/f0351fa2aa2278c7ac804c93074e91d70e724138).
- Added memory usage tracking for chunk replica cache, [aa5053d](https://github.com/ytsaurus/ytsaurus/commit/aa5053d5b243a3356d95388fb51094e2ed43ea68).
- Added memory usage tracking for sensors, [8396ecd](https://github.com/ytsaurus/ytsaurus/commit/8396ecddde795abc6b52642c07fbe56b5b76581d).
- Introduced support for running multiple daemons in a single `ytserver` process (multidaemon mode), [2986da8](https://github.com/ytsaurus/ytsaurus/commit/2986da8386705b72d1f2de8b4a6a9de21b4c05ea).
- Added sanitization of monitoring labels, [5bebc7a](https://github.com/ytsaurus/ytsaurus/commit/5bebc7aabdc9439f49e63b8a9104e8256a273940).
- Added support for `decimal256` type (up to 76 digits precision), including Skiff format as `int256`, [implicit].
- Added `message_level_overrides` option to logging config for fine-grained runtime control, [4e13e2a](https://github.com/ytsaurus/ytsaurus/commit/4e13e2a32db1cb46272330c131c1c4ca3f50994d).

#### Fixes & Optimizations:
- Fixed a bug where queued heavy RPC requests could incorrectly reuse storage (e.g. trace context) from unrelated requests, [6bd19a0](https://github.com/ytsaurus/ytsaurus/commit/6bd19a014d512d4d5f2bcac54ae2087f65cce3f9).
- Improved tracking of row cache memory usage, [122fd89](https://github.com/ytsaurus/ytsaurus/commit/122fd89ce22e6eb1f6cb48672463a0c264af9069).
- Histogram counters now use 64-bit values, [94fe6d3](https://github.com/ytsaurus/ytsaurus/commit/94fe6d36acebe32f2609ff1b7be7547dbeeaa446).

### data node (Todo: унести куда-то)

#### Fixes:
- Fixed propagation of `TLargeColumnarStatisticsExt` in MAW, [bee2ba3](https://github.com/ytsaurus/ytsaurus/commit/bee2ba31007789d05a6799a7e38add72dab6a8b7).
- Fixed handling of unexpected state in data node heartbeat logic, [2e16721](https://github.com/ytsaurus/ytsaurus/commit/2e16721f4f2aec16089ee6eae580e8bca03347ba).

### exe_nodes (Todo: унести куда-то)

#### Other:
- Properly handled peer disconnects in the NBD server, [b1f2acf](https://github.com/ytsaurus/ytsaurus/commit/b1f2acf7363a9e5dfc123f2cdf60483d3e9a37cb).
- NBD queue now uses a dedicated thread pool, configurable via dynamic config, [5e9c7fe](https://github.com/ytsaurus/ytsaurus/commit/5e9c7fe3167aa81403b0b4f8ced3cafd0ad544a2).
- Returned specific error instead of generic `Job failed by external request`, [703aae5](https://github.com/ytsaurus/ytsaurus/commit/703aae58eb1b2a515c2aa9e49d4e9ae63bc3a39e).


