## Overview

This document summarizes the key changes, improvements, features, and bug fixes introduced in **YTsaurus 25.4.0**. Thank you to all contributors and maintainers for their work.

YTsaurus Server 25.4.0 is supported since [TODO: version/link]() version of the Kubernetes operator.

## Significant changes

- **Row-Level Security (RLS) — end-to-end support.** ACEs now accept an `expression`, restricting access to individual rows; `full_read` is extended row-wise (covers `copy`/`concatenate`/`remote_copy`). Wired through master, proxy `read_table` and controller agent in operations; CHYT 2.18+ already supports it, SPYT and YQL/QT — in upcoming releases.

- **Bulk-insert under user transaction — now general use.** Introduced as experimental in 25.3 (the prerequisite for `REPLACE INTO //dynamic/table` in YQL), it is promoted to general availability in 25.4 — safe to use in production workloads.

- **Column constraints in table schema.** Tables can declare per-column value constraints (e.g. `BETWEEN 0 AND 60`). `create`/`alter-table` accept `constrained_schema` and a separate `constraints` map; old clients keep working with plain `schema` without silently dropping constraints.

- **Authorized node expiration.** Master now remembers who set `expiration_time`/`expiration_timeout` and, with `enable_authorized_expiration` on, runs the removal under that user. Prevents accidental cross-account deletions of shared subtrees and gives an auditable lifecycle for auto-expiring nodes.

- **Inplace resharding for dynamic tables.** New `inplace_reshard` mode for tablet actions reassigns pivot keys without rewriting chunks; in-memory stores are provisionally flushed during the reshard, so resharding in-memory tables no longer requires a full re-preload.

- **Distributed write protocol for files.** Files can now be written from many client processes in parallel, the same way tables already could. Removes the single-writer bottleneck for large artifacts and enables fan-out uploads from operations and pipelines.

- **`transfer_bundle_resources` command.** Atomically moves resource quotas (tablet count, tablet static memory) between two tablet cell bundles in a single mutation, making bundle rebalancing safe for automation and the bundle controller.

- **Heavy hitters for lookup queries.** Dynamic tables expose raw and data-weighted heavy hitters for lookups, giving operators a first-class way to find the keys behind cache pressure, hot tablets and skewed read patterns.

- **GPU discovery via `gpu-agent`.** A per-node `gpu-agent` sidecar reports GPU topology, health and assignment to the exec node — the recommended discovery method for open-source deployments and the one wired into the k8s operator.

- **`check_operation_permission` API.** Lets users and orchestrators ask the scheduler whether a given user has a given permission on an operation, mirroring `check_permission` for Cypress objects.

- **`list-job-traces` API and reworked `get_job_trace`.** `list-job-traces` enumerates all GPU traces of a job; `get_job_trace` now streams the trace in Perfetto-friendly format, so large traces open in Perfetto without conversion.

- **Job API in job proxy.** User jobs get a programmatic interface to the job proxy over a Unix domain socket inside the container. First endpoint `OnProgressSaved` lets a job checkpoint and bump its preemptible-progress start time, so preemption restarts from the checkpoint.

- **YTQL syntax v3 — expressivity upgrades.** Several long-standing limitations are lifted:
  - Expressions allowed in `IN` and `BETWEEN`.
  - Integer index in `GROUP BY` / `GROUP BY KEY` (`GROUP BY 1, 2`).
  - New string functions `make_ngrams` and `split`.
  - Reads from tablet followers in `SELECT` queries.
  - Fetch join executed on proxy.
  - Array join with lists of composite and `any` values.

## Breaking changes

- **List nodes are being removed.** Loading a snapshot that contains list nodes will crash master-server. Enable `alert_on_list_node_load` in the dynamic config to detect them in advance; list nodes will be removed completely in the next major version, [f70bb80](https://github.com/ytsaurus/ytsaurus/commit/f70bb80cbb6c4f0287bdedf39ca3ef8130bd670c).

- **Pool tree config cleanup.** Removed `enable_scheduling_tags` (the feature it disabled is no longer relevant) and `max_share_ratio` from pool config (it was used to limit guarantees pre-vector-HDRF), [d807f21](https://github.com/ytsaurus/ytsaurus/commit/d807f213201a3d8621670c9393a9b6eaa46a1437).

- **Use `@banned` instead of `@banned_queue_agent_instance`** for banning queue agent instances, [47cde7b](https://github.com/ytsaurus/ytsaurus/commit/47cde7bc3e323c3c91e8f72d43609c2936f8dfbf).

- **Tablet cell removal throttlers now have non-zero default limits.** `//sys/@config/tablet_manager/tablet_cell_decommissioner/decommission_throttler` and `kick_orphans_throttler` are no longer effectively unlimited; default decommission and orphan check period is reduced to 10 seconds, [41e65ac](https://github.com/ytsaurus/ytsaurus/commit/41e65ac6513a7f016f2aa59a53a46334d0dc6473).

- **Deprecating `list_queue_consumer_registrations`.** New `disallow_list_all_registrations` option in queue consumer registration manager config; this will become the default in subsequent releases after a migration phase, [3a49cef](https://github.com/ytsaurus/ytsaurus/commit/3a49cef6d9c5761736f4c492e5a5758620c23181).

- **Dynamic config path moved:** `exec_node/volume_manager` → `exec_node/slot_manager/volume_manager`. Individual Porto API timeouts and layer import concurrency are now dynamically configurable, [c5016e6](https://github.com/ytsaurus/ytsaurus/commit/c5016e62505a0804d2cea66ae994f4370e51f05b).

## Full changelog

### Scheduler and GPU
#### New Features & Changes:
- Introduce `check_operation_permission` API to verify a user's permission on an operation, [05236de](https://github.com/ytsaurus/ytsaurus/commit/05236dea42005b9d96ab389565ce2a7ef9e32896).
- Add `allow_children_guarantees` option for scheduler pools to forbid child pools from having guarantees, [8b93622](https://github.com/ytsaurus/ytsaurus/commit/8b93622a1fe8cc3b56d4c6ccbd08d62f97dd81e5).
- Introduce `list-job-traces` API to retrieve a job's GPU traces, [d495b01](https://github.com/ytsaurus/ytsaurus/commit/d495b0102af93f629b20a2adc9a221fbab6bf2a5).
- Allow `scheduling_tag_filter` for operations spanning several pool trees, [5c17ea5](https://github.com/ytsaurus/ytsaurus/commit/5c17ea5d5e225c2b135e3d728e9901c37b3976af).
- Increase default allocation preemption timeout to 30 seconds, [f3d1c5a](https://github.com/ytsaurus/ytsaurus/commit/f3d1c5ae864a7c8a0417b3f32d14b4d8d902c2cd).
- Alert when an operation's spec is too large, [9067544](https://github.com/ytsaurus/ytsaurus/commit/9067544414412ce4f794101c7d8846c849986a88).
- Add GPU discovery method via `gpu-agent` (recommended for open source), [7736b0c](https://github.com/ytsaurus/ytsaurus/commit/7736b0c264538d981464fc56b2f7e62bfda50076).

#### Fixes & Optimizations:
- Removed `enable_scheduling_tags` from pool tree config and `max_share_ratio` from pool config (both obsolete), [d807f21](https://github.com/ytsaurus/ytsaurus/commit/d807f213201a3d8621670c9393a9b6eaa46a1437).
- Reworked `get_job_trace` API: streaming output and Perfetto-friendly format, [e6d0e00](https://github.com/ytsaurus/ytsaurus/commit/e6d0e002c1168bfdc5252d5187c262a524fa80f7).
- Removed obsolete checks that blocked preemption when an ancestor pool was starving, [721def2](https://github.com/ytsaurus/ytsaurus/commit/721def28efcf69550e3c1c35759746c107d6569a).
- Allow resource limits overcommit during preemptive scheduling to mitigate resource distribution issues, [273bbc6](https://github.com/ytsaurus/ytsaurus/commit/273bbc600f9545fa1bd917841d4084940687f954).

### Queue Agent
#### New Features & Changes:
- Add consumer offset metric, [0ed5b59](https://github.com/ytsaurus/ytsaurus/commit/0ed5b594e68e8f95e2b51f6638300d1d05855381).
- Add a profiling metric exposing whether a queue agent instance is banned, so external systems can alert on instances banned for too long, [8095e03](https://github.com/ytsaurus/ytsaurus/commit/8095e03f57c31687b106e8bb7e2a73b516fc119f).
- Server-side support for the `queue_agent_controller_liveness` Odin check in multi-cluster environments, [c960ce5](https://github.com/ytsaurus/ytsaurus/commit/c960ce5772797d56389d55b5a880185c1f24af85).
- Use `@banned` instead of `@banned_queue_agent_instance` for banning queue agent instances, [47cde7b](https://github.com/ytsaurus/ytsaurus/commit/47cde7bc3e323c3c91e8f72d43609c2936f8dfbf).

#### Fixes & Optimizations:
- Fix queue agent crashes when a replica object has an invalid replica path (e.g. unbalanced `{` / `}`), [4e7cfbe](https://github.com/ytsaurus/ytsaurus/commit/4e7cfbea0a5c65975d8ea9ec5cf77d91b03f8cd2).

### Proxy
#### New Features & Changes:
- Cookie authorization for Managed YTsaurus, [c445f72](https://github.com/ytsaurus/ytsaurus/commit/c445f726f54becd54899d020ce8d0470d7393677).
- Distributed write protocol for files, [b8c1b0c](https://github.com/ytsaurus/ytsaurus/commit/b8c1b0c8eed58afb5df87ac73b4c696e2483a12b).
- New `disallow_list_all_registrations` option in queue consumer registration manager config — a transitional step toward removing `list_queue_consumer_registrations`, [3a49cef](https://github.com/ytsaurus/ytsaurus/commit/3a49cef6d9c5761736f4c492e5a5758620c23181).
- Support `LinkNode` with attributes via RPC, [570c83f](https://github.com/ytsaurus/ytsaurus/commit/570c83f316e60b00dee9da669af9931de4e9d49c).
- Support RLS (Row-Level Security) in the `read_table` command, [9ee66dd](https://github.com/ytsaurus/ytsaurus/commit/9ee66dd3708f4087b630c68b535c2bb9b1ca471a).
- Make `enable_allocation_tags=%true` the default in HTTP and RPC proxy, [ab45d3a](https://github.com/ytsaurus/ytsaurus/commit/ab45d3a6d917de164d7b41ced8fb6fc3a9ef9c36).
- Per-user concurrency limit in HTTP proxy, [45e5ff6](https://github.com/ytsaurus/ytsaurus/commit/45e5ff6dd2cb9b64df6bd8142113f51f9aa8b026).
- Special skiff column `$remaining_row_bytes`, [d4955a1](https://github.com/ytsaurus/ytsaurus/commit/d4955a18fe0acb6ae232723e235cd61d0994d7ba).
- Register `chyt_http(s)_server` in Cypress, [69595e0](https://github.com/ytsaurus/ytsaurus/commit/69595e0e4872c7eba08f57a89365ff60a6bfcce6).

#### Fixes & Optimizations:
- Fix datetime mapping to protobuf integral types, [c04424a](https://github.com/ytsaurus/ytsaurus/commit/c04424aa0e2aeb7d78705c05414a6c00e7fc0dd1).
- Move `max_children_per_attach_request` (used in distributed write) from Client API to connection dynamic config, [e12ad33](https://github.com/ytsaurus/ytsaurus/commit/e12ad33d1578bc6d4681d9cd912f625819a63744).
- Fix partition cookie generation for ordered dynamic tables (`partition_table` / `read_table_partition`), [f0bb56c](https://github.com/ytsaurus/ytsaurus/commit/f0bb56c0dea88e8c31bd78a866a2b3e6dee16dfb).
- HTTP server now starts listening only after `Start()` is called, [8af9288](https://github.com/ytsaurus/ytsaurus/commit/8af9288c0a15fe9f6944c8a6e1a41f6c08eaeb3b).

### Dynamic Tables
#### New Features & Changes:
- New `inplace_reshard` mode for tablet actions, [bb9f05c](https://github.com/ytsaurus/ytsaurus/commit/bb9f05cf30f8354637b9c8a7dcd46affa75cc45a).
- Provisional flushing of in-memory tables during inplace resharding, [d35b0c2](https://github.com/ytsaurus/ytsaurus/commit/d35b0c2541b0584cb5edf3d74e15d01b6c18cd0e).
- New `transfer_bundle_resources` command — atomically transfers resources between two tablet cell bundles, [e2479e2](https://github.com/ytsaurus/ytsaurus/commit/e2479e29e77ab9cf7bb68f5f40ec33827f754ecc).
- Retain preloaded tablet stores after unmount, [c4ba896](https://github.com/ytsaurus/ytsaurus/commit/c4ba8969adebad0e8931f864c6f42c31a24967ad).
- A configurable share of compaction tasks is reserved for the most starving `{table, compaction reason}` pairs, [5f2ad34](https://github.com/ytsaurus/ytsaurus/commit/5f2ad3481d1910205f46cd837d1aaff5656746e7).
- Heavy hitters and data-weighted heavy hitters for lookup queries, [75e474e](https://github.com/ytsaurus/ytsaurus/commit/75e474ea0d0dc3663ccf8d6697b8c9cca07ce2c5).
- YTQL `make_ngrams` function, [c848ed3](https://github.com/ytsaurus/ytsaurus/commit/c848ed3bf4ff9017e1a22189295b35373214b84e).
- YTQL `split` function — splits a string by a delimiter into a list, [d355e0b](https://github.com/ytsaurus/ytsaurus/commit/d355e0b216eac5e3363f71576711c9bc045f934f).
- Expressions in `IN` and `BETWEEN` (syntax v3), [128294e](https://github.com/ytsaurus/ytsaurus/commit/128294e03b10f4e51ec56d75a9a91b95cd5d8c1e).
- Integer index in `GROUP BY` / `GROUP BY KEY` (syntax v3), [359dfb3](https://github.com/ytsaurus/ytsaurus/commit/359dfb314b554ac070af11b6596acecab835dfe9).
- Aggregating columns are now allowed for unfolding indices; if the unfolded value contains repeats (e.g. `[1;2;3;1]`), table values are aggregated, [8b5954a](https://github.com/ytsaurus/ytsaurus/commit/8b5954ab0143da720af30c25cfc027ec046aae8f).
- Reads from followers enabled in `select` queries, [f8c5fde](https://github.com/ytsaurus/ytsaurus/commit/f8c5fdef325d8bb916d0213f437b2fab85a82e11).
- Proxy subqueries supported in `explain-query`, [0f2799f](https://github.com/ytsaurus/ytsaurus/commit/0f2799fef934603f44738a1d0f466d83ee1c6954).
- Fetch join on proxy, [3c3515c](https://github.com/ytsaurus/ytsaurus/commit/3c3515c9e9eb00c9bf7c4f279c23293deb15c4b4).
- Array join with lists of composite and any values, [be8bc8c](https://github.com/ytsaurus/ytsaurus/commit/be8bc8ccf3baae0a9c14dc00df6e9c209b5907e2).
- Add `MutationVersion` label to all logs written within a mutation, [373b5fd](https://github.com/ytsaurus/ytsaurus/commit/373b5fd901ebaf15019ccec4fde50ce1d234136b).

#### Fixes & Optimizations:
- Sample keys are now tracked under the `tablet_background` category, [009a33d](https://github.com/ytsaurus/ytsaurus/commit/009a33ddd1f74965b4e29eb16ed07c6d44196b1d).
- Query builder produces more balanced ASTs for predicates, [913c370](https://github.com/ytsaurus/ytsaurus/commit/913c370ca25352bd319945e7e9fd7d8682ba438a).
- Avoid excessive memory footprint from memory-tracking in-memory chunks within a memory pool, [8f7f624](https://github.com/ytsaurus/ytsaurus/commit/8f7f624a5417af2ed70baa5c220caa0dcb46307a).
- Fix compaction timestamp digest for `min_data_versions=1`, [7a2a576](https://github.com/ytsaurus/ytsaurus/commit/7a2a5764d1c7e7adfee1b2218cf496b34b35262a).
- Improved performance of aggregate column evaluation, [7ffe4d2](https://github.com/ytsaurus/ytsaurus/commit/7ffe4d276a4dccbd860106a175e56d78915503e9).
- Slimmer QL codegen cache, [ba32890](https://github.com/ytsaurus/ytsaurus/commit/ba328902793b126d5e702955c284cdc89d790fb5).
- Fix crashes from incorrect ids produced by range inference on `is_prefix(...)` expressions, [9c64c4a](https://github.com/ytsaurus/ytsaurus/commit/9c64c4a7d72cd028082274619fc1dd7d2462ac22).
- Add missing `/overload_controller` prefix to profiling sensors, [01f2324](https://github.com/ytsaurus/ytsaurus/commit/01f23249c795f2d982ca5be9b5ebd978019fe329).
- Fix `CASE` operator ignoring the `use_canonical_null_relations` option, [5b48f8b](https://github.com/ytsaurus/ytsaurus/commit/5b48f8b44c5a98b4b720ef01e207c9330b29d996).
- Fix array join when unpacking null lists, [3f8ca76](https://github.com/ytsaurus/ytsaurus/commit/3f8ca760e5a939c28d00202e051b4396bb5da41a).
- Minor use-after-free fix, [2e99e6d](https://github.com/ytsaurus/ytsaurus/commit/2e99e6d2c1ec9b6332afd3c2a0b889d2afea3d74).
- Fix segfault in YTQL codegen for queries with nested subqueries under certain conditions, [63fcaa9](https://github.com/ytsaurus/ytsaurus/commit/63fcaa95f8d8db3535acc0ad3acc1ff53032816f).
- Add missing casts for the `CAST` operator in YTQL, [910cf8b](https://github.com/ytsaurus/ytsaurus/commit/910cf8b213861101762e3a4e1c394c1b7526176b).
- Unflushed timestamp is now preserved for unmounted tablets (matters for tablet actions; regular mount sets it to current timestamp), [63ca9f2](https://github.com/ytsaurus/ytsaurus/commit/63ca9f2962dde8e265bfd121965cd49567c0f4d4).
- Tablet-cell-removal throttlers now have non-zero default limits, and decommission/orphan-check period is reduced to 10 seconds, [41e65ac](https://github.com/ytsaurus/ytsaurus/commit/41e65ac6513a7f016f2aa59a53a46334d0dc6473).
- Fix empty dynamic-store-id pool assertion that could fire when a tablet was moved by the balancer concurrently with an overwriting bulk insert, [144f9b6](https://github.com/ytsaurus/ytsaurus/commit/144f9b6b561582948bf891cef8b3723ce5b80eed).

### MapReduce
#### New Features & Changes:
- Job API in job proxy — exposed to user jobs over Unix domain sockets. Initial endpoint `OnProgressSaved` bumps a job's preemptible-progress start time, [50011e3](https://github.com/ytsaurus/ytsaurus/commit/50011e34c3a6b5965450a67e775ad778d6f19244).
- Use a code-generated comparator in partition reduce when the schema is known, for higher performance, [984cee5](https://github.com/ytsaurus/ytsaurus/commit/984cee50daee8b38850c5de1adbebc6eddedd7c1).
- Exec node chunk cache renamed to artifact cache; metrics moved to `yt/exec_node/artifact_cache`, [70fb3e0](https://github.com/ytsaurus/ytsaurus/commit/70fb3e02c969280515b37b31ee032bbef3714e92).
- Support RLS in operations, [86de387](https://github.com/ytsaurus/ytsaurus/commit/86de3874847f075c83c5a995a642751d2c2021f6).
- Chunk filtration via `input_query` in path attributes — useful for read optimizations, [a12fb8b](https://github.com/ytsaurus/ytsaurus/commit/a12fb8b55619d57c13592d876263c2e05eedc5aa).
- Support `compressed_data_size_per_partition_job` for sort and map-reduce operations, mirroring the option already available for map and merge. Both data-weight and compressed-data-size constraints are honored when slicing input for partition jobs, [8d5a939](https://github.com/ytsaurus/ytsaurus/commit/8d5a939faa0e2645d1d9073918282260267bfe9b).
- Compressed-data-size constraints for sorted operations, including primary compressed-data-size limits and a `consider_only_primary_size` job-sizing option, [1057b82](https://github.com/ytsaurus/ytsaurus/commit/1057b829c51b93680ae5a0db3a90e1ec317cc543).

#### Fixes & Optimizations:
- Fix CA crash when a gang job completes with allocation reusing enabled and the task has waiting jobs, [414ead9](https://github.com/ytsaurus/ytsaurus/commit/414ead98495f9ba744d04dc39256e1ed8f25e5ee).
- Fix controller agent crash during gang job abandoning, [69c205c](https://github.com/ytsaurus/ytsaurus/commit/69c205cc64eb492628191f10e0d01911c7ed78c9).
- Fix readers in MR operations not accounting for nested tables, [ea0179f](https://github.com/ytsaurus/ytsaurus/commit/ea0179f54fe297cec4fd2c0935dd89f3029ee822).
- Disallow stderr/core tables from being dynamic or coinciding with output tables, [030614d](https://github.com/ytsaurus/ytsaurus/commit/030614d284ed44eac8dd3dddfca4975446f25c73).

### Master Server
#### New Features & Changes:
- Tool to reconstruct Sequoia tables for a single-cell master, [ab72b5f](https://github.com/ytsaurus/ytsaurus/commit/ab72b5faaf75e6e1be0b323038fe32fe32b4d73b).
- Constraints on table-schema columns. `create`/`alter-table` accept new `constrained_schema` and `constraints` parameters; tables expose `@constrained_schema` and `@constraints` attributes. Schemas without constraints continue to be deduplicated by `@schema_id`; constraint-set deduplication will follow in subsequent PRs, [9e20c35](https://github.com/ytsaurus/ytsaurus/commit/9e20c35bc4cf38dcf5ebb9175c5a5177053c2a9c).
- Optionally allow renaming and removing fields of structs and variant structs, with separate options for static and dynamic tables. Chunk-reader support will land separately, [1a72f8a](https://github.com/ytsaurus/ytsaurus/commit/1a72f8aba43653418e055b4f7317e5bcdb2d9955).
- Permission check during removal of expired nodes (authorized expiration). New attributes `expiration_time_user`, `expiration_timeout_user`, `expiration_time_last_reset_time`, `expiration_timeout_last_reset_time` and config entries `enable_authorized_expiration`, `expiration_attempt_limit`, `expiration_persist_period`, [5bc8e76](https://github.com/ytsaurus/ytsaurus/commit/5bc8e7615854d2775d329a591b970e13161b35c2).
- Refactoring around `ReplicasData` in chunk, [98021a1](https://github.com/ytsaurus/ytsaurus/commit/98021a1c2704112a0479959aff498a08f12f881c).
- Skip node disposal when a node was restarted, [8616a6b](https://github.com/ytsaurus/ytsaurus/commit/8616a6b4c6b5c838956f933d53fc67e8baeb39eb).
- Handle pending removal subjects, [c103151](https://github.com/ytsaurus/ytsaurus/commit/c10315133bdff36b9a0aedca6c977a8ca9028bfe).
- Loading a snapshot containing list nodes will crash master-server. Enable `alert_on_list_node_load` in dynamic config to detect them; list nodes will be removed in the next major version, [f70bb80](https://github.com/ytsaurus/ytsaurus/commit/f70bb80cbb6c4f0287bdedf39ca3ef8130bd670c).
- "Lie" about `full_read` permission in authorization errors. When a user lacks even basic `read`, the error mentions only basic `read`, so they don't unnecessarily request `full_read`, [655e1a4](https://github.com/ytsaurus/ytsaurus/commit/655e1a468b9a90d3423dfca0253ae289c4697652).
- Allow `expression` in ACEs (RLS). `full_read` now also grants row-wise full read (symmetric to columnar `full_read`) and lets users `copy`/`concatenate`/`remote_copy` the whole table. RLACEs are returned by `GetBasicAttributes` and `CheckPermission`; the client must `||` non-empty RLACE expressions and exclude rows that don't satisfy the result. A null RLACE vector means RLS is not in effect; an empty vector means the user cannot read any rows, [59b0f76](https://github.com/ytsaurus/ytsaurus/commit/59b0f76fad9c042297e0343e8c872a5ca4e2503b).
- Removed duplicate alerts about misconfigured roles on master cells in multicell manager — alerts now only fire on the primary master, [1e5aeff](https://github.com/ytsaurus/ytsaurus/commit/1e5aeff33f4dd30bf58d619932a56dd47bb66549).
- Validation of prerequisites on read (master & cypress proxy), [0392b33](https://github.com/ytsaurus/ytsaurus/commit/0392b332af3f30dc2680855accea433440d87999).
- Local read throttling, mirroring the write-throttling mechanism, [10c9617](https://github.com/ytsaurus/ytsaurus/commit/10c96174c72623e09739098a1c5068491f0a3255).

#### Fixes & Optimizations:
- Fix requests like `create //a/b&` previously failing with "no such child 'b'", [28cecce](https://github.com/ytsaurus/ytsaurus/commit/28cecce8f10b7137e7c404d0d28030ad894ccc43).
- Fix "no such transaction" response on `PingTransaction()` immediately after a leader switch, [3cc6d72](https://github.com/ytsaurus/ytsaurus/commit/3cc6d72f7a37442dff3ec0acb6eb0b81dfe45d69).
- Fix `@maintenance_request` divergence between old and new cells on cell addition, [6c1a006](https://github.com/ytsaurus/ytsaurus/commit/6c1a006ea0b142d2d2d53b3a37fb701982d08e34).
- Secondary index objects now receive a proper ACD (matching the indexed table), [57f8185](https://github.com/ytsaurus/ytsaurus/commit/57f81852eb4745babd4c1caedfe5fab8e97752a2).
- Fix bug in full-read permission check, [444c8f9](https://github.com/ytsaurus/ytsaurus/commit/444c8f9dcac04d435fe72fedd31f51711de051bf).
- Fix issuing leases for master cell, [c491979](https://github.com/ytsaurus/ytsaurus/commit/c491979f25173a6a161d876a3a9b609083954986).
- Fix symlink resolution in `TObjectManager::ResolvePathToLocalObject`, [3ed3073](https://github.com/ytsaurus/ytsaurus/commit/3ed3073421b99c0cf29b2a632db65cba8711caf8).
- Respect `chunk_merger_mode` attribute when chunk merger is disabled, [5ac986d](https://github.com/ytsaurus/ytsaurus/commit/5ac986de16d5844b23a5840b84f0a5c62e282c49).
- Fix validation of revision paths differing from execution paths in cypress proxy, [88ce4c5](https://github.com/ytsaurus/ytsaurus/commit/88ce4c5a96070da78763870234f3c333eb6ecbf9).

### Node
#### New Features & Changes:
- Show `disk_manager` state in orchid, [5c206c3](https://github.com/ytsaurus/ytsaurus/commit/5c206c3a0971e462110872ad963c8fa6a79f41c9).
- Option to skip waiting for preceding blocks in `PutBlocks` requests, [5b23e49](https://github.com/ytsaurus/ytsaurus/commit/5b23e496caee6e015fbe081fa453d762fb64dc64).
- Metrics for huge-pages I/O operations, [320f828](https://github.com/ytsaurus/ytsaurus/commit/320f82816e7cf03ccba2e89e436ecd1f36cab818).
- Integrate CPU overload handling into data node; allow dynamic adjustment of pending-disk-read / pending-disk-write memory limits and the maximum session count, [5a4fe1f](https://github.com/ytsaurus/ytsaurus/commit/5a4fe1f315e49e7add5a3dcb7360899444de46eb).

#### Fixes & Optimizations:
- Fix race in node lease handling: when a node is banned and its lease tx is aborted while a registration is in flight, the new registration could reuse the already-aborted lease, [fe7b03f](https://github.com/ytsaurus/ytsaurus/commit/fe7b03f06c0ee7230beec745a85cba68e9011204).
- Fix intersecting heartbeat flows from nodes to master, [3045473](https://github.com/ytsaurus/ytsaurus/commit/3045473c90e919906bad2407ea7a9d7a01284594).
- Fix race between registration on primary master and receiving new master cells, [3a4f52f](https://github.com/ytsaurus/ytsaurus/commit/3a4f52f52d27f687809d4510cac40db9979efc03).
- Fix node statistics attribute when the node version is newer than master and contains unrecognized memory categories, [f7522fb](https://github.com/ytsaurus/ytsaurus/commit/f7522fb1a51f25599232d98b3f683dd8e02c99de).
- Configure individual Porto API timeouts and layer import concurrency dynamically; dynamic config moved `exec_node/volume_manager` → `exec_node/slot_manager/volume_manager`, [c5016e6](https://github.com/ytsaurus/ytsaurus/commit/c5016e62505a0804d2cea66ae994f4370e51f05b).

### Query Tracker, CHYT and SPYT
#### New Features & Changes:
- Make `YqlAgent::StartQuery` timeout configurable (was hard-coded to one day), [c698cd2](https://github.com/ytsaurus/ytsaurus/commit/c698cd27d57ed32b1de3d14f5d3d7ae8442baabb).
- SPYT 2.7.5 release, [57375cc](https://github.com/ytsaurus/ytsaurus/commit/57375ccd107e71f51e707ddc47861db33b06ecf1).
- Added `--rpc-proxy-config` parameter to `run_local_cluster.sh` (SPYT), [5a182d3](https://github.com/ytsaurus/ytsaurus/commit/5a182d38f48edbe6b0257d4fe63cb5a64d5378b2).
- CHYT-1337: add output table to runtime variables, [05cd02a](https://github.com/ytsaurus/ytsaurus/commit/05cd02ade583eaacd9ecf13cd8e27689e4bceefb).
- CHYT post-review fixes, [1ea5952](https://github.com/ytsaurus/ytsaurus/commit/1ea595219ae94a04a60d453bfae299fcd06768db).


### Other
#### New Features & Changes:
- Make `TAsyncExpiringCache` sharded, [dd06cc5](https://github.com/ytsaurus/ytsaurus/commit/dd06cc5409adcd0e668795ce98b3ab14cd024a05).
- Time at which a memory profile was collected and its collection duration are added to the profile dump, [9aa42a7](https://github.com/ytsaurus/ytsaurus/commit/9aa42a737b0e33efce5f368dcf0632dbe9a093ae).

#### Fixes & Optimizations:
- Fix data race on `UpdateDeadline` in async expiring cache, [5691f7c](https://github.com/ytsaurus/ytsaurus/commit/5691f7cc8e4e5a4a3eb9bd9689ddd9e4d7e71e70).
- Separate expiration and refresh in `TAsyncExpiringCache`, [3a9fd69](https://github.com/ytsaurus/ytsaurus/commit/3a9fd69cad6f57f37130e8f5d6c6420a5ac768e9).
- Fix extra trace contexts when reading columnar chunks outside the schemaless multi-chunk reader context, [f0f0103](https://github.com/ytsaurus/ytsaurus/commit/f0f01032254371a2ea8603cdab14dcc673ac4f78).
- Fix races on memory guard (was not thread-safe, unlike memory tracker), [640e137](https://github.com/ytsaurus/ytsaurus/commit/640e137828c63b47da10eafb9e17ae079fde0911).
- Fix race in master cell directory updates: a planned update and an out-of-band scheduled update could try to apply the same diff, the second one crashing on already-updated state, [5958a9d](https://github.com/ytsaurus/ytsaurus/commit/5958a9dc0533f567c962ade0c90f1b785713baf9).
