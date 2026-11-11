# Development and Review Philosophy

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) · [Development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development) · [Documentation policy](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide)

K-P2PLab uses these principles to develop, review and verify changes. The implementation references define exact commands, defaults, formulas and runtime contracts.

## Complete the investigation and repair cycle

Review the current implementation, specifications and change history before changing behavior. Use observed behavior and retained evidence to reproduce the failure where possible and establish its cause. Verify the original case and related behavior after the fix. Assess the impact on existing logic, configuration, schemas, persistence, UI and documentation. Investigate recurring failures across successive experiments and long-lived services.

Fix confirmed defects as they are found within the scope of the change. Continue the review after each fix and record findings, unresolved causes and remaining checks.

## Review duration and independence

Meet any minimum duration specified for the review. Count time spent investigating, reproducing failures, performing independent checks and observing long-running tests. Record elapsed time and reviewer effort separately. Concurrent review sessions count once toward elapsed time.

Use a separate review pass or another reviewer for independent review. Examine assumptions, resource ownership, failure paths and compatibility with existing behavior. Recheck failure cases after relevant fixes. Record what each check covered and where verification remains incomplete.

## Make consecutive Runs independent

A Run includes execution, Peer cleanup, final telemetry delivery, metric finalization and reclamation of its calculation processes. Verify each Run boundary, including repetition boundaries, before allowing the next experiment to use its resources. Main Controller and Agent services retain their supervisory responsibilities while Run-specific processes and temporary state are reclaimed.

Compare a fresh target Run with the same target after successful, failed, canceled and interrupted predecessors, as applicable. Use controlled inputs and seeds. Check that delayed reports and callbacks from an earlier Run cannot change the target's ownership, reservations, ready population or measurements. Verify resource cleanup, delivery acknowledgements and process reaping directly.

The reset baseline covers Run-owned Peers, reservations, uncertain creates, pending delivery, processes, file descriptors, callbacks, timers and temporary calculation state. Preserve durable results, ownership, fences, authentication and operating settings. Keep unresolved cleanup evidence until reconciliation succeeds. Assess process reclamation using Run-owned resources and track host memory separately using Go heap, RSS, cgroup working set and kernel cache. Measure resource pressure under normal garbage collection and report observed values.

The [process lifetime contract](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime), [cleanup and capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) and [runtime diagnostics](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#runtime-health-logs-and-incident-collection) define the implementation details.

## Investigate the deployed system

Use operating logs and the actual storage, process and network layout to distinguish causes. Review resource accumulation across many Runs, including descriptors and sockets, goroutines and timers, retained indexes and telemetry backlog. Examine serialization, storage latency and process ownership. Verify that the running Swarm can recover between experiments.

Exercise representative scale, churn, repeated execution and failures. Identify whether a test uses actual OS workers, simulated Agent/Docker responses, real Peer containers or multiple physical hosts. Validate mount identity, permissions, disconnection and restart behavior when external storage is involved. Local fixtures cannot establish cross-host network or NAS behavior.

For v3, use the supported Linux Swarm architecture. A single-host experiment uses a single-node Swarm. Follow [deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) and [performance investigation](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance) for environment-specific procedures and evidence.

## Preserve regressions as executable checks

Turn reproducible bugs and important acceptance conditions into maintained regression tests. A regression test demonstrates the failure or violated invariant and passes after the correction. Assert observable results and lifecycle ordering.

Include cancellation, failure, retry, continuation, late input, partial delivery, restart and previous-version data when relevant. Verify supported behavior and the removal of retired entrypoints and dependencies. Concurrency changes require race checks. Retain useful diagnostic cases as repository tests or machine-readable fixtures where practical. Record the cases that still require manual verification.

Keep these checks in the standard development workflow and run the checks relevant to each change. Record which tests exist, which ran and which CI enforces. Include skipped tests and their environmental requirements. See the [development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development#build-and-validate-on-linux).

## Preserve data and scientific meaning

Retain original inputs, actual seeds, source identity and result provenance. Preserve successful Runs during failure recovery and keep late evidence attached to its original Run. During archival transfer, verify the archived content before removing local copies. Apply deletions to the selected scope and preserve successful Runs when cleaning up failed Runs. Keep execution logging and control operations responsive during NAS slowdowns and outages.

Keep completed analyses, charts and downloads available while validating sources or producing a replacement. Reuse verified identical inputs, honor explicit reanalysis, and publish a replacement only after it is complete. Support both individual Runs and repeated-run aggregates without silently changing which Runs contribute.

Report unknown, incomplete and unavailable measurements honestly. Distinguish direct observation from estimates, retain observation quality and coverage, and use the defined population and time window for each metric. Preserve receiver-group results, variance and contribution counts. State the observational basis of protocol inferences. Follow [metric definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics), [reporting principles](https://github.com/k-p2p-lab/kpl-v3/wiki/research) and [result preservation](https://github.com/k-p2p-lab/kpl-v3/wiki/results).

## Keep work scheduling and maintenance coherent

Keep analysis and maintenance outside active experiments. Preserve accepted work order when consecutive analyses run in parallel. Run automatic metric maintenance within the owning Run's lifecycle and expose its progress through the execution status. Keep cleanup and worker-reclamation barriers effective during cancellation and failure.

Base finish estimates on known work, predecessors and observed timing. Retain uncertainty while cleanup or processing duration is unknown. Use the [execution guide](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) and [architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) for current scheduling and automatic-correction behavior.

## Review UI behavior as functional correctness

Verify the real workflow on desktop and mobile. Check checkbox and row selection, grouped actions, bulk operations, dropdowns, text copying, keyboard focus, refresh and scrolling. Selection and routine updates must preserve a usable view without unexpected movement, flicker or popup dismissal.

Keep buttons concise, lists usable and spacing consistent. Check long errors, narrow viewports, wrapping, alignment, overflow and nested scrolling. Preserve selected items and completed results during asynchronous work. Keep web UI text, dates and status labels in English. Record the DOM checks, browser layout checks and visual inspections performed. See [dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard) and [visualization](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization).

## Simplify entrypoints and make behavior explicit

Keep one coherent command system and make its implementation independent of removed Make or shell entrypoints. In v3, `bin/kpl` owns operations and development commands, while Make prepares that binary. Verify normal execution, bootstrap and completion through the supported program. Document the supported command tree in the [CLI reference](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points).

Keep version and running-image identity inspectable, distinguish configured and observed identities, and honor explicit image selection. Preserve established default behavior and make experimental protocol changes and attack behavior explicit. Changes to vendored protocol code must retain provenance and license evidence. Exact options and defaults belong to their reference pages.

## Keep specifications and documentation synchronized

Update code contracts and their English and Korean documentation together. Record implementation and operating guidance in the wiki; retain code, executable examples, verification inputs and a concise README in the source repository. Maintain navigation, page names and anchors when adding or moving material. Use consistent terminology and tone.

Check existing specifications against the current implementation and later project decisions. Consolidate duplicated or obsolete entrypoints and descriptions. Keep this philosophy separate from command references, API definitions and incident records. Follow the [documentation guide](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide) for ownership and formatting.

## Preserve the workspace and verify operational scope

Inspect source and wiki revisions and preserve existing work. Protect credentials and tokens in commands, logs, screenshots and handover notes. Keep investigation, design review and implementation within the scope of the work. Follow the established operating procedures and permissions for registry publication, deployment, data deletion and host reboot.

## Report completion with evidence and remaining limits

Explain the trigger, supported cause, final behavior, affected contracts and relevant regression coverage. Record commands or procedures, source revision, inputs, environment, failures, skips and remaining uncertainty. Distinguish static/documentation checks, unit and simulated integration tests, race checks, real Swarm/NAS testing, browser inspection and actual deployment.

Historical results validate their recorded conditions. Describe what was performed on the current revision, and state when images still need rebuilding or redeployment. Treat an unresolved invariant, retained worker or missing cleanup evidence as remaining work. Make the handover concrete enough that another reviewer can reproduce the checks and understand the limits of the result.

---

[한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko)
