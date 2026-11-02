<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/logo.png" alt="K-P2PLab logo" width="200">

  <h1>K-P2PLab</h1>

  <p>
    <strong>K-P2PLab: An Elastic, Centrally Orchestrated Multi-Host P2P Testbed with Per-Peer Container Isolation</strong>
  </p>

  <p>
    <b>Overview</b> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/concepts">Concepts</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/research">Research</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/publications">Publications</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3">Public Implementation</a>
  </p>
</div>


---

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

## Overview

**K-P2PLab** is a research testbed for constructing, running, and analyzing peer-to-peer (P2P) networks under controlled experimental conditions. It executes real P2P software in separate peer containers, with workloads distributed across hosts under central orchestration.

This page is the **project overview** in the unified K-P2PLab Wiki. It connects the project's objectives, design principles, conceptual architecture, evolution, and research publications.

> **Centralized experiment control. Distributed peer execution.**
>
> The platform coordinates the experiment centrally; experimental P2P messages are exchanged between peers.

## Documentation Scope

| To understand… | Canonical guide |
| --- | --- |
| Project purpose and evolution | This page |
| Design principles, roles, and conceptual architecture | [Concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) |
| Experiment design, observation, and reporting principles | [Research design and reporting](https://github.com/k-p2p-lab/kpl-v3/wiki/research) |
| Platform papers, studies using K-P2PLab, and citations | [Publications and citation](https://github.com/k-p2p-lab/kpl-v3/wiki/publications) |
| Installation, configuration, execution, recovery, and analysis | [v3 documentation][v3-docs] |
| Where to write or update a document | [Wiki documentation guide](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide) |

This wiki separates project-wide concepts and research context from v3 implementation contracts. For overlapping topics, link from the concept to the relevant v3 guide instead of copying commands, defaults, or formulas. The `kpl-v3` repository README links here; source code and runnable examples remain in `kpl-v3`.

## Current v3 Capabilities

[v3 documentation][v3-docs] maps deployment, Agent capacity, execution and recovery, observation, and result analysis.

## Design Principles

See [design principles](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts#design-principles).

## Capacity and Workload Placement

Read the [capacity and placement concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts#capacity-and-workload-placement) and [v3 configuration and scheduling rules][v3-capacity].

## Conceptual Architecture

The [conceptual diagram](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts#conceptual-architecture) explains roles; [v3 architecture][v3-architecture] describes actual components.

## Experiment Cycle

The [research experiment cycle](https://github.com/k-p2p-lab/kpl-v3/wiki/research#experiment-cycle) connects a question to comparison of results.

## Project Evolution

K-P2PLab has evolved through successive research implementations. The versions share a research lineage, but differ in architecture, experimental controls, and measurement capabilities.

| Version | Focus | Availability |
| :---: | :--- | :--- |
| **v3** | Scenario-driven control, per-Peer container isolation, live observation, and saved-result analysis. | [Public source repository][v3-repo]. |
| **v2** | Subsequent platform design for multi-host P2P experiments and topology analysis. | [Platform paper][v2-paper]; source code not publicly released. |
| **v1** | Initial platform for P2P network construction and topology analysis. | [Platform paper][v1-paper]; source code not publicly released. |

For installation, configuration, supported features, and implementation-specific limitations, consult the relevant repository and publication.

---

<div align="center">
  <sub>
    <b><a href="https://github.com/k-p2p-lab">K-P2PLab</a> · <a href="https://comnet.kmu.ac.kr">Computer Network Laboratory</a></b>, <i><a href="https://www.kmu.ac.kr">Keimyung University</a>, Daegu, Republic of Korea</i>
  </sub>
</div>

[v3-capacity]: https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity
[v3-repo]: https://github.com/k-p2p-lab/kpl-v3
[v3-architecture]: https://github.com/k-p2p-lab/kpl-v3/wiki/architecture
[v1-paper]: https://doi.org/10.22670/knom.2024.27.2.40
[v2-paper]: https://doi.org/10.23919/APNOMS67058.2025.11181317
[v3-docs]: https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview_ko).
