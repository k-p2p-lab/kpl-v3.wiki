# Scenario Library

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

The Dashboard stores reusable, validated YAML scenarios on the Controller. Library records are independent of experiment results: saving a scenario does not run it, running edited YAML does not save it automatically, and deleting either record does not delete the other.

## Use the library in the Dashboard

1. Open **Run experiment**. The **Saved scenarios** list is loaded from the current Controller.
2. Choose **+ New**, enter a descriptive **Saved scenario name**, and edit the YAML.
3. Choose **Save scenario**. The saved item becomes the selected record.
4. Click a saved scenario’s name (**Load →**) to replace the name and YAML in the editor. The selected item is highlighted with **Editing**.
5. Edit either the name or YAML and choose **Save changes** to update the selected record. Choose **Save as new** to keep the original and create another record.
6. Choose the trash icon, then **Confirm delete**, to remove a record; **Cancel** keeps it. The refresh icon reloads the list from the Controller.

To add files from your device, use **Choose files** in the **Scenario editor** header. On mobile, open **+ New** or **Editor** first. Select UTF-8 `.yaml` or `.yml` files, each up to 1 MiB, with at most 100 files and 16 MiB in one selection. Saved names use the filename without its last extension: `mesh.er.yaml` becomes `mesh.er`. The YAML's top-level `name` stays unchanged.

- **One file:** its contents become a new unsaved draft. Review the name and YAML, use **Validate**, then choose **Save scenario**.
- **Multiple files:** a review list shows each saved name and status while preserving the current editor draft. Uncheck files to exclude them, then choose **Import selected** to validate and save the selected files sequentially. Empty, unreadable, invalid UTF-8, oversized files, and duplicate saved names within the selection are identified separately. **Cancel** or **Done** returns to the retained draft.

File selection alone does not save or run scenarios. During an import, **Stop after current** finishes the current request and leaves the remaining files in the review. Closing the editor during saving has the same effect; reopening retains the review and acknowledged saves. Closing during the initial device read cancels that read without changing the draft. Already saved files are excluded from retries. If only group assignment fails, **Import selected** retries that assignment without creating another scenario. A **Status unknown** row means the server may have saved the file; it stops the queue and cannot be retried from that review. Leave the review, refresh the saved list, and check for the scenario before selecting that file again.

On desktop, the library and editor appear side by side. On mobile, switch between **Saved scenarios** and **Editor**; loading an item opens the editor without automatically opening the keyboard. File import, YAML editing and saving controls stay in the editor view. The saved list scrolls independently, with compact search and selection controls above it and run controls below either view. Loading a scenario or changing its selection preserves the saved list's scroll position. Search by name or ID to filter the library while preserving the current editor contents and most-recent-first order. The summary shows how many items match; clear the search to restore the full list.

**New** resets the editor to the built-in example and clears the selected record. Loading another item, choosing one file, or starting a new one replaces unsaved editor changes without a recovery copy. Multiple-file review preserves the draft and hides the editor heading and run controls to give the file list more space. **Cancel** or **Done** restores them. With no saved scenarios checked, **Run** executes the YAML currently in the editor and can run it 1–100 times whether it has been saved or not.

Names are trimmed, required, limited to 128 Unicode characters, and cannot contain control characters. YAML is required, limited to 1 MiB, and must pass normal scenario validation before it is stored. Names do not have to be unique; each record receives its own generated ID. The list is ordered by most recent update.

The library name and YAML's top-level `name` are independent: the former labels the saved editor input, while the latter names experiment runs. Saving validates the [scenario schema](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference); it does not reserve Agent capacity or test Docker, kernel support, or connectivity.

## Run selected scenarios

In **Saved scenarios**, check the scenarios to run, or check **Select visible** for the current group/search matches. Set **Runs**, then choose **Run selected** in the footer. Checkboxes are always visible. Uncheck every scenario or choose **Clear** to return to running the editor YAML.

Open **Queue help** in the dialog header for a reminder of selection and repetition behavior. It opens over the workspace without reducing the list height. Press **Escape** or click outside the help to close it; closing help with Escape keeps the scenario dialog open.

**Runs** applies to each selected scenario. For example, three selected scenarios with **Runs = 4** register 12 Runs. Registration follows the library's most-recent-first order at the start of the operation. Each scenario creates its own submission and result batch; its repetitions execute before the next submission. Other users' submissions can join the FIFO between these registrations. The [experiment queue](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#queue-the-next-experiments) retains its cleanup, cancellation and timing rules.

Each scenario's stored YAML is fetched when its submission is prepared. Unsaved editor changes are excluded and the editor draft is preserved. The button shows registration progress. Selection, Runs, editing and group changes are locked during registration. Closing the dialog leaves registration running in the current page; keep the browser page open until all submissions are acknowledged. Accepted work continues on the Controller after the page closes.

Registration is not an all-or-nothing transaction. If a read or submission fails, registration stops and the error shows how many scenarios and Runs were confirmed. Earlier submissions continue. Keep the same checked scenarios and **Runs**, then choose **Run selected** again: confirmed submissions are skipped, and an uncertain submission reuses its exact YAML and idempotency key. The pending registration is retained in the same tab's session storage when available, so selecting the same set and Runs after a page reload can resume it. If browser storage is unavailable, this recovery lasts only while the page stays open. Changing the selection or Runs starts a new registration; clicking again after all submissions succeed also starts new Runs. No rollback removes already accepted work. Selection supports up to 2,000 scenarios; each submission keeps the normal 1–100 Runs limit.

## Download selected scenarios

In **Saved scenarios**, check the desired items and choose **Actions → Scenarios ZIP**. **Select visible** selects the current group/search matches. The ZIP contains one `<saved scenario name>.yaml` per selected record, with its stored YAML unchanged. Unsaved editor changes are excluded. Filenames preserve Unicode, replace unsafe characters, shorten long names, and add numeric suffixes when names collide. Extract the YAML files to import them with **Choose files**; group membership is not part of the YAML export.

Preparation and download limits are defined in the [bulk download API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#bulk-downloads).

## Delete selected scenarios

Check saved scenarios or use the **Select visible** checkbox, then choose **Actions → Delete selected…**. Review the total count and the preview of up to ten names and IDs before confirming. Cancel keeps selection. Successful items leave the list; unresolved items stay selected for retry. An uncertain request stops later requests, and retrying an already absent record confirms completion. The 2,000-item selection limit applies; earlier deletions are not rolled back.

Deleting saved scenarios preserves experiment results and the current editor draft. If the loaded saved record is deleted, the draft becomes unsaved; saving it creates a new record. Group membership is removed through the existing scenario deletion API. Results produced from those scenarios are retained.

## Shared groups

**Saved scenarios** and **Saved results** use the same groups. The **Groups** checkbox menu shares its filters between these views in the current page. Click an enabled option's checkbox, name, count or row padding to toggle it; the menu stays open and retains its scroll position for multiple selections. Clearing **All groups** also keeps the menu open when the list becomes empty; if the surrounding page moves, the menu follows its **Groups** button. Check several groups to show their combined items; **Ungrouped** includes items without a group. **All groups** selects every group, shows a mixed state for a subset, and hides every group when unchecked. Search and result status filters further narrow the list. Changing group filters clears item selection.

In both views, the selection count and **Actions** controls stay in place. With nothing checked, they show **0 selected** and selection actions are disabled. In **Saved scenarios**, the destination selector and **Move** button are inside **Actions**; **Saved results** keeps them beside the selection count. Checking items, using **Select visible**, or clearing the selection preserves the list position and keyboard focus. Scenario loading and selection changes also keep existing list rows in place. The controls use a compact layout on narrow screens. Group and search filters still change the visible items.

1. Open **Manage**, enter a name, and choose **Create**. Use a group's **Edit** button to rename it or choose **Delete group** and confirm.
2. Check individual items or the **Select visible** checkbox, which respects group, search and result status filters. The master checkbox shows a mixed state when only some visible items are checked. Unchecking it removes only visible items from selection; search-hidden selections remain counted and display a hidden-item count.
3. In **Saved scenarios**, open **Actions**, choose one destination and **Move**. In **Saved results**, use the destination selector and **Move** in the selection toolbar. Choose **Ungrouped** to remove group membership. **Clear** removes all item selections while keeping the controls in place. Selecting in the other list starts a new selection for that list.

In **Manage**, use a group's **Move up** or **Move down** button to change its position. Each move saves immediately and updates the shared group filters and destination lists in both views. The order survives refresh and Controller restart; a new group is appended at the end. **All groups** and **Ungrouped** keep their fixed positions. Reordering preserves names, memberships and item selections.

Each saved scenario or result set belongs to at most one group. A repeated experiment's entire batch is one result set, including previous attempts, retries and later added runs; a standalone run is one result set. Moving a batch keeps these runs together. **Delete group** removes the group and leaves its saved scenarios and results available under **Ungrouped**. The separate **Delete batch** result action deletes the batch's saved results after confirmation.

New scenario saves, including **Save as new**, use the group selected when saving starts. Multiple-file import captures that group when the review opens and displays it above the list, so a later filter change does not redirect the import. **All groups**, **Ungrouped**, multiple checked groups, or no checked groups create ungrouped scenarios. Exactly one named group assigns new scenarios to that group. Saving changes to an existing scenario retains its membership.

Running a selected saved scenario automatically places its new results in that scenario's current group on the server. This also applies when the editor contains unsaved changes: **Run** executes the editor YAML and uses the selected saved item only to find its group. Both a single run and all repetitions inherit the group when the new submission is accepted. An ungrouped saved scenario or a new unsaved input produces **Ungrouped** results, regardless of the active filter. After acceptance, the Dashboard refreshes group membership so the results appear in the matching group.

Moving or deleting the source scenario later leaves existing results in their own group. Results moved with **Move** keep that choice across retries, resumes and added runs. Those operations retain the existing result group's membership. Group lookup or persistence errors prevent a new submission from starting; resolve the reported error and submit again.

Groups and memberships are shared with other viewers and survive Controller restarts in local `<data-dir>/library-groups.json`. Include this file in Controller backups. Use the list refresh or **Manage → Refresh** to fetch changes from another browser. Concurrent updates report a conflict and reload the current groups before another attempt; an uncertain write requires a refresh. Group names, limits and API contracts are defined by the [shared library groups API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#shared-library-groups).

## Validate editor contents

Click **Validate** beside **YAML scenario** to check the current text with the same parser used for saving and running. The panel below the editor shows success with the scenario name and phase count, or the reason validation failed. YAML diagnostics include line numbers when available; configuration errors identify the relevant field or phase. Long errors can be scrolled and copied.

Validation reuses the login session, requires no saved scenario name, and does not save or start anything. YAML must contain a single document and fit within 1 MiB. Editing the YAML, choosing **New** or one file, or loading another scenario clears the previous result; late responses for older text are ignored. Multiple-file review preserves the existing draft and its validation state. Request/network failures are distinguished from invalid YAML. A successful check does not test Agent capacity, Docker support, or runtime connectivity.

## Estimated finish times

See [execution time estimates](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#estimated-finish-times) for live progress forecasts and their uncertainty.

## REST API

Request bodies, responses, limits, and curl examples are in the [scenario library API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#scenario-library).

## Storage and backup

Records are stored as individual JSON files under `<data-dir>/scenarios`. Swarm mounts the Controller's persistent data volume at `/var/lib/kpl/data`, so ordinary service restarts and `kpl swarm remove` preserve the library. Back up the entire Controller data directory to keep both the scenario library and experiment results. The library is local to that Controller and is not replicated between control nodes.

The Controller writes each record through a temporary file and atomic filesystem operation. It rejects malformed or unexpected record content when listing or loading the library rather than returning a partially trusted scenario. Cached list summaries are revalidated after a file replacement or in-place rewrite, including changes that preserve the file size and modification time.

Storage, payload limits, and validation are implemented in [`internal/controller/scenarios.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/scenarios.go); the editor workflow is in [`internal/webui/static/app.js`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/webui/static/app.js).

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko).
