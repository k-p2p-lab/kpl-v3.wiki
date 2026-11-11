# K-P2PLab v3 Documentation

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Repository and quick start](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started) · [Concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) · [Documentation policy](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide)

This is the task map for v3 within the unified wiki. Project concepts, research design, and publications have separate pages here; this index covers commands, UI procedures, schemas, formulas, and operational limits.

## Reading paths

- **First deployment:** [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) → [Agent capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) → [run an experiment](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) → [save results](https://github.com/k-p2p-lab/kpl-v3/wiki/results).
- **Design an experiment:** [scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library) → [scenario reference](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference) → [protocol options](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options) → [worked examples](#worked-experiments).
- **Failed or interrupted run:** [recovery choices](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#recover-saved-work) → [Agent cleanup and capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) → [logs and connection diagnosis](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring).
- **Interpret and report:** [metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) → [bandwidth scope](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) → [result images](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) → [Reporting principles](https://github.com/k-p2p-lab/kpl-v3/wiki/research).
- **Change the implementation:** [development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) → [architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) → [development](https://github.com/k-p2p-lab/kpl-v3/wiki/development) → the relevant reference below.

## Deployment and operation

| Guide | Owns |
| --- | --- |
| [Swarm deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) | Host preparation, CLI/completion, networking, updates, shutdown, storage, and deployment validation |
| [Agent capacity and placement](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) | Startup defaults, per-Agent overrides, proportional scheduling, reservations, and cleanup |
| [Monitoring and diagnosis](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) | Prometheus/Grafana, metric exposition, access/authentication logs, and SSE diagnosis |

## Experiment workflows

| Guide | Owns |
| --- | --- |
| [Scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library) | Save, validate, edit, and reuse scenario inputs |
| [Execution and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) | Run, repeat, stop, continue/retry, progress order, and estimated finish times |
| [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard) | Live panels, metric cards, keyboard/touch controls, and connection state |
| [Topology viewer](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) | Node/edge meaning, layers, filters, freshness, lifecycle, and sampled graph evidence |
| [Saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) | Browse, export, delete, retain, and back up source records and analysis files |
| [Result images and comparison](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) | Analysis jobs, repetition means, figures, comparisons, PNG/CSV/JSON exports |

## Reference

| Guide | Owns |
| --- | --- |
| [Scenario schema](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference) | YAML fields, phases/jobs, distributions, network conditions, defaults, and limits |
| [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks) | v4 sink, censorship, delay, connection/control policies and attack evidence |
| [Protocol options](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options) | PubSub, score, validator, discovery, and Kademlia configuration |
| [HTTP API and event contracts](https://github.com/k-p2p-lab/kpl-v3/wiki/api) | Endpoints, authentication, SSE framing, log schemas, download headers, and analysis jobs |
| [Experiment metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) | Populations, delivery bounds, latency, duplicates, graph metrics, and estimates |
| [Bandwidth measurement](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) | Measurement layer, rates/bytes, protocol attribution, and collection quality |

## Worked experiments

| Guide | Owns |
| --- | --- |
| [Continuous churn and publishing](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example) | Multi-host walkthrough, cumulative arrival schedule, expected population, and evidence |
| [Prysm scoring with three delay cohorts](https://github.com/k-p2p-lab/kpl-v3/wiki/prysm_scoring_example) | Synthetic workload, baseline parameters, cohort scheduling, and interpretation limits |

## Development and compatibility

| Guide | Owns |
| --- | --- |
| [Implementation architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) | Components, communication, networks, isolation, and source map |
| [Development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) | Principles for investigation, independent review, Run isolation, regression coverage and verification records |
| [Development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development) | Build, test, validate, deploy development images, and maintain documentation |
| [Performance investigation](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance) | Historical churn/SSE evidence, benchmark inputs, and validation limits |
| [v2 reproduction mapping](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction) | Execution/network mappings, intentional differences, and historical validation |
| [v2 analysis coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage) | Source inventory, analysis/visualization mapping, definitions, and evidence limits |

The [version comparison manifest](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/v2-analysis-coverage.json) supports the v2 audit. Runnable YAML inputs remain in the `kpl-v3` source repository’s [`examples/`](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples). Historical results and benchmarks describe their recorded environment; they are not current deployment verification.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko).
