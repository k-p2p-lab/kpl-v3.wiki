# Monitoring, Access Logs, and Connection Diagnosis

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

Deploy the stack using the [Swarm deployment guide](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment). It runs the Controller, one Agent per selected node, Prometheus, and Grafana. The data source and **KP2PLab Experiment Analysis** dashboard are provisioned automatically. Use `kpl swarm access` to find the published control-node addresses; the examples below use `control-node` as a placeholder for that host.

The dashboard is written in English, and the Swarm stack sets `GF_USERS_DEFAULT_LANGUAGE=en-US` for the Grafana UI; user or organization preferences can override that UI default. See [Grafana language preferences](https://grafana.com/docs/grafana/latest/administration/organization-preferences/#change-grafana-language).

Grafana initializes its SQLite database on first startup, which may take several minutes depending on disk performance. Follow initialization with `kpl swarm logs grafana`. Subsequent starts reuse the existing database.

The local SQLite database uses WAL mode. Both the database and WAL files are retained in the same Grafana named volume. See the [Grafana database settings](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/#wal).

| Interface | Default address |
|---|---|
| KPL Dashboard | http://control-node:8080 |
| Grafana experiment analysis | http://control-node:3000/d/kpl-experiments |
| Prometheus queries and target status | http://control-node:9090 |
| Controller metrics endpoint | http://control-node:8080/metrics |

The Swarm stack disables anonymous Grafana access and requires `GRAFANA_ADMIN_PASSWORD`. Its setup helper stores credentials in the manager's configuration; `kpl config credentials` prints the configured login. On startup, this stack synchronizes the original Grafana administrator password to the configured value while preserving the existing username and data.

Swarm publishes the Prometheus and Grafana ports on the control node. It also publishes each Agent's dedicated metrics listener on its own node at `KPL_AGENT_METRICS_PORT` (default `9091`). Use `kpl config set` to set `PROMETHEUS_PORT`, `GRAFANA_PORT`, or the Agent metrics port, then redeploy to apply the changes.

The Dashboard header links to Prometheus and Grafana in new tabs. It preserves the current Dashboard scheme and host and substitutes the configured published ports. Direct access and SSH tunnels work when those browser-facing ports match the configured values. If a proxy changes the scheme/path or local forwarding uses different ports, open the actual monitoring addresses separately.

For Dashboard controls use [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard); for run recovery use [experiments](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments); for source exports and backups use [saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results).

## Run and analyze an experiment

1. Use **Run experiment** in the Dashboard to run [`examples/monitoring.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/monitoring.yaml). This small experiment includes both envelope and raw publications.
   Set **Runs** beside **Run** to 1–100 for sequential iterations. Each gets a separate result; failure or **Stop batch** cancels the remainder. See [execution and repetition](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments).
2. Select **Run** (`run_id`), **Agent**, and **Topic** in Grafana. Selecting multiple runs aggregates their traffic and latency samples; network configuration and bandwidth time series identify each run in their legends. Session delivery panels apply only Run, and bandwidth/control panels apply Run and Agent without Topic.
3. After an experiment finishes, set the time range to its execution window to view the recorded series. The default refresh interval is 5 seconds.

Prometheus scrapes `/metrics` on the Controller and Agents every 5 seconds. The Controller returns the metrics URLs of registered Agents through HTTP service discovery; Prometheus then reaches each Agent's host-mode port directly instead of a service VIP. It does not scrape Peers directly or add exporters to individual Peer containers. The Controller aggregates the existing Peer telemetry stream, so telemetry loss under `scope: all` still affects Controller-derived Peer metrics. Monitoring services use a separate Docker network; Peers receive no additional networks or permissions.

## Metric definitions

| Metric | Meaning |
|---|---|
| `kpl_events_total` | Cumulative events received by the Controller, labeled by `run_id`, `agent_id`, `event_type`, and `topic` |
| `kpl_message_bytes_total` | Sum of `fields.wireBytes` in publish/deliver events: PubSub data including envelope JSON/base64 when used, excluding libp2p framing and TCP/IP headers |
| `kpl_p2p_stream_bytes_total`, `kpl_p2p_protocol_stream_bytes_total` | Measured cumulative libp2p stream bytes per run/Agent/direction, overall and by negotiated protocol |
| `kpl_p2p_stream_bits_per_second`, `kpl_p2p_protocol_stream_bits_per_second` | Source interval-average bit/s gauges; query directly, without `rate()` |
| `kpl_p2p_bandwidth_sample_timestamp_seconds`, `kpl_p2p_bandwidth_sessions` | Latest source sample time and counts of sessions with/without a normal post-close sample; see [bandwidth quality and limits](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) |
| `kpl_gossipsub_control_rpcs_total` | RPC envelopes containing each GossipSub control type, separated by `send`, `recv`, and local pre-send `drop` |
| `kpl_gossipsub_control_entries_total` | Repeated protobuf control entries carried in those RPCs |
| `kpl_gossipsub_control_message_ids_total` | Non-unique message-ID reference occurrences in IHAVE, IWANT, and IDONTWANT entries |
| `kpl_gossipsub_control_peer_exchange_records_total` | Peer-exchange records carried by PRUNE entries |
| `kpl_window_stable_pairs`, `kpl_window_reached_pairs` | Mature message/receiver-session pairs proven subscribed for the whole delivery window, and their on-time successes; labeled by `run_id` |
| `kpl_window_unknown_pairs`, `kpl_window_missed_pairs`, `kpl_window_late_pairs` | Unknown receipt and confirmed miss among stable pairs; late counts overlap one of those outcomes when no on-time receipt exists |
| `kpl_window_delivery_ratio` (`bound`: `lower` / `upper`) | Logical bounds on stable conditional delivery, absent with no stable pairs; not confidence intervals |
| `kpl_window_initial_pairs`, `kpl_window_initial_reached_pairs`, `kpl_window_initial_unknown_pairs` | Known starting-cohort pairs, on-time successes including departed sessions, and unknown receipts |
| `kpl_window_initial_delivery_ratio` (`bound`: `lower` / `upper`) | Logical delivery bounds within the known starting cohort; absent only when that cohort is empty |
| `kpl_window_stable_coverage`, `kpl_window_stable_coverage_upper_bound` | Lower and upper coverage bounds: stable / known-starting, and (stable + continuity-unknown) / known-starting; absent only when the known starting cohort is empty |
| `kpl_window_departed_pairs`, `kpl_window_continuity_unknown_pairs` | Known starting pairs confirmed departed before the deadline, and pairs with neither proven departure nor proven continuity through the deadline |
| `kpl_window_publication_availability_unknown_pairs`, `kpl_window_availability_unknown_pairs` | Candidate pairs lacking proof of availability at publication, and the aggregate of publication-time and continuity uncertainty |
| `kpl_window_pending_publications`, `kpl_window_finalized_publications` | Messages before their deadline and messages whose window has elapsed; late telemetry can still revise finalized results |
| `kpl_window_measurement_incomplete`, `kpl_window_legacy_publications` | Known unscoped measurement streams (0/1), and publications using historical definitions; a zero flag does not detect completely invisible telemetry |
| `kpl_window_propagation_latency_seconds` | First on-time stable remote envelope delivery histogram, labeled by `run_id`, receiving `agent_id`, and `topic`; raw/local/late/departed/unknown/invalid samples excluded |
| `kpl_window_duplicate_copies`, `kpl_window_duplicates_per_reached_pair` | Observed extra PubSub copies within the window at successful stable remote pairs, and copies per successful pair |
| `kpl_operation_failures_total` | Publish/leave failures recorded under `onError: continue` |
| `kpl_telemetry_dropped_events_total` | Reported telemetry loss; neither P2P packet loss nor proof that unreported loss is zero |
| `kpl_nodes` | Peer counts by experiment, Agent, group, role, type, and state |
| `kpl_agent_*` | Agent status, capacity, heartbeat, and Agent + Peer CPU/memory resource gauges reported through the Controller |
| `kpl_experiment_*` | Experiment state, phase, and job state |
| `kpl_network_configured_*` | Effective configurations of starting/ready Peers, aggregated by group; delay includes mean/min/max, while jitter/loss report the mean |
| `kpl_local_*` | Each Agent's local Peer states, capacity, pending cleanup, and telemetry queue length |
| `go_*`, `process_*` | Runtime, CPU, and memory metrics for the scraped Controller/Agent processes; these do not represent total Peer container resource usage |

`kpl_network_configured_loss_ratio` is the configured packet loss ratio, not an observed loss rate. Configured delay is also distinct from measured RTT. The `graft`/`prune`/`remove_peer` events help analyze PubSub mesh changes; they are neither a TCP connection graph nor a complete mesh snapshot.

For scheduled network changes, configured gauges follow the latest configuration reported as successfully applied by the Peer. Peers with `networkPending: "true"` are excluded until that report arrives. Status reporting, Agent heartbeat and Prometheus scraping introduce observation delay; `scope: all` can delay the report further even while the local schedule continues.

Scheduled Peers emit `network_config_applied` for the initial application and each applied change, with `fields.network`, `reference`, `after`, `revision`, `initial`, and `lateByMs`. The initial event confirms the startup configuration; later events are recorded after `tc` returns successfully. Lateness is measured against the selected schedule deadline and includes initialization time for the startup event. Skipped intermediate revisions indicate late entry or timer catch-up. Clock basis, offset and uncertainty fields follow the existing synchronized-clock event convention. `network_config_failed` records the failed revision, reference, deadline offset and error, and the Peer exits with an error rather than continuing under unconfirmed conditions. These events are saved in `events.jsonl`; whether a scenario subsequently fails also depends on its readiness, publication and error-handling phases. See [scheduled network changes](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#scheduled-network-changes).

Control counters use only `run_id`, `agent_id`, `direction`, and `control_type` labels. The Topic filter does not apply because IWANT and IDONTWANT contain no topic and one RPC may contain several topics. `send` records outbound queue admission rather than remote receipt, `recv` precedes later router policy checks, and `drop` is a local queue/size rejection rather than `netem` loss. Read RPC, entry, message-ID-reference, and PRUNE peer-exchange counts as separate units. Exact per-RPC topic counts and the per-Agent totals in `metrics.json` remain in the result ZIP. See [experiment metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#gossipsub-control-traffic).

For current relationships, the Dashboard's [interactive topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) uses Peer status snapshots to display transport, Kademlia routing-table, and GossipSub mesh layers independently. The Controller also saves sampled protocol graphs in `observations.jsonl`; these merge topic edges within each protocol and do not retain every intermediate transition or individual score pair. Prometheus has no corresponding complete graph history.

Grafana session panels use only the Run filter and aggregate receiver-pair counts, not averages of percentages. Bounds describe observed cohorts; they do not establish an unseen population. Starting-cohort delivery and stable coverage remain available despite publication-time availability warnings or `measurementIncomplete`; they are N/A only when the selected runs contain no known starting pair. For each aggregation, known starting = stable + departed + continuity-unknown. The legacy-publications panel identifies historical data excluded from these results. New panels use `kpl_window_*` only; historical `kpl_delivery_*` and `kpl_propagation_latency_seconds` keep their old meanings and must not be combined.

Overall `deliver` counts include local delivery and cannot be divided by publication counts to obtain reachability. TCP retransmissions can turn packet loss into delay rather than message loss. See the [metric definitions and formulas](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics). Late batches can correct window gauges and histogram buckets; query them directly, not with `rate`/`increase`. Grafana latency shows cumulative whole-run quantiles, not quantiles restricted to the selected time range.

Cumulative counters are independent of the web interface's 300-event recent buffer. Process-isolated Runs retain fsynced sealed counters and small scientific summaries across Controller restarts, without replaying historical raw logs into the main process. Retirement checks after a Controller restart preserve the stored counters and terminal Node counts of an already retired Run even when its in-memory summary cache is empty. A summary that reports publications but contains no counters requires the existing idle correction to replay its original events; a source-read failure preserves the previous summary and the correction obligation. Active, unsealed state is not automatically resumed. Late source changes reserve a correction process and keep the previous summary until publication. Prometheus retains earlier scrape samples under its own policy; `rate`/`increase` cannot recover unseen telemetry or reproduce exact integer counts from every scrape interval. Reading historical labels still costs time proportional to their count; process reset does not impose a new monitoring-retention policy.

In Run-worker mode, a scrape streams each historical summary once for event counters, scientific metrics and retired `kpl_nodes` counts, without retaining a full historical cache. When older terminal-node history overlaps retirement evidence, Node identities are merged exactly and the original stored terminal state is preserved. Such mixed histories require additional local evidence reads and temporary identity bookkeeping for one Run. Missing, damaged or changing evidence fails the collection rather than reporting an invented zero.

Deleting a saved Run releases its Controller event counters, metric initialization caches, detailed live accumulator, phase timing history and recent-event references. The durable deletion marker prevents late telemetry or heartbeat initialization from recreating these counters, including after restart. Terminal Peer inventory remains available for lifecycle fences. Prometheus retains previously scraped samples under its own retention policy. Saved completed Runs retain their durable summaries; their full live accumulators and temporary Node state are released after verified Run reset.

## KPL CPU and memory

KPL resource usage covers each Agent container and its owned running Peer containers. **CPU is a percentage of the Docker host's total logical CPU capacity**: `100 × occupied cores / host logical CPUs`. For example, four busy cores on a 16-CPU host are 25%. The Agent reads `online_cpus` (or legacy per-CPU counters) from Docker stats, with a bounded, cached `/info` fallback. This denominator is host capacity, not the Agent container's CPU quota or configured Peer capacity. The numerator includes only KPL containers, not unrelated host processes. Memory is the sum of container cgroup usage; the default display is working set after subtracting inactive file cache, and raw usage including cache remains available.

Three scopes are available together: **Agent + Peers** (the existing total), **Agent only** (the Agent container), and **Peers only** (all owned running Peer containers). They reuse the same Docker reads, timestamp, and host CPU capacity; the split adds no polling or Docker requests. Each scope has its own measured/expected container counts and freshness checks. Agent-only container usage is distinct from the existing `process_*` CPU and resident-memory panels, which remain available.

Fleet CPU is capacity-weighted over Agents with fresh samples and known CPU counts: `100 × sum(occupied cores) / sum(host logical CPUs)`. It is not the sum or simple mean of percentages. For the standard one-Agent-per-host deployment, this represents KPL usage across the participating host capacity. Memory sums all available Agent measurements. If an older Agent does not report its host CPU count, memory remains available, CPU percentage is unavailable, and the fleet CPU coverage reports that omission. Existing raw core gauges and process counters remain available; Grafana's separate Agent-process CPU panel also uses host capacity as 100%, while process memory remains separate from combined KPL memory.

The Agent reads the local Docker Engine in a separate loop about every ten seconds, with four concurrent requests and an eight-second cycle deadline. It reuses CPU counters and one-shot stats reads; newly observed containers share a one-second warmup before their second read. It does not launch a Docker CLI process per sample or Peer, and metrics scrapes and heartbeats do not wait for Docker reads. The inventory at the start of the cycle defines the expected containers. Containers that start and stop entirely between samples and brief peaks cannot be reconstructed.

**Partial samples remain usable**: if 46 of 47 containers are measured, the displayed CPU and memory sum those 46 containers and show **Partial · 46/47 containers**. Missing usage is not extrapolated. An entirely unavailable sample, an offline Agent, or a sample older than 30 seconds contributes no live values. For a nonempty scope, zero successfully measured containers remains N/A. A successfully discovered empty Peer inventory is a complete zero-CPU/zero-memory sample; an unavailable inventory is never treated as empty. If only the Agent container fails measurement, available Peer measurements are still recorded, and vice versa. Scope totals use their own measured-Agent counts and CPU denominators, so fleet percentages with different missing samples need not add up to the combined percentage. Compare coverage before interpreting a resource drop during churn.

The Controller exposes `agent_id` gauges: `kpl_agent_cpu_usage_percent` (host percent), `kpl_agent_cpu_capacity_cores` (its denominator), `kpl_agent_cpu_usage_cores` (raw occupied cores), both `kpl_agent_memory_working_set_bytes` and `kpl_agent_memory_usage_bytes`, `kpl_agent_resource_sample_timestamp_seconds`, `kpl_agent_resource_sample_complete`, and `kpl_agent_resource_containers` (`kind="expected"` or `"measured"`). The complete flag stays zero for partial samples even though their values are exported. Measured-container counts are zero for stale/offline/unavailable samples. Grafana shows per-Agent and weighted fleet CPU, summed memory, and the percentage of expected containers measured. The existing five-second Controller scrape stores history without per-container TSDB labels.

The additional `kpl_agent_component_*` gauges mirror the same CPU, memory, timestamp, completeness, and coverage suffixes, with `agent_id` and `component="agent"` or `component="peers"` labels (coverage also has `kind`). Existing combined `kpl_agent_*` series keep their names and labels. Grafana adds Agent-container and Peer-container CPU/memory panels, component fleet totals, and expected/measured container counts. These are a fixed two components per Agent, not per-Peer series.

In **Agent Status**, **Current CSV** exports current values, `complete`/`partial` status, coverage, and the fleet aggregate. CPU uses `cpu_percent_host`; `cpu_capacity_cores` records the denominator. Select a period from five minutes to 24 hours for **History CSV**, or **Summary CSV** for counts, sample means, minima, maxima and first/last timestamps. History CPU is `cpu_percent` with unit `percent_host`, memory is in bytes, and coverage is exported as separate `containers_expected` and `containers_measured` series. Partial samples are included in means; missing usage is not estimated. Samples are not interpolated and averages are not exact time integrals. CPU percentages use a new gauge so old one-core percentages are never mixed in or divided by today's CPU count; historical normalized CPU is available only after upgraded Agents and Controller start reporting it. History remains in Prometheus, not experiment ZIPs, SSE or NAS run logs.

Current, history, summary, and interval CSVs include available rows for all three `scope` values: `agent_and_peers`, `agent`, and `peers`. Group by scope when analyzing downloads; adding all three would double-count the same usage. Component history begins after the Agent and Controller are upgraded and Prometheus scrapes the new gauges. Older Agents and historical combined-only recordings do not supply a breakdown and are not backfilled with zeros or estimated from process counters.

**Interval measurement** in Agent Status adds **Start measurement** and **Stop measurement**. Starting saves the Controller's current time; stopping fixes the end time. Select a completed interval for **Interval CSV** or **Interval summary CSV**. One active interval is shared across browsers, continues while the page is closed, and survives a Controller restart when its data directory is retained. An interval ends automatically at 24 hours. The latest 100 interval records are kept in `<data-dir>/agent-resource-measurements.json`, outside `runs`; starting the next interval removes the oldest record when this limit is reached. Existing current and recent-history exports remain available.

Use **Delete interval** beside the interval downloads to remove the selected completed measurement. Stop an active measurement first. Deletion persists across restarts and removes the saved interval/download entry; the shared Prometheus history and downloaded CSV files are retained.

In **Agent Status → ⚙️ → Disable Agent**, participation is saved per Agent ID. Disabled Agents show **Excluded** for hardware usage, contribute neither values nor denominator capacity to fleet totals, and disappear from topology and new placement candidates. The Agent and existing Peers keep running. Controller resource gauges omit them on the next scrape; process-only Agent targets disappear on the next discovery refresh. Past history remains available and is not retroactively filtered or erased; an interval crossing a disable contains samples collected while that Agent was eligible. Enable the Agent again to resume participation.

Interval boundaries select Prometheus scrape timestamps in `(startedAt, endedAt]`. They do not start another collector or change Agent sampling frequency. A CPU value summarizes the preceding Agent sampling period (normally about ten seconds), which can overlap the start boundary; repeated scrapes can contain the same latest Agent sample. Very short intervals may contain no samples. Closing or restarting the Controller can leave gaps, which are excluded from statistics. Stopping works without Prometheus; downloads can be retried after it recovers. The interval index stores only timestamps, not a sample archive: download availability depends on Prometheus retention and export size limits. Save the CSV for long-term use.

Swarm automatically uses the task name in `KPL_SWARM_TASK_NAME` to identify the Agent container and the existing Docker socket mount for read-only resource requests. Custom Agent launches can use `--self-container <container-name>` and `--docker-socket <socket-path>`; a missing identity/socket produces unavailable KPL totals rather than reporting Peers alone. Controller history exports use `--prometheus-url` / `KPL_PROMETHEUS_URL`: the stack sets `http://prometheus:9090`, while a standalone Controller defaults to `http://127.0.0.1:9090`. Current values work even when Prometheus is unavailable. History downloads require the same Dashboard login and are limited to two concurrent requests, 15 seconds, 16 MiB of upstream response, and 250,000 samples; choose a shorter period when the export is too large. Rebuild/redeploy Controller and Agents and apply the versioned Grafana dashboard config to enable collection; old recordings cannot acquire historical resource samples retroactively.

### Controller memory and request load

Controller telemetry admission is bounded before body decoding; its exact limits and retry contract are defined in [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#internal-cluster-endpoints). The Controller exports `kpl_controller_telemetry_inflight_requests` (decoding or committing), `kpl_controller_telemetry_waiting_requests` (undecoded waiters), and `kpl_controller_telemetry_rejected_total` (requests rejected before decoding). Rejections do not mean that accepted telemetry was discarded; correlate them with Agent spool backlog and storage latency. `/metrics` allows two concurrent scrapes and returns `503` for excess requests. Its admission slot stays occupied until collection and response finish, even if the scraping client times out.

Live `session-window-v1` receipt/session indexes and latency aggregation live in the per-Run process. The persistent Controller durably journals and deduplicates ingress and retains small summaries; it does not reconstruct the full old accumulator in an HTTP or scrape handler. Late evidence and matured delivery deadlines are corrected as internal Run maintenance at safe execution boundaries or while idle, without a separate FIFO item. The previous summary remains available until replacement succeeds; metadata-only changes reuse a summary only after its complete event input is verified. Offline analysis reconstructs detailed receiver groups and samples from pinned saved logs in its own process. [Dashboard SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api#dashboard-sse) shares bounded snapshot work and releases canceled readers.

Run process replacement releases its heap and OS-owned descriptors after verified cleanup; it does not cap the entire service/container/host memory footprint. Durable source logs, identity indexes and compact result/fence history remain for late corrections and lifecycle checks. On the **Controller host**, compare `MemAvailable` and file/slab cache with the persistent process and child RSS/Go heap and the container working set, and inspect Prometheus/Grafana separately. Low `MemFree` alone cannot establish a Go leak. No forced GC or kernel cache clearing is part of normal operation.

### Agent memory during long experiments

The Agent releases topology/score snapshots once a Peer container is confirmed removed, including failed Peer processes. Acknowledged terminal history is reduced to the most recent 64 records; older compact identities and evicted run fences stay in the Agent's **local** `peer-history/` directory. It is not under `runs`. Retired Peers share one bbolt database file, `peer-history/nodes`, instead of one JSON file per Peer; `runs/` and `fences/` still contain per-run metadata. Lookup uses a disk-backed key, and Controller re-registration replays bounded pages without loading every historical record into the Go heap or holding a database transaction during a network send. Pending acknowledgements and failed container removal are never discarded. If completed records awaiting retirement or termination markers waiting for event-queue space reach 4,096, new admission pauses with `503` until delivery/storage recovers; existing Peers continue. Keep the Agent data volume to preserve retired-ID and generation checks.

A memory-mapped retired-Peer database can add resident file pages while the Go heap stays small. Compare process `RssAnon`/`RssFile` or `smaps_rollup` with Go heap and the container’s anonymous/file/cache counters. These scopes overlap and must not be added. Shared pages can remain charged to a different cgroup from a later reader; see [Linux memory ownership](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html#memory-ownership). A large RSS alone does not identify a Go leak or prove the database is responsible.

Correlate Peer failure errors with `kpl_local_cleanup_pending` and available capacity. A failed Peer can already be fully removed, while a normal stop can still be waiting for container removal. Successful cleanup must not erase the original process failure. The distinction and capacity-release rule are defined in [shutdown behavior](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown).

At first startup, existing `peer-history/nodes/` JSON records are copied in bounded batches, validated, and installed as the database using an atomic path exchange. This conversion requires a Linux filesystem with rename-exchange support; on failure, the original files remain and startup reports the error. The old directory becomes `nodes.migrating/`; maintenance compares records with the database and removes at most 128 matching files per pass. A restart resumes this cleanup. The converted `nodes` path deliberately blocks older Agents that expect a directory, preventing silent loss of duplicate-ID protection. Keep using an Agent that supports this format; draining telemetry alone does not make the converted history compatible with older images.

The Agent `/metrics` endpoint exposes `kpl_local_history_records{kind="peers"|"run_fences"}`, `kpl_local_history_retired_total{kind="peers"|"run_fences"}`, and `kpl_local_history_cleanup_errors_total`, all labeled by `agent_id`. In steady operation, acknowledged history tends toward 64 Peer records and 128 cached run fences; pending work can temporarily increase these counts. Check these alongside `kpl_local_cleanup_pending`, `kpl_local_telemetry_queue_events`, `go_memstats_heap_alloc_bytes`, and `process_resident_memory_bytes`. Heap allocation, resident memory, and container working set are different measures: freed objects may not immediately reduce RSS/working set. No forced GC or artificial zeroing is used to hide memory usage. See the [synthetic churn regression](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance#agent-memory-retention-regression).

Peer exit waits now use the Docker Engine API over the local socket instead of keeping a `docker wait` subprocess alive for every Peer. The wait connection pool is separate from resource sampling and has no lifetime deadline; cancellation still triggers the existing container-removal path. `--docker-socket` selects this socket as well as the resource sampler's socket; it must reach the daemon used by the Docker CLI for Peer creation. Config files for acknowledged, successfully removed Peers are deleted by history maintenance, including recent retained records; unrelated files, lifecycle history, and failed-cleanup records are preserved. This does not retroactively sweep orphan config directories left by older Agent processes.

Docker CLI helper groups are reclaimed on failure or cancellation, with bounded waits for inherited output pipes. Repeated surviving helpers need investigation separately from Peer containers awaiting confirmed removal; compare process RSS and cgroup accounting with the cleanup metrics. See the [shutdown behavior](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown) for the limits of command cancellation.

An Agent startup error `data directory is already in use by another Agent` indicates that the same data directory is already locked. Inspect running tasks and processes before stopping a duplicate. The presence of `agent.lock` alone does not identify a live owner, and deleting it can bypass the protection. Follow the [Agent storage ownership contract](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#data-storage-and-restart).

Accepted telemetry payloads stay in the local disk spool. RAM retains an offset/run index plus a forwarding window of at most **5,000 events / 1 MiB of serialized events**; one individually valid large event may exceed that window, up to the existing 10 MiB forwarding limit including the batch envelope. This is an encoded-data budget, not a Go heap limit. Recovery streams legacy spool arrays and loads only this window. Two requests may decode/admit telemetry concurrently. Up to 64 additional requests wait without decoding for at most one second to absorb short bursts. New batches receive `503` with `Retry-After` when the undecoded wait queue is full or expires or the pending backlog would exceed **50,000 events / 256 MiB**. Pending disk and in-flight events both count. A full backlog also pauses new Peer admission, preventing continued churn from accumulating unlimited termination records; already-running Peers retain their final evidence, so those records can temporarily exceed the normal cap. Existing oversized backlogs are preserved and drained. Run completion waits for that run's disk backlog as well as active delivery; retries preserve event identities and order.

The Peer buffer before Agent admission has a separate limit of 10,000 queued events plus the current send batch. It has no queue-wide byte budget. Large control traces can therefore consume substantial Peer memory during sustained delivery failures even while the Agent's byte budget is respected. Compare Peers-only memory and delivery loss evidence with Agent backlog; the Agent spool budget is not a Peer heap limit. Do not infer host OOM from event count alone.

Queuing termination evidence and waiting for telemetry backlog checks happen outside the Agent state lock. A slow spool write therefore leaves heartbeat snapshots and other Peers' lifetime cancellations available. Creation admission checks cancellation and run fences again before reserving capacity; see [admission and cleanup](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity#admission-cleanup-and-load).

Small batches share an append-only `.jsonl` segment with a 4 MiB rotation target; a single larger accepted batch may exceed that target within the existing segment limit. Checksummed append-only ACK journals replace per-batch cursor-file replacement. One fully acknowledged active segment is retained for reuse, so a zero pending-event count does not mean an empty spool directory. This reduces inode/dentry churn and associated kernel-cache pressure. Forwarding copies persisted JSON directly into the byte-bounded batch without rebuilding `Fields` maps; recovery retains only the offset index. The 5,000-event cap lets small events use the existing 1 MiB budget instead of stopping at 250 events.

Pre-admission `503` responses now trigger safe Controller retry. Unpinned placement skips the busy Agent until `Retry-After` expires and can use another eligible Agent; pinned/single-agent placement waits for its selected Agent. The scenario context still bounds waiting, and stop/cancel releases reservations promptly. Arbitrary 503s, transport failures, and timeouts are not blindly re-placed because a Peer might already have been created. Admission waits are logged with Run and Agent IDs and can delay joins under sustained overload.

Old `.json` spool arrays remain readable. The `format-v2.json` marker prevents an older Agent from silently ignoring pending `.jsonl` evidence during rollback. Normal shutdown after delivery drains removes the empty active segment and marker. This clears only the spool guard: the converted Peer-history database still requires a compatible Agent image. Keep the Agent volume when updating or recovering.

Additional Agent metrics separate the sources of memory growth:

| Metric | Interpretation |
|---|---|
| `kpl_local_agent_memory_bytes{kind="…"}` (`usage`, `working_set`, `anonymous`, `file`, `inactive_file`, `kernel`, `slab`, `slab_reclaimable`, `slab_unreclaimable`, `kernel_stack`, `page_tables`, `socket`) | Agent-container cgroup accounting from the existing resource sample, including subprocesses. Unsupported counters are omitted. Categories overlap; do not sum them. |
| `kpl_local_agent_memory_sample_timestamp_seconds` | Source timestamp; check freshness before interpreting cached samples. A failed self-container sample omits the breakdown. |
| `kpl_local_peer_wait_connections` | Active Engine exit-wait connections; these no longer correspond to Docker CLI processes. |
| `kpl_local_telemetry_backlog_bytes`, `kpl_local_telemetry_window_bytes` | Serialized backlog size versus loaded/in-flight window size; neither is a heap measurement. The backlog includes payloads on disk. |
| `kpl_local_telemetry_decoders`, `kpl_local_telemetry_decoder_waiters`, `kpl_local_telemetry_decoder_rejected_total` | Active admission requests (maximum two), undecoded waiters (maximum 64), and requests rejected before decoding; rejected batches must be retried. |
| `go_threads`, `go_memstats_stack_sys_bytes` | Go runtime OS-thread count and reserved stack memory. Compare with cgroup `kernel_stack` to distinguish initial runtime growth from growing history/cache costs. |
| `go_gc_heap_live_bytes`, `go_gc_heap_goal_bytes`, `go_gc_cycles_total_gc_cycles_total` | Last-GC live heap, next heap goal, and completed GC cycles, alongside existing `go_memstats_*` and `go_gc_duration_seconds`. |
| `go_cpu_classes_gc_total_cpu_seconds_total`, `go_cpu_classes_gc_mark_assist_cpu_seconds_total`, `go_memory_classes_*` | Runtime GC CPU estimates, allocation-assisted GC cost, and heap/metadata memory classes. These describe the Agent Go process. |

An initial rise after the first experiment can include runtime stacks, connection pools, and reusable buffers. Compare successive idle periods with similar active Peer counts and empty telemetry queues. A rising `slab_reclaimable` alongside cumulative retired Peers, with stable threads/live heap, points toward filesystem metadata rather than retained Go objects. The single-file history store removes the per-Peer inode growth; it does not cap database file size, OS page cache, or total container memory. See the [observed history/cache trend](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance#retired-peer-history-and-kernel-cache).

Compare **Agent only** working set against `process_resident_memory_bytes` and Go live heap. A low process RSS with a high container reading calls for inspecting the cgroup file/kernel counters; forcing Go GC cannot free other processes' memory or explain all kernel charges. The [memory regression](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance#agent-memory-retention-regression) checks queue recovery and delivery without relying on production GC forcing.

### Repeated runs and resource pressure

A `503` does not by itself identify file-descriptor exhaustion. Correlate the response body and endpoint with the Agent's existing resource and delivery metrics. Preserve the distinction between a process, its container and the whole Linux host.

| Observation | Check | Interpretation |
| --- | --- | --- |
| New Peer admission says telemetry backlog is full | `kpl_local_telemetry_queue_events`, `kpl_local_telemetry_backlog_bytes`, and delivery/storage latency | The Agent is retaining accepted evidence and applying the [telemetry admission limits](https://github.com/k-p2p-lab/kpl-v3/wiki/api#internal-cluster-endpoints). Increasing FD limits does not drain it |
| Admission says terminal evidence awaits delivery or local storage | `kpl_local_history_records`, `kpl_local_history_cleanup_errors_total`, local disk space and `kpl_local_cleanup_pending` | Confirm acknowledgement, history retirement and container removal separately |
| Agent `/metrics` returns `503` while health/status still work | Concurrent scrapes and local spool I/O | Each metrics endpoint allows two in-flight collections, just like the Controller. The Agent's API and separate metrics listener have independent limits. A timed-out collection keeps its slot until it actually returns; excess scrapes are refused |
| FD count grows with active Peers | `process_open_fds`, `process_max_fds`, and `kpl_local_peer_wait_connections` on the same Agent/process lifetime | Each active Docker exit wait normally holds one socket. Compare the baseline after Peer cleanup; `FDSize` is allocated table capacity, not an open-FD count |
| Cleanup reports `acknowledge terminal Peer inventory` | Agent-to-Controller heartbeat reachability, current terminal acknowledgments and the matching Run reset records | This precondition runs before final Run-worker shutdown. The `Run experiment process has not exited` wrapper alone does not establish a stuck OS process. Unrelated cold-history backfill is independent of the current terminal acknowledgment |
| Final collection reports remaining Run logs | The pending-log count, Agent queue and Controller ingest/storage progress | Container exit does not establish final log delivery. The [Run data-state contract](https://github.com/k-p2p-lab/kpl-v3/wiki/api#submit-stop-and-observe-runs) defines the persistent pending obligation |

A ready-barrier message such as `7/10 ready, 0 failed` can include Node records marked ready whose owning Agent is offline. It can also include starting, stopping, stopped or unknown records. It is not evidence that all ten were successfully prepared. Timeout diagnostics identify bounded state counts, offline owners and representative unready Node IDs for that Run/generation/group. Check Agent heartbeat age and control-network reachability as well as Docker startup. Increasing a phase timeout cannot restore an unreachable Agent.

When an Agent appears unresponsive, establish whether SSH/ping to its Linux host also fails or only the Agent API is unavailable. Correlate the timestamp with host OOM/cgroup memory events, CPU/IO pressure, disk space/inodes, Docker response latency, and Agent health/status/metrics separately. A metrics failure can be a blocked collector without implying host failure. Inspect the current process's `/proc/<pid>/fd` count and `limits`; record permission errors or missing samples as unavailable, rather than zero. Split observations at Agent/Controller process restarts and use `process_start_time_seconds` to avoid interpreting a restart as natural resource recovery.

The pending-log flag is specific evidence, not a reinterpretation of every old incomplete result. Its successful drain clears the queue obligation while preserving the historical incomplete warning. Pending Runs retain their local payload; other sealed Runs remain eligible for archival so a stalled Agent does not prevent all local-space recovery. Keep accepted telemetry and generation/ownership history intact while investigating.

### Controller and supporting services

**Controller & Services** is a separate Dashboard tab showing the Controller, Prometheus, Grafana, and resource collectors. The Agent fleet remains in **Agent Status**. Both tabs wrap resource values and use labelled row cards on narrow screens, without internal table scrolling. Each table row identifies the service and Docker host, container running state, host CPU percentage, working-set memory, and measured/expected container count. The Controller uptime is also displayed. Both **Controller & Services** and **Agents & Peers** start their tables with a **Total** row. Service memory is summed; service CPU divides the summed measured CPU usage by the combined CPU capacity of the measured hosts, counting each host only once. Coverage indicates missing or partial measurements. Agent totals retain the combined, Agent-only, and Peer-only scopes and exclude disabled Agents; Peer counts and capacity include enabled, online Agents only. Running means Docker observed a running container; it does not assert application readiness. A stopped service, unavailable inventory, or stale collector report does not produce a zero CPU/memory measurement. Partial samples retain available containers, and reports become stale after 30 seconds.

The stack deploys one lightweight `resource-monitor` task on every eligible Linux Swarm node, independently of Agent placement labels and the UI's Agent enable/disable setting. Each collector uses the existing bounded Docker sampler: every ten seconds, at most four concurrent read-only Engine requests and an eight-second sampling deadline. New containers share one CPU-counter warmup. It selects only containers in its own stack with the **container label** `io.kpl.resource-monitor=true`, rechecks ownership, and excludes Agent and managed Peer containers to prevent double counting. Controller, Prometheus, Grafana, and the collector itself carry this label by default; the collector's own overhead is recorded separately as `monitor`. The configured control host also reports missing default services even if they never started. Other supporting services in the stack can opt in using the same container label. Service replicas on different hosts are distinct records; replicas on one host are summed using that host's CPU denominator.

The collector has local Docker socket access and cluster reporting credentials; the web Controller remains unprivileged and receives no Docker socket mount. A read-only socket mount does not restrict Docker API methods by itself: the collector implementation makes only GET requests. Collectors send bounded authenticated reports over the monitoring overlay. The Controller caches only the latest report per node; history remains in Prometheus, outside `runs`. The Dashboard fetches current service resources only while the Controller & Services tab is visible, without adding service history to SSE. Lost hosts expire from the live inventory after ten minutes; their Prometheus history is retained.

The Controller `/metrics` endpoint adds `kpl_service_cpu_usage_percent`, `kpl_service_cpu_usage_cores`, `kpl_service_cpu_capacity_cores`, `kpl_service_memory_working_set_bytes`, `kpl_service_memory_usage_bytes`, `kpl_service_resource_containers` (`kind=expected|measured`), `kpl_service_resource_sample_complete`, and `kpl_service_resource_sample_timestamp_seconds`. Labels are `service`, `node_id`, and `scope` (`controller`, `third_party`, or `monitor`). `kpl_service_running` records 1/0 for a fresh known running/absent inventory; unknown or stale inventory omits it. `kpl_service_resource_report_fresh` distinguishes successful fresh reports from failures or stale reports. Service gauges remain independent of disabled Agents and Grafana's Agent filter. The **Controller and supporting services** Grafana section shows CPU, both memory measures, coverage, running state, and inventory freshness.

**Start measurement / Stop measurement** now includes these services in the same saved interval as all three Agent/Peer scopes. Current, recent-history, interval, and summary CSVs retain their existing columns and append `entity_type`, `service`, `node_id`, and `node_name`. Agent rows use `entity_type=agent` (current totals use `agent_total`); service rows use `service` and leave Agent identity columns empty. History uses stable node IDs and leaves `node_name` empty. Group by entity type, service, node and scope; do not merge two services because both have `scope=third_party`, sum percentages across hosts, or add the three overlapping Agent scopes. Running and report freshness are history metrics with unit `boolean`; their mean is the fraction of available scrape samples with value 1, not an exact uptime percentage. Gaps remain missing.

Rebuild/publish the KPL image and redeploy the stack to install the new collector, service container labels, Controller gauges, and versioned Grafana config together. Existing intervals remain usable, but service history begins only after the upgraded Controller is scraped. The collector requires Swarm containers and the labels described above; standalone/custom deployments without it show unavailable service samples. Inspect it with `kpl swarm logs resource-monitor --tail 100`.

## Runtime health logs and incident collection

The Controller and Agent write a structured `runtime health` record to standard output immediately at startup and every 60 seconds, with no new configuration option. These snapshots sample the process's Go runtime and readable Linux process counters independently of the Dashboard, Prometheus scrapes, telemetry spool and application-state locks. They provide a second observation path when an HTTP collector is stalled. They share the service's existing logger and output sink, so blocked output, process failure or host failure can also interrupt these records. Unsupported or unreadable values are omitted and their field names appear in `unavailable`; a measured zero stays zero. Collection does not force GC, capture profiles, or dump environment variables and credentials; host cgroup/pressure diagnosis still requires separate host observations.

| Fields | Interpretation |
| --- | --- |
| `role`, `pid`, `sampledAt`, `observerStartedAt`, `observerUptimeSeconds` | Role and process identity, UTC sample time, and the diagnostic loop's start/uptime. Observer uptime is not process uptime |
| `version`, `sourceRevision`, `sourceModified`, `goVersion`, `binaryHash`, optional `buildTime` | Build identity; compare it across task and process changes |
| `goHeapObjectsBytes`, `goHeapLiveBytes`, `goHeapGoalBytes`, `goHeapObjects`, `goAllocBytesTotal`, `goMemoryTotalBytes`, `goHeapReleasedBytes` | Current Go heap/runtime accounting and cumulative allocation. Cumulative allocation is not retained memory; live heap refers to the most recent GC |
| `goGoroutines`, `goGCCycles`, `goGCCPUSeconds` | Goroutine count, completed GC cycles and cumulative GC CPU accounting |
| Optional `rssBytes`, `rssAnonBytes`, `rssFileBytes`, `rssShmemBytes`, `openFDs`, `maxOpenFDs`, `hardMaxOpenFDs` | Linux process resident memory, actual open FD count and soft/hard FD limits. These describe the process, not the whole host or all Peer containers |
| Optional `cpuUserTicks`, `cpuSystemTicks`, `clockTicksPerSecond`, `processStartedAt`, `processUptimeSeconds` | Linux CPU counters in ticks. Tick frequency and actual process start/uptime are included only when verified; do not assume a clock frequency or substitute observer uptime |

These records start after deploying an image that contains this logger. They do not fill historical gaps, and an older image without these records does not by itself indicate a process failure.

Run and calculation children write the same health records with `workerKind`, `runId` and `workerEpoch`. Distinguish their `pid` and role from the persistent Controller/Agent service when comparing FD, goroutine or heap baselines. Worker PID replacement is expected after each Run. Standard Go process metrics describe the persistent process; container resource samples include its children. A reaped child is insufficient if a parent-side IPC callback is still active: the cleanup barrier remains until that callback and its buffers finish. Durable results, ownership and compact history are retained; compare temporary execution resources rather than expecting identical RSS or cgroup cache readings. See [reset boundaries](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime).

The Controller's `experiment runtime reset verified` record includes a nonblocking shared-parent sample: `parentNodes`, `parentNodeReports`, `parentNodeVersions`, `parentReservations`, `parentUncertainCreates` and `agentsInAdmissionCooldown`. These fields accompany `parentStateAvailable: true`; when the lock is busy, that flag is false and the counts are omitted. Compare this sample with process health across successive Runs: zero Run-local resources alone does not establish that the shared service has returned to its earlier workload. Historical Node records reside in `node-history.db` and remain separate from these live map sizes.

`Run worker create authorization rejected` records `runId`, `executionId`, `nodeId`, `agentId`, `reason`, request/current generations and reservation ownership, plus `canceled`, `deferred` and `uncertainAdmission`. These distinguish a pre-dispatch availability change, an identity/fence violation and an unconfirmed dispatch. Older `create outside the active Run reservation` errors combined these conditions and cannot establish which branch failed.

An empty queue ahead does not mean a queued experiment can start immediately: analysis worker exit, recovered Peer cleanup and final telemetry can still hold admission. The experiment details show the queue's actual preparation phase, including `Checking analysis worker cleanup`, `Waiting for analysis worker cleanup` and `Recovering previous Run cleanup`, while keeping the experiment queued and its start clock unset. Between repetitions, the next queued Run shows `Waiting for previous Peer cleanup` when that cleanup is pending. These cleanup progress updates use live state without waiting for result metadata writes; they do not release the cleanup barrier or start the Run clock. `Waiting to start` is the fallback when no specific preparation phase is available.

Cleanup cancellation and deadlines also apply while waiting for scheduler or metadata locks, including after an Agent's final-delivery ACK. An admitted metadata transaction finishes its actual write; cancellation cannot interrupt an already blocked filesystem syscall. If the cleanup metadata write fails, the Controller retains its pending cleanup obligation and does not admit the next Run on that failed write.

`work preparation started`, `work preparation advanced` and `work preparation finished` include `work`, `kind`, `batch`, `run` and `stage`; progress and completion records include cumulative `elapsed`, and completion adds `outcome` and `error`. A previous-Run cleanup taking at least one second also emits `previous Run cleanup finished` with its last `stage`, Run identity, total `elapsed` and outcome. These records locate a slow preparation boundary; the final stage is not a breakdown of time spent in every earlier substage. Cleanup evidence and final-delivery requirements remain unchanged.


Collect the following from the Swarm manager soon after a failure, before restarting services when possible. Run the commands from the source checkout containing `bin/kpl`; they read deployment state and logs.

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ' > collected_at_utc.txt
bin/kpl version > version.txt 2>&1
bin/kpl swarm status > swarm_status.txt 2>&1
bin/kpl swarm logs controller --tail 3000 > controller.log 2>&1
bin/kpl swarm logs agent --tail 3000 > agent.log 2>&1
bin/kpl swarm logs resource-monitor --tail 3000 > resource_monitor.log 2>&1
bin/kpl swarm access
```

The log command includes Docker timestamps and task identities; keep these prefixes so records from different hosts and process lifetimes remain distinguishable. `--tail` defaults to 100 and accepts a positive integer or `all`; bounded collection is preferable for the initial report. The command reads existing logs once and does not follow future output. `--context` applies only to the separate `access` and `auth` file-log commands, not service logs. The URLs from `swarm access` are configured addresses, not connectivity checks.

Use **Agent Status → Resource history → Export → History CSV** and **Summary CSV** for a window covering the incident. Authenticated browser downloads are also available at `/api/v1/agents/resources/history?range=1h&format=csv` and the same URL with `&kind=summary`; `range` accepts 1 minute through 24 hours. These exports contain the existing CPU, memory, container and service resource history. They do not include process FD counts, goroutines or telemetry backlog. Preserve those time series separately from Prometheus, including `process_start_time_seconds`, `process_cpu_seconds_total`, `process_open_fds`, `process_max_fds`, `process_resident_memory_bytes`, `go_memstats_heap_alloc_bytes`, `go_goroutines`, `kpl_local_telemetry_queue_events`, `kpl_local_telemetry_backlog_bytes` and `kpl_local_cleanup_pending`, along with target scrape status. A current `/metrics` response is one sample, not the missing history. Do not replace failed downloads or scrape gaps with zeroes.

For a host that stopped responding, also collect its kernel and Docker daemon journal around the incident. On that host, the following reads the preceding 30 minutes; adjust the window to include the failure and any restart.

```bash
sudo journalctl -k --since '-30min' --no-pager > kernel.log 2>&1
sudo journalctl -u docker.service --since '-30min' --no-pager > docker_daemon.log 2>&1
```

Kernel journal collection defaults to the current boot. If the host rebooted after the failure, use `journalctl --list-boots` to select the incident's boot and repeat the kernel command with `-b -1` (or the matching boot ID) and an appropriate time window. An unavailable previous-boot journal is missing evidence, not evidence that no OOM or kernel failure occurred.

Include the incident time and timezone, affected Agent/host and Run IDs, exact HTTP error, and process/host restart times with the files above. A host that is still unreachable cannot supply current process counters; keep its last observations and the missing interval. Share the relevant time window rather than configuration files, Docker environment dumps, credential files, raw experiment payloads or the whole Agent spool.

Runtime health records use the service's Docker logging driver and its retention policy; they are not copied to the result archive or a dedicated KPL log file. Swarm service log retention is separate from the rotating [web access logs](#web-access-and-authentication-logs). The stack's Prometheus history resides in `prometheus-data` and is retained for 15 days or 5 GB, whichever is reached first; see [retention and operation](#retention-and-operation). Neither a restart nor collecting this bundle restores observations that were never recorded or already rotated out.

## Web access and authentication logs

The Controller automatically writes one JSON object per line under `<data-dir>/logs`. Local runs use `data/logs`; Swarm uses `/var/lib/kpl/data/logs` in the persistent `controller-data` volume.

| File | Records |
|---|---|
| `access.jsonl` | Dashboard/static-file/API requests, redirects, failures, and SSE connection open/close |
| `auth.jsonl` | Successful and failed logins, logout attempts, missing/expired-session access and same-origin rejections |

Each record includes UTC `timestamp`, `event`, a server-generated `requestId`, `remoteIp`, HTTP `method` and `path`, response `status`, body `bytes`, `durationMs`, `userAgent`, `authentication` (`anonymous`, `session`, or `internal`), and `user` when known. Authentication records include `outcome` and a reason such as `invalid_credentials`, `rate_limited`, `invalid_request`, `origin_denied`, or `login_required`. A failed login records the submitted username when the JSON request is valid. Access and authentication entries share the request ID. SSE writes `sse_open` immediately when the response starts and `sse_close` when it ends.

Passwords, session cookies, Authorization headers, request/response bodies, Referer and URL query strings are excluded. Untrusted text is length-limited and JSON-escaped. `remoteIp` comes from the actual connection, without trusting client-supplied `Forwarded` or `X-Forwarded-For`; behind a reverse proxy this is the proxy's address. Successful authenticated Agent/Peer traffic and successful health/metrics/Prometheus-target checks are omitted to avoid per-event disk logging during experiments. Their errors and unauthorized attempts are still logged.

Each file rotates before exceeding **10 MiB**, retaining the current file plus **five backups** (`.1` newest through `.5` oldest), up to approximately **120 MiB combined**. Startup appends to existing logs. The directory uses mode `0700` and files `0600`. Startup rejects an unusable log path; a later write error is reported in the Controller's ordinary service log without breaking HTTP requests, and subsequent writes retry. Records are appended without an in-memory queue; they are not individually fsynced. Include `logs` in Controller-volume backups when retaining access history. These files are not served by the Dashboard or included in experiment ZIPs.

For a local Controller, follow both files with:

```sh
tail -F data/logs/access.jsonl data/logs/auth.jsonl
```

For Swarm, use the manager helper to print the latest 100 lines as raw JSONL:

```sh
kpl swarm logs access
kpl swarm logs auth
kpl swarm logs access --tail 500
kpl swarm logs auth --tail all > auth.jsonl
```

`--tail` accepts a positive integer or `all`. These commands read the current file only; rotated `.1` through `.5` backups remain in the Controller volume. Output is a snapshot and can be piped to tools such as `jq`. Existing `logs controller`, `logs agent`, `logs prometheus`, and `logs grafana` continue to read timestamped service logs and also accept `--tail`.

The helper finds the running Controller task through the current manager Docker context, then reads its file with `docker exec`. By default the selected Docker daemon must host that task. If the Controller runs on another node (including a worker), create a Docker context for that node and pass it **only for file reads**:

```sh
# Replace user and control-node with your SSH login and Controller host.
docker context create kpl-control --docker "host=ssh://user@control-node"
kpl swarm logs access --context kpl-control
kpl swarm logs auth --context kpl-control --tail 500
```

Keep the caller's Docker context connected to a manager; `--context` on these two commands selects the daemon for the node check and file read, while task discovery stays on the manager. The helper verifies that the selected daemon is the task's actual node. It requires a running Controller with web logging enabled and reports missing files, unavailable tasks or a wrong node as errors. It does not start containers or change the stack. For continuous following or rotated backups, access the files directly on the Controller node.

## Dashboard stream traffic

A visible Dashboard uses `/api/v1/stream?view=dashboard&topology=0` while **Overview** is Off (the page-load default), and `topology=1` while On: an initial `snapshot`, then `snapshot_delta` updates or idle `heartbeat` events. Off avoids detailed graph construction and transmission while keeping population and experiment metrics live. Hidden pages disconnect and synchronize on return. The cumulative bytes of a long-lived stream are not a static page size. See [Dashboard SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api#dashboard-sse) for payloads, liveness timeouts, retry behavior, and legacy clients.

For excessive traffic or prolonged **Reconnecting**:

1. After an image update, reload the page and check that the browser Network panel uses the dashboard view above.
2. Compare `sse_close.bytes` with `durationMs` in the access log; inspect `sse_open`/`sse_close` and `/api/v1/auth/session` response status and duration together.
3. Check Controller/service load and reachability. A login error differs from a slow session probe; a browser disconnect does not establish an experiment failure. Consult saved run state before choosing [recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments).

The earlier trace-heavy fixture and churn benchmarks are retained in [performance evidence](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance), with their validation limits.

## Retention and operation

Prometheus time series are stored in the `prometheus-data` named volume, and Grafana settings in `grafana-data`. Both survive ordinary container recreation. Prometheus retention is set to 15 days or 5 GB, whichever limit is reached first. The 5 GB setting is not a hard ceiling on disk usage: WAL, head data, and compaction require additional space. See the [Prometheus storage documentation](https://prometheus.io/docs/prometheus/latest/storage/).

Swarm configs are immutable: Prometheus and dashboard configuration changes use versioned config references and require a stack redeployment. The provisioned originals are managed as files. To save a separate dashboard, sign in as an administrator and work with a copy. See the [Grafana provisioning documentation](https://grafana.com/docs/grafana/latest/administration/provisioning/).

```bash
# Check scrape target status.
curl http://control-node:9090/api/v1/targets

# Check service status and logs from the manager.
kpl swarm status
kpl swarm logs prometheus
kpl swarm logs grafana
```

The Controller target also uses a browser-reachable address: `GET /api/v1/prometheus/controller-targets` returns the control node's Swarm address and published `KPL_HTTP_PORT`. The deployment helper derives `KPL_CONTROLLER_METRICS_URL` and `KPL_PROMETHEUS_EXTERNAL_URL` on each deployment, including custom ports and IPv6. Prometheus uses the latter as [`--web.external-url`](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/) for its own links. Internal DNS remains in discovery requests and the Grafana datasource. Prometheus containers must be able to reach the control node's published HTTP port. An unset Controller metrics URL returns an empty target list.

The Swarm stack discovers registered targets from `GET /api/v1/prometheus/agent-targets`. Use `kpl swarm access` to inspect the advertised URLs, ensure the configured port is free on every selected Agent node, and permit TCP traffic from the control node. If operators open an Agent metrics link directly, permit their browser's trusted management network as well; block untrusted sources. `up{job="kpl-agent"}` distinguishes successful scrapes from registered targets that are unreachable through a firewall or an incorrect Swarm `NodeAddr`.

Image versions are pinned to Prometheus `v3.13.2` and Grafana `13.2.1`. When upgrading, consult the official [Prometheus downloads](https://prometheus.io/download/) and [Grafana Docker installation guide](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/), then revalidate the configuration and dashboards.


## Execution validation

Validate a new run on Linux and retain its ZIP, code revision or image digest, and Prometheus time range. The repository does not include the original ZIPs behind earlier monitoring run examples, so those historical counts are not an auditable baseline for the current session-window implementation.

For [`examples/monitoring.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/monitoring.yaml), check:

| Check | Source-based expectation |
|---|---|
| Successful publications | 60 envelope + 6 raw = 66 if every scheduled publish succeeds and its telemetry is collected |
| Worker network configuration | Three workers configured with 50 ms delay, 5 ms jitter, and 1% loss |
| Delivery denominator | Reconstructed from same-run/topic session evidence for each publication's window; not the overall `deliver` count |
| Latency samples | Only stable, on-time remote envelope pairs; raw and publisher-local receipts are excluded |
| Observation quality | Retain pending, unknown, incomplete, and reported telemetry-drop values; zero reported drops alone does not prove a complete log |
| Cleanup | The final `stop-all` requests Peer removal; verify Agent status and remaining Peer containers on each Linux host |

Compare `metrics.json` with its exact `events.jsonl` prefix and `export.json.exportedAt`. Counter comparisons also require the same Controller lifetime and collection boundary. Heartbeats initialize zero baselines for `add_peer` and `remove_peer`, but an event before the first scrape can still be absent from an `increase` estimate. Delivery, duplicate, mesh-event, and latency totals depend on execution and observation; they are not fixed acceptance counts.

The metric implementation and regression cases are linked from [experiment metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#implementation-and-related-guides). Use the [development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development) for Linux validation commands.

## Built-in Dashboard visualization

This section moved to [dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard).

### Find saved results

See [saved-result browsing](https://github.com/k-p2p-lab/kpl-v3/wiki/results#find-saved-results).

### Show and hide panels

See [Dashboard panels](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard#show-and-hide-panels).

## Download experiment results

This section moved to [results](https://github.com/k-p2p-lab/kpl-v3/wiki/results#download-experiment-results).

## Analysis and image retention

This section moved to [results](https://github.com/k-p2p-lab/kpl-v3/wiki/results#analysis-and-image-retention).

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko).
