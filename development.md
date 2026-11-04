# Development Guide

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

The canonical Go module path is `github.com/k-p2p-lab/kpl-v3`, and [`go.mod`](https://github.com/k-p2p-lab/kpl-v3/blob/master/go.mod) requires Go 1.25 or later. This guide covers the v3 development workflow; [project overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) and [concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) describe the project goals and design.

## Build and Validate on Linux

The Go operator entrypoint is `cmd/kpl-master` in the same `kpl-v3` module. Build it as `bin/kpl`. The application entrypoint remains `cmd/kpl`; its local runtime binary is `bin/kpl-runtime`. Controller, Agent and Peer containers continue to use their runtime executable. Keep the operator and runtime output names separate.

Build the operator with Go 1.25 or later from the runtime source repository root, then put `bin` on `PATH`:

```sh
go build -o bin/kpl ./cmd/kpl-master
export PATH="$PWD/bin:$PATH"
kpl help
kpl check
```

`--repo DIR` (or `KPL_REPO`) explicitly selects the `kpl-v3` checkout. Otherwise the CLI searches the current directory and ancestors, sibling `v3`/`kpl-v3` directories, and locations near its executable. Use `kpl --repo /path/to/kpl-v3 ...` when operating from elsewhere. Help and version do not read credentials or contact Docker.

The operator implements configuration and Swarm orchestration in Go and invokes Go, Node.js and Docker directly. Its ordinary commands do not require the old Makefile or manager shell entrypoints. The v3 source and deployment assets remain necessary: Dockerfile, stack YAML, monitoring configurations, examples and the Agent's container bootstrap are application inputs, not operator entrypoints.

From the selected v3 checkout, use `kpl check` to build both operator and runtime, then run vet, all Go tests including the operator, patched PubSub tests, and UI tests. Go, Bash and Node.js are required for that scope; Bash executes regression tests of the generated completion function. The following commands select a narrower check:

| Command | Scope |
| --- | --- |
| `kpl build` | Build operator `bin/kpl` and runtime `bin/kpl-runtime` |
| `kpl vet` | Run Go static checks for the module |
| `kpl test go` / `kpl test` | Run all module Go package tests, including the operator, and patched PubSub KPL/Score tests |
| `kpl test swarm` | Run the `cmd/kpl-master` and `internal/master` regressions using simulated Docker responses and Bash completion fixtures |
| `kpl test ui` | Run Node.js UI regression tests |
| `kpl test race` | Run module Go package tests with the race detector |
| `kpl test compat` | Explicitly run retained shell/Make compatibility regressions; requires those files, GNU Make, Bash and Linux utilities |

Race checks are separate from `check`:

```sh
kpl test race
```

The race command sets `GORACE=atexit_sleep_ms=0`. Agent tests launch the test executable repeatedly to simulate Docker commands; this removes the race runtime's exit delay for each child process while retaining race detection. Native Swarm tests do not contact a real Docker daemon. Compatibility tests are an optional audit of the retained entrypoints and are not a dependency of normal CLI commands.

Validate a scenario without running it:

```sh
kpl validate --scenario examples/smoke.yaml
```

Omitting `--scenario` uses `examples/smoke.yaml` within the selected runtime checkout. An explicitly supplied scenario path is relative to the caller's working directory, not `--repo`. Swarm commands and configuration-file paths are described in the [command entry points](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment#common-command-entry-points).

Existing Make target names remain compatible, including bare `make` and `make test`. The Make build now also produces operator `bin/kpl` and runtime `bin/kpl-runtime`, matching the new layout. Make is not used to execute the new CLI. `make test-swarm` audits the legacy shell implementation, while `kpl test swarm` audits the native Go implementation.

## Run development experiments on Swarm

Build and publish the updated image, then deploy it with the [Swarm workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment). A single Linux node can host a development Swarm: use `KPL_MIN_AGENTS=1` and `deploy --all`. Agents require an active Swarm node and an explicitly configured image and attachable Peer overlay. Run the distributed smoke scenario on at least two Agent nodes when checking cross-host placement and connectivity.

## Container and Browser Regression Checks

With an already available Linux Docker daemon, run the runtime Docker test target without installing Go on the host:

```sh
kpl test linux
# Direct equivalent from the runtime repository root:
docker build --target test -t kpl-v3:test .
```

The [`Dockerfile`](https://github.com/k-p2p-lab/kpl-v3/blob/master/Dockerfile) test stage runs all module Go and patched PubSub tests directly with `CGO_ENABLED=0`. It uses Bash for generated-completion regressions, and does not invoke Make or the legacy manager entrypoints. Operator tests are included in the module suite and can also be selected with `kpl test swarm`; optional old entrypoint and Agent bootstrap tests run through `kpl test compat`. The two-container network impairment test is opt-in and skips in an ordinary test build; this target does not establish actual Swarm placement, cross-host connectivity, or kernel shaping behavior.

Browser logic has Node.js regression tests, separate from the Docker test target. With Node.js installed, run:

```sh
kpl test ui
```

## Windows Workspace Rules

Use Windows for editing and static inspection. Do not run native Windows `go test`, `go test -c`, generated test executables, or commands such as `kpl test` and `make test` that invoke them. Do not launch commands that require an interactive firewall, security, or elevation dialog. Use the Linux Docker test target above or an existing non-interactive Linux host for executable validation. If neither is available, report static inspection separately from runtime validation.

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
