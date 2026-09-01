## Overview

This document summarizes the key changes, improvements, features, and bug fixes introduced in **YTsaurus 26.1.0**. Thank you to all contributors and maintainers for their work.

Kubernetes operator compatibility: **TBD**.

The full changelog is based on structured changelog entries in `stable/26.1`. Entries already shipped in 25.4 were removed by matching their source commits and normalized subjects.

## Significant changes

- **S3 and offshore storage path.** Added regular S3 chunk readers and writers and introduced `OffshoreDataGateway`, allowing the replication reader to work with medium-aware S3-backed chunk replicas, [62ea768](https://github.com/ytsaurus/ytsaurus/commit/62ea768196c7e34df0705886816b3db84753d127), [3dff2eb](https://github.com/ytsaurus/ytsaurus/commit/3dff2ebdc8a500331dfeb2c62756c3c3971489ce).

- **Multi-consumer queues.** Added the `queue_multi_consumer` entity type together with Queue Agent and Cypress synchronizer support, [16c9776](https://github.com/ytsaurus/ytsaurus/commit/16c9776f137291624bb9faf5cb06c501cf4df87c).

- **Fair-share RPC proxy worker pools.** RPC proxy worker pools now use fair-share scheduling to isolate users and workloads more predictably, [74c922b](https://github.com/ytsaurus/ytsaurus/commit/74c922bea947adfda56151c58c340957e89334b9).

- **Sequoia journal replica support.** Masters can store journal chunk replicas in Sequoia; replica validation and refresh were made safer and more scalable, [8ff3e46](https://github.com/ytsaurus/ytsaurus/commit/8ff3e46695f50dd78865d05558faa50574c9a999).

- **YTQL performance and functionality.** Added the adaptive-sampling `uniq` function, join-table prefetching, lower-memory range inference and `ORDER BY`, and improved query memory tracking, [4ae0e93](https://github.com/ytsaurus/ytsaurus/commit/4ae0e935f89705d9d992c7cceced02606677c912).

- **More robust RemoteCopy.** Erasure chunks are repaired by default during RemoteCopy operations, [a4d75d7](https://github.com/ytsaurus/ytsaurus/commit/a4d75d752279600c000bb40fe8c62978673a9791).

## Breaking changes

- **Old transactions are aborted during upgrade.** All transactions started in 24.2 or earlier are automatically aborted when upgrading to 26.1, [2bb4229](https://github.com/ytsaurus/ytsaurus/commit/2bb4229d6931b866a4e692e7da1a7fbfc10d55b7).

- **Descending sort order is now validated consistently.** `BeginUpload` rejects schemas with descending sort order when `enable_sort_order` is disabled. Clusters using descending sort order must enable it explicitly in `//sys/@config`, [a0968b1](https://github.com/ytsaurus/ytsaurus/commit/a0968b1500958d7fbb7dd0cac122359a7f109b95).

- **Exec-node copy configuration changed.** The experimental `EnableReadWriteCopy` option was removed and replaced by the dynamic `EnableAsyncCopy` option, [6e89981](https://github.com/ytsaurus/ytsaurus/commit/6e89981feacf1c08ba5e6b8b0f57ee7adb23a3cb).

- **Deleted-column schema representation changed.** Deleted columns are stored in table schema attributes instead of regular columns with the `deleted` field, [f77e33d](https://github.com/ytsaurus/ytsaurus/commit/f77e33d777d5a101ba089db97f64eac626a5e447).

- **Erasure journal disk-space accounting was fixed.** For `reed_solomon_3_3`, reported and quota-accounted usage is expected to increase sixfold.

## Full changelog

### Scheduler
#### Fixes & Optimizations:
- `estimated_guarantee_resources` now only account for strong guarantees and do not include integral guarantees, [fd560f7](https://github.com/ytsaurus/ytsaurus/commit/fd560f7f4b914d75962293d21c46920932465ed2).
- Fix scheduler diagnostic counters data race, [6a174a5](https://github.com/ytsaurus/ytsaurus/commit/6a174a5b778f6dbd8d8c2ef98d2f4d41266dec7d).

### Queue Agent
#### New Features & Changes:
- Add Cypress Synchronizer support for multi consumers, [e903382](https://github.com/ytsaurus/ytsaurus/commit/e903382d18112ef884e857fca05b6c29419ee300).
- Add queue\_tag and consumer\_tag for queue and consumer metrics, [bd13601](https://github.com/ytsaurus/ytsaurus/commit/bd13601bf079466f6d9090f40cf80b4cd2cc7f0b).
#### Fixes & Optimizations:
- Update profiling tag in queue agent runtime, [b8c3103](https://github.com/ytsaurus/ytsaurus/commit/b8c310319f8f3dc308b413d49a1a18f4aa63c8db).

### Proxy
#### New Features & Changes:
- Added `queue_multi_consumer` as a create entity type. Use `create queue_multi_consumer` to create a multi-consumer queue table, [16c9776](https://github.com/ytsaurus/ytsaurus/commit/16c9776f137291624bb9faf5cb06c501cf4df87c).
- Add "debug_info" field to structured rpc_proxy logs, [e266982](https://github.com/ytsaurus/ytsaurus/commit/e266982c13cb951a42b651b111dd8e0902a3b0c1).
- Added automatic user addition into groups during YC authentication, [811a602](https://github.com/ytsaurus/ytsaurus/commit/811a602ad72fe4040345dd7b8b80bc2a7873e5ee).
- Worker pool in rpc proxies is made fair-share, [74c922b](https://github.com/ytsaurus/ytsaurus/commit/74c922bea947adfda56151c58c340957e89334b9).
- Introduce `FormattedTableReader` for reading table in format serialised on server-side, [3a8fbae](https://github.com/ytsaurus/ytsaurus/commit/3a8fbae5d72b47762b632317495ad659744193f7).
#### Fixes & Optimizations:
- Set missing X-Yt-Error in `/auth/whoami` handler, [1ddd80d](https://github.com/ytsaurus/ytsaurus/commit/1ddd80da548199823e2953ef35e25beec3bade76).
- Fixed HTTP API for `pull_queue` and `pull_queue_consumer` commands to return `start_offset` in response parameters, matching RPC API behavior, [c95aa6f](https://github.com/ytsaurus/ytsaurus/commit/c95aa6f4bc47507879ffcba96da7a019d21780fd).
- Force node-descriptor requests when the node-directory synchronizer is inactive, [5233c35](https://github.com/ytsaurus/ytsaurus/commit/5233c3592c759c6a2a7cb4708d37d5831a49d112).
- Made the API error `code` field optional, [7508855](https://github.com/ytsaurus/ytsaurus/commit/75088552ffddc7be04715ef6ac823f8a7dc30fed).
- Renamed the distributed-write session timeout option to avoid shadowing and incorrect option handling, [90f2ed7](https://github.com/ytsaurus/ytsaurus/commit/90f2ed7755c238bfcccfc923a13537c7f6ec0d12).
- Ensure correct order of cookies in partition\_tables if ETablePartitionMode::Ordered is specified, [745c410](https://github.com/ytsaurus/ytsaurus/commit/745c410dcfe929c91ffbe38b063cce7156b15269).
- Make separate flag to patch stall rpc requests with total streaming timeout, [a791240](https://github.com/ytsaurus/ytsaurus/commit/a791240ef0a71608f3616cb496fef597d1770c27).
- Increase default RPC stream timeout for stall read/write operations, [0b71cb5](https://github.com/ytsaurus/ytsaurus/commit/0b71cb52b25b2ab08277051f99b1be4b8727d17e).
- Fix bug when executing "read\_table\_partition" in driver with RPC backend results in "table schemas are unknown" error, [19463e3](https://github.com/ytsaurus/ytsaurus/commit/19463e30b38e17db1d397a996cf4f91bf9368feb).

### Dynamic Tables and YTQL
#### New Features & Changes:
- If has_instance_allocator_service=false, bundle controller will automatically annotate new nodes with bundle_controller_annotations. The feature is opt-in and is controlled by annotate_new_nodes flag in the config, [799cae0](https://github.com/ytsaurus/ytsaurus/commit/799cae0896bde664e28f7f867d6799a46f79e923).
- All prepare signatures are now equal to 1. This enables re-assembling commits across cell commit sessions on write retry, e.g. when a tablet moves, [189b4a8](https://github.com/ytsaurus/ytsaurus/commit/189b4a88ada368a7a6b28eb9e9f3d1f859a3d6ae).
- Prefetch join tables if join table ranges can be inferred from predicate/join conditions and expected read data_weight is small enough, [acef51c](https://github.com/ytsaurus/ytsaurus/commit/acef51c37093b685ea320bab9a4ee2dc3b7baa21).
- Distribute leading peers of multipeer tablet cells evenly across nodes, [f617f8d](https://github.com/ytsaurus/ytsaurus/commit/f617f8d16c0f4d542ebd920492e8e1d7c4e6fe3c).
- Minimize the time for which LSM interop occupies automaton threads in tablet nodes, [003bea2](https://github.com/ytsaurus/ytsaurus/commit/003bea2e511192e6704b9a11dff3500a79c633be).
- Implemented sensors tracking time spent waiting on blocked row during insert_rows, lookup_rows and select_rows RPCs, [39624d2](https://github.com/ytsaurus/ytsaurus/commit/39624d2a1d9b36bf3549098bccaffb9c2f72de3f).
- Compact transient representation of block last keys for columnar versioned chunk meta, [afcd32a](https://github.com/ytsaurus/ytsaurus/commit/afcd32ab1f8a14290e1d87ac6eb4453417b1aae7).
- Add {user,system}_data_bytes_transmitted tablet performance counters, [447a677](https://github.com/ytsaurus/ytsaurus/commit/447a6770196896f3382abe2b9cbbf012bf6a9ec6).
- The size of the worker thread pool within rpc proxy is dynamically reconfigurable now, [ce9ca2f](https://github.com/ytsaurus/ytsaurus/commit/ce9ca2f5b24e72afe54dabf74a4a8e0dc847eeb0).
- Add more introspection of tablet balancer through orchid, [b68a47e](https://github.com/ytsaurus/ytsaurus/commit/b68a47e4c7dafa9003c41daf722fecc59961ce7a).
- Add min hash digest fetching and rewrite compaction hint fetching protocol for new digests, [2079c17](https://github.com/ytsaurus/ytsaurus/commit/2079c175a4403eddf625242a40c6fa65abbe58b6).
- Update table mount cache after reshad, [9a23f13](https://github.com/ytsaurus/ytsaurus/commit/9a23f132a169758efb5196d0ba1d8f1e792a516e).
- Implemented `uniq` function for YTQL for adaptive sampling. Higher accuracy and smaller memory footprint on low cardinalities than HLL, [4ae0e93](https://github.com/ytsaurus/ytsaurus/commit/4ae0e935f89705d9d992c7cceced02606677c912).
- Unfolded columns in unfolding indices are allowed to have different names in table and in index, [5de04f8](https://github.com/ytsaurus/ytsaurus/commit/5de04f8ecded1acf776dac9316c473b1828d52a3).
- Enable reshard with slicing by default, [9c3fd9c](https://github.com/ytsaurus/ytsaurus/commit/9c3fd9cd708b6d9a8624eec4a9672f2bea6dfcfc).
- Improved memory tracking of YTQL by implementing a stdlib allocator over memory chunk provider, [8a1ebf5](https://github.com/ytsaurus/ytsaurus/commit/8a1ebf59e6b44deb2822948c34661550b81e94b7).
#### Fixes & Optimizations:
- Respect global enable_tablet_cell_smoothing flag and do not run smoothing when it is disabled, [494ecc5](https://github.com/ytsaurus/ytsaurus/commit/494ecc5364ac544a22dd7aa314378c0c7436008b).
- Fixed excessive usage of memory by YTQL's ORDER BY operator, [bb4555a](https://github.com/ytsaurus/ytsaurus/commit/bb4555a5a8685ca63b254679f00720c86fdf28f5).
- Drastically reduced memory consumption in QL range inference for some cases, [31832d5](https://github.com/ytsaurus/ytsaurus/commit/31832d511358c681c2c01ec3158985d0a0d18f8b).
- Make interesting orderings order-sensitive, [216ca6a](https://github.com/ytsaurus/ytsaurus/commit/216ca6acb62e3f3a416e9c0770118dea7c636296).

### MapReduce and Exec Node
#### New Features & Changes:
- Support reading job statistics in CGroupV2 environment, [b3546e9](https://github.com/ytsaurus/ytsaurus/commit/b3546e96001e2589317742c05b7ccb616f6b9c66).
- Implement a per-job directory mode to allow using different locations for log storage, [2ddacdd](https://github.com/ytsaurus/ytsaurus/commit/2ddacdd8de2a7540ef014cb09e272ddf51d80c95).
- Implemented an option to reuse some volumes between jobs in one allocation for porto job environment, [3067439](https://github.com/ytsaurus/ytsaurus/commit/3067439bce1b361d2672bd50152a6eb0180dead8).
- Experimental EnableReadWriteCopy flag was removed from the slot manager config. Introduce EnableAsyncCopy flag to dynamic slot manager config. It allows artifacts to be copied without blocking slot manager invokers. This is useful when disks are under heavy load, [6e89981](https://github.com/ytsaurus/ytsaurus/commit/6e89981feacf1c08ba5e6b8b0f57ee7adb23a3cb).
- Erasure chunks are now repaired by default in RemoteCopy operations, [a4d75d7](https://github.com/ytsaurus/ytsaurus/commit/a4d75d752279600c000bb40fe8c62978673a9791).

### Master Server
#### New Features & Changes:
- Drop indicies in multicell manager, [79a795c](https://github.com/ytsaurus/ytsaurus/commit/79a795c4babcfbcf03f927216e0432cc52fd5c69).
- Added attributes to monitor chunk merger usage in account, [a33e301](https://github.com/ytsaurus/ytsaurus/commit/a33e301482abc1cb186b0e68d80948ad88226f71).
- Support storing journal chunk replicas in Sequoia, [8ff3e46](https://github.com/ytsaurus/ytsaurus/commit/8ff3e46695f50dd78865d05558faa50574c9a999).
- Refresh all node chunks when a node becomes online if `always_fetch_non_online_replicas` is disabled, [aaa1071](https://github.com/ytsaurus/ytsaurus/commit/aaa1071ab97006ff783137c3e3b41b10846bd75b).
- Implemented a dynamically configurable limit on reshard operation complexity, preventing extremely long reshard mutations, [b1f56ad](https://github.com/ytsaurus/ytsaurus/commit/b1f56adee565ecff68c0f527580b8a4ad8a4cdc7).
- Use replica states consistently during chunk-replica validation and restarted-node processing, [0051f38](https://github.com/ytsaurus/ytsaurus/commit/0051f38ef72c26ad16da5bb5cae600344ad67511).
- Made Sequoia chunk refresh safer and faster by sharding it by cell tag and shard index and adding retries, [ada7443](https://github.com/ytsaurus/ytsaurus/commit/ada74435301178e1e6d22dc862f1d85b37af990a).
- Added asynchronous journal sealing for distributed-write failure recovery, [0f91c3a](https://github.com/ytsaurus/ytsaurus/commit/0f91c3a63e245168bdff535e90832d2d0186e5a3).
- Fetch chunk replicas for journal chunks only from chunk replica fetcher, [e1cc716](https://github.com/ytsaurus/ytsaurus/commit/e1cc716ad5c4fbfe4d037debd957c49667388e9f).
- Allow separate Sequoia settings for different chunk types and configurable Sequoia storage percentages, [1145882](https://github.com/ytsaurus/ytsaurus/commit/1145882dcb556ef87620212398273eb3f1fe5e21).
- Added profiling for MaxChunkListCountPerMergeSession & MaxJobsPerChunkList violated criteria in chunk merger, [550e0f0](https://github.com/ytsaurus/ytsaurus/commit/550e0f042d7eed163c40b42a79d617bbcd088fc5).
#### Fixes & Optimizations:
- Fix @last_seen_replicas being empty for erasure chunks, [efb2d2d](https://github.com/ytsaurus/ytsaurus/commit/efb2d2d8e888b75c18f44327a2e68782c5c32915).
- Change TZ-types inner representation from (presorted timestamp)\+tzName to (presorted timestamp)\+(presorted tzId), [4a0730b](https://github.com/ytsaurus/ytsaurus/commit/4a0730bbd5761f4b40abc44c8152747b0851804c).
- This commit fixes transient memory leak introduced in 26.1, [8b09d32](https://github.com/ytsaurus/ytsaurus/commit/8b09d32b0d1c68363bd34181065d55abdf137dd3).
- All transactions started in 24.2 or earlier will be automatically aborted when updating to this version, [2bb4229](https://github.com/ytsaurus/ytsaurus/commit/2bb4229d6931b866a4e692e7da1a7fbfc10d55b7).
- Fixed the issue of some table types not being creatable within directories with set `commit_ordering` attribute, [c07b875](https://github.com/ytsaurus/ytsaurus/commit/c07b875475046854aee04729a07cebe8713fd624).
- Fixed an issue where BeginUpload verb would permit schemas that have columns with a descending sort order, despite the flag `enable_sort_order` being set to false. This is, technically, a breaking change. If you were actively using descending sort order, please enable it explicitly in `//sys/@config`, [a0968b1](https://github.com/ytsaurus/ytsaurus/commit/a0968b1500958d7fbb7dd0cac122359a7f109b95).
- Fixed resolve for source path in copy, [52510be](https://github.com/ytsaurus/ytsaurus/commit/52510be7ca51ab56c7063565c5507f686159c438).
- Deleted columns are now stored in table schema attributes instead of being represented as regular columns with `deleted` field, [f77e33d](https://github.com/ytsaurus/ytsaurus/commit/f77e33d777d5a101ba089db97f64eac626a5e447).

### Node
#### New Features & Changes:
- Add flags `return_blocks_if_session_fails` and `fail_session_at_read_blocks_deadline` to enable returning blocks when the read session times out, [4cfbb54](https://github.com/ytsaurus/ytsaurus/commit/4cfbb54b62c54bac04fa4e19900da5098ce891a4).
- Added proper cell tag validation for chunks on data node, [16b2f8b](https://github.com/ytsaurus/ytsaurus/commit/16b2f8b36d319c703dc401c39d4c1545eb451e57).

### S3 and Offshore Storage
#### New Features & Changes:
- Introduced `OffshoreDataGateway` and integrated S3-backed chunk replicas into the replication reader, including medium-aware replica selection, [3dff2eb](https://github.com/ytsaurus/ytsaurus/commit/3dff2ebdc8a500331dfeb2c62756c3c3971489ce).
- Added regular chunk reader and writer for S3, [62ea768](https://github.com/ytsaurus/ytsaurus/commit/62ea768196c7e34df0705886816b3db84753d127).
#### Other:
- Made TMediumDescriptor a class and added classes for domestic and s3 media, [42b5ca4](https://github.com/ytsaurus/ytsaurus/commit/42b5ca4f558dff675f1a7604db170f550dfd8c7c).
- Refactored physical chunk reader and writer and moved part responsible for physical chunk layout, [ee3ebbf](https://github.com/ytsaurus/ytsaurus/commit/ee3ebbfcd8c7e04cfd949bf7d977733188417235).

### Core Server
#### New Features & Changes:
- Add `use_send_blocks` flag (default: `true`) to `TReplicationWriterConfig`. When set to `false`, replication writer sends blocks directly to all replicas via `PutBlocks` instead of using `SendBlocks`, [bdc0c2e](https://github.com/ytsaurus/ytsaurus/commit/bdc0c2ee87b88bdb2b8df962f145d2b23d86df0a).
- Distinguished expected exceptions thrown within mutations. Expected exceptions are wrapped into an error with a special code. Unexpected exceptions are logged at dynamically configurable log level with overrides per mutation type, [fa01dd7](https://github.com/ytsaurus/ytsaurus/commit/fa01dd75a22d8d445cfb95075af61f041c898ad4).
- Implemented footprint tracking within RPC/HTTP proxies along with other system categories, [af41aa3](https://github.com/ytsaurus/ytsaurus/commit/af41aa3d13b09cf1c17f8fe07f53668177920025).
- Add monadic operation for RangeTo, [6372fba](https://github.com/ytsaurus/ytsaurus/commit/6372fba78c4ad1eaf58e00879a1b63d0f9b97212).
#### Fixes & Optimizations:
- Fixed data nodes keeping completed read sessions alive until the internal read blocks deadline when fail_session_at_read_blocks_deadline is enabled, [0f53f75](https://github.com/ytsaurus/ytsaurus/commit/0f53f7501058dafa5610039dc372201e6727e027).
- Column meta is now stored in blocks by default, [bdee170](https://github.com/ytsaurus/ytsaurus/commit/bdee17091ff7e80b92ad5b6e1b5f2eea90eb23f1).
- Change the grpc status that is sent in case of an error, [a5ff3cc](https://github.com/ytsaurus/ytsaurus/commit/a5ff3ccefba0eddab5f788c4b2e7f1e72da487e5).
- Fixed off-by-one error in HyperLogLog structure when accessing BiasData, [a541c00](https://github.com/ytsaurus/ytsaurus/commit/a541c00f62959d08f52120e2a4659424489cea84).
- Arrow string types should be represented as YT utf8 and arrow binary types as YT string, [91d8243](https://github.com/ytsaurus/ytsaurus/commit/91d824359f1c6b3568a89ba47439187c9d0e93d0).
