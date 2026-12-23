# Protocol configuration reference

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

This reference covers the declarative node configuration for the pinned `go-libp2p-pubsub v0.13.1` and `go-libp2p-kad-dht v0.31.0` dependencies. Use these blocks under a scenario profile or a join phase's `node`; see [scenario configuration](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference) and the [protocol example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/protocol-options.yaml). Experiments run on [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment). Validate YAML before deployment with `kpl scenario validate --scenario FILE`.

Duration fields use Go strings such as `250ms`, `1s`, and `5m`. Numeric tuning pointers preserve explicit `0`, and boolean pointers preserve explicit `false`, wherever those values are valid. Lists and maps replace inherited lists and maps. Optional object blocks such as `score`, `peerGater`, and `discovery` replace the inherited object as a whole: repeat the settings you want to retain. A `score` block without `enabled: true` remains disabled, including after replacing an enabled profile score.

Version 3 [profile schedules](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#profile-schedules) can update a defined subset of routing parameters and network conditions on existing and future selected Peers. Construction-only settings remain fixed. The schedule reference owns supported fields, timing, selection and failure behavior.

## PubSub activation and common controls

All fields in this section are under `gossipsub`. Omitted optional library settings retain the pinned library defaults. Built-in node presets can supply different mesh settings, as listed below.

| Field | Behavior |
|---|---|
| `enabled` | Enable PubSub. Defaults to true; the `boot` preset disables it unless overridden. |
| `router` | `gossipsub` (default), `floodsub`, or `randomsub`. |
| `hopwave` | Optional [HopWave forwarding](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#hopwave), disabled by default. Only `true` enables it; requires the GossipSub router. |
| `meshFreeze` | Opt in to the runtime [mesh freeze command](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#mesh-freeze). Defaults to false; requires enabled GossipSub. Setting true permits freezing later and leaves normal mesh formation active until the command. |
| `topics` | Joined topic names, defaulting to `[kpl/default]`. Each name must be nonempty. Repeated names join once in the order of first occurrence. Publishing, discovery and metric labels preserve literal names, including surrounding spaces. |
| `topicMode` | `subscribe` (default), `relay`, or `publish`. Relay forwards without an application subscription; publish joins without subscribing. |
| `subscribe` | Compatibility switch. `false` selects publish mode when `topicMode` is absent. |
| `allowPublish` | Allow application publication requests; default true. |
| `randomDegree`, `randomNetworkSize` | Each RandomSub router has its own minimum forwarding target and estimated network size. Both must be positive. |
| `floodPublish`, `peerExchange` | GossipSub flood publishing and PRUNE peer exchange. Both preserve explicit false. |
| `maxMessageSize` | Maximum serialized PubSub RPC size in bytes; default 1 MiB. A zero limit is passed through, not treated as unlimited. |
| `peerOutboundQueueSize` | Positive per-peer outbound RPC queue size; library default 32. |
| `validateQueueSize` | Positive incoming validation queue size; library default 32. |
| `validateThrottle` | Concurrent asynchronous validation throttle; library default 8192, nonnegative. Zero permits no asynchronous validations. |
| `validateWorkers` | Positive validation-worker count; defaults to the number of CPUs reported to the process. |
| `subscriptionBufferSize` | Nonnegative application subscription buffer size. Topic overrides take precedence. |
| `signaturePolicy` | `strict-sign` (library default), `strict-no-sign`, `lax-sign`, `lax-no-sign`. Strict policies enforce the selected signing convention on received messages; lax policies relax incoming signature requirements. |
| `seenMessagesTTL` | PubSub seen-message cache lifetime; library default `2m`. This differs from the score delivery-record TTL. |
| `seenMessagesStrategy` | `first-seen` (library default) or `last-seen` cache expiry strategy. |
| `messageId` | `default` uses author and sequence number; `sha256` hashes message data; `topic-sha256` hashes a length-prefixed topic followed by data. Content-identical raw messages can therefore collapse into the same PubSub message. |
| `scoreInspectInterval` | Score snapshot period. Defaults to `1s` when scoring is explicitly enabled. `0s` disables inspection. This field alone does not enable scoring. On graceful shutdown, a Peer with inspection enabled waits for outstanding callbacks and the final snapshot before closing its telemetry queue. The wait shares the 5-second PubSub shutdown budget. At the deadline, the Peer reports a timeout only if callback work is still pending. Forced termination can omit the final snapshot. |

GossipSub mesh parameters, HopWave, mesh freeze, active scoring, flood publishing, peer exchange, direct peers, and PeerGater apply to the GossipSub router. FloodSub can use custom protocol IDs without mesh features; RandomSub does not support a custom protocol list. Shared filters, validation, message IDs, publication, and discovery policies apply through the common PubSub API.

## Mesh freeze

Set `gossipsub.meshFreeze: true` in a profile or join phase's `node` block to allow that Peer to freeze its GossipSub mesh later. The default is disabled. Let the mesh form, then use the scenario v3 [`mesh-freeze` action](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#mesh-freeze). This option alone does not freeze startup with an empty mesh. Each command freezes all current topic meshes on each selected Peer; there is no topic selector or unfreeze command. Repeated calls succeed without changing the pinned membership.

The Peer adapter uses the vendored `WithMeshFreeze()` option and calls `PubSub.FreezeMesh(ctx)`. Success acknowledges application on the PubSub event loop. After that point, heartbeat degree repair, score pruning, and opportunistic grafting cannot change mesh membership. Incoming GRAFT/PRUNE, remote unsubscription, and peer removal cannot add or remove pinned members. Pending and retried GRAFT/PRUNE controls are discarded. Pre-existing controls already dequeued for transmission or in flight can still arrive after the acknowledgment, which does not establish a network-wide instantaneous barrier.

The pinned mesh retains a bounded set of topic/Peer IDs for the lifetime of that PubSub instance. A disconnected member is not replaced; transport cleanup and the original positive/negative score-retention rules still apply. Reconnection restores an active mesh link only if the negotiated protocol supports mesh routing. Losing a local subscription or relay stops participation in that topic; rejoining an original topic can use its pinned members and clears publication-only fanout as usual. A newly joined topic receives no mesh members but can still exchange IHAVE/IWANT and heartbeat gossip. Starting new Peer processes creates a new unfrozen mesh.

Physical connections and remote subscriptions can still disappear. Pinned membership therefore does not guarantee usable links or message delivery. Caches, validation, scoring, lazy gossip, fanout, direct peers, flood publishing, and optional HopWave forwarding continue under their own rules. Messages already being validated can still finish caching and forwarding after local unsubscription, following normal PubSub behavior. Enable the option and send the command to every participant whose mesh must remain fixed. A multi-Peer command is applied separately on each Peer, so it cannot create one simultaneous network-wide snapshot; a timeout or failure can leave a subset frozen. Updated Controller, Agent, and Peer images are required.

The scenario [`topology` action](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#topology-formation) also uses `meshFreeze: true` to install an explicit graph before freezing. Its vendored `ValidateMeshPlan` and `SetMeshAndFreeze` APIs validate all requested neighbors; the latter replaces one participating topic and freezes all local topic meshes atomically on the router event loop. Identical frozen memberships are idempotent, while different frozen memberships conflict. Existing scoring arithmetic and connection accounting remain active; no synthetic GRAFT/PRUNE exchange is recorded.

## HopWave

HopWave is a broadcast protocol that combines reduced forwarding with periodic propagation reinforcement based on message hops. Its scholarly reference is [Sungwook Lee and Hongtaek Ju, HopWave, APNOMS 2026](https://github.com/k-p2p-lab/kpl-v3/wiki/publications#hopwave-reference), **not yet published**. The operational details below describe KPL's current implementation.

KPL implements HopWave within its pinned GossipSub copy, retaining the score inspection patch. It changes publication recipient selection; mesh maintenance and scoring keep their existing behavior. The source revision used for the port is recorded in the patch provenance linked below. Enable it on every participating profile, including PubSub-enabled boot nodes:

```yaml
gossipsub:
  hopwave: true
  params:
    hopwaveFactor: 0.5
    hopwaveInterval: 3
    hopwaveStart: crest
```

The Peer adapter enables the vendored Go API with `WithHopwavePublish(true)`. It sets `HopwaveFactor` and `HopwaveInterval` on `GossipSubParams` and enables `HopwaveCrestStart` when `hopwaveStart` is `crest`. `WithHopwave()` enables metadata alone. Go identifiers treat `hopwave` as one word, with an initial capital where required for exported names.

The complete [HopWave scenario](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/hopwave.yaml) runs on Swarm. Validate it with `kpl scenario validate --scenario examples/hopwave.yaml`.

| Field under `gossipsub.params` | Default | Contract |
|---|---|---|
| `hopwaveFactor` | `1` | Finite fraction in `[0, 1]`. Between full waves, select `floor(eligible recipients × factor)` shuffled recipients; a positive factor selects at least one when candidates exist. Zero disables eager forwarding between full waves. |
| `hopwaveInterval` | `1` | Integer in `[1, 2147483647]`. Hop steps between full waves; independent of wall-clock time and heartbeat intervals. |
| `hopwaveStart` | `trough` | At Peer startup, choose `crest` or `trough` for the first outgoing hop of each message this Peer publishes. |

Count the publisher's first transmission as hop 1. With `hopwaveInterval: 3`, `crest` produces **C–T–T–C–T–T–C…** and `trough` produces **T–T–C–T–T–C…**. Omitting `hopwaveStart` selects `trough` in every supported scenario version. With interval 1, every hop is a Crest in either mode.

On a Crest the outgoing counter is zero and the Peer selects all eligible recipients for eager forwarding. On a Trough the outgoing counter is positive and the Peer selects recipients using the forwarding factor. Each forwarding Peer advances the received counter once and wraps it to zero at the interval, continuing the publisher's wave even when its own start setting differs. Selection includes direct peers and flood-publish targets after the existing sender/author exclusions and protocol/score/IDONTWANT rules. IWANT replies carry the outgoing counter, bypass the forwarding factor and keep the usual request eligibility and retransmission limits. Defaults `1`/`1` preserve full forwarding when enabled without tuning.

Normal publication forwarding reports `eager-push`; IWANT responses report `lazy-pull`. Outgoing copies leave subscribers, cached arrivals and queued pushes unchanged, and repeated pull replies do not accumulate the counter. Missing, negative or overflowing counters remain unknown and use full publication forwarding.

With HopWave enabled, the library removes these mutable fields from the input to default and per-topic message ID callbacks. This keeps IDs stable across forwarding, duplicate detection and IWANT lookup. The declarative `default`, `sha256` and `topic-sha256` policies already use stable fields. Disabled HopWave preserves callback inputs; custom callbacks used with mixed settings must also use stable fields.

The wire `hopCount` is a **cyclic wave counter**, so it cannot replace absolute path length in research metrics. Propagation type describes the reported last transmission, not the complete publisher-to-receiver path. Both fields are unsigned mutable reports; the payload, topic, author and sequence remain signed. KPL retains them separately in [detailed Peer logs](https://github.com/k-p2p-lab/kpl-v3/wiki/api#detailed-peer-logs), and existing reconstructed-path and eager/lazy estimates retain their definitions. Historical logs without the fields remain uninstrumented.

Protocol IDs remain GossipSub's, matching the reference fork. Unpatched signed-message verifiers do not support these wire fields. Use compatible builds along the path and a common `hopwaveInterval` when the experiment requires a fixed wave period. Custom protocol IDs can isolate instrumented experiments. Updated Controller, Agent and Peer images are required. [Patch provenance and upgrade notes](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md) identify the exact source and adaptation.

### Adaptive HopWave

In a version 5 scenario, each HopWave Peer can choose its own Trough forwarding factor for each message. Set `gossipsub.hopwave: true` and add `hopwaveAdaptive` under `gossipsub.params` in a profile or a join phase's `node`. A Wave still sends to all eligible recipients. IWANT replies use the usual lazy-pull path.

```yaml
gossipsub:
  hopwave: true
  params:
    hopwaveInterval: 3
    hopwaveFactor: 0.4
    hopwaveAdaptive:
      payloadRanges:
        - {minBytes: 1024, maxBytes: 10240, factor: 0.5}
        - {minBytes: 10240, factor: 0.7}
      retentionWindow: 60s
```

The matching range supplies `F_base`. Bounds are integer application payload bytes, with the lower bound included and the upper bound excluded. For KPL envelopes, use the decoded payload length. For raw messages, use the raw data length. In this example, 1,024–10,239 bytes get `0.5`, and 10,240 bytes (10 KiB) or more get `0.7`. For other sizes the node uses its current `hopwaveFactor` (here `0.4`). This fallback also supplies `F_base` when the policy has no size ranges.

Ranges must be disjoint and each `factor` must be finite and in `[0, 1]`. Omit `minBytes` to start at zero or `maxBytes` to leave the upper bound open. An inline range list replaces the profile's list. Use `[]` to clear inherited ranges. A join can opt out of an inherited policy by disabling HopWave or GossipSub. The ranges and observation window are configured at Peer startup.

| `retentionWindow` | Trough behavior |
|---|---|
| `0s` (default) | Apply `F_base` directly. |
| `60s` | At each heartbeat the node observes its actual local mesh by topic. For each consecutive window, let `A` be the peer IDs at its start and `B` those at its end. The first heartbeat at or after the 60-second boundary completes the window. If `A` is nonempty, use the retained fraction `R` until the next window completes. Before a complete window, or when the window starts with an empty mesh, use `F_base` directly. |

For a valid retention sample, `R = |A ∩ B| / |A|` and the Trough factor is `F = min(0.9, F_base + (1 − F_base) × (1 − R))`. If `A = {a,b}`, adding `c` retains both original neighbors and gives `R = 1`. Replacing `b` with `c` gives `R = 0.5`, raising a base factor of `0.5` to `0.75`. Losing both original neighbors gives `R = 0` and caps the factor at `0.9`. Only the node's observations for that topic enter this calculation. The scenario-wide churn parameter `C` has no role. The resulting factor feeds the existing Trough rounding and peer selection described above.

Validate and run the [two-size Swarm example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/scenario-v5-adaptive-hopwave.yaml) to compare messages before and after replacing a worker. Use `retentionWindow: 0s` for a size-only comparison. The fixed-factor HopWave pilot analyzer groups runs by their static `I/F` labels. Give adaptive runs distinct names and keep them out of fixed-factor comparisons.

#### Inspect F adjustments

In the raw result ZIP, open `events.jsonl`. During measurement, a Peer with Adaptive HopWave enabled includes `fields.hopwaveAdaptive` in its existing `measurement_checkpoint` and `measurement_stop` events. If consecutive messages receive the same F adjustment, each forwarding decision counts once. A zero count means the Peer observed no matching decisions. Older Peers and fixed-factor runs omit the object.

| Cumulative counter | What it counts within one `runId`, `nodeId`, `sessionId` |
|---|---|
| `troughDecisions` | Local Trough recipient selections, including selections of zero peers. |
| `payloadAdjustments` | The payload range changed `configuredFactor` to a different `baseFactor`. |
| `retentionAdjustments` | Retention changed `baseFactor` to a different `effectiveFactor`, including a reduction to the 0.9 cap. |
| `adjustments` | Decisions where either stage changed F. A decision counts once even if both stages changed F, their changes canceled out, or rounding produced the same peer count. |
| `omittedRecords` | Adjustments whose detail exceeded the per-interval record limit or the size limit on the topic or raw PubSub ID. These adjustments remain in the counters. |

To count adjustments across a run, sum each session’s highest reported count. If a final checkpoint or stop event is missing, the total covers only the decisions reported so far. This command reads one JSON line at a time and returns `null` when no Peer reported the object.

```sh
jq -n 'reduce (inputs | select(.fields.hopwaveAdaptive != null)) as $e
  ({}; ($e | [.runId, .nodeId, .sessionId] | @json) as $key
       | .[$key] = ([.[$key], $e.fields.hopwaveAdaptive.adjustments] | max))
  | [.[]] | add' events.jsonl
```

`records` holds the first 64 adjustments that fit since the previous queued checkpoint. Each record gives the session’s adjustment number (`adjustment`), Peer decision time (`at`), `topic`, hex `pubsubMessageId`, cyclic `hopCount`, the three factors, and `rangeMatched`. It includes `payloadBytes` when measured and `retention` when the window produced a valid fraction. `eligiblePeers` and `selectedPeers` describe the local selection before transmission. The Peer omits the detail for a decision with a topic or raw PubSub ID over 1,024 bytes. The following command prints the available records with their source sessions.

```sh
jq -c '. as $e | .fields.hopwaveAdaptive.records[]?
  | ($e | {runId, nodeId, sessionId}) + .' events.jsonl
```

## All 32 GossipSub mesh parameters

These fields live under `gossipsub.params`. Defaults below are KPL's base defaults before a node preset or profile override.

Initial heartbeat and direct-peer connection timers stop when the Peer context is canceled. Periodic direct-peer reconnects use the bounded connector queue; if it is full, remaining peers are retried on a later eligible heartbeat.

The router retains its address book until cancellation even if its event subscription fails or closes, and releases it on shutdown. A closed event stream does not trigger a polling loop.

| Field | Default | Meaning |
|---|---|---|
| `d` | 6 | Target mesh degree. |
| `dLow` | 5 | Mesh repair threshold. |
| `dHigh` | 12 | GossipSub upper mesh threshold for pruning, inbound GRAFT admission and the router’s `EnoughPeers` check. It does not set a KPL connection or discovery quota. |
| `dScore` | 4 | High-scoring peers retained during pruning. |
| `dOut` | 2 | Minimum outbound mesh connections. |
| `dLazy` | 6 | Minimum gossip recipient count. |
| `historyLength` | 5 | Message-cache history slots. |
| `historyGossip` | 3 | Recent history slots advertised through gossip. |
| `gossipFactor` | 0.25 | Fraction of eligible peers selected for gossip. |
| `gossipRetransmission` | 3 | Per-message retransmission limit in response to IWANT. |
| `heartbeatInitialDelay` | `100ms` | Delay before the first heartbeat. |
| `heartbeatInterval` | `1s` | Mesh maintenance interval. |
| `slowHeartbeatWarning` | 0.1 | Fraction of heartbeat interval used for slow-heartbeat warnings. |
| `fanoutTTL` | `1m` | Retention of inactive fanout state. |
| `prunePeers` | 16 | Maximum peer-exchange entries offered in PRUNE. Zero omits entries and preserves the backoff. |
| `pruneBackoff` | `1m` | Backoff after pruning. The sweep runs every 15 heartbeats and allows two local heartbeat intervals of slack after expiration. |
| `unsubscribeBackoff` | `10s` | PRUNE backoff after unsubscribe. |
| `connectors` | 8 | Concurrent workers shared by peer exchange (PX) and direct peers. |
| `maxPendingConnections` | 128 | Queue limit shared by PX and direct connection requests. |
| `connectionTimeout` | `30s` | Timeout for those connections. |
| `directConnectTicks` | 300 | Heartbeats between direct-peer reconnect checks. |
| `directConnectInitialDelay` | `1s` | Time before queuing the first direct connections. |
| `opportunisticGraftTicks` | 60 | Heartbeats between opportunistic graft checks. |
| `opportunisticGraftPeers` | 2 | Maximum peers selected by an opportunistic graft. Zero disables this graft. |
| `graftFloodThreshold` | `10s` | Interval used to penalize early repeated GRAFT requests. |
| `maxIHaveLength` | 5000 | Maximum IDs per outgoing IHAVE and maximum IDs requested per peer per heartbeat. Zero disables IHAVE announcements and requests based on IHAVE. |
| `maxIHaveMessages` | 10 | RPCs containing IHAVE handled per peer per heartbeat. |
| `maxIDontWantLength` | 10 | Maximum IDs per outgoing IDONTWANT list or received RPC. Zero suppresses sending and processing IDONTWANT. |
| `maxIDontWantMessages` | 1000 | RPCs containing IDONTWANT handled per peer per heartbeat. |
| `iWantFollowupTime` | `3s` | Time to fulfill an IWANT promise before a behavioral penalty. |
| `iDontWantMessageThreshold` | 1024 | Message-size threshold in bytes for generating IDONTWANT. |
| `iDontWantMessageTTL` | 3 | Heartbeats retaining incoming IDONTWANT IDs. Zero stores no IDs. Outgoing messages use the size threshold and ID count limit. |

Degree constraints include `dLow <= d <= dHigh`, `0 <= dScore <= d`, `dOut < dLow`, and `dOut <= d/2`. History requires `0 <= historyGossip <= historyLength`; `d`, `dHigh`, and `historyLength` are positive. Heartbeat interval and both tick counters are positive; other counts and durations are nonnegative. Gossip factor is finite and in `[0,1]`; slow-heartbeat warning is finite and nonnegative. Zero values can suppress activity and are not automatically replaced by defaults.

When PubSub is enabled on `boot`, its preset sets `dScore: 3`. Worker presets inherit `dLow: 5`, `dScore: 3`, `maxIHaveLength: 5500`, and `heartbeatInitialDelay: 1s` from v2. The [typed schema](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_config.go) and [default resolver](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/config.go) define the effective values.

## Peer scoring: explicitly disabled by default

Set **`gossipsub.score.enabled: true`** to install PeerScore. Omitting `score`, omitting `score.enabled`, or setting it to false disables scoring and inspection. An inactive block may preserve incomplete tuning; malformed durations, non-finite numbers, invalid CIDRs, invalid Peer IDs, and empty topic keys are still rejected. Active configurations additionally validate all relationships required by the router.

| `gossipsub.score` field | Meaning and active validation |
|---|---|
| `enabled` | Explicit opt-in; defaults to false. |
| `skipAtomicValidation` | Allow untouched score groups to remain disabled. Default false keeps the library's complete-group validation. |
| `topicScoreCap` | Nonnegative cap on the aggregate positive topic contribution; zero means uncapped. |
| `appSpecificWeight` | Finite P5 weight; either sign is allowed. Nonzero requires `appSpecificScore`. |
| `appSpecificScore.default` | Default unweighted P5 score, zero when omitted. |
| `appSpecificScore.peers` | Map from libp2p Peer ID to unweighted P5 score. An explicit zero overrides the default. Equivalent duplicate Peer IDs are rejected. |
| `ipColocationFactorWeight` | Nonpositive P6 weight; zero disables the penalty. |
| `ipColocationFactorThreshold` | At least 1 when the P6 weight is nonzero. |
| `ipColocationFactorWhitelist` | CIDR strings exempt from the colocation penalty. |
| `behaviourPenaltyWeight` | Nonpositive P7 weight; zero disables it. |
| `behaviourPenaltyThreshold` | Nonnegative penalty-counter threshold. |
| `behaviourPenaltyDecay` | Counter decay factor in `(0,1)` when P7 is enabled. |
| `decayInterval` | Counter-maintenance interval, at least `1s`. |
| `decayToZero` | Counter cutoff in `(0,1)`. |
| `retainScore` | Nonnegative disconnected-peer score retention; zero disables retention. |
| `seenMessageTTL` | Nonnegative score delivery-record retention; zero uses the library `2m` default. Distinct from `gossipsub.seenMessagesTTL`. |
| `thresholds` | Threshold block below. |
| `topics` | Map of exact joined topic names to complete TopicScore blocks below. Active score keys must name joined topics. |

P5 is calculated as the selected value multiplied by `appSpecificWeight`. The peer-specific map takes precedence over the default, and values remain fixed for that Peer instance. These are libp2p Peer IDs, not scenario node IDs, groups, or profile names. Every value and its weighted result must be finite. The callback reads an immutable in-memory map and does not make network requests.

With active selective validation, omitting the entire `decayInterval`/`decayToZero` group fills `1s`/`0.01`. Omitting the entire disabled time-in-mesh group fills a harmless `timeInMeshQuantum: 1s`. Explicit `0s` is rejected for these ticker/divisor settings. These defaults prevent crashes that the pinned library's selective validator otherwise permits; they do not turn on any scoring weight.

```yaml
gossipsub:
  topics: [kpl/default]
  score:
    enabled: true
    skipAtomicValidation: true
    appSpecificWeight: 1
    appSpecificScore:
      default: 2
    topics:
      kpl/default:
        skipAtomicValidation: true
        topicWeight: 1
        timeInMeshWeight: 0.01
        timeInMeshQuantum: 1s
        timeInMeshCap: 100
```

### All PeerScore thresholds

Under `gossipsub.score.thresholds`:

| Field | Constraint and behavior |
|---|---|
| `skipAtomicValidation` | Permit untouched threshold groups; default false. |
| `gossipThreshold` | Nonpositive score threshold for gossip propagation. |
| `publishThreshold` | At most `gossipThreshold`; suppresses flood/fanout publication below it. |
| `graylistThreshold` | At most `publishThreshold`; suppresses message processing below it. |
| `acceptPXThreshold` | Nonnegative score required to accept peer exchange. |
| `opportunisticGraftThreshold` | Nonnegative median mesh-score threshold for opportunistic grafting. |

### All TopicScore parameters

Under `gossipsub.score.topics.<joined-topic>`:

| Field | Meaning |
|---|---|
| `skipAtomicValidation` | Permit untouched score groups; default false. |
| `topicWeight` | Nonnegative multiplier for the complete topic contribution. |
| `timeInMeshWeight` | Nonnegative P1 weight; zero disables it. |
| `timeInMeshQuantum` | Positive mesh-time divisor. |
| `timeInMeshCap` | Positive cap when P1 is enabled. |
| `firstMessageDeliveriesWeight` | Nonnegative P2 weight. |
| `firstMessageDeliveriesDecay` | Factor in `(0,1)` when P2 is enabled. |
| `firstMessageDeliveriesCap` | Positive counter cap when P2 is enabled. |
| `meshMessageDeliveriesWeight` | Nonpositive P3 delivery-deficit weight. |
| `meshMessageDeliveriesDecay` | Factor in `(0,1)` when P3 is enabled. |
| `meshMessageDeliveriesThreshold` | Positive delivery target when P3 is enabled. |
| `meshMessageDeliveriesCap` | Positive counter cap when P3 is enabled. |
| `meshMessageDeliveriesActivation` | At least `1s` when P3 is enabled. |
| `meshMessageDeliveriesWindow` | Nonnegative near-first delivery accounting window. |
| `meshFailurePenaltyWeight` | Nonpositive P3b sticky mesh-failure weight. |
| `meshFailurePenaltyDecay` | Factor in `(0,1)` when P3b is enabled. |
| `invalidMessageDeliveriesWeight` | Nonpositive P4 invalid-delivery weight. |
| `invalidMessageDeliveriesDecay` | Factor in `(0,1)` for a configured P4 group, including zero weight in atomic validation. |

All floating-point score values must be finite, even for inactive weight terms. A missing topic score block leaves that topic unscored. With complete-group validation, supply a valid time-in-mesh quantum and invalid-delivery decay even when their weights are zero. The topology UI displays **Peer scores: Disabled** when scoring is off. Active score snapshots are available as `peerScores` through node/network/snapshot APIs and SSE; they are observations of the router, not fixed expected experiment outcomes.

### Score component measurements

Scoring remains opt-in (`gossipsub.score.enabled: true`). A positive `scoreInspectInterval` (default `1s` when enabled) records weighted P1–P7 contributions; `0s` disables inspection. Existing total scores remain available. P3b and the topic-cap adjustment are separate, so the decomposition can be reconciled with the total rather than hiding those effects.

| Component | Recorded contribution |
|---|---|
| P1 | Capped whole time-in-mesh quanta × time weight × topic weight; zero when outside the mesh. |
| P2 | First-message delivery counter × delivery weight × topic weight. |
| P3 | Squared delivery deficit × delivery weight × topic weight, only when the router's delivery-penalty flag is active. |
| P3b | Retained mesh-failure counter × failure weight × topic weight. |
| P4 | Squared invalid-delivery counter × invalid-message weight × topic weight. |
| P5 | Application score × application weight. |
| P6 | The router's already thresholded/quadratic IP colocation factor × its weight. |
| P7 | Squared excess over the behaviour threshold × behaviour weight. |
| Topic cap | Adjustment after summing all weighted topic contributions; zero unless the configured cap binds. |
| Total | Actual router score for the same measured pairs. |

The inspector uses the same P5 application score and P6 IP colocation factor as the router total for that snapshot. Topic terms are summed across scored topics. Zero weights produce measured zeros; missing/disabled inspection produces gaps. Retained disconnected-peer scores are included, matching the router inspector. P3 may stay active after pruning, and P3b cannot be recovered reliably from a capped total. The pinned libp2p-pubsub copy has a [score inspection extension](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md) exposing the actual activation flag, sticky counter and snapshot time. Router scoring/decay/routing arithmetic is unchanged, and out-of-order callbacks cannot overwrite newer measurements.

Each inspection emits one `peer_score` event per observing Peer with component count/mean/min/max across valid scored peers. No per-pair/topic matrix is serialized; this bounds event size rather than multiplying it by every observer/target/topic combination. Events follow existing telemetry buffering/drop reporting and local-first result storage. The node status also carries the latest `scoreSample`; the Controller records pair-count-weighted group statistics in `observations.jsonl` on its existing five-second observation cycle. The Controller omits component statistics and the paired per-target scores from both Run and observer-group observations when the inspection is older than `max(30s, 2 × inspection interval + 5s)` or more than five seconds ahead of the observation. A current status report still counts toward `reporting`. Legacy Peers that supply totals alone use status freshness. Group names identify the **observer**.

Score samples carry an inspection sequence within each Peer process, so a backwards clock-offset correction cannot make the Agent reject a newer sample or an empty snapshot. `observedAt` retains the corrected observation time for freshness and analysis; it is not forced forward to establish ordering. See the [score API fields](https://github.com/k-p2p-lab/kpl-v3/wiki/api#score-components).

**Saved Results → Metrics → GossipSub → Peer Scores** adds a separate graph for each component, P3b, cap adjustment and the matching measured total. Existing overall score graphs remain. Group lines use measured pair counts, not equal weight per observer. Repetition graphs use equal run weight and the existing sample-SD shading. Graphs can be exported through the existing image controls; run ZIPs retain events and observations. These fields cannot be reconstructed for old recordings that contain only totals. Updated Controller, Agent and Peer builds are required.

## PeerGater: all 11 parameters

A `gossipsub.peerGater` block installs the validation-load gate; omit the block to leave it off. It is independent of PeerScore. Defaults come from the pinned library's `DefaultPeerGaterParams`.

| Field | Default / constraint |
|---|---|
| `threshold` | 0.33; finite and positive throttled/validated-message ratio threshold. |
| `globalDecay` | `ScoreParameterDecay(2m)`; finite factor in `(0,1)`. |
| `sourceDecay` | `ScoreParameterDecay(1h)`; finite factor in `(0,1)` for per-IP statistics. |
| `decayInterval` | `1s`; at least `1s`. |
| `decayToZero` | 0.01; finite factor in `(0,1)`. |
| `retainStats` | `6h`; nonnegative, zero disables retention. |
| `quiet` | `1m`; at least `1s` without throttling before the gate turns off. |
| `duplicateWeight` | 0.125; finite and positive. |
| `ignoreWeight` | 1; finite and at least 1. |
| `rejectWeight` | 16; finite and at least 1. |
| `topicDeliveryWeights` | Topic-to-weight map; finite positive values. |

## Filters, topics, and protocol selection

| Path under `gossipsub` | Configuration and behavior |
|---|---|
| `topicOptions.<topic>` | `messageId`, `subscriptionBufferSize`, and `validator`. Keys must name joined topics. Topic message ID and buffer settings override the global settings; buffers require subscribe mode. |
| `peerFilter` | Peer-ID lists `allow`, `deny`, and `topics.<topic>.allow/deny`. Global and topic allow restrictions both apply; either deny list takes precedence. Empty allow lists impose no allow restriction. |
| `directPeers` | Transport multiaddresses ending in `/p2p/<Peer ID>` for GossipSub direct peers. The addresses must be reachable from Peer containers; configure both ends of a direct-peer relationship symmetrically. |
| `subscriptionFilter` | Topic `allowlist` or regular-expression `pattern`, plus optional positive `maxSubscriptions` per incoming subscription RPC. The configured local topics must pass the filter. |
| `blacklist` | Initial Peer-ID list `peers`; omitted `ttl` makes entries permanent for the Peer instance. With a positive TTL, Add/Contains also sweep expired entries for other IDs, at most once per `min(ttl, 1m)` interval. No background cleanup worker is needed. |
| `protocols` | Ordered list of `{id, features}`. IDs are unique slash-prefixed strings. Features are `mesh`, `px`, `idontwant`, or exclusive `none`; PX/IDONTWANT require mesh. |
| `protocolMatch` | `exact` (default) or `prefix`. Prefix matching requires an explicit protocol list; the longest matching prefix supplies capabilities. |

An omitted feature list uses the library's feature mapping for a known protocol ID. A custom ID with no declared features has no mesh features. Peers in the same experiment must use compatible wire protocols and message ID policies.

### Message validators and RPC inspector

`defaultValidators` is a list of common validators; `topicOptions.<topic>.validator` adds that topic's validator. All supplied validators participate in validation. Each validator supports:

| Field | Meaning |
|---|---|
| `result` | Result after checks pass: `accept` (default), `reject`, or `ignore`. |
| `failureResult` | Failed checks return `reject` (default) or `ignore`. Rejection contributes to invalid-message scoring; ignoring does not mean delivery. |
| `minBytes`, `maxBytes` | Nonnegative bounds on PubSub message data, with minimum no greater than maximum. Envelope data includes its encoding overhead. |
| `pattern` | Go regular expression matched against message data. |
| `format` | `any` (default), `json`, or KPL `envelope`; envelope validation checks required ID, run, publisher, and positive timestamp fields. |
| `delay` | Nonnegative synthetic validation delay; canceled work returns ignore. |
| `timeout` | Nonnegative validator timeout; `0s` uses the library's no-timeout behavior. |
| `concurrency` | Positive per-validator concurrency limit; library default 1024. |
| `inline` | Execute synchronously in the validation path; default false. |
| `basicSeqno` | Default false. True uses the library's basic sequence-number validator with an in-memory nonce store; requires the default/strict-sign policy. Old/repeated sequences are ignored; malformed sequences use `failureResult`. |
| `useValidatorData` | Allow process-local `ValidatorData.result` to choose accept/reject/ignore after content checks. |

`rpcInspector` inspects incoming RPC envelopes. Optional nonnegative `maxMessages`, `maxSubscriptions`, `maxControlEntries`, `maxMessageIds`, and `maxBytes` reject envelopes exceeding their limits; zero is an actual zero limit. `rejectPeers` rejects named sender Peer IDs. Control entries count IHAVE, IWANT, GRAFT, PRUNE, and IDONTWANT protobuf entries; message-ID counts sum IHAVE/IWANT/IDONTWANT references. Byte limits use protobuf serialized RPC size.

### Discovery, authors, and publication

Omitting `gossipsub.discovery` or setting `mode: none` leaves topic discovery off. Use `discovery: {mode: controller}` to supply Controller candidates to libp2p. An explicitly present `{}` also selects `controller`. Mode `routing` uses Kademlia and prefixes the namespace with the run ID. It requires Kademlia with providers and provider storage enabled. [Initial bootstrap](https://github.com/k-p2p-lab/kpl-v3/wiki/topology#bootstrap-and-topic-discovery) runs independently.

With discovery enabled, [libp2p PubSub](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/discovery.go) checks each joined topic about once a second. It may repeat a lookup while the router’s `EnoughPeers(topic, 0)` returns false. For example, four GossipSub peers sharing a topic can each have at most three mesh neighbors, below the default `dLow` of five. Lookups can continue even when all four are connected. `limit` bounds the number of candidates per lookup. The connector applies backoff to connection attempts separately.

`discovery.ttl` is a positive advertisement TTL and `limit` is a positive requested result limit. For Controller discovery, TTL controls renewal of the no-op advertisement callback; Controller liveness still follows Agent reports. An optional `connector` configures exponential connection backoff:

| Connector field | Default when the connector block exists |
|---|---|
| `cacheSize` | 100; positive. |
| `dialTimeout` | `2m`; positive. |
| `minBackoff`, `maxBackoff` | `10s`, `1h`; positive and minimum no greater than maximum. |
| `timeUnit` | `1s`; positive. |
| `base` | 5; finite and greater than 1. |
| `offset` | `0s`; nonnegative. |
| `jitter` | `full` or `none`; default full. |
| `seed` | 1; integer seed for backoff jitter. |

Without a connector block, libp2p supplies its connector defaults. Routing discovery is affected by DHT admission, storage, provider, and refresh settings.

`author` selects the PubSub author independently of the Peer transport identity. Fields are `peerId`, base64 libp2p-marshaled `privateKey`, or `noAuthor`. A supplied Peer ID must match the private key; a signed author supplied only by ID needs its key in the host peerstore. `noAuthor: true` conflicts with the other fields, requires an unsigned signature policy, and requires a content-based message ID on every topic. Explicit private keys are part of saved scenario inputs and downloadable archives; use experiment keys.

`publish` configures each application publication:

| Field | Behavior |
|---|---|
| `readinessMinPeers` | Nonnegative minimum `pubsub.ListPeers(topic)` count, checked before generating payloads and timestamps. This is a known remote topic-peer count, not an upstream `MinTopicSize` mesh predicate or convergence guarantee. |
| `readinessTimeout` | Optional positive duration up to `10s`. Requires `readinessMinPeers`. The limit includes waiting for the router to count connected topic peers and stays within the overall publish request deadline. |
| `local` | Default false. When true, publish only within this process and skip remote readiness. Both session and research metrics exclude it from remote delivery calculations. |
| `validatorData` | Process-local map; supported `result` values are accept/reject/ignore and require a validator with `useValidatorData`. It is not serialized onto the P2P wire. |
| `author` | Per-publication author override using the same identity fields; requires a private key and a signing policy, and cannot use `noAuthor` or be combined with `local: true`. |

## Kademlia options

All fields below are under `kademlia`; they are applied when Kademlia is enabled. The library's datastore and provider interfaces are exposed through the named policies below.

| Field or group | Meaning |
|---|---|
| `enabled`, `mode` | Enabled by default; mode is `server` by default, or `client`, `auto`, `auto-server`. |
| `protocolPrefix` | Default `/k-p2p-lab/v3`; prefix for the DHT protocol. |
| `protocolId` | Exact V1 protocol override; mutually exclusive with prefix and extension. |
| `protocolExtension` | Extension appended to the prefix. |
| `bucketSize` | Positive bucket capacity; KPL default 20. |
| `concurrency` | Positive lookup parallelism. |
| `resiliency` | Nonnegative lookup resiliency. |
| `lookupCheckConcurrency` | Positive concurrent routing-table admission checks. |
| `routingTableLatencyTolerance` | Nonnegative peer latency admission threshold. The pinned upstream v0.31.0 accepts this option but constructs its routing table with a fixed `1m` threshold, so configured overrides have no effect. The field remains for configuration compatibility. |
| `routingTableRefreshPeriod` | Positive automatic routing-table refresh period. |
| `routingTableRefreshTimeout` | Positive timeout for refresh queries. |
| `maxRecordAge` | Nonnegative maximum value-record age. |
| `disableAutoRefresh`, `disableProviders`, `disableValues` | Explicit switches for these DHT facilities. |
| `optimisticProvide`, `optimisticProvideJobsPoolSize` | Enable optimistic providing and set its positive background-job pool size. |
| `bootstrapTimeout`, `bootstrapRetryInterval` | KPL's initial transport bootstrap budget and retry interval, default `60s` and `1s`; both positive. |
| `bootstrapSource`, `bootstrapPeers` | DHT bootstrap source: `none`, `static`, or `controller`. Static peers require transport `/p2p/<Peer ID>` multiaddresses; the controller source reads run-scoped bootstrap peers. This controls DHT recovery bootstrap separately from KPL's initial transport bootstrap. |
| `queryFilter`, `routingTableFilter`, `addressFilter` | Each contains `policy`, `allowCIDRs`, and `denyCIDRs`; details below. |
| `routingTableDiversity` | `enabled`, positive `maxPerCpl`, and positive `maxForTable`. An existing block defaults enabled; omitted limits use the pinned library's diversity defaults. |
| `datastore` | `memory` (default behavior) or `null`. Memory is per Peer and is lost when its container stops; null discards records. |
| `validator` | `mode: default` retains built-in `pk`/`ipns` validators and can add namespaces; `mode: namespaced` supplies the complete namespace map. `namespaces.<name>` selects `public-key`, `ipns`, `bytes`, or `reject`. |
| `providerStore` | `mode: manager` (default behavior) or `null`. Manager accepts positive `cleanupInterval` and `cacheSize`; null discards provider records and cannot use those tunings. |
| `requestHook` | `none` (default) or `log` for inbound DHT request INFO logs. |

Filter policies are `all` (empty/default), `public`, `private`, and `non-loopback`. Query/routing-table public/private policies use the corresponding library filters; notably, the library's private query policy accepts any nonempty address set. Use CIDR constraints for exact experiment ranges. Address filtering applies per address. A deny CIDR on any address rejects a whole query/routing-table candidate; allow lists require at least one matching IP. `non-loopback` requires a non-loopback global-unicast IP, including private unicast addresses.

An omitted DHT bootstrap source retains the library option default; it does not replace KPL's initial Controller bootstrap. An explicit empty static list or `none` supplies no DHT recovery bootstrap peers. The `public-key` policy is restricted to the `pk` namespace, and `ipns` to the `ipns` namespace. The `bytes` record validator accepts opaque values and selects the lexicographically greatest candidate; `reject` rejects all records. These policies configure protocol behavior and do not add scenario DHT Put/Get/Provide actions.

The standard `/ipfs` namespace, including exact `protocolId: /ipfs/kad/1.0.0`, keeps upstream constraints: bucket size 20, values/providers enabled, and only standard `pk`/`ipns` validators. A custom experiment prefix or exact protocol ID allows different policies. For a custom exact ID, KPL also sets an internal validation prefix so upstream default-namespace checks do not reject its tuning; the configured exact wire ID remains unchanged. Public-address filtering can exclude Swarm's private overlay addresses; choose filters that match the intended experiment network.

## Source boundaries

The schema is split across [common node configuration](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/config.go), [GossipSub parameters](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_config.go), [PubSub policies](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_policies.go), [scoring](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/score_config.go), and [Kademlia policies](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/kademlia_config.go). Runtime adapters live in matching `internal/peer` files.


Scalar struct fields are covered by the typed schema. Library options that accept Go functions or interfaces use the named policies described here. Arbitrary score functions, validators, stores, discovery providers, feature tests, tracer implementations, request hooks, and Kademlia `WithCustomMessageSender` implementations require a code extension; YAML does not execute Go or load arbitrary implementations. KPL retains its telemetry tracers and Peer network isolation so protocol options remain observable within the experiment system.

## Worker attack options

Schema version 4 adds per-worker receive, connection and control-message policies outside the normal protocol configuration. See [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks) for the canonical fields and measurements. Scoring remains a separate defender option.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko).
