# K-P2PLab v3

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

This wiki describes the runnable [v3 implementation](https://github.com/k-p2p-lab/kpl-v3), deployment, configuration, and version-specific behavior. For project-wide context, see [project overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview).

K-P2PLab v3 runs configurable libp2p Kademlia and PubSub experiments on Docker Swarm across one or more Linux hosts. The Controller schedules scenarios and serves the web Dashboard; Agents create and manage Peer containers through the local Docker daemon. Docker Swarm starts one Agent per selected host, and each Peer has its own container and network namespace. Prometheus/Grafana expose collected telemetry, and the Controller retains downloadable run results.

English is the default language for code, the UI, and documentation. Korean wiki pages use the matching `_ko` suffix.

## Core features

- Version 1 through 4 YAML scenarios with joins, leaves, readiness barriers, publishing, repeated phases, background jobs, and seeded distributions
- Kademlia configuration and selectable GossipSub, FloodSub, and RandomSub routers
- Isolated Peer containers with per-Peer delay, jitter, loss, duplication, corruption, reordering, and bandwidth controls
- Docker Swarm deployment with per-Agent capacity overrides and proportional Peer placement on one or more nodes
- Live Kademlia, GossipSub GRAFT, and transport topology with Agent sectors and topic filters
- Churn-aware delivery, latency, duplicate, coverage, and observation-quality metrics
- Reusable scenario library, repeat runs with continuation/retry, persisted results, ZIP export, and deletion
- Background analysis for individual runs and equal-run repetition averages, v2 research comparisons, bandwidth images and PNG/CSV/ZIP downloads
- Measured libp2p stream throughput and cumulative bytes by protocol, with collection-quality indicators

## Prerequisites

- Linux with rootful Docker Engine in an active Swarm; the supplied deployment does not support userns-remap
- `NET_ADMIN` and the kernel `sch_prio`, `sch_netem`, `cls_u32`, and optional `sch_tbf` modules for network conditions
- The `kpl` operator binary; Go 1.25 or later to build it or develop outside Docker
- An active Swarm manager and an image registry reachable and trusted by every selected node

See the [Swarm deployment guide](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) for host preparation, permissions, remote access, storage, and safe shutdown.

A fixed scenario seed repeats distribution inputs, but does not make execution timing, generated payloads, Peer identities, or protocol outcomes deterministic.

## Swarm quick start

Build the `cmd/kpl-master` operator in the same checkout following the [development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development#build-and-validate-on-linux), then run these commands from the **`kpl-v3` source repository root** on the active manager. Use `kpl --repo /path/to/kpl-v3 swarm ...` from another directory. Replace the image reference with a registry accessible to every node.

```sh
kpl config init KPL_IMAGE=registry.example.com/kpl-v3:latest KPL_AGENT_CAPACITY=20 KPL_MIN_AGENTS=2
kpl image publish
kpl swarm deploy --workers
kpl swarm status
kpl swarm access
kpl config credentials
kpl scenario show
```

Use `--all` instead of `--workers` when the manager must also run an Agent. For a single-node Swarm, set `KPL_MIN_AGENTS=1` during `config init` and deploy with `--all`. Open the Controller URL printed by `access`, log in with the `KPL_USER`/`KPL_PASSWORD` shown by `config credentials`, then paste the scenario printed by `scenario show`. `access` also lists the metrics URL on every selected Agent node. Allow TCP `KPL_AGENT_METRICS_PORT` (default `9091`) from the control node and, when operators open those links directly, from their trusted management network. The helper resolves and pins the current image digest during deployment, so tag updates do not require manual SHA edits. Read the [complete Swarm workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) before operating or removing a production cluster.

For a monitoring example, run [`examples/monitoring.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/monitoring.yaml). Follow [monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) and [saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) to select the run in Grafana and download its event log and derived metrics. Saved run files remain downloadable after Controller restarts; live execution and counters are not restored from those files. Remove services with `kpl swarm remove`, including when tasks are unhealthy. This deletes services directly without verifying standalone Peer cleanup; finish/cancel runs and download results first for a planned shutdown.

## Documentation

Use the **[complete documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index)** for task-based reading paths and every guide. Project concepts, research design, and publications are also in this wiki.

| Start here | Guides |
| --- | --- |
| Deploy and configure | [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment), [Agent capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) |
| Run and recover | [Scenarios](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library), [execution, stop, and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) |
| Observe and retain | [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard), [monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring), [results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) |
| Analyze | [Metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics), [figures and comparison](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) |
| Integrate and develop | [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api), [architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture), [development](https://github.com/k-p2p-lab/kpl-v3/wiki/development) |

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started_ko).
