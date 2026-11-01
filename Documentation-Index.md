# K-P2PLab v3 Documentation

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Repository and quick start](https://github.com/k-p2p-lab/kpl-v3/wiki/Getting-Started) · [Concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts) · [Documentation policy](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Guide)

This is the task map for v3 within the unified wiki. Project concepts, research design, and publications have separate pages here; this index covers commands, UI procedures, schemas, formulas, and operational limits.

## Reading paths

- **First deployment:** [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/Swarm-Deployment) → [Agent capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity) → [run an experiment](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments) → [save results](https://github.com/k-p2p-lab/kpl-v3/wiki/Results).
- **Design an experiment:** [scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Library) → [scenario reference](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Reference) → [protocol options](https://github.com/k-p2p-lab/kpl-v3/wiki/Protocol-Options) → [worked examples](#worked-experiments).
- **Failed or interrupted run:** [recovery choices](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments#recover-saved-work) → [Agent cleanup and capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity) → [logs and connection diagnosis](https://github.com/k-p2p-lab/kpl-v3/wiki/Monitoring).
- **Interpret and report:** [metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiment-Metrics) → [bandwidth scope](https://github.com/k-p2p-lab/kpl-v3/wiki/Bandwidth) → [result images](https://github.com/k-p2p-lab/kpl-v3/wiki/Visualization) → [Reporting principles](https://github.com/k-p2p-lab/kpl-v3/wiki/Research).
- **Change the implementation:** [architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/Architecture) → [development](https://github.com/k-p2p-lab/kpl-v3/wiki/Development) → the relevant reference below.

## Deployment and operation

| Guide | Owns |
| --- | --- |
| [Swarm deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/Swarm-Deployment) | Host preparation, CLI/completion, networking, updates, shutdown, storage, and deployment validation |
| [Agent capacity and placement](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity) | Startup defaults, per-Agent overrides, proportional scheduling, reservations, and cleanup |
| [Monitoring and diagnosis](https://github.com/k-p2p-lab/kpl-v3/wiki/Monitoring) | Prometheus/Grafana, metric exposition, access/authentication logs, and SSE diagnosis |

## Experiment workflows

| Guide | Owns |
| --- | --- |
| [Scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Library) | Save, validate, edit, and reuse scenario inputs |
| [Execution and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments) | Run, repeat, stop, continue/retry, progress order, and estimated finish times |
| [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/Dashboard) | Live panels, metric cards, keyboard/touch controls, and connection state |
| [Topology viewer](https://github.com/k-p2p-lab/kpl-v3/wiki/Topology) | Node/edge meaning, layers, filters, freshness, lifecycle, and sampled graph evidence |
| [Saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/Results) | Browse, export, delete, retain, and back up source records and analysis files |
| [Result images and comparison](https://github.com/k-p2p-lab/kpl-v3/wiki/Visualization) | Analysis jobs, repetition means, figures, comparisons, PNG/CSV/JSON exports |

## Reference

| Guide | Owns |
| --- | --- |
| [Scenario schema](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Reference) | YAML fields, phases/jobs, distributions, network conditions, defaults, and limits |
| [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/Worker-Attacks) | v4 sink, censorship, delay, connection/control policies and attack evidence |
| [Protocol options](https://github.com/k-p2p-lab/kpl-v3/wiki/Protocol-Options) | PubSub, score, validator, discovery, and Kademlia configuration |
| [HTTP API and event contracts](https://github.com/k-p2p-lab/kpl-v3/wiki/API) | Endpoints, authentication, SSE framing, log schemas, download headers, and analysis jobs |
| [Experiment metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiment-Metrics) | Populations, delivery bounds, latency, duplicates, graph metrics, and estimates |
| [Bandwidth measurement](https://github.com/k-p2p-lab/kpl-v3/wiki/Bandwidth) | Measurement layer, rates/bytes, protocol attribution, and collection quality |

## Worked experiments

| Guide | Owns |
| --- | --- |
| [Continuous churn and publishing](https://github.com/k-p2p-lab/kpl-v3/wiki/Churn-Publish-Example) | Multi-host walkthrough, cumulative arrival schedule, expected population, and evidence |
| [Prysm scoring with three delay cohorts](https://github.com/k-p2p-lab/kpl-v3/wiki/Prysm-Scoring-Example) | Synthetic workload, baseline parameters, cohort scheduling, and interpretation limits |

## Development and compatibility

| Guide | Owns |
| --- | --- |
| [Implementation architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/Architecture) | Components, communication, networks, isolation, and source map |
| [Development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/Development) | Build, test, validate, deploy development images, and maintain documentation |
| [Performance investigation](https://github.com/k-p2p-lab/kpl-v3/wiki/Churn-Performance) | Historical churn/SSE evidence, benchmark inputs, and validation limits |
| [v2 reproduction mapping](https://github.com/k-p2p-lab/kpl-v3/wiki/V2-Reproduction) | Execution/network mappings, intentional differences, and historical validation |
| [v2 analysis coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/V2-Analysis-Coverage) | Source inventory, analysis/visualization mapping, definitions, and evidence limits |

The [version comparison manifest](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/v2-analysis-coverage.json) supports the v2 audit. Runnable YAML inputs remain in the `kpl-v3` source repository’s [`examples/`](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples). Historical results and benchmarks describe their recorded environment; they are not current deployment verification.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Index-KO).
