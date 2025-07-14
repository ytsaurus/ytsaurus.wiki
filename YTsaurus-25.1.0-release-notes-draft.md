YTsaurus 25.1.0 release notes:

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
- Forbidden erasure codecs are now respected by remote copy operations.
- Added node groups attribute for cluster node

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
