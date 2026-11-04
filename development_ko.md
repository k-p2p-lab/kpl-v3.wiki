# 개발 가이드

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/development)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

정식 Go 모듈 경로는 `github.com/k-p2p-lab/kpl-v3`이며 [`go.mod`](https://github.com/k-p2p-lab/kpl-v3/blob/master/go.mod)는 Go 1.25 이상을 요구합니다. 이 문서는 v3 개발 절차를 다룹니다. 프로젝트 목표와 개념 설계는 [프로젝트 개요](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview_ko)와 [공통 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko)을 참고하십시오.

## Linux 빌드와 검증

Go 운영 프로그램의 진입점은 같은 `kpl-v3` 모듈 안의 `cmd/kpl-master`이며 `bin/kpl`로 빌드합니다. 애플리케이션 진입점은 `cmd/kpl`을 유지하고 로컬 런타임 바이너리는 `bin/kpl-runtime`입니다. Controller·Agent·Peer 컨테이너는 계속 런타임 실행 파일을 사용합니다. 운영 프로그램과 런타임 출력 이름을 구분하십시오.

Go 1.25 이상으로 런타임 소스 저장소 루트에서 운영 프로그램을 빌드한 뒤 `bin` 디렉터리를 `PATH`에 추가하십시오.

```sh
go build -o bin/kpl ./cmd/kpl-master
export PATH="$PWD/bin:$PATH"
kpl help
kpl check
```

`--repo DIR` 또는 `KPL_REPO`는 `kpl-v3` checkout을 명시적으로 선택합니다. 생략하면 현재 디렉터리와 상위 디렉터리, 형제 `v3`·`kpl-v3` 디렉터리와 실행 파일 주변을 탐색합니다. 다른 곳에서 운영하려면 `kpl --repo /path/to/kpl-v3 ...`을 사용하십시오. 도움말과 버전 조회는 자격 증명을 읽거나 Docker에 접속하지 않습니다.

운영 프로그램은 설정 처리와 Swarm 조정을 Go로 구현하고 Go·Node.js·Docker를 직접 호출합니다. 일반 명령에는 기존 Makefile이나 manager 셸 진입점이 필요하지 않습니다. v3 소스와 배포 자산은 계속 필요합니다. Dockerfile, stack YAML, 모니터링 설정, 예제와 Agent 컨테이너의 부트스트랩은 운영 진입점이 아닌 애플리케이션 입력입니다.

선택한 v3 checkout에서 `kpl check`를 실행하면 운영 프로그램·런타임 빌드, vet, 운영 프로그램을 포함한 전체 Go·패치된 PubSub 테스트와 UI 테스트를 수행합니다. 이 범위에는 Go·Bash·Node.js가 필요하며 Bash는 생성한 자동완성 함수를 회귀 검사할 때 사용합니다. 더 좁은 범위는 다음 명령으로 선택합니다.

| 명령 | 범위 |
| --- | --- |
| `kpl build` | 운영 프로그램 `bin/kpl`과 런타임 `bin/kpl-runtime` 빌드 |
| `kpl vet` | 모듈 Go 정적 검사 |
| `kpl test go` / `kpl test` | 운영 프로그램을 포함한 모듈 전체 Go 패키지와 패치된 PubSub KPL/Score 테스트 |
| `kpl test swarm` | Docker 응답과 Bash 자동완성을 모의하는 `cmd/kpl-master`·`internal/master` 회귀 검사 |
| `kpl test ui` | Node.js UI 회귀 테스트 |
| `kpl test race` | race 검출기를 사용하는 모듈 Go 패키지 테스트 |
| `kpl test compat` | 보존한 셸·Make 진입점의 명시적 호환 검사. 해당 파일, GNU Make, Bash와 Linux 유틸리티 필요 |

Race 검사는 `check`와 별도로 실행합니다.

```sh
kpl test race
```

Race 명령은 `GORACE=atexit_sleep_ms=0`을 설정합니다. Agent 테스트는 Docker 명령을 모의하기 위해 테스트 실행 파일을 여러 번 자식 프로세스로 실행하므로, 각 자식 프로세스가 종료할 때 race 런타임이 기다리는 시간을 없애며 race 검출은 유지합니다. 네이티브 Swarm 테스트는 실제 Docker daemon에 접속하지 않습니다. 호환 검사는 보존한 진입점을 점검하는 선택적 검사이며 일반 CLI 명령의 의존성이 아닙니다.

실행하지 않고 시나리오를 검증하는 명령은 다음과 같습니다.

```sh
kpl validate --scenario examples/smoke.yaml
```

`--scenario`를 생략하면 선택한 런타임 checkout의 `examples/smoke.yaml`을 사용합니다. 명시한 시나리오 경로는 `--repo`가 아닌 호출 당시 작업 디렉터리를 기준으로 해석합니다. Swarm 명령과 설정 파일 경로는 [명령 진입점](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#공통-명령-진입점)을 참고하십시오.

기존 Make target은 인자 없는 `make`, `make test`를 포함하여 명령 이름을 호환용으로 유지합니다. Make의 build도 새 구조와 같이 운영 프로그램 `bin/kpl`과 런타임 `bin/kpl-runtime`을 생성합니다. 새 CLI 실행에는 Make를 사용하지 않습니다. `make test-swarm`은 기존 셸 구현을 검사하고 `kpl test swarm`은 네이티브 Go 구현을 검사합니다.

## Swarm에서 개발 실험 실행

변경한 이미지를 빌드하고 게시한 뒤 [Swarm 절차](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)로 배포하십시오. Linux 노드 하나로 개발용 Swarm을 구성할 수 있으며 `KPL_MIN_AGENTS=1`과 `deploy --all`을 사용합니다. Agent는 활성 Swarm 노드와 명시적으로 설정한 이미지 및 attachable Peer overlay를 요구합니다. 호스트 간 배치와 연결을 검증할 때에는 최소 두 Agent 노드에서 분산 smoke 시나리오를 실행하십시오.

## 컨테이너와 브라우저 회귀 검사

이미 사용할 수 있는 Linux Docker daemon이 있다면 호스트에 Go를 설치하지 않고 런타임 Docker 테스트 target을 실행합니다.

```sh
kpl test linux
# 런타임 저장소 루트에서 직접 실행하는 동등한 명령입니다.
docker build --target test -t kpl-v3:test .
```

[`Dockerfile`](https://github.com/k-p2p-lab/kpl-v3/blob/master/Dockerfile)의 test stage는 모듈 전체 Go·패치된 PubSub 테스트를 `CGO_ENABLED=0`으로 직접 실행합니다. 생성한 자동완성 회귀에는 Bash를 사용하며 Make나 기존 manager 진입점을 호출하지 않습니다. 운영 프로그램 테스트는 모듈 전체 검사에 포함되며 `kpl test swarm`으로 따로 선택할 수도 있습니다. 이전 진입점과 Agent 부트스트랩의 선택적 검사는 `kpl test compat`로 실행합니다. 별도 컨테이너 두 개를 사용하는 네트워크 조건 테스트는 명시적으로 활성화해야 하며 일반 test 빌드에서는 건너뜁니다. 따라서 이 target만으로 실제 Swarm 배치, 호스트 간 연결, 커널 네트워크 조건 동작을 검증한 것은 아닙니다.

브라우저 로직에는 Docker test target과 별개인 Node.js 회귀 테스트도 있습니다. Node.js가 설치되어 있으면 다음 명령을 실행하십시오.

```sh
kpl test ui
```

## Windows 작업 공간 규칙

Windows에서는 편집과 정적 검사를 수행합니다. Windows 네이티브 `go test`, `go test -c`, 생성된 테스트 실행 파일 또는 이를 호출하는 `kpl test`, `make test` 등의 명령을 실행하지 마십시오. 대화형 방화벽·보안·권한 상승 창이 필요한 명령도 실행하지 않습니다. 실행 검증에는 위의 Linux Docker test target이나 기존의 비대화형 Linux 호스트를 사용하십시오. 둘 다 사용할 수 없으면 정적 검사와 실행 검증 여부를 구분하여 보고합니다.

런타임 이미지는 `CGO_ENABLED=0`으로 빌드합니다. 셸 스크립트, Dockerfile과 Makefile은 [`.gitattributes`](https://github.com/k-p2p-lab/kpl-v3/blob/master/.gitattributes)를 통해 LF 줄바꿈을 유지합니다. 런타임 이미지는 빌드한 애플리케이션과 실행 유틸리티를 포함하며 Go나 Node.js 개발 도구를 포함하지 않습니다.

## 문서 관리

프로젝트·구현 문서는 위키에서 관리합니다. `kpl-v3` 소스 저장소에는 실행 코드·예제·검증 입력을 둡니다. 영어가 기본이며 변경한 안내는 대응하는 `_ko` 페이지에도 반영합니다. 문서 제목과 UI 조작 이름을 구분하고 실제 영어 UI 표시를 유지합니다.

[공통 문서 관리 기준](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko)의 위키 범위·분할·언어 쌍 규칙을 따르고 [문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko)를 최신으로 유지하십시오. v3에서 `experiments`는 실행·복구, `results`는 저장 파일, `monitoring`은 운영 지표·로그, `api`는 HTTP·SSE 계약을 담당합니다. `experiment_metrics`와 `bandwidth`는 수식, `visualization`은 그림 조작의 기준입니다. 정의를 복제하지 않고 기준 문서로 연결합니다.

v2 자료가 나란히 있을 때 분석 소스 목록은 다음과 같이 확인합니다.

```sh
python3 scripts/audit-v2-analysis.py --v2 ../v2
```

이 검사는 v2 분석 필드·소스 hash의 변경을 찾으며 수치 동등성이나 현재 runtime 검증을 증명하지 않습니다. 수행한 검증과 보존된 과거 기록을 구분하고, 문서 수정 때 오류 수정 일지를 별도로 추가하지 않습니다.
