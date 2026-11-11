# K-P2PLab Wiki

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/logo.png" alt="K-P2PLab logo" width="200">

  <h1>K-P2PLab</h1>

  <p>
    <strong>K-P2PLab: An Elastic, Centrally Orchestrated Multi-Host P2P Testbed with Per-Peer Container Isolation</strong>
  </p>
</div>

The unified documentation for K-P2PLab: project concepts and research, plus deployment, experiments, operations, and reference for the v3 implementation. All project and implementation guides, diagrams, and documentation images are maintained here.

## Start here

| Your task | Reading path |
| --- | --- |
| Understand K-P2PLab | [Overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) → [Concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) → [Research](https://github.com/k-p2p-lab/kpl-v3/wiki/research) |
| Deploy and run a first experiment | [Getting started](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started) → [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) → [Capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) → [Execution](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) |
| Recover a failed or interrupted run | [Recovery choices](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) → [Cleanup and capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) → [Logs](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) |
| Interpret, preserve, and compare results | [Metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) → [Results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) → [Figures](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) → [Reporting](https://github.com/k-p2p-lab/kpl-v3/wiki/research) |
| Integrate or develop | [Development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) → [Architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) → [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api) → [Development](https://github.com/k-p2p-lab/kpl-v3/wiki/development) |

Run shell commands and example paths from the **`kpl-v3` source repository root**. Use the wiki to read and edit documentation; executable code, YAML examples, and validation inputs remain in the [kpl-v3 repository](https://github.com/k-p2p-lab/kpl-v3).

## Browse documentation

| Section | Pages |
| --- | --- |
| Project | [Overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) · [Concepts and architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) · [Research and reporting](https://github.com/k-p2p-lab/kpl-v3/wiki/research) · [Publications and citation](https://github.com/k-p2p-lab/kpl-v3/wiki/publications) |
| Start and operate | [Getting started](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started) · [Swarm deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) · [Agent capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) · [Monitoring and logs](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) |
| Experiment workflows | [Scenario library](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library) · [Execution and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) · [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard) · [Topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) · [Saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) · [Figures and comparison](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) |
| Reference | [Scenario schema](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference) · [Protocol options](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options) · [Worker attacks](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks) · [HTTP API and SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api) · [Metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) · [Bandwidth](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) |
| Worked experiments | [Churn and publishing](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example) · [Prysm scoring](https://github.com/k-p2p-lab/kpl-v3/wiki/prysm_scoring_example) |
| Development and compatibility | [Development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) · [Implementation architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) · [Development](https://github.com/k-p2p-lab/kpl-v3/wiki/development) · [Performance evidence](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance) · [v2 reproduction](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction) · [v2 analysis coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage) |

[Complete v3 index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Editing and migration guide](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide)

## Scope and evidence

Project-level principles and v3 implementation contracts remain distinct within this wiki. Exact fields, defaults, formulas, and failure handling belong to their reference pages. Historical benchmark/validation records describe their recorded conditions; they do not verify the current deployment.

[kpl-v3 source](https://github.com/k-p2p-lab/kpl-v3) · [Local wiki editing](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide#local-editing-and-validation)

## Translations

English is the primary documentation. Browse [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) for Korean translations, also available in the sidebar’s expandable Korean section.
