# 개발 가이드

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/development)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

정식 Go 모듈 경로는 `github.com/k-p2p-lab/kpl-v3`이며 [`go.mod`](https://github.com/k-p2p-lab/kpl-v3/blob/master/go.mod)는 소스 저장소 루트에서 Go 1.25 이상으로 실행 파일을 준비합니다. `make`와 `make build`는 `bin/kpl`만 빌드하며 이후 작업은 이 바이너리로 실행합니다:

조사·검토·완료 판단의 프로젝트 원칙은 [개발·검토 철학](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko)을 따릅니다. 이 가이드는 실제 개발 명령과 검증 절차를 관리합니다.

## Linux 빌드와 검증

단일 Go 진입점은 `cmd/kpl-master`이며 `bin/kpl`로 빌드합니다. 같은 실행 파일이 개발·Swarm 운영 명령과 컨테이너 역할인 `controller`, `agent`, `swarm-agent`, `peer`, `resource-monitor`, `network-manager`, `network-gateway`를 처리합니다. 역할별 옵션은 `kpl run ROLE --help`로 확인하십시오. 컨테이너 역할은 플래그만 받으며 예상하지 않은 위치 인자는 시작 전에 거부합니다. 숫자·불리언 환경 기본값이 잘못되어도 도움말은 사용할 수 있으며 명시적 플래그로 해당 기본값을 덮어쓸 수 있습니다. 컨테이너 역할은 소스 checkout 없이 실행합니다.

Go 1.25 이상으로 런타임 소스 저장소 루트에서 운영 프로그램을 빌드한 뒤 `bin` 디렉터리를 `PATH`에 추가하십시오.

```sh
make
export PATH="$PWD/bin:$PATH"
kpl help
kpl dev check
```

`--repo DIR` 또는 `KPL_REPO`는 `kpl-v3` checkout을 명시적으로 선택합니다. 생략하면 현재 디렉터리와 상위 디렉터리, 형제 `v3`·`kpl-v3` 디렉터리와 실행 파일 주변을 탐색합니다. 다른 곳에서 운영하려면 `kpl --repo /path/to/kpl-v3 ...`을 사용하십시오. 도움말과 버전 조회는 자격 증명을 읽거나 Docker에 접속하지 않습니다. 버전·설정 보고의 출력 실패는 0이 아닌 종료 상태로 반환하므로 자동화는 출력을 사용하기 전에 종료 상태를 확인해야 합니다.

CLI는 작업별 명령 그룹을 제공합니다. `dev`는 소스 빌드·검사, `config`는 저장 설정, `image`는 컨테이너 이미지, `swarm`은 클러스터 운영, `scenario`는 입력 검증·출력, `run`은 컨테이너 역할 실행을 담당합니다. 그룹별 도움말은 `kpl help GROUP` 또는 `kpl GROUP --help`로 확인하십시오. 이전 최상위 개발 명령, 평면 Swarm 설정·이미지·노드 명령, Make 형식 별칭과 직접 컨테이너 역할 진입점은 제거했습니다. [명령 진입점](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#공통-명령-진입점)의 그룹 트리가 CLI 기준입니다. Make 자체는 실행 파일만 빌드합니다.

CLI는 설정·Swarm 운영과 시나리오 검증을 Go로 처리합니다. 빌드·검사·이미지 게시에는 소스 checkout과 해당 Go·Node.js·Docker 도구가 필요합니다. Dockerfile, stack YAML과 monitoring 설정은 배포 자산이며 Agent의 task 검색과 시작은 같은 프로세스의 `kpl run swarm-agent`가 처리합니다.

운영 명령이 하위 프로세스의 메타데이터 출력을 수집할 때에는 8 MiB로 제한합니다. 한도를 넘으면 생성 프로세스를 취소하고 부분 메타데이터로 배포를 판단하지 않습니다. 스트리밍하는 빌드·테스트 출력과 `swarm logs`에는 이 수집 한도를 적용하지 않습니다.

`kpl version`은 해당 실행 파일의 릴리스 버전·소스 revision·소스 변경 여부·Go 버전·실행 파일 SHA256을 출력하며 `--json`은 같은 필드를 `cli` 아래에 반환합니다. 빌드 시각을 기록한 경우 `buildTime`도 포함합니다. `kpl config version [--json]`은 Docker 조회 없이 유효 설정의 이미지와 명시적으로 고정한 digest도 출력합니다. 실행 파일·설정 이미지·실행 중 Controller의 구분은 [배포 식별 정보](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#공통-명령-진입점)를 참고하십시오.

선택한 checkout에서 `kpl dev check`는 `bin/kpl`을 다시 빌드한 뒤 vet, 모듈 전체 Go·패치된 PubSub·UI 검사를 실행합니다. Go, Bash, Linux 유틸리티와 Node.js가 필요하며 Make가 있으면 부트스트랩 검사도 실행합니다. 필요한 범위만 선택할 수 있습니다:

| 명령 | 범위 |
| --- | --- |
| `kpl dev build` | `bin/kpl` 다시 빌드 |
| `kpl dev vet` | 모듈 Go 정적 검사 |
| `kpl dev test go` / `kpl dev test` | 운영 프로그램을 포함한 모듈 전체 Go 패키지와 패치된 PubSub KPL/Score 테스트 |
| `kpl dev test swarm` | Docker 응답과 Bash 자동완성을 모의하는 `cmd/kpl-master`·`internal/master` 회귀 검사 |
| `kpl dev test ui` | Node.js UI 회귀 테스트 |
| `kpl dev test race` | race 검출기를 사용하는 모듈 Go 패키지 테스트 |
| `kpl dev test linux` | Docker Linux test target 빌드·검사 |

Race 검사는 `check`와 별도로 실행합니다.

```sh
kpl dev test race
```

모듈 전체 검사는 Docker test target을 포함해 패키지별 300초 제한을 사용합니다. Race 명령은 `GORACE=atexit_sleep_ms=0`과 큰 상태·반복 하위 프로세스 회귀를 위한 패키지별 900초 제한을 설정합니다. 이는 검사 예산이며 실험 timeout이 아닙니다. Agent 검사는 Docker를 모의하려고 테스트 실행 파일을 반복 실행하므로 race 탐지를 유지하면서 자식 프로세스의 종료 지연을 줄입니다. 네이티브 Swarm과 Agent 부트스트랩 검사는 Docker 응답을 모의합니다.

수명 관리 회귀 검사는 취소, 명령 출력 pipe를 보유한 자손, Peer 정리 실패 복구, Agent 데이터 디렉터리의 중복 소유와 재시작 후 수락한 telemetry 재전송을 다룹니다. Run 워커 검사는 실제 OS 자식으로 매 Run 경계의 제거·최종 ACK·비공개 RPC 작업 종료·PID 교체·임시 상태 해제를 확인합니다. 생성 중 자식 종료, 큰 상태의 페이지 전달, 메모리 캐시 없는 과거 요약과 write-ahead journal 복구도 검사합니다. 교차 Run 검사는 새 환경의 500 Peer 목표와 대규모 Run 실패 후의 같은 목표를 비교하며, 100 Peer씩 두 번 교체하는 과정과 배치 위치·seed·수명 샘플·지표·남은 실행 상태를 확인합니다. 목표 Run 실행 중 이전 Run의 늦은 요청·이벤트·heartbeat를 주입하며, 별도 회귀에서 heartbeat 준비 중 회수, 구버전 신원 처리와 대량 과거 보고 재전송을 검사합니다. Linux의 `cmd/kpl-master` 통합 검사는 운영 실행 파일을 빌드하고 로컬 HTTP fixture로 기본 비공개 dispatcher를 실행합니다. Docker·저장소 응답은 모의하므로 통과가 실제 Swarm이나 NAS 동작을 입증하지는 않습니다. [초기화 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko#run별-프로세스-수명)을 참고하십시오.

Linux에서 초기화된 `agent.Server`는 종료할 때까지 데이터 디렉터리를 단독 소유합니다. `Run`은 반환할 때 Server를 닫습니다. `Run` 없이 `agent.New`를 사용하는 호출자는 테스트를 포함하여 작업과 producer가 끝난 뒤 `Close`를 호출해야 하며, 독립 Server에는 서로 다른 임시 데이터 디렉터리를 사용하십시오. 잠금과 배포 순서는 [Agent 저장소 소유권](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#데이터-저장소와-재시작)에 정의합니다. 인스턴스를 겹쳐 실행하려고 `agent.lock`을 제거하지 마십시오.

실행하지 않고 시나리오를 검증하는 명령은 다음과 같습니다.

```sh
kpl scenario validate --scenario examples/smoke.yaml
```

CLI 검증은 Dashboard 검증과 같은 [시나리오 제출 크기 한도](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#시나리오-라이브러리)를 적용합니다. 파일 읽기·파싱·성공 출력 전에 취소를 확인합니다. `scenario show`는 일반 파일의 원문을 스트리밍하며 검증용 크기 한도는 적용하지 않습니다. 파일·출력 취소는 I/O 호출 사이에서 협력적으로 확인하며 이미 막힌 파일시스템 syscall 자체를 중단하지는 않습니다.

`--scenario`를 생략하면 선택한 checkout의 `examples/smoke.yaml`을 검사합니다. 명시한 경로는 호출 위치 기준이며 Go나 소스 checkout 없이 `kpl` 내부에서 파싱합니다. Swarm·설정 경로는 [명령 진입점](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#공통-명령-진입점)을 참고하십시오.

Make는 기본 빌드와 `make build`만 제공합니다. 나머지 작업은 `kpl dev check`, `kpl dev test`, `kpl scenario validate`, `kpl swarm ...`로 실행합니다. 이전 관리 셸 진입점과 호환 검사 모드는 제거했습니다.

## Swarm에서 개발 실험 실행

변경한 이미지를 빌드하고 게시한 뒤 [Swarm 절차](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)로 배포하십시오. Linux 노드 하나로 개발용 Swarm을 구성할 수 있으며 `KPL_MIN_AGENTS=1`과 `deploy --all`을 사용합니다. Agent는 활성 Swarm 노드와 명시적으로 설정한 이미지 및 attachable Peer overlay를 요구합니다. 호스트 간 배치와 연결을 검증할 때에는 최소 두 Agent 노드에서 분산 smoke 시나리오를 실행하십시오.

## 컨테이너와 브라우저 회귀 검사

이미 사용할 수 있는 Linux Docker daemon이 있다면 호스트에 Go를 설치하지 않고 런타임 Docker 테스트 target을 실행합니다.

```sh
kpl dev test linux
# 런타임 저장소 루트에서 직접 실행하는 동등한 명령입니다.
docker build --target test -t kpl-v3:test .
```

[`Dockerfile`](https://github.com/k-p2p-lab/kpl-v3/blob/master/Dockerfile)은 동일한 `cmd/kpl-master` 실행 파일을 이미지에 빌드합니다. Git checkout에서 이미지를 게시하면 실제 빌드 대상 소스의 Git revision·변경 여부·UTC 빌드 시각을 기록합니다. Git이 없는 소스 아카이브에서는 revision 정보를 미확인 상태로 유지합니다. 직접 Docker 빌드할 때에는 `KPL_SOURCE_REVISION`, `KPL_SOURCE_MODIFIED`, `KPL_BUILD_TIME`, `KPL_VERSION` 빌드 인자를 지정할 수 있습니다. 실행 파일 해시와 이미지 digest는 별개입니다.

Test stage는 Bash를 사용하는 자동완성·Agent 부트스트랩 회귀를 포함하여 모듈 전체 Go와 패치된 PubSub 검사를 `CGO_ENABLED=0`으로 직접 실행합니다. `kpl dev test swarm`으로 명령·부트스트랩 검사만 선택할 수 있습니다. 컨테이너 두 개를 사용하는 네트워크 조건 검사는 명시적으로 활성화해야 하며 일반 test 빌드에서는 건너뜁니다. 패키지 검사만으로 실제 Swarm 배치·호스트 간 통신·커널 조건 동작을 검증하지 않습니다.

브라우저 로직에는 Docker test target과 별개인 Node.js 회귀 테스트도 있습니다. Node.js가 설치되어 있으면 다음 명령을 실행하십시오.

```sh
kpl dev test ui
```

## Windows 작업 공간 규칙

Windows에서는 편집과 정적 검사를 수행합니다. Windows 네이티브 `go test`, `go test -c`, 생성된 테스트 실행 파일 또는 이를 호출하는 `kpl dev test` 등의 명령을 실행하지 마십시오. 대화형 방화벽·보안·권한 상승 창이 필요한 명령도 실행하지 않습니다. 실행 검증에는 위의 Linux Docker test target이나 기존의 비대화형 Linux 호스트를 사용하십시오. 둘 다 사용할 수 없으면 정적 검사와 실행 검증 여부를 구분하여 보고합니다.

런타임 이미지는 `CGO_ENABLED=0`으로 빌드합니다. 셸 스크립트, Dockerfile과 Makefile은 [`.gitattributes`](https://github.com/k-p2p-lab/kpl-v3/blob/master/.gitattributes)를 통해 LF 줄바꿈을 유지합니다. 런타임 이미지는 빌드한 애플리케이션과 실행 유틸리티를 포함하며 Go나 Node.js 개발 도구를 포함하지 않습니다.

## 문서 관리

프로젝트·구현 문서는 위키에서 관리합니다. `kpl-v3` 소스 저장소에는 실행 코드·예제·검증 입력을 둡니다. 영어가 기본이며 변경한 안내는 대응하는 `_ko` 페이지에도 반영합니다. 문서 제목과 UI 조작 이름을 구분하고 실제 영어 UI 표시를 유지합니다.

[공통 문서 관리 기준](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko)의 위키 범위·분할·언어 쌍 규칙을 따르고 [문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko)를 최신으로 유지하십시오. v3에서 `experiments`는 실행·복구, `results`는 저장 파일, `monitoring`은 운영 지표·로그, `api`는 HTTP·SSE 계약을 담당합니다. `experiment_metrics`와 `bandwidth`는 수식, `visualization`은 그림 조작의 기준입니다. 정의를 복제하지 않고 기준 문서로 연결합니다.

v2 자료가 나란히 있을 때 분석 소스 목록은 다음과 같이 확인합니다.

```sh
python3 scripts/audit-v2-analysis.py --v2 ../v2
```

이 검사는 v2 분석 필드·소스 hash의 변경을 찾으며 수치 동등성이나 현재 runtime 검증을 증명하지 않습니다. 수행한 검증과 보존된 과거 기록을 구분하고, 문서 수정 때 오류 수정 일지를 별도로 추가하지 않습니다.
