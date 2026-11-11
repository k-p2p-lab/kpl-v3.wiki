# Wiki Documentation Guide

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) · [v3 index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index)

This wiki is the canonical home for both project-wide and v3 implementation documentation. Project concepts and v3 implementation contracts have separate page responsibilities within this wiki.

## Repository ownership

| Repository | Maintained content |
| --- | --- |
| `kpl-v3.wiki` | Project concepts, research/publications, all operator/developer guides, schemas/formulas, navigation, and documentation images |
| `kpl-v3` | Source code, deployment files, executable examples, tests, machine-readable validation inputs, and README links to the wiki |

Within the wiki, ask **“Would this remain true if the implementation changed?”** Stable intent belongs to project pages; behavior tied to a software revision belongs to v3 pages. Link between the two instead of duplicating a contract.

| Topic | Project pages | v3 implementation pages |
| --- | --- | --- |
| Purpose and capabilities | Research objectives and design principles | Current supported features, prerequisites, and limitations |
| Architecture | Control, distributed execution, observation, and their conceptual relationships | Processes, services, networks, permissions, persistence, failure boundaries, and source map |
| Capacity and placement | Requested population vs. admitted capacity vs. observed readiness | CLI defaults, Agent overrides, scheduling algorithm, acknowledgments, reservations, and cleanup |
| Experiment lifecycle | Design, evidence collection, comparison, and recovery provenance | YAML actions, timing, run/batch states, stopping, continuation, and retry |
| Measurement | Population, uncertainty, units, and fair reporting principles | Exact formulas, definition versions, events, fields, aggregation, and known gaps |
| Operations and access | Link to the chosen implementation | Deployment, accounts, authentication, logs, SSE, troubleshooting, backups, and retention |
| Analysis and figures | Interpretation and comparability requirements | Analysis jobs, chart controls, export formats, and stored artifacts |
| History and publications | Project lineage, bibliographic records, and citation guidance | Compatibility mappings, migrations, source inventories, benchmarks, and validation evidence for that version |

A v2 compatibility table for v3 belongs with v3 compatibility pages. A publication about v2 belongs in Publications. Performance evidence stays with its implementation scope, fixture, environment, and limitations.

<a id="hub-structure"></a>

## Project pages

Project purpose, concepts, research, publications and development principles are maintained directly in these wiki pages.

| Document | Responsibility |
| --- | --- |
| [Project overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) | Short project introduction, reading paths, repository boundary, and version lineage |
| [CONCEPTS](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) | Design principles, logical architecture, capacity and workload concepts |
| [RESEARCH](https://github.com/k-p2p-lab/kpl-v3/wiki/research) | Research questions, experiment cycle, reporting rules, and measurement background |
| [PUBLICATIONS](https://github.com/k-p2p-lab/kpl-v3/wiki/publications) | Platform publications, studies using K-P2PLab, and citation guidance |
| [Development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) | Principles for implementation, independent review, regression testing and verification records |
| This document | Ownership, splitting, navigation, and maintenance rules for the unified wiki |

Keep operational examples and current capabilities in v3 pages. The `kpl-v3` README provides a short entry point to this wiki. Research-method explanations and publications remain separate because they serve different readers and change for different reasons.

## Implementation structure

[The v3 index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) groups the implementation pages by reader task.

| Reader task | v3 canonical documents |
| --- | --- |
| Start and operate the platform | [Swarm-Deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment), [Agent-Capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity), [Monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring) |
| Prepare, execute, stop, and recover experiments | [Scenario-Library](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library), [Experiments](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments); executable walkthroughs in [Churn-Publish-Example](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example) |
| Inspect the live network | [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard), [Topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) |
| Preserve, analyze, and export evidence | [Results](https://github.com/k-p2p-lab/kpl-v3/wiki/results), [Visualization](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) |
| Look up exact contracts | [Scenario-Reference](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference), [Protocol-Options](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options), [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api), [Experiment-Metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics), [Bandwidth](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth) |
| Understand or change the implementation | [Architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture), [Development](https://github.com/k-p2p-lab/kpl-v3/wiki/development), [Churn-Performance](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance) |
| Compare with earlier implementations | [V2-Reproduction](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction), [V2-Analysis-Coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage) |

Monitoring owns Prometheus/Grafana, access logs, and connection diagnosis. Results owns retained files and export/backup boundaries. Experiments owns execution and recovery. API owns HTTP payloads, status codes, SSE framing, and cache semantics. Metric and bandwidth pages own formulas; Visualization owns chart operation.

## When to split a document

Split when the reader's task or the content's owner changes. Do not split solely because a file is long, or create a new page for every bug fix.

- Keep a procedure's prerequisites, steps, outcome, and failure handling together.
- Separate procedures from exhaustive schemas and formulas; link to the relevant reference section.
- Separate live observation, retained source results, computed analysis, and monitoring history because their lifetimes differ.
- Keep related protocol options and metric definitions together when users need to compare them.
- Put measured optimization and historical validation evidence in development or compatibility material, with its date, inputs, and limits. Do not present it as validation of a later checkout.

## Navigation and maintenance

English is the primary documentation: `Home.md` is the main entry point, and the default sidebar, index, and footer use English. `_Sidebar.md` keeps Korean navigation in a collapsed **한국어 문서** section. `home_ko.md` is the landing page for those translations. English pages link to their Korean translation at the bottom; Korean pages link back to their section and the corresponding English original at the top.

Use a concise, neutral technical tone throughout the wiki. State design decisions and development practices directly in terms of the project. In English, describe behavior with declarative sentences and address the reader with direct imperatives such as “Use”, “Run”, and “See”. Avoid conversational asides, unnecessary politeness markers, and first-person narration. Identify interpretations as interpretations and preserve the distinction between requirements, recommendations, observations, and uncertainty.

In Korean, use formal polite declarative endings such as “합니다”, “됩니다”, and “입니다” for explanations, and “하십시오” or “하지 마십시오” for direct instructions. Keep workflow descriptions declarative where appropriate. Avoid mixing plain declarative endings or conversational polite endings into the prose. Headings, navigation labels, and concise table or list entries may remain noun phrases. Style edits must preserve technical meaning, UI labels, identifiers, numbers, formulas, code examples, quotations, links, and section anchors.

Use flat, lowercase ASCII page names with underscores between words, such as `agent_capacity.md` and `agent_capacity_ko.md`. Korean translations use the `_ko` suffix. Preserve `Home.md`, `_Sidebar.md`, and `_Footer.md` as compatibility exceptions for GitHub Wiki's entry point and navigation. Renaming a page changes its URL: update incoming wiki links, source references, and migration-map destinations together. Update the English original first and keep Korean section coverage, examples, and destinations aligned with it. Keep actual English UI labels in Korean instructions.

Use full wiki URLs for Markdown links, without `.md`, for example `[Agent capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity)`. Preserve section anchors when editing a page. Code, directory, and example links must use the `kpl-v3` repository’s `blob`/`tree` URLs; local `../internal` paths resolve in the wiki repository and cannot identify v3 sources. Wiki images live under `images/` and use raw wiki URLs.

When code behavior changes, update its owning wiki page and Korean pair with the corresponding source revision. Keep Home, the index, and Sidebar aligned when adding or renaming pages. The `kpl-v3` README is a short entry point. Keep documentation and images in the wiki; do not recreate a `docs` directory in v3.

## Local editing and validation

Clone the wiki independently when working locally:

```sh
git clone https://github.com/k-p2p-lab/kpl-v3.wiki.git
cd kpl-v3.wiki
```

Edit Markdown pages here. Run application, Swarm, and development commands from the **`kpl-v3` source checkout**. The wiki stores documentation only; it is not an application checkout. A wiki commit and a v3 commit have independent histories: record the source commit when retaining benchmark or validation evidence.

Before publishing, check page/anchor links, same-language destinations, source-file links, images, Sidebar/index reachability, tables, code fences, and structured examples. Documentation checks do not establish runtime behavior. Historical tests are not checks performed on a later revision.

GitHub documents [wiki links and images](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content), [sidebar/footer files](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki), [collapsed sections](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections), and [editing/publishing a wiki Git repository](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

## Migration record

The migration imported 56 Markdown documents (28 English/Korean pairs), including the original repository introductions and the v3 index. The [migration map](https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/migration-map.json) records each original path, content hash, destination, and source revision. Original paths, hashes, and source revisions remain unchanged; wiki destinations follow current page names. The table below identifies the migration baseline, not the current application revision.

| Source | Migration baseline |
| --- | --- |
| Former project repository | `b399b16f3a520692aa64ec282eb21f86c2cb1538` |
| v3 | [c20624ac6d21](https://github.com/k-p2p-lab/kpl-v3/commit/c20624ac6d21e831188d5183ddc3ed424c1d34b3) |

The former Hub repository is retired; its content, logo, and diagrams are owned by this wiki. The v3 `docs` directory, including its entry stubs and architecture image, has been removed. The migration map retains former path/revision identifiers solely as provenance; it requires no access to the old repository. Wiki Git history tracks subsequent documentation changes. The v2 audit manifest moved to [`scripts/data/v2-analysis-coverage.json`](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/v2-analysis-coverage.json) in v3 because the audit script consumes it. It remains versioned with the code, while the explanatory coverage page lives in this wiki.

The `wikiAssets` entries in the migration map record the original paths, wiki paths, and SHA-256 hashes of the logo and architecture PNG. Conceptual, experiment-cycle, and implementation diagrams are also retained as Mermaid source in their wiki pages.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko).
