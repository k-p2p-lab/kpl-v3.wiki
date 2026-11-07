# Saved Results, Exports, and Retention

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

This guide owns saved source files, downloads, deletion, and backup boundaries. Use [execution and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) for continuation/retry, [visualization](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) for figures and comparisons, and [metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) for formulas.

## Find saved results

**Saved results** supports searching by experiment name, batch ID, or run ID, together with **In progress**, **Completed**, and **Needs attention** status filters. A matching run keeps its whole batch visible, including previous attempts, so progress and batch actions remain available. Status filters use current attempts: **Completed** requires every current run in the batch to be complete; **Needs attention** includes failed, interrupted, canceled, or unreadable results.

The displayed count is the number of visible saved runs. Filters stay selected while the result list refreshes. Choose a status directly in the selection bar; **All** removes only the status filter. The search field’s **Clear search** button removes only the search text. To restore the full list, clear the search, choose **All**, and set the group filter to **All groups**. The status choices stay visible, in two rows on narrow screens, and support keyboard arrow keys. On mobile, result rows become cards with labeled times. Each run keeps **Images** and its download visible; **More** contains available recovery and deletion actions. Batch headers keep **Analyze batch mean** visible beside their **More** menu. The Agent table remains horizontally scrollable.

Within a repetition batch in **Saved results**, rows are ordered by numeric **Run n of M** (1, 2, …, 10), including queued runs and retries. The order stays stable when a queued run starts; previous attempts remain in their separate table and entries without a valid iteration appear last. Batches keep their archive position.

## Organize results in shared groups

Use **Manage** to manage the same groups available in **Saved scenarios**, then check results and use **Move** to organize them. The group filter is shared between the two views. Follow the [shared group workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library#shared-groups) for creation, renaming, selection, moving to **Ungrouped**, deletion and refresh behavior.

New results from a selected saved scenario inherit its group when the submission is accepted, including a single run and unsaved editor changes. New unsaved inputs and ungrouped saved scenarios produce **Ungrouped** results. Later moves or deletion of the source scenario leave existing results in place. Retry, resume and **Add runs** retain the result set’s current group. See the [scenario group workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library#shared-groups) for details.

The group checkbox menu counts result sets: an entire repetition batch counts as one, and a standalone run counts as one. The result-list summary counts saved runs. A batch's previous attempts, retries and added runs share its membership. Group changes affect organization only; they do not change batch membership, source files, analysis hashes or batch means. **Delete group** preserves the results under **Ungrouped**; **More → Delete batch** deletes the batch's results after confirmation.

## Download selected results

In **Saved results**, check runs or batches, and choose **Results ZIP** from the **Actions** dropdown. **Select visible** respects the group, search and status filters. Selecting a batch includes all of its currently listed runs, including failed runs and previous attempts. The selected Run IDs are fixed when **Actions → Results ZIP** is pressed; runs added afterward require another download.

The outer ZIP contains one `[experiment name]-<run-id>.zip` per Run. Each inner ZIP has the same contents as the [individual result export](https://github.com/k-p2p-lab/kpl-v3/wiki/results#download-experiment-results). Download chart PNG/CSV ZIPs from the analysis window; the selection exports below provide chart CSVs and saved analysis JSON.

Runs are captured and streamed one at a time, so each has its own snapshot boundary; active runs remain partial snapshots. A missing or unreadable item stops the download. If transmission has begun, the browser receives an interrupted transfer rather than a completed archive with missing items. Refresh the list and retry after resolving the item or storage issue. Only the Run currently being read is protected from deletion. See the [bulk download API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#bulk-downloads) for preparation, expiry and concurrency limits.

After selecting results, **Actions → CSV ZIP** saves `results-csv-<UTC timestamp>.zip`. It contains one `[experiment name]-<run-id>-csv.zip` per selected Run. Each inner ZIP contains only the overview chart CSVs used by **Images**, across every category and protocol; PNGs, chart-definition JSON and source logs are excluded. Batch selection includes its currently listed individual Runs, including previous attempts, and does not add a batch mean. Use the batch analysis window to export its mean separately.

**Actions → Analysis JSON ZIP** saves `results-analysis-<UTC timestamp>.zip`. The ZIP directly contains one `[experiment name]-<run-id>-analysis.json` per selected Run, using the full saved analysis JSON rather than chart-definition JSON. The original JSON text is preserved without reserialization, including large integers and fields not displayed by charts. Batch selection includes individual Runs and previous attempts; export a batch mean separately from its analysis window.

The CSV and JSON exports reuse each Run's latest available completed analysis, including while verification or replacement is in progress. They do not force reanalysis; use **Reanalyze** first if a fresh snapshot is required. If no completed analysis is available, they submit or wait for background analysis. Runs are processed sequentially with progress and **Cancel**. Cancel stops browser preparation; accepted server analysis continues. Selected IDs are fixed when pressed, selection remains after completion or failure, and an unreadable/replaced analysis prevents a partial archive from being downloaded. The browser creates each ZIP with a 128 MiB combined archive limit; select fewer results if exceeded. The archive size limit does not bound total browser memory. Per-Run snapshots need not share a computation time.

## Queue actions for selected results

Check result sets or use the group checkboxes, then open **Actions**. **Start analysis** snapshots the selected Run IDs, expanding batches to their currently listed individual Runs and previous attempts without duplicates. Review the preview and choose **Queue analyses**. Existing queued/running jobs and valid completed analysis are reused; failed analysis can be requested again. Analysis of a queued/running experiment waits in the shared execution queue. Batch means remain a separate **Analyze batch mean** action, and a forced recomputation still uses **Reanalyze**.

**Retry failed runs** targets current batches with a failed or started interrupted attempt. A selected current failed Run refers to its batch: the preview includes that batch's unfinished failed/interrupted/canceled iterations, not just that one row. Completed iterations and previous attempts are preserved, and retries receive new Run IDs. Previous/superseded attempts, canceled-only batches and active batches are skipped. Review the scope and choose **Queue retries**. The server also refuses a retry while affected Run/batch analysis is active.

Submissions use the existing authenticated per-Run analysis and batch retry APIs, in order. The dialog distinguishes confirmed admissions/reuse, skipped items, failures, uncertain outcomes and items not yet submitted. A full analysis queue can leave a partial submission; inspect the report and use **Retry remaining** after capacity is available. Confirmed items are not submitted again within that preview. **Stop submitting** affects browser requests and undispatched items only; accepted server work continues. A timeout, transport error or uncertain server response is not retried automatically: inspect **Exp Progress → Execution queue** and refresh results before making a new selection. Closing the page does not submit the remaining items. See the [background analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis) for admission limits.

## Notes for individual results

Choose **Add note** or **Edit note** beside a run's name in **Saved results**. A short preview appears in its row; the editor shows the complete plain-text note and its last saved time. Notes are shared by logged-in viewers, work for queued/running/finished results, and support up to **16 KiB of UTF-8 text**. Select **Save note** to persist changes, or leave the text empty and save to clear it. **Cancel** discards the current draft.

Each run ID has its own note, including previous attempts in a repetition batch. Retrying an experiment creates a new run ID and does not copy or overwrite the old attempt's note. Notes survive Controller restarts and are saved separately in `current-run/<run-id>/note.json` and mirrored to the archive, so experiment finalization cannot replace them. The result ZIP includes that file once a note has been saved; clearing keeps an empty record to protect against stale edits. Result deletion also deletes its note, and backups must include local pending notes as well as archived copies.

Choose **Add batch note** or **Edit batch note** in a batch header to annotate the whole repetition batch, even while it is collapsed. Batch notes use the same editor and conflict protection, but are separate from each run's note. They remain attached to the batch ID across retries and individual-run deletion. **Delete batch** removes the batch note after all member deletions succeed. Batch notes are stored locally in `result-groups/<batch-id>/note.json`; include that directory in Controller backups. They remain editable with the NAS offline and are not included in an individual run ZIP.

If another window changes the note, saving reports a conflict and keeps your draft. Choose **Review latest note** to display the current saved version alongside your draft, then edit and save again if you want to replace it. Storage errors also keep the draft open. Lists carry only a bounded preview; full notes load when the editor opens and are not added to the dashboard SSE stream. See the [note API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#result-notes).

Completed batches expose **More → Add runs** to append more repetitions to the same batch. For example, 10 completed + 10 additional runs becomes a 20-run batch, and **Analyze batch mean** recomputes statistics over all 20 after completion. See [adding runs](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#add-runs-to-a-completed-group) for eligibility, limits, and recovery.

## Download experiment results

In the Dashboard, choose **Download results** on an experiment or in **Saved results**. For repeated runs, expand the [series header](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization#batch-mean-for-repetitions-of-one-experiment) to access each run's download, analysis and deletion controls. The saved list reads the Controller's data directory, so results remain accessible after a Controller restart. Use **Refresh** after restoring files from a backup. Running experiments offer **Download snapshot**. Sizes immediately show **Source**, the sum of uncompressed original files at the last list refresh. Running and queued results show **Live source**; refresh the list to update it. This value can differ from the downloaded ZIP size.

Each ZIP contains:

| File | Contents |
|---|---|
| `scenario.yaml` | Exact scenario submitted for the run |
| `experiment.json` | Original saved experiment metadata, state, seed, and job counters |
| `events.jsonl` | All event records saved at the export boundary; one JSON object per line, or an empty file when no events have been recorded |
| `observations.jsonl` | Group state/degree/clustering/scores and available protocol node/edge samples recorded about every five seconds during a run; older results can lack the file or edges |
| `note.json` | Optional shared result note, run ID, revision, and last saved timestamp; captured at the same export boundary |
| `metrics.json` | Session-window delivery bounds, starting-cohort results, coverage, pending/unknown counts, first remote latency, observed duplicates, control breakdown and recorded bandwidth totals/quality rebuilt from the same event-log prefix; historical definitions stay legacy |
| `export.json` | Export time, run state, active/partial flags, and the captured source file sizes |

The export captures local file boundaries and immutable archive references under the Controller's persistence lock and streams the ZIP after releasing that lock. Events appended later are excluded, so a slow download does not hold up telemetry writes. A completed run can still receive delayed telemetry: download again after collection has settled if you need those later records. `partial: false` indicates a terminal recorded run state, not a guarantee that no telemetry was lost. The archive does not contain message payloads, PCAP files, or the Prometheus/Grafana databases.

**Source / Live source** excludes analysis caches, generated images, export-time derived files, and filesystem overhead. The Dashboard does not measure ZIP size automatically. [Download API details](https://github.com/k-p2p-lab/kpl-v3/wiki/api#saved-results-and-downloads) define `sourceBytes`, explicit HEAD requests, and cache headers.

Saved-result lists and downloads require login. After [API login](https://github.com/k-p2p-lab/kpl-v3/wiki/api#authentication), reuse the cookie jar:

```bash
curl --fail -b "${KPL_COOKIE_JAR:?Log in first}" http://control-node:8080/api/v1/results
curl --fail -b "${KPL_COOKIE_JAR:?Log in first}" --output run-results.zip \
  http://control-node:8080/api/v1/experiments/RUN_ID/download
```

Replace `RUN_ID` with an ID from the saved list. Use the control node address printed by `access`.

Exports contain collected telemetry, including subscription-session start/checkpoint/stop evidence and recorded Agent termination confirmations. Peer retries, Agent queue backpressure, and graceful drains reduce loss but have finite bounds; forced termination does not drain the Peer. Source sequence gaps make missing receipts unknown. A download cannot recover missing events or reveal completely invisible sessions. `/api/v1/events` still returns only the latest 300 events, and the web event view displays the newest 40 from that buffer, while the ZIP reads the full saved log.

## Delete saved results

**Saved results → More → Delete** permanently deletes the selected run's scenario, metadata, notes, events, and live metric index after confirmation. Running/queued experiments, members of an active batch, and results being downloaded are protected. Deletion first synchronizes a tombstone and its parent directories to local storage, then removes local records and their in-memory archive bookkeeping. The archive worker removes NAS files afterward, retrying if unavailable. Successful local deletion changes the storage revision so other open dashboards refresh their saved lists even while the NAS is unavailable. The deletion API is `DELETE /api/v1/results/{id}` with the login session. It does not stop Peers; previously scraped Prometheus/Grafana history remains. Deletion markers prevent late telemetry from recreating a deleted result; preserve them with Controller data in backups and migrations. See the [REST API guide](https://github.com/k-p2p-lab/kpl-v3/wiki/api) for status codes and download headers.

List inspections do not block deletion. An explicit ZIP size request (`HEAD`) briefly protects an archived run while opening NAS source files; deletion can return `409` during that step. After capture, size calculation does not retain the deletion guard. Actual ZIP downloads (`GET`) protect their captured result until the request finishes. The delete request has a 30-second browser timeout; on timeout the Controller may still finish, so refresh or retry the same result. A slow follow-up list refresh does not keep the dialog controls disabled.

The series header's **More → Delete batch** confirms the saved-run count and deletes the entire batch through `DELETE /api/v1/result-batches/{batchId}`. Unlike individual-source deletion, this also removes the separate `batch-analyses/{batchId}` mean files and cancels pending analyses. All members are checked for activity/downloads before deletion starts. A storage error can leave partial progress; refresh and retry after resolving the error. Existing Prometheus/Grafana history remains.

Interrupted deletion remains retryable after the original experiment metadata has already been removed. The local deletion fence keeps the result hidden and its recorded batch outcome is retained while remaining local/archive files are cleaned. Remote deletion is marked complete only after the archive parent directory is synchronized; a sync failure retains retry state rather than silently abandoning remote leftovers.

For several result items, check Run or batch units, then choose **Actions → Delete selected…**. **Select visible** follows the current filters. The confirmation shows the total count and previews up to ten selected names and IDs. A selected batch includes all current and previous Runs, its mean analyses and notes. Up to 2,000 selected items are supported; a batch counts as one item. The operation uses the same individual and batch deletion APIs described above.

**Cancel** preserves selection. After confirmation, selection changes and dialog dismissal are locked until processing finishes or stops. Busy items remain selected while other eligible items are deleted. A timeout, network error or other request failure stops later requests; a batch storage failure may already have removed some members. Confirmed deletions stay deleted, and only unresolved items remain for **Retry deletion**. Refresh/retry confirms uncertain responses safely; already absent items count as completed. Closing the page does not undo accepted requests. This is not an all-or-nothing transaction; a selected batch refers to its complete membership when the server processes that request.

## Analysis and image retention

A run's raw export and its computed analysis have different boundaries. **Download results / Download snapshot** captures the source files when exporting. **Download analysis JSON** uses the boundary recorded by the completed analysis job; logs appended later do not enter that artifact until a fresh analysis runs. Compare `export.json.exportedAt` with analysis `asOf`/job `snapshotAt` when checking totals.

| File / artifact | Location and contents |
|---|---|
| `analysis-job.json` | Stored beside the run files after analysis is requested; current attempt, state, progress and source boundary |
| `analysis-result.json` / `analysis-result-next.json` | Server analysis slots selected by job metadata: main metrics, research messages/populations/evidence, derived graph and bandwidth timelines, distributions and fits |
| `analysis-summary.json` / `analysis-summary-next.json` | Matching compact comparison slots; keeps aggregates/distributions/fits and message count while omitting per-message paths and source timelines |
| PNG / chart CSV / chart-definition JSON | Generated by the browser from the overview, message or comparison view; expand a title to download individually. **Download ZIP** saves all graph protocol variants regardless of the displayed protocol or collapsed titles |
| Imported v2 files / comparison selection | Kept in the browser view; not uploaded to the Controller or saved as a server comparison job |

Server analysis files are not included in **Download results** ZIPs. Use the analysis download endpoints to retain computed JSON, and save chart downloads separately. A comparison ZIP records the generated charts, not the full source archives or imported files needed to rerun the analysis. Keep those sources and the selected Series/Case/parameters with the software revision.

Completed analysis survives Controller restart in the data volume. A new attempt replaces the current cache; download it first if an older analysis boundary must be retained. Accepted server calculations continue after closing the browser; image conversion and comparison calculations run when the view is reopened/recreated. A browser download is not a server-rendered image archive. Failed/interrupted/canceled jobs can be retried, as defined in the [background API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis). Deleting an eligible saved run removes these analysis files with its source records.

Repetition **Analyze batch mean** jobs are stored separately in `<data-dir>/batch-analyses/{batchId}/job.json` with `result.json` and `result-next.json` as publication slots. Their artifacts contain equal-run means, sample SDs, valid counts and compact inputs for reproducing overview charts. Individual-source deletion leaves an existing batch snapshot on disk; reanalysis after membership changes replaces the current batch files. Download analysis JSON or the mean PNG/CSV ZIP, and include `current-run`, `runs`, `batch-analyses`, and `result-groups` in server backups. See [batch means](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization#batch-mean-for-repetitions-of-one-experiment) for eligibility, exclusions and sample-count semantics. Backups must preserve both slots and their job metadata.

### Source changes and reliability

Individual and batch analyses write replacements into the inactive slot and synchronize each file and its directory before atomically publishing the completed job metadata. The previous saved-analysis reference remains readable if artifact publication fails, including when the full analysis was written but its compact summary failed. Job metadata selects one matching full/summary pair; interrupted replacement files cannot be served under the previous analysis ID. Legacy metadata selects the original filenames. On recovery, job metadata must contain exactly one JSON document and a valid slot; trailing non-whitespace data or an invalid slot is a storage error and cannot authorize serving a cached artifact.

Analysis reuse compares sampled fingerprints of `scenario.yaml`, `experiment.json`, `events.jsonl` and `observations.jsonl`. A cheap source revision detects potential changes without reading NAS logs during list/status requests. **Images · Check** and **Batch mean · Check** verify changed hints in a bounded background worker. Matching samples and analysis versions reuse the original artifact and snapshot, including after timestamp changes. This can miss same-size edits outside the sampled positions; **Reanalyze** always reads the inputs and computes again. See the [sampling contract](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis) for the byte limit, position selection and hash format. Batch fingerprints also account for membership and attempt outcomes; excluded runs’ unused logs and notes do not invalidate their means. Existing full-hash artifacts stay cached while their source revision is unchanged; a later revision change establishes a sampled baseline through one calculation. Artifacts without a hash also need a baseline. Existing completed analyses and downloads remain available while checking or replacing them.

Controller-managed log sealing and Local → Archived moves preserve the source revision when only the file layout changes, so reopening an unchanged individual or batch analysis needs no extra NAS log hash pass. The local archive manifest records the matching layout fingerprint and original revision; it remains valid after restart only while that fingerprint matches. Late telemetry or source replacements invalidate it, including same-size rewrites with restored mtime. An interrupted move or restored legacy archive can require one normal hash check. Saving identical experiment metadata keeps its existing file and does not queue another archive or verification.

**Mean metrics and contributing run counts** includes started attempts, failures, cancellations, interruptions and retries, as well as warnings about incomplete evidence and changed execution environments. Failure rate is failed attempts divided by all recorded started attempts; never-started queued records are excluded. The success-only mean still uses current completed iterations. Deleting a known attempt retains its outcome in batch metadata; outcomes deleted before this accounting existed are reported as unknown.

Environment groups retain Controller/Agent build identity, actual Peer image identity when available, Agent instances and capacities. Legacy missing records are explicit. These records do not capture all host-load or network changes, so inspect differing environments before combining results.

During an active run, **Recording experiment data…** and **Cleaning up Peers and collecting final logs…** use neutral text. Queued runs do not show a redundant cleanup-pending warning. A completed single run that retains Peers shows **Peers retained · Recording experiment data…**. Cleanup failures, incomplete or unverified data, and interrupted collection still use warnings; fully collected and cleaned runs omit the extra line.

Analysis reservations share the experiment execution queue. A queued analysis holds no source descriptors and does not prevent eligible result archival; the worker captures the current local/archive layout when it starts. **Exp Progress → Execution queue** shows its order and cancellation control. Existing completed analysis and downloads remain readable while queued. See [queue operation](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#queue-the-next-experiments).

Final collection retries an Agent's recognized pending-log response within the [scenario collection budget](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference), preserving accepted events and waiting for Controller acknowledgment. `175 remaining` means 175 unacknowledged events for that Run, not files. A recovered delivery can complete the Run normally; exhausted delivery time or a storage failure keeps `DataState: incomplete` and stops remaining repetitions of that batch. Cleanup success alone does not prove data completeness. Late delivery does not automatically erase a previously recorded integrity warning. The [Agent API](https://github.com/k-p2p-lab/kpl-v3/wiki/api) defines request limits and compatibility with older Agents.

## Local recording and archive storage

The Controller treats `runs/` as potentially slow external storage. New runs record scenario, state, telemetry, observations and notes in **`<data-dir>/current-run/<run-id>/` on local storage**. Only mount `runs/` on the NAS; keep the data directory itself and `current-run/` local and persistent. Existing NAS results are discovered in the background at startup and approximately once per minute, without copying their large logs back onto local storage. Initial discovery can take time; the storage status line distinguishes discovery from an empty archive.

A single archive worker copies eligible results to `runs/`, synchronizes and checks their SHA-256 digests, publishes an archive manifest, and then removes copied local logs and large per-run analysis files. Initial archives use a hidden `.incoming-<run-id>` directory before publication. A small local index remains in `current-run/`: scenario, experiment metadata, note, analysis job status, and `.kpl-archive.json`. This intentional metadata retention makes lists, notes, deletion and recovery decisions independent of NAS latency. Run notes are saved locally immediately and mirrored later. Batch notes remain in the separate local `result-groups/` directory.

Individual copies use KPL-reserved `.incoming-<random>` files inside that Run directory. If the Controller is forcibly terminated, the next transfer to the same directory removes abandoned regular files with this reserved name format before creating a new temporary file; this applies to both initial staging and already published Runs. The random suffix contains at least 26 uppercase RFC 4648 base32 characters. Other hidden files, symlinks, directories and published objects are preserved. Keep user files outside this reserved temporary namespace. Cleanup uses the single archive worker and does not scan every NAS Run.

Copying and hashing also require the complete captured file length. An early end of file, including a source truncated after capture, fails the transfer before publication or local cleanup; matching checksums of a shortened prefix do not certify a complete archive.

When resuming an interrupted cleanup or reusing an archived artifact, the worker checks the remote object's current size and SHA-256 before removing the remaining local copy. A previously published manifest alone is insufficient. Missing, truncated, or corrupted remote objects defer cleanup and preserve local bytes; restore the recorded archive object before retrying.

The worker leaves active/queued runs, runs with known live Peers, and active analysis jobs local. It waits for a five-second quiet period on both open logs before sealing either one, and pauses copying and verification between 1 MiB chunks while an experiment is running. Each background copy/verification pass defaults to an idle limit of **128 MiB/s**. Set `KPL_ARCHIVE_MIB_PER_SECOND` or the Controller's `--archive-mib-per-second`; `0` removes idle throttling while retaining experiment pauses. Copy and full destination SHA-256 verification must both finish before local bytes are removed, so complete archive throughput is lower than the per-pass limit. Achieved speed also depends on storage, network and hashing performance. Explicit downloads/analysis use their existing read paths rather than this background limiter. Already issued filesystem operations cannot necessarily be canceled; a shared NAS/experiment NIC is not physically isolated.

For Swarm, persist a custom rate with `bin/kpl config set KPL_ARCHIVE_MIB_PER_SECOND=256` and apply it through normal image deployment/maintenance. The setting is captured at Controller startup, so changing configuration does not alter a copy already running in the old process. The effective limit is reported by the [storage-status API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#result-storage-status). The single NAS worker, full checksum verification and verified-before-cleanup rule remain in effect.

Logs are sealed into immutable segments before transfer. Late telemetry is always appended locally, even after the earlier log was archived. Result downloads and analysis read the archived segments plus the captured local tail as one logical log, without double counting a segment left behind by an interrupted cleanup. **Use the download/analysis API for a complete result**: after late telemetry, the NAS `events.jsonl` alone may be only the first segment. Preserve `.kpl-archive.json` and all segment/object files when copying archive directories manually.

**Local**, **Archive pending**, **Archiving**, **Archived** and **Archive missing** describe storage separately from experimental success/failure. A NAS outage preserves local data and does not stop local recording or metadata operations. Archived source downloads and analyses still need the NAS. A blocked mount can occupy the single archive worker or either of two bounded NAS readers, but no NAS filesystem operation holds the Controller's experiment persistence lock. Reader cancellation is checked before opening remote sources and after acquiring read capacity; canceled waiters release their slots and source pins. Already-issued filesystem calls may still wait for the mount to recover. Unfinished transfers are retried after restart; a restarted experiment itself remains interrupted and requires the existing continuation/retry workflow.

Saved results automatically follows storage changes through the lightweight storage-status poll (normally every 15 seconds while the page is visible), even after all experiments and analysis jobs have finished. A changed storage revision refreshes the local result index; an unchanged revision does not repeatedly reload the full list. Returning to the page checks again. Changes arriving during a list request are fetched afterward, and a failed refresh retries on a later storage poll without clearing the displayed results. Late notes or telemetry can move an archived result back to **Archive pending** until the new local data is archived. Byte-identical metadata rewrites update the manifest's local file timestamps without re-uploading the source files.

The storage status line distinguishes copying, verification, finalization, archive discovery/deletion and **Archiving paused while experiments are running**. These are normal activity states. It warns when an archive I/O step has no reported progress for over 15 seconds, rather than when the entire worker cycle takes 15 seconds. Existing transfer limits and experiment pauses still apply.

Storage errors include their detail in the status line. **Archive unavailable** means that the archive directory or its identity cannot be accepted; it does not by itself establish a NAS outage. A damaged result, import conflict or deletion failure instead reports deferred archive work, and other eligible results continue through the worker. A failure to inspect local free space reports that space as unknown. The API exposes these categories as `errorKind`; see the [REST API guide](https://github.com/k-p2p-lab/kpl-v3/wiki/api).

For `.kpl-store-id: permission denied`, match NAS access to the Controller's effective UID/GID using [archive directory permissions](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#archive-directory-permissions). The supplied image fixes that identity and prepares new local volume directories; existing NAS ownership and ACLs must allow it. A confirmed reconnect needing a new identity tests write access before verifying historic results. Hover over the status line to read the full failure and current error.

During a run, local space and recording failures are checked about once per second. Falling below the threshold or a log/metadata write error fails the active run, triggers cleanup and cancels its queued remainder. Incomplete data is explicitly marked; failed metadata writes are retried once storage recovers. This is a guard, not a hard quota: a burst can fill the disk between checks, and filesystem I/O can still stall. The next run waits for enough local space.

The CLI and Swarm deployment default to requiring **1 GiB free locally before starting a run**. Set `--run-min-free-bytes` or `KPL_RUN_MIN_FREE_BYTES` (for example `bin/kpl config set KPL_RUN_MIN_FREE_BYTES=2147483648`), then redeploy; `0` disables free-space checks. A new submission below the threshold receives `507`. A repetition batch waits before its next run and remains cancelable; archival can free space while it waits. This is an admission threshold, not a reservation or a per-run size limit: provision enough local space for the largest run, analysis output, and any NAS outage backlog.

After the first successful connection, `.archive-store-id` locally and `runs/.kpl-store-id` identify the archive destination. Initial creation is exclusive and synchronized so concurrent readers cannot overwrite the identity chosen by the worker. If the mount disappears or a different destination appears, copying is deferred instead of filling the directory beneath a missing mount. Ensure the intended NAS is mounted before the first initialization, and preserve both identifiers in backups. A missing local identity with retained archive references also requires verified reconnection. Do not delete the markers to bypass destination checks.

If the intended archive is mounted but its identity is missing or changed, select **Saved results → Reconnect archive**, confirm the mount, and select **Confirm reconnect**. The request is queued without waiting for NAS I/O. The archive worker compares the remote objects referenced by the local index against their recorded size and SHA-256. The Dashboard confirmation permits isolating missing Run directories or objects: those Runs keep their local index and remaining bytes, receive **Archive missing**, and do not prevent other results from being archived to the confirmed destination. Existing objects still undergo checksum verification even if another object is missing. Damaged objects, unfinished imports, legacy references without SHA-256 evidence, or a destination that changes during verification continue to block reconnection. The [reconnection API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#result-storage-status) retains strict verification by default; the Dashboard explicitly enables the missing-Run option. Confirming the intended mount remains necessary, including when all old Run directories are absent.

Reconnection uses the existing experiment pause and transfer limits. Saved results shows queued, verifying or failed status and error details; a failed request requires another explicit request after the cause is resolved. A successful reconnection resumes normal archive discovery and transfer. Missing Runs report deferred work rather than making the whole archive unavailable. Their source downloads remain unavailable, and the local missing-data status survives Controller restart. Existing completed analysis JSON and summary downloads remain available if that artifact independently passes its recorded size and full SHA-256. Restore the original referenced objects at their original paths; the worker checks that all objects exist, verifies their sizes and SHA-256, and then clears **Archive missing**. Remaining local bytes are preserved until recovery. This operation does not copy or reconstruct missing data from an old destination.

## Storage and backups

In Swarm with `KPL_STACK_NAME=kpl`, the `kpl_controller-data` volume on the control node is mounted at `/var/lib/kpl/data`. Live files and the retained metadata index are under `current-run/<run-id>`; archived objects are under `runs/<run-id>`. Ordinary service recreation and `kpl swarm remove` preserve the volume. There is no automatic raw-event retention limit or cross-node replication.

Preserve the entire Controller data directory, including hidden entries:

| Content | What it preserves |
| --- | --- |
| `current-run/` | Local run files, unarchived telemetry, current notes/metadata, and the retained archive index |
| `runs/` | NAS/local archive, including all hidden manifests, immutable segments and analysis objects |
| `.archive-store-id` | Local archive destination identity; retain the matching `runs/.kpl-store-id` |
| `.archived-deletions/` | Completed archive deletion bookkeeping |
| `scenarios/` | Reusable scenario library |
| `library-groups.json` | Shared groups and memberships for saved scenarios and result sets |
| `library-group-admission.json` | Temporary local record for recovering an interrupted result group assignment; preserve when present |
| `result-groups/` | Batch notes, committed totals, admission journals, current-attempt ownership and deleted-attempt outcomes |
| `run-ownership/` | Durable Agent ownership used for Peer cleanup after restart or attempt deletion |
| `cleanup-pending/` | Pending Peer cleanup obligations that survive result deletion; cleared only after confirmed cleanup |
| `run-submissions/` | Initial submission receipts used to prevent duplicate execution |
| `batch-analyses/` | Saved repetition means |
| `agent-capacities.json` | Per-Agent capacity overrides keyed by Agent ID |
| `host-availability.json` | Swarm host placement holds retained across Agent replacement and host reboot |
| `host-reboot-fences.json` | Possible reboot dispatch identities that prevent old-boot reuse after cancellation or Controller restart |
| `host-reboots/` | Saved host reboot requests, immutable targets and observed outcomes |
| `.deleted-results/` | Deletion markers that prevent late telemetry recreating removed runs |
| `logs/` | Rotating access and authentication history |

If group assignment is interrupted, Controller startup checks the local batch commit record. It preserves the current membership of an accepted batch and rolls back the pending assignment of a batch that was not accepted. It then removes `library-group-admission.json`; later manual moves or group deletion are preserved. An unreadable recovery or batch record stops startup with an error so the Controller does not guess which assignment to keep.

A run ZIP preserves one experiment, not the entire Controller. Back up Prometheus and Grafana volumes separately for their history/settings; see [monitoring retention](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#retention-and-operation). Restoring run files makes results available; it does not restore sessions, live counters, or execute unfinished runs automatically. Use [recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) deliberately. See [deployment storage and restart](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#data-storage-and-restart) for volume location, write durability, and shutdown conditions.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko).
