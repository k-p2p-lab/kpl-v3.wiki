# Development Guide

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home)

[Documentation index](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index) · [Source repository](https://github.com/k-p2p-lab/kpl-v3)

The canonical Go module path is `github.com/k-p2p-lab/kpl-v3`, and [`go.mod`](https://github.com/k-p2p-lab/kpl-v3/blob/master/go.mod) requires Go 1.25 or later. This guide covers the v3 development workflow; [project overview](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview) and [concepts](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts) describe the project goals and design.

## Build and Validate on Linux

Run the following commands from the repository root in Linux:

```sh
go build -o bin/kpl ./cmd/kpl
go test -buildvcs=false ./... -timeout 120s
go vet ./...
sh scripts/test-swarm-agent.sh
sh scripts/test-check-swarm.sh
sh scripts/test-swarm-config.sh
sh scripts/test-swarm.sh
bash scripts/test-swarm-completion.sh
go test github.com/libp2p/go-libp2p-pubsub -run '^Test(KPL|Score)' -timeout 120s
```

For concurrency checks, run:

```sh
GORACE=atexit_sleep_ms=0 go test -race -buildvcs=false ./... -count=1 -timeout 120s
```

The Agent tests launch the test executable repeatedly to simulate Docker commands. This setting removes the race runtime's exit delay for each child process; race detection remains enabled.

Validate a scenario without running it:

```sh
./bin/kpl validate --scenario examples/smoke.yaml
```

## Run development experiments on Swarm

Build and publish the updated image, then deploy it with the [Swarm workflow](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment). A single Linux node can host a development Swarm: use `KPL_MIN_AGENTS=1` and `deploy --all`. Agents require an active Swarm node and an explicitly configured image and attachable Peer overlay. Run the distributed smoke scenario on at least two Agent nodes when checking cross-host placement and connectivity.

## Container and Browser Regression Checks

With an already available Linux Docker daemon, run the Docker test target without installing Go on the host:

```sh
make test-linux
# Equivalent when make is unavailable:
docker build --target test -t kpl-v3:test .
```

The [`Dockerfile`](https://github.com/k-p2p-lab/kpl-v3/blob/master/Dockerfile) test target runs four Swarm shell regression scripts, the Go package tests, and the patched PubSub KPL/Score tests. The Bash completion check above runs separately; use Bash rather than `sh`. Its shell tests simulate Docker responses. The two-container network impairment test is opt-in and skips in an ordinary test build; this target does not establish actual Swarm placement, cross-host connectivity, or kernel shaping behavior.

The browser logic also has Node.js regression tests, which are separate from the Docker test target. With Node.js installed, run:

```sh
node --test internal/webui/*_test.cjs
```

## Windows Workspace Rules

Use Windows for editing and static inspection. Do not run native Windows `go test`, `go test -c`, generated test executables, or helpers such as `make test` that invoke them. Do not launch commands that require an interactive firewall, security, or elevation dialog. Use the Linux Docker test target above or an existing non-interactive Linux host for executable validation. If neither is available, report static inspection separately from runtime validation.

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
