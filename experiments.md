# Run, Stop, and Recover Experiments

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

Use this guide after [Swarm deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment) and [Agent capacity setup](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity). A saved scenario is reusable input; a run is one execution; a batch groups repetitions; a retry is a new attempt at an unfinished iteration.

## Prepare and start

1. Open **Run experiment** in the [Dashboard](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard). Load a [saved scenario](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library) or paste YAML; [scenario reference](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference) defines the fields.
2. Use **Validate** and inspect Agent availability. Validation checks the input, not runtime capacity or connectivity. [`examples/monitoring.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/monitoring.yaml) is a small first experiment.
3. Set **Runs**, then choose **Run**. Follow **Experiment progress** and inspect the resulting records in [Saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results).

## Queue the next experiments

You can submit **Run experiment → Run** repeatedly while another task runs. Experiments, result analysis and host reboot operations share the Controller FIFO execution queue. All repetitions of one experiment submission keep their place as one slot; later work cannot interrupt that sequence. Retry, continuation and **Add runs** also join this queue. The submitted YAML, seeds and inherited result group are captured at admission. Closing the browser does not cancel accepted work.

Automatic Run metric calculation and correction belong to the experiment lifecycle, without a separate queue task. At a safe iteration boundary, the experiment processes a finite snapshot of already-due corrections for that Run only; unrelated historical Runs are not recalculated inside its slot. Future delivery deadlines do not delay the next iteration. **Refreshing run metrics** can appear as the experiment's phase.

Historical Run correction runs only while the queue is idle. A newly admitted FIFO task cancels that idle calculation; the task keeps its place and waits until the calculation process, source readers and private RPC work have been reclaimed. It does not wait for the historical calculation to finish or exhaust its normal calculation deadline. **Finishing previous Run metrics** describes this cancellation and reclamation interval. An incomplete correction retains the previous summary and its retry obligation, with the next idle attempt no earlier than 30 seconds after the attempt ends. Unconfirmed process cleanup remains a barrier. The Run's start time is recorded after preparation, and finish estimates remain **Estimating…** while its duration is unknown. Individual **Analyze/Reanalyze** tasks use the shared FIFO. See the [Run process boundary](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime).

To queue several saved scenarios in one operation, check them in **Saved scenarios**, set **Runs** per scenario, and choose **Run selected**. Each selected scenario registers a separate submission in the same FIFO queue. See [Run selected scenarios](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library#run-selected-scenarios) for registration order, saved YAML, partial failures and safe retries.

**Exp Progress → Execution queue** lists experiments, analyses and host reboot operations in a compact horizontal carousel. Running analysis cards identify the assigned **Controller** or **Agent N** in the details below the phase. Agent numbers match **Agent Status → No.**. Each experiment submission has one card for all its repetitions, including the current repetition, phase/job progress, finish estimates and snapshot download. Use **Stop** or **Stop batch** for a running experiment and **Cancel** for a waiting task. These controls target that immutable queue entry. A waiting cancellation removes that entry; cancellation of an active task keeps the slot until its readers, jobs and cleanup finish. A failed or stopped experiment cancels only its own remaining repetitions. Later work starts after Peer cleanup and final telemetry collection. Every new Run removes its Peers and reaps its workers before releasing the slot. Historical retained Peers are also cleaned before analysis or host reboot. Failed cleanup remains a barrier even if the current waiter is canceled; the next task retries it. Completed runs and recovery actions are in **Saved Results**, without a second Run list below the queue.

Before starting an experiment, host operation or analysis group, the Controller also recovers cleanup barriers from retained local manifests and observed live Peers after a restart. Pending cleanup markers survive result deletion and are removed only after fencing, removal and final telemetry confirmation. An unreachable owner keeps the next task waiting. Cleanup of historical Peers that predate these markers cannot be established from an already deleted result and absent live inventory; retained ownership alone is not evidence that a Peer is still running.

Waiting does not advance a run's start time, phase timeout or `schedule` clock. Controller restarts retain the reserved results as `interrupted`; use **Retry experiment** / **Retry from run** to recover them manually. The Controller does not automatically replay the queue after restart.

Use **Saved results → Images**, **Analyze batch mean** or **Reanalyze** to reserve analysis, including for an accepted queued/running Run or batch. The source boundary and eligible batch members are selected when the task actually starts. Existing completed artifacts and downloads remain available while it waits. Once an analysis reaches the front, consecutive individual or batch analyses can run in parallel on the Controller and eligible Agents. The group captures its [Agent executor pool](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#agent-analysis) when the group starts and each executor handles one job at a time. The group stops at the next experiment or host reboot entry. That task waits for all active analyses to finish and release their resources. A preceding analysis or host reboot can leave later experiment finish estimates unavailable until it finishes. The API defines [analysis admission and queue cancellation](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis). Recording observations during an experiment continues as part of measurement.

To reserve a host reboot, select supported Linux hosts in **Agent Status** and use **Reboot selected… → Queue reboot**. The selected host batch occupies one FIFO slot. **View** opens its status, and **Cancel** stops only undispatched requests and waiting; a host may already have accepted a reboot. Host placement holds persist until explicitly released after inspection. See [host reboot setup and outcomes](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#optional-linux-host-reboot).

<a id="optional-network-initialization"></a>

## Network initialization

The [experiment network preparation API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#optional-experiment-network-preparation) initializes a fresh Peer overlay before every run, including repetitions, retries, continuations and appended runs. It waits for Peer cleanup acknowledgments, and starts the experiment clock only after all Agents accept the new network. **Preparing network** is outside scenario phase and schedule time. Initialization failure prevents the first phase and follows the normal failure/queue rules. The supplied Swarm stack enables initialization. Existing deployments need the updated image and stack; see [automatic network initialization](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#automatic-network-initialization).

## Run the same scenario several times

In **Run experiment**, paste the YAML and set **Runs** beside **Run** to an integer from 1 to 100. The Controller queues all iterations and executes them sequentially, even if you close the browser. Each iteration gets a unique run ID, a separate result directory, and `batchId`, `iteration`, and `repetitions` in its metadata. **Runs = 1** is a one-Run group too: its batch ID is its Run ID and it starts at `iteration: 1`, `repetitions: 1`. Saved Results uses the same expandable group layout for one or many Runs.

For more than one iteration, the Controller cancels or drains background jobs according to the scenario's exit policy, fences and removes that iteration's Peers, and refreshes Agent state before starting the next iteration. An execution or cleanup failure cancels all remaining iterations of that batch. **Stop batch** on any running or queued member cancels that submission's active iteration and remaining repetitions. Other submissions keep their place in the queue.

The scenario YAML is unchanged in every iteration. An explicit nonzero `seed` is reused; zero or an omitted seed creates a new recorded seed per iteration. Reusing a seed repeats sampling inputs, but Docker timing, eligible populations, and network execution can still differ. Queues are not automatically resumed after a Controller restart. Retained `queued` or `running` records are displayed as `interrupted`.

For automation, see [run submission](https://github.com/k-p2p-lab/kpl-v3/wiki/api#submit-stop-and-observe-runs).

## Add runs to a completed group

In **Saved results**, choose **Add runs** on a completed group, enter **Additional runs**, review the new total, then select **Add and start**. A group with 10 completed runs plus 10 additions keeps its batch ID and starts **Run 11 of 20** through **Run 20 of 20**. The saved YAML and seed policy are reused; original results, individual notes and the group note remain available. A completed one-Run group can use the same control: 1 completed Run plus 2 additions becomes a 3-Run group, starting at Run 2. Older standalone results without group metadata are presented as one-Run groups using their existing Run ID; their original result files are not rewritten. The total group limit remains **100 runs**.

Every current iteration must be present and completed. Active execution/finalization, downloads, and run/batch analysis involving this group block admission; unrelated submissions may keep running while the extension waits in the FIFO queue. Unfinished groups should use the existing retry/continuation controls first. The Controller cleans up previous Peers before the new sequence and applies the local free-space guard. Stop or failure cancels the new remainder; **Retry from run** retries unfinished additions without repeating completed iterations. Closing the browser does not stop accepted work.

After all additions finish, choose **Analyze batch mean** to recompute statistics over the entire group. Adding runs invalidates the previous membership cache: 10 + 10 yields 20 contributing runs for metrics defined in all 20 results, with equal weight per run. Previous attempts remain excluded. When adding from the **Completed** filter, the UI switches status to **All** so the extended group stays visible.

Initial submissions, retries, continuations and extensions all use a local `result-groups/<batch-id>/batch.json` record. Preparation interrupted before commit is rolled back; committed runs survive a restart as interrupted and can be retried. Refresh results before repeating a failed/timed-out request. Include `result-groups/` in backups. Original `experiment.json` files and old analysis snapshots retain their historical totals; the current results list and fresh batch analysis use the committed group total.

The browser retains an initial submission key until a successful response contains a nonempty Run ID. Retrying the same input after a lost or malformed response reuses the accepted group. If session storage is unavailable, this protection lasts within the same page; recovery after reloading requires working session storage. For automation, supply and reuse `Idempotency-Key` as described in the API guide.

Current-attempt ownership also survives individual result deletion. Deleting the newest retry leaves a missing iteration; an older failed attempt stays under **Previous attempts** and cannot silently become current again. **Retry from run** can run missing iterations from retained batch inputs, using new Run IDs and observations. This does not restore lost results. Finish missing iterations before extending the group. Back up `result-groups/<batch-id>/replay.json` with `batch.json`; it holds one saved scenario and its SHA-256 plus resolved iteration seeds. Legacy groups need matching saved input from surviving attempts. If no scenario remains or an automatically generated seed was not retained for a missing iteration, its row explains which input must be restored. The editable scenario library is never substituted. A corrupt group journal blocks that group and is reported in Controller logs while other groups remain usable.

## Stop a run or batch

Use the active experiment’s stop control or **Stop batch** for a repetition group. Accepted cancellation displays **Stopping…** while jobs and Peers are cleaned up. Wait for the live state to settle; repeated clicks are not required. Stopping an active batch cancels its running and queued members. During graceful shutdown, queued experiments keep an empty start time and the Controller stops admitting new experiments. A Controller shutdown or crash has separate cleanup limits; see [failures and shutdown](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown).

When a Peer shuts down, its HTTP publication requests receive the same cancellation signal. Requests waiting for the publication gate or topic readiness stop promptly, before the final telemetry drain.

Each accepted sequence has a new `executionId`, including continuation that reuses run IDs. The UI sends that identity with a stop request and keeps **Stopping…** across dashboard refreshes. A delayed stop for an earlier execution cannot cancel a later retry or extension; API clients must also send `X-KPL-Execution`.

Execution state, Peer cleanup and data collection are separate. `canceled` does not prove cleanup succeeded. Saved results show cleanup errors and incomplete/unverified telemetry. New single Runs and batch iterations both remove Peers, acknowledge final telemetry, and reap their Run processes before final completion. Historical results with `cleanupState: retained` and `dataState: collecting` remain readable; cleanup is still required before later work. See the [process lifetime and reset boundary](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime).

`onError: continue` records individual publication failures as `phase-operation-failed` events and can still leave the Run `completed`. Completion, successful cleanup and complete telemetry do not by themselves prove that a message was published. Inspect publication counts and the saved operation errors before interpreting the results. Analysis can recompute retained evidence but cannot create messages that were never published. After repairing an execution-path failure, perform a new Run and preserve the original result as evidence of the failed operations.

Run-specific cleanup and final status refresh use that Run's recorded Agent owners; an unrelated Agent failure does not fail this cleanup. Legacy ownership fallback and the shared-overlay initialization barrier still require their broader Agent checks. A confirmed failed Peer retains its original failure after container removal and later status reports.

## Recover saved work

After a restart, a saved run that still says `running` or `queued` is displayed as `interrupted`; listing alone preserves its original metadata in the ZIP. This is a display status, not evidence that its Peers have stopped. Saved results do not automatically resume execution or replay live counters. Analysis may reload retained manifests solely to finish Peer cleanup and seal evidence. ZIP metrics are rebuilt from the retained log. An unreadable metadata file is displayed as `unreadable`; inspect the Controller logs and stored files before retrying.

If Run 4 of 10 failed after Runs 1–3 completed, choose the behavior deliberately:

| Action | What runs next | Previous attempts |
| --- | --- | --- |
| **Continue remaining** | Only never-started Runs 5–10 | Run 4 stays failed; no replacement to reach ten successes |
| **Retry from run 4** | Unfinished Runs 4–10, starting each at its first phase | Completed runs stay; retried iterations get new run IDs and retain earlier logs |

These are manual recovery operations, not phase checkpoints or automatic failover. To retry several saved result sets, select them in **Saved results → Actions → Retry unfinished runs**. Failed, canceled and interrupted current attempts are eligible, including never-started interrupted records; see the [selected retry workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/results#queue-actions-for-selected-results) for preview and submission behavior.

### Continue the remaining runs after a failure

In **Saved results**, use **Continue remaining (N)** on a stopped series to resume its never-started runs. Previously completed, failed, and otherwise attempted runs are preserved and are not repeated. The original batch ID, run IDs, iteration numbers, total repetitions, saved YAML, and per-run seeds are retained; for example, a failure at Run 2 of 5 continues with Runs 3–5. This does not add replacement runs to reach five successes. Batch means continue to include only completed runs.

Continuation also works from saved results after a Controller restart. It requires a failed run, or an interrupted run that had started, and retained unstarted members. The Controller retries cleanup on the Agents recorded as owners before starting the remainder, even before they re-register after a Controller restart. An unreachable owner blocks new work. Legacy results without ownership records use currently registered Agents and cannot establish cleanup on unknown hosts. If cleanup fails, no remaining run starts; its error is shown and **Continue remaining** can be retried. A later experiment failure stops the remainder again. Concurrent recovery of this group, its active/finalizing runs, downloads of its results, and analysis of its runs or batch block admission. Unrelated submissions may keep running while the continuation waits in the FIFO queue. **Stop batch** also cancels a continuation during cleanup. Closing the browser does not cancel accepted work.

### Retry unfinished iterations

**Saved results → Retry from run N (count)** restarts saved unfinished iterations, including the failed/interrupted iteration itself. Completed runs keep their results. For a failed single experiment, use **Retry experiment**. The Controller first removes old Peers, then starts each selected iteration from its first phase with the original scenario, iteration number and seed. If cleanup fails, the new runs remain canceled and can be retried after resolving the cause. Old logs remain under **Previous attempts** and are excluded from batch progress and mean analysis. **Continue remaining** retains its earlier behavior: skip attempted runs and execute only the never-started remainder.

Both modes wait for prior Peer cleanup before new work starts. Resolve unreachable Agents or cleanup errors before retrying. Active execution, finalization, downloads, and active run/batch analysis involving the group being recovered can block admission. Unrelated submissions do not block recovery admission; accepted recovery waits its turn in the FIFO queue. See the [recovery API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#submit-stop-and-observe-runs) for admission rules. Record which attempts enter a comparison following the [Reporting principles](https://github.com/k-p2p-lab/kpl-v3/wiki/research).

## Progress and result order

**Experiment progress** shows running runs first, queued runs in submission order next, and terminal runs last. Repetitions within each queued submission stay in numeric order. **Saved results** serves a different task: iterations within a batch stay in numeric **Run n of M** order, with previous attempts separate. See [result browsing](https://github.com/k-p2p-lab/kpl-v3/wiki/results) for filters, exports, and deletion.

## Estimated finish times

**Experiment progress** shows **Est. finish** and approximate remaining time for each running or queued Run. A summary above the cards shows **Group est. finish** for each active repeated series. Times use the browser's local time zone. The Controller includes the estimated remaining time of all earlier submissions in the FIFO queue, followed by earlier Runs in the current submission. A queued experiment can therefore have an estimate before it starts. Actual cleanup or storage waits, stopping predecessors, and predecessors without a usable duration keep the affected estimates at **Estimating…** until that uncertainty clears.

The initial **Scenario estimate** combines waits, repeats and sampled intervals while accounting for overlapping background jobs, `wait-jobs`, `stop-all`, and `onExit`. Readiness barriers initially use their configured timeout allowance. Topology phases use their explicit timeout or the default for the selected count, explicit IDs, or grid dimensions. If the cohort size depends on the live group, the initial estimate uses the minimum allowance of two minutes. Request counts use the configured maxima; actual eligible publishers/leavers may be fewer. Node startup, capacity waits, request processing and cleanup are not known in advance. As phases finish, their actual boundaries replace predictions. Completed successful Runs in the same active execution supply average phase and total times, including cleanup, for later estimates; **Based on N completed runs** identifies this correction. Retry, continuation and added Runs use their new execution identity, so old failed/canceled/interrupted attempts in the same group do not erase their forecasts. Previous failed attempts are not successful-duration samples. After a Controller restart, restored work starts from the scenario estimate until the new execution supplies observations.

These are estimates, not deadlines. **Estimating…** means there is not enough timing information. If a Run exceeds its estimate, **Taking longer than estimated** appears and later queued Run/group estimates move forward. Stopping or finishing a Run removes its forecast. Estimates do not schedule an automatic stop and are not retained in saved results.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko).
