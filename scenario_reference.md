# Scenario Configuration Reference

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

This guide describes the version 5 YAML format, Peer profiles, protocol controls, network conditions, and background jobs. For saving reusable YAML in the Dashboard, see the [scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library).

## Top-level fields

Scenario format versions are independent of K-P2PLab release versions. Use `version: 5` for new scenarios. Version 5 adds per-node HopWave forwarding factors based on payload size and local mesh-neighbor retention. Version 4 introduced worker attack options and their runtime updates. Attack fields require version 4 or later even when disabled. Version 3 introduced `mesh-freeze`, model-based `topology`, profile schedules and group/ID selectors. Omitted or zero `version` resolves to `1`. Unknown YAML fields are rejected.

| Field | Required or default | Meaning |
|---|---|---|
| `version` | Recommended `5` | Scenario schema version. Versions `1` through `4` remain supported. |
| `name` | Required, non-blank | Run name; independent of a saved library record's name. |
| `seed` | `0` | Non-zero seed controls application sampling; zero selects a time-based seed. |
| `onExit` | `cancel` | `cancel` or `drain` policy for background jobs at natural completion. |
| `jobShutdownTimeout` | `3m`, positive | Separate bounds for job shutdown, Peer cleanup, and final telemetry collection; not a total run timeout. |
| `profiles` | Empty map | Reusable per-node configuration overlays. |
| `phases` | At least one phase | Ordered actions, optionally starting tracked background work. |

The executable schema and validation are in [`internal/scenario/scenario.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/scenario/scenario.go); scheduling is in [`internal/controller/runner.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/runner.go).

## Node roles, types, and profiles

`role` controls Kademlia bootstrap discovery: a `boot` node is advertised by the Controller as a bootstrap peer, while a `worker` node is not. Topic transport discovery is separate and considers ready PubSub participants in the same run generation and exact topic. `type` controls the node's libp2p, Kademlia, and PubSub behavior. These concepts are independent, so an experiment can use several worker behaviors without abusing the bootstrap role. When both `type` and `profile` are omitted, `role: boot` selects the `boot` preset and every other role selects `full`.

| Built-in type | Behavior |
|---|---|
| `boot` | Kademlia-only bootstrap node by default, matching v2 behavior. |
| `full` / `worker` | Full Kademlia server and standard GossipSub participant with the v2 hard connection cap of `55`. |
| `light` | Kademlia client with a lower default connection limit. |
| `publisher` | Publish-only topic participant. |
| `subscriber` / `observer` | Subscribe-only participant; publishing is rejected. |
| `relay` | Uses `Topic.Relay()` to forward topic traffic without an application subscription or application publishing. |
| `flood` | Uses FloodSub. |
| `random` | Uses RandomSub with separate minimum-degree and estimated-network-size controls. |
| `dht-only` | Runs Kademlia with PubSub disabled. |
| `gossip-only` | Runs PubSub with Kademlia disabled. |
| `non-gossip` / `mesh-only` | Uses the GossipSub mesh with lazy gossip disabled. |

Reusable node profiles belong in the top-level `profiles` map. A join phase resolves its configuration in this order: built-in `type`, named `profile`, then the phase's inline `node` overrides. If the phase omits `type`, the named profile's `type` chooses the preset; otherwise the role supplies the default. A `profile` must name a defined profile or a built-in preset; unknown names fail validation even when `type` is explicitly set. Pointer-backed boolean and numeric controls preserve explicit `false` and `0`, which allows experiments such as disabling lazy gossip with `historyGossip: 0`. This does not extend to legacy flat numeric fields, whose zero values mean omitted; use the nested controls for explicit zero overrides.

The built-in `boot` type sets `gossipsub.enabled: false`. Set it explicitly to `true` in a profile or inline `node` block when bootstrap nodes should also participate in PubSub. Once enabled, boot nodes can use the router-appropriate parameters, scoring, and inspection options described below; [`examples/mixed-workers.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/mixed-workers.yaml) demonstrates this opt-in. PubSub-enabled Peers check topic peer counts immediately after startup and every three seconds. They query the Controller's same-generation, exact-topic registry only for topics below `DHigh`. Each Peer ranks the full eligible set with rendezvous hashing and fills the deficit between its current topic peers and `DHigh`, subject to its total connection budget and retry backoff. See [bootstrap and topic discovery](https://github.com/k-p2p-lab/kpl-v3/wiki/topology#bootstrap-and-topic-discovery) for timing and fallback behavior. GossipSub still forms the actual GRAFT mesh; DHT bootstrap, transport candidacy, and mesh membership remain distinct.

```yaml
version: 2
name: mixed-workers
seed: 42
onExit: cancel
jobShutdownTimeout: 3m

profiles:
  tuned-mesh:
    type: full
    libp2p:
      connectionLimit: 128
      connectionManager:
        lowWater: 64
        highWater: 96
        gracePeriod: 30s
    kademlia:
      mode: server
      protocolPrefix: /k-p2p-lab/v3
      bucketSize: 20
      concurrency: 10
    gossipsub:
      router: gossipsub
      topics: [kpl/default]
      floodPublish: false
      peerExchange: true
      params:
        d: 8
        dLow: 6
        dHigh: 12
        dOut: 3
        dLazy: 8
        heartbeatInterval: 500ms

phases:
  - action: join
    group: tuned
    role: worker
    profile: tuned-mesh
    count: 100
    parallel: true
    parallelism: 16
```

### Protocol controls

Version 4 also accepts per-worker `sink`, `censorship`, `messageDelay`, `connectionAttack`, `graftFlood`, `ihaveSpam`, `iwantWithholding`, `forwarding` and `invalidMessage` beside the protocol sections in profiles or a join phase's `node`. Attack declarations in another phase's `node` are rejected; runtime changes use `schedule.changes[].set`. Their fields, defaults, selectors, runtime support and [executable examples](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples/attacks) belong to [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks).

The nested node configuration exposes scalar parameters and named callback/interface policies supported by the pinned libp2p packages. The [complete protocol reference](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options) lists every mesh, score, PeerGater, filter, validation, discovery, publication, and Kademlia field; see also [the protocol example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/protocol-options.yaml). Go duration strings such as `250ms`, `30s`, and `5m` are used for every duration field.

| Section | Configurable fields |
|---|---|
| `libp2p` | `userAgent`, `natPortMap`, `relay`, `relayService`, `connectionLimit`, `connectionManager.lowWater`, `connectionManager.highWater`, `connectionManager.gracePeriod`, `dialTimeout` |
| `kademlia` | `enabled`, `mode`, `protocolPrefix`, `protocolId`, `protocolExtension`, `bucketSize`, `concurrency`, `resiliency`, `lookupCheckConcurrency`, routing-table latency/refresh durations, `maxRecordAge`, provider/value/auto-refresh switches, optimistic-provide settings, bootstrap timeout/retry interval, and filter/diversity/datastore/validator/providerStore/bootstrapSource/requestHook policies |
| `gossipsub` | `enabled`, `router`, `hopwave`, `meshFreeze`, `topicMode`, `randomDegree`, `randomNetworkSize`, `subscribe`, `allowPublish`, `topics`, `floodPublish`, `peerExchange`, message/queue/validation limits, `signaturePolicy`, `seenMessagesTTL`, `subscriptionBufferSize`, `scoreInspectInterval`, and message-ID/topicOptions/filter/protocol/PeerGater/validator/RPC-inspector/discovery/author/publish policies |
| `gossipsub.params` | [HopWave](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#hopwave) supports `hopwaveStart` at Peer startup in all scenario versions. Version 5 adds `hopwaveAdaptive` for per-node [Adaptive HopWave](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#adaptive-hopwave). Every `GossipSubParams` field in the pinned library: mesh degrees, history, gossip factor/retransmission, heartbeat, fanout, prune/backoff, connectors, connection timeout, direct-connect and opportunistic-graft controls, IHAVE limits, IDONTWANT limits, and IWANT follow-up time |
| `gossipsub.score` | Explicit `enabled` switch, global PeerScore weights including declarative P5 and decay settings, score thresholds, IP-colocation whitelist, and a complete `topics.<topic>` score block for mesh, first-delivery, failure, and invalid-message terms |

GossipSub-only controls (`params`, `hopwave`, `meshFreeze`, active score/inspection, `floodPublish`, `peerExchange`, `directPeers`, and `peerGater`) apply only to the `gossipsub` router. FloodSub and RandomSub reject active scoring but can retain an inactive tuning block.

The base mesh defaults are `D=6`, `DLow=5`, `DHigh=12`, `DScore=4`, `DOut=2`, `DLazy=6`, history `5/3`, gossip factor `0.25`, and a `1s` heartbeat. When PubSub is enabled on `boot`, that preset uses `DScore=3`. `full`/`worker` and the role-focused GossipSub worker presets inherit the v2-derived `DLow=5`, `DScore=3`, `maxIHaveLength=5500`, and `1s` initial heartbeat. Most worker presets also use the v2 hard connection limit of `55`; `light` uses `32`. Kademlia defaults to bucket size `20` and protocol prefix `/k-p2p-lab/v3`. See [`internal/model/config.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/config.go) for resolved defaults and the [protocol reference source map](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#source-boundaries) for the split typed schema.

A positive `libp2p.connectionLimit` sets the resource manager’s hard cap on total connections. Directional and system resource limits also apply. A larger total cap does not guarantee the same number of inbound connections.

`libp2p.connectionManager` controls when the host trims connections. With this block omitted, go-libp2p v0.41.1 supplies its default manager with `lowWater: 160`, `highWater: 192` and a one-minute grace period. The same defaults apply when you set only `connectionLimit`. To customize trimming, specify `lowWater`, `highWater` and optionally `gracePeriod` in the block. During a burst of joins a bootstrap Peer can reach its inbound limit before older connections become eligible for trimming. Check connection counts alongside readiness and bootstrap errors.

When migrating a v2 configuration, map v2's misleadingly named `protocol_id` to v3 `kademlia.protocolPrefix`: v2 used that value as a prefix. In v3, `kademlia.protocolId` instead overrides the exact Kademlia V1 wire protocol ID; it is mutually exclusive with `protocolPrefix` and `protocolExtension`, so do not copy a v2 prefix into it. The default prefix `/k-p2p-lab/v3` is an intentional new protocol namespace. Use `protocolPrefix: /k-p2p-lab/kad-dht` only when an experiment requires the legacy v2 namespace.

For RandomSub, each Peer uses its own `randomDegree` for the default readiness check and minimum forwarding target. With an estimated network size of `randomNetworkSize`, the router selects up to `max(randomDegree, ceil(sqrt(randomNetworkSize)))` eligible RandomSub peers. It also forwards to all eligible FloodSub peers.

Scoring is **disabled by default**. Only `gossipsub.score.enabled: true` enables it; a score block or inspection interval alone does not. When explicitly enabled, `scoreInspectInterval` defaults to `1s`, while `0s` disables inspection. Each inspection updates the node's `peerScores` map. It is returned by `/api/v1/nodes`, `/api/v1/network`, `/api/v1/snapshot`, and the SSE snapshot stream; selecting a node in the topology displays the observed score count and average in its details.

`appSpecificScore` supplies P5 through a fixed `default` value and optional `peers` map keyed by libp2p Peer ID; explicit peer values, including zero, override the default. A nonzero active `appSpecificWeight` requires that policy. All values and weighted P5 results must be finite. Active selective validation safely defaults omitted decay groups to `1s`/`0.01` and an omitted disabled P1 quantum to `1s`; explicit zero ticker/divisor durations are rejected. Profile-to-inline `score` overrides replace the complete score block and preserve explicit zero/false values. See [scoring configuration](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#peer-scoring-explicitly-disabled-by-default).

### Per-node network conditions

Add `network` to a profile or a join phase's `node` block. The default `scope: p2p` shapes outgoing P2P TCP on port `20000` inside each Peer container. Select `scope: all` to reproduce v2's shaping of all egress, including control HTTP and telemetry. A configured delay is a one-way egress delay, not a round-trip latency target. `rateMbps` and `tbf.rateMbps` configure egress limits; [bandwidth measurement](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) separately records actual libp2p stream usage.

```yaml
node:
  network:
    delay: 100ms
    jitter: 10ms
    lossPercent: 1
    duplicatePercent: 0.1
    corruptPercent: 0.1
    reorderPercent: 1
    rateMbps: 10
    queueLimit: 1000
```

| Field | Meaning |
|---|---|
| `delay`, `jitter` | Non-negative Go durations for added delay and its variation. Jitter requires a positive delay and is capped at `2147483647ns` by Linux netem. |
| `lossPercent`, `duplicatePercent`, `corruptPercent`, `reorderPercent` | Packet percentages from `0` to `100`; reordering requires a positive delay. |
| `rateMbps` | Non-negative egress rate in megabits per second; `0` disables the rate limit. |
| `queueLimit` | Maximum packets in the netem queue, from `1` to `4294967295`; supplying it alone enables netem. |
| `scope` | `p2p` (default) or `all` outgoing traffic. |
| `delayDistribution` | Samples one base delay per Peer using the interval distribution schema; mutually exclusive with `delay`. A positive `min` is required when jitter or reordering is enabled. |
| `jitterDistribution` | `normal` (default), `uniform` (v2 behavior), `pareto`, or `paretonormal`. |
| `reorderCorrelationPercent` | Reordering correlation from `0` to `100`, corresponding to v2's `reorder.chance`; a positive value requires positive `reorderPercent`. |
| `tbf` | Token bucket with positive finite `rateMbps` and `burstKbit` (kilobits), and `latency` from `1us` to `4294967295us`; mutually exclusive with positive netem `rateMbps`. |
| `schedule` | Timed cumulative changes; see [scheduled network changes](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#scheduled-network-changes). |

See the [v2 reproduction audit and mapping](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction) and [churn example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/v2-churn.yaml). They cover placement (`balanced`, per-node `random`, batch `single-agent`, or explicit `agentId`), `onError: continue` for churn, `payloadEncoding: raw` for exact PubSub data length, and `topic: '*'` for all topics. Network scope and payload encoding retain their existing defaults. Worker bootstrap now uses seeded first-success selection, and the transport stack is explicitly TCP/Noise/Yamux.

Peers with network conditions require Linux `NET_ADMIN` and host-kernel `sch_netem` support. The Docker runtime also grants `NET_ADMIN` to joins that can receive a version 3 `schedule` network change, even before the first impairment. Missing kernel support or a failed `tc` command fails node startup explicitly.

[`examples/network-conditions.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/network-conditions.yaml) creates two bootstrap nodes and four constrained workers, waits for initialization, publishes sample messages, and stops all nodes. Run it from the dashboard or submit it with:

Replace `control-node:8080` with the Controller address printed by `access`. First follow [API authentication](https://github.com/k-p2p-lab/kpl-v3/wiki/api#authentication) to create `KPL_COOKIE_JAR`.

```bash
curl -X POST http://control-node:8080/api/v1/experiments \
  -H 'Content-Type: application/yaml' \
  -b "${KPL_COOKIE_JAR:?Log in first}" -H 'X-KPL-Request: dashboard' \
  --data-binary @examples/network-conditions.yaml
```

#### Scheduled network changes

Both version 2 and version 3 accept `network.schedule` in profiles and inline `node` settings. Existing static settings remain the initial conditions. To change the delay from 10 ms to 100 ms ten minutes after the current experiment starts, and restore it at fifteen minutes:

```yaml
network:
  delay: 10ms
  schedule:
    reference: experiment-start
    changes:
      - after: 10m
        set:
          delay: 100ms
      - after: 15m
        set:
          delay: 10ms
```

To give every Peer its own countdown, change `reference` to `peer-join` (the default when omitted). For example, start at 10 ms and change to 100 ms three minutes after each Peer begins initialization:

```yaml
network:
  delay: 10ms
  schedule:
    reference: peer-join
    changes:
      - after: 3m
        set:
          delay: 100ms
```

| Setting | Behavior |
|---|---|
| `reference: experiment-start` | Uses the current run's `startedAt`, when its execution begins, including time spent in preceding phases. Each repetition or retry gets a new start time. Peers joining after one or more deadlines start with the latest already-due conditions. |
| `reference: peer-join` | Uses each Peer process's initialization time after Agent-facing address discovery, before initial network shaping and P2P host creation. It is independent of the Controller's join request time and the later ready report. Replacement Peers get a fresh countdown. |
| `changes[].after` | Required non-negative Go duration from the selected reference, such as `0s`, `3m`, or `1h`. Entries must be strictly increasing; at most 128 changes per schedule. |
| `changes[].set` | A cumulative patch of network fields, including delay, jitter, loss, rate, scope and distribution options. Omitted fields keep their previous values. Nested schedules are rejected. Each resulting configuration must be valid. |

Explicit values such as `delay: 0s`, `lossPercent: 0`, and `rateMbps: 0` disable the corresponding inherited condition. If a positive delay had jitter or reordering, clear those dependent settings in the same patch before removing the delay. Setting a new `delay` replaces an inherited `delayDistribution`, and vice versa. Distributions are resolved by the Agent using the per-Peer seed; a new explicit distribution is sampled once for that change, while an inherited sampled delay is retained.

A profile override replaces the whole `schedule`, rather than appending changes. Use `schedule: {changes: []}` to remove an inherited schedule while retaining the initial network settings. Initial impairments may be omitted entirely to start unconstrained and enable them at a later deadline; these Peers also receive `NET_ADMIN`.

Experiment-relative schedules synchronize with the Controller **before** installing initial impairments. Missing start time or unsuccessful clock synchronization fails Peer startup. Each Peer then runs its own monotonic deadline timer, independent of Controller polling and subsequent clock refreshes. OS scheduling and `tc` execution can still make a change late; if multiple deadlines have already elapsed when the timer runs, it applies the latest due cumulative state. `scope: all` can delay telemetry delivery but does not suspend this local timer.

A delay-only update changes the existing netem qdisc in place. Changes to other settings rebuild KPL's qdisc tree to remove obsolete limits; this can flush queued packets and briefly interrupt shaping. Each successful application emits `network_config_applied` with the effective configuration, revision and lateness; a runtime `tc` error emits `network_config_failed` and fails the Peer. See [monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#metric-definitions) for the distinction between applied configuration and measured traffic.

Timers end when their Peer stops, including cancellation and Run finalization. Every new Run removes its Peers at natural completion. Keep the scenario active through the intended observation window; `stop-all` can also end a generation explicitly. The example samples one publisher every five seconds across both network changes. The complete [`examples/network-schedule.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/network-schedule.yaml) demonstrates both time bases, restoration, staggered joins and departure. Update Controller, Agent and Peer images together before using this syntax.

## Scenarios and jobs

The current YAML format retains version 2's execution controls, job tracking, and readiness barriers, as well as mesh freezing, graph formation and runtime profile schedules introduced in version 3. The old line-oriented `.kpl` DSL is not parsed directly; translate its commands into phases.

| Action | Purpose |
|---|---|
| `join` | Creates nodes using available Agent capacity. |
| `wait-ready` | Waits until a target percentage of a group/type is ready, optionally after named jobs or a `minCount` floor. |
| `publish` | Selects ready nodes from a group to publish messages. `deliveryWindow` sets the per-message receipt deadline (default `10s`, positive, at most `1h`). |
| `mesh-freeze` | Version 3 and later. Freezes the GossipSub mesh on Peers selected by group, KPL node IDs, or libp2p Peer IDs, and waits for acknowledgments. |
| `schedule` | Version 3 and later. Changes selected existing and future Peers' runtime profile settings at scheduled times. |
| `topology` | Version 3 and later. Generates a graph over selected Peers, prepares its connections, then installs and freezes the specified topic mesh. |
| `leave` | Selects and stops nodes from a group. |
| `wait` / `sleep` | Waits for a fixed duration. `sleep` is a v2-compatible alias. |
| `wait-jobs` | Waits for selected background job IDs, or all jobs when `jobs` is empty. |
| `log` | Writes a scenario message to the Controller log. |
| `stop-all` / `reset` | Cancels and drains every background job, then uses the run-generation fence to stop the experiment's current and older Peer generations. `reset` is an alias. |

`publish` and `leave` select Peers from the current Run generation. The recorded delivery cohort uses that same generation. For `join`, `count` is the exact number of create operations. For `publish` and `leave`, it is a maximum capped by the number of eligible candidate nodes; publish candidates must have PubSub and publishing enabled and must have joined the requested topic. `repeat` repeats the entire phase. On these three actions, `parallel` selects sequential or concurrent replica execution, while `parallelism` optionally caps concurrent operations. `await` defaults to `true`; setting it to `false` starts a tracked background job named by `job`, allowing later phases to run while churn or publishing continues. A `wait-jobs` phase can join selected jobs by name.

### Profile schedules

Version 3 `schedule` changes the effective profile of selected Peers and subsequent matching joins in the same run generation. `group`, `profile`, `type`, `role`, `nodeIds` and `peerIds` intersect. At least one of group, profile or an ID list is required. A profile selector can select several groups; a group selector changes only that group even if another group uses the same profile. Profile templates and saved scenario YAML remain unchanged. Explicit IDs must resolve to active Peers; an empty group/profile cohort still changes later matching joins. Readiness is checked before dispatch, including containers already admitted but still starting.

```yaml
- action: schedule
  group: workers
  profile: baseline
  job: conditions
  await: false
  timeout: 2m
  schedule:
    reference: phase-start
    changes:
      - after: 10s
        set:
          gossipsub: {params: {d: 8}}
          network: {delay: 100ms}
      - after: 30s
        set:
          gossipsub: {params: {d: 6}}
          network: {delay: 10ms}
```

| Schedule field | Contract |
|---|---|
| `reference` | `phase-start` by default, or `experiment-start` for the current Run's actual start. Each deadline is anchored once to the Controller's monotonic clock. |
| `changes` | 1–128 cumulative patches. `after` is a required non-negative Go duration; times must strictly increase. `0s` applies immediately. Late changes execute in order without adding preceding request duration to later deadlines. |
| `set.gossipsub.params` | `d`, `dLow`, `dHigh`, `dScore`, `dOut`, `dLazy`, `gossipFactor`, `hopwaveFactor`, `hopwaveInterval`. Omitted fields remain unchanged; explicit zero is preserved where valid. The merged degree bounds must remain valid. |
| `set.network` | Concrete network conditions such as delay, jitter, loss, rate, scope and queue/TBF settings. Nested `schedule` and `delayDistribution` are unsupported here. |
| `set.sink`, `set.censorship`, `set.messageDelay`, `set.forwarding` | Version 4: `enabled` and/or `probability`. See [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks#runtime-changes) for activation, inheritance and observation contracts. |
| Phase `timeout` | Default `2m` for each due change, including admission coordination, readiness, preparation and application. It does not include the wait until `after`. |
| Phase `await`, `job` | Standard tracked-job semantics. Default `await: true` waits for all changes. Use `await: false` with `wait-jobs` or `onExit: drain` to overlap publishing/churn. |

Only the listed runtime settings are supported; construction settings such as router, topics, heartbeat timers, queue sizes and scoring cannot be changed by this action. GossipSub changes require enabled GossipSub. Degree repair follows ordinary heartbeats; already frozen mesh membership stays frozen. Parameter changes do not guarantee an immediate target degree. HopWave factor/interval changes retain the existing activation setting.

For group/profile selection, validation checks every matching join in the generation, including future joins. It applies changes cumulatively across ordered schedules. A background schedule contributes after a matching `wait-jobs`, an all-jobs wait, or a `wait-ready` that names the job. A readiness threshold by itself does not establish completion. Validation tracks the network and mesh settings independently. For example, a later patch that needs both an earlier delay and a higher upper mesh degree must wait for both jobs. Changes to the HopWave interval do not affect these dependencies. Overlapping changes to the same settings and updates to selected IDs can leave the final configuration specific to each Peer. The Controller and Peers check actual targets at runtime. Matching joins that may receive network changes are automatically created with `NET_ADMIN`, including when initial conditions have no impairment. A `schedule` network patch cannot target a Peer with an active `network.schedule`. GossipSub-only updates may coexist with that existing local network timer. Changes to delay alone preserve the qdisc tree. Structural network changes follow the existing netem replacement behavior.

Before changing existing Peers, the Controller validates the full cohort and waits for every prepare acknowledgment. It dispatches up to 16 requests concurrently, then applies the same prepared values. New admissions are coordinated with this operation: an already admitted Peer joins the cohort; later admissions inherit the successful patches. Each Peer command is bounded separately (8 seconds at the Peer, 10 at the Agent, 12 at the Controller). HTTP/OS scheduling and shaping can make changes late; this is not simultaneous cluster-wide application. After apply begins, failures or missing acknowledgments may leave partial changes. They fail the action and Run; no automatic apply retry or distributed rollback is performed. Peers with failed applications reject further profile updates. Uncertain Agent network acknowledgments mark the current conditions pending until observed again.

`stop-all`/`reset` cancels and drains schedule jobs and clears inherited patches for the next generation. Stop, failure and normal `onExit: cancel` cancel pending timers. Natural Run completion then removes the Peers and reaps its worker processes. Retry, resume and repeated Runs begin with their original templates and new schedule state. Concurrent schedules are serialized when applying; overlapping selectors with equal deadlines do not promise a seed-determined order. Use one ordered changes list or explicit job barriers when ordering matters.

Controller `schedule_change` events preserve requested patches, revisions, stage, acknowledgment counts and lateness. Peer `profile_config_applied` records confirmed effective settings; `profile_config_failed` reports incomplete application. These are configuration observations, not measured latency or mesh convergence. The example starts one bootstrap Peer before the baseline workers and adds two workers while the schedule runs. See the [internal command API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#profile-update-command) and complete [schedule example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/scenario-v3-schedule.yaml). Rebuild and deploy Controller, Agent and Peer images together.

### Mesh freeze

Enable `gossipsub.meshFreeze: true` when creating each target Peer, then issue `mesh-freeze` after readiness and a suitable settling period. Readiness alone does not establish mesh convergence. The [protocol reference](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#mesh-freeze) defines pinned membership and the behavior of disconnects, topic changes, and continuing message traffic.

```yaml
version: 3
name: fixed-mesh
profiles:
  fixed:
    type: full
    gossipsub:
      meshFreeze: true
phases:
  - action: join
    group: workers
    profile: fixed
    count: 8
    parallel: true
  - action: wait-ready
    group: workers
  - action: wait
    duration: 15s
  - action: mesh-freeze
    group: workers
    timeout: 30s
  - action: stop-all
```

Select by group or ID. A `profile` selector on `mesh-freeze` fails validation.

| Selector | Meaning |
|---|---|
| `group` | All nonterminal Peers in that scenario group, restricted to the current run and generation. |
| `nodeIds` | List of exact KPL node `id` values returned by `/api/v1/nodes`. These IDs are generated for an execution and are distinct from libp2p IDs. |
| `peerIds` | List of exact libp2p `peerId` values returned by `/api/v1/nodes`. Each must be a valid, complete libp2p Peer ID. |
| `type`, `role` | Optional additional filters; role is `boot` or `worker`. They do not replace the required group/ID selector. |

IDs within one list are alternatives; different fields intersect. An explicit ID must resolve inside that intersection in the current run and generation. Unknown IDs, mismatched group/type/role filters, duplicate or blank IDs, and an empty selection are errors. Stopped and failed nodes are excluded from group selection. Every selected Peer must be ready, use enabled GossipSub with `meshFreeze: true`, and belong to an online Agent; a failed precheck prevents dispatch to the whole selection. Join future Peers separately and freeze them with a later command; an earlier group command does not apply to future members.

The phase waits for every selected Peer to acknowledge. `timeout` bounds dispatch and acknowledgments for the whole selection and defaults to `30s`; it must be positive. Each Agent-to-Peer request and Peer handler still has a ten-second limit, so a longer phase timeout does not extend an individual request's deadline. `repeat` is allowed because freezing is idempotent. `await: false`, `parallel: true`, `parallelism`, `count`, `interval`, `lifetime`, `topic`, and `onError` are unsupported for this action. Targets are dispatched with bounded concurrency. Once dispatch begins, errors or timeouts can leave some Peers frozen; successful acknowledgments do not imply simultaneous application across Peers. There is no unfreeze action.

[`examples/scenario-v3-mesh-freeze.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/scenario-v3-mesh-freeze.yaml) includes publication after freezing. Runtime HTTP payloads are in the [internal API reference](https://github.com/k-p2p-lab/kpl-v3/wiki/api#mesh-freeze-command).

### Topology formation

A domain is the selected set of existing Peers. Use the same intersecting `group`, `nodeIds`, `peerIds`, `type` and `role` selectors as [mesh freeze](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#mesh-freeze). Each target must be ready in the current run/generation, have 1–32 transport addresses, enable GossipSub with `meshFreeze: true`, and subscribe to or relay the explicit `topic`. A trailing `/p2p/<Peer ID>` must match the target's identity, including for isolated vertices. `count` is optional; when positive it requires exactly that many selected Peers and does not create or sample Peers. Use a preceding `join` and `wait-ready` to create the population.

For group selection without explicit IDs, scenario validation requires a preceding matching `join` since the last `stop-all`/`reset`. Every such join must resolve to `gossipsub.meshFreeze: true` after preset, profile and inline overrides; omitted or `false` settings fail validation with the topology phase, group and offending join name. The check respects `type`/`role` filters and includes background joins. It conservatively checks all matching joins in that reset interval, even after `leave` or a configured lifetime, because validation does not predict which Peers survive. ID selections (including IDs combined with a group) resolve at runtime, where every selected Peer is checked before commands are sent. `topology` does not enable the capability automatically.

Before preparing connections, the Controller checks the selected Peers’ reported topic modes and exact configured topic lists. Older inventories can omit these fields. Each Peer verifies its actual topic membership during preparation.

The following example selects 500 Peers for an Erdős–Rényi graph.

```yaml
- action: topology
  group: domain-a
  count: 500
  topic: kpl/graph
  timeout: 5m
  topology:
    model: er
    p: 0.05
    seed: 1001
```

The complete [500-Peer example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/scenario-v3-topology.yaml) includes creation, readiness, publication and cleanup. It needs slots for 500 workers and one bootstrap Peer. The bootstrap Peer trims startup connections after a short grace period so later workers can join. The graph is installed between workers. A separate `mesh-freeze` phase is unnecessary: `topology` installs the graph and freezes it. A previously frozen different mesh cannot be replaced; use new Peer processes for another graph.

The `topology` block uses these lowercase model keys and requires every parameter shown. Parameters belonging to another model are rejected.

| Model | Parameters | Graph definition |
|---|---|---|
| `er` | `p` in `[0,1]` | G(n,p): each unordered pair is independently connected with probability p. |
| `ws` | even `k`, `2 ≤ k < n`; `p` in `[0,1]` | Ring with k neighbors per node, followed by Watts–Strogatz rewiring with probability p. Edge count stays n·k/2. |
| `ba` | integer `m`, `1 ≤ m < n` | Barabási–Albert preferential attachment; initial star of m+1 nodes, then m distinct older neighbors per new node, weighted by degree. |
| `rgg` | finite `radius ≥ 0` | Uniform positions in the unit square; connect pairs at Euclidean distance ≤ radius. |
| `waxman` | `alpha`, `beta` in `(0,1]` | Uniform unit-square positions; connect with probability β·exp(−d/(α·L)), where L is the largest pair distance. |
| `grid` | positive `rows`, `columns`; product equals n | Open rectangular grid, horizontal and vertical neighbors, row-major assignment. |
| `triangular` | positive `rows`, `columns`; product equals n | Open triangular lattice, alternating rows shifted by half a unit; interior nodes have six neighbors. |

These are simple undirected graphs: no self edges or duplicates. Connectivity is a model outcome; isolated components are retained without adding repair edges. Grid and triangular lattices have open boundaries. The geometric coordinates define graph edges and are saved with the plan; they do not configure netem latency or replace the Dashboard layout. The stochastic conventions follow the official NetworkX definitions for [ER](https://networkx.org/documentation/stable/reference/generated/networkx.generators.random_graphs.erdos_renyi_graph.html), [WS](https://networkx.org/documentation/stable/reference/generated/networkx.generators.random_graphs.watts_strogatz_graph.html), [BA](https://networkx.org/documentation/stable/reference/generated/networkx.generators.random_graphs.barabasi_albert_graph.html), [RGG](https://networkx.org/documentation/stable/reference/generated/networkx.generators.geometric.random_geometric_graph.html) and [Waxman](https://networkx.org/documentation/stable/reference/generated/networkx.generators.geometric.waxman_graph.html). KPL implements its own generator; matching another library's seed does not promise matching edges.

Targets are ordered by KPL node ID. `topology.seed` overrides the run seed, including explicit zero. The same ordered population, graph parameters and seed reproduce the same graph. Generation is limited to 10,000 Peers and 1,000,000 undirected edges, checks cancellation, and fails before dispatch if a limit is exceeded. Each control request is also limited to 1 MiB.

`timeout` bounds target selection, graph generation, preparation and application together. When omitted, it is calculated from the selected population N as `2m + 5s × (ceil(N / 16) − 1)`: `2m` for up to 16 Peers, `4m35s` for 500, and `7m10s` for 1,000. An explicit positive timeout remains a hard limit; an existing scenario with `timeout: 2m` keeps that limit. Remove the field to use the population-based default, or set a larger duration when the graph and network need it.

At most 16 Peer commands run concurrently, and each Peer makes at most four concurrent connection attempts. If a Run worker holds an expired Agent status during dispatch, it refreshes the inventory from the Controller and checks the Peer identity, generation and Agent availability again. The Controller retries only transient preparation failures, within the same overall timeout and using the same generated plan. Application is not automatically retried. The request limits, retry conditions and delays are defined in the [topology API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#topology-command).

Every target must acknowledge preparation before application begins. Each Peer then verifies and installs its exact neighbors and freezes its topic meshes in one router operation. The designated topic is replaced; other existing topic meshes retain their membership and also freeze. Existing degree, score and backoff selection do not substitute another graph. Direct peers, blacklisted/filtered neighbors and non-mesh protocols are rejected.

`repeat` must resolve to `1`; background jobs, `parallel`, `parallelism`, pacing, lifetimes and `onError` are unsupported. A preparation failure installs no generated meshes, although preparation can establish transport links and ordinary GossipSub remains active. Application is atomic per Peer; network failures can leave a subset frozen, and a lost response may hide a successful application. Successful phases require every exact-plan acknowledgment. Applied plans allow identical retries, with no rollback or unfreeze.

The graph fixes the GossipSub **mesh**. Transport/DHT connections, direct/flood publication and lazy gossip follow their existing rules and can use paths outside it. Set connection budgets high enough for the chosen graph and other enabled protocols. The example disables worker DHT/topic discovery to reduce extra connections; it retains bootstrap and normal lazy recovery.

Saved `topology_generated`, per-node `topology_assignment` and `topology_stage` events preserve generator version, seed, intended adjacency and acknowledgment counts. Peer `topology_applied` events record local installation. Planned edges are not evidence of live links; the [live topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) continues to report active mesh members. Full adjacency records are excluded from the recent-event feed. See the [runtime API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#topology-command).

### Phase fields and defaults

| Fields | Applies to | Meaning and default |
|---|---|---|
| `name`, `repeat` | All actions | Display name defaults to `<action>-<phase number>`; omitted or zero `repeat` resolves to `1`. |
| `job`, `await` | `join`, `publish`, `leave`, `schedule` | `await: false` creates a background job; omitted `job` becomes `phase-<phase number>`. Job IDs must be unique until `stop-all` resets tracking. |
| `group`, `count` | `join`, `publish`, `leave` | Required group and positive operation count. Each publish repetition selects distinct eligible publishers up to `count`. |
| `type` | `join`, `publish`, `leave`, `wait-ready` | Chooses the join preset or filters existing nodes by resolved type. |
| `role`, `profile`, `node` | `join` | Role is `boot` or `worker` (default); profile and inline node settings customize the preset. |
| `placement`, `agentId` | `join` | `balanced` (default) minimizes projected occupancy after the next Peer divided by effective Agent capacity (including web overrides), `random` chooses per node, and `single-agent` chooses one Agent per batch; explicit `agentId` pins placement. Admission waits for available capacity. |
| `parallel`, `parallelism` | `join`, `publish`, `leave` | Default is sequential. Omitted/zero parallelism allows the whole batch to run concurrently when parallel is enabled. An explicit limit bounds worker goroutines as well as active operations; queued publication offsets remain relative to batch start. |
| `interval`, `lifetime` | `interval` applies to `join`, `publish`, and `leave`. Only `join` uses `lifetime`. | See timing rules below. Peer lifetime starts after successful container creation and includes configuration copy, start, and bootstrap. It is independent of background job completion. |
| `topic`, `payloadSize`, `payloadEncoding` | `publish` | Topic defaults to the publisher's first configured topic; `'*'` publishes to all its configured topics. Non-positive `payloadSize` resolves to `32`; values above 16 MiB are rejected during scenario validation. Default `envelope` adds JSON/base64 metadata; `raw` makes PubSub data exactly `payloadSize` bytes. |
| `deliveryWindow`, `onError` | `publish`; `onError` also on `leave` | Window defaults to `10s`. `onError: fail` is the default; `continue` records individual operation failures and continues churn. A publish with no eligible candidate is a no-op under `continue`. |
| `group`, `type`, `readyRatio`, `minCount`, `jobs`, `timeout` | `wait-ready` | Empty group/type matches all current-generation nodes. Ratio defaults to `1` and must be finite and in `(0, 1]`; timeout defaults to `1m` and covers both job waiting and readiness. `minCount` is a cohort-size floor. |
| `jobs`, `timeout` | `wait-jobs` | Empty jobs means all tracked jobs; timeout defaults to `5m`. |
| `group`, `nodeIds`, `peerIds`, `type`, `role`, `timeout` | `mesh-freeze` | Version 3 selectors intersect; timeout defaults to `30s` for the whole acknowledged phase. See [mesh freeze](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#mesh-freeze). |
| `topology`, `topic`, `count`, `group`, `nodeIds`, `peerIds`, `type`, `role`, `timeout` | `topology` | Version 3 graph formation over selected Peers. Explicit topic required; optional count verifies population; omitted timeout scales with the selected population. See [topology formation](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#topology-formation). |
| `schedule`, `group`, `profile`, `nodeIds`, `peerIds`, `type`, `role`, `timeout` | `schedule` | See [profile schedules](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#profile-schedules); timeout applies to each due change. |
| `duration`; `message` | `wait` / `sleep`; `log` | Positive wait duration; Controller log message. |

Background-job behavior at the natural end of the phase list is controlled by top-level `onExit`. Its default, `cancel`, cancels remaining jobs and waits for them to stop; `onExit: drain` waits for their natural completion. Every Run then fences and removes its Peers, acknowledges final telemetry and reaps its Run processes, including a naturally completed single Run and the last batch iteration. `onExit` controls jobs, not Peer retention. An explicit `stop-all` can still start a fresh generation within a Run. This is separate from a YAML phase's `repeat` field.

`jobShutdownTimeout` defaults to `3m`. When a user or API request cancels a scenario, or when any scenario phase or background job fails, the Controller cancels outstanding jobs and waits for their termination within this bound, then asks every Agent to generation-fence and clean up Peer containers through the current generation. An explicit `stop-all` uses the same bounded job shutdown, resets job tracking, and fences the current run generation. The Agent records the monotonically increasing fence before stopping matching containers: a late create at generation N either committed before the fence and is included in cleanup, or is rejected because its generation is at or below the fence. Each successful execution of `stop-all`, including a phase repetition, advances the scenario to generation N+1, so later phases may create new nodes under the same run ID and may reuse job IDs.

Peer cleanup and its status refresh use one bound; after successful removal, final telemetry collection receives a fresh bound of the same duration. Job shutdown, Peer cleanup and final collection therefore have separate limits, within any enclosing caller deadline. Final delivery, observation, journal/summary sealing and normal worker reaping share one absolute finalization deadline. The persistent parent also supervises it when execution ends normally; progress and follow-up inventory synchronization do not extend it. Inventory synchronization and observation, summary and index-reconstruction persistence-lock waits honor their caller's remaining deadline. A timeout starts process termination before reclaiming observation staging resources; active callbacks or blocked I/O still retain the next-task barrier until their actual completion. Retry/resume also separates prior-attempt cleanup from log collection. Missing removal, delivery or process-quiescence proof blocks the next task. See the [Agent drain API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#internal-cluster-endpoints) for acknowledgment rules.

`wait-ready` evaluates the complete matching cohort in the current run generation, including failed, stopping, and stopped nodes; nodes from previous generations are ignored. A failed cohort member prevents the barrier from succeeding, and a node reported as ready contributes to the ready count only while its Agent is online. The cohort contains only nodes observed so far. For pending background joins that match the barrier’s `group` and `type`, specify all matching job IDs in `jobs` or set `minCount`. An omitted group or type matches all values of that field. `jobs` waits for the selected producer jobs to finish before checking readiness; `minCount` leaves them running but prevents a partially created group from satisfying the ratio too early.

| `parallel` | `await` | Behavior |
|---|---|---|
| `false` | `true` | Paced replicas execute sequentially; the next phase waits. |
| `true` | `true` | Replicas execute concurrently; the next phase waits for the batch. |
| `false` | `false` | A paced sequential job runs in the background. |
| `true` | `false` | A concurrent job runs in the background. |

For v2 compatibility, a `publish` phase with no `interval` has a special default: with `parallel: true`, every operation gets a `1s` phase-start offset; sequential publish uses zero delay. This rule is independent of `await`.

Sequential `join`, `publish`, and `leave` run the first operation immediately, then schedule each operation at the batch start plus the sum of preceding sampled intervals. Request/admission time consumes the interval instead of extending it. If dispatch falls behind, remaining operations execute in order without extra waiting until they catch up; arrivals are not skipped. Cancellation and errors still stop dispatch, and Agent capacity still limits admission. Parallel `join` and `leave` ignore `interval`. Parallel `publish` uses each sampled interval as that operation's independent offset from the batch start, before acquiring a concurrency slot; offsets are not cumulative and capacity can delay dispatch further.

For sequential joins, the Controller logs `churn join schedule delayed` when dispatch is at least one second late, at most once every ten seconds per job execution. The log includes the run, group, operation number, scheduled time, and delay. This exposes sustained capacity or API bottlenecks; the schedule cannot guarantee Docker startup or readiness times under overload. Agent heartbeats run independently of event forwarding, so a slow telemetry request does not pause lease renewal.

`wait` durations and readiness/job timeouts must be positive. An omitted join `lifetime` means no automatic leave, while an explicitly sampled `0s` lifetime stops the new node immediately, matching v2.

Lifetime expiry uses the monotonic clock captured immediately after successful container creation. Waiting for Agent metadata locks or scheduling the timer goroutine consumes the sampled lifetime. An overdue deadline triggers stop as soon as the waiter can run; CPU contention and cleanup can still delay actual removal. Process cancellation releases the timer, and an already canceled process does not invoke another lifetime stop.

For a running Peer, expiry requests [graceful container shutdown](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown). Its slot remains occupied through confirmed removal. Allow for this overlap when sizing a churn workload.

```yaml
phases:
  - name: background churn
    action: join
    job: churn
    await: false
    parallel: false
    group: churners
    role: worker
    type: light
    count: 100
    interval: {model: exponential, mean: 250ms}
    lifetime: {model: pareto, xm: 45s, alpha: 2.5, max: 3m}

  - action: wait
    duration: 10s

  - action: wait-ready
    group: churners
    jobs: [churn]
    readyRatio: 1
    timeout: 5m
```

Intervals and lifetimes support these distributions. Duration-valued fields use Go duration strings, and optional `min`/`max` duration bounds clamp the result. An optional distribution may be omitted or empty. If it contains parameters, `model` is required; for example, `lifetime: {value: 5s}` is invalid and must specify `model: fixed`.

| Model | Parameters and sampling semantics |
|---|---|
| `fixed` | `value` is the exact duration. |
| `exponential` | `mean` is the mean duration of a continuous exponential sample. |
| `normal` | `mean` and `sigma` are duration-valued mean and standard deviation. Negative samples are clamped to zero before optional bounds are applied. |
| `pareto` | `xm` is the scale duration and `alpha` is the dimensionless shape. |
| `poisson` | v2-compatible behavior: `mean` is a duration, converted to seconds as the Poisson mean; the sampled result is quantized to an integer number of seconds. |
| `gamma` | `alpha` is the shape. Supply exactly one of v2-compatible `beta` (a rate per second) or `scale` (a duration); the two forms are mutually exclusive. |
| `lognormal` | `mu` is the log-space mean and sigma is dimensionless: use exactly one of a numeric string such as `sigma: "0.5"` or the numeric `logSigma` field. The sample is `exp(mu + sigma*Z)` seconds for standard normal `Z`. |

A non-zero scenario seed reproduces sampled delays, distribution samples, and random selection/order when the initial state, eligible candidate set, and readiness/job barriers are the same. Peer identity is deterministic per `(run ID, per-node seed)`: the same pair yields the same Peer ID, while different run IDs intentionally yield different Peer IDs and avoid cross-run identity collisions. Thus the same scenario seed reproduces sampling and ordering across runs, but not Peer IDs when their run IDs differ; `seed: 0` intentionally chooses a time-based seed. Start with [`examples/smoke.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/smoke.yaml), then see [`examples/mixed-workers.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/mixed-workers.yaml) for custom profiles, heterogeneous worker types, bounded parallel batches, and background paced jobs.

## Execution and retention limits

The Docker runtime isolates each Peer and supports per-node P2P egress conditions. `wait-ready` confirms Peer initialization and API readiness; it does not verify mesh convergence. Periodic topic discovery repairs transport candidates under churn, while GossipSub heartbeat and GRAFT processing still need time to converge. Add a settling phase when the experiment needs it. Scenario seeds reproduce application sampling and ordering under the documented conditions, but do not promise identical kernel packet impairment or network timing. Optional [HopWave forwarding](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#hopwave) requires compatible builds and explicit activation.

The Agent keeps a bounded cache of acknowledged terminal history and stores older records locally; re-registration replays them in bounded pages. See [Agent history retention](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#kpl-cpu-and-memory) for limits and recovery rules. Completed Run node identities remain on local disk for lifecycle fencing; new full Controller snapshots release their large runtime history after verified reset. Routine partial heartbeats, discovery, and dashboard SSE use active nodes and pending updates, avoiding repeated full-history processing. Set an explicit `parallelism` for large parallel phases; omitting it still permits the whole batch to run concurrently.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko).
