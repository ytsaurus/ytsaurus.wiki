### proxy
Features:
- Introduced `enable_complex_types` to enable support for complex data types in Arrow format, [b1c3280](https://github.com/ytsaurus/ytsaurus/commit/b1c328040b52b60e5f0ff30468d95daeedd0c66e).
- Introduce distributed write protocol for files, [663f608](https://github.com/ytsaurus/ytsaurus/commit/663f608e050049fb7b2a781f4c52356226b556e9).
- Make 'enable_allocation_tags=%true' by default in HTTP and RPC proxy, [58d5b3c](https://github.com/ytsaurus/ytsaurus/commit/58d5b3c5bcfe18acf18e4f365336fa3ddd00fa1d).
- Support concurrency limit per user in http proxy, [ff0eb5a](https://github.com/ytsaurus/ytsaurus/commit/ff0eb5aca87f39362e354c02bb84b2016fe0d08b).
- Introduce a special skiff-column '$remaining_row_bytes', [ae0c801](https://github.com/ytsaurus/ytsaurus/commit/ae0c8017ae29a5ce30c72b6151a704845aac7d5e).
- Support blob format, [c0b1f2d](https://github.com/ytsaurus/ytsaurus/commit/c0b1f2d18f3fa67770bd58ca25642ed7be9289b9).
- Support timezone types in the arrow writer, [f2b46c0](https://github.com/ytsaurus/ytsaurus/commit/f2b46c07c5d98a597d83a9f98d0b981fe05eb638).
- Use symbolic error names for `http_proxy/api_error_count` metric, [2009f63](https://github.com/ytsaurus/ytsaurus/commit/2009f639893e49fd3e7b6044ef9f4be8c3562702).
- Support tz types in arrow parser, [8137ff2](https://github.com/ytsaurus/ytsaurus/commit/8137ff226f2029692aa6397e0f3a0b3dd84d0613).
- Support tz time types in skiff format, [f9c6851](https://github.com/ytsaurus/ytsaurus/commit/f9c6851ef16b2d61d5022f6792dc232d932412d2).
- Support MutationId in CreateQueueProducerSession, [0c14e76](https://github.com/ytsaurus/ytsaurus/commit/0c14e7646327d651dd0e4438792bfe5e65459e64).
Fixes:
- Move `max_children_per_attach_request` used in distributed write from Client API to connection dynamic config

<Message for release notes>, [c3cec0b](https://github.com/ytsaurus/ytsaurus/commit/c3cec0bbd73e3db28f693074cb4c661f1e94c29e).
- Fix datetime type in arrow format, [48075f9](https://github.com/ytsaurus/ytsaurus/commit/48075f9c37bfcdc66b765b5ca95b1b01796d553a).
- Support for any number of levels dictionary-encoded layers in arrow parser, [2f4251f](https://github.com/ytsaurus/ytsaurus/commit/2f4251f7614870de9a7fcfc5ddb46ab09101c8ff).
- Fix passing mutating options in CreateQueueProducerSession in RPC proxy, [8ab3c7d](https://github.com/ytsaurus/ytsaurus/commit/8ab3c7da89fa380a0187b5c04dd8857b4d88da0a).
- Fix possible deadlock in the chunk meta cache, [7ed5831](https://github.com/ytsaurus/ytsaurus/commit/7ed5831560019ccf648f39a66be693aa2634ebf5).
- Reduce number of pools metrics, [0fe261a](https://github.com/ytsaurus/ytsaurus/commit/0fe261a8b907e09e2741f83b2061d66e639cf160).
- Set attribute `treat_as_queue_producer=%true` during queue_producer creation, [4537011](https://github.com/ytsaurus/ytsaurus/commit/4537011fd63851d5c09441195ac43f675b63b30d).

### queue-agent
Features:
- Use `@banned` instead of `@banned_queue_agent_instance` for banning queue agent instances, [8d52909](https://github.com/ytsaurus/ytsaurus/commit/8d52909765ab582a634eb3b8c7c47270629c8337).
- Add `enable_verbose_logging` option in the dynamic config which enables verbose logging for specific objects from `verbose_logging_objects`, [7e9ba8e](https://github.com/ytsaurus/ytsaurus/commit/7e9ba8ee11c7d6f2030dc6f7abb4b721a954f4b2).
- Support CRON schedules for queue exports, [6535d06](https://github.com/ytsaurus/ytsaurus/commit/6535d065dc0f707e80525189b555298b0507655f).
Fixes:
- Fix queue agent crashes in case replica object has invalid replica path, e.g. contains non-terminated `{` or `}`, [42454fa](https://github.com/ytsaurus/ytsaurus/commit/42454fa9a0435bdb3a5a8e753a4cedf8a6824729).
- Fix init_queue_agent_state in case directory already exists (occurs in k8s operator), [9e1ac47](https://github.com/ytsaurus/ytsaurus/commit/9e1ac47ac8ca731a8a24db338ee30543634a0e93).
- Fix potential data loss in case of multiple exports per queue
due to incorrect merging of queue export progresses, [bd5d92a](https://github.com/ytsaurus/ytsaurus/commit/bd5d92a8bcb0c45743bc4d0fec0c6da8dee4ebdb).

### misc-server
Features:
- Generalize overload controller and allow other server components to use it, [c3cc441](https://github.com/ytsaurus/ytsaurus/commit/c3cc4411a35050f92c0029ff62c2d20e56b821d1).
Fixes:
- Fix node statistics attribute in case when node version is more recent than the master one and contains unrecognized memory categories, [72d4a63](https://github.com/ytsaurus/ytsaurus/commit/72d4a631ab73a17535410dd530be3c821037cff4).
- Support configuring individual Porto API timeouts & layer import concurrency dynamically, move & restructure dynamic config `exec_node/volume_manager` -> `exec_node/slot_manager/volume_manager`, [a85c513](https://github.com/ytsaurus/ytsaurus/commit/a85c51346a131db01013b2051722495e99bee216).
- Optimized heavy TColumnarStatistics::Update call, [e8f2ef2](https://github.com/ytsaurus/ytsaurus/commit/e8f2ef29ace2220610b02ed45322b82997fc7640).
- Do not offload serializations of RPC calls to the separate thread if there are no attachments, [ee4e2c6](https://github.com/ytsaurus/ytsaurus/commit/ee4e2c6b4a0a6267caaa72cb110d36fb0e4a95b3).
- AllocFragmentation memory category should not be accounted in total memory used since it is free memory within heap, [e301573](https://github.com/ytsaurus/ytsaurus/commit/e30157331d8a769e72fc80875244a666cff5d97e).
- This patch is fixing data race on EndTime field in TIODirection. It happens on concurrent call of OnShutdown and GetStatistics methods. Concurrent control of this structure is given for outer interface(TFDConnectionImplPtr) those we should use this structure under SpinLock(as in other access to this structure), [365d1cf](https://github.com/ytsaurus/ytsaurus/commit/365d1cf7065768fa25d9c37b0220c8be19cf2142).
- Fixed bad initialization of threads within fair-share thread pool, [a9d0752](https://github.com/ytsaurus/ytsaurus/commit/a9d07520d77c2d9f86579a7ba259968ce0cc4926).

### master
Features:
- Handle of pending removal subjects, [541ff93](https://github.com/ytsaurus/ytsaurus/commit/541ff935123f67bb183bfc36caba20a70f6ea783).
- Loading a snapshot that contains list nodes will crash master-server. To avoid this, enable `alert_on_list_node_load` option in dynamic config. List nodes will be removed completely in the next major version, [3964ec6](https://github.com/ytsaurus/ytsaurus/commit/3964ec6a05aaf05a344d6adbecc04d29f21d1c00).
- Removed duplicate alerts about misconfigured roles on the master cells in multicell manager. Alerts from now on will light up only on the primary master.

YT-24585: Improved meta aggregated writer extensions validation

YT-25733: Try to find out why sometimes schema is in cache, [de4eec9](https://github.com/ytsaurus/ytsaurus/commit/de4eec90478f500ae30d8633bbd58159f4b9296b).
- Allow specifying `expression` in ACEs.
Also, `full_read` now grants rowwise full read
(symmetric to columnar full_read) and allows
user to copy/concatenate/remote_copy the whole table.
RLACEs (ACEs with expression set) are now returned
by the `GetBasicAttributes` and `CheckPermission` methods.
The client is responsible to interpret them properly.
The null rlaces vector means that no RLS is in effect
for the action. Empty rlaces vector means that user
does not rights to read any rows in a table.
Non-empty rlaces vector's elements should be `||`'ed together
(or skipped if the expression is inapplicable and
`inapplicable_expression_mode=ignore`) and any row
not satisfying the resulting expression should not reach
the authenticated user.

YT-19137: Make full_read a first class citizen, [9556b59](https://github.com/ytsaurus/ytsaurus/commit/9556b59b7b907be33eec95ca1cb5215dfc7d1ed6).
- Added table schema cache invalidation in case of failed compact table schema parsing, [81dcde8](https://github.com/ytsaurus/ytsaurus/commit/81dcde8a1f6755834f0ba88b9dcdb430eaf43b6a).
- Automatic removal of dangling locations that haven't been reported by nodes for a long time is enabled by default, [1afccef](https://github.com/ytsaurus/ytsaurus/commit/1afccef8a3e76212dc911aad5dff2742455dc045).
- Introduce prerequisite revisions for requests in Sequoia, [3362b3a](https://github.com/ytsaurus/ytsaurus/commit/3362b3a28b003af718e1db25aefe499d27f38e58).
- Add support for fast (negative) Zstd compression levels from 1 to 7, [43165bb](https://github.com/ytsaurus/ytsaurus/commit/43165bbe9a9bb6e979387e7f324c0d0b3b603c41).
- Master no longer uses table schema information in EndUpload, use BeginUpload to send schema instead, [38ed4e1](https://github.com/ytsaurus/ytsaurus/commit/38ed4e152aaeb8c1049d1da90e68c65caee82acb).
- Better compact table schema & yson schema caching, [31a0283](https://github.com/ytsaurus/ytsaurus/commit/31a0283703e00380919105be3bcd26b4a572f5c3).
- Introduced hard limit for //sys/chunks. It can be configured using "virtual_chunk_map_read_result_limit", [f0c0fef](https://github.com/ytsaurus/ytsaurus/commit/f0c0fefc261683492886624411fa360e4a9367dc).
Fixes:
- Fix "no such transaction" response on PingTransaction() immediately after leader switch, [62f80a8](https://github.com/ytsaurus/ytsaurus/commit/62f80a8d3b8dbe8b0c8e2c80c67bff154082854a).
- Fix node `@maintenance_request` divergence between old and new cells on cell addition, [83fac44](https://github.com/ytsaurus/ytsaurus/commit/83fac44a46378c65aab236ed4dce0edc296e36f5).
- Fix bug in full read permission check, [ae7de70](https://github.com/ytsaurus/ytsaurus/commit/ae7de709c17fb7a64cf352b79167d7943c5f5ec2).
- Fixed issuing leases for master cell, [76394af](https://github.com/ytsaurus/ytsaurus/commit/76394afa2e0d251ae4daa5052d192433581e0cb9).
- Fix resolve of symlinks in TObjectManager::ResolvePathToLocalObject, [8bcf04a](https://github.com/ytsaurus/ytsaurus/commit/8bcf04a2c3ff4c85862c6c7f04a2612cb8544ebc).
- Respect chunk merger mode attribute when chunk merger is disabled, [25375af](https://github.com/ytsaurus/ytsaurus/commit/25375afea99155f30abd94ace9e65f1e7604522f).
- Stop generating mutation ID for read requests. Since mutation ID is considered as part of request message generating unique mutation ID for every requests breaks object service cache, [682341c](https://github.com/ytsaurus/ytsaurus/commit/682341cee9d60d285c3b5d42208853bbe5016867).
- Enable RemoveSecondaryCellDefaultRoles flag, [7a252af](https://github.com/ytsaurus/ytsaurus/commit/7a252afe29daff13ecd3c7237bae0787d6500388).
- Fix ids for some builtin users that were introduced in 25.2, [d4707fd](https://github.com/ytsaurus/ytsaurus/commit/d4707fdded91ca12669639de8cf91a2b8d3ca491).
- Fixed lack of readability of secondary index attributes, [e1356fb](https://github.com/ytsaurus/ytsaurus/commit/e1356fb8389e85a3b2e4556bae09d7ad61470c50).
- Fix TAttributeFilter

\[nodiff:caesar\], [5d6ca6b](https://github.com/ytsaurus/ytsaurus/commit/5d6ca6be45c99c546cb7cad7cb9b79c253c86f7e).
- Replace TCompactTableSchema with TCompactTableSchemaPtr in table schema caches, [afe8348](https://github.com/ytsaurus/ytsaurus/commit/afe83482724703bbb15211615c531d93bbfa69ce).
- Use persistent response keeper for commit/abort ypress transaction, [2616719](https://github.com/ytsaurus/ytsaurus/commit/261671993cf8630c24b9af3bfa2248d98e20fb4b).
- Fix core in HydraUpdateMasterCellChunkStatistics when ChunkScanExecutor\_ makes more than one call of OnChunkScan before actual execution of commited HydraUpdateMasterCellChunkStatistics mutation, [d061b28](https://github.com/ytsaurus/ytsaurus/commit/d061b285a52e0e43a131aac45d1e9e9deb46cc1d).
- Fix snapshot divergence in Cypress proxy tracker, [ef8c7fe](https://github.com/ytsaurus/ytsaurus/commit/ef8c7fe1943783a318c838d4927cd9981cda21dd).
- Fix "list node creation is forbidden" error when setting list to attribute of unexisting node, [52776ec](https://github.com/ytsaurus/ytsaurus/commit/52776ec9953781f5ef19de80a12e5e99c456fe61).
- Removed full broadcast from DoGetMulticellOwningNodes, [304e500](https://github.com/ytsaurus/ytsaurus/commit/304e500262e9437498bc47a83a26808ce69031c1).

### scheduler
Features:
- Add detailed metrics for unutilized node resources during scheduling, [2ea0a01](https://github.com/ytsaurus/ytsaurus/commit/2ea0a01d66dd22a46e5f3f4aa192b0773d9e08fb).
- Change "effective_strong_guarantee_resources" sensor, so that it reflects decreased guarantees in the event of resource shortage, [e441b19](https://github.com/ytsaurus/ytsaurus/commit/e441b195d78d1983036b576ba1ddc7c79b7c4ff1).
- The scheduler event log now includes the amount of accumulated fair resource usage and the accumulated usage deficit, along with the previously collected resource usage, [d1cdf71](https://github.com/ytsaurus/ytsaurus/commit/d1cdf718ea240303d6d4feed38f9479e96da8bcb).
- Implement improved fair share distribution algorithm:
  - Use step functions for gang operations
  - Support smart summation of step functions
  - Support vector suggestion for fair share distribution, [3a80d43](https://github.com/ytsaurus/ytsaurus/commit/3a80d431aefc909c63bf4ab8607e20fbceab964a).
- Add validation of exe node resource limits. If a node does not meet configured limit scheduler raises an alert, [b6aae47](https://github.com/ytsaurus/ytsaurus/commit/b6aae47a081d483197910515fea031482b31274e).
- Allow dot by default in ephemeral pool validation regexp, [727d48f](https://github.com/ytsaurus/ytsaurus/commit/727d48fd01edec21432475414dedd4e7c9966f31).
- Added `type`, `user` and `title` to operation orchid (i.e. `//sys/scheduler/orchid/scheduler/scheduling_info_per_pool_tree/default/fair_share_info/operations/<op_id>/type`), [951c759](https://github.com/ytsaurus/ytsaurus/commit/951c759a45af2bb06510cf518b9200499bf49924).
Fixes:
- Rework get\_job\_trace api: enable streaming and return perfetto-friendly format, [5f9e6ca](https://github.com/ytsaurus/ytsaurus/commit/5f9e6ca59d38f2883ab68b073de6d6ccaaee9ec2).
- Use only transient\_state as node\_state in jobs API, [1757964](https://github.com/ytsaurus/ytsaurus/commit/1757964291582fee0f9b6e36b868942711684de7).
- Fix memory leak in fair share tree profiling, [fd0af6b](https://github.com/ytsaurus/ytsaurus/commit/fd0af6bf1845f0862d1b5e7ea27f4c20b4a4f728).

### controller-agent
Features:
- Added support for compressed\_data\_size\_per\_partition\_job  option in sort and map-reduce operations. This allows users to control partition job sizes based on compressed data size, similar to existing map and merge operations. The feature ensures both data weight and compressed data size constraints are respected when slicing input data for partition jobs, providing better control over job resource consumption.
<Message for release notes>, [8a66379](https://github.com/ytsaurus/ytsaurus/commit/8a66379e7fc57608ec8ad944f171fdc62b28832b).
- Add compressed data size constraints for sorted operations, including support for primary compressed data size limits and `consider_only_primary_size` option for job sizing.
<Message for release notes>

Add short names before method args

Remove unused MinTeleportChunkSize checks in new sorted chunk pool tests

Add tests for TSortedStagingArea and fix bugs, [692a2bf](https://github.com/ytsaurus/ytsaurus/commit/692a2bfac26600c0dfdff15776e589d8b1d81c19).
- Support extra jobs for gang operations. Introduce gang ranks, [0045969](https://github.com/ytsaurus/ytsaurus/commit/004596916a1e9b6af45a953efbf9af30801f7de8).
- This commit unifies the logic for slicing by compressed data size and by data weight in the unordered chunk pool. Previously, max compressed data size per job was used to slice by compressed size, and its semantics differed from that of max data weight per job, [6cc70e2](https://github.com/ytsaurus/ytsaurus/commit/6cc70e2824fca903d8b763dad6521f159f37d92f).
Fixes:
- Fix CA crash when gang job completes, allocation reusing is enabled and task has waiting jobs, [c7eb321](https://github.com/ytsaurus/ytsaurus/commit/c7eb321b12978441f3e6ae7e145596fef785b672).
- Fix controller agent crash during gang job abandoning, [0d02dbc](https://github.com/ytsaurus/ytsaurus/commit/0d02dbc697eac7787c96eede22370395e69485dd).
- Do not allow stderr/core tables to be dynamic and coincide with output tables, [194774d](https://github.com/ytsaurus/ytsaurus/commit/194774d4f4bc71c0afcd28aec01c5732dbe36de2).
- When the job count is explicit and an unordered map is used, early completion of job input building based on the `max_data_slice_count`, `max_data_weight_per_job`, or `max_compressed_data_size_per_job` constraints was only possible for all jobs except the last one. For the last job, these constraints were not applied because the unordered chunk pool had to guarantee the specified job count and could not form more jobs. As a result, the last job could become significantly larger, and situations where the number of data slices exceeded `max_data_slice_count` were silently ignored.

This PR skips early completion of job input building by the `max_data_slices_per_job` constraint when the job count is explicit, which helps to balance job sizes more evenly. Additionally, an alert is now raised if the number of data slices exceeds `max_data_slice_count`, correcting the previous silent behavior for the last job.

Finally, this PR also skips the checks for `max_data_weight_per_job` and `max_compressed_data_size_per_job` when the job count is explicit, as there is no reason to fail the operation later when the last job is formed, [b6be9a2](https://github.com/ytsaurus/ytsaurus/commit/b6be9a26eb8c83a90edb5a2d64830e9f60d8db91).

### node
Fixes:
- Fix intersecting heartbeat flows from nodes to master, [fa95012](https://github.com/ytsaurus/ytsaurus/commit/fa950126fc5ff82473ab7395ef4187301f5e4380).
- Fix race between registration on primary master and receiving new master cells, [9dfa44b](https://github.com/ytsaurus/ytsaurus/commit/9dfa44b1665eb8e14ebf51fd798aef1b54ba79fa).
- Fix `yt.exec_node.rpc_proxy_in_job_proxy_count` metric, add `host` label, [33f92a8](https://github.com/ytsaurus/ytsaurus/commit/33f92a8d4b96970b84d317ad3ea65feae70bc572).
- Heartbeat start and stop batching, [1b800da](https://github.com/ytsaurus/ytsaurus/commit/1b800da2eb7647648315ba07d4b8495f206bb95c).
- Add config for master cell directory synchronizer into cluster node dynamic config, [c2fb7d7](https://github.com/ytsaurus/ytsaurus/commit/c2fb7d7f455ee7cf7a568b1caac40b1c4b89ede9).
- Fixed start of node heartbeats before actual registration, [49b021b](https://github.com/ytsaurus/ytsaurus/commit/49b021bc31435c1b204466038ba531355d349740).
- Fix core in meta aggregated writer on corrupted chunks, [0e97074](https://github.com/ytsaurus/ytsaurus/commit/0e970742581a6bdecdbe7113d4261a7a17ff83bf).
- Reusal of node lease transaction during reregistration, [693e3e1](https://github.com/ytsaurus/ytsaurus/commit/693e3e13c08a5570d0101975bb4b096218acee98).

### ytlib
Fixes:
- Fix "race" between planned update of master cell directory and scheduled out of band. Two updates try to apply same diff to master cell directory. The first one applied successfully and the second one tried to apply changes to already updated directory and crashed, [97332dd](https://github.com/ytsaurus/ytsaurus/commit/97332dd8253332b5adfa98cc51eb86e355e8e6d2).

### map-reduce
Features:
- Support RLS in operations, [10c9cf8](https://github.com/ytsaurus/ytsaurus/commit/10c9cf888b69c873a45399f5261bde6389af8cb0).
- `chunk_reader_statistics` now can report separate statistics for each input cluster. Enabled by the `enable_per_cluster_chunk_reader_statistics` feature flag in job_proxy's dynamic config, [4fbe259](https://github.com/ytsaurus/ytsaurus/commit/4fbe25987c218992f9da9be2a72a038d1b631f03).
- Add option for lower bound of user job CPU limit, [2f51037](https://github.com/ytsaurus/ytsaurus/commit/2f510375233c9df50716d9db9b5ada1255173f80).
- Remote operations can now read via custom networks. This is controlled on controller-agent level, so all remote operations will via the same networks (but this can still be a preference list, i.e. if a node does not have an address in the specified network, job will try to read via the next network in the preference list), [e1b174f](https://github.com/ytsaurus/ytsaurus/commit/e1b174fe02ef703344fea34504cd42a5534c6a9c).
- Support job_size_adjuster for:
- sorted merge
- ordered merge
- sorted reduce stage in mapreduce
- ordered map stage in mapreduce
- sorted reduce
- ordered map, [fd8c3ee](https://github.com/ytsaurus/ytsaurus/commit/fd8c3ee67ef049d7f6923cbfdaad8c960b920bd2).
- Remote operations now can be restricted by max data weight.
CA estimates data weight that will be read from a particular
remote cluster and if it exceeds the threshold, operation will
fail to materialize, [068c14b](https://github.com/ytsaurus/ytsaurus/commit/068c14b9dc5b9a327e728dbef86badda69550efe).
Fixes:
- RemoteCopy will now correctly handle columnar ACLs
(i.e. will require read access to all table columns), [d210cf8](https://github.com/ytsaurus/ytsaurus/commit/d210cf845671e3a43f9d3c4ec6e6dc3b6b528898).
- Forbid specifying `user_files/file_name` with slash in userjobs.
It is impossible to prepare such file anyway, [dbcdf6f](https://github.com/ytsaurus/ytsaurus/commit/dbcdf6ff17df6ec53a8f3f21c2d359210922e83d).
- `chunk_reader_statistics/wait_time` was not reliable due to the race in the timer.
In rare cases, though visible in large installations, we could accidentally
add a high value (roughly the time since the last exec node reboot) to the reported time, [c495929](https://github.com/ytsaurus/ytsaurus/commit/c495929b46b95b6688704b752da8dbdcd21d90d9).
- Controller agent will now reserve memory for output buffers
in vanilla job's job_proxy, [667c927](https://github.com/ytsaurus/ytsaurus/commit/667c9273acf4c0ef48c17fac12ecd8e6beaf74ea).
- RemoteCopy of dynamic table with hunks will now correctly estimate data weight of hunk chunks, [439ac66](https://github.com/ytsaurus/ytsaurus/commit/439ac663714c87924c13f24732b9fd4e48197009).

### core
Features:
- Add default type for TPolymorphicYsonStruct, [a380f4b](https://github.com/ytsaurus/ytsaurus/commit/a380f4b55207696796d02c012f3d542fe798f274).
Fixes:
- Fix data race on UpdateDeadline in async expiring cache, [98d94b0](https://github.com/ytsaurus/ytsaurus/commit/98d94b09ee50b7280f74813b4c3f259fcd301bbe).
- Separated expiration and refresh in TAsyncExpiringCache, [d78746e](https://github.com/ytsaurus/ytsaurus/commit/d78746e5ff56bba2aef8d204a4353c627b0860ec).
- Overdraft of async semaphore fixes, [d942c37](https://github.com/ytsaurus/ytsaurus/commit/d942c37356efefd96fe0752656c504a15e3302a6).

### cypress proxy
Fixes:
- Fix of validation revisions paths differ from execution paths, [97fb456](https://github.com/ytsaurus/ytsaurus/commit/97fb456ce886270ea0c7db2d75c6a7336f2d586f).

### dynamic-tables
Features:
- Allow users to specify if they would like their subquery statistics to be aggregated. Sum, max and argmax (node name) are supported, [b7e70fd](https://github.com/ytsaurus/ytsaurus/commit/b7e70fdde6d716c88fc3a5c826edf850659b6968).
- Added an option for tuning the execution of select queries with joins. The option affects quantity of RPCs sent to dictionary tables, [0c63661](https://github.com/ytsaurus/ytsaurus/commit/0c6366155274f38861ce0cfe9f765a920e24deea).
- Support row cache for following tablet cell peers, [8ddd498](https://github.com/ytsaurus/ytsaurus/commit/8ddd49815e72060055b8ae36d6b947c7bbcb670a).
- Implemented `to_valid_utf8` function for YTQL, [0b30b04](https://github.com/ytsaurus/ytsaurus/commit/0b30b04eb5d07d523dce92c30384a03411804c98).
- Added some parameters for QL performance tuning, [e85e54e](https://github.com/ytsaurus/ytsaurus/commit/e85e54eff667ab17702503f57aad987ffb37d7f5).
- Validate that unversioned chunks have reasonable chunk and block size
  prior to mounting the dynamic table, [7e3f8fc](https://github.com/ytsaurus/ytsaurus/commit/7e3f8fc1b9492afbc0803a137347ce59399e6e2a).
- Consider primary key prefix constrained by predicate in ORDER BY and use ordered execution if it is sufficient, [2e75e7e](https://github.com/ytsaurus/ytsaurus/commit/2e75e7e3ad830922b7dfa1fad19b71f09a364bb9).
- Allow background compaction and partition tasks to be executed within the two-level-fair-share thread pool, [139fceb](https://github.com/ytsaurus/ytsaurus/commit/139fceb9156b25808eaa4e1f51ead87227abdac6).
- Tablet resource accounting (tablet count and tablet static memory) is now
  by default performed on per-bundle basis instead of per-account. This is only
  applied to newly deployed clusters. Configs of the existing clusters will
  not be modified during the update.

  To enable per-bundle accounting on the existing cluster, set the following
  options:
  - //sys/@config/tablet_manager/enable_tablet_resource_validation = %true
  - //sys/@config/security_manager/enable_tablet_resource_validation = %false, [f6e73b6](https://github.com/ytsaurus/ytsaurus/commit/f6e73b64b518635510d95fee89fdd83e4ae58297).
- Implemented CAST operator for YTQL, [26e91b8](https://github.com/ytsaurus/ytsaurus/commit/26e91b802ab6226ecdad2d1ef9c0c56650a33b3d).
- The @resource_quota attribute for tablet cell bundles is now interned and
mirrored with @resource_limits. The usage of the latter is preferable, [6e481ed](https://github.com/ytsaurus/ytsaurus/commit/6e481ed399f3319b38232d3f751f4bb69584fb6c).
- A per-tablet select CPU counter is implemented based on total CPU time and per-tablet read data weight proportions, [b617d05](https://github.com/ytsaurus/ytsaurus/commit/b617d056a0a3590da5b218cd4078a1549e7d97ae).
- Add bundle controller mode without spare node assignments, [4b8d595](https://github.com/ytsaurus/ytsaurus/commit/4b8d595731e88b822f0a27571779ede6ee2e7d2e).
Fixes:
- Unflushed timestamp is now preserved for unmounted tablets.
This is meaningful for tablet actions only because regular mount
sets unflushed timestamp to the current timestamp, [f3ccfbd](https://github.com/ytsaurus/ytsaurus/commit/f3ccfbd350c706361a5becf1e6efd5dd7977e0d6).
- Throttlers related to tablet cell removal now have non-zero limit by default:
- //sys/@config/tablet_manager/tablet_cell_decommissioner/decommission_throttler
- //sys/@config/tablet_manager/tablet_cell_decommissioner/kick_orphans_throttler

Default decommission and orphan check period is decreased to 10 seconds, [9f43c91](https://github.com/ytsaurus/ytsaurus/commit/9f43c91bb3a528baf0d9ae590d6f1f3b9a22c1c2).
- Fix for empty dynamic store id pool assertion error which could have occurred
when tablet was moved by balancer and overwrite bulk insert was performed at
the same time, [ae7ce40](https://github.com/ytsaurus/ytsaurus/commit/ae7ce40c35a5ed457366a13aac3f95eea0fc7bcc).
- get-tablet-errors command now is more reliable in case of transient short-living errors, [7acdf14](https://github.com/ytsaurus/ytsaurus/commit/7acdf14b268d2aad92fcf1261b12f87c1528ed4a).
- Create tablet profiling counters lazily to save memory of "profiling" category, [b286517](https://github.com/ytsaurus/ytsaurus/commit/b2865179e1c95aab48d6e227b0b8dc7dfac44fb8).
- Fix rare crash when using array join and regular join and the latter depends on the result of the former, [750ee01](https://github.com/ytsaurus/ytsaurus/commit/750ee01c8c4cd5761b569fa6e63e8df5612f22c6).
- Avoid proxy crashes during selects upon metadata mismatch, [567922b](https://github.com/ytsaurus/ytsaurus/commit/567922be048a0f8baacde99c62ef41f086847165).
- Writes should not throw even if `lookup_rows_cache` memory is overcommitted, [1125ce4](https://github.com/ytsaurus/ytsaurus/commit/1125ce450333f312e9a198f41f65dd5bf1355896).
- Fix overaccounting of tablet dynamic memory caused by changing capacity of vector in an immutable object between `Acquire` and `Release` calls, [0b16c29](https://github.com/ytsaurus/ytsaurus/commit/0b16c2982cf716f7dd6a323cc9b0be21c6b98a2f).
- Implemented dynamically enableable deprecation of WITH INDEX operator without an alias in select queries, [8013fee](https://github.com/ytsaurus/ytsaurus/commit/8013fee311f4c6b214c7341f07480c7dfcf0cb18).
- Fix per-category tablet dynamic memory accounting at followers, [1acfa14](https://github.com/ytsaurus/ytsaurus/commit/1acfa14bfd12a4c24a157f345dbafd46a717d627).
- QL: fixed crash when performing Group By with a composite key, [5f0e711](https://github.com/ytsaurus/ytsaurus/commit/5f0e71186e2e74f995a8495ac4db21898234977f).
- Tables with hunks should not really be treated the same way the fully in-memory tables are treated, [74d5ec3](https://github.com/ytsaurus/ytsaurus/commit/74d5ec3be1d594a55c7729a952bef30ed1f87016).
- Signal handler stack enlarged. Enabled memory protection for signal handler stack to avoid memory corruption due to stack overflow during signal handler execution, [1fbbdd6](https://github.com/ytsaurus/ytsaurus/commit/1fbbdd63796abf0567d1fc00dcb3707b67dd212e).

### gpu-node
Features:
- Add gpu discovery method via gpu-agent. This method should be used in open source, [2e2d586](https://github.com/ytsaurus/ytsaurus/commit/2e2d5867ada1ea60e830aeeb9608e6cd48b84280).

### master & cypress proxy
Features:
- Added validation of prerequisites on read, [04e63a3](https://github.com/ytsaurus/ytsaurus/commit/04e63a3d9e4020bbb4cd450723bf63a845b6834d).

### master, dynamic-tables
Features:
- Add MutationVersion label to all logs written within a mutation, [0648d8d](https://github.com/ytsaurus/ytsaurus/commit/0648d8d3f27a8df5ee8ec97776d4d42026bf356f).

### job proxy
Fixes:
- Enabled new master cells discovery in job proxy, [51b6040](https://github.com/ytsaurus/ytsaurus/commit/51b604015a3135dac0d15bd04fe5e271aba927cc).

### query-tracker
Features:
- Add instance specification for CHYT-engine, [be0f3b2](https://github.com/ytsaurus/ytsaurus/commit/be0f3b266726847c691681b3db1cbce49acc71b8).

### http-proxy
Features:
- Support dynamic reconfiguration of signature subsystem in HTTP proxy, [421cb6b](https://github.com/ytsaurus/ytsaurus/commit/421cb6b424693df3f1b4898b77f7c6683b64edad).

### exec-node
Features:
- Support dynamic reconfiguration of signature subsystem in exec node, [1f0064d](https://github.com/ytsaurus/ytsaurus/commit/1f0064d1520a47b4d3f8e1c7281ac9ca09b4a87d).

### rpc-proxy
Features:
- Support dynamic reconfiguration of signature subsystem in RPC proxy, [ea8492c](https://github.com/ytsaurus/ytsaurus/commit/ea8492cde311d754a66695bf289a91cfad2f2bf0).

### controller
Features:
- Add support for Bearer auth tokens, [d1a9917](https://github.com/ytsaurus/ytsaurus/commit/d1a9917d409729bc4f7b7e1c5035384b517847de).

### data node
Fixes:
- Fixed chunk meta extensions absorption in meta aggregated writer, [f10f2cb](https://github.com/ytsaurus/ytsaurus/commit/f10f2cb1ad9bf3da97ce3e4d596e654d0e046b65).

### master, controller agent
Features:
- Add bulk insert under user transaction, [83002e9](https://github.com/ytsaurus/ytsaurus/commit/83002e9567b928bf2a802fe9abfb59b4cb679344).

### scheduler/exe_nodes
Features:
- [non-opensource]
Support setting the level of quality of service in InfiniBand networks based on the size of an operation within the module, [e9f3bcf](https://github.com/ytsaurus/ytsaurus/commit/e9f3bcf1e3faf739c96dd19ef4e5377d7c5a0ba3).

### overload controller
Features:
- Add log drop tracker in overload controller, [b09ce32](https://github.com/ytsaurus/ytsaurus/commit/b09ce32a57cef032db7b09cb0cec72033a20f919).

### master, proxy
Features:
- Introduce TZ time types, [601a24d](https://github.com/ytsaurus/ytsaurus/commit/601a24db681775881010aa1703868ce348111d35).
Fixes:
- Make HTTP proxy work when master in read-only mode, [56f4970](https://github.com/ytsaurus/ytsaurus/commit/56f497064430a2e15a06849b9cbc026fc6539440).

### yql
Fixes:
- Fix parsing unique index type. There was an error that, if not specified explicitly (SYNC or ASYNC), index type remained with the default value GLOBAL SYNC, despite that it was explicitly specified as UNIQUE in query.
https://github.com/ydb-platform/ydb/issues/17885, [d715fd6](https://github.com/ytsaurus/ytsaurus/commit/d715fd644ba5c41000bb611016a4856ab84f415d).

### dynamic-tables/misc-server
Fixes:
- Fixed snapshot divergence between replay and resave.
Additionally optimized schemaful unversioned readers for yson columns, [b4fd1a1](https://github.com/ytsaurus/ytsaurus/commit/b4fd1a149f5c5f4b58d1f68653bb477668238f4c).

### logger
Fixes:
- Fix memory leak in logger.
```, [56dc38d](https://github.com/ytsaurus/ytsaurus/commit/56dc38d092012a8173b050602d3cab82640a664d).

### UNPARSED
- Fix partition cookie generation for ordered dynamic tables

\* Changelog entry Type:     fix

\* Component: proxy

Fix partition cookie genenation for ordered dynamic tables (partition\_table / read\_table\_partition API calls)
, [6f592cd](https://github.com/ytsaurus/ytsaurus/commit/6f592cdbfe9933ae822c635533ce8cca28445387).

- [25.3] Support local reads throttling similar to writes

Spreading further the mechanism from https://github.com/ytsaurus/ytsaurus/pull/699

* Changelog entry
Type:
Component:

local read throttling is also supported now, similar to write throttling

, [cff3569](https://github.com/ytsaurus/ytsaurus/commit/cff356907310b355eedf4aa379a15ebab10dc4e9).

- [DOCS] Updating release note script

Updated the script that generates the release notes page in the documentation -- changed the level of titles in the description, which is taken from the github releases.

* Changelog entry
Type: fix
Component: docs
, [084dc1f](https://github.com/ytsaurus/ytsaurus/commit/084dc1fe7b6dcc2911d994c49bc12c13f2cc5230).

- YT-15805: Support tz types in python

* Changelog entry
  Type: feature
  Component: python-sdk
, [fe7edc1](https://github.com/ytsaurus/ytsaurus/commit/fe7edc1983765dc18080016ecec161a27da92d94).

- move examples into the single dir

* Changelog entry
  Type: feature
  Component: spyt
, [bb8d047](https://github.com/ytsaurus/ytsaurus/commit/bb8d0473f42287db66f64046c711bf9e6dd2a21a).

- YT-14308 Simple API to read/write yt tables as pd.DataFrame

### Changelog entry

Added `yt.data.pandas`  to read/write `yt.TablePath` as `pd.DataFrame`
, [781fc87](https://github.com/ytsaurus/ytsaurus/commit/781fc878b11f404f7e11708b4a9944b8d7a2b557).

- Introduce option ForceJobSizeAdjuster for map-reduce operation

\###Changelog entry

Introduced option ForceJobSizeAdjuster for sort and MR operations. This options enabled job size adjusting even when corresponding data\_weight per job is explicitly specified, which is typically the case for YQL operations.
, [cce512c](https://github.com/ytsaurus/ytsaurus/commit/cce512c3c37be42997fee9cde84beee9791cdf06).