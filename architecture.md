# K-P2PLab v3 Implementation Architecture

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

This document maps the project-wide concepts in [Concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) to the current v3 implementation. It describes the executable components, Docker placement, communication paths, and isolation guarantees implemented in the `kpl-v3` source repository. Project goals, version-independent design principles, research context, and publications occupy separate pages in this wiki.

## Architecture overview

![K-P2PLab v3 architecture overview](https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/architecture-v3.png)

The areas summarize control, observation, and Peer execution responsibilities. The Control/P2P network labels describe this overview; use [Docker networks and exposed endpoints](#docker-networks-and-exposed-endpoints) for the actual overlay attachments and traffic paths. The original PNG is stored in this wiki.

## Component and communication diagram

```mermaid
flowchart TB
    operator["Operator browser or REST client"]
    subgraph controllerContainer["Controller container"]
        dashboard["Embedded Dashboard assets"]
        controller["Persistent Controller API, FIFO and journal"]
        runWorker["Per-Run scheduler and measurement process"]
        analysisWorker["Analysis, internal metric correction and export processes"]
        controller -->|"private IPC"| runWorker
        controller -->|"Exclusive admission and private IPC"| analysisWorker
    end
    subgraph agentHost["Each Agent host: node-local Docker Engine"]
        agent["Persistent Agent service and Docker broker"]
        agentWorker["Per-Run Peer control process"]
        agent -->|"private IPC"| agentWorker
        docker["Docker socket"]
        peer["Standalone Peer containers: libp2p and optional tc"]
    end
    subgraph networkHost["Control manager: network components"]
        manager["Network manager service"]
        managerDocker["Manager Docker socket"]
        gateway["Standalone HTTP gateway"]
    end
    remote["Peer containers on other Agent hosts"]
    prometheus["Prometheus container"]
    grafana["Grafana container"]
    records[("Controller data: scenarios and run records")]
    series[("Prometheus time-series volume")]
    operator -->|"load UI"| dashboard
    operator -->|"REST requests and SSE subscription"| controller
    controller -->|"create, stop, publish"| agent
    agent -->|"register, heartbeat, event batches"| controller
    agent -->|"create and remove containers"| docker
    docker -->|"start and stop"| peer
    controller -->|"prepare network"| manager
    manager -->|"replace empty Peer overlay and gateway"| managerDocker
    agent -->|"Peer commands"| gateway
    gateway -->|"control HTTP"| peer
    peer -->|"status, telemetry, discovery, clock"| gateway
    gateway -->|"status and telemetry"| agent
    gateway -->|"bootstrap, discovery, clock"| controller
    peer <-->|"direct libp2p TCP"| remote
    controller -->|"persist"| records
    prometheus -->|"scrape metrics and discover Agent targets"| controller
    prometheus -->|"scrape metrics"| agent
    prometheus -->|"retain samples"| series
    grafana -->|"query"| prometheus
    operator -->|"view monitoring"| grafana
```

Arrows show request or operation direction, with responses omitted; the libp2p link is bidirectional. Boxes show executable placement and storage, not separate Docker networks. The network table below defines actual attachments. A single-node Swarm runs all components on one host; selecting multiple Agent nodes distributes Peers across hosts.

## Components

| Component | v3 deployment | Responsibility |
|---|---|---|
| **Dashboard** | Static web application embedded in and served by the Controller | Starts and stops runs, manages saved scenarios and results, displays live Agent/Peer/topology/event/summary data, and provides per-result graph images with PNG downloads. |
| **Controller** | One container with a persistent service and short-lived child processes; pinned to the control node | The service owns the API, FIFO, reservations, ownership, durable journal and result publication. A fresh process schedules and measures each Run; separate short-lived processes calculate analyses, late corrections and export metrics. |
| **Agent** | One global-service task per selected Swarm node, with a persistent service and per-Run child | The service owns stable identity, heartbeat, capacity, Docker operations and durable telemetry. Its child owns that Run's Peer control, topology, scores and temporary execution state. |
| **Peer** | One standalone Docker container per experimental Peer | Runs the actual libp2p application, including Kademlia and GossipSub; joins topics, publishes and receives messages, reports protocol/delivery events and cumulative libp2p stream bytes, and applies its own Linux traffic-control rules when configured. |
| **Network manager / gateway** | Manager service and standalone gateway on the control manager | Replaces the empty Peer overlay before each Run; bridges allowed Peer HTTP requests to stable control services. |
| **Prometheus** | One container on the configured Swarm control node | Scrapes Controller metrics and the metrics endpoints advertised by eligible Agents, then retains time series independently of saved experiment result archives. |
| **Grafana** | One container on the configured Swarm control node | Queries Prometheus through the provisioned data source and presents the bundled experiment-analysis dashboard. |

The Controller, Agent, and Peer modes are subcommands of the same `kpl` image. Swarm Agents resolve the exact local image ID of their running task and use it to create Peers, preventing a mutable tag from mixing binaries within one deployment.

## Control and experiment flow

1. An operator submits a scenario through the Dashboard or REST API. The Controller creates the run, resolves distributions, schedules actions, and assigns new Peers to Agents with available capacity.
2. The Controller calls the selected Agent's private HTTP API. The Agent creates one Peer container on its local Docker daemon, copies in that Peer's generated configuration, starts it, and reports lifecycle state to the Controller.
3. The Peer asks the Controller for bootstrap peers and clock samples. The Peer requests topic candidates from the Controller only with the Controller discovery provider enabled. Its Kademlia and GossipSub traffic then travels directly between Peer container addresses. A scheduled publish follows `Controller -> Agent -> target Peer` before the Peer sends the P2P message.
4. Each Peer sends status and batched telemetry to its Agent. The Agent retains each source's session and sequence identity, retries failed batches in order, and sends periodic heartbeats to the Controller; events from different Peers can interleave. The Controller builds the live topology, run metrics, event stream, and persisted result files from these reports.
5. Prometheus scrapes the Controller and discovers online registered Agents with valid advertised metrics URLs. Grafana queries Prometheus, while the embedded Dashboard reads the Controller API and live stream. Saved ZIP results come from Controller persistence and do not contain the Prometheus time-series database.

Before phase execution, the network manager replaces the cleaned Peer overlay and Agents confirm activation. HTTP operations between Peers and control services pass through the network gateway. Experimental P2P messages remain direct between Peers. See [automatic network initialization](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#automatic-network-initialization).

## Docker networks and exposed endpoints

The supplied v3 stack uses three application networks. They are separate Docker networks, but they should not be interpreted as a complete physical separation of all control and data traffic.

| Network or endpoint plane | Attached components | Traffic and exposure |
|---|---|---|
| **Peer network (`peers`)** | Every Peer and the standalone network gateway | External attachable Swarm overlay (`KPL_PEER_NETWORK`), recreated before each Run. Direct libp2p TCP traffic uses container port 20000. Peer HTTP control, telemetry, bootstrap and clock requests cross to control services through the gateway. Peer ports are not published on the host. |
| **Control network (`control`)** | Controller, Agents, network-manager and network gateway | Stack-scoped attachable overlay, retained while the Peer overlay is replaced. Controller-to-Agent operations and preparation requests use this network. The gateway relays only the allowed Peer HTTP operations between the two overlays. |
| **Monitoring network (`monitoring`)** | Controller, Agents, resource monitors, Prometheus, and Grafana; no Peers | A stack-scoped Swarm overlay. Prometheus uses the Controller service DNS here for HTTP service discovery, then scrapes the returned published control-node and Agent-node metrics addresses. Scrapes therefore also require access to those host ports. Grafana reaches Prometheus through this overlay. |
| **Operator endpoints** | Browser or API client to the control host | Controller/Dashboard 8080, Prometheus 9090, and Grafana 3000 are the intended operator endpoints. Swarm publishes them in host mode on the configured control node. Agent metrics use host port 9091 by default in Swarm; the Agent control API remains private. |

Docker Swarm's own manager and node control plane is infrastructure used to deploy the services. v3 does not create each experimental Peer as a Swarm service: the Agent creates a standalone container on its own node. Consequently, Swarm does not migrate or automatically reschedule an active Peer to another host.

## Per-Peer isolation and network dynamics

Every Peer has its own container and Linux network namespace. Agents require an active Swarm node and create Peers only on an explicitly configured, attachable Swarm overlay. Host networking, bridge networks, and non-attachable overlays are rejected. Peer containers receive no Docker socket, host bind mounts, or published host ports. They drop all Linux capabilities, enable `no-new-privileges`, and receive only `NET_ADMIN` when that Peer has network conditions to install. They are not privileged containers.

The Peer applies `tc` rules inside its own namespace before opening P2P connections. Supported outbound conditions include delay, jitter, loss, duplication, corruption, reordering, netem rate limiting, and optional TBF shaping. With the default `scope: p2p`, filters target TCP port 20000 so the Peer HTTP control and telemetry path bypasses impairment. With `scope: all`, impairment applies to the full non-loopback interface and can therefore delay or drop control and telemetry as part of the experiment.

This boundary prevents one Peer's traffic-control rules from changing another Peer or the host interface. It is process and network isolation, not dedicated hardware or a multi-tenant security boundary: Peers on the same server still share the host kernel, CPU, memory, storage, Docker daemon, and underlay path. The supplied configuration does not assign dedicated CPU or memory limits per Peer. Agents, network-manager and resource monitors are trusted management components because Docker socket access grants broad node control. The Controller, Peers and network gateway have no Docker socket.

## Swarm placement

A single-node Swarm uses the same stack and overlay as a deployment across multiple hosts. Select the manager as an Agent node with `deploy --all` and set `KPL_MIN_AGENTS=1` for that setup.

`stack.swarm.yaml` places one Controller, network-manager, Prometheus, and Grafana replica on the control manager identified by `KPL_CONTROL_NODE_ID`. The Agent is a global service constrained to the nodes selected by `kpl swarm`. Each Agent controls only its node-local Docker daemon, and the Controller distributes new Peers across registered Agents according to available admission capacity. Existing Peers are not rebalanced when an Agent is added. Removing an Agent node stops that Agent's Peers, so node removal must follow the cleanup procedure in the [Swarm deployment guide](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment).

The experimental overlay provides cross-host Peer addressing, while actual delay and loss also include the servers' physical network and the Swarm VXLAN path. Host clock synchronization and underlay capacity remain deployment responsibilities.

## Observation and persistence boundaries

The Dashboard renders recent state and events from the Controller. The Controller stores each run's `scenario.yaml`, `experiment.json`, and complete accepted `events.jsonl` under its data volume. At download time it fixes a snapshot boundary and derives `metrics.json` and `export.json` for the ZIP from that persisted prefix. Prometheus keeps scrape-based time series in a separate volume, and Grafana keeps its own settings and dashboard state. Prometheus scrapes no per-Peer exporter and its current Agent collector does not provide per-Peer CPU or memory usage. A result ZIP is the portable experiment record; it is not a backup of Prometheus or Grafana.

Metrics and topology are observations of received reports. A stale or unreachable Agent, telemetry queue loss, `scope: all` impairment, scrape timing, or forced shutdown can reduce what the control plane observes even while some P2P traffic occurred. Use [experiment metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) for metric definitions, [monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) and [saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) for collection limits, and [topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) for graph semantics.

The Controller periodically saves group topology and score summaries in `observations.jsonl` during each run. It also saves nodes and transport/Kademlia/GossipSub edges available from fresh Peer reports for background graph analysis. Individual observer-to-peer scores are not retained. Bandwidth samples are stored as events and reconstructed independently of delivery-window eligibility; see [bandwidth measurement](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth). The embedded Dashboard uses the [saved-result visualization](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) to visualize distributions and timelines and compare runs from saved events and observations, independently of Prometheus retention.

The Controller background worker computes from a fixed boundary of saved event/observation files and retains job state, completed analysis and compact comparison data in the same data directory. Restart preserves completed analysis but does not automatically resume experiment execution or unfinished calculations. The browser renders PNG/CSV and comparison charts from completed JSON; closing it leaves admitted server work running. See the [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis), [retained files](https://github.com/k-p2p-lab/kpl-v3/wiki/results#analysis-and-image-retention), and [visualization workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) for their respective contracts.

Enabled, current Agents advertising analysis support provide result calculation slots automatically. Consecutive individual and batch analyses run in parallel when they reach the front of the shared FIFO, with one calculation per physical Agent host and one local Controller slot. The Controller owns the captured source boundary, streams the files to each short-lived analysis process and publishes verified artifacts. An experiment or host operation waits for the active analysis group and its cleanup to finish. Run execution, final telemetry and automatic metrics remain in the experiment lifecycle. See [Agent analysis](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#agent-analysis).

Each local or Agent calculation child receives the common `KPL_ANALYSIS_CPUS` execution-lane maximum and `KPL_ANALYSIS_MEMORY_MIB` Go GC soft memory target. CPU defaults to four and is clamped to capacity available to that child; the memory target defaults to 4096 MiB and is not a container RSS limit. Event/observation JSON decoding and graph calculations scale with the effective execution lanes. Small inputs and single-lane processes use the serial path. Log scanners read blocks up to 1 MiB to reduce private source-read and progress RPC calls; small files retain smaller buffers. Source reads and progress callbacks remain serial; decoded rows enter the accumulator in their original file order. At a row boundary, cancellation takes precedence over a following decoding error as in the serial scanner; a final storage-read failure remains visible. A scan canceled before source admission starts no source read. Independent message research projections run in bounded batches and merge in the original sorted message order; receiver-group reductions also retain their original message order. Topic/node membership intervals use indexed half-open lifetime queries, and graph retirement uses node/topic and incident-edge indexes. Ordered event reduction, final merges and serialization still contain sequential work, so a larger CPU allocation does not imply proportional CPU usage in every phase. This preserves duplicate handling, cumulative bandwidth deltas, score timelines and line-numbered errors while allowing independent calculations to use multiple CPUs. Pending batches have byte and row limits; these limits do not cap the full decoded analysis or graph memory. Cancellation and failures wait for every calculation worker to stop before releasing its inputs. The scientific analysis definition, shared queue and source-transfer limits remain unchanged.

Batch analysis keeps Controller-local derived Run projections in `analysis-run-cache/<run-id>/`, independently of NAS source storage. An atomic index selects one of two payload slots after the checksummed payload is synchronized. Previously completed batch artifacts can seed entries; subsequent membership expansion reuses exact-revision, compatible, settled contributions and scans only new or invalidated original inputs. The worker receives a bounded cache-file descriptor rather than the cached projection in its bootstrap, so cached Runs do not require original NAS reads or raw-log transfer. It preserves each reused Run's analysis boundary and research overview while the Controller revalidates source/membership identity and rebuilds reliability and aggregate statistics.

Explicit refresh bypasses per-Run cache reuse. Definition/version changes, unsettled publication windows, source revision changes, corruption or the 64-MiB entry limit take the source-analysis path; the existing whole-batch sampled-hash reuse contract remains separate. Cache entries do not replace or rewrite original measurements, are removed with Run deletion and can be reconstructed if absent. Individual full-analysis outputs are not automatically converted into entries. Cached input descriptors use remote transport protocol 2; deploy matching Controller and Agent images before analysis. The computation version is documented in the [analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis).

Controller-local and Agent calculations both use a bounded sequential source read-ahead queue. For local calculations, the Controller supervisor fetches upcoming blocks from the captured local disk or NAS input; for remote calculations, the Agent supervisor fetches them through the Controller. It receives the next blocks while decoding the current block and waits when the queue is full. `KPL_ANALYSIS_PREFETCH_MIB` sets the source queue per analysis job, with a default of 64 MiB and a range of 1–1024, including the retained current block and an in-flight block. Decoded objects, accumulators and graphs use additional memory. Prefetch starts after admission from the shared queue and does not require copying all source files before calculation. Source-block reads share two Controller storage slots, held only during each block's storage read and released before queue-capacity or transfer-pacing waits. The default 32 MiB/s source and artifact transfer limit applies per remote job; it does not throttle Controller-local storage reads. Agents access NAS results through the Controller, so parallel workers still share the NAS and Controller network capacity. Cancellation or failure stops read-ahead, and all readers finish before source handles, pins and the analysis slot are released. An already-running storage read must finish before those resources can be reclaimed.

A design option is to retain parallel calculation while adding a global transfer budget and fair scheduling between chunks. Giving one job exclusive transfer access can also serialize its input-dependent calculation and leave other workers waiting. Comparative throughput has not been measured, so a performance gain is not guaranteed; evaluate total completion time and NAS, Controller network and CPU usage before changing transfer concurrency.

## Supported deployment boundary

The production target is rootful Docker Engine on Linux. Per-Peer network conditions depend on Linux network namespaces, `tc`, `NET_ADMIN`, and the required qdisc modules. Host preparation, placement, overlay requirements, Agent metrics reachability, storage, and cleanup are covered by the [Swarm deployment guide](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment).

<a id="proposed-per-run-process-lifetime"></a>

## Per-Run process lifetime

The reset unit is one Run, including each iteration of a batch. Every new Run removes its Peers, finishes acknowledged final telemetry delivery, and reaps its worker processes before the next Run starts. This also applies to a naturally completed single Run. Historical `retained` results remain readable and recoverable.

```mermaid
flowchart TB
    subgraph control["Controller container"]
        main["Persistent service: API, sessions, queue, journal, archive"]
        run["Fresh OS process per Run: scheduler and measurement state"]
        analysis["Fresh OS process for analysis or Run metric correction"]
        main -->|"private IPC and committed source offsets"| run
        main -->|"exclusive admission"| analysis
        run -->|"bounded progress and summary snapshots"| main
    end
    subgraph host["Each participating Agent container"]
        agent["Persistent service: identity, heartbeat, spool, fences, Docker broker"]
        worker["Fresh OS process per Run: Peer control and temporary state"]
        agent -->|"private IPC"| worker
        worker -->|"validated operation requests"| agent
    end
    main -->|"Run ownership, control and final drain"| agent
    agent -->|"durable event delivery"| main
    agent -->|"confirmed create and removal"| peers["Standalone Peer containers"]
```

Each child executes its parent's currently running `bin/kpl` build through a private runtime role. Inherited pipes carry a versioned, build-checked protocol with a fresh worker epoch. This is separate from Controller–Agent HTTP capability negotiation: participating Agents advertise `runProcesses: true`, and new experiments reject unsupported Agents. No additional binary, public worker endpoint or local execution backend is introduced. Each process has its own Go heap and process-owned file descriptors.

| Persistent owner | State discarded with a Run worker |
| --- | --- |
| Controller authentication, Dashboard/SSE, Agent registry, FIFO/batch admission, result ownership, generation fences and cleanup obligations | Scenario execution, phase/jobs, RNG state, timers, full receipt/session/duplicate indexes and live measurement reconstruction |
| Controller local journal and durable acknowledgements, source revisions, archive, atomic result publication and small cached summaries | Run-specific calculation buffers and large observation/topology snapshots; queued analysis uses its own short-lived worker |
| Agent ID and `StartedAt`, registration/heartbeat, capacity settings, durable create intents/receipts, container ownership and confirmed capacity release | Run-specific Peer control, topology/score snapshots, timers, contexts and transports |
| Agent telemetry spool, in-flight/termination evidence, Controller acknowledgements, history/fences, authentication and host reboot state | Temporary execution state identified by a separate worker instance/epoch |

Production telemetry ingress persists and deduplicates the journal without building scientific receipt indexes in the main service. The Run process reads committed source blocks and returns small summaries; full analysis and graph arrays remain in calculation processes and stream into pinned staging files. The Agent main service keeps compact ownership receipts while its child holds large Peer snapshots. Docker mutations remain brokered by the persistent owner so an interrupted create retains its intent and reservation until its actual outcome is known. The Agent data-directory lock and Agent-wide startup reconciliation remain service-scoped.

Peer creation records whether the daemon request may have started and saves its acknowledged container ID before configuration copy or startup. A disconnected CLI or expired admission deadline can leave the daemon operation running; an absent attempt name alone cannot establish cleanup. Recovery observes the exact attempt name and ownership labels, durably saves its full container ID, and confirms removal of that ID before releasing capacity. It resolves creation intents before bulk startup cleanup so the latter cannot erase that evidence. An outcome that remains unobservable retains its cleanup obligation and reports the exact unresolved attempt; prepared but unsent requests can be finalized without a container lookup.

Confirmed terminal Peer reports from inactive historical Runs are stored atomically in the Controller's local `node-history.db`, including legacy Runs without a runtime retirement marker. Their original fields and aggregated monitoring labels remain available without retaining every historical Node in control-plane maps. Current Runs and unconfirmed removal stay in the live inventory. Explicit REST inventories merge bounded historical pages with the current inventory; disk transactions are released before HTTP output. Individual terminal records do not establish that a whole Run was drained or reaped. A delayed live report cannot revive an ID already recorded as terminal. Heartbeats recheck the retirement revision after disk I/O and before changing live state, so a report prepared before retirement cannot repopulate a completed Run. Late live reports from retired Runs do not create Node records; fresh Agent physical occupancy and existing unconfirmed cleanup obligations remain visible.

Create authorization pins the reserved Agent instance and exact request through a broker-owned lease. An Agent becoming unavailable before the first HTTP dispatch produces a safe admission deferral. After a possible dispatch, transport or private-IPC failures preserve uncertain admission and its capacity obligation. A heartbeat may consume the reservation while the original acknowledgment is still in transit; recovery requires the same dispatched lease, request, Agent instance, generation and observed Peer identity. It never authorizes a previously unreserved create. After verified Run reset, only that Run's admission retry hints on the same Agent instances are released; generation fences, unknown creates and other Runs' hints remain intact. A still-busy Agent can refuse the next Run's first request through the normal pre-admission response.

Throughout finalization, the parent keeps telemetry ingress available and fsyncs each accepted batch before acknowledging it. The normal transition is: stop producers/jobs → fence further creation → confirm every Run container is removed → confirm final Agent drain → fix the committed journal boundary → finish calculations through that boundary and atomically publish the summary → stop and `Wait` for all Run workers → start the next Run. Queue submissions remain available during this transition. Child exit alone proves neither container removal nor log delivery. A crash of an active experiment or Agent Run worker fails that Run; the parent preserves cleanup and delivery obligations, rejects old-epoch commands, and blocks subsequent execution until reconciliation succeeds. It must not transparently rerun timed experimental work after a crash. An analysis/correction worker crash fails that calculation while preserving the original Run state and previous completed artifacts. The persistent parent supervises the same absolute finalization deadline after normal execution. Final calculation and process shutdown use its remaining budget rather than extending it whenever progress arrives; a calculation timeout is distinct from an explicit undelivered-event report.

When recovery includes several previous Runs, the Controller fences all of them before requesting individual Agent resets. It attempts each successfully fenced Run's drain even if another Run's reset is pending, because a later Run can still own shared Agent state or its network binding. Errors are combined; any failed proof keeps the next execution blocked and prevents runtime retirement. A successful strict drain still clears that Run's delivery debt. Pending Agent resets retry terminal-inventory acknowledgments at 100ms intervals rather than continuously sending heartbeats.

An Agent reset sends a compact partial report of unacknowledged, confirmed terminal Peers independently of cold-history backfill. Registration and current inventory acknowledgments remain serialized; an acknowledgment applies only while the Peer state, observation time and confirmed cleanup still match. Backfill has one sender and performs its disk reads and HTTP transfer outside that serialization. Failed pages remain pending, re-registration replaces their replay generation, and a late response cannot advance the replacement cursor or overwrite a newer capacity revision. Consumed full snapshots release their temporary Run view before backfill waits. A successful reset still requires final telemetry, confirmed container removal and a reaped Run process.

Private IPC checks its protocol, build, worker epoch, Run and operation identity; lifecycle requests also retain execution/generation fences. Protocol **2** carries JSON control metadata and raw source/output bytes in the same bounded frame, avoiding base64 encoding of analysis data. Raw payloads are limited to 1 MiB, combined frames to 16 MiB and queued writes to 32 MiB; control priority and cancellation retain their existing bounds. A queued frame owns a copy of its input bytes, including when a caller cancels. Parent acknowledgements refer to durable source offsets. Summary messages include their processed source revision/offset and observation time. Dashboard reads and Prometheus use small summaries rather than synchronously recalculating a Run. Workers receive no account credentials through arguments or inherited environment. Cancellation during initialization follows the connection's verified shutdown state; application initialization and protocol faults remain failures. A successful worker `Wait` requires both OS reaping and quiescent private RPC handlers, readers and writers; a blocked parent-side I/O callback keeps the cleanup barrier even after the child is gone. A journal worker that has not reached `Process.Done` retains its captured source descriptors and deletion lease under the existing unreaped-worker owner. Cleanup closes that snapshot after OS and parent-RPC quiescence, then removes that worker from the barrier only after the close finishes. Reaping preserves another worker registered during that wait. Canceling a lock wait does not cancel a filesystem operation already in progress. This private process protocol is separate from remote analysis transport protocol 2; deploy matching Controller and Agent images, with the computation version documented separately in the [analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis).

The Agent Run child uses the synthetic origin `http://peer-control.invalid` for Peer control; its private transport sends the Node ID and only a logical `/publish`, `/profile`, `/topology` or `/mesh-freeze` operation. The parent validates Run ownership, worker epoch, readiness and generation fences, then joins that operation to its stored real Peer control base, including an overlay gateway prefix such as `/peers/<IP>`. Peer authentication stays with the parent. Direct and gateway routes therefore share the same operation allowlist without letting the child choose an arbitrary destination or duplicate a gateway prefix.

Placement takes a candidate snapshot under the Controller state lock, performs the child RNG exchange outside that lock, then revalidates the selected Agent instance, capacity and create ownership before committing. A concurrent request's dispatched or uncertain lease is preserved. Capacity reservation and broker capability publication share the same state lock. A generation fence or broker close can reclaim matching reservations for requests that were never dispatched or explicitly refused. Possible admissions retain an independent parent cleanup obligation and the original Agent identity even if the child's follow-up report is lost; the existing Agent fence and instance proofs resolve that debt. Inventory synchronization queues cancelable readers with other synchronization owners so continuous writers cannot indefinitely delay a snapshot. Local journal commits and metadata writes also share FIFO serialization; canceling a pre-commit waiter preserves its retry obligation without recording an unattempted write as data damage.

Pre-create ownership recording honors the create and private-callback contexts while waiting to enter persistence. Cancellation before entry sends no create and adds no placement owner. Once cleanup ownership is durable, caller cancellation does not abandon an in-progress metadata commit or release its worker reclamation barrier.

Controller inventory uses a single temporary snapshot lease and byte-bounded pages, preserving full Node and score fields even above the IPC frame limit. Each nonfinal page gives the worker 15 seconds to request the next cursor. Completion, cancellation, or an abandoned cursor releases the snapshot. The first inventory is complete; later polls send Node replacements since the last successfully applied revision, while Agent and experiment records remain complete. Identical confirmed terminal reports preserve their existing observation time and Node revision; actual payload changes and unconfirmed cleanup still update the inventory. Node removal forces a complete resynchronization. A failed or inconsistent page sequence changes neither the worker inventory nor its revision, so unchanged terminal history is not repeatedly encoded or decoded. Encoded observations use 512 KiB chunks with Run/epoch, length and SHA256 checks; the whole transfer has a 30-second ceiling within any shorter caller deadline. The parent streams the completed stage into the observation log under its persistence lock. A returned failure rolls back the partial append or preserves the rollback error. This does not extend the existing observation-log guarantee to a fully atomic append across parent-process or power loss.

Run metrics are calculated automatically as part of the Run lifecycle. A completed summary whose verified event input is unchanged is retained across metadata-only updates. Late valid events remain attached to their original Run. At safe Run boundaries, including between repetitions, the existing experiment slot handles only already-due corrections for its own Run. It takes one finite snapshot and does not wait for future delivery deadlines or process unrelated historical Runs. These corrections never create a separate `Refresh run metrics` queue item or interrupt an active experiment.

Historical correction runs only with an idle queue. Admission of new FIFO work cancels an active idle correction, then retains the admission barrier until the calculation process, source readers and private RPC work are reclaimed. The new task does not wait for the historical calculation to complete or reach its normal deadline. Interrupted or failed correction preserves the previous summary and its retry obligation; the per-Run idle retry delay starts when the attempt ends and is at least 30 seconds. Missing process-reclamation evidence still blocks the next Run. The main service never rebuilds a large old accumulator inside an HTTP or metrics handler.

Runtime reset means no live Run Peers, unknown create outcomes, reservations, unacknowledged Run telemetry, unreaped workers, active RPC callbacks or full temporary calculation indexes in live worker memory. Durable results, ownership/fences and compact historical summaries remain. Live experiment values reset while Metrics cards remain; completed measurements remain in saved results and monitoring history. Missing evidence is a failure or pending cleanup, not a successful reset. Heap allocation, RSS, cgroup cache and kernel caches are different scopes: process replacement does not promise an identical host memory reading. Existing container resource totals include both main and child processes and impose one shared container budget.

Upgrade while idle, without active or queued Runs. Deploy the updated Controller before updated Agents because older Controllers reject unknown registration fields; then use matching Controller and Agent images before starting experiments. Source edits do not update running containers. See [deployment and shutdown](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown) and [runtime health logs](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#runtime-health-logs-and-incident-collection).

## Implementation map

| Behavior | Source of truth |
|---|---|
| Component entry points and Swarm placement | [`cmd/kpl-master/main.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/cmd/kpl-master/main.go), [`stack.swarm.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/stack.swarm.yaml) |
| API, scenario scheduling, admission, run cleanup | [`internal/controller/api.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/api.go), [`internal/controller/runner.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/runner.go), [`internal/controller/repeat.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/repeat.go) |
| Agent lifecycle and Docker isolation | [`internal/agent/agent.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/agent/agent.go), [`internal/agent/docker.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/agent/docker.go) |
| Peer protocols, transport discovery, traffic control | [`internal/peer/peer.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/peer.go), [`internal/peer/discovery.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/discovery.go), [`internal/netem/netem.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/netem/netem.go) |
| Dashboard and retained records | [`internal/webui/static`](https://github.com/k-p2p-lab/kpl-v3/tree/master/internal/webui/static), [`internal/controller/scenarios.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/scenarios.go), [`internal/controller/results.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/results.go) |

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko).
