# Dashboard Guide

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

Open the Controller address from `bin/kpl swarm access` and log in with the configured account. This guide covers live panels and controls. Use [experiment execution and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments) to run work, [saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results) to preserve it, and [topology](https://github.com/k-p2p-lab/kpl-v3/wiki/topology) to interpret nodes and edges.

## Built-in Dashboard visualization

Use the tabs beneath **Metrics** to switch between **Network Overview**, **Exp Progress**, **Agent Status**, **Controller & Services**, **Recent Network Events**, and **Saved Results**. One workspace is displayed at a time; the metrics row remains available above every tab. Keyboard users can use **Skip to dashboard** to move past the header.

The header's **Tools** menu contains **Prometheus**, **Grafana**, and **Log out**. Secondary actions are grouped in menus such as **More**. Open a menu with Enter/Space; Up/Down and Home/End move between available actions. Escape closes it and returns focus to its button. Clicking outside also closes it.

Open **Version** beside the workspace title to inspect the running Controller's release version, source revision, build time, Go version, binary SHA-256, deployment image and full image digest. The panel floats beside its trigger without moving Metrics or the workspace below. Click or drag the text to select and copy it while keeping the panel open. Close it with **Version**, the close button, an outside click or **Escape**. Long identifiers wrap within the panel on desktop and mobile; long content scrolls inside it. Unavailable information is **Unknown**; a tag or binary hash is not presented as an image digest. The image is the startup deployment reference reported by the authenticated [version API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#runtime-version), rather than a live Docker inspection. If refresh fails, the last known values remain visible with failure status so they are not mistaken for a fresh observation. The operator's local executable and configuration can be checked separately with `kpl version` and `kpl config version`.

**Metrics** places all 11 cluster, delivery, bandwidth and observation cards in one horizontal row. Scroll sideways or use the **Previous metrics / Next metrics** arrow buttons. Hover over a card to expand that card horizontally and reveal its detailed values and explanation; only one card expands at a time. Long details scroll vertically within the expanded card. On narrow mobile screens, expanded details appear below the metric value to keep the text readable.

- Click or tap a card to open its details, and select it again to close them. On touch screens, swipe horizontally to move through the row.
- Keyboard focus opens a card. Use Left/Right to move between cards and Home/End for the first/last card. Enter/Space toggles details; Escape or a click/tap outside the row closes them.
- **How delivery is measured** remains directly below the row. Its explanation and expanded state persist through live updates.

With **All peers** selected, **Online Agents** and **Ready Peers** cover the cluster. Message and bandwidth cards follow the running experiment shown under **Run metrics**. Select a **Peer group** to see its Ready Peers, transport links and [group measurements](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#receiver-group-breakdowns). **Windows** lists delivery periods used for publications from the group and completed periods evaluated for its receivers. A receiver-only group can show **N/A** until its first period ends. **Mature** and **Pending** count messages published by this group. Delivery ratios count messages addressed to its receivers. A link touching the group counts once, including a link to a different group. Turning Overview off keeps population counts and hides link counts. Agent availability and capacity always cover the cluster. Switching runs resets the selection.

**Observation quality** shows receipt, continuity and start unknown counts separately as `Receipt / Continuity / Start`; these overlapping categories are not summed. Expand it for the full labels and outcome counts. **Incomplete evidence** means the selected scope has gaps in its measurement records. It can appear even when all three counts are zero.

When a run finishes, fails or is canceled, its carousel measurements reset to the initial N/A/zero values. All cards remain available; the next running run supplies new values. Cluster counts stay live, and final measurements remain in **Saved results**.

**Available slots** totals the free Peer capacity reported by online Agents; offline Agents contribute no available slots. Capacity is an admission count, not a CPU or memory reservation. See [Peer placement and capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity) before increasing it.

**Saved results → Images** submits server background analysis and provides overview, message and repeated-run charts as PNG/CSV/ZIP. It uses saved records independently of Prometheus retention. See [result images](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization) for operation and [experiment metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#saved-result-research-metrics) for definitions.

<a id="show-and-hide-panels"></a>

### Workspace tabs

| Tab | Contents |
| --- | --- |
| Network Overview | Live topology, layers, camera controls, and Peer details |
| Exp Progress | Execution queue, phase/job progress, finish estimates, and stop controls |
| Agent Status | Agent health, capacity settings, and metrics links |
| Controller & Services | Controller and supporting service status and resource usage |
| Recent Network Events | Recent Peer activity and delivery events |
| Saved Results | Search, recovery, downloads, analysis, and deletion |

Click or tap a tab to open its full-width workspace. With a tab focused, use Left/Right arrows to switch tabs or Home/End to select the first/last tab; Tab moves into the selected panel. On small screens, the tab bar scrolls horizontally. Panel Collapse/Expand controls are no longer used.

The URL records the selected tab (`#network`, `#experiments`, `#agents`, `#services`, `#events`, or `#results`), so reload, direct links, and browser Back/Forward restore that view. Without a tab in the URL, Network Overview opens first. Submitting a run from the scenario editor, or continuing/retrying a saved batch, opens Exp Progress.

The **Overview** switch starts **Off** on every page load. Turn it **On** to fetch detailed topology and create the graph. While Off, Peer population and experiment metrics stay live without graph computation or rendering. Switching tabs does not enable it. Turning it Off releases graph data and selection; see [topology controls](https://github.com/k-p2p-lab/kpl-v3/wiki/topology#read-the-graph).

**Agent Status → Refresh** queries registered Agents again, including offline ones, and updates their Agent/Peer state. The button shows progress and reports how many Agents refreshed; unavailable Agents are named while the existing list stays visible. This checks current status without restarting running Peers. **More → Discover Agents** also finds missing Swarm Agents and retries their registration.

Agent labels across Agent Status, settings, service host references, host reboot dialogs and analysis cards use the existing **Agent Status → No.** number as **Agent N**. The browser preserves these numbers for each Agent ID. The Agent column shows the Agent number, Agent ID and host name on three lines, without a separate Host column; Swarm node IDs remain in host tooltips. In Controller & Services, all services on the configured Controller host show **Controller** in the Host column. Other service hosts use Agent numbers, or their host name when no Agent is registered.

**Agent Status** also provides host checkboxes beside Agent numbers. **Select hosts** selects online hosts with verified Agent and boot identities; multiple Agents on one Swarm node share one selection and count as one host. A host whose reboot opt-in is disabled can be selected for review, with its blocking reason and activation guidance shown in the panel and dialog. **Queue reboot** remains disabled until every selected host meets the existing execution requirements. Known unsupported, unverified, offline or reboot-pending hosts cannot be newly selected. A host that becomes unavailable after selection can still be unchecked; **Clear** removes the selection. Choose **Reboot selected…**, review the host names, node IDs and readiness in **Reboot Linux hosts**, then press **Queue reboot** when enabled. Cancel is initially focused, and opening the dialog alone sends no reboot request. **Reboot status** reopens the accepted operation.

The reboot operation waits in the same queue as experiments and analyses. **Reboot requested** records acceptance; **Reboot confirmed** requires authenticated evidence of a new host boot and a ready Agent. The Controller temporarily holds target hosts out of new placement and automatically restores their previous participation settings after verifying their return; Agents that were already disabled stay disabled. Unknown outcomes remain excluded, and reboot requests are never retried automatically. Review each host's errors if restoration cannot be confirmed. An Agent's ordinary disable switch alone does not stop its existing Peers. See [host reboot deployment](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#optional-linux-host-reboot) for recovery rules, the opt-in and Linux host requirements.

**Exp Progress → Execution queue** shows experiment submissions, Run analyses, batch mean analyses and host reboot operations in a horizontal row whose height follows its content. Consecutive analysis jobs at the front of the queue can run together on the Controller and enabled Agent hosts supporting analysis. Running analysis cards show **Controller** or **Agent N** on a separate line below the phase. The header contains the task kind and status badge. Scroll or swipe sideways, or use **Previous queue tasks / Next queue tasks**. Each experiment's repetitions occupy one card; its details show the current repetition, phase/job progress, Run and group finish estimates, integrity warnings, errors and snapshot download. Long details wrap and expand the row without separate vertical scrolling inside cards. **Stop** or **Stop batch** stops the running experiment; **Cancel** cancels a queued task. **View** opens analysis or reboot status. An active slot remains until cleanup completes. Later experiment finish estimates remain unknown while a preceding task in the shared FIFO has unknown duration. Completed runs and recovery actions are in **Saved Results**, without a duplicate Run list below the queue. **Exp Progress → Refresh** performs the same saved-result list refresh as **Saved Results → Refresh**; both share the request and busy state. Refresh preserves filters, open result groups and the last loaded list on failure.

**Agent Status** presents the Agent + Peers, Agent only, and Peers only summaries above the Agent table. **Controller & Services** is a separate top-level tab for the Controller and supporting services. These sections use the page's normal vertical flow, without internal table sliders: values wrap on wide screens and rows become labelled cards on narrow screens. Measurement explanations can be expanded beside each section. Partial samples retain measured usage and show counts such as **46/47 containers**. See [resource scope and units](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#kpl-cpu-and-memory) for CPU normalization, coverage, and memory definitions.

- **More → Current CSV** downloads the latest resource values.
- Open **Measurement & exports** to use **Start measurement → Stop**. Select a completed interval, then use **Actions → Interval CSV** or **Interval summary CSV**. The same menu contains **Delete interval**.
- In **Resource history**, choose a period and use **Export → History CSV** or **Summary CSV**.

Measurement and export controls remain in **Agent Status**; **Controller & Services** links to them. The measurement status remains visible while **Measurement & exports** is collapsed. The shared interval survives page reloads and Controller restarts, ends after at most 24 hours, and uses retained Prometheus samples. Refresh, measurement errors, and CSV feedback remain visible outside the collapsed controls.

**Saved Results** keeps **Images** and the ZIP download on each run, and **Analyze batch mean** on batch headers. Open that row's **More** menu for available **Add runs**, **Retry**, **Continue remaining**, or deletion actions. Expand a batch to access its individual runs. The same controls remain available on narrow screens without stacking every action above the results.

For selected results or groups, **Actions → Start analysis** queues per-Run analysis and **Retry unfinished runs** queues failed, canceled or interrupted iterations after a scope preview. Confirmed admissions, skipped/failed items and uncertain outcomes are shown separately; stopping submission does not cancel work already accepted. See [selected result queue actions](https://github.com/k-p2p-lab/kpl-v3/wiki/results#queue-actions-for-selected-results).

Experiments, background analysis, and live updates continue across tab changes. If Overview is On, leaving Network Overview stops layout animation; returning displays the latest topology while preserving filters, selection when the Peer still exists, and the Pause motion preference. The metrics row and its live values are shared across all tabs; switching tabs also preserves an expanded metric card.

## Login and live updates

A session expiry opens **Login required**; log in again to return to the Dashboard. Closing or hiding the page stops its live connection, while accepted experiments and analysis continue on the Controller. Returning to a visible page synchronizes the current state. **Reconnecting** describes the browser connection, not the experiment outcome.

Use [stream diagnosis](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#dashboard-stream-traffic) for a connection that stays in recovery, [authentication](https://github.com/k-p2p-lab/kpl-v3/wiki/api#authentication) for session behavior, and [Dashboard SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api#dashboard-sse) for the wire format.

The Dashboard coalesces telemetry bursts into at most four renders per second and retains unchanged text, lists, and topology elements. Live metric updates preserve the open card and the horizontal scroll position while refreshing its values.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard_ko).
