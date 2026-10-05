# Scenario Library

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

The Dashboard stores reusable, validated YAML scenarios on the Controller. Library records are independent of experiment results: saving a scenario does not run it, running edited YAML does not save it automatically, and deleting either record does not delete the other.

## Use the library in the Dashboard

1. Open **Run experiment**. The **Saved scenarios** list is loaded from the current Controller.
2. Choose **+ New**, enter a descriptive **Saved scenario name**, and edit the YAML.
3. Choose **Save scenario**. The saved item becomes the selected record.
4. Click a saved scenario’s name (**Load →**) to replace the name and YAML in the editor. The selected item is highlighted with **Editing**.
5. Edit either the name or YAML and choose **Save changes** to update the selected record. Choose **Save as new** to keep the original and create another record.
6. Choose the trash icon, then **Confirm delete**, to remove a record; **Cancel** keeps it. The refresh icon reloads the list from the Controller.

To add a file from your device, use **Choose file** in the **Scenario editor** header. On mobile, open **+ New** or **Editor** first. Select a UTF-8 `.yaml` or `.yml` file up to 1 MiB. Its contents become a new unsaved draft, and **Saved scenario name** is filled from the filename without its last extension: `mesh.er.yaml` becomes `mesh.er`. Review the name and YAML, use **Validate**, then choose **Save scenario** to add it to the library. File selection alone does not save or run the scenario, and it leaves the YAML's top-level `name` unchanged.

On desktop, the library and editor appear side by side. On mobile, switch between **Saved scenarios** and **Editor**; loading an item opens the editor without automatically opening the keyboard. The run controls remain visible below either view. Search by name or ID to filter the library while preserving the current editor contents and most-recent-first order. The summary shows how many items match; clear the search to restore the full list.

**New** resets the editor to the built-in example and clears the selected record. Loading another item, choosing a file, or starting a new one replaces unsaved editor changes without a recovery copy. The **Run** button always executes the YAML currently in the editor and can run it 1–100 times whether it has been saved or not.

Names are trimmed, required, limited to 128 Unicode characters, and cannot contain control characters. YAML is required, limited to 1 MiB, and must pass normal scenario validation before it is stored. Names do not have to be unique; each record receives its own generated ID. The list is ordered by most recent update.

The library name and YAML's top-level `name` are independent: the former labels the saved editor input, while the latter names experiment runs. Saving validates the [scenario schema](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Reference); it does not reserve Agent capacity or test Docker, kernel support, or connectivity.

## Validate editor contents

Click **Validate** beside **YAML scenario** to check the current text with the same parser used for saving and running. The panel below the editor shows success with the scenario name and phase count, or the reason validation failed. YAML diagnostics include line numbers when available; configuration errors identify the relevant field or phase. Long errors can be scrolled and copied.

Validation reuses the login session, requires no saved scenario name, and does not save or start anything. YAML must contain a single document and fit within 1 MiB. Editing the YAML, choosing **New** or a file, or loading another scenario clears the previous result; late responses for older text are ignored. Request/network failures are distinguished from invalid YAML. A successful check does not test Agent capacity, Docker support, or runtime connectivity.

## Estimated finish times

See [execution time estimates](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments#estimated-finish-times) for live progress forecasts and their uncertainty.

## REST API

Request bodies, responses, limits, and curl examples are in the [scenario library API](https://github.com/k-p2p-lab/kpl-v3/wiki/API#scenario-library).

## Storage and backup

Records are stored as individual JSON files under `<data-dir>/scenarios`. Swarm mounts the Controller's persistent data volume at `/var/lib/kpl/data`, so ordinary service restarts and `scripts/swarm.sh remove` preserve the library. Back up the entire Controller data directory to keep both the scenario library and experiment results. The library is local to that Controller and is not replicated between control nodes.

The Controller writes each record through a temporary file and atomic filesystem operation. It rejects malformed or unexpected record content when listing or loading the library rather than returning a partially trusted scenario.

Storage, payload limits, and validation are implemented in [`internal/controller/scenarios.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/scenarios.go); the editor workflow is in [`internal/webui/static/app.js`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/webui/static/app.js).

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Library-KO).
