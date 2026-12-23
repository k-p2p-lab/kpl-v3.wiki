# Experiment result images

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

Choose **Saved results → Images** to submit background analysis. The server reads logs, calculates graph and propagation metrics, fits distributions, and saves the result. The browser renders white-background, 1,600px PNGs. **Graph images** starts with a collapsed list of chart titles; expand a title to see its image and **PNG ↓ / CSV ↓** links. **Analysis tools → Download analysis JSON** downloads the full server artifact; the same menu contains **Reanalyze**.

For CSVs from several saved result sets without preparing PNGs, use **Saved results → Actions → CSV ZIP**. Repetition batches reuse their saved batch mean without separate member analyses; standalone Runs retain individual CSVs. See [selection exports](https://github.com/k-p2p-lab/kpl-v3/wiki/results#download-selected-results) for nested ZIP contents, snapshot metadata, progress and cancellation.

**Metrics** separates **Common** (the default), **GossipSub**, **Kademlia**, and **Transport**. Common contains **Node Count**, reporting peers, peer lifecycle and total/per-stream traffic. Node Count compares each protocol's fresh participating-node count on one chart; protocol activation and overlay-report requirements can make the values differ, so they are not combined into one total. GossipSub contains delivery, propagation, score, control and mesh metrics; Kademlia and Transport contain their respective graph metrics.

Within the selected category, **Search Metrics** matches names, keywords and metric IDs without case sensitivity. **Metric Type** filters groups such as Nodes & Peers, Topology, Delivery & Propagation, Control Traffic, Peer Scores and Bandwidth. **Sort Within Groups** offers the default order, A–Z and Z–A; the displayed count reflects the active filters. **Clear Filters** resets search and type. Expanded metrics remain open when returning after search, sorting or category changes, and these operations reuse prepared images. Metric titles use consistent title case while preserving names and units such as GossipSub, PageRank, FRT and ms.

**Peer Group** selects the scope of individual results, batch means and their summary tables. Selecting a group rebuilds the previews from the displayed analysis in the browser. It keeps the current metric search and sort order. A batch shows how many completed runs contain that group. Each statistic also lists its own contributing run count. **Incomplete evidence** refers to measurement gaps in the selected scope. The attempt history, environment details and reliability warnings cover the entire batch.

With **All Peers** selected, Delivery & Propagation shows overall results alongside receiving peer groups for latency, propagation, duplicate accumulation, hops, message FRT/reachability/DRC, and eager/lazy estimates. The same group series appear in batch means and PNG/CSV exports. Missing historical identities appear as Unknown Group. See [receiver-group definitions](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#receiver-group-breakdowns).

**Message images** count selected receivers and keep intermediate peers in the path drawing. Hollow markers indicate intermediate peers outside the group. The path CSV gives each node one row. Filter to `path_context=false` to count receivers in the selected `peer_group`. When comparing saved runs, select runs that have the same group. Uploaded curves and historical references keep their original scope.

**Download ZIP** saves PNGs and CSVs for the selected group across every category, even when search, type filters or collapsed titles hide metrics. A group export identifies the group in the image source, CSV and chart definitions. **Download full analysis JSON** always returns the complete saved snapshot. Individual and batch result views use the same organization. Batch summary tables separate Common and GossipSub; their saved `research.node_count` statistic is explicitly labeled **GossipSub Node Count** because it retains that protocol's original population.

Accepted server jobs continue after closing the window/browser. New analysis and source checks share the [execution queue](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#queue-the-next-experiments) with experiments. Images and batch means may be reserved while their experiments wait or run; calculation starts after earlier work and Peer cleanup. The [analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis) defines admission limits and cancellation. Completed artifacts survive Controller restart; interrupted jobs require Retry. Reopening potentially changed sources first compares their content hashes in a background worker. An unchanged source revision immediately reuses the cache; managed archive moves and identical experiment metadata saves preserve it as described in [source changes](https://github.com/k-p2p-lab/kpl-v3/wiki/results#source-changes-and-reliability). Equal hashes reuse the saved artifact and show **Source unchanged; saved analysis reused**; only changed inputs or outdated/unhashed artifacts require automatic computation. **Reanalyze** forces computation even when hashes match. It remains available when a completed individual or batch artifact cannot be loaded or parsed, so a fresh computation can be requested from retained sources. Retry repeats the existing artifact request. Regeneration cannot recreate missing source evidence. Starting, retrying and reanalyzing jobs reuse the dashboard login session. PNG conversion and cross-run calculations happen in the browser while the view is open. Closing the view releases its full analysis, prepared images and message options; completed imports remain available until **Clear imports**.

Uncertainty is shown as translucent shading in the series color, behind every mean line and data marker. Line and step charts use bands; isolated points, bars and scatter plots use local shaded ranges. Missing error values break the band, and shading is clipped to the plot. The statistical definition is unchanged (for example, ±1 sample SD for batch means); CSV retains the original error values. Previews and exported PNGs use the same rendering.

Chart CSV preserves numeric samples, including negative values and missing cells. Text labels beginning with spreadsheet formula markers (`=`, `+`, `-`, `@`), including after leading whitespace, receive a leading apostrophe so spreadsheet software treats them as text; the displayed chart and source analysis are unchanged.

Point marks are minimal so connected series appear as lines; isolated observations and independent scatter cases remain visible. Series use a 20-color palette and generated colors for additional groups. Lines, uncertainty shading and legends share each series color. Scatter gradients continue to represent their selected metric.

Detailed scoring appears under **GossipSub → Peer Scores**: P1–P7, P3b, the topic cap adjustment, and the matching total. These entries remain visible in individual and batch views when component measurements are absent; their images show **N/A · No recorded score component samples**. Measured zero contributions still plot as zero. Batch means exclude runs without component samples and retain contributing-run counts. Reanalysis recovers source measurements omitted by earlier general observation downsampling, using the independent [score component timeline](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#score-component-timelines). It cannot recreate measurements absent from the source observations; see [collection limits](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options#score-component-measurements).

Image ZIP filenames begin with the experiment name in brackets, followed by the existing filename: `[ER experiment]-<run-id>-images.zip` for an individual result and `[ER experiment]-<batch-id>-batch-mean-images.zip` for a batch mean. Unicode names are preserved; unsafe filename characters are replaced and long prefixes shortened. An absent name falls back to the result ID. Names inside the ZIP keep their existing Run/batch identifiers.

## Available images

- Existing v3 latency CDF/histogram, message activity, scores and peer lifecycle.
- Separate GossipSub, Kademlia and Transport graph metric images: degree, non-leaf denominator degree, diameter, shortest paths, clustering, five centralities, assortativity, modularity and connected-pair fraction.
- The GossipSub category includes degree PDF/CDF and weighted Student-t fit for all peers or the selected group.
- Propagation/duplicate cumulative curves, linear/log time, combined panels, hop distributions, per-message FRT/reachability/DRC and estimated eager/lazy and unclassified paths.
- Control RPCs, entries, message-ID references, mesh transitions and reciprocal logical edges.
- Total and per-protocol sent/received stream throughput and cumulative bytes. These measure libp2p stream use, not link capacity, IP/TCP framing, retransmissions or management traffic.

Open **Advanced analysis**, select a message, and choose **Message images** for its latency, hop, duplicate and first-reception path images. This section also contains repeated-run and v2 comparison controls. Missing evidence and undefined statistics appear as N/A; full node IDs and membership remain in analysis JSON.

## Batch mean for repetitions of one experiment

**Saved results** groups runs with the same `batchId` into one series, including single-run experiments. Each series starts collapsed. Expand its header to access the individual **Run m of n** rows with their own **Images**, download and deletion controls. List refreshes preserve open groups; a new page load starts them collapsed again.

**More → Delete batch** in the series header opens a confirmation with the saved-run count. It permanently removes every saved run in that batch, including failed/canceled runs and individual analyses, plus its batch mean analysis. The group can stay collapsed. Active batches and members being downloaded are protected; other groups with the same scenario name are unaffected.

After every member stops, choose **Analyze batch mean** in the series header, which remains accessible while the group is collapsed. The Controller selects completed runs with exactly the same `batchId`; an identical scenario name in another submission does not join the batch. One completed run is sufficient. A metric with one contributing run shows that run’s value as its mean, a count of 1 and an unavailable sample SD. Failed, canceled and interrupted runs are excluded, and missing/unreadable members are counted against the requested repetitions. The series header and completed view show inclusion counts. A completed run with zero observed receipts remains eligible.

The batch job hashes each completed run’s current saved sources separately, sharing the bounded worker queue with individual jobs. Equal batch hashes reuse the saved statistics; changes in source contents, membership or attempt outcomes trigger computation. It never joins node/message identities across runs or replaces individual analysis artifacts. Close the window or browser and use the series header’s analysis action again to reconnect or download the persisted result. **Reanalyze** forces fresh batch computation. Malformed selected logs fail computation rather than silently dropping a run. Runs with eligible main metrics using different measurement definitions also fail instead of averaging incompatible populations.

**Mean metrics and contributing run counts** lists each metric's arithmetic mean, between-run sample SD and valid run count. Every valid run has equal weight, regardless of its message/sample count. Undefined values are excluded, rather than replaced with zero. P95 is the mean of the individual run P95 values, not the percentile of pooled receipts. Total sent/received bytes and throughput use collected libp2p bandwidth evidence. A run with no accepted bandwidth samples contributes no byte totals. An accepted sample with zero bytes contributes a measured zero.

Overview images retain graph, score, activity, propagation, control and bandwidth views. Time series align on each run's start; line charts interpolate within observed segments and step charts hold within recorded intervals. Missing gaps and time beyond a series' last observation are excluded, so pointwise `n` can vary. Large finite positive and negative values remain eligible for interpolation and contributing-run counts. Display grids contain at most 720 line/step points. CDFs average run distributions on a common axis; discrete distributions retain their whole support. Latency histograms use 30 common bins with uniform allocation within each source bin: counts are conserved, while within-bin locations are approximate. Fitted density curves are linearly interpolated within each run’s observed range and averaged without a pooled refit. Individual message trees remain in the run's **Images** view.

The PNG/CSV ZIP includes the averaged chart definitions, included/excluded run metadata and a `*-summary.csv` containing all summary means, sample SDs and counts. Chart CSV adds `n` for the contributing runs at each point. **Download analysis JSON** contains persisted means and compact per-run inputs that reproduce the overview; full message/node paths remain in individual analysis JSON. PNG conversion and curve averaging run in the browser after server computation completes.

## Comparing runs

1. **Load saved results**, select runs, and assign **Series** and **Case** labels. Identical labels define repeats; low-reachability runs are retained.
2. Choose Metric, X axis and Scatter color. Baseline series compares matching cases across groups. Reference case supplies arrow origins and fixed D parameters. Empty fields use the first series/case.
3. Enter parameters such as `i=1,f=0.5,p=90` or `dLow=4,d=8,dHigh=12` when needed. Case labels `i1-f0.5-p90` and `4-8-12` are also recognized. Missing parameters are never guessed; p is a percentage.
4. Select **Compare selected runs**. Accepted analyses continue after closing; generate the comparison again to reuse completed artifacts.

Loading the saved list again or closing the view cancels the previous browser operation. Late responses from that operation cannot replace the current selection or images, or submit further analysis requests. Server jobs already accepted continue normally.

For repeat means and the custom scatter plot, CSV `n` counts runs with a measured Y value. A measured zero counts. Missing values do not contribute. On distribution overlays it counts the contributing curves. Fitted degree densities can have different counts at different degrees. A blank count means no single count was available, as with a comparison of two separate means or an imported summary without a sample size.

Images cover repeat means and sample-SD shading; difference, `target/(target+baseline)` and division; arbitrary metric scatter; FRT–DRC with reach color and baseline arrows; two-/three-objective Pareto; weighted scores; i/f groups; lazy contribution estimates; all four v2 duplicate regression designs; univariate/multivariate quadratic Student-t parameter models; observed/fitted/predicted distributions; and raw/peak-normalized overlays. Enter `Dlow,D,Dhigh` rows under Degree predictions for model distributions.

One repeat has no sample SD. Error propagation assumes independent errors; same-input comparisons have zero uncertainty. Zero denominators are N/A. Regressions fit case means, report rank and in-sample R², and refuse unidentifiable coefficients. Score normalization depends on the selected set; a constant dimension contributes 0.5. Lazy estimates require a matched **lazy-off baseline** and are observational differences, not causal proof.

Score weights must be finite, nonnegative and not all zero. Only their proportions affect the score, including when their absolute values are very large or very small.

## v2 inputs and interpretation

Import v2 metric JSONL, propagation trees, duplicate-time maps, `x_case/y/yerr` or `x/y` JSON, numeric CSV, and v3 analysis JSON locally in the browser (32MiB/file). Select the appropriate Metric before importing v2 x/y summary data. Overlay files must share units. Chart CSV includes a `break_before` column of `true`/`false` values when a curve has explicit discontinuities. Import preserves these breaks and treats blank y values as missing samples in both raw and peak-normalized overlays. Peak normalization divides each curve and its supplied error ranges by that curve's positive maximum; a curve with no positive maximum has no normalized values. It changes the original probability/count meaning. The fixed historical/ER reference button renders the data stored in v2's reference script, not selected-run measurements.

Numeric v2 imports accept finite numbers and numeric strings. Booleans and arrays are not measurement values. A JSONL file containing x/y records imports every record with a distinct source identity and curve name; equal Series/Case labels still define repeats. Keep x/y records separate from other JSON layouts in a file; mixed layouts are rejected so records cannot be silently omitted.

## Check definitions and collection evidence

Main Metrics and the additional `research` values use different populations, windows and aggregation even when their names match. Research reachability is conditioned on receipt observation times; raw messages can also have a research log-time estimate when timing evidence exists. See [saved-result research metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#saved-result-research-metrics) for definitions, units, samples and graph normalization. Do not group different definitions as repeats under one Series/Case. Imported v2 values retain their original definitions and are not automatically converted.

Eager Push/Lazy Pull colors and contribution values are metadata estimates. Zero classified eager/lazy receipts can coexist with unknown receipts, so report the unclassified count. The [estimation rules](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics#eager-push-and-lazy-pull-estimates) define message-ID/GRAFT/IHAVE/IWANT evidence and conflicts; [detailed Peer logs](https://github.com/k-p2p-lab/kpl-v3/wiki/api#detailed-peer-logs) define available fields and omission limits.

Reanalysis cannot recover message IDs, graph edges or session evidence absent from historical records. Deploy the current image to Controller/Agents and run new Peers to collect that version's logs, following [Swarm updates](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#failures-updates-and-shutdown). The current implementation uses upstream libp2p observations and needs no Python runtime or image-generation service.

## Analysis persistence and API

The [background analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis) defines job state/version, source snapshot time and full/compact responses. The source boundary is captured after the job acquires its computation slot, not at queue admission. Completed work keeps that boundary; use **Reanalyze** to include later-arriving logs.

The server retains completed analysis JSON. The browser generates PNGs, CSVs and comparison ZIPs while the view is open. The **Download results** source ZIP, **Download analysis JSON**, and the chart **Download ZIP** are different artifacts. See [analysis and image retention](https://github.com/k-p2p-lab/kpl-v3/wiki/results#analysis-and-image-retention) for contents and persistence.

[Experiment metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics) · [v2 coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage) · [Bandwidth](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth)

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko).
