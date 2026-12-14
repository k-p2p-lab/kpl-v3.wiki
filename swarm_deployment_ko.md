# Swarm 배포와 운영

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

하나 이상의 Linux 서버에서 활성 Swarm manager에서 `cmd/kpl-master`에서 빌드한 `kpl` 운영 CLI로 `stack.swarm.yaml`을 배포·관리합니다. Swarm은 **선택한 서버마다 Agent 하나**를 유지하고, Controller가 실험의 Peer를 Agent에 배분합니다. Peer는 해당 서버의 독립 Docker 컨테이너입니다. Swarm 서비스처럼 Peer를 다른 서버로 자동 재배치하지 않습니다.

네이티브 Go 운영 프로그램은 런타임 checkout의 [`stack.swarm.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/stack.swarm.yaml), Dockerfile, 예제와 모니터링 자산을 사용합니다. Make는 `bin/kpl` 빌드만 담당하며 이전 운영 셸 진입점은 제거했습니다. 실제 서비스·네트워크 대응은 [v3 아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko)를, 개념 아키텍처는 [공통 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko)를 참고하십시오.

스택은 Linux 노드마다 global `resource-monitor` 서비스를 함께 배포합니다. Agent 활성화와 독립적으로 Controller·Prometheus·Grafana·수집기 컨테이너 자원을 수집합니다. 웹 Controller에는 Docker 소켓을 마운트하지 않으며 수집기가 로컬 소켓을 읽고 monitoring 네트워크로 보고합니다. 이미지와 스택을 **함께** 갱신해야 서비스 라벨과 새 Grafana 설정까지 적용됩니다. 수집기 로그는 `kpl swarm logs resource-monitor --tail 100`으로 확인합니다. [관리 서비스 자원 측정](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#controller-및-관리-서비스)을 참고하십시오.

## 배포 전 준비

Linux 서버들이 이미 같은 Swarm에 가입되어 있고, rootful Docker와 userns-remap 미사용 구성을 갖춘 상태에서 시작합니다. manager에 `kpl-v3` 소스 저장소, Docker CLI와 `kpl` 운영 바이너리를 준비하십시오. 운영 프로그램은 [개발 가이드](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko#linux-빌드와-검증)에 따라 빌드합니다. 네이티브 CLI는 제한시간·파싱·파일시스템 검사를 Go로 처리합니다. 저장소 디렉터리에서 현재 Docker context가 가리키는 **active Swarm manager**를 대상으로 실행합니다. worker마다 저장소를 복사하거나 Agent를 수동으로 시작할 필요는 없습니다.

Swarm 가입은 이미지 registry 생성을 의미하지 않습니다. manager와 모든 대상 노드에서 접근할 수 있는 registry가 필요하며, 필요한 인증과 HTTPS 신뢰 설정은 미리 준비해야 합니다. helper는 registry를 설치하거나 Docker daemon의 전역 TLS/insecure-registry 설정을 변경하지 않습니다. 예를 들어 기존 registry가 있다면 아래 이미지 대신 `172.20.4.171:5000/kpl-v3:v3`를 사용할 수 있습니다. HTTP registry라면 관련 Docker daemon이 이를 사용하도록 사전에 설정되어 있어야 합니다.

서버 간 TCP 2377(manager), TCP/UDP 7946, UDP 4789 통신이 필요합니다. control 노드의 Prometheus가 선택된 모든 Agent 노드 주소의 TCP `KPL_AGENT_METRICS_PORT`(기본 `9091`)에도 접근할 수 있어야 합니다. 운영자가 Agent metrics 링크를 직접 열 경우 운영자 브라우저가 속한 신뢰 관리망에서도 이 포트를 허용하십시오. VXLAN과 metrics 접근은 신뢰하는 네트워크 안으로 제한하고 VPN·클라우드망에서는 underlay MTU와 VXLAN overhead를 확인하십시오. smoke 실험에는 네트워크 조건 적용을 위한 커널 지원도 필요합니다. [Docker overlay 요구사항](https://docs.docker.com/engine/network/drivers/overlay/)

분산 smoke 검증에는 Agent를 실행할 노드가 최소 두 대 필요합니다. manager 한 대와 worker 두 대이면 `--workers`로 manager를 실험에서 제외합니다. manager 한 대와 worker 한 대이면 대신 `--all`을 사용해 두 노드에 Agent를 배치하십시오. 이 경우 manager도 실험과 CPU·메모리를 공유합니다. 전체 과정에서 같은 사용자와 Docker context를 사용하십시오. Docker 접근에 sudo가 필요하다면 설정·registry 로그인·이미지 게시·배포에 일관되게 `sudo kpl ...`을 사용하십시오.

### Linux 호스트와 Peer 격리 요구사항

Agent는 활성 Swarm 노드와 명시적으로 설정한 Docker 이미지 및 Peer 네트워크를 요구합니다. Peer 네트워크는 Swarm scope의 attachable overlay여야 합니다. 각 Agent는 자기 노드의 `/var/run/docker.sock`으로 standalone Peer 컨테이너를 생성합니다. Rootless Docker와 userns-remap은 지원하는 배포 기준에 포함되지 않습니다.

Agent와 `network-manager`는 `0:0`으로 실행하며 Docker socket에 접근합니다. `resource-monitor`도 로컬 socket을 읽습니다. Socket 접근은 해당 노드에 대한 넓은 제어 권한이며 network manager는 Swarm manager에서 실행합니다. Controller에는 socket을 제공하지 않습니다. Peer도 비공개 설정을 읽기 위해 `0:0`으로 실행하지만 Docker socket, 호스트 디렉터리 mount와 published host port를 받지 않습니다. 모든 기본 capability를 제거하고 `no-new-privileges`를 활성화하며 네트워크 조건이 있는 Peer에만 `NET_ADMIN`을 추가합니다. Peer나 상시 실행 Agent에 privileged 모드를 부여하거나 socket을 누구나 쓸 수 있도록 바꾸지 마십시오. 아래 선택적 호스트 재부팅은 별도의 임시 privileged helper를 사용합니다. SELinux 또는 AppArmor 호스트에서는 전역 enforcement를 끄거나 시스템 디렉터리를 relabel하지 말고 호스트 정책에 따라 Agent socket 접근을 허용하십시오.

네트워크 조건에는 Linux `sch_prio`, `sch_netem`, `cls_u32`와 TBF를 사용할 때의 `sch_tbf`가 필요합니다. 커널에 내장될 수도 있으므로 `lsmod`만으로 지원 여부를 판단할 수 없습니다. Peer는 호스트 커널에 모듈을 적재할 수 없으므로 선택한 모든 노드의 커널을 준비하십시오. `tc` 명령이 실패하면 Peer 시작도 명시적인 오류로 실패합니다.

Peer는 overlay IPv4 주소의 TCP 20000으로 통신하며 Peer 제어 HTTP는 TCP 18000을 사용합니다. 기본 `scope: p2p`는 Peer network namespace의 송신 TCP 20000 트래픽을 제어하고 `scope: all`은 제어·telemetry 트래픽에도 영향을 줍니다. IPv6 전용 Peer 실험은 지원 기준 밖입니다. 허용하는 최대 jitter는 `2.147483647s`이며 시나리오 seed가 커널 패킷 조건과 스케줄링까지 결정적으로 만들지는 않습니다. 지연을 비교할 때는 모든 호스트의 시계를 chrony/NTP로 동기화하십시오.

### 선택적 Linux 호스트 재부팅

호스트 재부팅은 기본적으로 꺼져 있습니다. 지원하는 Agent 호스트에서 사용하려면 같은 저장 설정으로 갱신된 Controller·Agent 이미지를 다시 빌드하고 배포하십시오.

```sh
kpl config set KPL_AGENT_HOST_REBOOT_ENABLED=true
kpl image publish
kpl swarm restart
```

설정은 리터럴 `true`와 `false`를 받습니다. Stack은 이 값과 고정된 `KPL_CONTROL_NODE_ID`를 각 Agent에 전달하며 `kpl run agent`도 `--host-reboot-enabled`, `--control-node-id`를 제공합니다. 옵션을 켜면 Agent가 Controller 호스트의 재부팅을 거부할 수 있도록 정확한 control 노드 ID가 필요합니다. 일반 Peer 실행에는 호스트 재부팅 지원이 필요하지 않습니다.

초기 지원 범위는 rootful Docker·userns-remap 미사용·systemd를 갖춘 Linux worker입니다. 모든 manager와 지정한 control 노드는 제외합니다. Agent는 실제 Docker Swarm 노드 ID와 호스트 boot ID를 확인합니다. 현재 Agent의 불변 로컬 이미지로 고정된 helper를 실행하고 `nsenter`로 호스트 namespace에 들어가 정상 systemd 재부팅을 요청합니다. 브라우저에서 명령·이미지·호스트 경로를 받지 않으며 강제 재부팅 fallback은 없습니다. 갱신된 런타임 이미지에는 helper 도구가 포함되므로 이전 stack의 환경값만 켜서는 사용할 수 없습니다.

**Agent Status**의 호스트 체크박스를 선택하고 **Reboot selected…**에서 **Queue reboot**를 확인합니다. Controller는 선행 실험·분석 뒤의 공통 실행 큐에 작업을 넣습니다. 요청 전에는 유지된 Peer 정리를 완료하고 대상 Agent를 새 배치에서 제외합니다. Agent도 로컬 생성 admission을 닫고 Peer 제거 또는 대기 telemetry를 확인할 수 없으면 재부팅을 거부합니다. 같은 Docker daemon에서 다른 Agent나 stack이 소유한 Peer가 있으면 작업이 거부될 수 있습니다. Agent 비활성화만으로 해당 Peer가 종료되지는 않습니다.

**Reboot requested**는 호스트가 요청을 접수했다는 뜻이며 재부팅 완료를 뜻하지 않습니다. 완료를 확인하려면 boot ID 변경과 준비된 Agent를 증명하는 새로운 nonce 기반 호스트 서명이 필요하며 일반 heartbeat 주장만으로 판단하지 않습니다. 연결이 끊기면 결과가 **Unknown**일 수 있으므로 새 작업을 자동 전송하지 마십시오. 작업 ID와 예상 boot ID는 다시 연결된 호스트를 재시도로 또 재부팅하지 않도록 보호합니다. 새 재부팅 작업은 새 boot와 준비된 Agent를 새로운 서명으로 확인하면 전송 전에 저장한 호스트 참여 상태를 자동 복원합니다. 기존 Agent별 비활성 설정과 원래 호스트 단위로 제외한 상태는 유지합니다. 제한시간이 지나거나 Controller가 재시작되어도 재부팅을 다시 전송하지 않고 복귀 검증과 복원을 계속합니다. 오프라인·미준비 복귀이거나 원래 비활성 Agent의 교체 ID를 정확히 대응할 수 없으면 이유를 표시하고 제외 상태를 유지합니다. 이전에 저장한 제외 항목은 자동 복원에 필요한 이전 상태 증거가 없으므로 호스트를 확인한 뒤 **Settings (⚙️) → Enable Agent**로 명시적으로 해제하십시오. 큐 작업 취소는 아직 전송하지 않은 요청과 Controller의 대기만 중단하며 호스트가 이미 접수한 재부팅을 취소하지는 않습니다. 요청 식별자와 상태 계약은 [호스트 재부팅 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#agent-호스트-재부팅)를 참고하십시오.

### 단일 노드 Swarm

Linux 노드 하나에서도 같은 stack과 attachable overlay로 개발 또는 작은 실험을 수행할 수 있습니다. 활성 Swarm manager를 준비하고 아래 `init` 명령의 `KPL_MIN_AGENTS=1`을 설정한 뒤 `deploy --all`을 사용하십시오. Controller, 모니터링 서비스, Agent와 Peer가 해당 호스트 자원을 공유합니다. Registry, 커널, 인증과 정리 요구사항은 동일합니다. Smoke 시나리오를 실행할 수 있지만 호스트 간 분산과 연결을 검증하려면 Agent 노드가 최소 두 개 필요합니다.

## 공통 명령 진입점

운영 바이너리의 형식은 `kpl [--repo DIR] [--env-file PATH] GROUP COMMAND`입니다. 전체 그룹은 `kpl help`, 그룹별 도움말은 `kpl help GROUP` 또는 `kpl GROUP --help`로 확인하십시오. 도움말은 자격 증명을 읽거나 Docker에 접속하지 않습니다. 같은 `kpl-v3` checkout에서 운영 프로그램을 빌드하는 방법은 [개발 가이드](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko#linux-빌드와-검증)를 참고하십시오.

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

그룹 명령 트리만 지원합니다. 이전 최상위 개발 명령, 평면 Swarm 설정·이미지·노드 명령, 직접 컨테이너 역할 진입점과 Make 형식 CLI 별칭은 제거했으므로 스크립트를 아래 형식으로 갱신하십시오.

```sh
kpl swarm status
kpl --repo /path/to/kpl-v3 --env-file /path/to/lab.env swarm logs auth --tail 200 --context control-node
kpl image publish --platforms linux/amd64,linux/arm64
kpl swarm restart --workers
# stack 제거 후 로컬 소스를 게시하고 새 registry 이미지로 배포합니다.
kpl swarm restart --republish --workers
```

`--repo`는 런타임 소스 checkout과 배포 자산을 선택합니다. 기본 설정 파일은 해당 checkout의 `.env.swarm`입니다. 명시한 `--env-file`과 시나리오 경로는 `--repo`가 다른 곳을 가리켜도 호출 당시 작업 디렉터리를 기준으로 해석합니다. 전역 옵션은 `--` 구분자 앞에서 명령 전후에 지정할 수 있습니다. `logs --context`는 Controller access/auth 파일을 읽을 Docker daemon만 선택하며 서비스 탐색은 호출자의 manager context에서 수행합니다.

`--env-file`을 명시하면 `config init`, `set`, `show`, `credentials`, `version`은 소스 checkout 없이 동작합니다. 파일을 명시한 `scenario show FILE`과 `scenario validate FILE`도 저장소 자산 없이 실행합니다. `--repo` 또는 `KPL_REPO`를 명시하면 해당 경로는 계속 검증합니다. 빌드·게시·배포에는 checkout과 배포 자산이 필요합니다.

`-`로 시작하는 인자를 리터럴로 전달하려면 전체 명령 경로 뒤에 `--`를 두십시오. 예를 들어 `--help`라는 파일은 `kpl scenario validate -- --help`로 검증합니다. `swarm -- node remove`처럼 명령 경로 중간에 구분자를 넣으면 Docker 조회 전에 거부합니다. 전역 접두 위치의 구분자는 전역 옵션 추출만 중단하며, 뒤따르는 명령은 자체 옵션을 계속 해석합니다.

Go CLI가 설정 파싱·이미지 게시·배포 검사·서비스 수명 관리를 처리합니다. Dockerfile, stack YAML과 monitoring 파일은 배포 자산입니다. 이미지의 모든 KPL 역할은 같은 실행 파일을 사용하며 `kpl run swarm-agent`가 task 주소와 고정 이미지 ID를 확인한 뒤 같은 프로세스에서 Agent를 시작합니다.

배포 이미지는 `kpl run ROLE`을 구현하고 `io.kpl.cli.layout=grouped-v1` label을 가져야 합니다. deploy와 기본 restart는 pull 후 서비스 종료나 배치 변경 전에 이 label을 검사합니다. 명시적인 `restart --republish` 경로는 새 이미지 게시·검증 전에 stack을 제거합니다. 기본 명령에서 이전 표식이거나 없으면 기존 서비스를 유지하며 거부하고, 제거한 역할 진입점으로 우회하지 않습니다. 전환하려면 `make`로 현재 운영 프로그램을 빌드하고 `kpl image publish`로 현재 소스의 이미지를 게시한 뒤 배포·재시작하십시오. 개편 이전에 게시한 digest는 해시가 유효해도 새 stack과 호환되지 않습니다.

`make`와 `make build`는 `bin/kpl`을 준비하는 역할만 합니다. 모든 개발·운영 명령은 `kpl`로 실행하며 이전 관리 셸 진입점은 제거했습니다.

| 기존 Make 입력 | 네이티브 CLI 형식 |
| --- | --- |
| `ENV_FILE=PATH` | `kpl --env-file PATH swarm ...` |
| `SETTINGS='KEY=VALUE ...'` | `kpl config init KEY=VALUE...` 또는 `kpl config set KEY=VALUE...` |
| `NODES='worker-a worker-b'` / `NODES=--workers` | deploy/restart/node add/node remove 뒤에 명시적 노드 인자 또는 선택 옵션 하나 |
| `PLATFORMS=linux/amd64,linux/arm64` | `kpl image publish --platforms linux/amd64,linux/arm64` |
| `COMPONENT=auth TAIL=200 CONTEXT=control-node` | `kpl swarm logs auth --tail 200 --context control-node` |
| `SCENARIO=FILE` | `kpl scenario show FILE` 또는 `kpl scenario validate --scenario FILE` |

인자 없는 deploy/restart는 기존 Agent label을 재사용하며 최초 배치에는 `--workers` 또는 `--all`이 필요합니다. 배포는 선택한 노드와 기존 Linux·Ready·Active 배치의 합계가 `KPL_MIN_AGENTS`를 충족하는지 이미지 pull과 network·label 변경 전에 검사합니다. `restart --republish`는 제거 전에 소스 context·배포 설정·노드 선택을 검증하고 재배포할 실제 Agent 노드를 저장합니다. pull 후에도 서비스 소유권을 다시 확인한 뒤 배포를 변경합니다. 이전 Make 동작은 `kpl swarm check`, `kpl swarm network reset`로 실행합니다. 설정은 리터럴 `KEY=VALUE` 인자이며 공백이 있는 값은 따옴표로 감싸십시오.

운영 실행 파일의 정보는 `kpl version [--json]`, 실행 파일과 유효 `KPL_IMAGE`는 `kpl config version [--json]`으로 확인하십시오. 두 명령은 Docker에 접속하지 않습니다. JSON은 `cli: {version, revision, modified, goVersion, binaryHash, buildTime?}`를 반환하며, 설정 조회에는 선택적 `configuredImage`·`imageDigest`도 포함합니다. 배포 시 확정한 digest를 설정에 다시 쓰지 않으므로 태그 설정의 `imageDigest`는 배포 후에도 생략합니다. `kpl config show`는 비밀 값을 가린 설정 출력에 빌드 정보 주석을 추가합니다. 이는 운영 실행 파일과 현재 설정을 설명하며 이미 실행 중인 서비스와 일치한다고 보장하지 않습니다.

`kpl image inspect [REF]`는 이미지를 pull하거나 변경하지 않고 선택한 Docker daemon의 로컬 Image ID와 기록된 registry digest를 조회합니다. `REF`를 생략하면 설정된 `KPL_IMAGE`를 사용합니다. 명시한 `REF`만 있고 설정 이미지가 없으면 설정값을 `unknown`으로 표시합니다. Image ID는 로컬 콘텐츠 식별자이므로 클러스터 배포용 registry manifest/index digest를 대신할 수 없습니다. 대시보드의 **Version**은 실행 중 Controller의 별도 [버전 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#런타임-버전) 정보를 표시합니다.

## Bash 자동완성

다음 명령으로 독립 바이너리의 자동완성을 현재 Bash에 적용하십시오.

```bash
source <(kpl completion bash)
```

생성한 자동완성은 기존 활성화 스크립트를 source하거나 배포 자격 증명을 읽지 않습니다. 명령·옵션·설정 이름·파일 경로·노드 ID와 호스트명·Docker context를 완성합니다. 노드·context 후보는 호출자의 Docker context에서 1초 제한시간의 읽기 전용 조회로 얻습니다. 5초 캐시는 입력·현재 디렉터리·Docker 연결 설정을 구분하며 조회가 실패해도 정적 완성은 동작합니다. 저장된 자격 증명 값은 제안하지 않습니다. 아래 `<Tab>`은 Tab 키 입력을 뜻합니다.

```text
kpl sw<Tab>
kpl swarm logs auth --<Tab>
kpl swarm logs auth --context <Tab>
kpl swarm deploy --<Tab>
kpl swarm node add worker-<Tab>
kpl config set KPL_IMAGE_<Tab>
kpl --env-file .env.<Tab>
```

새 터미널에도 적용하려면 운영 바이너리가 `PATH`에서 보이도록 한 뒤 같은 명령을 `~/.bashrc`에 추가하십시오. 현재 셸에서는 `complete -r kpl`로 해제합니다. 별도의 `bash-completion` 패키지나 자동 권한 상승은 필요하지 않습니다.

이전에 로드한 단축 명령은 `complete -r swarm`, `unset -f swarm`으로 해제하고 새 세션에서는 `kpl` 자동완성을 사용하십시오.

## 첫 배포부터 실험과 다운로드까지

### 1. 설정과 이미지 게시

```sh
kpl swarm node list
kpl config init KPL_IMAGE=registry.example.com/kpl-v3:latest KPL_AGENT_CAPACITY=20 KPL_MIN_AGENTS=2
kpl config show
# registry가 인증을 요구할 때만 실행합니다.
kpl image login
kpl image publish
```

이미지 참조를 실제 registry와 repository로 바꾸십시오. `config init`은 전달한 설정을 검증하고 현재 manager를 기본 control 노드로 선택하며, 기존 파일을 덮어쓰지 않고 비공개 `.env.swarm`을 만듭니다. 대시보드와 Grafana 자격 증명을 각각 생성합니다. 이미 설정이 있으면 `kpl config set KEY=VALUE...`로 변경합니다. `config show`는 비밀 값을 가린 유효 설정을 표시합니다.

초기화에서 `KPL_IMAGE`를 생략하면 시작 참조는 `registry.example.com/kpl-v3:latest`이며 사용 전에 예제 repository를 실제 registry로 바꾸십시오. 기존에 `:v3` 같은 태그를 명시했다면 선택한 채널을 유지합니다. `--image`를 생략한 deploy와 restart는 항상 설정된 태그의 현재 버전을 pull하며 채널을 임의로 바꾸거나 오래된 로컬 태그를 신뢰하지 않습니다.

`login`은 `KPL_IMAGE`에서 registry를 추론해 helper와 같은 계정으로 대화형 로그인을 실행합니다. `publish`는 `kpl-v3` 소스 저장소를 빌드하고 설정한 이미지 태그로 push합니다. 해당 이미지가 이미 게시되어 있다면 `publish`는 생략합니다. 기본 빌드는 native 플랫폼을 대상으로 하며, 아키텍처가 혼합되어 있다면 해당 빌드가 가능한 기존 Buildx builder에서 manager를 포함한 모든 대상 아키텍처를 게시하십시오.

```sh
kpl image publish --platforms linux/amd64,linux/arm64
```

helper는 builder나 CPU 에뮬레이션을 설치하지 않습니다. native 실행에는 노드의 아키텍처에 맞는 이미지가 필요합니다. [Docker multi-platform 빌드](https://docs.docker.com/build/building/multi-platform/)

### 2. 배포와 화면 접속

```sh
# manager 한 대와 worker 한 대인 클러스터에서는 대신 --all을 사용합니다.
kpl swarm deploy --workers
kpl swarm check
kpl swarm status
kpl swarm access
kpl config credentials
```

`deploy`는 이미지를 확정하고 선택한 노드에 label을 추가하며, 필요하면 attachable Peer overlay를 생성한 뒤 배포 검사와 stack 배포를 접수합니다. 모든 서비스와 Agent가 준비되기 전에 반환합니다. `check`는 불러온 설정으로 구성·네트워크·배치 사전 검사를 다시 수행하며, 실제 서버 간 통신이나 모든 worker의 커널 규칙 설치를 검증하지 않습니다. `status`는 Docker 서비스·task·노드 상태이며 Controller 등록 상태는 아닙니다.

`access`가 출력한 Controller URL을 여십시오. Controller, Prometheus, Grafana 포트는 명령을 실행하는 manager와 다를 수 있는 지정된 **control 노드**에 게시됩니다. 같은 명령은 선택된 각 Agent 노드의 host-mode metrics URL도 표시합니다. 브라우저에서 Agent 링크를 열려면 운영자 기기의 신뢰 관리망에서 각 Agent 노드로 직접 접근할 수 있어야 합니다. control 노드에 접근할 수 있는 기기에서 대시보드의 **Online Agents가 2 이상**이 될 때까지 기다리십시오. **Agent status**에서는 `online` 행만 확인합니다. **Peers**는 점유량 / 용량이며, 용량에서 점유량을 뺀 여유 슬롯의 합계가 **6 이상**이어야 합니다. **Available slots**에는 online이면서 활성화된 Agent만 포함하므로 표에서 대상 호스트와 개별 여유 슬롯도 확인하십시오. Swarm task가 실행 중이라는 사실만으로 등록까지 확인되지는 않습니다. 시작에 문제가 있으면 `kpl swarm logs agent` 또는 `kpl swarm logs controller`를 확인하십시오.

`credentials`는 대시보드의 `KPL_USER`·`KPL_PASSWORD`와 별도 Grafana 계정을 평문으로 표시합니다. Controller에서는 **Log in**으로 로그인하십시오. Grafana의 기존 사용자명은 유지하며 시작할 때 원래 관리자 비밀번호를 설정값으로 동기화합니다.

### 3. 분산 smoke 실험 실행

```sh
# examples/swarm-smoke.yaml을 출력합니다. FILE을 지정하면 해당 시나리오를 출력합니다.
kpl scenario show
```

대시보드에서 **Run experiment**를 누르고 **YAML scenario** 전체를 출력된 YAML로 교체한 다음 **Run**을 누르십시오. 웹 폼의 기본 시나리오는 다른 smoke 실험이며 Swarm 예제를 자동으로 불러오지 않습니다.

예제는 boot Peer 한 개와 worker 다섯 개를 만듭니다. worker에는 25ms 지연, 2ms jitter, 0.5% loss를 적용합니다. readiness 확인과 20초 대기 후 `payloadSize: 4096`으로 메시지 50개를 발행하고, 수집을 위해 1분 기다린 뒤 `stop-all`을 실행합니다. 용량이 같고 다른 부하가 없는 Agent들에서는 balanced 배치가 Peer를 분산합니다. 서로 다른 Agent에 Peer가 나타나고 publish/deliver 이벤트가 기록되는지 확인하십시오. readiness는 프로세스 초기화 완료 기준이며 GossipSub mesh 수렴을 보장하지 않습니다. 전달 수는 실제 조건에 따라 달라집니다.

분석하려면 Grafana URL에서 로그인하고 **KP2PLab Experiment Analysis**의 **Run**에 해당 실험을 선택하십시오. **Agent**와 **Topic**으로 서버와 트래픽을 비교합니다. 대시보드 메시지 요약은 최근 이벤트 버퍼와 독립적으로 선택 실행 전체를 누적합니다. 실시간 counter는 Controller 재시작 시 초기화되지만 저장 분석과 ZIP 지표는 기록 파일에서 다시 계산합니다. Grafana는 각 패널의 필터·집계 규칙을 적용합니다. [모니터링 가이드](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko)를 참고하십시오.

### 4. 결과 다운로드 후 철거

실험이 끝나고 해당 Peer들이 종료되었는지 확인하십시오. 다른 실험이 없다면 Agent 점유량은 0으로 돌아와야 합니다. 실행 중인 실험을 취소하려면 해당 실험의 **Stop**을 누르고 정리가 완료될 때까지 기다립니다.

실험 항목이나 **Saved results**에서 **Download results**를 선택합니다. ZIP에는 `scenario.yaml`, `experiment.json`, `events.jsonl`, 선택적 `observations.jsonl`, `metrics.json`, `export.json`이 들어갑니다. 수집된 관측 요약·표본 그래프·대역폭 카운터도 포함합니다. 최근 300개 버퍼와 별개로 전체 저장 로그와 같은 경계에서 재계산한 지표를 포함하며 Prometheus/Grafana DB는 포함하지 않습니다. 실행 중 **Download snapshot**은 다운로드 경계까지의 기록입니다. **Delete**는 확인 후 비활성 결과를 삭제합니다. [다운로드 구성과 한계](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#실험-결과-다운로드)

철거하면 웹 화면도 내려가므로 먼저 다운로드한 뒤 실행하십시오.

```sh
kpl swarm remove
```

철거는 실패 task, task 이력 부재, offline worker가 있어도 stack 서비스를 직접 삭제합니다. 서비스 삭제는 clean exit를 조건으로 하지 않으며 최종 로그나 standalone Peer 정리 완료를 확인하지 않습니다. Gateway 제거에는 아래의 별도 종료 검사를 적용합니다. 실험·Prometheus·Grafana volume과 외부 Peer network는 남습니다. 보존된 volume에 다시 배포할 때는 같은 설정을 재사용하십시오. 이후 **Saved results**에서 기존 기록을 다시 볼 수 있습니다. 이전에 실행 중이던 기록은 `interrupted`로 표시하며 자동 재개하지 않습니다. 이 상태는 Peer 정리 완료를 뜻하지 않습니다.

worker가 계속 들어오고 수명에 따라 나가는 더 긴 실험은 [churn 중 무작위 반복 발행](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example_ko)을 참고하십시오. 안정적인 bootstrap 두 개와 반복적인 발행 대상 선택, 마지막 수집·정리 단계를 사용합니다.

배포 helper는 control 노드 주소와 게시 포트로 Controller metrics 및 Prometheus 자체 링크의 브라우저용 주소를 자동 생성합니다. 별도의 `.env.swarm` 설정은 필요하지 않습니다. Prometheus에서 해당 노드의 `KPL_HTTP_PORT`에 접근할 수 있어야 합니다. 자세한 내용은 [모니터링](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko)을 참고하십시오.

## 설정과 네트워크

일반적인 설정 변경은 helper를 사용합니다.

```sh
kpl config set KPL_AGENT_CAPACITY=20 KPL_MIN_AGENTS=2 KPL_AGENT_METRICS_PORT=9091
# 선택 사항: Peer overlay를 생성하기 전에 사용하지 않는 subnet을 지정합니다.
kpl config set KPL_PEER_SUBNET=10.11.0.0/24
kpl config show
```

`config set`은 변경 사항을 검증하고 설정 파일을 원자적으로 교체하며, 명시적으로 변경하지 않은 기존 자격 증명은 보존합니다. 기존 파일 설정에 요청한 변경만 저장하고 무관한 환경변수의 덮어쓰기 값은 저장하지 않습니다. 변경한 설정은 다음 `deploy`에서 서비스에 적용되며 실행 중인 Peer를 재설정하지 않습니다. 파일 권한은 `0600`입니다. `config init`은 자격 증명을 명시적으로 지정하지 않으면 각각 32바이트 난수의 64자리 hex로 생성합니다. `config show`는 비밀 값을 가리고 `config credentials`만 의도적으로 표시합니다.

기본 stack 이름은 `kpl`, helper의 기본 Peer network는 `kpl-peers`입니다. `KPL_PEER_SUBNET`은 선택 사항이며 생략하면 overlay 생성 시 Docker가 subnet을 할당합니다. 지정한다면 서버·LAN·VPN·다른 Docker 네트워크와 겹치지 않아야 합니다. 기존 네트워크의 subnet이 다르면 배포가 실패하며, 설정을 바꾼다고 기존 네트워크 크기가 바뀌지는 않습니다. `/16` 같은 더 큰 subnet도 입력할 수 있지만 대규모 실험 지원을 보장하지는 않습니다. 아래 용량 한계를 참고하고 별도 배포에는 서로 다른 stack·Peer network 이름을 사용하십시오.

`KPL_CONTROL_NODE_ID`는 **데이터 volume을 보관하는 Linux·Ready·Active Swarm manager의 정확한 Node ID**로 고정하여 Controller·network-manager·Prometheus·Grafana가 빈 로컬 volume을 가진 다른 서버로 이동하지 않게 하십시오. `kpl swarm node list`로 선택할 노드를 조회합니다. helper의 기본 최소 Agent 수는 1이며 위 절차에서는 `KPL_MIN_AGENTS=2`를 명시했습니다. 사전 검사의 최소 수 조건은 UI에서 실제 등록과 여유 슬롯을 확인하는 절차를 대체하지 않습니다.

helper는 `.env.swarm`의 허용된 `KEY=VALUE` 항목을 **문자 그대로** 읽으며 파일을 source하거나 셸 표현식을 실행하지 않습니다. 바깥쪽 한 쌍의 따옴표는 제거하지만 변수·명령 치환·escape를 확장하지 않습니다. export된 환경변수가 파일보다 우선하므로 파일 변경이 적용되지 않은 것 같으면 `config show`를 확인하십시오. `sudo`는 환경변수를 제거할 수 있으므로 같은 계정을 사용하고 일상 설정은 helper 파일에 보관합니다. 다른 파일은 `kpl --env-file /path/to/lab.env config show`로 선택합니다.

`publish`에서 사용자 지정 설정 파일을 사용하려면 저장소 밖이나 [`.dockerignore`](https://github.com/k-p2p-lab/kpl-v3/blob/master/.dockerignore)가 제외하는 루트의 `.env.*` 경로에 두십시오. helper는 빌드 전에 지정 경로와 symlink의 최종 대상을 검사하고, 제외 여부를 확인할 수 없는 저장소 내부 경로와 `Dockerfile.dockerignore` override를 거부합니다. 이를 통해 helper의 자격 증명 파일이 이미지 build context에 전달되지 않도록 합니다.

Agent는 배치된 노드의 로컬 Docker socket만 사용하며 manager API 접근이 필요 없습니다. `{{.Service.Name}}-{{.Node.ID}}`로 ID를 만들고 자신의 task가 연결된 control overlay IPv4를 `advertise-url`과 `self-url`로 사용합니다. 해당 daemon의 Swarm `NodeAddr`를 읽어 host-mode 포트를 통한 별도 metrics URL도 알립니다. control API는 overlay 내부 TCP 8090에 유지되고 게시되지 않으며 Peer control 및 libp2p 포트도 게시하지 않습니다. 서비스 VIP나 공통 DNSRR 주소는 개별 Agent를 안정적으로 식별할 수 없습니다. Agent는 시작 시 실제 로컬 image ID를 확인하여 Peer 생성에 사용하므로 같은 노드의 Agent·Peer 바이너리가 일치합니다. [Swarm global 서비스와 템플릿](https://docs.docker.com/engine/swarm/services/)

<a id="automatic-network-initialization"></a>

### 자동 네트워크 초기화

제공되는 stack은 반복 회차와 실패 재시도를 포함하여 **매 Run** 전에 새 Peer overlay를 준비합니다. Controller와 Agent는 stack의 attachable `${KPL_STACK_NAME}_control` overlay를 사용하며 Peer는 `KPL_PEER_NETWORK`에만 연결합니다. `network-manager` 서비스는 고정 control manager에서 subnet/gateway를 보존하며 Peer network ID를 교체합니다. 같은 노드의 standalone `network-gateway`는 두 overlay에 연결되어 Peer HTTP 제어·telemetry·bootstrap·시각 요청을 전달합니다. Libp2p 메시지는 Peer 사이에서 직접 전달하며 Manager와 gateway 모두 호스트 포트를 공개하지 않습니다.

초기화는 비활성 Agent를 포함한 등록 Agent 모두의 Peer 정리 확인과 새 입장 차단을 기다립니다. 확인 응답이 없거나 초기화가 실패하면 phase를 시작하지 않습니다. 모든 Agent 활성화 후 실험 시계를 시작합니다. 식별자·복구·시간 제한은 [API 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#실험-네트워크-준비)을 참고하십시오. 모든 Swarm 노드가 Ready여야 하며 Peer overlay에는 helper 소유권 label과 기본 IPv4 설정이 필요합니다. 사용자 지정 또는 서비스가 연결된 Peer network는 거절합니다.

Manager는 `docker network ls --quiet --no-trunc`의 전체 network ID를 `docker network inspect`와 비교한 뒤 네트워크를 수락합니다. Docker는 `--quiet`만 지정해도 목록 ID를 축약하므로 [Docker network 목록 문서](https://docs.docker.com/reference/cli/docker/network/ls/)를 참고하십시오. 거절 시 식별자·overlay 설정·IPAM 설정을 구분하고 관측한 값을 함께 표시합니다. 식별자 불일치는 `attachable`이나 IPv4가 꺼졌다는 의미가 아닙니다. 소유권·사용자 지정 설정·사용 중 네트워크 검사는 계속 적용합니다.

자동 초기화 시 `network inspect`에는 실험 gateway와 함께 Docker 내부 `lb-<network-name>` sandbox가 표시될 수 있습니다. Manager는 해당 Peer overlay에 맞는 키와 `<network-name>-endpoint` 이름, Docker 형식의 endpoint ID가 모두 일치하는 경우에만 내부 항목으로 구분합니다. 이를 일반 컨테이너로 조회하거나 삭제하지 않고 Docker가 수명주기를 관리하게 합니다. 나머지 endpoint는 계속 gateway 소유권 검사를 거칩니다. 다른 컨테이너가 남아 있거나 조회할 수 없으면 초기화를 거부하며 endpoint 키·이름을 표시하고 조회 오류가 있으면 함께 보존합니다. 서비스 참조와 원격 attachment에 대한 거부도 유지합니다. [Docker LB sandbox 명명 구현](https://github.com/moby/moby/blob/v28.5.1/libnetwork/network.go#L1981)을 참고하십시오.

자동 교체는 Docker의 삭제 반영 지연을 고려해 이전 Peer network 이름이 사라질 때까지 기다린 뒤 새 네트워크를 만듭니다. 설정한 이름에 대한 일시적인 `network with name ... already exists` 거절은 제한 시간 안에서 상태를 확인하고 재시도합니다. 생성에 성공하면 확인 응답으로 받은 새 전체 ID만 보일 때까지 기다리며, 이미 알고 있는 이전 ID가 잠시 다시 보이는 현상은 수렴을 기다립니다. 다른 교체 네트워크는 보존하고 충돌로 보고하며, 초기화를 계속하려고 삭제하지 않습니다. 시간 제한과 생성 응답이 불확실한 경우의 복구는 [네트워크 준비 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#실험-네트워크-준비)를 참고하십시오.

Gateway는 stack 배포 시점이 아니라 **Preparing network**에서 필요할 때 생성합니다. **Waiting for previous Peer cleanup**은 그보다 앞 단계입니다. 이때 gateway가 없거나 대기 중인 Manager·proxy의 CPU가 0%라는 사실만으로 시작 실패를 판단할 수 없습니다. 두 네트워크 역할은 실제 HTTP 포트 바인딩 후에만 `network service listening`을 기록합니다. Controller 준비 로그는 Agent fence·Manager 준비·Agent 활성화를 구분합니다. Manager 단계 로그는 overlay 조회·제거·생성, gateway 생성, 설정 복사, 네트워크 연결, 컨테이너 시작, 연결 검증과 listener health를 구분합니다. 완료된 시도는 자격 증명이나 설정 본문 없이 마지막 단계·결과·소요 시간을 기록합니다. 준비 실패 시 마지막 시작 단계와 컨테이너 `State`를 함께 확인하십시오. 이전 이미지의 빈 로그만으로는 대기와 시작 중단을 구분할 수 없습니다.

Gateway의 `/health`는 자신의 HTTP listener만 확인하며 Controller·Agent 연결이나 호스트 간 Peer 통신을 보증하지 않습니다. 공개 `/controller/api/v1/health` 경로는 Controller upstream까지 확인합니다. 현재 standalone gateway에는 Docker 재시작 정책이 없고 Manager 시작 시 자동 복구도 하지 않습니다. 확인 응답을 받은 준비를 재요청하면 먼저 gateway 컨테이너와 연결을 검증하며, 없거나 중지됐거나 신원이 바뀐 리소스는 health 조회 전에 거절합니다. 실제 실행이 확인된 gateway의 listener가 응답하지 않을 때는 제한된 health 검사를 기다린 뒤 실패하며 재시작하지 않습니다. 새 Run 시도는 새 epoch를 사용하고 정리를 확인한 뒤에만 gateway를 교체합니다. Peer overlay 수동 삭제는 기존 네트워크 검증·삭제 경로를 건너뛰므로, 이후 성공했다는 사실만으로 어느 검증이나 Docker 작업에서 실패했는지 특정할 수 없습니다.

**유휴 상태에서 업그레이드:** 실행·예약 실험을 완료하거나 취소하고 Peer 정리를 확인한 다음 이미지를 재빌드·게시하고 갱신한 stack을 배포합니다. Controller/Agent 네트워크 연결과 새 Manager 서비스를 함께 갱신해야 합니다. Control 노드는 manager여야 하며 보존된 데이터 volume을 이전하지 않고 ID를 바꾸지 마십시오. 소스·설정 파일만 수정해도 현재 배포가 바뀌지는 않습니다. **Preparing network** 실패 시 `kpl swarm logs network-manager`를 확인하십시오. 작은 호스트 간 실험과 대규모 반복 실행은 별도 운영 검증이 필요합니다.

`network-manager-data`는 control 노드의 `/var/lib/kpl/network`에 할당 설정과 준비 식별자를 저장합니다. 재시작과 stack 제거 후에도 보존합니다. Gateway는 다음 정리 확인 또는 검증된 stack 제거까지 유지되어 남은 Peer의 통신을 지원하며 제어 서비스 자원 모니터링에 포함됩니다. 아래의 `network reset`는 유휴 유지보수용으로 계속 사용할 수 있고 Manager의 실행 표식도 허용합니다.

### Agent 시작과 재연결

Swarm 진입 스크립트는 task 주소, 노드 주소, 이미지 조회를 2초 간격으로 최대 5회 시도합니다. 각 Docker 조회에는 5초 제한과 이후 1초의 강제 종료 유예를 적용합니다. 아직 비어 있는 메타데이터는 재시도하고, 잘못된 주소나 포트 설정은 명시적으로 실패합니다. 이후 Agent가 runtime을 검사하고 자신의 Agent·network 소유 범위에 남은 Peer를 최대 4개씩 병렬 정리합니다. 정리에 성공해야 Controller에 등록합니다.

선택한 노드가 **Agent status**에 없다면 `kpl swarm logs agent`를 확인하십시오. `Waiting for ...`는 지연 중인 Docker 조회 단계를 나타냅니다. Agent는 `agent startup checking Docker runtime`, `agent startup cleaning previous Peer containers`, 소요 시간이 포함된 `agent startup cleanup complete`, `agent registered`를 차례로 기록합니다. task가 실행 중이어도 마지막 등록 로그가 없다면 아직 Controller에서 사용할 수 없습니다. Peer 정리에 실패하면 오류를 유지하며 남은 컨테이너를 빈 용량으로 처리하지 않습니다.

일시적인 heartbeat 통신 오류나 HTTP 5xx 응답은 이미 전달한 Peer 이력의 확인 상태를 유지한 채 heartbeat를 재시도합니다. Controller 재시작 등으로 등록 충돌 응답(HTTP 409)을 받으면 재등록하고 Peer 목록을 다시 전송합니다. 일시 장애 때마다 종료된 Peer 전체를 반복 업로드하지 않으면서 Controller의 등록 정보 유실에도 복구할 수 있습니다.

**Agent Status**의 **Refresh**는 Offline을 포함한 기존 등록 항목을 확인합니다. 목록에 없는 실행 중 task를 찾거나 task 주소가 바뀐 Agent를 복구하려면 **More → Discover Agents**를 사용하십시오. `tasks.<stack>_agent`를 조회하고 제어 API를 확인한 뒤, 미등록·교체된 Agent가 설정된 Controller에 재등록하도록 요청합니다. 새로 추가한 Agent 수와 개별 실패 이유를 표시합니다. 실행 중인 Peer와 저장된 용량·비활성화 설정은 유지됩니다. stack이 `KPL_AGENT_DISCOVERY_DNS`를 자동 지정하며, 단독 Controller는 `--agent-discovery-dns`로 접근 가능한 Agent task DNS 이름을 지정할 수 있습니다(8090 포트). 이 복구 기능을 사용하기 전에 Controller와 Agent 이미지를 모두 빌드하고 수정된 stack 설정을 재배포하십시오.

Agent 프로세스가 실행 중이면 최초 등록은 실패 후 2초 주기로 계속 재시도합니다. DNS·네트워크 장애나 진행 중 heartbeat가 해소된 뒤 탐색을 다시 실행할 수 있습니다. 시작 실패·미배치 컨테이너를 실행하거나 시작 시 Peer 정리를 건너뛰는 기능은 아닙니다. 선택한 노드가 계속 누락되면 `kpl swarm status`와 `kpl swarm logs agent`를 확인하십시오. DNS에 주소가 없는 task는 발견한 Agent 수에 포함할 수 없습니다.

## 동일 태그로 이미지 업데이트

`kpl-v3` 소스 저장소를 갱신한 뒤 진행 중 실험을 마치고 실행하십시오.

```sh
kpl image publish
kpl swarm deploy
kpl swarm status
```

설정에는 같은 태그를 유지합니다. 이전 digest에서 태그로 바꾸거나 다른 태그를 사용하려면 먼저 실행하십시오.

```sh
kpl config set KPL_IMAGE=registry.example.com/kpl-v3:latest
```

이후 동일하게 `publish` → `deploy`를 사용합니다. `publish`에는 digest가 아닌 태그가 필요합니다. 아키텍처가 혼합되어 있다면 native 빌드 대신 `publish --platforms linux/amd64,linux/arm64`로 manager와 모든 대상 아키텍처를 포함하십시오.

매 deploy와 restart는 설정된 태그를 pull하고 결과의 registry digest를 확인하여 `.env.swarm`을 바꾸지 않고 **이번 배포만** 해당 digest로 고정합니다. **push할 때마다 SHA를 수동으로 바꿀 필요가 없습니다.** pull에 실패하면 오래된 로컬 태그를 사용하지 않고 배포를 중단합니다. 변경되지 않는 버전으로 배포하려면 `repository@sha256:<digest>`를 사용할 수 있습니다. [Docker pull과 digest 고정](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier)

이미 게시된 이미지를 배포·재시작하려면 변경되지 않는 registry digest를 지정하십시오.

```sh
kpl swarm deploy --image registry.example.com/kpl-v3@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef --workers
kpl swarm restart --image sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
# 한 번의 명령 대신 이후 명령에도 고정 이미지를 사용하도록 저장합니다.
kpl config set KPL_IMAGE=registry.example.com/kpl-v3@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
kpl config version
```

예제의 digest는 실제 사용할 이미지의 digest로 바꾸십시오. `sha256:...`만 지정하면 설정된 `KPL_IMAGE`의 repository 부분을 사용합니다. 이는 registry digest이며 로컬 Image ID나 실행 파일 해시가 아닙니다. 전체 참조로 다른 repository를 선택할 수 있습니다. `--image`는 해당 명령에만 적용하며 설정 파일을 다시 쓰지 않습니다. 서비스 종료나 배포 변경 전에 선택한 이미지를 pull하고 반환된 digest가 정확히 일치하는지 확인합니다. 이미지가 없거나 digest가 다르면 기존 서비스는 계속 실행됩니다. `--image`에는 변경 가능한 태그나 축약 해시를 사용할 수 없습니다.

deploy와 restart는 `--image`를 생략하면 매번 설정된 태그를 pull하여 로컬에 같은 태그가 있어도 현재 registry 버전을 사용합니다. 기본 명령은 소스를 빌드하거나 push하지 않습니다. 의도적으로 설정한 `repository@sha256:...`는 고정을 유지하며 pull로 검증합니다. 로컬 소스 변경을 게시하려면 먼저 `kpl image publish`를 실행하십시오. `--platforms`는 `image publish`에서 사용할 수 있고 `swarm restart`에서는 `--republish`와 함께 사용할 때만 허용합니다. 노드 선택 옵션과 해당 이미지 옵션은 어느 순서로든 지정할 수 있습니다. 제거·게시·배포를 한 번에 수행하는 방법은 [재빌드와 재시작](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#재빌드와-재시작)을 참고하십시오.

제한 시간은 초 단위이며 기본값은 `KPL_IMAGE_BUILD_TIMEOUT=1800`, `KPL_IMAGE_PUSH_TIMEOUT=600`, `KPL_IMAGE_PULL_TIMEOUT=300`입니다. 별도 push 제한은 native 게시에 적용하며, Buildx의 통합 빌드·push에는 build 제한이 적용됩니다. 태그 확인용 pull은 manager 데몬의 native 플랫폼을 사용하고 해당 pull에서만 `DOCKER_DEFAULT_PLATFORM`을 무시하며, Docker가 반환한 manifest/index digest를 유지합니다. Agent 교체 시 담당 Peer가 종료될 수 있으므로 배포 후 Agent 등록을 기다린 뒤 다음 실험을 실행하십시오.

## Manager에서 Agent 추가·철거

명시적 `NODE` 목록에는 Swarm node ID 또는 hostname을 사용합니다. `deploy`, `node add`, `node remove`에는 목록 대신 다음 선택 옵션 중 하나를 사용할 수 있습니다. 선택 옵션끼리 또는 선택 옵션과 명시적 노드 목록을 섞을 수 없습니다. 아래 명령은 서버를 Swarm에 가입시키거나 탈퇴시키지 않고, 해당 stack의 Agent 배치만 변경합니다.

| 선택 옵션 | 후보 노드 |
|---|---|
| `--all` | manager를 포함한 전체 노드 |
| `--all-excluding-self` | 현재 Docker context로 접속한 manager를 제외한 전체 노드 |
| `--workers` | Swarm 역할이 `worker`인 노드. manager는 제외 |

**self는 현재 context로 선택한 Docker daemon이 보고하는 `.Swarm.NodeID`입니다.** `KPL_CONTROL_NODE_ID`나 명령을 입력하는 셸의 hostname을 기준으로 하지 않습니다. manager가 여러 개인 클러스터에서는 `--all-excluding-self`가 다른 manager를 선택할 수 있습니다. 모든 manager를 제외하려면 `--workers`를 사용하십시오.

자동 `deploy`/`node add`는 Linux·Ready·Active 노드만 포함하며 조건에 맞지 않는 후보는 건너뛰었다고 안내합니다. 자동 `node remove`는 먼저 이 stack의 `kpl.<stack>.agent=true` label이 있는 노드로 대상을 제한합니다. 철거 대상이 접근 불가이거나 조건에 맞지 않으면 건너뛰지 않고 실패하여 기존 정리 확인 절차를 유지합니다. 선택 결과가 비어도 실패합니다.

배포·추가는 기존 배치 label에 대상을 추가하며, 선택 밖의 노드에서 label을 제거하지 않습니다. 인자 없는 `deploy`는 기존 label을 재사용합니다. 선택 옵션은 해당 명령 실행 시에만 평가하므로, 이후 Swarm에 가입한 노드에 Agent를 자동 배치하는 영구 규칙이 되지는 않습니다.

```sh
# 새로 가입한 worker를 포함하여 현재 조건에 맞는 worker 역할 노드를 추가합니다.
kpl swarm node add --workers
# 해당 노드의 실험을 마친 뒤 이 stack의 선택된 Agent를 종료합니다.
kpl swarm node remove --all-excluding-self
```

[공통 명령 진입점](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#공통-명령-진입점)에서도 같은 선택 방식을 유지하므로 `kpl swarm node add --workers`도 같은 대상을 선택합니다.

| 명령 | 동작 |
|---|---|
| `kpl swarm deploy [--image REF] [NODE...]` | 노드 목록 또는 선택 옵션 하나로 배포·업데이트하며, 둘 다 없으면 기존 label 재사용. 태그를 pull·확정하거나 선택한 digest 검증 |
| `kpl swarm restart [--image REF] [NODE...]` | 설정 태그의 현재 이미지를 pull하거나 선택·설정한 digest를 검증하고 정상 종료 확인 후 재배포. 빌드·push 없음 |
| `kpl swarm restart --republish [--platforms CSV] [NODE...]` | stack 제거 후 현재 소스를 설정된 가변 태그로 게시하고 현재 registry digest를 pull·확정해 배포. 같은 노드 선택 옵션 지원 |
| `kpl swarm status` | Docker stack 서비스·Agent task·선택된 노드 표시. API readiness는 검사하지 않음 |
| `kpl swarm node list` | 현재 Swarm 노드 목록 조회 |
| `kpl config init [KEY=VALUE...]` | 검증된 비공개 설정과 자격 증명 생성. 기존 파일은 덮어쓰지 않음 |
| `kpl config set KEY=VALUE...` | 다른 설정과 자격 증명을 보존하며 검증된 변경을 원자적으로 저장 |
| `kpl config show` / `kpl config credentials` | 비밀 값을 가린 설정과 빌드 주석 조회 / 대시보드·Grafana 자격 증명 명시적 표시 |
| `kpl config version [--json]` | Docker 조회 없이 실행 파일 빌드 정보와 설정 이미지 출력 |
| `kpl image login` | 설정된 이미지에서 추론한 registry에 대화형 로그인 |
| `kpl image publish [--platforms CSV]` | 설정 태그로 빌드·push. 플랫폼 지정 시 기존 Buildx builder 사용 |
| `kpl image inspect [REF]` | pull·이미지 변경 없이 로컬 Image ID와 RepoDigests 조회 |
| `kpl swarm check` | 필수 `GRAFANA_ADMIN_PASSWORD` 등 불러온 설정으로 배포 사전 검사를 다시 실행합니다. `KPL_PEER_NETWORK`는 `<stack>_control`, `<stack>_monitoring`과 다른 이름을 사용하십시오. |
| `kpl swarm access` | control 노드 URL과 선택된 각 Agent 노드의 metrics URL 출력. 접근 가능 여부나 서비스 readiness는 검사하지 않음 |
| `kpl swarm logs [COMPONENT] [--tail N\|all]` | 기본 최근 100줄. controller·agent·prometheus·grafana 서비스 로그 또는 access·auth 웹 JSONL 파일 조회 |
| `kpl scenario show [FILE]` | 웹 폼에 넣을 YAML 출력. 기본은 분산 smoke 예제이며 실행 요청은 하지 않음 |
| `kpl swarm node add worker-c` | 기존 서비스에 Agent 배치 노드 추가. Linux·Ready·Active 상태 필요 |
| `kpl swarm node remove worker-b` | 서비스에서 대상 노드를 제외하고 Agent 정상 종료 확인 후 배치 label 정리 |
| `kpl swarm remove` | 비정상 task가 있어도 stack 서비스 직접 삭제; 데이터 volume·Peer network 보존 |
| `kpl swarm network reset` | stack 제거 후 사용하지 않는 helper 소유 Peer overlay를 재생성하고 기존 IPv4 할당 설정 보존 |

웹 접근·로그인 기록은 `logs access`, `logs auth`로 조회합니다. Controller가 다른 노드에 있으면 호출자는 manager에 연결한 상태에서 해당 노드의 Docker daemon을 가리키는 `--context NAME`을 추가합니다. 사용 예와 파일 보존 방식은 [웹 접근·인증 로그](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#웹-접근인증-로그)를 참고하십시오.

서버를 추가하면 이후 join부터 새 용량을 사용하며 이미 실행 중인 Peer는 이동하지 않습니다. **`node remove`는 해당 서버 Agent가 관리하는 Peer를 종료하므로 진행 중 실험에 영향을 줍니다.** 다른 stack의 label은 변경하지 않습니다.

전체 `remove`는 해당 stack이 알려진 KPL 서비스만 포함하는지 확인한 뒤, 해당 서비스 ID를 `docker service rm`으로 직접 삭제합니다. 처음 확인한 불변 서비스 ID가 실제로 사라졌는지 확인한 뒤 `docker stack rm`으로 stack 소유 config와 network를 제거하고 남은 stack 서비스가 없는지 확인합니다. 새 서비스나 대체 서비스 ID가 나타나면 확인하지 않은 대상을 삭제하지 않고 정리를 중단합니다. 실패·Rejected task, 이력 부재, offline worker는 이 경로를 막지 않습니다. 배치 label은 서비스 삭제 후 가능한 범위에서 정리합니다. label 조회·변경 실패는 안내하며, 다시 `remove`하면 서비스가 이미 없어도 남은 stack 리소스와 label을 재정리합니다. Manager API 오류나 서비스가 계속 남는 경우에는 실패를 반환합니다. 실험·Prometheus·Grafana의 **데이터 volume과 외부 Peer network는 보존**합니다.

network-manager 서비스가 있으면 지정된 control 노드의 `remove`는 먼저 Manager/Agent의 새 task 배치를 막고 task 이력을 유지한 채 정상 종료를 기다립니다. 이후 서비스를 삭제하며 종료를 확인한 경우에만 소유한 standalone gateway도 제거합니다. [Swarm은 삭제한 서비스의 task 이력을 정리할 수 있으므로](https://github.com/moby/swarmkit/blob/master/manager/orchestrator/taskreaper/task_reaper.go) 종료 확인은 서비스 삭제 전에 수행합니다. 실패·누락된 이력, 사용할 수 없는 노드, 다른 Docker daemon 또는 로컬 Peer 잔존 시에는 gateway를 유지하고 정리 미확인을 알립니다. 서비스 삭제는 계속 진행하며 연결된 control network도 남을 수 있습니다. `remove`를 반복해도 사라진 task 이력은 복원되지 않습니다. 남은 리소스를 점검하거나 재배포한 뒤 모든 Agent가 Peer 정리를 확인해야 다음 초기화가 복구를 진행할 수 있습니다.

제거 대상은 Linux·Ready 상태이며 availability가 Active·Pause·Drain일 수 있습니다. 정상 task 종료 검증은 동일하게 유지하며 새 배치에는 계속 Active 상태를 요구합니다.

`node remove`는 기존처럼 Agent 서비스에서 선택 노드를 제외하고 clean container exit를 기다린 뒤 배치 label과 임시 제외 조건을 정리합니다. label부터 제거하면 정상 종료도 Swarm이 `Rejected`로 기록할 수 있기 때문입니다. offline 노드, 보존된 과거 이력을 포함한 실패 task, 이력 부재로 Peer 정리를 확인할 수 없으면 이 명령은 중단합니다. 이미 수행한 배치 변경은 자동 복구하지 않으므로 오류에 나온 task와 노드를 점검한 뒤 재시도하십시오. 다시 Agent를 실행하려는 경우 `node add`가 남은 제외 조건도 해제합니다.

### 유지보수 중 Peer overlay 재생성

컨테이너 생성·삭제를 반복하면 Docker overlay 동기화 문제가 드러날 수 있습니다. 컨테이너 시작 시 IP 할당 실패와 이미 Ready인 Peer 사이의 TCP timeout은 구분해서 진단해야 합니다. 해당 호스트의 Docker daemon 로그에서 반복되는 `peerDbAdd` 충돌, `Neighbor entry already present`, bulk-sync 실패와 NetworkDB 대기열 증가를 확인하십시오. 컨테이너 정리 완료가 원격 overlay 테이블의 수렴을 보장하지는 않습니다. IP 할당은 Docker IPAM이 담당하며 KPL이 modulo IP 할당기를 구현하지는 않습니다.

실험과 예약 제출을 완료하거나 취소한 뒤 Peer 정리를 확인하고 결과를 보존하십시오. `remove`는 Agent 배치 label을 지우므로 서비스 제거 전에 기존 Agent 노드 선택을 기록합니다. 앞의 절차에 따라 stack을 별도로 제거한 뒤, 모든 Swarm 노드가 Ready이고 기존 network가 사용되지 않는 상태에서 실행합니다.

```sh
kpl swarm network reset
# 기존에 선택한 노드의 실제 ID/이름을 지정하여 별도로 재배포합니다.
kpl swarm deploy worker-a worker-b
```

reset 명령은 불러온 `KPL_STACK_NAME`과 `KPL_PEER_NETWORK`를 사용합니다. 유휴 Controller를 포함하여 해당 stack의 서비스가 하나라도 남아 있으면 거부합니다. 사용할 수 없는 노드, 로컬에 연결된 컨테이너, 없거나 모호한 network, 다르거나 누락된 소유권 label, 조회 실패도 거부합니다. 예외는 정확한 `lb-<network>` 키, `<network>-endpoint` 이름과 전체 endpoint ID로 검증한 Docker 내부 overlay LB sandbox뿐입니다. 이 sandbox는 Docker의 일반 network 삭제 과정에서 정리하며 컨테이너로 직접 삭제하지 않습니다. Peer나 식별되지 않은 endpoint가 있으면 계속 reset을 거부합니다. Docker의 삭제 API는 다른 노드의 서비스 참조와 활성 network-attachment task도 검사합니다. 점검이 클러스터를 잠그지는 않으므로 reset과 배포·다른 network 유지보수를 동시에 실행하지 마십시오.

지원 범위는 helper가 만드는 기본 구성입니다. Swarm 범위의 attachable IPv4 overlay, 기본 IPAM, subnet 하나, KPL 소유권 label 두 개와 선택적인 `io.kpl.execution` 표식만 있어야 하며 사용자 지정 driver/IPAM 옵션, IP 범위, 보조 주소, 추가 label이 있으면 거부합니다. Docker가 생성한 VXLAN ID는 새로 발급됩니다. 생성 당시 `KPL_PEER_SUBNET`을 생략했어도 기존 subnet과 gateway를 보존하며, 현재 설정한 subnet이 다르면 삭제 전에 실패합니다. 사용자 지정·암호화 network는 설정을 검토한 별도 재생성 절차가 필요합니다.

명령은 조건을 재확인하고, 캡처한 network ID를 삭제한 뒤 다시 생성하여 설정과 새 ID를 검증합니다. 서비스 중지, 컨테이너 연결 해제, Docker 재시작, 설정·배치 label 변경, volume 삭제와 자동 배포는 하지 않습니다. 데이터 보존은 [저장소 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#데이터-저장소와-재시작)을 따릅니다. 강제 실행 옵션은 없으며 각 Docker 호출은 `KPL_DOCKER_TIMEOUT`으로 제한합니다.

삭제 명령에 성공한 뒤에는 이전 전체 ID의 소멸, 생성 재시도와 새 전체 ID의 가시성 확인에 하나의 `KPL_DOCKER_TIMEOUT`을 공유합니다. 상태를 반복 조회해도 이 제한은 다시 시작하지 않습니다. Docker가 명시적으로 `network with name <configured-name> already exists`를 반환할 때만 생성을 재시도합니다. timeout이나 다른 생성 오류는 결과가 불확실할 수 있으므로 자동으로 다시 실행하지 않습니다. 설정한 이름에 확인 응답으로 받은 새 ID 하나만 보일 때 완료로 인정하며, 이전 ID가 잠시 다시 보이면 수렴을 기다립니다. 제3의 ID가 보이면 해당 교체 네트워크를 수락하거나 삭제하지 않고 reset을 중단합니다. 사전 검사, 삭제 명령 자체와 최종 설정 조회에는 각각 별도의 호출 제한을 유지합니다.

재생성 중에는 해당 network의 이름 충돌을 Docker daemon이 명시적으로 거부한 단일 진단 줄만 재시도 근거로 사용합니다. 권한·통신·기한 초과는 실패로 유지합니다. 생성 진단 수집은 8 KiB로 제한하며 한도를 넘으면 안전한 재시도로 추정하지 않고 실패합니다.

삭제 전에 정확한 재생성 명령을 출력합니다. 삭제·생성·검증 중 실패하면 성공으로 처리하지 않고 미확인 또는 미완료 상태를 안내합니다. timeout이 난 요청도 이미 적용됐을 수 있으므로 재시도 전에 network를 조회하십시오. network가 없을 때만 출력된 재생성 명령을 사용하며, 재시도하려고 기존 replacement를 삭제하지 마십시오. 재배포 후 작은 실험으로 호스트 간 통신을 확인한 다음 대규모 반복 실행으로 돌아가십시오. overlay 재생성은 복구 작업이며 Docker 동기화 문제의 재발 방지를 보장하지 않습니다. 이 수동 reset 명령만 사용할 때는 KPL 이미지 재빌드가 필요하지 않습니다. 자동 초기화에는 갱신한 이미지와 stack이 필요합니다.

## 대시보드 로그인

`KPL_USER`·`KPL_PASSWORD`가 `KPL_API_TOKEN`을 대체합니다. `init`의 기본 사용자명은 `admin`이며 대시보드와 Grafana 비밀번호를 각각 생성합니다. `credentials`는 두 로그인 정보를 명시적으로 표시하고 `config`는 비밀번호를 가립니다. Controller의 **Log in** 화면에서 한 번 로그인하면 실험 실행·중지, 시나리오 저장, 결과 삭제, 분석·다운로드는 세션을 재사용합니다. **Log out**으로 종료하며 세션은 12시간 뒤 만료됩니다. Controller 재시작 후에는 다시 로그인합니다. 별도 API token 입력란은 없습니다.

기존 토큰 설정은 volume을 다시 만들지 않고 전환합니다.

```sh
kpl config set KPL_USER=admin
kpl config credentials
```

전환 시 폐기된 토큰 항목을 제거하고 다른 설정을 보존하며, `KPL_PASSWORD`가 없을 때만 새 비밀번호를 생성합니다. 이전 토큰을 비밀번호로 재사용하지 않습니다. 직접 지정하려면 `configure KPL_USER=... KPL_PASSWORD=...`를 사용하십시오. 배포 시 환경변수 우선순위는 유지됩니다. 실험과 잔존 Peer를 정리한 뒤 새 이미지를 publish하고 Controller·Agent를 함께 deploy하십시오. 내부 서비스 키는 로그인 설정에서 자동 생성하므로 브라우저에 입력할 필요가 없습니다.

대시보드 데이터, SSE, 검증·분석·다운로드에는 모두 로그인이 필요합니다. 모니터링용 health/시각, Prometheus metrics·target discovery만 공개로 유지합니다. 내부 등록·telemetry와 Peer discovery에는 서비스 키를 사용하며 Peer 설정 JSON 권한은 `0600`입니다. Grafana는 별도 계정입니다. HTTP는 암호화되지 않으므로 신뢰 관리망 또는 HTTPS proxy를 사용하십시오. 세션 쿠키를 사용하는 curl 예제는 [API 인증](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#인증)을 참고하십시오.

내부 Controller·Agent·Peer의 base URL은 실제 서비스 endpoint에 직접 연결되도록 설정하십시오. 로그인이나 URL 정규화 redirect는 변경 요청이나 telemetry 전달의 수신 확인으로 인정하지 않습니다. [내부 API 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#내부-cluster-endpoint)을 참고하십시오.

## 이전 v3 stack에서 전환

**Legacy 예외:** 신규 배포라면 이 절차를 건너뛰십시오. 아래 직접 Docker 명령은 표시가 없는 이전 stack을 한 번 전환할 때만 사용하며, 위의 일반 운영 절차는 helper로 진행합니다. helper의 소유권 검사를 우회하지 않습니다.

helper는 기존 서비스가 `${KPL_STACK_NAME}_{controller,agent,prometheus,grafana}`이고 `io.kpl.application=kp2plab-v3` 서비스 label이 있을 때만 관리합니다. 이 표시가 없는 이전 v3 stack은 같은 이름이어도 변경을 거부합니다.

먼저 기존 실험을 종료하고 Peer 정리를 확인하십시오. 기존 stack 이름, control Node ID, Peer network 이름, 이미지 참조와 자격 증명을 그대로 셸에 export한 뒤, 최신 `stack.swarm.yaml`을 한 번 직접 재배포합니다. `.env.swarm`은 Docker가 직접 읽지 않으므로 파일의 실제 값을 환경에 명시해야 합니다.

```sh
# 위의 기존 배포 변수가 export된 manager에서 실행합니다.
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

새 배치는 공용 `kpl.agent` 대신 stack별 `kpl.<stack>.agent` label을 사용합니다. 기존 Peer network가 `kpl-swarm-peers`였다면 그 이름을 `.env.swarm`에도 유지하십시오. helper 기본 이름으로 바꾸면 이전 Peer 소유 범위와 달라집니다. 이후 배포·추가·철거는 helper를 사용합니다.

## 분배와 용량

시작 기본값과 Agent별 UI 예외는 [Agent 용량과 배치](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko)에서 설정합니다. 해당 문서에서 balanced/random/고정 배치, 비례 할당, 생성 허용과 정리 중 점유를 설명합니다. 아래는 배포 네트워크 제약입니다.

Docker는 일반적인 overlay에 `/24` 규모를 권장합니다. 주소에는 Peer뿐 아니라 서비스 task·endpoint도 포함되므로 `서버 수 × capacity`를 주소 수만큼 꽉 채우지 마십시오. 기본 20은 시작용 설정이며 성능 보장이 아닙니다. v2의 `/16`을 그대로 확대하거나 capacity만 올리는 방식으로 수천 Peer 지원을 주장할 수 없습니다. 현재 구성은 단일 공통 Peer overlay를 사용하므로 수백·수천 Peer에는 여러 네트워크 간 도달성 설계와 별도 부하 시험이 필요합니다. [Swarm overlay 크기 제한](https://docs.docker.com/engine/swarm/networking/#overlay-network-size-limitations)

Peer는 Agent로 향하는 경로의 overlay IPv4만 libp2p에 광고합니다. 다른 서버에서 접근할 수 없는 `docker_gwbridge` 주소가 bootstrap/Identify에 섞이지 않게 합니다. tc 지연·손실은 Peer namespace의 송신에 적용되며, 실제 NIC·VXLAN·서버 부하의 추가 지연은 그대로 존재합니다. 호스트 간 one-way latency 비교에는 시계 동기화도 필요합니다.

## Agent 분석

원격 분석은 일반 Agent 서비스를 통해 실행합니다. Controller는 `analysisProcesses: true`를 알리는 활성·최신 Agent를 선택하고 자신의 호스트를 제외하며 물리 호스트마다 실행기 하나를 사용합니다. 분석 묶음마다 이 풀을 고정합니다. 새 계산을 배정하거나 시작하기 전에 캡처한 Agent 인스턴스·주소·현재 지원 조건을 다시 확인합니다. 비활성·접속 불가·사용 중·교체된 구성원에는 새 계산을 보내지 않으며 이미 시작한 계산의 정리 의무는 유지합니다. 같은 인스턴스가 다시 지원 조건을 충족하는 상태 갱신을 받으면 무관한 계산의 종료를 기다리지 않고 대기 계산을 다시 평가합니다. 새 호스트나 교체된 주소는 이후 분석 묶음에 참여합니다. Peer 정리와 최종 telemetry를 마친 뒤 큐 앞부분의 연속 개별·배치 분석을 Controller 슬롯과 Agent 슬롯에 배분합니다. Agent는 계산마다 새 프로세스를 실행하고 제어 연결을 통해 고정된 원본 바이트를 받습니다. 로그인 설정에서 분석 전용 내부 자격 증명을 유도합니다. Controller의 로컬 계산도 새 자식 프로세스로 실행합니다. [분석 예약](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko#다음-실험-예약)을 참고하십시오.

Controller와 Agent에 일치하는 이미지를 배포하십시오. 분석 연결에서는 프로토콜과 분석 버전을 확인하고 실행 파일 해시 또는 `KPL_RUNTIME_IMAGE`의 불변 이미지 참조가 일치하면 계산을 허용합니다. 따라서 같은 멀티플랫폼 배포의 서로 다른 CPU 아키텍처를 지원합니다. Agent는 Controller를 통해 저장 입력을 받으므로 NAS 마운트가 필요하지 않습니다. 원본·산출물 블록은 사설 자식 프로세스 프로토콜 2의 원시 바이너리 payload로 전달하고 제어 메타데이터에는 JSON을 사용합니다. 원격 분석 전송은 프로토콜 2를 유지하며 [분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)의 계산 버전과 별개입니다.

| 설정 | 동작 |
| --- | --- |
| `KPL_ANALYSIS_CPUS` | 계산 자식 프로세스마다 사용하는 최대 Go 실행 수. 범위 1~4096, 기본값 4이며 실제 프로세스에서 사용 가능한 CPU 용량으로 제한합니다. Agent와 Controller 계산에 공통 적용합니다. |
| `KPL_ANALYSIS_MEMORY_MIB` | 계산 자식 프로세스마다 적용하는 Go GC 메모리 목표(MiB). 기본값 4096. 컨테이너 RSS 제한은 아닙니다. |
| `KPL_ANALYSIS_TRANSFER_MIB_PER_SECOND` | 원격 작업별 원본·결과물 전송 속도 상한(MiB/s). 범위 1~1024, 기본값 32. |
| `KPL_ANALYSIS_PREFETCH_MIB` | Controller·Agent 분석 작업별 순차 원본 앞읽기 큐 크기(MiB). 범위 1~1024, 기본값 64. 계산 자식 프로세스의 메모리 목표와는 별도입니다. |

분석 설정을 설정 파일에 저장한 뒤 실행 중인 실험과 분석을 마치고 배포합니다.

```sh
kpl config set KPL_ANALYSIS_CPUS=64 KPL_ANALYSIS_MEMORY_MIB=4096
kpl config set KPL_ANALYSIS_TRANSFER_MIB_PER_SECOND=32 KPL_ANALYSIS_PREFETCH_MIB=64
kpl swarm deploy
```

Controller는 시작 때 값을 읽고 로컬·Agent 계산을 시작할 때 CPU·메모리 설정을 전달합니다. 일시적인 계산 프로세스에 적용하며 상주 Controller·Agent 컨테이너의 CPU·메모리 제한은 바꾸지 않습니다. 이벤트·관측 JSON 해석, 그래프 계산과 독립적인 메시지 연구 계산은 사용 가능한 실행 수를 활용하고 행·메시지 집계는 원래 순서를 유지합니다. 참여 기간과 인접 간선 색인은 churn 분석에서 전체 이력을 반복 조회하는 비용을 줄입니다. 작은 입력은 순차 경로를 사용합니다. 입력 해석과 연구 계산 배치는 제한을 유지하며 집계·그래프 데이터는 추가 메모리를 사용합니다. GC 메모리 목표를 초과할 수 있으며 고정 메모리를 예약하는 설정은 아닙니다. 순서가 필요한 집계와 최종 직렬화에는 순차 작업이 남아 있으므로 CPU 설정은 사용 가능한 상한이며 모든 CPU의 포화를 보장하지는 않습니다.

Controller를 직접 실행할 때는 `kpl run controller --analysis-cpus=64 --analysis-memory-mib=4096 --analysis-prefetch-mib=64`를 사용합니다. 설정 저장만으로 실행 중인 Controller나 활성 계산의 설정을 바꾸지는 않습니다.

Controller와 Agent는 현재 블록을 해석하는 동안 같은 파일의 다음 순차 블록을 받아두고 큐가 가득 차면 추가 읽기를 멈춥니다. 기본값은 분석 작업당 64 MiB이며, 보관 중인 현재 블록과 수신 중인 블록도 한도에 포함합니다. 여러 분석 작업의 큐는 각각 적용합니다. 큐는 계산을 실행하는 Controller 또는 Agent supervisor에 있으며 계산 자식 프로세스의 JSON·집계·그래프 메모리는 별도입니다. Controller 로컬 분석도 고정한 로컬 디스크·NAS 입력을 같은 크기의 큐로 앞읽기합니다. 분석 작업이 공통 큐에서 시작된 뒤 앞읽기를 시작합니다. 취소 시 앞읽기도 종료하고 읽기와 프로세스를 정리한 뒤 다음 실험을 시작합니다. 저장소 슬롯은 블록 읽기 사이에 반환합니다. 원본·산출물 전송 상한은 원격 작업마다 적용하며 0으로 해제할 수는 없습니다. 이 네트워크 전송 한도는 Controller 로컬 저장소 읽기에는 적용하지 않습니다.

기존 전용 분석 서비스가 남은 스택을 갱신할 때는 `kpl swarm restart --republish`로 정지 확인 후 통합 Controller·Agent 이미지를 빌드·배포합니다. 배포 작업은 스택 소유권을 검증하고 이전 Controller와 분석 서비스를 정지한 뒤 task 종료를 확인하여 폐기 서비스를 제거하고 Agent 기반 스택을 배포합니다. 과거 전용 분석의 정리 기록은 이 종료 증거가 있는 연결 주소에 한해서 해제하며, 접속 불가나 주소 부재만으로 정리 완료를 판단하지 않습니다. 외부 Docker secret은 운영자가 관리하며 자동 삭제하지 않습니다. 이전 설정의 `KPL_ANALYSIS_NODE_IDS`, `KPL_ANALYSIS_SECRET` 및 외부 워커 연결 설정은 읽을 때 무시하고 다음 설정 저장 때 제거하며, 새 설정에 추가하는 것은 거부합니다.

검증한 종료 증거는 선택한 설정 파일 옆의 `<config-file>.analysis-retirement.json`에도 보존합니다. 예를 들어 `.env.swarm.analysis-retirement.json`입니다. 비밀 정보를 포함하지 않는 이 저널은 스택·제어 노드·Swarm 클러스터 범위를 고정하고 폐기 서비스 제거 전에 기록합니다. 설정을 백업하거나 이미지 게시·배포 실패 후 재시도할 때 함께 보존하십시오. 저널이 손상됐거나 범위가 일치하지 않으면 배포를 중단하며, 서비스 부재로 누락된 증거를 대신하지 않습니다. 마이그레이션과 종료 증거 갱신은 Linux 호스트에서 CLI를 실행해 수행합니다. CLI가 비정상 종료되어도 커널이 관리하는 저널 잠금은 자동으로 해제됩니다.

Agent 주소나 로그인 자격 증명을 바꾸기 전에 분석을 마치거나 취소하고 Agent 정리를 확인하십시오. 큐가 중단된 계산의 정리 확인을 기다리면 해당 Agent에 대한 접근을 복구하여 인증된 유휴 상태 확인을 마쳐야 합니다. `<data-dir>/.analysis-worker-cleanup.json`은 Controller 재시작 때 보존하십시오. 기록을 지우는 것으로 계산 종료를 입증할 수는 없습니다.

자원 설정을 높이거나 Agent 호스트를 추가하기 전에 실제 CPU·네트워크·저장소 처리량을 확인하십시오. 동일한 저장 입력을 분석해 전체 분석 시간, Controller 자원 사용량과 NAS 총 트래픽을 비교합니다. 실행 중인 분석 묶음이 모두 끝나고 자원을 정리한 뒤 다음 실험이 시작되는지 확인합니다. 원격 계산도 Controller의 저장소 읽기와 네트워크 대역폭을 사용합니다. [Docker 오버레이 암호화](https://docs.docker.com/engine/network/drivers/overlay/#encrypt-traffic-on-an-overlay-network)

기준 회귀 테스트는 실행 수 1과 16에서 자식 프로세스가 만든 전체 분석 JSON과 churn 연구 JSON을 비교합니다. 버전 11의 기준 결과는 버전 10 결과에서 계산 버전만 바꾼 값입니다. 고정 입력의 발행과 수신은 서로 비교할 수 있는 시각 기준을 사용합니다. 기준이 섞인 경우는 별도 테스트에서 확인합니다. 다음 벤치마크는 프로세스 내부 계산 엔진, 실제 자식 프로세스·IPC·산출물 경로, churn을 포함한 연구 계산을 구분합니다. 두 리비전에 같은 Go 도구체인과 CPU 상한을 적용하고 완료 JSON, 경과 시간과 할당 횟수를 함께 비교합니다. 입력은 메모리에 고정한 합성 데이터이므로 NAS와 외부 네트워크 처리량은 별도로 측정합니다.

```sh
go test ./internal/controller -run '^(TestAnalysis|TestResearch)PerformancePreservesVersion11Reference$' -count=1
GOMAXPROCS=16 go test ./internal/controller -run '^$' -bench '^BenchmarkAnalysisPipeline(ChildCPU|CPU)$' -benchtime=2x -count=3
GOMAXPROCS=16 go test ./internal/controller -run '^$' -bench '^BenchmarkResearchMessageProjection$' -benchtime=1x -count=3
```

## 분석과 운영

Prometheus는 5초마다 Controller의 HTTP service-discovery endpoint에 등록된 Agent metrics URL을 요청합니다. 각 Agent는 자신의 Swarm node 주소와 설정된 host-mode metrics 포트를 알리므로 수집이 service VIP를 통과하지 않습니다. task가 Controller에 등록된 뒤에만 target이 됩니다. Grafana는 KP2PLab 대시보드를 자동 구성합니다. 다음 항목을 함께 확인하십시오.

- `up{job="kpl-agent"}` 대상 수와 실제 Agent task 수
- Controller의 `kpl_agent_active_nodes`, `kpl_agent_capacity`, `kpl_agent_up`
- Agent의 `kpl_local_cleanup_pending`, `kpl_local_telemetry_queue_events`
- 실험의 실제 ready/started 시각, 실패 수 및 서버별 CPU·메모리·네트워크 사용량

Go process 지표는 Controller·Agent 자체만 나타내며 Peer 전체의 자원 사용량이 아닙니다. Agent Status와 Grafana의 KPL CPU·메모리 지표는 Agent 컨테이너와 소속 Peer를 합산하며 기존 프로세스 단독 지표도 유지합니다. 수집·내보내기 설정은 [KPL 리소스 측정](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#kpl-cpu와-메모리)을 참고하십시오. 전체 노드 상태 보고·Controller 저장/집계·중앙 HTTP 수집, Docker CLI의 생성/삭제 비용도 확장 한계입니다. 종료된 노드 기록과 실행별 Prometheus series가 유지되므로 긴 churn 실험은 메모리와 수집 지연을 함께 측정해야 합니다.

이 stack은 host mode로 control 노드의 8080·9090·3000과 선택된 모든 Agent 노드의 `KPL_AGENT_METRICS_PORT`(기본 9091)를 게시합니다. Agent metrics 포트는 모든 대상 노드에서 비어 있어야 하며 같은 노드를 공유하는 별도 stack에는 서로 다른 포트를 지정해야 합니다. `KPL_HTTP_PORT`, `PROMETHEUS_PORT`, `GRAFANA_PORT`, `KPL_AGENT_METRICS_PORT`는 모두 서로 달라야 하고 Swarm TCP 포트 2377·7946과도 달라야 합니다. config helper와 배포 사전검사는 설정을 변경하거나 Docker에 접속하기 전에 이러한 충돌을 거부합니다. control 노드와, 직접 브라우저 접근이 필요한 경우 운영자의 신뢰 관리망에서 Agent metrics 포트를 허용하십시오. metrics endpoint는 읽기 전용이지만 인증되지 않으므로 신뢰하지 않는 출발지는 차단해야 합니다. Agent control API 8090과 Peer 포트는 내부에 유지하며 게시하지 않습니다. control 노드 포트는 관리망 방화벽이나 인증 reverse proxy로 접근을 제한하십시오. 대시보드 조회·변경은 로그인으로 보호하며 모니터링 endpoint는 공개로 유지합니다. Grafana 익명 접속은 이 stack에서 비활성화했습니다. [Swarm host mode 게시](https://docs.docker.com/engine/swarm/services/#publish-ports)

모니터링 설정은 Swarm configs로 전달하므로 모든 서버에 저장소를 복사할 필요가 없습니다. Swarm config는 immutable이므로 설정 파일 변경 시 `stack.swarm.yaml`의 config key와 해당 참조를 함께 버전명으로 바꾸어 새 config를 배포하십시오. 데이터 volume은 같은 control Node ID에서 유지됩니다.

## 장애·업데이트·종료

Agent update/rollback은 `stop-first`입니다. `start-first`로 바꾸면 같은 서버·Agent ID의 두 task가 동시에 실행되어 이전 Peer 정리와 충돌할 수 있습니다. Agent 교체 시 담당 Peer가 종료되므로 진행 중인 실험의 무중단 업그레이드를 보장하지 않습니다. 서버를 추가해도 이미 실행 중인 Peer를 옮기지 않으며, 이후 join부터 새 용량을 사용합니다.

노드 drain은 Swarm 서비스 task에 적용됩니다. v3 Peer는 standalone 컨테이너이므로 Swarm이 직접 이전하지 않습니다. 정상 Agent 종료에서 Peer를 정리하고, 비정상 종료 후에는 동일 Agent ID·Peer network name으로 같은 노드에서 재시작할 때 잔존 컨테이너를 회수합니다. 노드 재가입, stack/service 이름 변경 또는 네트워크 이름 변경 시 이전 소유 범위의 잔존 Peer는 해당 서버에서 label을 확인해 별도로 정리해야 합니다. 전체 호스트 정지·네트워크 단절을 다른 서버의 Peer 재생성으로 숨기지 않습니다.

Controller는 공유 DB·leader election이 없는 단일 인스턴스입니다. `replicas: 1`을 유지하십시오. Control 노드 장애 시 빈 로컬 볼륨으로 실행하지 말고 백업을 복원하고 올바른 Node ID를 지정하십시오. 시작 시 시간에 민감한 실험을 자동 재개하거나 전체 실시간 인덱스를 복원하지 않습니다. 영구 봉인 요약은 과거 지표의 가시성을 유지하고 저장 원본·분석은 **Saved results**와 [다운로드 API](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#실험-결과-다운로드)에서 계속 제공합니다. 과거 실행 기록은 `interrupted`로 표시하며 실제 Peer 정리를 증명하지는 않습니다.

Controller crash만으로 Agent의 Peer가 종료되지는 않습니다. 정상 Controller 종료는 활성 run을 취소한 뒤 등록된 Agent에 남은 Peer 제거를 요청하며, 이전 버전이 완료 후 유지한 과거 Peer도 포함합니다. 계획된 업데이트 전에는 활성 run을 완료하거나 취소하고 이 정리가 끝날 때까지 기다리십시오. Agent에 연결할 수 없거나 정리가 실패하면 종료 오류를 보고하므로 해당 호스트의 잔존 컨테이너를 확인해야 합니다.

단일 Run과 배치의 각 회차를 포함한 모든 새 Run은 새 Controller·Agent 자식 프로세스를 사용합니다. 상주 서비스는 인증·소유권·세대 fence·Docker intent·영구 telemetry를 유지하고, 자식은 Peer 정리와 최종 전달을 확인한 뒤 회수합니다. 제거 미확인·미전달 telemetry·실행 중 비공개 RPC가 있으면 다음 작업을 막습니다. [프로세스 수명 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko#run별-프로세스-수명)을 참고하십시오. 유휴 상태에서 새 Controller를 먼저 배포하고 Agent를 갱신한 뒤 일치하는 이미지로 실행하십시오. 과거 Controller는 새 Agent 기능 필드를 거부하며 미지원 Agent는 새 프로세스 분리 Run에 참여할 수 없습니다.

Run-process Agent는 중단된 daemon create의 결과를 확인하지 못하면 `Peer create outcome is unconfirmed`를 보고합니다. 해당 시도와 사용 중 용량을 유지하며, 정확한 컨테이너 신원을 관측하고 제거할 때까지 정리 또는 Agent 시작이 대기할 수 있습니다. CLI timeout과 최초 not-found 응답은 daemon 작업 종료를 증명하지 않습니다. Agent 데이터 volume을 보존하고 보고된 시도 신원을 기준으로 조사하십시오. 필요한 증거는 [intent 복구 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko#run별-프로세스-수명)에 정의합니다.

Peer 프로세스의 결과와 컨테이너 정리는 별도로 취급합니다. 원래의 시작 실패나 비정상 종료는 이후 제거에 성공해도 오류와 함께 `failed`로 유지합니다. 정상 중지에서 컨테이너 제거만 실패했다면 제거 확인 후 `stopped`로 복구할 수 있습니다. 제거에 실패하면 사용 중 용량과 미완료 정리를 유지하며, 제거가 확인되어야 용량을 반환합니다. 따라서 정리 성공만으로 Peer 프로세스나 실험의 성공을 확정할 수는 없습니다.

Agent는 정확한 컨테이너 ID로 [Peer 컨테이너의 종료를 기다립니다](https://github.com/moby/moby/blob/v28.1.1/api/swagger.yaml#L8573-L8615). 종료 대기 또는 중지 요청 중 연결이 끊기거나 Engine이 HTTP 500, 502, 503, 504를 반환하면 기존 기한 안에서 250ms 후 해당 요청을 한 번 더 보냅니다. 취소되거나 권한 오류가 발생하면 대기를 바로 끝냅니다.

중지 요청으로 종료 대기가 취소되거나 Engine에서 종료를 확인할 수 없으면 Agent는 Docker에 같은 컨테이너의 중지를 요청합니다. 종료 유예 시간은 35초입니다. Peer는 이 시간 동안 콜백을 마치고 대기 중인 telemetry를 보낼 수 있습니다. 시작 도중 요청에 따라 취소된 경우는 정상 중지로 처리합니다. 별도의 종료 오류가 함께 있으면 0이 아닌 종료 코드를 반환합니다.

Docker Engine 중지 요청과 종료 코드 확인에는 2분의 제거 시간 중 최대 40초를 사용합니다. 중지에 성공했거나 이미 정지된 컨테이너라면 제거 전에 최대 5초 동안 종료 코드를 확인합니다. 중지 요청이나 종료 코드 확인에 실패하면 Agent는 경고를 기록하고 강제 제거를 시도합니다. 시작 실패를 정리하거나 남은 컨테이너를 복구할 때도 강제 제거할 수 있습니다. [강제 제거](https://docs.docker.com/reference/cli/docker/container/rm/) 시 Agent가 아직 받지 못한 telemetry는 유실될 수 있습니다.

Engine 중지 요청이나 후속 종료 코드 확인이 끝내 실패하면 `events.jsonl`에서 Agent의 `measurement_terminated` 이벤트에 `fields.peerShutdownUnconfirmed`가 있는지 확인합니다. 이 표시는 제거 전에 Agent가 Peer 종료를 확인하지 못했다는 뜻입니다. 예를 들어 컨테이너가 이미 제거된 경우 Docker가 중지 요청에 `404`를 반환할 수 있습니다. Peer가 직접 보낸 `measurement_stop` 이벤트는 별도로 확인합니다.

전체 철거와 비정상 서비스 복구에는 `kpl swarm remove`를 사용하십시오. Controller의 최종 telemetry 수집 성공을 서비스 삭제의 필수 조건으로 삼지는 않습니다. network-manager가 있으면 먼저 Manager·Agent 종료 확인을 시도하여 standalone gateway 제거 여부를 결정하며, 종료를 확인하지 못하면 앞의 제거 계약에 따라 gateway를 보존합니다. 실제 컨테이너 종료는 Docker가 설정된 종료 유예에 따라 처리합니다. 명령 성공은 Manager에 stack 서비스가 남지 않았다는 뜻이며, offline 호스트의 모든 컨테이너가 종료되었다는 뜻은 아닙니다. Agent 비정상 종료 후 standalone Peer가 남을 수 있으므로 해당 호스트를 점검하거나 같은 소유 범위로 재시작하여 회수하십시오. 계획된 종료라면 철거 전에 실험을 완료·취소하고 결과를 다운로드하십시오.

SIGTERM을 받으면 Controller는 새 실험 수락을 중단하고 HTTP 연결, 실험 job, Peer 정리, 최종 telemetry 수집과 최종 상태 저장을 기다립니다. 기본 `jobShutdownTimeout: 3m`은 job 종료·Peer 정리·최종 수집에 각각 적용합니다. 최종 전달, observation, journal·summary 확정과 정상 Run 워커 회수는 최종 수집의 동일한 기한을 공유합니다. 실패한 워커의 복구는 Peer 정리와 최종 전달에 각각 별도 3분을 사용합니다. Stack은 취소·실패 워커 복구·최종 서비스 정리를 포함하도록 Controller 종료 유예를 `20m`로 설정합니다. 정상 종료는 검사가 끝나는 즉시 완료합니다. Agent에는 최대 175초의 Peer 정리, HTTP handler 종료와 제한된 telemetry drain을 포함하는 `4m`를 제공합니다. 시나리오의 `jobShutdownTimeout`을 늘리면 Controller 유예도 함께 늘리고 외부 서비스 관리자가 이 시간을 단축하지 않도록 하십시오. 이 제한은 협력적으로 처리하는 작업 예산이며, 멈춘 파일시스템 syscall을 Go context로 강제 취소하지는 못합니다.

Controller는 실행 취소 후에도 Agent 이벤트 수신을 유지하고, 완료된 실험이 남긴 Peer와 Agent 전송 큐까지 정리한 뒤 HTTP를 닫습니다. 이 최종 Agent 정리·전송에는 최대 190초를 추가로 허용합니다. 전체 `remove`는 이 과정을 기다리지 않습니다. `KPL_CONTROLLER_STOP_TIMEOUT`은 `restart`에서 Controller 종료 확인을 수행하는 각 회차에 적용하며 기본값은 1260초입니다. `KPL_AGENT_STOP_TIMEOUT`의 기본값은 240초이며, `restart`의 다른 서비스별 종료 확인 회차와 `node remove`의 정리 확인에 Docker 조회를 포함하여 적용합니다. 이 클라이언트 제한 시간은 Docker에 설정한 종료 유예를 늘리지 않습니다. 기존 저장 설정의 값은 유지하므로 이전 기본값 660초나 960초가 저장되어 있으면 유지보수 전에 `kpl config set KPL_CONTROLLER_STOP_TIMEOUT=1260`을 실행하고 갱신한 stack의 종료 유예도 배포하십시오. 시나리오 정리 제한을 더 늘리면 Docker 유예와 CLI 확인 제한도 함께 늘려야 합니다. `KPL_DOCKER_TIMEOUT`은 개별 데몬 명령과 서비스 제거 확인 대기에 적용합니다.

비대화형 CLI 명령은 별도의 프로세스 그룹에서 실행합니다. 취소하면 그룹을 종료하고 제한된 유예 후 강제 종료하며, 상속된 출력 pipe의 완료 대기에도 제한을 둡니다. 자손이 출력 pipe를 보유한 상태에서 명령의 선두 프로세스가 0이 아닌 코드로 종료하는 경우를 포함하여, 선두 프로세스 종료 후 오류가 나도 그룹을 정리합니다. Agent와 network-manager의 Docker helper도 출력 pipe 대기를 제한하고 실패·취소 시 helper 그룹을 회수합니다. 대화형 명령은 전경 터미널 동작을 유지합니다. 이 보호는 로컬 helper 프로세스를 종료하며 Docker daemon의 변경을 되돌리거나 Peer 컨테이너 제거를 확인하지는 않습니다. 데몬 상태가 불확실하면 재시도 전에 조회하십시오.

network-manager와 network-gateway 역할은 종료 시 새 HTTP 입장을 막고 실행 중 요청의 context를 취소합니다. 해당 handler와 Docker 명령 정리를 기다린 뒤 정상 종료를 반환합니다. 이 회수 대기는 3분으로 제한하며, 끝나지 않은 handler가 있으면 종료 오류를 반환합니다. helper 종료 확인만으로 이전에 전달한 daemon 변경의 결과까지 확정하지는 않습니다.

### 재빌드와 재시작

기존 stack의 계획된 유지보수에는 `--republish` 없는 `kpl swarm restart`를 사용하십시오. 기존 Controller·Agent 서비스가 필요합니다. 배포 설정, 실제 Agent 배치와 보존된 task 이력을 검증한 후 registry에서 설정 태그를 pull하고 digest를 확인한 다음 서비스를 중지합니다. `--image` 또는 의도적으로 설정한 digest는 pull로 검증한 고정 이미지를 재사용합니다. pull에 실패하면 서비스는 계속 실행됩니다. restart는 빌드·게시하지 않으므로 로컬 소스를 반영하려면 먼저 `kpl image publish`로 명시적으로 게시하십시오. 종료 전에는 배치와 task 이력을 다시 확인합니다. task 소유 노드가 접근 불가능하거나 이력이 없거나 실패·비정상 종료 이력이 남아 있으면 재시작을 차단합니다.

```sh
# 설정 태그의 현재 이미지를 pull하고 기존 Agent 선택으로 재시작합니다.
kpl swarm restart
# 기존 Agent label을 유지하며 현재 배치 가능한 worker 노드도 선택합니다.
kpl swarm restart --workers
# 로컬 소스를 여러 플랫폼으로 게시한 뒤 재시작합니다.
kpl image publish --platforms linux/amd64,linux/arm64
kpl swarm restart
# 빌드·push 없이 게시된 digest를 재사용합니다.
kpl swarm restart --image sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
# 다른 설정 파일을 사용하며 Agent 노드를 명시적으로 추가합니다.
kpl --env-file /path/to/lab.env swarm restart worker-c
```

`--republish` 없는 restart는 먼저 Controller 배치를 일시 정지하고 정상 종료를 기다립니다. 이때 Agent는 Peer 정리와 최종 telemetry 전달을 위해 계속 실행됩니다. 이후 Agent와 모니터링을 포함한 나머지 서비스를 중지하며, 처음 확보한 task와 스케줄러가 만든 교체 task를 모두 확인합니다. 임시 배치 제약은 이 과정에서 교체 task가 시작되는 것을 막습니다. 검사를 모두 통과하면 stack 배포로 선언된 배치를 복원하므로 이미지 digest가 같아도 서비스를 다시 시작합니다. 서비스 정의, 데이터 volume, 네트워크, configs와 standalone gateway는 유지합니다. 모니터링 config를 변경할 때는 위에서 설명한 버전명과 참조 변경 규칙을 따르십시오.

task 확보, 배치 변경과 서비스 중지는 소유권을 확인한 전체 불변 service ID를 사용합니다. CLI는 이미지 pull 이후와 배포 전에 해당 서비스 집합을 다시 확인합니다. 서비스 삭제·교체, 소유권 변경이나 목록 조회 실패가 있으면 절차를 중단하며 이미 일시 정지한 서비스는 점검할 수 있도록 유지합니다.

종료 확인에 실패하면 재배포를 제출하지 않으며 이미 일시 정지한 서비스는 점검할 수 있도록 그대로 둡니다. task 이력, 노드 상태와 서비스 로그를 확인한 뒤 `restart`를 재시도하십시오. 이후 배포 단계의 오류는 일부 서비스를 일시 정지하거나 일부만 갱신한 상태로 남길 수 있으므로 `status`와 오류 원인을 확인한 뒤 복구하십시오. 별도 `remove` 명령은 비정상 상태에서도 철거하는 경로를 유지합니다. 재시작 제출 성공은 API 준비 완료를 뜻하지 않습니다. `status`, Controller 접속과 Agent 등록을 확인한 후 다음 실험을 시작하십시오. 계획된 유지보수 전에 실험을 완료·취소하고 결과를 저장하십시오. 재시작은 미완료 실험을 자동으로 이어서 실행하지 않습니다.

제거 → 게시 → 배포를 한 번에 수행하려면 `kpl swarm restart --republish`를 사용하십시오. 제거 전에 소스 빌드 context·배포 설정·노드 선택을 검증하고 실제 Agent 노드를 저장한 뒤, stack 제거를 완료하고 현재 소스를 빌드·게시합니다. 설정 태그를 다시 pull해 현재 registry digest를 확정하고 새 배포를 해당 digest로 고정합니다. 노드 인자 없는 `--republish`도 제거 전에 저장한 Agent 선택으로 복원하므로 제거 단계에서 배치 label을 정리해도 대상 노드가 사라지지 않습니다. 노드 목록이나 선택 옵션을 명시하면 기존 선택 대신 해당 노드에만 배포합니다. 설정 파일의 태그를 변경하거나 확정된 digest를 다시 쓰지는 않습니다.

republish는 제거 후 요청하거나 저장한 노드 집합 밖에 Agent 배치 label이 남았는지도 확인합니다. 선택 범위 밖의 label이 남거나 조회에 실패하면 빌드·게시 전에 중단하므로, 가능한 범위에서만 처리하는 label 정리의 실패가 Agent 배포 범위를 조용히 늘리지 않습니다. 단독 `remove`는 기존처럼 가능한 범위에서 label 정리를 수행합니다.

```sh
# 제거 후 manager의 native 플랫폼으로 게시하고 기존 노드에 재배포합니다.
kpl swarm restart --republish
# 모든 대상 아키텍처로 게시하고 배치 가능한 worker를 선택합니다.
kpl swarm restart --workers --republish --platforms linux/amd64,linux/arm64
```

`--republish`는 설정의 `KPL_IMAGE`가 가변 태그일 때 사용합니다. `--image`와 함께 지정하거나 설정이 `repository@sha256:...`이면 Docker 호출이나 제거 전에 거부합니다. 필요하면 먼저 `kpl config set KPL_IMAGE=registry.example.com/kpl-v3:latest`로 사용할 태그를 설정하십시오. restart에서 `--republish` 없이 지정한 `--platforms`는 계속 거부합니다. 플랫폼을 생략하면 `kpl image publish`와 같은 native 빌드를 사용합니다.

이 옵션은 위의 정상 종료 재시작 대신 [비정상 상태를 허용하는 제거 경로](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#manager에서-agent-추가철거)를 사용합니다. 데이터 volume과 외부 Peer network는 해당 제거 계약에 따라 보존하지만 비정상 stack의 최종 telemetry 수집을 보장하지는 않습니다. 어느 단계든 실패하면 다음 단계를 실행하지 않습니다. 제거가 끝난 뒤 빌드·push·pull·배포에 실패하면 stack이 중지되거나 일부만 재배포된 상태로 남을 수 있으며 이전 이미지로 rollback하거나 우회하지 않습니다. 표시된 원인을 해결한 뒤 다시 배포하십시오. 이 옵션을 사용하기 전에 실험을 완료·취소하고 결과를 저장하십시오.

### 데이터 저장소와 재시작

Controller 기록, Prometheus 시계열과 Grafana 데이터는 `KPL_CONTROL_NODE_ID`의 별도 named volume에 저장됩니다. 일반 서비스 재생성과 `kpl swarm remove`는 이 volume을 보존합니다. 시나리오, 실행 기록과 삭제 표식을 유지하려면 Controller 데이터 디렉터리 전체를 보존하고 Prometheus 이력과 Grafana 설정이 필요하면 별도로 백업하십시오. Volume 삭제는 일반 종료 절차에 포함되지 않습니다. 사용자 지정 저장소나 bind mount를 사용하면 컨테이너 UID/GID의 쓰기 권한을 확인하고 경로가 Docker daemon 호스트에서 해석됨을 고려하십시오.

Controller 데이터 volume은 로컬에 유지하고 필요하면 `/var/lib/kpl/data/runs` 하위 디렉터리만 NAS에 마운트하십시오. 실행 중 기록과 작은 보관 인덱스는 `/var/lib/kpl/data/current-run`을 사용합니다. NAS 복사·검증·삭제는 실험 저장과 독립적으로 처리하며 미보관 파일은 서비스 재생성 후에도 유지합니다. 두 디렉터리와 숨김 저장·삭제 manifest를 함께 백업해야 합니다. 기존 NAS 결과는 재시작 후 비동기 인덱스로 발견합니다. [결과 저장소](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#로컬-기록과-nas-보관)를 참고하십시오.

외부 아카이브 디렉터리를 CLI 배포 설정에 보존하려면 **`KPL_ARCHIVE_HOST_PATH`**를 지정합니다. 기본값은 빈 문자열이며 제공 stack은 기존처럼 로컬 Controller 데이터 volume 안의 `runs/`를 사용합니다. 값을 지정하면 **`KPL_CONTROL_NODE_ID`** 호스트의 해당 디렉터리를 `/var/lib/kpl/data/runs`에 읽기·쓰기 bind mount로 직접 연결하고 기존 상위 데이터 volume과 로컬 `current-run/`은 유지합니다. `kpl swarm deploy`와 `kpl swarm restart`는 같은 임시 Compose override를 검증하고 적용합니다. 이후 배포에서도 설정을 다시 적용하며, 임시 override는 비공개 권한으로 만들고 명령 반환 시 제거합니다.

원본은 `/` 자체가 아닌 정규화된 Linux 절대 디렉터리 경로여야 하며 마지막 `/`, `.`/`..` 경로 요소와 제어 문자를 허용하지 않습니다. 공백·달러 기호·따옴표는 경로의 실제 문자로 처리하며 `kpl config set`에 전달할 때 일반적인 셸 인용을 사용하십시오. 원격 Docker context로 실행해도 경로는 control 노드에서 해석합니다. CLI는 운영자 컴퓨터에서 해당 경로의 존재를 검사하거나 만들지 않으며 NAS를 마운트하거나 기존 호스트 디렉터리가 의도한 NAS인지 검증하지 않습니다. Controller task를 시작하기 전에 호스트 마운트를 준비하고 원본과 알려진 보관 Run을 확인하며 아래 [아카이브 권한](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#archive-directory-permissions)을 Controller UID/GID에 허용하십시오. 다른 Docker data-root 경로에 마운트가 보인다는 사실만으로 Controller에서도 보인다고 판단하지 마십시오.

**기존 배포의 경로를 바꾸기 전에 현재 Controller volume의 `runs/`와 대상 NAS 아카이브를 모두 보존하고 확인하십시오.** 이전에 NAS 마운트가 빠졌다면 최근 보관 데이터가 로컬 volume에 쓰이고 해당 `current-run/` 로그는 이미 정리됐을 수 있습니다. 새 bind는 이 로컬 아카이브 디렉터리를 가리며 복사·병합·삭제하지 않습니다. 데이터 이관은 writer를 중지한 상태에서 manifest와 불변 객체의 기록된 크기·SHA-256을 비교하고, 이름이 충돌해도 어느 사본이든 무조건 덮어쓰지 않고 해결해야 합니다. 마운트만 바꾸면 두 데이터 집합이 병합되지는 않습니다.

양쪽 아카이브의 writer를 중지했고 Run 디렉터리 이름이 겹치지 않는 경우, 다음 예제로 기본 `kpl` stack의 로컬 아카이브를 복사할 수 있습니다. 기존 NAS 파일을 덮어쓰거나 로컬 데이터를 삭제하지 않습니다. 루트에만 적용하는 제외 규칙은 NAS 식별자를 보존하고 비공개 준비 디렉터리를 건너뛰며, 각 Run 안의 manifest는 포함합니다. 먼저 NAS 여유 공간을 확인하십시오. 두 번째 명령은 읽기 전용 내용 비교이며, 차이나 오류 없이 성공한 경우에만 다음 단계로 진행합니다. Run 이름이 겹치는 아카이브는 이 절차 전에 manifest·객체를 대조하고 병합해야 합니다.

```sh
rsync -rlt --info=progress2 --ignore-existing --exclude='/.*' \
  /var/lib/docker/volumes/kpl_controller-data/_data/runs/ /mnt/nas/kpl/runs/
rsync -rlcn --out-format='%i %n' --exclude='/.*' \
  /var/lib/docker/volumes/kpl_controller-data/_data/runs/ /mnt/nas/kpl/runs/
```

아카이브 내용을 확인하고 필요한 이관을 마친 뒤 계획된 유지보수로 적용합니다.

```sh
# 먼저 control 노드에서 대상 아카이브 파일시스템을 확인합니다.
findmnt -T /mnt/nas/kpl/runs -o TARGET,SOURCE,FSTYPE
# 기존 아카이브의 보존·이관을 마친 뒤 control 노드 디렉터리를 저장합니다.
kpl config set KPL_ARCHIVE_HOST_PATH=/mnt/nas/kpl/runs
kpl swarm restart
# Controller가 실행 중인 노드에서 실제 컨테이너 마운트를 확인합니다.
docker inspect CONTROLLER_ID --format '{{range .Mounts}}{{println .Type .Source "->" .Destination}}{{end}}'
```

새 Controller에서 `runs`는 의도한 NAS 파일시스템이고 `current-run`은 로컬 저장소인지 확인하십시오. 대상 식별자가 다르면 이 경로들을 확인한 뒤 대시보드의 검증된 아카이브 재연결을 사용합니다. Controller가 참조하는 객체의 크기·SHA-256 검증을 마칠 때까지 기존 로컬 아카이브는 유지하십시오. 수동 복사와 bind 설정이 이 로컬 백업의 디스크 공간을 자동으로 반환하지는 않습니다.

최초 배포에서는 같은 키를 `kpl config init` 또는 `kpl config set`에 지정하고 `kpl swarm deploy`를 사용합니다. 로컬 보관으로 의도적으로 돌아가려면 `kpl config set KPL_ARCHIVE_HOST_PATH=`를 저장하고 계획된 재시작으로 적용합니다. 직접 bind를 제거하면 기존 로컬 volume의 `runs/`가 다시 보이지만 NAS 데이터를 가져오거나 아카이브 참조를 바꾸지는 않습니다. 따라서 경로를 바꾸거나 비우면 이전에 보관한 객체를 사용할 수 없게 될 수 있습니다. 원본 데이터와 식별 파일을 보존하고 보이는 대상이 바뀔 때는 [검증된 재연결·복구](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#로컬-기록과-nas-보관) 절차를 따르십시오.

`KPL_RUN_MIN_FREE_BYTES` 기본값은 `1073741824`(1 GiB)이며 `kpl config set`로 보존합니다. NAS 용량이 아닌 Run 시작 전과 실행 중 로컬 여유 공간을 검사합니다. 기준보다 작으면 배치는 Run 사이에서 대기하고, 활성 Run에서 공간 부족·기록 오류를 감지하면 실패 처리와 정리를 수행합니다. `0`은 여유 공간 검사만 끄며 쓰기 오류는 계속 실패로 처리합니다. 설정 변경은 정상 배포 절차로 반영하십시오. NAS 장애 동안 미보관 결과가 로컬에 쌓일 수 있으므로 가장 큰 Run과 예상 대기 분량을 수용하도록 로컬 volume을 준비해야 합니다.

백그라운드 아카이브 처리량은 `kpl config set KPL_ARCHIVE_MIB_PER_SECOND=0` 또는 양의 정수로 설정하고 정상 Controller 재배포로 반영합니다. 기본값·단위·제한 해제·실험 중 대기 규칙은 [아카이브 저장소](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#로컬-기록과-nas-보관)가 정의합니다. Controller 시작 때 설정을 읽으므로 현재 전송의 속도를 즉시 변경하지는 않습니다.

Controller 데이터 디렉터리에 쓸 수 없으면 시작이 실패합니다. 실행 메타데이터는 임시 파일에 쓴 뒤 같은 파일시스템에서 rename하여 부분 JSON 읽기를 방지하며 이벤트 batch는 append 후 디스크 동기화를 마쳐야 수신 확인합니다. 접수 예약·Agent 소유 정보·제출 키는 확정 경계에서 동기화하고 Run 종료 시 원본 로그도 동기화합니다. 개별 진행 상태 갱신을 모두 강제 동기화하지는 않으므로 갑작스러운 전원 장애 시 메타데이터가 interrupted로 남을 수 있습니다. 재시작 후 보존 결과에 접근할 수 있지만 실시간 실행과 counter는 복원하지 않습니다.

각 Agent는 노드 로컬 `<stack>_agent-data` volume을 `/var/lib/kpl/agent`에 마운트합니다. `telemetry-spool/`에 수락했지만 Controller 수신 확인 전인 이벤트를 보존하여 서비스 교체·재시작 뒤 재전송합니다. 로컬 영구 저장소에 두고 노드 백업에 포함하며 task 교체 시 유지하십시오. 다른 Swarm 노드로 복제하는 volume은 아닙니다. 호스트 재부팅을 켜면 같은 디렉터리에 영구 명령 접수 기록인 `host-reboot.json`과 작업별 거부 이력인 `host-reboot-rejections/`도 보관합니다. Agent 재시작 때 유지하며 불확실한 재부팅을 다시 요청하기 위해 이 파일을 지우지 마십시오. 현재 boot의 접수 기록이 있으면 Peer·telemetry admission을 닫아 둡니다. 기존 기록이 있는데 호스트 boot ID를 읽을 수 없으면 새 boot라고 추정하지 않고 Agent 시작에 실패합니다. 고정된 helper 컨테이너는 boot별 차단 근거로 남기며 자동 제거·재시작·재실행하지 않습니다. 기존 마운트 없는 Agent의 메모리 큐는 소급 보존되지 않으므로 업데이트 때 정상 종료를 사용하십시오.

Linux에서 Agent는 이력이나 spool을 복구하기 전에 `<agent-data-dir>/agent.lock`의 배타적 advisory lock을 획득합니다. 경로 별칭이나 symbolic link를 포함하여 같은 디렉터리를 사용하는 두 번째 Agent는 시작에 실패하며, 서로 다른 데이터 디렉터리는 독립적으로 사용할 수 있습니다. Stack의 업데이트·롤백 순서는 `stop-first`로 유지하십시오. 초기화 실패, `Run` 종료 완료, `Close` 또는 프로세스 종료 시 소유권을 해제합니다. 잠금 파일은 삭제하지 않고 PID나 token도 기록하지 않으므로 파일이 있다는 사실만으로 다른 Agent가 실행 중이라고 판단할 수는 없습니다. 파일의 inode를 교체하면 두 writer가 진입할 수 있으므로 소유권 검사를 우회하려고 삭제하지 마십시오. Agent를 생성하고 실행하지 않는 호출자는 [개발 수명 관리](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko)를 참고하십시오.

로컬 디스크 동기화는 Agent와 Controller 양쪽에 I/O 비용을 추가합니다. telemetry 속도에 맞는 저장소를 사용하고 쓰기 지연을 확인하십시오. 실험에 영향이 전혀 없음을 보장하지 않으며 NAS는 계속 `runs/`에만 사용합니다. Agent 수락 전 Peer 강제 종료, volume 유실, 동기화를 지키지 않는 저장소에서의 유실은 복구하지 못합니다. 결과의 무결성 상태와 분석 근거를 함께 확인하십시오.

백그라운드 분석의 상태·완료 JSON·비교 요약도 Controller 볼륨에 보존됩니다. 완료 결과는 재시작 후 재사용하며 미완료·취소 작업은 다시 접수합니다. 일반 실행 ZIP에는 이 분석 캐시가 포함되지 않으므로 보존 경계는 [분석 파일과 이미지](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#분석-파일과-이미지-보존)를 참고하십시오.

<a id="archive-directory-permissions"></a>

#### 아카이브 디렉터리 권한

제공 이미지는 일반 사용자 `kpl`을 **UID 100, GID 101**과 숫자 `USER 100:101`로 고정합니다. 이미지 안의 `data/current-run`, `data/runs`, `agent`도 해당 소유권으로 생성하여 새 빈 Controller volume에 준비된 디렉터리가 복사되도록 합니다. 이미지 재빌드 후에도 같은 사용자를 유지합니다. 기존 volume이나 NAS 마운트는 자체 소유권·ACL을 유지하므로 배포에서 사용자를 재정의한 경우를 포함해 실제 컨테이너 사용자의 접근 권한을 확인하십시오.

```sh
docker exec CONTROLLER_ID sh -c 'id; ls -ldn /var/lib/kpl/data/runs; ls -ln /var/lib/kpl/data/runs/.kpl-store-id'
```

`confirm archive reconnect identity: ... .kpl-store-id: permission denied`는 Controller가 아카이브 식별 파일에 접근하거나 생성할 수 없다는 뜻입니다. 호스트 로그인 사용자나 Agent root의 접근 권한이 Controller의 권한을 뜻하지는 않습니다. Controller UID/GID에 파일·디렉터리 생성, 객체 쓰기·이름 변경, 이관·삭제 항목 제거 권한을 허용하십시오. 기존 아카이브 객체의 읽기 권한도 필요합니다. 식별 파일 읽기·생성·쓰기 오류에는 실제 Controller UID/GID와 대상 경로를 표시합니다.

**UID 100, GID 101**이 사용하는 KPL 아카이브 디렉터리에는 다음과 같이 해당 디렉터리의 소유권만 변경하고 소유자의 디렉터리 접근을 허용할 수 있습니다. 사용자 지정 이미지나 사용자 재정의에서는 `id`의 실제 값으로 바꾸고 호스트에서 Docker 접근에 필요한 권한으로 실행하십시오.

```sh
docker exec --user 0:0 CONTROLLER_ID sh -c \
  'chown 100:101 /var/lib/kpl/data/runs && chmod u+rwx /var/lib/kpl/data/runs'
```

하위 항목을 재귀적으로 변경하지 않습니다. NAS가 `Operation not permitted`로 거부하면 NAS 자체에서 매핑된 Controller 사용자에 소유권이나 ACL을 적용하십시오. NFS root squashing이나 서버 ACL은 컨테이너 root도 제한할 수 있으므로 export의 사용자 매핑을 확인하십시오. 이후 기존 Run 디렉터리에서 권한 오류가 발생하면 해당 경로의 권한을 별도로 확인하십시오.

일반 Controller 사용자로 파일 생성을 확인한 뒤 **Reconnect archive → Confirm reconnect**를 선택하십시오.

```sh
docker exec CONTROLLER_ID sh -c \
  'archive_probe=$(mktemp /var/lib/kpl/data/runs/.kpl-write-check.XXXXXX) && rm -- "$archive_probe"'
```

확인한 재연결 대상에 식별 파일이 없으면 보관 작업자가 과거 객체를 해시하거나 새 식별자를 받아들이기 전에 임시 파일 생성·쓰기/동기화·이름 변경·삭제를 검사합니다. 검사는 식별자를 발행하거나 결과 데이터를 수정하지 않으며 NAS I/O 중 Controller 저장 잠금을 잡지 않습니다. 권한 오류에는 실제 UID/GID를 즉시 표시합니다. 재마운트·저장소 교체 때도 NAS 소유권·ACL을 유지하십시오. NAS가 거부한 접근 권한을 애플리케이션 스스로 부여할 수는 없습니다. 식별 파일은 보존하며 저장 상태 문구가 축약되어도 마우스를 올리면 재연결 실패와 현재 상태의 전문을 확인할 수 있습니다.

## 검증 범위

`kpl dev test swarm`은 네이티브 Go 명령·생성한 Bash 자동완성·Agent 컨테이너 부트스트랩과 선택적 Make 부트스트랩 회귀를 검사합니다. Docker 응답을 모의하여 비정상 task·이력 부재·소유권 충돌·정리 재시도·재시작 순서를 확인합니다. `kpl dev test linux`는 Docker test stage에서 전체 Go·패치된 PubSub 검사를 실행합니다. 실제 클러스터를 배포하는 검사는 아닙니다. 범위와 의존성은 [개발 검사](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko#컨테이너와-브라우저-회귀-검사)를 참고하십시오.

이전 검증 기록은 별도 Docker 29.7.2 daemon에서 SIGTERM 종료용 Controller·Agent 테스트 서비스로 `remove-node`, `add-node`, 전체 `remove`를 실행했다고 보고합니다. 정상 종료의 `shutdown / PID 0 / exit 0`, 재배치 후 새 task, 최종 stack 서비스 0개, 다른 노드를 제외할 때 영향 없는 실행 중 task ID 유지가 기록되어 있습니다. 원본 실행 산출물은 `kpl-v3` 소스 저장소에 포함되어 있지 않으므로 현재 checkout이나 전체 registry·Peer 실험의 검증 결과가 아닌 과거 보고입니다. 이 기록은 현재 `remove`의 서비스 직접 삭제 방식으로 변경하기 전 보고입니다. 현재 구현을 평가할 때는 위에서 설명한 네이티브 운영 프로그램 테스트를 사용하십시오.

Swarm 사전 검사는 `kpl swarm check`를 사용하십시오. 네이티브 운영 프로그램이 설정을 불러와 배포 검사를 수행합니다. 설정·배치·overlay를 검사하지만 모든 Agent 노드에 커널 규칙을 설치하거나 호스트 간 트래픽을 검증하지는 않습니다. 실제 네트워크 조건은 선택한 Swarm 노드에서 시나리오를 실행해 검증하십시오. 배포 사전 검사나 패키지 테스트만으로 분산 smoke 실험·실제 cross-host VXLAN 통신·처리량 측정을 대체할 수는 없습니다.

최소 두 서버에서 [분산 실험 예제](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/swarm-smoke.yaml)를 실행해 서로 다른 Agent에 ready Peer가 생기는지, 광고 주소가 Peer overlay에 속하는지, publish/deliver가 양쪽 서버에서 발생하는지 확인하십시오. 예제는 boot 1개와 worker 5개를 생성하므로 총 capacity 6 이상이 필요합니다. 그 뒤 목표 Peer 수를 단계적으로 올려 ready 지연·실패율·분배·자원 사용량을 기록하십시오. 네트워크 단절/Agent 재시작 시 stale 제외·잔존 컨테이너 정리와 Prometheus 대상 교체도 확인해야 합니다.

### 2026-09-04 기존 stack 실행 검증

아래 과거 기록은 manager 관리 CLI `scripts/swarm.sh` 추가 전이며 원본 실행 아카이브는 `kpl-v3` 소스 저장소에 포함되어 있지 않습니다. 현재 checkout이나 CLI의 설정·배포·노드 배치·철거 전체 경로를 실제 클러스터에서 검증한 결과는 아닙니다.

검증 환경은 **동일 WSL2 Linux 커널 위의 격리된 Docker 데몬 두 개**입니다. Docker 29.7.2의 manager·worker와 실제 attachable overlay를 구성했습니다. 기존 호스트의 Swarm 상태는 변경하지 않았습니다. 이는 두 데몬 사이의 배치·VXLAN·서비스 탐색 검증이며, 서로 다른 물리 서버의 NIC·MTU·장애·대규모 처리량 검증은 아닙니다. 이미지는 양쪽 데몬에 같은 로컬 이미지를 미리 적재했으며 registry 인증·pull 경로는 별도 검증 대상입니다.

| 항목 | 결과 |
|---|---|
| Linux 코드 검증 | 전체 Go 테스트 통과. 마지막 시간 예산 수정 후 Agent 패키지와 Swarm shell 회귀 테스트 재검증 통과 |
| Swarm 배포 | global Agent 2개, Controller 1개, Prometheus 1개, Grafana 1개 정상 실행. 실제 manager에서 사전 검사 통과 |
| 노드 분배 | capacity 4인 Agent 두 개에 Peer 6개를 3개씩 배치, 모두 ready 및 상호 연결 확인 |
| Peer 주소 | 모든 광고 주소가 Peer overlay IPv4의 TCP 20000 한 개. gateway bridge 주소 미포함 |
| 네트워크·발행 | worker 25ms 지연·2ms jitter·0.5% 손실, 4096-byte payload 50회 발행, 수신 300회(Agent별 150회) |
| 모니터링 | Prometheus의 Agent 대상 2개와 Controller·자기 수집 모두 UP. Grafana 대시보드 UID `kpl-experiments`와 데이터소스 API 연결 OK |
| task 교체 | 이미지 업데이트 후 Node 기반 Agent ID 유지, task IP 변경 및 Prometheus 대상 갱신 확인 |
| 정상 종료 | `run-20260904T040249Z-34d32bbb9559adbba6519a558c6cc107` completed, 양쪽 activeNodes 0, 실제 잔존 Peer 컨테이너 각각 0개 |

위 과거 발행·수신 수는 누적 `kpl_events_total` 기준이며 당시 snapshot 요약은 최근 이벤트 버퍼를 사용했습니다. 현재 v3 실행 요약은 이 버퍼와 독립적으로 누적하며 [실험 지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko)의 정의를 따릅니다. 첫 부하 실행에서 생성·시작 전체의 공유 45초 제한이 Peer를 종료시키는 문제를 발견해 단계별 예산으로 수정한 뒤 위 결과를 확인했습니다.
