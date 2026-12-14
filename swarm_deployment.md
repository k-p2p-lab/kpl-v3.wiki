# Swarm Deployment and Operations

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

Deploy and manage `stack.swarm.yaml` from an active Swarm manager using the `kpl` operator CLI built from `cmd/kpl-master`, on one or more Linux servers. Swarm maintains **one Agent on each selected server**, and the Controller distributes an experiment's Peers among those Agents. Each Peer is a separate Docker container on its assigned server. Peers are not automatically rescheduled to another server as Swarm services would be.

The native Go operator uses the runtime checkout's [`stack.swarm.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/stack.swarm.yaml), Dockerfile, examples and monitoring assets. Make only builds `bin/kpl`; the former operational shell entrypoints have been removed. See [v3 architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture) for actual service/network mapping and [conceptual architecture](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) for the logical responsibilities.

The stack also deploys a global `resource-monitor` service on Linux nodes. It collects Controller, Prometheus, Grafana and collector container resources independently of Agent enablement. The web Controller does not mount Docker; the collector reads its local socket and reports over the monitoring network. Apply the updated image **and** stack to enable service labels and the new Grafana config. `kpl swarm logs resource-monitor --tail 100` shows collector logs. See [service resource monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#controller-and-supporting-services).

## Before Deployment

Start with Linux servers already joined to the same Swarm, using rootful Docker without userns-remap. Place the `kpl-v3` source repository on a manager and install the Docker CLI and the `kpl` operator binary. Build the operator using the [development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development#build-and-validate-on-linux). The native CLI handles deadlines, parsing and filesystem checks in Go. Run commands from the repository directory against the **active Swarm manager** selected by the current Docker context. Workers do not need a copy of the repository or a manually started Agent.

Swarm membership does not create an image registry. You need a registry reachable from the manager and every target node, with authentication and HTTPS trust already configured where required. The helper does not install a registry or change the Docker daemons' global TLS/insecure-registry settings. For example, `172.20.4.171:5000/kpl-v3:v3` can replace the example image below if that is your existing registry; an HTTP registry requires the relevant Docker daemons to be configured for it beforehand.

Servers need TCP 2377 for managers, TCP/UDP 7946, and UDP 4789 between cluster nodes. Prometheus on the control node also needs TCP `KPL_AGENT_METRICS_PORT` (default `9091`) to every selected Agent node address. If operators open the Agent metrics links directly, permit that port from their browser's trusted management network as well. Keep both VXLAN and metrics access within trusted networks, and check underlay MTU/VXLAN overhead on VPNs or cloud networks. The smoke experiment also requires kernel support for network shaping. [Docker overlay requirements](https://docs.docker.com/engine/network/drivers/overlay/)

For the distributed smoke test, use at least two Agent nodes. With one manager and two workers, `--workers` keeps experiments off the manager. With one manager and one worker, use `--all` instead so both nodes run an Agent; the manager then shares CPU and memory with experiments. Keep the same user and Docker context throughout. If Docker requires sudo, use `sudo kpl ...` consistently for configuration, registry login, image publication and deployment.

### Linux host and Peer isolation requirements

Agents require an active Swarm node and an explicitly configured Docker image and Peer network. The Peer network must be a Swarm-scoped, attachable overlay. Each Agent creates standalone Peer containers through `/var/run/docker.sock` on its own node. Rootless Docker and userns-remap are outside the supported deployment baseline.

Agents and `network-manager` run as `0:0` with Docker socket access; `resource-monitor` also reads its local socket. Socket access grants broad control over the node, and the network manager runs on a Swarm manager. The Controller receives no socket. Peers also run as `0:0` to read their private configuration, but receive no Docker socket, host-directory mounts, or published host ports. They drop all default capabilities and enable `no-new-privileges`; `NET_ADMIN` is added only for Peers with network conditions. Do not grant privileged mode to Peers or long-running Agents, or make the socket writable by everyone. The optional host reboot action below uses a separate temporary privileged helper. On SELinux or AppArmor hosts, allow the required Agent socket access under the host policy without globally disabling enforcement or relabeling system directories.

Network shaping requires Linux `sch_prio`, `sch_netem`, and `cls_u32`, plus `sch_tbf` for TBF shaping. Modules may be built into the kernel, so `lsmod` alone cannot establish support. Peers cannot load modules into the host kernel; prepare the kernel on every selected node. A failed `tc` command fails Peer startup explicitly.

Peers communicate using overlay IPv4 addresses on TCP 20000; Peer control HTTP uses TCP 18000. The default `scope: p2p` shapes outbound TCP 20000 traffic inside the Peer network namespace; `scope: all` also affects control and telemetry traffic. IPv6-only Peer experiments are outside the supported baseline. The maximum accepted jitter is `2.147483647s`; kernel packet impairment and scheduling are not made deterministic by a scenario seed. Synchronize all host clocks with chrony/NTP when comparing latency measurements.

### Optional Linux host reboot

Host reboot is disabled by default. To enable it for supported Agent hosts, rebuild and redeploy the updated Controller and Agent image with the same saved configuration:

```sh
kpl config set KPL_AGENT_HOST_REBOOT_ENABLED=true
kpl image publish
kpl swarm restart
```

The setting accepts the literal values `true` and `false`. The stack passes it and the pinned `KPL_CONTROL_NODE_ID` to each Agent; `kpl run agent` also exposes `--host-reboot-enabled` and `--control-node-id`. When the option is enabled, startup requires an exact control-node ID so that the Agent can refuse to reboot the host running the Controller. Ordinary Peer execution does not require host reboot support.

The initial support scope is a Linux worker with rootful Docker, no userns-remap, and a systemd host. Every manager and the configured control node is excluded. The Agent verifies the actual Docker Swarm node ID and host boot ID. A fixed helper from the Agent's current immutable local image enters the host namespaces with `nsenter` and requests a normal systemd reboot. It does not accept a command, image or host path from the browser, and it has no forced-reboot fallback. The updated runtime image includes the helper utilities; enabling only an old stack environment is insufficient.

Use the host checkboxes in **Agent Status**, choose **Reboot selected…**, and confirm **Queue reboot**. The Controller places the operation in the shared execution queue, after earlier work in that queue. Before dispatch, it finishes retained Peer cleanup and excludes the target Agents from new placement. An Agent also closes its own admission and refuses reboot if Peer removal or pending telemetry cannot be confirmed. Peers owned by another Agent or stack on the same Docker daemon can prevent the operation; disabling an Agent alone does not stop those Peers.

**Reboot requested** means the host command was accepted, not that the host completed a reboot. Completion requires a fresh nonce-bound signed host proof of a changed boot ID and a ready Agent; ordinary heartbeat claims alone are insufficient. An interrupted connection can leave the outcome **Unknown**; do not automatically send a new operation. Operation IDs and the expected boot ID prevent retries from rebooting a newly returned host again. New reboot operations automatically restore the host participation state saved before dispatch after a fresh signed proof confirms a new boot and a ready Agent. Individual Agent disables and a pre-existing host hold stay in effect. Verification and restoration continue after a timeout or Controller restart without replaying the reboot. An offline/unready return or an ambiguous replacement of a previously disabled Agent stays excluded with an explanation. Older persisted holds lack the previous-state evidence required for automatic restoration; inspect the host and choose **Settings (⚙️) → Enable Agent** to release those holds explicitly. Canceling queue work stops undispatched requests and the Controller's waiting only; it cannot cancel a reboot already accepted by a host. See the [host reboot API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#agent-host-reboot) for request identity and status semantics.

### Single-node Swarm

A single Linux node can run the same stack and attachable overlay for development or a smaller experiment. Start with an active Swarm manager, set `KPL_MIN_AGENTS=1` in the `init` command below, and use `deploy --all`. The Controller, monitoring services, Agent, and Peers then share that host's resources. Follow the same registry, kernel, authentication, and cleanup requirements. The smoke scenario can run there, but cross-host distribution and connectivity need at least two Agent nodes.

## Common command entry points

The operator binary uses `kpl [--repo DIR] [--env-file PATH] GROUP COMMAND`. Use `kpl help` for all groups, `kpl help GROUP` or `kpl GROUP --help` for one group. Help reads no credentials and does not contact Docker. Build the operator from the same `kpl-v3` checkout as described in the [development guide](https://github.com/k-p2p-lab/kpl-v3/wiki/development#build-and-validate-on-linux).

```text
dev       build | check | vet | test [go|swarm|ui|race|linux]
config    init | set | show | credentials | version [--json]
image     login | publish [--platforms CSV] | inspect [REF]
swarm     deploy | restart | status | check | access | logs | remove
          node list | node add | node remove | network reset
scenario  validate [--scenario FILE] | show [FILE]
run       controller | agent | swarm-agent | peer | resource-monitor
          network-manager | network-gateway
version   [--json]
completion bash
```

Only the grouped command tree is supported. Earlier top-level development commands, flat Swarm configuration/image/node commands, direct container-role entrypoints and Make-style CLI aliases have been removed; update scripts to the forms below.

```sh
kpl swarm status
kpl --repo /path/to/kpl-v3 --env-file /path/to/lab.env swarm logs auth --tail 200 --context control-node
kpl image publish --platforms linux/amd64,linux/arm64
kpl swarm restart --workers
# Remove the stack, publish local source, then deploy the new registry image.
kpl swarm restart --republish --workers
```

`--repo` selects the runtime source checkout and its deployment assets. The default config is that checkout's `.env.swarm`. An explicit `--env-file` or scenario path is resolved against the caller's current directory, even when `--repo` points elsewhere. Global options may appear before or after the command, before a `--` separator. The `logs --context` option selects only the Docker daemon used to read Controller access/auth files; service discovery continues through the caller's manager context.

With an explicit `--env-file`, `config init`, `set`, `show`, `credentials` and `version` work without a source checkout. An explicit file also makes `scenario show FILE` and `scenario validate FILE` independent of repository assets. An explicitly supplied `--repo` or `KPL_REPO` is still validated. Build, publish and deployment operations continue to require the checkout and its assets.

To pass a literal argument beginning with `-`, put `--` after the complete command path, for example `kpl scenario validate -- --help` for a file named `--help`. A separator inside a path such as `swarm -- node remove` is rejected before any Docker query. A global-prefix separator stops global-option extraction; the following command still parses its own options.

The Go CLI performs configuration parsing, image publishing, deployment checks and service lifecycle operations without invoking Make or the legacy manager scripts. Removing those old entrypoints does not remove the new command's implementation. The runtime Dockerfile, stack/monitoring assets and Agent container bootstrap remain necessary application inputs.

Deployment images must implement `kpl run ROLE` and carry `io.kpl.cli.layout=grouped-v1`. After pulling, deploy and the default restart check this image label before stopping services or changing placement. The explicit `restart --republish` path removes the stack before publishing and validating the new image. For the default commands, an old or missing marker is rejected while existing services remain running; there is no fallback to removed role entrypoints. To migrate, build the current operator with `make`, publish an image from the current source using `kpl image publish`, then deploy or restart it. A previously published pre-refactor digest is not compatible with the new stack even when its hash is valid.

`make` and `make build` only bootstrap `bin/kpl`. Run every development and operational command through `kpl`; the former management shell entrypoints have been removed.

| Legacy Make input | Native CLI form |
| --- | --- |
| `ENV_FILE=PATH` | `kpl --env-file PATH swarm ...` |
| `SETTINGS='KEY=VALUE ...'` | `kpl config init KEY=VALUE...` or `kpl config set KEY=VALUE...` |
| `NODES='worker-a worker-b'` / `NODES=--workers` | Explicit node arguments or one selector after deploy/restart/node add/node remove |
| `PLATFORMS=linux/amd64,linux/arm64` | `kpl image publish --platforms linux/amd64,linux/arm64` |
| `COMPONENT=auth TAIL=200 CONTEXT=control-node` | `kpl swarm logs auth --tail 200 --context control-node` |
| `SCENARIO=FILE` | `kpl scenario show FILE` or `kpl scenario validate --scenario FILE` |

Bare deploy/restart reuses existing Agent labels; initial placement needs `--workers` or `--all`. Deployment checks the combined selected and existing Linux/Ready/Active placement against `KPL_MIN_AGENTS` before pulling an image or changing networks and labels. `restart --republish` validates the source context, deployment settings and node selection before removal, and captures the effective Agent nodes for the later deployment. It rechecks service ownership after the pull and before deployment changes. Use `kpl swarm check` and `kpl swarm network reset` for the former Make operations. Settings are literal `KEY=VALUE` arguments; quote values containing spaces.

Use `kpl version [--json]` for this operator executable and `kpl config version [--json]` for the executable plus the effective `KPL_IMAGE`. Neither contacts Docker. JSON contains `cli: {version, revision, modified, goVersion, binaryHash, buildTime?}` and, for configuration lookup, optional `configuredImage` and `imageDigest`. A tagged configuration leaves `imageDigest` absent even after deployment because the resolved digest is not written back to configuration. `kpl config show` adds build metadata as comments while preserving its redacted setting output. These values describe the operator and current configuration, not necessarily the services already running.

Use `kpl image inspect [REF]` to inspect the selected Docker daemon's local image ID and recorded registry digests, without pulling or changing it. Omitting `REF` selects configured `KPL_IMAGE`. If only an explicit `REF` is available, the configured image is shown as `unknown`. An Image ID is local content identity and cannot replace a registry manifest/index digest for cluster deployment. The Dashboard's **Version** details report the running Controller's separate [version API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#runtime-version) identity.

## Bash completion

Enable the standalone binary's completion in the current Bash session:

```bash
source <(kpl completion bash)
```

The generated completion does not source the legacy activation script or read deployment credentials. It completes commands, options, setting names, file paths, node IDs/hostnames and Docker contexts. Node/context suggestions use read-only queries with a one-second deadline in the caller's Docker context. A five-second cache is separated by input, current directory and Docker connection settings; failed queries leave static completion available. Stored credential values are never suggested. Below, `<Tab>` means pressing Tab:

```text
kpl sw<Tab>
kpl swarm logs auth --<Tab>
kpl swarm logs auth --context <Tab>
kpl swarm deploy --<Tab>
kpl swarm node add worker-<Tab>
kpl config set KPL_IMAGE_<Tab>
kpl --env-file .env.<Tab>
```

To load completion in later terminals, add the same command to `~/.bashrc` after making the operator binary available on `PATH`. Remove it from the current shell with `complete -r kpl`. No `bash-completion` package or automatic privilege elevation is required.

Remove a previously loaded shortcut with `complete -r swarm` and `unset -f swarm`; use `kpl` completion for new sessions.

## First Deployment, Experiment, and Download

### 1. Configure and publish the image

```sh
kpl swarm node list
kpl config init KPL_IMAGE=registry.example.com/kpl-v3:latest KPL_AGENT_CAPACITY=20 KPL_MIN_AGENTS=2
kpl config show
# Only when the registry requires authentication:
kpl image login
kpl image publish
```

Replace the image reference with your registry and repository. `config init` validates the supplied settings, selects the current manager as the control node by default, and creates a private `.env.swarm` without overwriting an existing file. It generates separate dashboard and Grafana credentials. If configuration already exists, use `kpl config set KEY=VALUE...` to change it. `config show` shows effective settings with credentials redacted.

If `KPL_IMAGE` is omitted at initialization, the starter reference is `registry.example.com/kpl-v3:latest`; replace that example repository with your own registry before use. Existing explicitly configured tags such as `:v3` retain their chosen channel. Without `--image`, deploy and restart always pull the current version of that configured tag; they do not silently switch channels or trust a stale cached tag.

`login` infers the registry from `KPL_IMAGE` and runs an interactive login under the same account as the helper. `publish` builds the `kpl-v3` source repository and pushes the configured image tag. Skip `publish` when that image is already published. The default build targets the native platform; for mixed architectures, use a capable existing Buildx builder and publish every target architecture, including the manager:

```sh
kpl image publish --platforms linux/amd64,linux/arm64
```

The helper does not install a builder or CPU emulation. Native execution requires an image for the node's architecture. [Docker multi-platform builds](https://docs.docker.com/build/building/multi-platform/)

### 2. Deploy and open the control pages

```sh
# Use --all instead for a cluster with one manager and one worker.
kpl swarm deploy --workers
kpl swarm check
kpl swarm status
kpl swarm access
kpl config credentials
```

`deploy` resolves the image, labels the selected nodes, creates the attachable Peer overlay if needed, runs deployment checks, and submits the stack. It returns before every service and Agent is ready. `check` reruns the configuration/network/placement preflight using the loaded settings; it does not verify cross-host traffic or install kernel rules on every worker. `status` shows Docker service/task/node state, not Controller registration.

Open the Controller URL printed by `access`. The Controller, Prometheus, and Grafana ports are published on the configured **control node**, which may differ from the manager running the command. The same command lists a host-mode metrics URL for every selected Agent node. Opening those Agent links in a browser also requires direct access from the operator's trusted management network. From a machine that can reach the control node, wait until the Dashboard shows **at least 2 Online Agents**. In **Agent status**, consider only `online` rows: **Peers** displays occupied / capacity, and the sum of capacity minus occupied must be **at least 6**. **Available slots** includes online, enabled Agents only; use the table to verify the target hosts and their individual free slots. A running Swarm task alone does not prove registration. If startup fails, inspect `kpl swarm logs agent` or `kpl swarm logs controller`.

`credentials` explicitly prints dashboard `KPL_USER`/`KPL_PASSWORD` and the separate Grafana account. Sign in through the Controller's **Log in** screen. Grafana preserves its existing username and synchronizes its original administrator password at startup.

### 3. Run the distributed smoke experiment

```sh
# Prints examples/swarm-smoke.yaml. An explicit FILE prints that scenario instead.
kpl scenario show
```

In the Dashboard, choose **Run experiment**, replace the entire **YAML scenario** field with the printed YAML, and click **Run**. The web form's default scenario is a different smoke test; it does not automatically load the Swarm example.

The example creates one boot Peer and five workers. Workers use 25ms delay, 2ms jitter, and 0.5% loss. After readiness and a 20-second settling period, it publishes fifty messages with `payloadSize: 4096`, waits one minute for collection, and runs `stop-all`. With equally sized, otherwise idle Agents, balanced placement spreads the Peers across them. Confirm Peers appear on different Agents and publish/deliver events are present. Readiness confirms process initialization, not GossipSub mesh convergence, and message delivery counts depend on actual conditions.

For analysis, open the Grafana URL, sign in, and select this experiment in **Run** on **KP2PLab Experiment Analysis**. Use **Agent** and **Topic** to compare servers and traffic. Dashboard message summaries accumulate the whole selected run independently of the recent-event buffer. Live counters reset on Controller restart; saved analysis and ZIP metrics are rebuilt from recorded files. Grafana applies each panel's filters and aggregation rules. See the [monitoring guide](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring).

### 4. Download results, then remove services

Wait for the run to finish and check that its Peers are stopped. With no other experiments running, Agent occupancy should return to zero. To cancel an active run, use its **Stop** button and wait for cleanup.

Choose **Download results** on the run or in **Saved results**. The ZIP contains `scenario.yaml`, `experiment.json`, `events.jsonl`, optional `observations.jsonl`, `metrics.json`, and `export.json`. Observation summaries, graph samples and bandwidth counters are included when collected. It includes the full saved event log and metrics rebuilt from that prefix, independently of the 300-event recent buffer, but not the Prometheus/Grafana time-series database. **Download snapshot** on a running experiment contains only records saved at the download boundary. **Delete** removes an inactive saved result after confirmation. [Download contents and limits](https://github.com/k-p2p-lab/kpl-v3/wiki/results#download-experiment-results)

Download before removing the services, since removal also takes the web pages offline:

```sh
kpl swarm remove
```

Removal deletes stack services directly, even with failed tasks, missing task history, or offline workers. Service deletion does not depend on clean exits and does not verify final logs or standalone Peer cleanup. Gateway retirement has a separate shutdown check described below. Experiment, Prometheus, and Grafana volumes and the external Peer network remain. Reuse the same configuration when redeploying retained volumes. **Saved results** then exposes retained runs again; a previously running record appears as `interrupted` and is not automatically resumed. That state does not establish Peer cleanup.

For a longer experiment with workers continuously joining and expiring, follow [random publishing during churn](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example). It uses two stable bootstrap Peers, repeated publisher selection, and a final collection/cleanup stage.

The deploy helper derives browser-facing Controller metrics and Prometheus self-link URLs from the control node address and the published ports. These values are generated automatically, not stored as additional `.env.swarm` settings. Prometheus must reach `KPL_HTTP_PORT` on that node; see [monitoring](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#retention-and-operation).

## Configuration and Network

Use helper commands for ordinary configuration changes:

```sh
kpl config set KPL_AGENT_CAPACITY=20 KPL_MIN_AGENTS=2 KPL_AGENT_METRICS_PORT=9091
# Optional: select an unused subnet before the Peer overlay is created.
kpl config set KPL_PEER_SUBNET=10.11.0.0/24
kpl config show
```

`config set` validates changes and atomically replaces the configuration file while preserving existing credentials unless explicitly changed. It saves the requested changes to existing file settings, without saving unrelated environment overrides. Configuration changes take effect in services on the next `deploy`; they do not reconfigure running Peers. The file has mode `0600`. Unless supplied explicitly, `config init` generates each credential from 32 random bytes, encoded as 64 hexadecimal characters. `config show` redacts secrets; only `config credentials` intentionally displays them.

The default stack name is `kpl`, and the helper's default Peer network is `kpl-peers`. `KPL_PEER_SUBNET` is optional; if omitted, Docker assigns the subnet when creating the overlay. If supplied, it must not overlap server, LAN, VPN, or other Docker networks. An existing network with a different subnet causes deployment to fail; changing the setting does not resize that network. A larger subnet such as `/16` is accepted but does not establish support for larger experiments; see the capacity limits below. Use distinct stack and Peer network names for separate deployments.

Keep `KPL_CONTROL_NODE_ID` pinned to the **exact Node ID of the Linux, Ready, Active Swarm manager retaining the data volumes**, so Controller, network-manager, Prometheus, and Grafana do not move to another server with empty local volumes. `kpl swarm node list` lists the nodes for selection. The helper's default minimum Agent count is 1; the procedure above explicitly sets `KPL_MIN_AGENTS=2`. That preflight minimum does not replace checking live Agent registration and free slots in the UI.

The helper reads allowed `KEY=VALUE` entries in `.env.swarm` **literally**, without sourcing it or executing shell expressions. One matching pair of outer quotes is removed; variables, command substitutions, and escapes are not expanded. Exported environment variables take precedence over file values, so check `config show` if a file change seems ineffective. `sudo` may filter environment variables; use the same account throughout and keep routine settings in the helper's file. Select another file with `kpl --env-file /path/to/lab.env config show`.

For `publish`, keep a custom configuration outside the repository or in a root `.env.*` file covered by [`.dockerignore`](https://github.com/k-p2p-lab/kpl-v3/blob/master/.dockerignore). The helper checks the configured path and its resolved symlink target before building, rejects unverified in-repository paths, and rejects a `Dockerfile.dockerignore` override. This prevents the helper's credential file from being sent in its image build context.

Agents use only their local node's Docker socket and do not require access to the manager API. Each Agent derives its ID from `{{.Service.Name}}-{{.Node.ID}}` and uses its own task's control overlay IPv4 for `advertise-url` and `self-url`. It reads that daemon's Swarm `NodeAddr` to advertise a separate metrics URL through the host-mode port. The control API remains on TCP 8090 inside the overlays and is not published; Peer control and libp2p ports are not published either. A service VIP or shared DNSRR address cannot identify an individual Agent reliably. At startup, an Agent resolves its actual local image ID for Peer creation, keeping Agent and Peer binaries identical on that node. [Swarm global services and templates](https://docs.docker.com/engine/swarm/services/)

### Automatic network initialization

The supplied stack enables a new Peer overlay before **every Run**, including repetitions and retry attempts. Controller and Agents use the stack's attachable `${KPL_STACK_NAME}_control` overlay; Peers use only `KPL_PEER_NETWORK`. The `network-manager` service runs on the pinned control manager and preserves subnet/gateway settings while replacing the Peer network ID. A standalone `network-gateway` on that node joins both overlays and relays Peer HTTP control, telemetry, bootstrap and clock requests. Libp2p messages remain direct between Peers. Neither manager nor gateway publishes host ports.

Initialization waits for every registered Agent, including disabled Agents, to confirm Peer cleanup and close admission. A missing acknowledgment or failed initialization prevents phases from starting. The experiment clock starts after activation completes. See the [API contract](https://github.com/k-p2p-lab/kpl-v3/wiki/api#experiment-network-preparation) for identities, recovery and time limits. All Swarm nodes must be Ready, and the Peer overlay must have the helper's ownership labels and baseline IPv4 settings. Custom or service-attached Peer networks are rejected.

The manager compares complete network IDs from `docker network ls --quiet --no-trunc` with `docker network inspect` before accepting a network. Docker otherwise abbreviates list IDs, even with `--quiet`; see [Docker network listing](https://docs.docker.com/reference/cli/docker/network/ls/). A rejection reports identity, overlay settings, or IPAM settings separately, with the observed values. An identity mismatch does not imply that `attachable` or IPv4 is disabled. Ownership, custom-setting and in-use network checks remain required.

The gateway is created on demand during **Preparing network**, not at stack deployment. **Waiting for previous Peer cleanup** precedes this preparation. An absent gateway at that point, or 0% CPU on an idle manager/proxy, does not establish a startup failure. Both network roles log `network service listening` only after binding their HTTP port. Controller preparation logs distinguish Agent fencing, Manager preparation and Agent activation. Manager stage logs distinguish overlay inspection/removal/creation, gateway creation, configuration copy, network attachment, container start, attachment verification and listener health. Each completed attempt records its final stage, outcome and elapsed time without credentials or configuration contents. Inspect the last started stage and container `State` when preparation fails; an empty log from an older image cannot distinguish idle from incomplete startup.

Gateway `/health` checks only its own HTTP listener; it does not establish Controller/Agent reachability or cross-host Peer connectivity. The public `/controller/api/v1/health` route also exercises the Controller upstream. The standalone gateway currently has no Docker restart policy, and Manager startup does not automatically reconcile it. Replaying an acknowledged preparation first verifies the gateway container and its attachments; missing, stopped or changed resources fail before health probing. A verified running gateway whose listener is unavailable waits for the bounded health check and fails without restarting it. A new Run attempt uses a fresh epoch and replaces the gateway only after confirmed cleanup. Deleting the Peer overlay manually bypasses its existing-network checks and deletion path; success afterward alone does not identify which previous check or Docker operation failed.

For automatic initialization, `network inspect` can list Docker's internal `lb-<network-name>` sandbox alongside the experiment gateway. The manager recognizes it only when its key and `<network-name>-endpoint` name match this Peer overlay and its endpoint ID has Docker's expected format. It is not inspected or removed as a container; Docker manages its lifecycle. All other endpoints still require gateway ownership verification. A remaining or unreadable container blocks initialization, with its endpoint key and name reported and any inspection error preserved. Service references and remote attachment rejection remain in force. See [Docker's LB sandbox naming](https://github.com/moby/moby/blob/v28.5.1/libnetwork/network.go#L1981).

Automatic replacement waits for the old Peer network name to disappear before creating a new one. This accounts for delayed removal visibility in Docker. A temporary `network with name ... already exists` rejection for the configured name triggers a bounded state check and retry. After creation succeeds, the manager waits until only the acknowledged new full ID is visible, tolerating a temporary return of the known retiring ID. An unrelated replacement is preserved and reported as a conflict; it is never deleted to continue initialization. See the [network preparation API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#experiment-network-preparation) for time limits and recovery after an uncertain create response.

**Upgrade while idle:** finish or cancel active and queued experiments, confirm Peer cleanup, then rebuild/publish the image and deploy the updated stack. Both Controller/Agent network attachments and the new manager service must be updated together. The control node must be a manager; do not change its ID without migrating retained data volumes. A source/config edit alone does not change a running deployment. Inspect `kpl swarm logs network-manager` if **Preparing network** fails. Small cross-host experiments and repeated large runs still require operational validation.

`network-manager-data` stores allocation and preparation identity under `/var/lib/kpl/network` on the control node. Keep it across restarts and stack removal. The gateway remains available for retained Peers until the next confirmed cleanup barrier or verified stack removal; it is included in control-plane resource monitoring. The separate `network reset` command below remains available for idle maintenance and accepts the manager's execution marker.

### Agent startup and reconnection

The Swarm entrypoint retries task address, node address and image discovery up to five times, waiting two seconds between attempts. Each Docker query has a five-second timeout followed by a one-second kill grace period. Empty metadata is retried; invalid addresses and port settings fail explicitly. The Agent then validates the runtime and removes leftover Peers in its own Agent/network ownership scope, with at most four removals in parallel. It registers only after that cleanup succeeds.

Inspect `kpl swarm logs agent` when a selected node is missing from **Agent status**. `Waiting for ...` identifies the Docker discovery stage. The Agent logs `agent startup checking Docker runtime`, `agent startup cleaning previous Peer containers`, `agent startup cleanup complete` (with elapsed time), then `agent registered`. A running task without the final registration message is not yet available to the Controller. Cleanup failures remain errors rather than exposing leftover containers as free capacity.

Temporary heartbeat transport errors or HTTP 5xx responses retry heartbeat without resetting acknowledged Peer history. A registration conflict (HTTP 409, including after a Controller restart) triggers registration and inventory replay. This keeps a transient outage from repeatedly uploading all stopped Peers while retaining recovery after Controller state loss.

In **Agent Status**, **Refresh** checks registered entries, including offline ones. Use **More → Discover Agents** to find running tasks missing from the list or recover an Agent whose task address changed. It resolves `tasks.<stack>_agent`, checks the control APIs, and asks unknown/replacement Agents to register with their configured Controller. The result reports newly added Agents and individual failures. Current Peers keep running, and saved capacity and disabled settings remain. The stack sets `KPL_AGENT_DISCOVERY_DNS` automatically; standalone Controllers can set `--agent-discovery-dns` to a reachable Agent task DNS name (port 8090). Rebuild both Controller and Agent images and redeploy the updated stack before using this recovery path.

Initial Agent registration already retries every two seconds after each failed request while the process remains running. Discovery can be retried after a DNS/network problem or a busy heartbeat clears. It cannot start a failed/unplaced container or bypass startup cleanup. If a selected node remains missing, inspect `kpl swarm status` and `kpl swarm logs agent`; task addresses absent from DNS cannot be counted as discovered Agents.

## Update an image using the same tag

After updating the `kpl-v3` source repository, finish active experiments, then run:

```sh
kpl image publish
kpl swarm deploy
kpl swarm status
```

Keep the same tag in configuration. To switch from an old digest or to another tag, first run:

```sh
kpl config set KPL_IMAGE=registry.example.com/kpl-v3:latest
```

Then use the same `publish` → `deploy` sequence. `publish` requires a tag, not a digest. For mixed architectures, use `publish --platforms linux/amd64,linux/arm64` instead of the native build and include every target architecture plus the manager.

Every deploy and restart pulls the configured tag, resolves the registry digest returned by that pull, and pins **this deployment only** without changing `.env.swarm`. **No manual SHA replacement is needed after a push.** A failed pull stops deployment instead of using a stale local tag. Explicit `repository@sha256:<digest>` references remain supported for deployment when an immutable version is wanted. [Docker pull and digest pinning](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier)

To deploy or restart using an already published image, supply an immutable registry digest:

```sh
kpl swarm deploy --image registry.example.com/kpl-v3@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef --workers
kpl swarm restart --image sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
# Persist a pinned image for future commands instead of overriding one invocation.
kpl config set KPL_IMAGE=registry.example.com/kpl-v3@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
kpl config version
```

Replace the example digest with the actual image digest. A bare `sha256:...` uses the repository portion of configured `KPL_IMAGE`; it is a registry digest, not a local Image ID or executable hash. A full reference can select a different repository. `--image` applies only to that invocation and never rewrites the configuration file. The selected image is pulled and its reported digest must match exactly before service shutdown or deployment changes. A missing or mismatched image leaves existing services running. Mutable tags and abbreviated hashes are not accepted by `--image`.

Both deploy and restart pull the configured tag on every invocation when `--image` is omitted, using the current registry version even if the tag already exists locally. The default commands do not build or push source. A deliberately configured `repository@sha256:...` remains pinned and is verified by pull. Use `kpl image publish` first when local source changes must be published. `--platforms` is accepted by `image publish` and by `swarm restart` only with `--republish`. Node selectors and the relevant image options may appear in either order. See [rebuild and restart](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#rebuild-and-restart) for the remove/publish/deploy shortcut.

Timeout settings are in seconds: `KPL_IMAGE_BUILD_TIMEOUT=1800`, `KPL_IMAGE_PUSH_TIMEOUT=600`, and `KPL_IMAGE_PULL_TIMEOUT=300` by default. The separate push timeout applies to native publishing; Buildx combines build and push under the build timeout. The tag-resolution pull uses the manager daemon's native platform, ignoring `DOCKER_DEFAULT_PLATFORM` for that pull, and retains Docker's reported manifest/index digest. Replacing Agents can stop their Peers; after deployment, wait for Agent registration before starting another experiment.

## Add and Remove Agents from the Manager

Use Swarm node IDs or hostnames for an explicit `NODE` list. For `deploy`, `node add`, and `node remove`, you may instead supply one of these selectors. They are mutually exclusive and cannot be mixed with an explicit node list. These commands change Agent placement for the specified stack; they do not join servers to or remove them from the Swarm.

| Selector | Nodes considered |
|---|---|
| `--all` | All nodes, including managers |
| `--all-excluding-self` | All nodes except the manager reached through the current Docker context |
| `--workers` | Nodes whose Swarm role is `worker`; managers are excluded |

**“Self” is the `.Swarm.NodeID` reported by the Docker daemon selected through the current context.** It is not `KPL_CONTROL_NODE_ID` or the hostname of the shell's machine. In a multi-manager cluster, `--all-excluding-self` can select other managers. Use `--workers` to exclude every manager.

For automatic `deploy`/`node add` selection, only Linux, Ready, Active nodes are included; other matching nodes are reported as skipped. For automatic `node remove` selection, candidates are first limited to nodes carrying this stack's `kpl.<stack>.agent=true` label. Removal accepts Ready Linux nodes with Active, Pause or Drain availability while retaining the same clean-task-exit checks; new placement still requires Active availability. Unavailable or ineligible removal targets cause failure rather than being skipped, preserving cleanup verification. An empty selection fails.

Deployment and addition add to the existing placement labels; they do not remove labels from nodes outside the selection. Bare `deploy` reuses the existing labels. A selector is evaluated only when its command runs: it does not create a persistent rule that automatically enables Agents on future Swarm members.

```sh
# Add all currently eligible worker-role nodes, including newly joined workers.
kpl swarm node add --workers
# After finishing experiments on these nodes, stop this stack's selected Agents.
kpl swarm node remove --all-excluding-self
```

The [common command entry points](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points) preserve this selection behavior, including `kpl swarm node add --workers`.

| Command | Behavior |
|---|---|
| `kpl swarm deploy [--image REF] [NODE...]` | Deploy or update using a node list or one selector; without either, reuse existing labels. Pull and resolve the tag or verify the selected digest |
| `kpl swarm restart [--image REF] [NODE...]` | Pull the current configured tag or verify a selected/configured digest, confirm clean service shutdown, then redeploy without building or pushing |
| `kpl swarm restart --republish [--platforms CSV] [NODE...]` | Remove the stack, publish current source to the configured mutable tag, then pull its current registry digest and deploy; accepts the same node selectors |
| `kpl swarm status` | Show Docker stack services, Agent tasks, and selected nodes; does not check API readiness |
| `kpl swarm node list` | List current Swarm nodes |
| `kpl config init [KEY=VALUE...]` | Create validated private configuration and credentials; never overwrite an existing file |
| `kpl config set KEY=VALUE...` | Save validated changes atomically, preserving other settings and credentials |
| `kpl config show` / `kpl config credentials` | Show effective configuration with secrets redacted and build comments / explicitly show dashboard and Grafana credentials |
| `kpl config version [--json]` | Show executable build metadata and the configured image without Docker queries |
| `kpl image login` | Log in interactively to the registry inferred from the configured image |
| `kpl image publish [--platforms CSV]` | Build and push the configured tag; optional platforms use the existing Buildx builder |
| `kpl image inspect [REF]` | Read local Image ID and RepoDigests without pulling or changing images |
| `kpl swarm check` | Rerun deployment preflight with loaded settings, including the required `GRAFANA_ADMIN_PASSWORD`. Choose a `KPL_PEER_NETWORK` distinct from `<stack>_control` and `<stack>_monitoring`. |
| `kpl swarm access` | Print control-node URLs and every selected Agent node's metrics URL; does not test reachability or service readiness |
| `kpl swarm logs [COMPONENT] [--tail N\|all]` | Show the last 100 lines by default: service logs for controller/agent/prometheus/grafana; web JSONL files for access/auth |
| `kpl scenario show [FILE]` | Print YAML for the web form; defaults to the distributed smoke example and does not submit it |
| `kpl swarm node add worker-c` | Add an Agent placement node to the existing service. Requires Linux, Ready, and Active status |
| `kpl swarm node remove worker-b` | Exclude the target node from the service, confirm clean Agent shutdown, then remove its placement label |
| `kpl swarm remove` | Directly delete stack services, including unhealthy tasks; retain data volumes and the Peer network |
| `kpl swarm network reset` | Recreate an unused helper-owned Peer overlay after stack removal; preserve its IPv4 allocation settings |

For web access and login records, use `logs access` and `logs auth`. To read a Controller on another node, add `--context NAME` for that node’s Docker daemon while keeping the caller connected to a manager. See [web access and authentication logs](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#web-access-and-authentication-logs) for examples and file retention.

After a server is added, subsequent joins can use its capacity; existing Peers do not move. **`node remove` stops the Peers managed by that server's Agent and therefore affects active experiments.** Labels belonging to other stacks are not changed.

A full `remove` verifies that the configured stack contains only recognized KPL services, then deletes those service IDs with `docker service rm`. After confirming that the original immutable service IDs have disappeared, it follows with `docker stack rm` to remove stack-owned configs and networks, and confirms that no stack services remain. A new or replacement service ID aborts this cleanup instead of deleting an unverified replacement. Failed/rejected tasks, missing history, and offline workers do not block this path. Placement labels are cleared afterward on a best-effort basis: lookup/update failures are reported, and another `remove` retries remaining stack resources and labels even when services are already gone. Manager API errors or services still present cause a nonzero exit. Experiment, Prometheus, and Grafana **data volumes and the external Peer network are preserved**.

When a network-manager service is present, `remove` on the configured control node first prevents new Manager/Agent task placement and waits for their clean exits while retaining task history. It then deletes services and removes the owned standalone gateway only if shutdown was confirmed. This check happens before service deletion because [Swarm can reap removed services' task history](https://github.com/moby/swarmkit/blob/master/manager/orchestrator/taskreaper/task_reaper.go). Failed/missing history, unavailable nodes, a different Docker daemon, or remaining local Peers preserve the gateway and report unverified cleanup; service deletion still proceeds. An attached control network can remain as well. Repeated removal does not reconstruct lost task history. Inspect retained resources, or redeploy and let the next initialization recover only after every Agent confirms Peer cleanup.

`node remove` still excludes the selected nodes from the Agent service, waits for clean container exits, then clears their placement labels and temporary exclusions. Clearing labels first can cause Swarm to record even a clean exit as `Rejected`. Offline nodes, failed tasks (including retained historical failures), and missing task history stop this command because Peer cleanup cannot be verified. Placement changes already performed are not rolled back; inspect the reported tasks/nodes before retrying. To run an Agent again, `node add` also clears any remaining exclusion.

### Recreate the Peer overlay during maintenance

Repeated container creation and removal can expose Docker overlay synchronization problems. An IP allocation failure at container startup and a TCP timeout between already Ready Peers require different diagnosis. Check Docker daemon logs on the affected hosts for repeated `peerDbAdd` conflicts, `Neighbor entry already present`, bulk-sync failures, and growing NetworkDB queues. Container cleanup completion does not prove that remote overlay tables have converged. IP assignment remains Docker IPAM's responsibility; KPL does not implement a modulo IP allocator.

After finishing or canceling experiments and queued submissions, confirm Peer cleanup and preserve the results. Record the current Agent node selection before removing services: `remove` clears their placement labels. Then remove the stack separately using the procedure above. With every Swarm node Ready and the old network unused, run:

```sh
kpl swarm network reset
# Redeploy separately to the previously selected nodes; substitute their IDs/names.
kpl swarm deploy worker-a worker-b
```

The reset command uses the loaded `KPL_STACK_NAME` and `KPL_PEER_NETWORK`. It refuses to proceed while any service in that stack remains, including an otherwise idle Controller. It also rejects unavailable nodes, locally attached containers, missing/ambiguous networks, foreign or missing ownership labels, and failed inspections. The only allowed endpoint is Docker's internal overlay LB sandbox, verified by its exact `lb-<network>` key, `<network>-endpoint` name and full endpoint ID. Docker removes that sandbox through normal network removal; the command never deletes it as a container. Any Peer or unrecognized endpoint still blocks reset. Docker's removal API rejects service references and active network-attachment tasks on other nodes. Do not run deployment or other network maintenance concurrently with reset; inspection does not lock the cluster.

Only the helper-created baseline is supported: a Swarm-scoped attachable IPv4 overlay, default IPAM, one subnet, the two KPL ownership labels plus an optional `io.kpl.execution` marker, and no custom driver/IPAM options, address ranges, auxiliary addresses, or unrelated labels. Docker's generated VXLAN ID is replaced. The existing subnet and gateway are preserved, including when `KPL_PEER_SUBNET` was omitted during creation; a configured subnet mismatch fails before deletion. Custom/encrypted networks require a separate operator-reviewed reconstruction procedure.

The command rechecks preconditions, removes the captured network ID, creates the replacement, and verifies its settings and new ID. It does not stop services, disconnect containers, restart Docker, change configuration or placement labels, delete volumes, or deploy automatically. Data retention follows the [storage contract](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#data-storage-and-restart). There is no force override. Each Docker call is bounded by `KPL_DOCKER_TIMEOUT`.

After the removal command succeeds, one shared `KPL_DOCKER_TIMEOUT` budget covers disappearance of the old full ID, creation retries and visibility of the new full ID. Polling does not restart that budget. Only Docker's explicit `network with name <configured-name> already exists` rejection permits a creation retry. A timeout or another creation error can leave an uncertain outcome and is not replayed automatically. The command accepts completion only when the configured name resolves solely to the acknowledged new ID; a briefly reappearing old ID is allowed to converge. Any third ID stops reset without adopting or removing that replacement. Preflight checks, the removal command itself and final setting inspections retain their separate per-call limits.

During recreation, only an explicit single-line Docker daemon name-conflict rejection for this exact network is retried. Permission, transport and deadline errors remain failures. Captured creation diagnostics are limited to 8 KiB; overflow fails instead of inferring a safe retry.

Before deletion it prints the exact reconstruction command. If removal, creation, or verification fails, the command exits unsuccessfully and reports the uncertain or incomplete state. Inspect the network before retrying: a timed-out request may already have succeeded. Use the printed reconstruction command only if the network is absent; do not delete an existing replacement to retry. Once redeployed, verify cross-host connectivity with a small experiment before returning to repeated large runs. Recreating the overlay is a recovery operation, not a guarantee against recurrence of Docker synchronization problems. This manual reset command alone requires no KPL image rebuild; automatic initialization requires the updated image and stack.

## Dashboard login

`KPL_USER` and `KPL_PASSWORD` replace `KPL_API_TOKEN`. `init` defaults the username to `admin` and independently generates dashboard and Grafana passwords. `credentials` explicitly displays both logins; `config` redacts passwords. Sign in once at the Controller's **Log in** screen; running/stopping experiments, saving scenarios, deleting results, analysis and downloads then reuse the session. **Log out** ends it. Sessions last 12 hours and require another login after a Controller restart. No API-token fields remain.

Migrate an existing token-based configuration without recreating volumes:

```sh
kpl config set KPL_USER=admin
kpl config credentials
```

The migration removes the retired token entry, preserves unrelated settings, and generates `KPL_PASSWORD` only if it is missing. The retired token is not reused as a password. To choose credentials, use `configure KPL_USER=... KPL_PASSWORD=...`; environment overrides still take precedence at deployment. Publish the updated image and deploy Controller and Agents together after finishing experiments and cleaning up retained Peers. Their internal service key is generated automatically from the login settings; the browser never needs it.

All dashboard data, SSE, validation, analysis and downloads require login. Health/clock, Prometheus metrics and target discovery remain public for monitoring. Internal registration/telemetry and Peer discovery use the service key; Peer config JSON retains mode `0600`. Grafana has a separate account. HTTP is not encrypted; use a trusted management network or HTTPS proxy. See [API authentication](https://github.com/k-p2p-lab/kpl-v3/wiki/api#authentication) for session-cookie curl examples.

Configure internal Controller, Agent and Peer base URLs to reach the actual service endpoints directly. A login or URL-normalization redirect cannot acknowledge a mutation or telemetry delivery; see the [internal API contract](https://github.com/k-p2p-lab/kpl-v3/wiki/api#internal-cluster-endpoints).

## Migrate an Earlier v3 Stack

**Legacy exception:** skip this section for a new deployment. These direct Docker operations are only a one-time migration of an older, unmarked stack; routine operations above use the helper. The helper does not bypass its ownership checks.

The helper manages existing services only when their names match `${KPL_STACK_NAME}_{controller,agent,prometheus,grafana}` and they carry the service label `io.kpl.application=kp2plab-v3`. It refuses to change an older v3 stack without that marker, even if the stack name matches.

First stop existing experiments and confirm Peer cleanup. Export the existing stack name, control Node ID, Peer network name, image reference, and credentials into the shell, preserving their values, then directly redeploy the latest `stack.swarm.yaml` once. Docker does not read `.env.swarm` itself, so explicitly provide the file's actual values through the environment.

```sh
# Run on the manager after exporting the existing deployment values above.
docker node update --label-add "kpl.${KPL_STACK_NAME}.agent=true" worker-a
docker node update --label-add "kpl.${KPL_STACK_NAME}.agent=true" worker-b
control_address=$(docker node inspect --format '{{.Status.Addr}}' "$KPL_CONTROL_NODE_ID")
case "$control_address" in *:*) control_address=[$control_address] ;; esac
export KPL_CONTROLLER_METRICS_URL="http://$control_address:${KPL_HTTP_PORT:-8080}/metrics"
export KPL_PROMETHEUS_EXTERNAL_URL="http://$control_address:${PROMETHEUS_PORT:-9090}/"
docker stack config --compose-file stack.swarm.yaml >/dev/null
docker stack deploy --with-registry-auth --compose-file stack.swarm.yaml "$KPL_STACK_NAME"
kpl swarm status
```

The new placement uses stack-specific `kpl.<stack>.agent` labels instead of the shared `kpl.agent` label. If the existing Peer network is named `kpl-swarm-peers`, keep that name in `.env.swarm`. Switching to the helper's default name changes the ownership scope used for existing Peers. Use the helper for subsequent deployments, additions, and removals.

## Distribution and Capacity

Set startup defaults and per-Agent UI overrides using [Agent capacity and placement](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity). That guide owns balanced/random/pinned policies, proportional allocation, admission, and cleanup occupancy. The constraints below concern the deployment network.

Docker recommends `/24` addressing for ordinary overlay networks. Service tasks and endpoints consume addresses in addition to Peers, so do not set `server count × capacity` equal to the full address count. The default capacity of 20 is a starting point, not a performance guarantee. Extending v2's `/16` configuration or merely increasing capacity does not establish support for thousands of Peers. The current configuration uses a single shared Peer overlay; hundreds or thousands of Peers require a design for reachability across multiple networks and separate load testing. [Swarm overlay size limitations](https://docs.docker.com/engine/swarm/networking/#overlay-network-size-limitations)

Peers advertise only the overlay IPv4 address on their route to the Agent through libp2p. This keeps `docker_gwbridge` addresses that are unreachable from other servers out of bootstrap and Identify data. tc delay and loss apply to outbound traffic in the Peer namespace; extra latency from physical NICs, VXLAN, and server load remains. Comparing one-way latency between hosts also requires synchronized clocks.

## Agent analysis

Remote analysis runs through the standard Agent services. The Controller selects enabled, current Agents advertising `analysisProcesses: true`, excludes its own host and uses one executor per physical host. It freezes that pool for each analysis group. Before assigning or starting a new calculation, it rechecks the captured Agent instance, address and current eligibility. Disabled, unavailable, busy or replaced members receive no new calculation; already started calculations retain their cleanup obligations. A status update restoring the same captured instance re-evaluates waiting calculations without waiting for an unrelated calculation to finish. New hosts or replacement addresses join a later group. Consecutive individual and batch analyses at the queue head share the Controller slot and these Agent slots after Peer cleanup and final telemetry. Each Agent starts a fresh calculation process and receives captured source bytes over its control connection. Login configuration supplies the analysis-specific internal credential. The Controller's local calculation also runs in a fresh child process. See [analysis scheduling](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments#queue-the-next-experiments).

Deploy matching Controller and Agent images. The analysis handshake verifies protocol and analysis versions, then accepts matching executable hashes or matching immutable image references supplied through `KPL_RUNTIME_IMAGE`. This supports nodes with different CPU architectures in the same multi-platform deployment. Agents receive saved inputs through the Controller and do not need NAS mounts. Source and artifact blocks use raw binary payloads in private child-process protocol 2, with JSON retained for control metadata; remote analysis transport remains protocol 2, independently of the computation version documented in the [analysis API](https://github.com/k-p2p-lab/kpl-v3/wiki/api#background-analysis).

| Setting | Effect |
| --- | --- |
| `KPL_ANALYSIS_CPUS` | Maximum Go execution lanes per calculation child, from 1 to 4096. Default 4; clamped to CPU capacity available to that process. Applies to Agent and Controller calculations. |
| `KPL_ANALYSIS_MEMORY_MIB` | Go GC soft memory target per calculation child in MiB. Default 4096. This is not a container RSS limit. |
| `KPL_ANALYSIS_TRANSFER_MIB_PER_SECOND` | Source and artifact transfer limit per remote job in MiB/s, from 1 to 1024. Default 32. |
| `KPL_ANALYSIS_PREFETCH_MIB` | Sequential source read-ahead queue per Controller or Agent analysis job in MiB, from 1 to 1024. Default 64. Separate from the calculation child's memory target. |

Store analysis settings in the configuration file, then deploy after active experiments and analyses finish:

```sh
kpl config set KPL_ANALYSIS_CPUS=64 KPL_ANALYSIS_MEMORY_MIB=4096
kpl config set KPL_ANALYSIS_TRANSFER_MIB_PER_SECOND=32 KPL_ANALYSIS_PREFETCH_MIB=64
kpl swarm deploy
```

The Controller reads these values at startup and sends the CPU and memory settings when it starts each local or Agent calculation. They apply to the temporary calculation process; they do not change the long-lived Controller or Agent container's CPU or memory limits. Event/observation JSON decoding, graph calculations and independent message research projections use the available execution lanes, while rows and message reductions retain their original order. Membership and incident-edge indexes avoid repeated full history scans during churn analysis. Small inputs use the serial path. Input decoding and research batches retain their bounds; aggregate and graph data use additional memory. The GC memory target can be exceeded and is not a hard memory reservation. Order-dependent reduction and final serialization still contain sequential work, so configured CPU capacity is an upper bound rather than a guarantee of full CPU utilization.

For direct Controller execution, use `kpl run controller --analysis-cpus=64 --analysis-memory-mib=4096 --analysis-prefetch-mib=64`. Saving configuration alone does not change a running Controller or resize an active calculation's settings.

Controller and Agent calculations fetch upcoming sequential blocks from the current file while decoding the current block and stop fetching when the queue is full. The default is 64 MiB per analysis job, including the retained current block and an in-flight block. Concurrent calculations have separate queues. The queue belongs to the executing Controller or Agent supervisor; decoded JSON, accumulators and graphs in the calculation child use separate memory. Controller-local analysis reads captured local disk or NAS inputs through the same bounded queue. Prefetch starts after the analysis job is admitted from the shared queue. Cancellation stops read-ahead and waits for reader and process cleanup before another experiment can start. Source storage slots are released between block reads. The source and output transfer limits remain per remote job; zero does not disable them, and these network limits do not throttle Controller-local storage reads.

When upgrading a stack that still has dedicated analysis services, `kpl swarm restart --republish` rebuilds and deploys the unified Controller/Agent image after verified shutdown of the retired analysis services. Deployment operations verify stack ownership, stop the old Controller and analysis services, confirm their tasks have terminated and remove the retired services before deploying the Agent-based stack. Historical dedicated cleanup entries are released only for endpoints with that termination proof; an unreachable or absent endpoint alone is not proof. External Docker secrets remain under operator management. `KPL_ANALYSIS_NODE_IDS`, `KPL_ANALYSIS_SECRET` and the old external-worker connection settings are ignored when loading an older configuration and removed on its next configuration save; adding them to a new configuration is rejected.

Verified shutdown evidence is also retained beside the selected configuration as `<config-file>.analysis-retirement.json`, such as `.env.swarm.analysis-retirement.json`. This non-secret journal is scoped to the stack, control node and Swarm cluster and is written before retired services are removed. Keep it with the configuration, including when backing up or retrying after a failed image publish or deployment. A corrupt or mismatched journal stops deployment; service absence is not substituted for missing evidence. Run migration and retirement-proof updates from a Linux CLI host. Its kernel-managed journal lock is released automatically if the CLI exits, including after a crash.

Finish or cancel analyses and verify Agent cleanup before changing Agent addresses or login credentials. If the queue is waiting for an interrupted calculation to confirm cleanup, restore access to that Agent and let the authenticated idle check finish. Preserve `<data-dir>/.analysis-worker-cleanup.json` across Controller restarts; deleting the record does not prove that its calculation stopped.

Validate actual CPU, network and storage throughput before raising resource settings or adding Agent hosts. Compare analysis of the same saved inputs, including total analysis time, Controller resource use and aggregate NAS traffic. Verify that a subsequent experiment starts after all analyses in the active group finish and release their resources. Remote calculation still uses Controller storage reads and network bandwidth. [Docker overlay encryption](https://docs.docker.com/engine/network/drivers/overlay/#encrypt-traffic-on-an-overlay-network)

The reference tests compare complete child-produced analysis JSON and churn research JSON using execution budgets of 1 and 16. The version 11 reference uses the version 10 result with only its computation version updated. Both sides of each timestamp pair in the fixed inputs already use compatible clock bases. Separate tests cover mixed clock bases. The following benchmarks separate the in-process calculation engine, the actual child/IPC/output path and churn-heavy research projection. Use the same Go toolchain and CPU budget for both revisions, and compare completed JSON as well as elapsed time and allocation counts. Their captured inputs are synthetic and held in memory; NAS and external network throughput require separate measurement.

```sh
go test ./internal/controller -run '^(TestAnalysis|TestResearch)PerformancePreservesVersion11Reference$' -count=1
GOMAXPROCS=16 go test ./internal/controller -run '^$' -bench '^BenchmarkAnalysisPipeline(ChildCPU|CPU)$' -benchtime=2x -count=3
GOMAXPROCS=16 go test ./internal/controller -run '^$' -bench '^BenchmarkResearchMessageProjection$' -benchtime=1x -count=3
```

## Monitoring and Operations

Prometheus asks the Controller's HTTP service-discovery endpoint for registered Agent metrics URLs every five seconds. Each Agent advertises its own Swarm node address and the configured host-mode metrics port, so collection does not pass through a service VIP. A task must register with the Controller before it becomes a target. Grafana provisions the KP2PLab dashboard automatically. Check these together:

- The number of `up{job="kpl-agent"}` targets and the actual Agent task count
- The Controller's `kpl_agent_active_nodes`, `kpl_agent_capacity`, and `kpl_agent_up`
- Each Agent's `kpl_local_cleanup_pending` and `kpl_local_telemetry_queue_events`
- Actual experiment ready/start times, failure counts, and per-server CPU, memory, and network usage

Go process metrics describe only the Controller and Agent processes, not total Peer resource consumption. Agent Status and Grafana KPL CPU/memory measurements sum the Agent container and its owned Peers while retaining the process-only metrics. See [KPL resource collection and exports](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring#kpl-cpu-and-memory). Full node-status reports, Controller persistence and aggregation, central HTTP collection, and Docker CLI creation/deletion costs also limit scale. Records of terminated nodes and per-run Prometheus series are retained, so long churn experiments need measurements of both memory use and collection delays.

This stack publishes ports 8080, 9090, and 3000 in host mode on the control node, plus `KPL_AGENT_METRICS_PORT` (default 9091) on every selected Agent node. The latter must be free on all those nodes; separate stacks sharing a node need distinct Agent metrics ports. `KPL_HTTP_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT`, and `KPL_AGENT_METRICS_PORT` must all differ from one another and from Swarm TCP ports 2377 and 7946; the configuration helper and deployment preflight reject these conflicts before changing configuration or contacting Docker. Permit the Agent metrics port from the control node and, when direct browser access is needed, from the operators' trusted management network. Block untrusted sources because the metrics endpoint is read-only but unauthenticated. The Agent control API on 8090 and Peer ports remain internal and unpublished. Restrict the control-node ports with a management-network firewall or an authenticated reverse proxy. Dashboard reads and mutations require login; monitoring endpoints remain public. Anonymous Grafana access is disabled in this stack. [Publishing ports in Swarm host mode](https://docs.docker.com/engine/swarm/services/#publish-ports)

Monitoring configuration is distributed through Swarm configs, so the repository does not need to be copied to every server. Swarm configs are immutable. When configuration files change, give the config keys and their references in `stack.swarm.yaml` new versioned names to deploy new configs. Data volumes remain on the same control Node ID.

## Failures, Updates, and Shutdown

Agent updates and rollbacks use `stop-first`. Changing this to `start-first` can run two tasks with the same server and Agent ID concurrently, conflicting with cleanup of the previous Peers. Replacing an Agent stops the Peers it manages; uninterrupted upgrades of active experiments are not guaranteed. Adding a server does not move existing Peers, and only subsequent joins use the new capacity.

Draining a node affects Swarm service tasks. v3 Peers are standalone containers, so Swarm does not migrate them directly. A clean Agent shutdown removes its Peers. After an abnormal exit, restarting on the same node with the same Agent ID and Peer network name reclaims leftover containers. If the node rejoins or the stack, service, or network name changes, inspect labels on that server and separately remove Peers left under the previous ownership scope. Whole-host failures and network partitions are not hidden by recreating Peers on other servers.

The Controller is a single instance without a shared database or leader election. Keep `replicas: 1`. If the control node fails, restore backups and set the correct Node ID rather than starting on an empty local volume. Startup does not resume timed experiments or restore their full live indexes. Durable sealed summaries retain historical metric visibility; saved source and analysis files remain accessible through **Saved results** and the [download API](https://github.com/k-p2p-lab/kpl-v3/wiki/results#download-experiment-results). A previously running record is displayed as `interrupted`, which does not establish Peer cleanup.

A Controller crash alone does not stop Peers on Agents. An orderly Controller shutdown cancels active runs, then asks registered Agents to remove remaining Peers, including historical Peers retained by earlier versions. Before a planned update, finish or cancel active runs and allow this cleanup to complete. An unreachable Agent or cleanup failure is reported as a shutdown error; inspect that host for leftovers.

Each new Run, including a single Run and every batch iteration, uses fresh Controller and Agent child processes. The persistent services keep authentication, ownership, generation fences, Docker intents and durable telemetry; children are reaped only after confirmed Peer cleanup and final delivery. Unknown removal, unacknowledged telemetry or active private RPC work keeps the next task blocked. See the [process lifetime contract](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime). Upgrade while idle: deploy the updated Controller before Agents, then use matching images. Older Controllers reject the new Agent capability field, and unsupported Agents cannot participate in a new process-isolated Run.

A Run-process Agent reports `Peer create outcome is unconfirmed` when an interrupted daemon create has no confirmed outcome. It retains that attempt and occupied capacity; cleanup or Agent startup can remain pending until the exact container identity is observed and removed. A timed-out CLI and an initial not-found response do not establish that the daemon finished. Preserve the Agent data volume and use the reported attempt identity when investigating; the [intent recovery contract](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime) defines the required evidence.

Peer process outcome and container cleanup are separate. An original startup or unexpected exit failure remains `failed` with its error after a later removal succeeds. A normal stop whose only failure was container removal can recover to `stopped` once removal is confirmed. Failed removal retains occupied capacity and pending cleanup; capacity is released only after confirmed removal. Successful cleanup therefore does not establish that the Peer process or its experiment completed successfully.

The Agent [waits for the Peer container to stop](https://github.com/moby/moby/blob/v28.1.1/api/swagger.yaml#L8573-L8615) using its exact ID. If a wait or stop request loses its connection or receives HTTP 500, 502, 503 or 504, the Agent retries that request once after 250 ms within the original deadline. A cancellation or permission error ends the wait immediately.

When a stop request interrupts the wait or the Engine cannot confirm exit, the Agent asks Docker to stop that same container with a 35-second grace period. The Peer can finish its callbacks and send queued telemetry. Cancellation alone during startup counts as a requested stop. A separate shutdown failure still produces a nonzero exit code.

The Engine stop request and exit check share a 40-second limit within the two-minute removal budget. A successful stop or an already stopped response triggers an exit check of up to five seconds before removal. If the stop or exit check fails, the Agent logs a warning and still attempts forced removal. Startup rollback and recovery of abandoned containers can also use forced removal. [Forced removal](https://docs.docker.com/reference/cli/docker/container/rm/) can lose telemetry that the Agent has yet to accept.

If the Engine stop request or its exit check still fails, look for `fields.peerShutdownUnconfirmed` on the Agent's `measurement_terminated` event in `events.jsonl`. The flag means the Agent could not verify the Peer exit before removal. For example, Docker may return `404` on stop if the container has already been removed. A `measurement_stop` event comes from the Peer itself. Check for it separately.

Use `kpl swarm remove` for full removal, including recovery from unhealthy services. Service deletion does not require successful final Controller telemetry collection. When network-manager is present, the command first attempts Manager/Agent shutdown verification to decide whether the standalone gateway can be removed; unverified shutdown preserves the gateway under the removal contract above. Docker still handles container termination using the configured stop grace periods; successful removal means the manager has no stack services, not that every container on an offline host has stopped. Standalone Peers may remain after an Agent failure; inspect the affected host or restart with the same ownership scope to reclaim them. For a planned shutdown, finish/cancel experiments and download their results before removal.

On SIGTERM, the Controller stops accepting new experiments and waits for HTTP connections, experiment jobs, Peer cleanup, final telemetry collection, and the final run-state save. The default `jobShutdownTimeout: 3m` applies separately to job shutdown, Peer cleanup and final collection. Final delivery, observation, journal/summary sealing and normal Run-worker retirement share the final-collection deadline. A failed worker's reconciliation has separate three-minute Peer cleanup and final-delivery budgets. The stack gives the Controller a `20m` stop grace period to cover cancellation, failed-worker recovery and the final service cleanup. Healthy exits complete as soon as their checks finish. Agents receive `4m`, covering up to 175 seconds of Peer cleanup followed by HTTP-handler completion and a bounded telemetry drain. Increase the Controller grace period as well when a scenario uses a longer `jobShutdownTimeout`; external service managers must allow those grace periods to finish. These are cooperative operation budgets; a blocked filesystem syscall cannot be forcibly canceled by a Go context.

The Controller keeps Agent event ingestion available after canceling runs, then removes Peers retained by completed runs and drains Agent queues before closing HTTP. This final Agent cleanup/drain has an additional 190-second budget. Full `remove` does not wait for this process. `KPL_CONTROLLER_STOP_TIMEOUT` bounds each Controller shutdown verification pass in `restart` and defaults to 1260 seconds. `KPL_AGENT_STOP_TIMEOUT` defaults to 240 seconds and bounds each other service's verification pass in `restart` and cleanup verification in `node remove`, including Docker inspections. These client-side limits do not extend Docker's configured stop grace periods. Existing saved settings keep their values; if an earlier 660- or 960-second default is stored, use `kpl config set KPL_CONTROLLER_STOP_TIMEOUT=1260` before maintenance and deploy the updated stack's grace period. Longer scenario cleanup limits require larger Docker grace and CLI verification limits. `KPL_DOCKER_TIMEOUT` bounds individual daemon commands and the service-removal verification wait.

Noninteractive CLI commands run in separate process groups. Cancellation terminates the group, with a bounded grace period before forced termination, and inherited output pipes have a bounded completion wait. An error after the command leader exits also triggers group cleanup, including a nonzero exit while a descendant still holds an output pipe. Agent and network-manager Docker helpers likewise bound output-pipe waits and reclaim their helper groups on failure or cancellation. Interactive commands keep foreground terminal behavior. These guards stop local helper processes; they do not roll back a Docker daemon mutation or confirm that a Peer container was removed. Inspect uncertain daemon state before retrying.

The network-manager and network-gateway roles stop new HTTP admission and cancel active request contexts during shutdown. They wait for those handlers and their Docker-command cleanup before returning a clean exit. This join is bounded to three minutes; an unfinished handler returns a shutdown error. Confirming helper exit still does not establish the outcome of a previously submitted daemon mutation.

### Rebuild and restart

Use `kpl swarm restart` without `--republish` for planned maintenance of an existing stack. It requires an existing Controller and Agent service. The command validates deployment settings, effective Agent placement and retained task history, then pulls the configured tag from the registry and verifies its digest before stopping services. `--image` or a deliberately configured digest reuses that pinned image after a verified pull. A pull failure leaves the services running. Restart does not build or publish: publish local source explicitly with `kpl image publish` first. Placement and task history are checked again before shutdown. Unavailable task owners, missing history and retained failed or unclean tasks block restart.

```sh
# Pull the current configured tag and restart with the current Agent selection.
kpl swarm restart
# Also select currently eligible worker nodes; retain existing Agent labels.
kpl swarm restart --workers
# Publish local source for multiple platforms, then restart.
kpl image publish --platforms linux/amd64,linux/arm64
kpl swarm restart
# Reuse a published digest without building or pushing.
kpl swarm restart --image sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
# Use a different configuration file and explicitly add an Agent node.
kpl --env-file /path/to/lab.env swarm restart worker-c
```

Without `--republish`, restart first pauses Controller placement and waits for a clean exit while Agents remain available for Peer cleanup and final telemetry. It then stops Agents and the remaining services, including monitoring, and verifies both captured tasks and scheduler replacements. Temporary placement constraints prevent replacements from starting during this sequence. Once all checks pass, stack deployment restores the declared placement and starts the services even when the image digest is unchanged. Service definitions, data volumes, networks, configs and the standalone gateway are retained. Changed monitoring configs still require new versioned names and references as described above.

Task capture, placement changes and service stops use the full immutable service IDs whose ownership was inspected. The CLI rechecks that service set after image pull and before deployment. A removed or replaced service, changed ownership or an unreadable inventory aborts the sequence; already paused services remain available for inspection.

If shutdown verification fails, no deployment is submitted; services already paused remain paused for inspection. Check task history, node availability and service logs before retrying `restart`. A later deployment error can leave services paused or partially updated; inspect `status` and resolve the reported error before recovery. The separate `remove` command remains the failure-tolerant teardown path. Successful restart submission does not establish API readiness: check `status` and wait for Controller access and Agent registration before starting another experiment. Finish or cancel experiments and save their results before planned maintenance; a restart does not resume unfinished runs automatically.

For a remove → publish → deploy sequence, use `kpl swarm restart --republish`. It checks the source build context, deployment settings and node selection before removal, records the effective Agent nodes, then completes stack removal before building and publishing the current source. It pulls the configured tag again, resolves its current registry digest and pins the new deployment to that digest. Bare `--republish` restores the captured Agent selection even though removal clears its placement labels; an explicit node list or selector instead deploys only that selection. Neither the tag nor a resolved digest is written back to configuration.

After removal, republish also checks for Agent placement labels outside the requested or captured node set. A remaining out-of-selection label or an inspection failure stops the sequence before building or publishing, so a best-effort label cleanup failure cannot silently expand the Agent deployment. Standalone `remove` retains its best-effort label cleanup behavior.

```sh
# Remove, publish for the manager's native platform, and redeploy existing nodes.
kpl swarm restart --republish
# Publish for every target architecture and select eligible workers.
kpl swarm restart --workers --republish --platforms linux/amd64,linux/arm64
```

`--republish` requires a mutable configured `KPL_IMAGE` tag. Combining it with `--image`, or using a configured `repository@sha256:...`, is rejected before Docker calls or removal. Configure the intended tag with `kpl config set KPL_IMAGE=registry.example.com/kpl-v3:latest` first when needed. `--platforms` without `--republish` remains invalid for restart; omitting it uses the same native build as `kpl image publish`.

This option uses the [failure-tolerant removal path](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#add-and-remove-agents-from-the-manager), rather than the clean restart sequence above. It preserves data volumes and the external Peer network under that removal contract, but does not guarantee final telemetry from an unhealthy stack. Each failed stage stops the sequence. Once removal has completed, a build, push, pull or deployment failure can leave the stack stopped or partially redeployed; there is no rollback or fallback to an older image. Resolve the reported error before deploying again. Finish or cancel experiments and save results before using this option.

### Data storage and restart

Controller records, network-manager recovery state, Prometheus time series, and Grafana data live in separate named volumes on `KPL_CONTROL_NODE_ID`. Ordinary service recreation and `kpl swarm remove` retain these volumes. Preserve the entire Controller data directory to retain scenarios, run records, and deletion markers; back up Prometheus and Grafana separately if their history or settings are needed. Volume deletion is not part of routine shutdown. If using custom storage or bind mounts, verify write access for the container UID/GID and remember that paths are resolved on the Docker daemon's host.

Keep the Controller data volume local, with only its `/var/lib/kpl/data/runs` subdirectory mounted on the NAS when desired. Active recording and a small archive metadata index use `/var/lib/kpl/data/current-run`. NAS copies, verification, and deletion run independently of experiment persistence; pending files survive service recreation. Preserve both directories and hidden storage/deletion manifests when backing up. Existing NAS results are indexed asynchronously after restart. See [result storage](https://github.com/k-p2p-lab/kpl-v3/wiki/results#local-recording-and-archive-storage).

Set **`KPL_ARCHIVE_HOST_PATH`** to persist an external archive directory in the CLI's deployment configuration. Its default is empty: the supplied stack continues to use `runs/` inside the local Controller data volume. A configured value adds a direct read/write bind mount from that directory on **`KPL_CONTROL_NODE_ID`** to `/var/lib/kpl/data/runs`, while retaining the existing parent data volume and local `current-run/`. Both `kpl swarm deploy` and `kpl swarm restart` validate and apply the same generated Compose override. The setting is reapplied on later deployments; the private temporary override is removed when the command returns.

The source must be an absolute, normalized Linux directory path other than `/`, without trailing slashes, `.`/`..` components or control characters. Spaces, dollar signs and quotes are literal path characters; use normal shell quoting when passing them to `kpl config set`. Paths are resolved on the control node, including with a remote Docker context. The CLI does not inspect or create the path on the operator's machine, mount a NAS, or verify that an existing host directory is backed by the intended NAS. Prepare the host mount before starting Controller tasks, verify its source and a known archived Run, and grant the Controller UID/GID the [archive permissions](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#archive-directory-permissions) described below. A host mount visible through an alternate Docker data-root path does not establish that the Controller sees it.

**Before changing an existing deployment, preserve and inspect both the current Controller volume's `runs/` and the intended NAS archive.** An earlier missing NAS mount may have left newly archived payloads in the local volume and already removed their `current-run/` logs. The new bind hides that underlying local archive directory; it does not copy, merge or remove it. Perform any migration with writers stopped, compare manifests and immutable objects using their recorded size and SHA-256, and resolve conflicting names without blindly overwriting either copy. Changing the mount alone cannot merge those datasets.

When both archives have stopped writers and their Run directory names do not overlap, the following example copies the default `kpl` stack's local archive without overwriting existing NAS files or deleting local data. The root-only exclusion preserves the NAS identity and skips private staging directories; manifests inside each Run are included. Ensure the NAS has enough free space first. The second command performs a read-only content comparison; continue only if it succeeds with no differences or errors. Archives with overlapping Run names require manifest/object reconciliation before using this procedure.

```sh
rsync -rlt --info=progress2 --ignore-existing --exclude='/.*' \
  /var/lib/docker/volumes/kpl_controller-data/_data/runs/ /mnt/nas/kpl/runs/
rsync -rlcn --out-format='%i %n' --exclude='/.*' \
  /var/lib/docker/volumes/kpl_controller-data/_data/runs/ /mnt/nas/kpl/runs/
```

After verifying the archive contents and completing any required migration, apply the setting through planned maintenance:

```sh
# On the control node, verify the intended archive filesystem first.
findmnt -T /mnt/nas/kpl/runs -o TARGET,SOURCE,FSTYPE
# After preserving/migrating existing archives, save the control-node directory.
kpl config set KPL_ARCHIVE_HOST_PATH=/mnt/nas/kpl/runs
kpl swarm restart
# On the node running the Controller, verify the actual container mounts.
docker inspect CONTROLLER_ID --format '{{range .Mounts}}{{println .Type .Source "->" .Destination}}{{end}}'
```

Verify the new Controller sees the intended NAS filesystem at `runs` and local storage at `current-run`. If the destination identity differs, use the Dashboard's verified archive reconnection after confirming these paths. Keep the original local archive until the Controller's referenced-object size and SHA-256 verification has completed. The manual copy and bind configuration do not reclaim that local backup's space automatically.

For an initial deployment, set the same key with `kpl config init` or `kpl config set`, then use `kpl swarm deploy`. To return deliberately to the local archive, set `kpl config set KPL_ARCHIVE_HOST_PATH=` and apply it through planned restart. Removing the direct bind exposes the retained local volume's `runs/` again; it does not import NAS data or rewrite archive references. Changing or clearing the path can therefore leave previously archived objects unavailable. Preserve the original data and identity markers, and follow [verified reconnection and recovery](https://github.com/k-p2p-lab/kpl-v3/wiki/results#local-recording-and-archive-storage) when the visible destination changes.

`KPL_RUN_MIN_FREE_BYTES` defaults to `1073741824` (1 GiB) and is persisted by `kpl config set`. It checks local free space before and during a run, not NAS capacity. A batch waits between runs when below this threshold; an active run fails and cleans up if a periodic check detects low space or recording failure. `0` disables free-space checks, but write errors still fail the run. Apply setting changes through normal deployment. NAS unavailability can still consume local space as pending results accumulate, so size the local volume for the largest run and the expected backlog.

Configure background archive throughput with `kpl config set KPL_ARCHIVE_MIB_PER_SECOND=0` (or a positive integer) and apply it with normal Controller redeployment. The default, units, unlimited mode and experiment-pause rules are defined in [archive storage](https://github.com/k-p2p-lab/kpl-v3/wiki/results#local-recording-and-archive-storage). Changes are read at Controller startup; the current transfer does not change speed in place.

The Controller fails at startup when its data directory is not writable. It writes run metadata to a temporary file and renames it on the same filesystem, preventing partial JSON reads. Event batches are appended and synchronized before acknowledgment. Admission journals, ownership records and submission receipts are synchronized at their commit boundaries; finalization synchronizes source logs. Individual progress updates are not all forced to disk, so an abrupt power failure can still leave interrupted metadata. Retained results become available after restart, while live execution and counters are not restored.

Each Agent mounts a node-local `<stack>_agent-data` volume at `/var/lib/kpl/agent`. Its `telemetry-spool/` preserves accepted, unacknowledged events across Agent service replacement and replays them after startup. Keep it on local persistent storage, include it in node backups, and retain it when replacing tasks. This volume is not replicated to another Swarm node. When host reboot is enabled, the same directory also retains `host-reboot.json`, the durable command receipt, and `host-reboot-rejections/`, the operation-specific refusal ledger. Preserve it across Agent restarts; removing it is not a safe way to retry an uncertain reboot. A receipt for the current boot keeps Peer and telemetry admission closed. If an existing receipt cannot be checked because the host boot ID is unreadable, Agent startup fails instead of assuming a new boot. The fixed helper container remains as a per-boot fence and is not automatically removed, restarted or replayed. An old task without this mount cannot retroactively persist its in-memory queue; use orderly shutdown when applying the update.

On Linux, an Agent takes an exclusive advisory lock on `<agent-data-dir>/agent.lock` before recovering history or the spool. A second Agent using the same directory, including through a path alias or symbolic link, fails startup; independent data directories remain independent. Keep the stack's `stop-first` update and rollback order. Initialization failure, completed `Run` shutdown, `Close`, or process exit releases ownership. The lock file remains in place and stores no PID or token: its presence alone does not mean another Agent is running. Do not delete it to bypass ownership, because replacing its inode could admit two writers. See [development lifecycle guidance](https://github.com/k-p2p-lab/kpl-v3/wiki/development) for callers that construct an Agent without running it.

Local disk synchronization adds I/O work on both Agents and Controller. Use storage sized for the telemetry rate and watch write latency; it does not guarantee zero measurement overhead. NAS remains confined to `runs/`. Forced Peer termination before Agent acceptance, a lost volume, or storage that does not honor synchronization can still lose data; result integrity fields and analysis evidence report what was verified.

Background job state, completed analysis JSON and compact summaries also live in the Controller volume. Completed work can be reused after restart; unfinished/canceled work is resubmitted. Ordinary run ZIPs do not include these caches; see [analysis and image retention](https://github.com/k-p2p-lab/kpl-v3/wiki/results#analysis-and-image-retention) for preservation boundaries.

#### Archive directory permissions

The supplied image fixes the non-root `kpl` user at **UID 100, GID 101**, including numeric `USER 100:101`. It creates `data/current-run`, `data/runs` and `agent` with that ownership in the image so a new empty Controller volume receives prepared directories. Image rebuilds retain the same identity. An existing volume or NAS mount retains its own ownership and ACLs; verify access for the actual container user, including any deployment override:

```sh
docker exec CONTROLLER_ID sh -c 'id; ls -ldn /var/lib/kpl/data/runs; ls -ln /var/lib/kpl/data/runs/.kpl-store-id'
```

`confirm archive reconnect identity: ... .kpl-store-id: permission denied` means the Controller cannot access or create the archive identity. Host login or Agent root access does not establish Controller access. Grant the Controller UID/GID permission to create files and directories, write and rename objects, and remove transferred/deleted entries. Existing archive objects must be readable. Identity read/create/write failures include the effective Controller UID/GID and target path.

For a KPL archive directory used by **UID 100, GID 101**, the following changes only that directory's ownership and grants its owner directory access. Use the actual values from `id` for a custom image or user override, and run Docker with the privileges required on the host:

```sh
docker exec --user 0:0 CONTROLLER_ID sh -c \
  'chown 100:101 /var/lib/kpl/data/runs && chmod u+rwx /var/lib/kpl/data/runs'
```

This is not recursive. If the NAS rejects it with `Operation not permitted`, apply the ownership or ACL on the NAS to the mapped Controller identity. NFS root squashing and server ACLs can restrict container root as well; check the export's identity mapping. Check existing Run directories separately if a later transfer reports a permission error there.

Confirm file creation as the normal Controller user, then choose **Reconnect archive → Confirm reconnect**:

```sh
docker exec CONTROLLER_ID sh -c \
  'archive_probe=$(mktemp /var/lib/kpl/data/runs/.kpl-write-check.XXXXXX) && rm -- "$archive_probe"'
```

When a confirmed reconnect candidate has no identity file, the archive worker now checks temporary-file creation, write/sync, rename and removal before hashing historic objects or accepting a new identity. The probe does not publish an identity or modify result data, and its NAS I/O holds no Controller persistence lock. A permission failure reports the actual UID/GID immediately. Keep the NAS ownership/ACL across remounts and replacements; the application cannot grant itself access denied by the NAS. Preserve identity files. The storage-status tooltip retains the full reconnect failure and current status when the inline text is shortened.

## Validation Scope

Use `kpl dev test swarm` for native Go command, generated Bash completion, Agent container bootstrap and optional Make bootstrap regressions. These checks simulate Docker responses, including unhealthy tasks, missing history, ownership conflicts, cleanup retries and restart ordering. `kpl dev test linux` runs all Go and patched PubSub tests in the Docker test stage. These tests do not deploy a real cluster. See [development checks](https://github.com/k-p2p-lab/kpl-v3/wiki/development#container-and-browser-regression-checks) for scope and dependencies.

An earlier validation record reports `remove-node`, `add-node`, and full `remove` with Controller and Agent test services that exit on SIGTERM in a separate Docker 29.7.2 daemon. It reports clean exits recorded as `shutdown / PID 0 / exit 0`, a new task after placement was restored, zero stack services after final removal, and preservation of an unaffected running task ID when another node was excluded. The original execution artifacts are not included in the `kpl-v3` source repository, so this is a historical report, not verification of the current checkout or a full registry/Peer experiment. That report predates the current direct-service-removal behavior of `remove`; use the native operator tests described above when assessing the current implementation.

For Swarm preflight, use `kpl swarm check`; the native operator loads configuration and performs the deployment checks. This checks configuration, placement, and the overlay, but does not install kernel rules on every Agent node or verify cross-host traffic. Validate actual network shaping with a scenario on the selected Swarm nodes. Neither deployment preflight nor the package tests replace the distributed smoke test, actual cross-host VXLAN communication, or throughput measurements.

Run the [distributed experiment example](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/swarm-smoke.yaml) on at least two servers. Check that ready Peers appear on different Agents, advertised addresses belong to the Peer overlay, and publish/deliver events occur on both servers. The example creates one boot Peer and five workers, requiring total capacity of at least 6. Then increase the target Peer count gradually while recording readiness delays, failure rates, distribution, and resource usage. Also verify exclusion of stale Agents, leftover-container cleanup, and Prometheus target replacement after network partitions or Agent restarts.

### Earlier Stack Validation: 2026-09-04

The historical record below predates the manager CLI `scripts/swarm.sh`, and its original run archive is not included in the `kpl-v3` source repository. It is not validation of the current checkout or the CLI's complete configuration, deployment, node-placement and removal workflow on an actual cluster.

The environment consisted of **two isolated Docker daemons on the same WSL2 Linux kernel**. Docker 29.7.2 manager and worker daemons were configured with an actual attachable overlay. The existing host's Swarm state was not changed. This tested placement, VXLAN, and service discovery between two daemons, not physical-server NICs, MTUs, failures, or throughput at scale. The same local image was preloaded into both daemons; registry authentication and image pulls require separate validation.

| Item | Result |
|---|---|
| Linux code validation | Full Go suite passed. The Agent package and Swarm shell regression tests passed again after the final timeout-budget fix |
| Swarm deployment | Two global Agents, one Controller, one Prometheus, and one Grafana ran successfully. Preflight passed on the actual manager |
| Node distribution | Six Peers were split evenly across two Agents with capacity 4: three Peers per Agent, all ready and connected |
| Peer addresses | Every advertised address was a single Peer overlay IPv4 address on TCP 20000. No gateway bridge addresses were included |
| Network and publishing | Workers used 25ms delay, 2ms jitter, and 0.5% loss. Published a 4096-byte payload 50 times and recorded 300 deliveries, 150 per Agent |
| Monitoring | Both Prometheus Agent targets, the Controller, and Prometheus itself were UP. Grafana dashboard UID `kpl-experiments` and the datasource API connection were verified |
| Task replacement | After an image update, node-based Agent IDs were preserved while task IPs changed and Prometheus targets were refreshed |
| Clean shutdown | Run `run-20260904T040249Z-34d32bbb9559adbba6519a558c6cc107` completed; both Agents reported activeNodes 0, and each daemon had zero remaining Peer containers |

The historical publication and delivery counts above came from cumulative `kpl_events_total`; the snapshot summaries at that time used the recent-event buffer. Current v3 run summaries accumulate independently of that buffer, as defined in [experiment metrics](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics). The first load run exposed a shared 45-second creation-and-startup timeout that terminated a Peer. The results above were obtained after separating those stage budgets.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko).
