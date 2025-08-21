YTsaurus 25.2.0 release notes:

_To install YTsaurus Server 25.2.0 [update](https://github.com/ytsaurus/ytsaurus-k8s-operator/releases/tag/release%2F0.22.0) the k8s-operator to version 0.22.0._ (TODO: поправить ссылку и версию)

## Significant changes

---
## Full changelog

### Scheduler and GPU
#### New Features & Changes:
- Add validation of exe node resource limits. If a node does not meet configured limit scheduler raises an alert, [c4b5dcd](https://github.com/ytsaurus/ytsaurus/commit/c4b5dcd1c275f05cd5559b155825a80e04b7bd7e).
- The scheduler event log now includes the amount of accumulated fair resource usage and the accumulated usage deficit, along with the previously collected resource usage, [6f1dd5e](https://github.com/ytsaurus/ytsaurus/commit/6f1dd5edb26f3906dbe7ae9f628d961db986de5f).
- Allow dot by default in pool name validation regexp, [93cf17a](https://github.com/ytsaurus/ytsaurus/commit/93cf17a715b6a73cc04932a0f712785898a37853).
- Added `type`, `user` and `title` to operation orchid (i.e. `//sys/scheduler/orchid/scheduler/scheduling_info_per_pool_tree/default/fair_share_info/operations/<op_id>/type`), [ffda123](https://github.com/ytsaurus/ytsaurus/commit/ffda12318037149b5828a40e8d9ab3d16c0278d1).
- Add alert for unrecognized options in pool tree config, [9770034](https://github.com/ytsaurus/ytsaurus/commit/97700340bb131d395dbbac338a74032166ba1ecc).
- Add option to scheduler config and operation spec that fails operation if specified pools don't exist, [30eebf3](https://github.com/ytsaurus/ytsaurus/commit/30eebf36d03c9285c57101e8d7db8e85cd9b6eb7).

- Add option to allow starting gang operations only in FIFO pools, [edcac9a](https://github.com/ytsaurus/ytsaurus/commit/edcac9a3e348b18fd03cb82fb9e15e782b1b4a58).
- Add operations permission validation via access control objects, [bd64281](https://github.com/ytsaurus/ytsaurus/commit/bd64281b11d8fef1a8f497c07ee1a0c5372073d9).
#### Fixes & Optimizations:
- Remove legacy method to configure pool trees with explicit attributes, [7573bd6](https://github.com/ytsaurus/ytsaurus/commit/7573bd68c58705f890da786ed617fe4b6af87aa6).
Other:


### Queue Agent
#### New Features & Changes:
- Add `enable_verbose_logging` option in the dynamic config which enables verbose logging for specific objects from `verbose_logging_objects`, [67efedf](https://github.com/ytsaurus/ytsaurus/commit/67efedf6eb175baa61a2431482dbd99d3fb40689).
- Add flag to select queue export implementation, [29f63ac](https://github.com/ytsaurus/ytsaurus/commit/29f63acd14c234101a4f3b7bbab47cc8b045efad).
- Add sum aggregation for lag metrics for consumer partitions, [e37cd27](https://github.com/ytsaurus/ytsaurus/commit/e37cd2739c99c6a0c6a6f9fde9ca82205328c224).
- Take queue exports into account when trimming for replicated table and chaos replicated table queues, [c016ca9](https://github.com/ytsaurus/ytsaurus/commit/c016ca9c458fa2cc4f06b93e9ed2db009fc49a6c).

#### Fixes & Optimizations:
- Fix `init_queue_agent_state` in case directory already exists (occurs in k8s operator), [8aca0e2](https://github.com/ytsaurus/ytsaurus/commit/8aca0e254ac149a193f2b1e3b987271ef80e87fb).
- Fix `write_data_weight_rate` for empty partitions, [3e1dd6d](https://github.com/ytsaurus/ytsaurus/commit/3e1dd6d0daa72bef4928d0a227eaa0748d2a6751).
- Change cypress synchronizer logic such that all tables are taken into account, e.g. replicated_table_mapping table rows are checked to be correct, [8e4d941](https://github.com/ytsaurus/ytsaurus/commit/8e4d941c079e5ccfb056eac5a213f27bca6e7d86).
- Add retry backoffs to slow down misconfigured exports, [619c7dd](https://github.com/ytsaurus/ytsaurus/commit/619c7ddfb8063b5b2068bc894328a44e961b66d6).
- Prevent catastrophic split-brain between queue agent instances leading to orchid redirect loop by limiting the number of redirection and add retries, [39b014d](https://github.com/ytsaurus/ytsaurus/commit/39b014d2a51395b9d360772c2de1cd595e9e9a8e).
- Previously in case queue was re-created, and export directory was re-used without clearing export progress, queue agent would crash, because export progress would advance backwards. The behavior is fixed in this commit, [133b109](https://github.com/ytsaurus/ytsaurus/commit/133b1095f53027f51fd1df28fcdfc52c8b3071aa).
- Fix potential data loss in case of multiple exports per queue. Due to incorrect merging of queue export progresses, [f51f9fa](https://github.com/ytsaurus/ytsaurus/commit/f51f9fa222507243a8e7cab58b1dd8455290cd45).

### Proxy
#### New Features & Changes:

- Support MutationId in CreateQueueProducerSession, [591d500](https://github.com/ytsaurus/ytsaurus/commit/591d500df1c7d88cfacb16079f821c6067b8faea).
- Add the ability to configure a user limit for a specific proxy role, [14d49a0](https://github.com/ytsaurus/ytsaurus/commit/14d49a09cad2609bc23911a6899213a2b1fa5dc8).
- Extend impersonation functionality in HTTP protocol. It is now allowed for all unbanned superusers, [9eee43d](https://github.com/ytsaurus/ytsaurus/commit/9eee43d28df59c4b2090aa0437ced6bf225e6a3e).
- Add memory tracker for http user traffic, [3951df4](https://github.com/ytsaurus/ytsaurus/commit/3951df4f6b39503d8ad132a2bd1f12ccac4eec16).
- Allow sending/reading values larger than 16MB to RPC proxy via wire protocol to/from methods dealing with static tables, [df8fb64](https://github.com/ytsaurus/ytsaurus/commit/df8fb64910e8423e444a1694391ed21ac4fa2f55).
- Add to_lower and to_upper option to OAuth login_transformations, [0245614](https://github.com/ytsaurus/ytsaurus/commit/0245614f4647d9f409f3855c716cd920bd8f02de).
- Support native date types in arrow parser, [ecef747](https://github.com/ytsaurus/ytsaurus/commit/ecef74702e7bf47fa56befe33254816889eb2624).
- Start measuring the memory usage of write-table queries, [2f2fb5d](https://github.com/ytsaurus/ytsaurus/commit/2f2fb5d20e2e1fba0eb569d85612b12a8227a09c).
- Adding the ability to track memory and drop requests for specific users, [5685b25](https://github.com/ytsaurus/ytsaurus/commit/5685b2509fcc5c5b34797d56a7d248bf7b318120).
- Support signature generation and validation via Cypress public keys, [12c8532](https://github.com/ytsaurus/ytsaurus/commit/12c85321bfd4fd41f32db7ee356345e0aee9c2b0).
#### Fixes & Optimizations:
- Fix heap use after free in arrow encoder, [7bb2920](https://github.com/ytsaurus/ytsaurus/commit/7bb2920e85a1982b1c48e751fe5cb945110b4c16).
- Optimizations in concatenate method, [0f943c5](https://github.com/ytsaurus/ytsaurus/commit/0f943c544db7d09c9a0a30b667e1eaef701121bf).
- Changed caching options in config  of CypressUserManager for OAuthAuthenticator. Migrate to options compatible with AsyncExpiringCache ("expire\_after\_\*\_time"). Older options ("cache\_ttl", "optimistic\_cache\_ttl") are deprecated and will be removed in future versions, [1ecabbc](https://github.com/ytsaurus/ytsaurus/commit/1ecabbc9831fb6fd8b41b12feb5173309a70d21b).
- Fix for CVE-2023-33460: Memory leak in yajl 2.1.0 with use of yajl_tree_parse function. [f7b9064](https://github.com/ytsaurus/ytsaurus/commit/f7b9064f099d977cdfb2644f4ef11a57745049f7)
- Fix passing mutating options in CreateQueueProducerSession in RPC proxy, [a706adb](https://github.com/ytsaurus/ytsaurus/commit/a706adbe9e7281e15c2b672ce700fb5d07879a3d).
- Fix possible deadlock in the chunk meta cache, [7c68dbe](https://github.com/ytsaurus/ytsaurus/commit/7c68dbe45457d1254046e1d9c22c6bff55cf3138).
- Fixing the calculation of state\_counts and type\_counts in list\_jobs, [84d7713](https://github.com/ytsaurus/ytsaurus/commit/84d7713a74b8f7c311ea523408d8d42d51eb8fa6).
- Set attribute `treat_as_queue_producer=%true` during queue_producer creation, [88eac20](https://github.com/ytsaurus/ytsaurus/commit/88eac20c53b28015773e0f854ac2f62ded5fcf56).
- Send the cumulative CPU metric during the request, [0a1b5fc](https://github.com/ytsaurus/ytsaurus/commit/0a1b5fc21634c4f0283b1f8db7555bd4b3b52e85).
- Fixing the reading of tables with date type columns in arrow format, [1a23993](https://github.com/ytsaurus/ytsaurus/commit/1a239934462e269550c103cf81b813997ce473cc).
- Fix memory tracking per user, [35bbf61](https://github.com/ytsaurus/ytsaurus/commit/35bbf61052ea29a31cb104eb76f4843c41edd0e2).
- Use compression thread pool for compression of streams in HTTP proxy, [4679206](https://github.com/ytsaurus/ytsaurus/commit/4679206e05a3a1b25fdb998664c561aeeac4a995).
- Support JSON in arrow writer, [9f3a349](https://github.com/ytsaurus/ytsaurus/commit/9f3a34994e0a5ffe879e250540a21b9630bc5f61).
- If there is not enough memory to handle RPC responses, retryable error (`Unavailable`) will be returned (instead of non-retryable error `*MemoryPressure`), [db04463](https://github.com/ytsaurus/ytsaurus/commit/db04463b87f6e0256d8d61dcd1f453d6897151fe).
- Add the ability to read tables with different number of columns in chunk meta in arrow format, [6210035](https://github.com/ytsaurus/ytsaurus/commit/6210035056c12e3b078f7a3e01b562030f946192).
- Make HTTP proxy work when master in read-only mode, [ccb0228](https://github.com/ytsaurus/ytsaurus/commit/ccb0228011eb203b079e1c544ea984dd5123712d).
- Introduce get_current_user method in rpc and http proxies, [ab3f903](https://github.com/ytsaurus/ytsaurus/commit/ab3f903e5708a0998ff565e6f25fd4ea95e8b7fb).
- Multiproxy mode in rpc-proxy. Client can use multiproxy of one cluster to operate other connected clusters, [e0f98d7](https://github.com/ytsaurus/ytsaurus/commit/e0f98d75284d123ea87bbbf1abb2fc2977e03a82).
- Support dynamic reconfiguration of signature subsystem in HTTP and RPC proxy, [029f6ce](https://github.com/ytsaurus/ytsaurus/commit/029f6ce8c1eb5c3254c336129e2d616c60337b4b)
- Drop only heavy request during memory overcommit, [646071a](https://github.com/ytsaurus/ytsaurus/commit/646071ac381adcf90cd4567428aa911ef6266e23).

### Dynamic Tables
#### New Features & Changes:
- Consider primary key prefix constrained by predicate in ORDER BY and use ordered execution if it is sufficient, [f8dbc00](https://github.com/ytsaurus/ytsaurus/commit/f8dbc005ba504073faed4dafd62406abd60fd85a).
- Add bundle controller mode without spare node assignments, [51c6b39](https://github.com/ytsaurus/ytsaurus/commit/51c6b39baeeb5686636aff8f67c610f0b752d42d).
- Allow background compaction and partition tasks to be executed within the two-level-fair-share thread pool, [55c2dfd](https://github.com/ytsaurus/ytsaurus/commit/55c2dfdd05a0529f92d384a0b1cfa0534645a000).
- `cardinality_state` and `cardinality_merge` functions for QL, [a267e20](https://github.com/ytsaurus/ytsaurus/commit/a267e20d0c744f3d048f6f5a98f21fa6a62265ca).
- Timestamp functions for arbitrary time zones are added to QL, [55178fe](https://github.com/ytsaurus/ytsaurus/commit/55178fe4ad5c92624f84d34268f1a0cb6b7eb72b).
- Support RegisterChunkReplicasOnStoresUpdate for ordered tables. Reduces the number of master requests required for reading flushed chunks via tablet node API, [155fe69](https://github.com/ytsaurus/ytsaurus/commit/155fe694477bf6d59fb3c8120cb2ee17bb34c96a).
- Casts double->(unsigned) integer now avoid undefined behavior and function the same regardless of execution engine by clamping values and converting NaNs to zero, [8c492fa](https://github.com/ytsaurus/ytsaurus/commit/8c492fa46268add942182ea52e9ea9827af1d07c).
- Optimized writes into tables with secondary indices under certain conditions, [4066880](https://github.com/ytsaurus/ytsaurus/commit/4066880b1752a211c0909a98a978a6238a6ceb85).
- Enable decommission_through_extra_peers by default. This option significantly reduces downtime of tablet node maintenance, [c34ff21](https://github.com/ytsaurus/ytsaurus/commit/c34ff216c3d2e2454a282d01272f07475b6e7ec1).
- Implemented `array_agg` function for QL, [d656eec](https://github.com/ytsaurus/ytsaurus/commit/d656eec732e41d14fe1912a27e1f48ff9f71e216).
- Hydra changelogs may now optionally be checksummed before being sent to storage layer, [6e4a84a](https://github.com/ytsaurus/ytsaurus/commit/6e4a84a1d35cc1372939a88dbdb83cd0ab631b93).
- Allow columns with type Any to be unfolded via indices. Their contents are checked in runtime, [d0eb7ad](https://github.com/ytsaurus/ytsaurus/commit/d0eb7ad2c0e44cd0cab9a71a524a5be96a3ca942).
- Use key bounds instead of legacy keys in reshard implementation, [de94ef1](https://github.com/ytsaurus/ytsaurus/commit/de94ef12f5acb131585d3fdd67bbd76b4a9f7486).
- Smooth movement for tablets with hunks, [d5357ea](https://github.com/ytsaurus/ytsaurus/commit/d5357eaade428ed8abe2a8091d5ab04bb1bb037e).
- Add option to decrease serialization time by serializing transaction within each lock group in each row separately, [fe90e97](https://github.com/ytsaurus/ytsaurus/commit/fe90e97c3cb519298d57dc66136426db027736a1).
- An optimization - SELECT queries with GROUP BY and JOIN group rows BEFORE joining when possible, [75e8e64](https://github.com/ytsaurus/ytsaurus/commit/75e8e6439fdc8f8ea182dfcc2051f1e239e9801c).
- Add a method to return freezing or unmounting tables back to mounted state, [bbf1101](https://github.com/ytsaurus/ytsaurus/commit/bbf110130c07de7091e7f927ca5838209f1d99d7).
- Add ability to run bundle controller without instance allocator service, [46ad173](https://github.com/ytsaurus/ytsaurus/commit/46ad173713b11b8e0cd655dd1ed0e8785a4896bd).
- Simple subqueries for YTQL, [a7e0701](https://github.com/ytsaurus/ytsaurus/commit/a7e0701609febe6881d3eb078baf4c0af0878e73).
- Tablet nodes are now susceptible to Query memory limit, [13b82fe](https://github.com/ytsaurus/ytsaurus/commit/13b82fe05f8a034ce588979d6077eda4e1b1c0df).
- Introduce a protocol that allows writing to the tablet during smooth movement, [e72b84d](https://github.com/ytsaurus/ytsaurus/commit/e72b84df74d9c6c92032b94a7cda6846b34d58ee).
- Allowed bundle controller to control Query memory limits, [c6c6de4](https://github.com/ytsaurus/ytsaurus/commit/c6c6de47a8a8f0d64668a6a219e369f5c20a73ed).
- Add profiling counters in tablet nodes for `pull_queue`/`pull_queue_consumer` commands, [6aebfc1](https://github.com/ytsaurus/ytsaurus/commit/6aebfc1a758092864dae6b2517
7ec4339bc1c2db).
- Select queries now properly choose a random in-sync replica even if candidates belong to the same cluster, [efdf083](https://github.com/ytsaurus/ytsaurus/commit/efdf083a7d8cc0e7345f8b7705b87c0ec6a7ee47).
- Added total_qrouped_row_count to QL statistics, [e37b81f](https://github.com/ytsaurus/ytsaurus/commit/e37b81f5199263dd9d15ef1116cd0be0463f8145).
- Offload building replication card outside of main chaos slot thread. This should allow hosting large collocations of large tables inside single chaos cell, [aad9921](https://github.com/ytsaurus/ytsaurus/commit/aad9921a75ef590fef709993ee5424f9070bea02).
- Add log drop tracker in overload controller, [8cd772d](https://github.com/ytsaurus/ytsaurus/commit/8cd772d009304ea80fa70fe9b562036c2e2e83a5).
- `//sys/@config/security_manager/enable_tablet_resource_validation = %false`, [4f78e41](https://github.com/ytsaurus/ytsaurus/commit/4f78e419a8eb11a7929028b9171c87206d35ef2f).
- mirrored with @resource_limits. The usage of the latter is preferable, [27ed1ef](https://github.com/ytsaurus/ytsaurus/commit/27ed1ef4516b0ee1c089bc107be5f3103365977a).
- Support remote copy for dynamic table with compression dictionaries, [0791aea](https://github.com/ytsaurus/ytsaurus/commit/0791aea8bf67e71fd2cef192116cf191bb3ea9f5).
- Introduced "evaluatable schema" extension for secondary indices, which allows indexation of expressions, [bf45155](https://github.com/ytsaurus/ytsaurus/commit/bf451559e91b05f8c4136d9364c8d9d6a60a7db0).
- Enable hunks remote copy by default, [9f2c5f4](https://github.com/ytsaurus/ytsaurus/commit/9f2c5f4fe77adc6498c3a61c2c44019f3c6fecde).
- Use lookup join when left subplan is selective, [03d25a9](https://github.com/ytsaurus/ytsaurus/commit/03d25a9e8cdd11912ffc2918a97f437b0278ada4).

#### Fixes & Optimizations:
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
- Fixed incompatibility of AVG function in QL for the following case
1. old tablet nodes
2. new proxies
3. zero non-null aggregated values, [ef7e062](https://github.com/ytsaurus/ytsaurus/commit/ef7e062df0da5dad3efe10f6a099208aabb9da2d).

### MapReduce
#### New Features & Changes:
- Support dynamic reconfiguration of signature subsystem in exec node, [029f6ce](https://github.com/ytsaurus/ytsaurus/commit/029f6ce8c1eb5c3254c336129e2d616c60337b4b)
- When the job count is explicit and an unordered map is used, early completion of job input building based on the `max_data_slice_count`, `max_data_weight_per_job`, or `max_compressed_data_size_per_job` constraints was only possible for all jobs except the last one. For the last job, these constraints were not applied because the unordered chunk pool had to guarantee the specified job count and could not form more jobs. As a result, the last job could become significantly larger, and situations where the number of data slices exceeded `max_data_slice_count` were silently ignored.
This PR skips early completion of job input building by the `max_data_slices_per_job` constraint when the job count is explicit, which helps to balance job sizes more evenly. Additionally, an alert is now raised if the number of data slices exceeds `max_data_slice_count`, correcting the previous silent behavior for the last job.
Fixes:
- Finally, this PR also skips the checks for `max_data_weight_per_job` and `max_compressed_data_size_per_job` when the job count is explicit, as there is no reason to fail the operation later when the last job is formed, [3bb3594](https://github.com/ytsaurus/ytsaurus/commit/3bb35948bb3ea1d2cc4fcc55a01231fe1e8aca65).

- Add option for lower bound of user job CPU limit, [c4675d4](https://github.com/ytsaurus/ytsaurus/commit/c4675d4b55fd8a58c91d8626c13958e0f72f4e6c).
- Support ability to create separate volume to run GPU check. Add ability to configure GPU checks through operation options, [438023e](https://github.com/ytsaurus/ytsaurus/commit/438023e907174c3f2907d024f8dea8900a6ca0b2).
- Add support for NBD network disks to disk\_request, [a83d345](https://github.com/ytsaurus/ytsaurus/commit/a83d34522c977e7a712462c909fde5ab5dff6310).
- Add various job splitter options to spec, [dbcf4f2](https://github.com/ytsaurus/ytsaurus/commit/dbcf4f2a008d182deddc13b4c20a36fcd0701531).
- Remote operations are now allowed for everyone from any remote cluster, [5b24a57](https://github.com/ytsaurus/ytsaurus/commit/5b24a57a9755cf7cf99688d56d54c213d3bfc15e).
- This commit unifies the logic for slicing by compressed data size and by data weight in the unordered chunk pool. Previously, max compressed data size per job was used to slice by compressed size, and its semantics differed from that of max data weight per job, [73ab4d8](https://github.com/ytsaurus/ytsaurus/commit/73ab4d8741e49ed462fecd6f4abd4b613f1cd258).
- Support extra jobs for gang operations. Introduce gang ranks, [d45f1f7](https://github.com/ytsaurus/ytsaurus/commit/d45f1f73d306dde623bdf432109d527c0a6fd46b).
- Add new delivery fenced connection that works on vanilla linux kernel. It may be used for CPU intensive or GPU jobs to prevent job abort on interruption, [d7861cd](https://github.com/ytsaurus/ytsaurus/commit/d7861cd3a6ad67144d7e1ec2bf508d52850ee3e8).
- Add new delivery fenced connection that works on vanilla linux kernel. It may be used for CPU intensive or GPU jobs to prevent job abort on interruption, [a2c5ef1](https://github.com/ytsaurus/ytsaurus/commit/a2c5ef13f0f305fd6cef5381dc7cd50268a28172).
- Enhance input compressed size estimation for operations with columnar statistics, [68474e7](https://github.com/ytsaurus/ytsaurus/commit/68474e7ceba85788a169b37b56421557d26a6f8f).
- CAs now fetch schema from external cells by default, [b5932ab](https://github.com/ytsaurus/ytsaurus/commit/b5932ab6a734f01717bfde46812305fcef54ed81).
- Exec node can not start multiple jobs in one allocation if told so by the spec option. Note that this feature must also be enabled in exec node's dynamic config to work, [ee037ac](https://github.com/ytsaurus/ytsaurus/commit/ee037ac8352969e6a43c3d087573e986e1937032).
- Hostname in containers is now built using `slot-{slot_index}.{exec_node_hostname}` format, [fe028ee](https://github.com/ytsaurus/ytsaurus/commit/fe028eebfcd8239f7d08492474e4b95a5a90dc35).
- RemoteCopy operations now set some system attributes on destination table, even if `copy_attributes` is set to false in spec. These attributes are copied: `compression_codec`, `erasure_codec`, `optimize_for`, [25be378](https://github.com/ytsaurus/ytsaurus/commit/25be3785e95e49e1639ccef1ff49fc7077f1e1c7).

#### Fixes & Optimizations:
- Scheduler does not publish nested_transaction_ids in operation's attributes. Please, use input_transaction_ids instead, [f230430](https://github.com/ytsaurus/ytsaurus/commit/f230430705edd51633d8603792253cb101925290).
- Pass specific error instead of `Job failed by external request` , [bc9b656](https://github.com/ytsaurus/ytsaurus/commit/bc9b6564a4248f955d8efe2668fac0262d58dfc8).

### Master Server
#### New Features & Changes:
- Better compact table schema & YSON schema caching, [daa610b](https://github.com/ytsaurus/ytsaurus/commit/daa610b99832be971a70298f9687e6557b1c3139).
- Introduced hard limit for //sys/chunks. It can be configured using "virtual_chunk_map_read_result_limit", [61eb1f5](https://github.com/ytsaurus/ytsaurus/commit/61eb1f5af55f3ac4857a32972116be9b7569360f).
- Continuing the process of list nodes deprecation. Now master will produce an alert after loading if a list node is present in snapshot. This can be turned off using `alert_on_list_node_load` option. Please consider switching to other types and remove or replace all remaining list nodes. You can read how to do it and our reasoning for deprecating this type in a blog post. (We should probably write a blog post first), [33e7683](https://github.com/ytsaurus/ytsaurus/commit/33e7683503a513f5eff031f4905149702758d08c).
- Read requests to external attributes (typically served at secondary cells) are now annotated with proper user identity, [49fd63b](https://github.com/ytsaurus/ytsaurus/commit/49fd63bbd6d97e3ba54ee2971e1bd76d1092058f).
- Add per chunk replicas throttling of data node heartbeat processings, [5ca5f62](https://github.com/ytsaurus/ytsaurus/commit/5ca5f62d7a1250897c44ae32c00caa391083274b).
- Default optimize_for is now configurable for static and dynamic tables, [9e5d4a8](https://github.com/ytsaurus/ytsaurus/commit/9e5d4a8c66c3956bf7d9a2d30a7266590294778e).
- More information about secondary indices is included in table's attributes, [cd9ebbe](https://github.com/ytsaurus/ytsaurus/commit/cd9ebbe551ac93b6e93e585e598db354cbfd1d16).
- Introduce prerequisite transactions for read & write requests in Sequoia, [cdad63a](https://github.com/ytsaurus/ytsaurus/commit/cdad63afe34631dbf054d999dbf3b477c092329d).
- Introduce TCompactTableSchema, that holds wire protobuf schema representation and lighter than TTableSchema, [666861a](https://github.com/ytsaurus/ytsaurus/commit/666861ab1251db2d645bfc5120564bf49266381e).
- Drop `EnableExtraRefExportedObjects` in transaction server, [1f6a4ca](https://github.com/ytsaurus/ytsaurus/commit/1f6a4cac4292f7fbc3417a66c098889e96d8cdca).
- Add bulk insert under user transaction, [3fe8c73](https://github.com/ytsaurus/ytsaurus/commit/3fe8c7325d761b81783997b5cf7bb694ff72c8c6).
- Move operation locking output dynamic tables from controller to native protocol, [9ac2870](https://github.com/ytsaurus/ytsaurus/commit/9ac2870a4835ec47a67dffc185d57c741e5255b4).
- Enables users to authenticate with their aliases. This is a preliminary compatibility step towards migrating system users to a new naming scheme (e.g. `job` -> `yt-job`), [b52bbb5](https://github.com/ytsaurus/ytsaurus/commit/b52bbb5ffc4ff917d26b87559700f8601cdb93ec).

#### Fixes & Optimizations:
- Stop generating mutation IDs for read requests. Since mutation ID is considered part of the request message, generating a unique mutation ID for every request breaks the object service cache, [3d1d9eb](https://github.com/ytsaurus/ytsaurus/commit/3d1d9eb212e72897130481967be753def5037315).
- Fix IDs for some builtin users that were introduced in 25.2, [3750277](https://github.com/ytsaurus/ytsaurus/commit/37502779649768fed4cd392ff7e8f02805f13bb1).
- Replace TCompactTableSchema with TCompactTableSchemaPtr in table schema caches, [5e38c89](https://github.com/ytsaurus/ytsaurus/commit/5e38c89a64d6792121c17f0aea28267b8a8a4ff0).
- Use persistent response keeper for commit/abort ypress transaction, [b6da7ab](https://github.com/ytsaurus/ytsaurus/commit/b6da7abb213c375607680cec4de2bc4cfaca5cc9).
- Fix crash in HydraUpdateMasterCellChunkStatistics when ChunkScanExecutor\_ makes more than one call of OnChunkScan before actual execution of committed HydraUpdateMasterCellChunkStatistics mutation, [0c2d095](https://github.com/ytsaurus/ytsaurus/commit/0c2d095bd4159c11139085e4a4e1c9b89c1262d7).
- Fix snapshot divergence in Cypress proxy tracker, [1ff5684](https://github.com/ytsaurus/ytsaurus/commit/1ff5684045afb23fa02de9dfe24897916773af43).
- Fix "list node creation is forbidden" error when setting list to attribute of nonexistent node, [bca5761](https://github.com/ytsaurus/ytsaurus/commit/bca5761ce7fbc723553633961f16f06af41b348b).
- Removed full broadcast from DoGetMulticellOwningNodes, [75a99bd](https://github.com/ytsaurus/ytsaurus/commit/75a99bd4d499ac660d031e93520bead4ec8cd5d0).
- Access to expired cached table schema fix in TCompactTableSchema, [a867618](https://github.com/ytsaurus/ytsaurus/commit/a867618f451fa72293377ef5d08e55a2c9518236).
- Fixed an issue when a node could be missing some inherited attributes, if it was created with the "force" flag and overwrote another node, [86d07f9](https://github.com/ytsaurus/ytsaurus/commit/86d07f9894a3c3f98a5631b64cc7ed1145057776).
- Fix validation when revision paths differ from execution paths, [f39e9e8](https://github.com/ytsaurus/ytsaurus/commit/f39e9e8718b08a86cf2eec60faff37f2e1eb485f).
- Forbid users create tables that are indices to themselves, [f6404a8](https://github.com/ytsaurus/ytsaurus/commit/f6404a8c9be898caea87a29ef7bd618221f9b183).
- Fixed creation of secondary indices beyond portal, [96ad84e](https://github.com/ytsaurus/ytsaurus/commit/96ad84e8567a5a017c4e73f1c4dbb3e271f21b1a).
- Drop chunk merger compats, [675d6b8](https://github.com/ytsaurus/ytsaurus/commit/675d6b8839e44677d2952c141c58fa43b0bc0268).
- Fix careful chunk requisition update in chunk merger, [996e11c](https://github.com/ytsaurus/ytsaurus/commit/996e11c7c05ea48caa519665cdb6a4a9a8a9ef99).
- Prohibit to revoke chunk\_host from cells with chunks & cypress\_node\_host from cells with portals, [5d802d7](https://github.com/ytsaurus/ytsaurus/commit/5d802d75f50c35fdf5e47b891cded0adb1b273ec).
- Fix validation when revision paths differ from execution paths, [1663a23](https://github.com/ytsaurus/ytsaurus/commit/1663a2392a39e5f7a6ca8047145c8f031bfed64a).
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
- Non-deterministic order of YSON struct field loading leads to non-deterministic error in case of absence of two or more required fields. Since error message is a part of response for master mutation this could lead to "state hashes differ" alert on master, [d907ada](https://github.com/ytsaurus/ytsaurus/commit/d907ada9984b6b711e4d5dd02d36d9e333df5dbb).
- Fix handling TAttributeFilter, [488b343](https://github.com/ytsaurus/ytsaurus/commit/488b34393bb091a92befc8f6e4a6bc700da0d670).
- Fixed lock for concatenation with append mode, [c1f5c7e](https://github.com/ytsaurus/ytsaurus/commit/c1f5c7ed4454d1637303ad5ae4843b25ca611e04).
- Fix imaginary chunk locations compat, [f591951](https://github.com/ytsaurus/ytsaurus/commit/f591951182e9555c7ca58173ec14a75e7b6d41a7).

### Data Node
#### New Features & Changes:
- Support erasure encoding in read size estimation, [4b3a28e](https://github.com/ytsaurus/ytsaurus/commit/4b3a28e1089de7d9bf790d912cd874b092f16696).
- Add flag `enable_read_size_estimation` to disable read size estimation (`true` by default), [4b3a28e](https://github.com/ytsaurus/ytsaurus/commit/4b3a28e1089de7d9bf790d912cd874b092f16696).

#### Fixes & Optimizations:
- Fixed chunk meta extensions absorption in meta aggregated writer, [677d2d4](https://github.com/ytsaurus/ytsaurus/commit/677d2d4d6665f87c9bd25a7e1ae6a6ca86f67a9d).
- Fix bug in computing compression ratio in read size estimation based on heavy columnar statistics, add unit tests to address such kind of bugs, [4b3a28e](https://github.com/ytsaurus/ytsaurus/commit/4b3a28e1089de7d9bf790d912cd874b092f16696).

### Other
#### New Features & Changes:
- Sensors and logs for the result of mlock calls, [085a74c](https://github.com/ytsaurus/ytsaurus/commit/085a74cac407e46117cae0a4f536693eab21a45c).
- Implemented stockpile relative to user-jobs memory limit (necessary for exe nodes in dynamic-tables-oriented clusters), [8b7c91b](https://github.com/ytsaurus/ytsaurus/commit/8b7c91b9bebc99d685559687145347c999707059).

#### Fixes & Optimizations:
- Fix `yt.exec_node.rpc_proxy_in_job_proxy_count` metric, add `host` label, [416d8bf](https://github.com/ytsaurus/ytsaurus/commit/416d8bf1c4c3be290f522d3472e80e7a0ca3f020).
- Add config for master cell directory synchronizer into cluster node dynamic config, [d049363](https://github.com/ytsaurus/ytsaurus/commit/d04936326ce00b11022cb5d029b4094c818dfcbd).
- Fixed start of node heartbeats before actual registration, [58e442b](https://github.com/ytsaurus/ytsaurus/commit/58e442baa20350412949b31072a9f8aa1585d4b3).
- Fix crash in meta aggregated writer on corrupted chunks, [5653dfb](https://github.com/ytsaurus/ytsaurus/commit/5653dfbae6192331c3312fbe0e8cc714ae3e7c2e).
- Reusal of node lease transaction during re-registration, [d0eb92b](https://github.com/ytsaurus/ytsaurus/commit/d0eb92b986f8993e7c8b223bc85e3ffb73e5059f).
- Stop aborting node lease transaction when re-register, [6da69bd](https://github.com/ytsaurus/ytsaurus/commit/6da69bd2b67e34e99d360d91200bb1f262b8a99f).
- Fixed crash of node disconnecting while starting heartbeat report, [66efd89](https://github.com/ytsaurus/ytsaurus/commit/66efd898cb7ffb68b263498ffae7d29952204aa9).
- Tablet nodes used to not validate erasure coding. This is now fixed, [ae194de](https://github.com/ytsaurus/ytsaurus/commit/ae194deef92ab585ae2b75b94404530e3aa32891).
- Data nodes used to not validate block checksums before writing them on disk. This is now fixed, [f9cf7c0](https://github.com/ytsaurus/ytsaurus/commit/f9cf7c0be08354dcd77adab575fa7447e64a1e40).
- Fix UB in chunked memory pool, [ec99700](https://github.com/ytsaurus/ytsaurus/commit/ec997008c02ff7b9e934698512d07fcfd5778690).
- Fix UB in logging zstd compression, [870ca53](https://github.com/ytsaurus/ytsaurus/commit/870ca53f9a19697d1a86f9462ce3bfdfec9738b3).
- Fix a bug in RPC service where a heavy request which had been queued would use propagating storage (e.g. a trace context) from another request, [7745b84](https://github.com/ytsaurus/ytsaurus/commit/7745b84081672cfbe5ccd8c2f50498a44081ba3f).
- Improved tracking of memory used for row cache, [122fd89](https://github.com/ytsaurus/ytsaurus/commit/122fd89ce22e6eb1f6cb48672463a0c264af9069).
- Store 64-bit counters for histogram buckets, [94fe6d3](https://github.com/ytsaurus/ytsaurus/commit/94fe6d36acebe32f2609ff1b7be7547dbeeaa446).