YTsaurus 23.2.1 release notes:
YTsaurus 23.2.1 release notes:

### Scheduler and GPU
Features:
  * Disable writing `//sys/scheduler/event_log` by default.
  * Add lightweight running operations.
  * Throttle job scheduling based on scheduling duration in controller.
  * Consider disk quota in job preemption.
  * Support user job monitoring for map operations.
  * Support preempting operations from scheduling segment modules.

Fixes:
  * Fix total resource usage and limits profiling.
  * Do not account job preparation time in GPU statistics.
  * Fix node crash in case of GPU slot acquisition failure.


### Queue Agent
Features:

Fixes:
  * Normalize cluster name in queue consumer registration.

### Proxy
Features:
  * RPC proxy API for Query Tracker.
  * Changed format and added metadata for issued user tokens.
  * Support rotating TLS certificates for HTTP proxies.
  * Compatibility with recent Query Tracker release.

Fixes:
  * Do not retry on Read-Only response error.
  * Fix standalone authentication token revokation.
  * Fix per-user memory tracking (propagate allocation tags to child context).


### Dynamic Tables
Features:
  * Shared write locks.
  * Increased maximum number of key columns to 128.
  * Implemented array join in YT QL.

Fixes:
  * Cap replica lag time for tables that are rarely written to.
  * Fix possible journal record loss during journal session abort.
  * Fix in backup manager.
  * Fix some bugs in chaos dynamic table replication.
  
### MapReduce
Features:
  * Combined per-locaiton throttlers limiting total in+out bandwidth.
  * Options in operation spec to force memory limits on user job containers.
  * Use codegen comparator in SimpleSort & PartitionSort if possible.

Fixes:
  * Better profiling tags for job proxy metrics.
  * Fixes for remote copy with erasure repair.
  * Fix any_to_composite converter when multiple schemas have similarly named composite columns.
  * Fixes for partition_table API method.
  * Fixes in new live preview.
  * Do not fail jobs with supervisor communication failures.
  * Multiple retries added in CRI executor/docker image integration.
  * Cleaned up job memory statistics collection, renamed some statistics.

### Master Server
Features:
  * Parallelize and offload virtual map reads.
  * Emergency flag to disable attribute-based access control.
  * Improved performance of transaction commit/abort.

Fixes:
  * Fixes and optimizations for Sequoia chunk replica management.
  * Fix multiple possible master crashes.
  * Fixes for master update with read-only availability.
  * Fixes for jammed incremental hearbeats and lost replica update on disabled locations.
  * Fix per-account sensors on new account creation.

### Misc
Features:
  * Config exposure via orchid became optional.
  * Support some c-ares options in YT config.
  * Support IP addresses in RPC TLS certificate verification.

Fixes:
   * Fix connection counter leak in http server.
   * Track and limit memory used by queued RPC requests.
   * Better memory tracking for RPC connection buffers.
   * Fix address resolver configuration.
