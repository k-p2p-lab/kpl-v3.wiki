# Worker Attacks

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) · [Scenario reference](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference)

Scenario schema **version 4** adds per-worker GossipSub attack options. They are independent of the application's v3 release name. Static sinks and probabilistic message loss use the same `sink` option. Connection acquisition, message selection and control-message behavior remain separate so an enabled policy is not mistaken for a successful eclipse.

## Configure a worker

```yaml
version: 4
name: Probabilistic sink
seed: 42
profiles:
  attacker:
    type: worker
    sink:
      enabled: true
      probability: 0.3
    gossipsub:
      topics: [blocks]
phases:
  - {action: join, group: attackers, role: worker, profile: attacker, count: 2}
  - {action: stop-all}
```

This minimal example shows option placement. The [complete examples](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples/attacks) add honest populations, publishing, observation windows and cleanup. Scoring remains an explicit, independent defender configuration; these examples do not claim to reproduce a historical benchmark or prove attack success.

In the executable examples, `publish.count` selects publishers; it is not a total message count. `repeat` repeats the phase. The ordinary eight-publisher examples use `count: 8` and `repeat: 15` for 120 publication attempts; publish-load uses two publishers and 2,500 repeats for 5,000 attempts. The 1-second interval applies within each round, so Covert Flash has a nominal 105-second publication window covering its 30–90-second attack window. Request latency and actual readiness affect timing and completion; this is not an achieved-delivery guarantee.

Options are peers of `gossipsub`, `libp2p`, `kademlia` and `network` in a profile or a join's `node` block. Attack fields in the `node` block of a non-join phase are rejected, including disabled declarations; runtime changes belong in `schedule.changes[].set`. They are not phase-level fields or new node types. `type: worker` retains its existing `full` alias. Active attack options require `role: worker` and enabled GossipSub; receive suppression/delay also requires subscribe or relay mode. Inactive templates may be retained.

| Rule | Contract |
| --- | --- |
| Activation | Every attack's `enabled` defaults to **false**. Other fields never activate it implicitly. Boolean `sink: true`/`false` shorthand is unsupported. |
| Probability | Finite number in `[0,1]`, default **1**. An enabled sink with 1 drops all eligible messages; a value between 0 and 1 drops probabilistically; 0 performs no attack drops. |
| Overlays | Built-in type → profile → inline `node`, merging explicitly supplied attack fields. False and zero override inherited values. Arrays replace; empty filter arrays remove that restriction. |
| Validation | Invalid declared values and unknown fields are rejected, including inactive probabilities. Cross-field requirements use the effective configuration. Attack fields require version 4 even when disabled. Versions 1–3 keep their contracts. |
| Seed | Decisions hash the actual per-peer seed, actor ID, attack name, topic and PubSub message ID. IWANT decisions also include the requester; forwarding includes the recipient across all paths. Same inputs give the same result; complete distributed runs are not promised identical message IDs or timing. |

The [typed model](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/attacks.go) and [scenario parser](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/scenario/scenario.go) are authoritative. The [JSON Schema projection](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/scenario-v4-attack-options.schema.json) describes attack options and runtime patches, not the entire scenario. Identity resolution, effective configuration, role/router, Go integer/duration limits and generation checks also require the Go validator.

## Receive policies

Receive policies act on remote GossipSub **data**, including data returned by IWANT. They exclude local publications, HTTP/telemetry, Kademlia and subscription/control messages. Signature-policy checks and seen-ID admission precede attack selection; application validation, local delivery and router caching follow it. A deliberate drop uses ignore semantics, not invalid-message rejection against its sender.

Censorship runs first, then sink on survivors, then message delay on remaining messages. Counters are conditional on reaching that stage. Normal validation rejection, validation overload and actual transport loss remain distinct. An allowed policy decision is not evidence of forwarding or remote delivery.

Messages already admitted to the seen cache are not re-decided on each duplicate or policy change. Normal seen-cache expiration or Peer recreation can create another processing opportunity. Probability means an expected fraction, not an exact quota in a finite batch.

| Option | Fields and defaults |
| --- | --- |
| `sink` | `enabled: false`, `probability: 1`; applies to all eligible remote data. |
| `censorship` | `enabled: false`, `probability: 1`, optional `topics` and `publishers`. Enabled censorship requires at least one nonempty restriction. |
| `messageDelay` | `enabled: false`, `probability: 1`; positive `delay` required when enabled. `maxPendingMessages: 1024`, `maxPendingBytes: 16777216`. Limits must be positive. |

```yaml
censorship:
  enabled: true
  probability: 1
  topics: [blocks]
  publishers:
    groups: [victim-publishers]
```

Omitting publishers attacks all authors in the selected topics; omitting topics attacks the selected authors in all participating topics. Unrestricted censorship is rejected: use sink. The payload's JSON `publisher` field is not an author selector.

Delay uses bounded asynchronous work, preserving control-loop responsiveness. Either queue limit being exceeded drops the new delay-selected message and records overflow separately. Canceled queued work is counted during shutdown. Shutdown attempts to drain delayed work and in-progress routing callbacks before the final snapshot; the final event reports whether this barrier completed. Released messages re-enter the bounded normal validation queue and respect `validateWorkers`; queue pressure can reject them separately before application validation. Queue saturation after delay release is reported as validation throttling, retiring score and connection-tag tracking without an invalid-message penalty. Delay limits account for pending data bytes, with message count bounding per-message overhead. Construction-time queue settings are immutable during a run. Already queued messages retain their selected delay when the policy is disabled; cancellation still drops pending work. Sampled delay selection/overflow/cancellation traces retain the selecting policy revision across later changes.

## Select targets and authors

A selector contains optional `groups`, `nodeIds` and `peerIds` arrays. Values within an array are OR; nonempty arrays are AND. Topics and publisher restrictions are also AND. Filters are exact, and an unresolved target never broadens to all peers.

- `publishers.peerIds` refers to signed wire `From`, including configured alternate publishing identities.
- Connection/control/forwarding/invalid-message `targets.peerIds` refers to transport Peer IDs. If group/Node filters select only some records sharing one transport ID, the target is ambiguous: skip it and count `unknown`, including for connection acquisition. If all aliases are selected, connection acquisition combines addresses from their ready records into one distinct-transport dial.
- Group and Node ID publisher selections resolve through the Controller's configured signing-identity registry. Publisher selection requires strict-sign (including its default). Anonymous targeted publishers and selections that distinguish only some nodes sharing the same signing ID are rejected when resolved. Runtime preparation checks resolved identities before activation; later ambiguous identities stop that Peer with an error.
- Group references must name joins in the same scenario generation, including future joins. A declared group not yet present waits for candidates. ID selectors may be resolved later at runtime.

The [internal registry API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#attack-target-registry) is scoped to the live requester's run and generation. With automatic network reset, Peers fetch this registry through the experiment gateway's authenticated `GET /controller/api/v1/attack-targets` route. Retained terminal identities can match late messages, but only ready candidates with addresses and online Agents are dialable. A single registry response cache is bounded to 50,000 identities and 8 MiB, refreshed at most once per second. Attack Peers refresh once per second; a fetched snapshot expires after five seconds. Periodic refresh and runtime preparation use a serialized, cancellable fetch path so a delayed response cannot overwrite a newer snapshot. Unknown author/transport selections are skipped and counted, never inferred from payload headers. Registry failures are separately counted. These resolution gaps matter when interpreting delivery during joins, failures or control-network impairment.

## Connection and control policies

| Option | Fields and behavior |
| --- | --- |
| `connectionAttack` | Default disabled. Requires nonempty `targets`; `targetConnections: 8`, `retryInterval: 1s`, both positive. Desired number of distinct target Peers per attacker, not duplicate connections or guaranteed mesh members. |
| `graftFlood` | Default disabled. Requires explicit configured `topics`; optional targets. `interval: 1s`, `graftsPerPeer: 1`, `respectBackoff: false`. Counts range from 1 to 65,536. |
| `ihaveSpam` | Default disabled. Requires explicit configured topics; optional targets. `interval: 1s`, `idsPerRPC: 100`, `rpcsPerPeer: 1`; both counts range from 1 to 65,536. Advertises IDs not in the local message cache. |
| `iwantWithholding` | Default disabled, `probability: 1`; optional topics and requester targets. Withholds individual otherwise eligible cached IWANT response messages. |

Connection attack adds target-directed dials alongside ordinary discovery. It excludes self, counts established target connections and respects the total libp2p hard cap; a configured goal above a positive hard cap is rejected. Fewer candidates means fewer connections. Later rounds continue through eligible candidates so an unreachable early candidate cannot permanently starve later targets. Each round has at most eight concurrent dials and a five-second cancellation deadline. Other normal connections are not forcibly removed. Candidate/connected observations are sums over rounds, not instantaneous gauges or counts of unique peers over the whole run.

GRAFT/IHAVE policies use existing PubSub transports and finite outbound queues, with normal maximum RPC size and fragmentation. They do not create connections, install local mesh membership, or retry dropped attack controls. Each round uses a five-second cancellation deadline, checked during collision handling, fragmentation and queue admission. Large attack batches preserve normal fragment boundaries without repeatedly rescanning a growing message. Late work does not promise the configured generation rate. GRAFT backoff is checked only when requested; mesh freeze still suppresses injected GRAFT entries. IHAVE cache collisions are regenerated. The receiver's limits and scoring still apply.

IWANT withholding preserves cache contents, normal IHAVE advertisement and eager forwarding. Missing cache entries and responses already disallowed by score, peer filters or request limits are not counted as eligible policy responses. Duplicate IDs in one RPC count once; eligible later requests remain separate response opportunities. Withholding decision traces identify the requester as the remote peer. Combining it with a full sink can eliminate cached messages and therefore the response opportunities being measured.

## Forwarding suppression and invalid wire data

`forwarding` accepts `enabled: false`, `probability: 1`, optional `topics` and recipient `targets`. It accepts and caches valid remote messages and preserves local subscription delivery, then suppresses selected recipients' eager/direct/fanout data, cached IHAVE advertisements and eligible IWANT responses. Locally originated publications remain exempt. Each message/recipient pair uses the same deterministic decision across those paths; retries and lazy pull do not repeat the probability draw. Counts are forwarding opportunities, not unique messages. An unresolved recipient passes through and increments `unknown`. It does not disconnect neighbors or change their subscriptions. Filters run when RPC fragments enter the queue; an already queued RPC is not recalled by a later policy change. Cache expiry and normal retransmission limits still apply.

```yaml
forwarding:
  enabled: true
  probability: 1
  topics: [blocks]
  targets: {groups: [honest]}
```

`invalidMessage` generates deliberately invalid wire data on existing topic transports. Fields are `enabled: false`, explicit nonempty `topics` when active, optional transport `targets`, `interval: 1s`, `messagesPerPeer: 1` (1–1,024), `mode: invalid-signature`, and `payloadSize: 256` (1–1,048,576). Each round uses a five-second cancellation deadline and finite, nonblocking outbound queues without retrying drops. No new connection is dialed. Local `allowPublish: false` and application validators do not block this explicit injection interface.

- `invalid-signature` creates a host-signed data message with a unique attack sequence and corrupts its signature. `payloadSize` controls data bytes; a complete RPC exceeding the configured RPC limit is dropped. The receiver's actual signature policy determines rejection. This policy uses the host identity independently of alternate application publishing authors.
- `malformed-protobuf` writes a valid length prefix and a single byte with illegal protobuf wire type 7. `payloadSize` has no effect in this mode. The receiver resets that inbound PubSub stream; subsequent connectivity follows normal reconnection. It is not an oversized-frame or memory-exhaustion generator. No message-level rejection or P4 score event is fabricated for a frame the receiver cannot decode.

These injections never enter the attacker's local message cache or normal application publication count. `generatedMessages`, queue admission/drop, missing transports, generation errors and cancellation uncertainty are attack counters; admission does not prove remote receipt, rejection or a score penalty. They are distinct from the existing raw-data/envelope-validator application-invalid example. See the [invalid-signature](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/invalid-signature.yaml), [malformed-protobuf](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/malformed-protobuf.yaml), and [forwarding](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/forwarding-suppression.yaml) scenarios. Normal topology may provide alternate honest paths, so enabling forwarding suppression does not guarantee network-wide loss.

## Compose named attack experiments

| Experiment | Composition |
| --- | --- |
| Static sink / degradation | Same sink option with probability 1 / a value between 0 and 1. |
| Selective censorship | Censorship with topics and/or signed author selectors. |
| Covert Flash | Initially disabled sink/censorship, then schedule activation on the same Peer identity and session. Defender scoring and warm-up traffic are explicit. |
| Sybil / Eclipse | Additional worker containers through `join.count`, target connection acquisition and sink/censorship, optionally repeated GRAFT. Measure achieved connection and mesh occupancy. |
| Cold Boot | Start honest and attacker join jobs in the same formation period and wait for both jobs and readiness. |
| Attack at Dawn | Start attackers, wait, then admit honest workers. Discovery and actual joining times are experimental inputs. |
| Publish load / invalid application data | Existing publish count/interval/parallelism; raw data with honest envelope validators for the latter. This does not synthesize malformed protobufs or broken signatures. |

IP collocation is an observed deployment condition, not an automatic boolean attack mode. Same-Agent placement does not imply identical remote IPs. Direct peers and frozen topology also change defense behavior: use them for isolated path checks, and distinguish those checks from adaptive mesh/scoring experiments.

## Runtime changes

Version 4 extends existing `schedule.changes[].set` with `sink`, `censorship`, `messageDelay` and `forwarding`, each containing only `enabled` and/or `probability`. Empty patches are rejected. Any attack runtime patch requires an enabled GossipSub runtime, including a patch that disables an option. Filters, delay duration/limits, connection and control generation settings remain construction-time fields.

```yaml
- action: schedule
  group: attackers
  job: attack-window
  await: false
  schedule:
    reference: phase-start
    changes:
      - after: 30s
        set: {sink: {enabled: true, probability: 1}}
      - after: 90s
        set: {sink: {enabled: false}}
```

Use publishing/background jobs to overlap the attack window, as in the [Covert Flash example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/covert-flash.yaml). The existing prepare/apply, revision, acknowledgment, partial-failure and generation-fence contracts remain. Successful patches also affect later matching joins. Deadlines request changes; per-peer actual application times are evidence of when they happened. No global simultaneous switch is promised. See [profile schedules](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference#profile-schedules).

## Observe and preserve evidence

`attack_stats` events contain cumulative per-policy `counters`, effective `options`, per-peer `seed`, policy `revision`, and `final`. They are emitted when changed, at most once per second in normal operation, and after canceled policy work drains at shutdown. `attack_decision` traces are sampled at eight events per second per Peer, include PubSub message ID, original author, topic, decision and revision, and have `sampled: true`. They are not a complete decision log. Normal telemetry capacity/quality reporting still applies. Configured policy counters in a constructed GossipSub attack runtime start at measured zero and remain cumulative across policy changes; absent historical policy data is not synthesized as zero.

| Counter family | Meaning |
| --- | --- |
| Sink / censorship | `considered`, `dropped`; censorship also records unresolved selections as `unknown`. |
| Delay | `considered`, `selected`, `queued`, `released`, `overflow`, `canceled`, `dropped`. Queue loss/cancellation differs from probability selection. |
| IWANT | `considered`, `withheld`, `unknown`; eligible individual response messages. |
| Connection | Rounds, candidate/connected observations, dial attempts/success/failure; desired goal remains in options. |
| Control generation | Generated GRAFT entries or IHAVE RPCs/IDs, `queuedRPCs`/`droppedRPCs` as actual fragments, `suppressedGrafts` as logical entries, `skippedRequests` for unavailable transports, and `sendUncertain` for canceled/failed commands. Queue admission is not wire or remote delivery. |
| Forwarding | `publishConsidered`/`publishWithheld`, `ihaveConsidered`/`ihaveWithheld`, and `unknown`; per-recipient opportunities. IWANT data is a publish opportunity after the separate IWANT filter. |
| Invalid wire data | `generatedMessages`, `queuedRPCs`, `droppedRPCs`, `skippedRequests`, `generationErrors`, `sendUncertain`, `unknown`; no synthetic application publication. |
| Registry | Fetch failures; selected policies also record unknown identity decisions. |

A final `attack_stats` event includes `policyDrainComplete`. True means local delayed decisions and routing callbacks drained before this snapshot. False adds `drainError`; its counters are the last observation and may still change after the timeout. This flag does not prove telemetry delivery or complete experiment coverage. Periodic events omit it, and absence in older final events leaves drain completion unknown.

Node metadata exposes `attackOptions`, `attackStats`, `attackStatsObservedAt`, `attackRevision` and, when fetched, `attackRegistryObservedAt`. `pubsubAuthorId`/`pubsubAuthorMode` preserve public signing identity. The Agent preserves complete attack observations with their own revision and observation time; older revisions or non-newer times at the same revision cannot replace them. Incomplete or absent legacy observations do not relabel existing counters as fresh. Public signing identity is preserved independently, including explicit anonymous identity. Terminal heartbeat projections retain these fields; the final event stream is the authoritative record of the last observed counters; `policyDrainComplete` reports whether local policy work had settled. Metadata observation timestamps use the Peer wall clock; event timestamps retain the standard telemetry clock/quality fields. When synchronization is valid, `attack_stats` and `attack_decision` include `clockBasis`, `clockOffsetMs`, and `clockUncertaintyMs`; expired or missing synchronization does not claim this quality. No private signing keys are added to this metadata.

Preserve the existing [session-window-v1 reachability, bounds and coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics). Compare honest receiver groups separately from the original all-subscriber result, since attacker subscriptions can be expected to ignore delivery. A working sink need not reduce honest delivery if other paths succeed. Distinguish policy correctness, achieved attack placement, network harm and observation completeness.

## Development and deployment

[Peer policy and lifecycle](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/attacks.go), [connection/control generators](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/attack_network.go), [model](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/attacks.go) and [PubSub patch notes](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md) define implementation boundaries. Local regression paths can use direct peers to establish a deterministic relay chain; that is not a Swarm resilience result. Run the [development checks](https://github.com/k-p2p-lab/kpl-v3/wiki/development), including race and patched PubSub tests. Controller, Agent and Peer images must be rebuilt and deployed together for v4 fields and runtime acknowledgments.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks_ko).
