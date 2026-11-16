# Development Guide

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

The canonical Go module path is `github.com/k-p2p-lab/kpl-v3`, and [`go.mod`](https://github.com/k-p2p-lab/kpl-v3/blob/master/go.mod) requires Go 1.25 or later. This guide covers the v3 development workflow; [project overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) and [concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) describe the project goals and design.

Read the [development and review philosophy](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy) for the project's investigation, review and acceptance principles. This guide owns the executable development workflow.

## Build and Validate on Linux

The single Go entrypoint is `cmd/kpl-master`, built as `bin/kpl`. The same executable handles development, Swarm operations and the `controller`, `agent`, `swarm-agent`, `peer`, `resource-monitor`, `network-manager` and `network-gateway` container roles. Use `kpl run ROLE --help` for role-specific flags. Container roles accept flags only and reject unexpected positional arguments before startup. Help remains available when a numeric or boolean environment default is invalid; an explicit flag can override that default. Container roles run without a source checkout.

Use Go 1.25 or later to bootstrap the executable from the source repository root. `make` and `make build` only build `bin/kpl`; all subsequent commands use this binary:

```sh
make
export PATH="$PWD/bin:$PATH"
kpl help
kpl dev check
```

`--repo DIR` (or `KPL_REPO`) explicitly selects the `kpl-v3` checkout. Otherwise the CLI searches the current directory and ancestors, sibling `v3`/`kpl-v3` directories, and locations near its executable. Use `kpl --repo /path/to/kpl-v3 ...` when operating from elsewhere. Help and version do not read credentials or contact Docker. Output failures from version and configuration reporting produce a nonzero exit status; automation must check that status before using the output.

The CLI groups commands by task: `dev` builds and checks source, `config` manages saved settings, `image` manages container images, `swarm` operates the cluster, `scenario` validates or prints input, and `run` starts a container role. Use `kpl help GROUP` or `kpl GROUP --help` for each group. The earlier top-level development commands, flat Swarm configuration/image/node commands, Make-style aliases and direct container-role entrypoints have been removed. The grouped tree in [command entry points](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points) is the CLI reference. Make itself still only builds the executable.

The CLI implements configuration, Swarm orchestration and scenario validation in Go. Build, test and publish commands use the source checkout and external Go, Node.js or Docker tools as appropriate. Deployment uses Dockerfile, stack YAML and monitoring configurations. Agent task discovery and startup are handled by `kpl run swarm-agent` in the same process.

Operator commands that capture subprocess metadata limit it to 8 MiB. Oversized output cancels the producer and fails without using partial metadata for deployment decisions. Streamed build/test output and `swarm logs` are not subject to this capture limit.

`kpl version` reports this executable's release version, source revision, modified-source flag, Go version and executable SHA256; `--json` returns the same fields under `cli`. An optional `buildTime` is included when stamped. `kpl config version [--json]` additionally reads the effective configured image and its digest when explicitly pinned, without querying Docker. See [deployment identity](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points) for the distinction between executable, configured image and running Controller identity.

From the selected checkout, `kpl dev check` rebuilds `bin/kpl`, then runs vet, all module Go tests, patched PubSub tests and UI tests. Go, Bash, Linux utilities and Node.js are required for this scope. Make bootstrap checks run when Make is available. Select a narrower check as follows:

| Command | Scope |
| --- | --- |
| `kpl dev build` | Rebuild `bin/kpl` |
| `kpl dev vet` | Run Go static checks for the module |
| `kpl dev test go` / `kpl dev test` | Run all module Go package tests, including the operator, and patched PubSub KPL/Score tests |
| `kpl dev test swarm` | Run the `cmd/kpl-master` and `internal/master` regressions using simulated Docker responses and Bash completion fixtures |
| `kpl dev test ui` | Run Node.js UI regression tests |
| `kpl dev test race` | Run module Go package tests with the race detector |
| `kpl dev test linux` | Build and run the Docker Linux test target |

Race checks are separate from `check`:

```sh
kpl dev test race
```

The module suite uses a 300-second package timeout, including the Docker test target. The race command sets `GORACE=atexit_sleep_ms=0` and a 900-second package timeout for the large-state and repeated subprocess regressions. These are test budgets, not experiment timeouts. Agent tests repeatedly launch their test executable to simulate Docker commands; the race setting removes the runtime exit delay while retaining detection. Native Swarm and Agent bootstrap regressions simulate Docker responses.

Lifecycle regressions cover cancellation, descendants retaining command output pipes, failed Peer cleanup recovery, duplicate Agent data-directory ownership, and replay of accepted telemetry after a process restart. Run-worker tests use actual OS children to verify removal, final ACK, private RPC quiescence, PID replacement and temporary-state release at each Run boundary. They also cover child loss during creation, large paged state, cold historical summaries and write-ahead journal recovery. Cross-Run tests compare a fresh 500-Peer target with the same target after a dense failed Run, including two 100-Peer replacement waves, placement/seed/lifetime samples, metrics and residual runtime state. Delayed old-Run requests, events and heartbeats are injected while the target is active; separate regressions exercise retirement during heartbeat preparation, legacy identity handling and large historical replay. The Linux `cmd/kpl-master` integration builds the production executable and checks its default private dispatcher with local HTTP fixtures. These use simulated Docker/storage responses; passing them does not establish real Swarm or NAS behavior. See the [reset contract](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture#per-run-process-lifetime).

On Linux, an initialized `agent.Server` exclusively owns its data directory until shutdown. `Run` closes the Server when it returns. Callers using `agent.New` without `Run` must call `Close` after their operations and producers finish, including in tests; use separate temporary data directories for independent Servers. Do not remove `agent.lock` to allow overlapping instances. The lock and deployment order are defined in [Agent storage ownership](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#data-storage-and-restart).

Validate a scenario without running it:

```sh
kpl scenario validate --scenario examples/smoke.yaml
```

CLI validation follows the same [scenario submission size limit](https://github.com/k-p2p-lab/kpl-v3/wiki/api#scenario-library) as Dashboard validation. It checks cancellation before reading, parsing and reporting success. `scenario show` streams raw regular files without imposing that validation-size limit. File/output cancellation is cooperative between I/O calls; it does not preempt an already blocked filesystem syscall.

Omitting `--scenario` selects `examples/smoke.yaml` from the chosen checkout. An explicit scenario path is relative to the caller and is parsed inside `kpl`, without Go or a source checkout. Swarm and configuration paths are described in the [command entry points](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points).

Make exposes only its default build and `make build`. Use `kpl dev check`, `kpl dev test`, `kpl scenario validate` and `kpl swarm ...` for all other work. The former management shell entrypoints and their compatibility test mode have been removed.

## Run development experiments on Swarm

Build and publish the updated image, then deploy it with the [Swarm workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment). A single Linux node can host a development Swarm: use `KPL_MIN_AGENTS=1` and `deploy --all`. Agents require an active Swarm node and an explicitly configured image and attachable Peer overlay. Run the distributed smoke scenario on at least two Agent nodes when checking cross-host placement and connectivity.

## Container and Browser Regression Checks

With an already available Linux Docker daemon, run the runtime Docker test target without installing Go on the host:

```sh
kpl dev test linux
# Direct equivalent from the runtime repository root:
docker build --target test -t kpl-v3:test .
```

The [`Dockerfile`](https://github.com/k-p2p-lab/kpl-v3/blob/master/Dockerfile) builds the same `cmd/kpl-master` executable for the image. Image publishing from a Git checkout stamps the source being built with its actual Git revision, modified-source flag and UTC build time. Source archives without Git retain unavailable revision metadata. Direct Docker builds can supply `KPL_SOURCE_REVISION`, `KPL_SOURCE_MODIFIED`, `KPL_BUILD_TIME` and `KPL_VERSION` build arguments. The executable hash remains separate from any image digest.

The test stage runs all module Go and patched PubSub tests directly with `CGO_ENABLED=0`, using Bash for completion and Agent bootstrap regressions. `kpl dev test swarm` selects the native command and bootstrap tests. The two-container network impairment test is opt-in and skips in an ordinary test build; package tests do not establish actual Swarm placement, cross-host connectivity or kernel shaping behavior.

Browser logic has Node.js regression tests, separate from the Docker test target. With Node.js installed, run:

```sh
kpl dev test ui
```

## Windows Workspace Rules

Use Windows for editing and static inspection. Do not run native Windows `go test`, `go test -c`, generated test executables, or commands such as `kpl dev test`  that invoke them. Do not launch commands that require an interactive firewall, security, or elevation dialog. Use the Linux Docker test target above or an existing non-interactive Linux host for executable validation. If neither is available, report static inspection separately from runtime validation.

The runtime image uses `CGO_ENABLED=0`. Shell scripts, Dockerfiles, and Makefiles retain LF endings through [`.gitattributes`](https://github.com/k-p2p-lab/kpl-v3/blob/master/.gitattributes). The runtime image contains the built application and runtime utilities, not Go or Node.js development tools.

## Documentation

The wiki owns project and implementation documentation. The `kpl-v3` source repository keeps executable code, examples, and validation inputs. English is the default; update the matching `_ko` page together and keep actual English UI labels in Korean guidance.

Follow the [shared documentation policy](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide) for wiki scope, splitting, and language pairing. Keep the [documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) current. In v3, `experiments` owns execution/recovery, `results` owns retained artifacts, `monitoring` owns operational telemetry/logs, and `api` owns HTTP/SSE contracts. `experiment_metrics` and `bandwidth` own formulas; `visualization` owns chart operation. Link to the owner instead of copying definitions.

With the supplied v2 sources in the sibling directory, verify the analysis inventory with:

```sh
python3 scripts/audit-v2-analysis.py --v2 ../v2
```

This detects changed v2 analysis fields/source hashes; it does not prove numerical equivalence or current runtime validation. Distinguish performed checks from retained historical records, and do not add separate bug-fix diaries during documentation updates.

---

Korean translation: [한국어](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko).
