# K-P2PLab v3 구현 아키텍처

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

이 문서는 [공통 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko)의 프로젝트 공통 개념을 현재 v3 구현에 대응시킵니다. `kpl-v3` 소스 저장소에 구현된 실행 컴포넌트, Docker 배치, 통신 경로와 격리 보장을 설명합니다. 프로젝트 목표, 버전에 독립적인 설계 원칙, 연구 배경과 출판물은 이 위키의 별도 페이지에서 관리합니다.

## 아키텍처 개요

![K-P2PLab v3 아키텍처 개요](https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/architecture-v3.png)

영역은 제어·관측·Peer 실행의 책임을 요약합니다. 그림의 Control/P2P network 구분은 개요이며, 실제 overlay 연결과 트래픽 경로는 [Docker 네트워크와 외부 공개 endpoint](#docker-네트워크와-외부-공개-endpoint)를 기준으로 확인하십시오. 원본 PNG도 이 위키에 보관합니다.

## 구성 요소와 통신 도식

```mermaid
flowchart TB
    operator["운영자 브라우저 또는 REST client"]
    subgraph controllerContainer["Controller 컨테이너"]
        dashboard["내장 Dashboard 정적 파일"]
        controller["상주 Controller API, FIFO와 journal"]
        runWorker["Run별 스케줄러·측정 프로세스"]
        analysisWorker["분석·내부 지표 보정·내보내기 프로세스"]
        controller -->|"비공개 IPC"| runWorker
        controller -->|"배타적 입장과 비공개 IPC"| analysisWorker
    end
    subgraph agentHost["각 Agent 호스트: 노드 로컬 Docker Engine"]
        agent["상주 Agent 서비스와 Docker 중개"]
        agentWorker["Run별 Peer 제어 프로세스"]
        agent -->|"비공개 IPC"| agentWorker
        docker["Docker socket"]
        peer["Standalone Peer 컨테이너: libp2p와 선택적 tc"]
    end
    subgraph networkHost["Control manager: 네트워크 컴포넌트"]
        manager["Network manager 서비스"]
        managerDocker["Manager Docker socket"]
        gateway["Standalone HTTP gateway"]
    end
    remote["다른 Agent 호스트의 Peer 컨테이너"]
    prometheus["Prometheus 컨테이너"]
    grafana["Grafana 컨테이너"]
    records[("Controller 데이터: 시나리오와 실행 기록")]
    series[("Prometheus 시계열 볼륨")]
    operator -->|"UI 불러오기"| dashboard
    operator -->|"REST 요청과 SSE 구독"| controller
    controller -->|"생성, 종료, publish"| agent
    agent -->|"등록, heartbeat, event batch"| controller
    agent -->|"컨테이너 생성과 삭제"| docker
    docker -->|"시작과 종료"| peer
    controller -->|"네트워크 준비"| manager
    manager -->|"빈 Peer overlay와 gateway 교체"| managerDocker
    agent -->|"Peer 명령"| gateway
    gateway -->|"HTTP 제어"| peer
    peer -->|"상태, telemetry, discovery, clock"| gateway
    gateway -->|"상태와 telemetry"| agent
    gateway -->|"bootstrap, discovery, clock"| controller
    peer <-->|"직접 libp2p TCP"| remote
    controller -->|"보존"| records
    prometheus -->|"metric scrape와 Agent target 조회"| controller
    prometheus -->|"metric scrape"| agent
    prometheus -->|"sample 보존"| series
    grafana -->|"조회"| prometheus
    operator -->|"모니터링 보기"| grafana
```

화살표는 요청 또는 명령 방향이며 응답은 생략했습니다. libp2p 연결은 양방향입니다. 상자는 실행 배치와 저장소를 나타내며 별도의 Docker 네트워크를 뜻하지 않습니다. 실제 연결 관계는 아래 네트워크 표에서 정의합니다. 단일 노드 Swarm은 모든 컴포넌트를 한 호스트에서 실행하며, 여러 Agent 노드를 선택하면 Peer를 호스트 사이에 분산합니다.

## 컴포넌트

| 컴포넌트 | v3 배치 | 역할 |
|---|---|---|
| **Dashboard** | Controller에 내장되어 Controller가 제공하는 정적 웹 애플리케이션 | 실행 시작과 중지, 저장 시나리오와 결과 관리, 실시간 Agent·Peer·토폴로지·이벤트·요약 표시, 결과별 그래프 이미지와 PNG 다운로드를 담당합니다. |
| **Controller** | 상주 서비스와 단기 자식 프로세스를 포함한 컨테이너 하나. Control 노드에 고정 | 서비스는 API·FIFO·예약·소유권·영구 journal과 결과 게시를 담당합니다. Run마다 새 프로세스가 실행·측정을 담당하고 별도 단기 프로세스가 분석·늦은 보정·내보내기 지표를 계산합니다. |
| **Agent** | 선택한 Swarm 노드마다 상주 서비스와 Run별 자식을 포함한 global-service task 하나 | 서비스는 안정적 신원·heartbeat·용량·Docker 작업·영구 telemetry를 담당합니다. 자식은 해당 Run의 Peer 제어·토폴로지·점수·임시 실행 상태를 소유합니다. |
| **Peer** | 실험 Peer마다 독립된 standalone Docker 컨테이너 하나 | Kademlia와 GossipSub을 포함한 실제 libp2p 애플리케이션을 실행하고, topic 참여와 메시지 송수신, 프로토콜·전달 이벤트와 libp2p 스트림 누적 바이트 보고, 설정된 Linux traffic-control 규칙 적용을 담당합니다. |
| **Network manager / gateway** | Control manager의 Manager 서비스와 standalone gateway | 매 Run 전에 빈 Peer overlay를 교체하고 허용된 Peer HTTP 요청을 고정 제어 서비스로 전달합니다. |
| **Prometheus** | 설정된 Swarm control 노드에 컨테이너 하나 | Controller metric과 조건에 맞는 Agent가 알린 metrics endpoint를 수집하며 저장된 실험 결과와 별도로 시계열을 보존합니다. |
| **Grafana** | 설정된 Swarm control 노드에 컨테이너 하나 | 사전 구성된 data source로 Prometheus를 조회하고 기본 실험 분석 dashboard를 제공합니다. |

Controller, Agent와 Peer 모드는 동일한 `kpl` 이미지의 하위 명령입니다. Swarm Agent는 현재 실행 중인 task의 정확한 로컬 image ID를 확인해 Peer를 생성하므로, mutable tag 때문에 한 배포 안에서 서로 다른 binary가 섞이지 않습니다.

## 제어 및 실험 흐름

1. 운영자가 Dashboard 또는 REST API로 시나리오를 제출합니다. Controller는 실행을 만들고 distribution을 확정하며 action을 스케줄링하고, 여유 용량이 있는 Agent에 새 Peer를 배정합니다.
2. Controller가 선택한 Agent의 비공개 HTTP API를 호출합니다. Agent는 로컬 Docker daemon에 Peer 컨테이너 하나를 만들고, 해당 Peer용으로 생성한 설정을 복사해 시작한 뒤 생명주기 상태를 Controller에 보고합니다.
3. Peer는 Controller에서 bootstrap Peer와 clock sample을 조회합니다. Controller 탐색을 켠 경우에만 Controller에 토픽 후보를 요청합니다. 이후 Kademlia와 GossipSub 트래픽은 Peer 컨테이너 주소 사이에서 직접 이동합니다. 예약된 publish는 Peer가 P2P 메시지를 보내기 전에 `Controller -> Agent -> 대상 Peer` 경로를 거칩니다.
4. 각 Peer는 상태와 batch telemetry를 자신의 Agent에 보냅니다. Agent는 각 source의 session 및 sequence identity를 유지하고 실패한 batch를 순서대로 재시도하며 주기적인 heartbeat를 Controller에 보냅니다. 서로 다른 Peer의 event는 섞일 수 있습니다. Controller는 이 보고를 바탕으로 실시간 토폴로지, 실행 metric, event stream과 보존 결과 파일을 만듭니다.
5. Prometheus는 Controller를 scrape하고 온라인으로 등록되어 유효한 metrics URL을 알린 Agent를 조회합니다. Grafana는 Prometheus를 조회하고, 내장 Dashboard는 Controller API와 live stream을 읽습니다. 저장 결과 ZIP은 Controller 보존 데이터에서 생성되며 Prometheus 시계열 데이터베이스를 포함하지 않습니다.

Phase 실행 전 network manager가 정리된 Peer overlay를 교체하고 Agent가 활성화를 확인합니다. Peer와 제어 서비스 사이의 HTTP는 network gateway를 거치며 실험 P2P 메시지는 Peer 사이에서 직접 전달합니다. [자동 네트워크 초기화](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#automatic-network-initialization)를 참고하십시오.

## Docker 네트워크와 외부 공개 endpoint

제공되는 v3 stack은 세 개의 애플리케이션 네트워크를 사용합니다. 서로 다른 Docker 네트워크이지만 모든 제어 트래픽과 데이터 트래픽이 물리적으로 완전히 분리된 것으로 해석해서는 안 됩니다.

| 네트워크 또는 endpoint 영역 | 연결 컴포넌트 | 트래픽과 공개 범위 |
|---|---|---|
| **Peer 네트워크 (`peers`)** | 모든 Peer와 standalone network gateway | 매 Run 전에 재생성하는 외부 attachable Swarm overlay(`KPL_PEER_NETWORK`)입니다. 컨테이너 포트 20000으로 libp2p TCP를 직접 전달합니다. Peer HTTP 제어·telemetry·bootstrap·시각 요청은 gateway를 통해 제어 서비스로 전달합니다. Peer 포트는 호스트에 공개하지 않습니다. |
| **제어 네트워크 (`control`)** | Controller, Agent, network-manager와 network gateway | Peer overlay를 교체하는 동안 유지하는 stack 범위의 attachable overlay입니다. Controller→Agent 명령과 준비 요청을 전달하며 gateway는 허용한 Peer HTTP 요청만 두 overlay 사이에서 전달합니다. |
| **모니터링 네트워크 (`monitoring`)** | Controller, Agent, resource monitor, Prometheus와 Grafana. Peer는 연결하지 않음 | stack 범위의 Swarm overlay입니다. Prometheus는 여기서 Controller service DNS로 HTTP service discovery를 요청한 뒤, 응답으로 받은 control 노드와 Agent 노드의 공개 metrics 주소를 scrape합니다. 따라서 실제 수집에는 해당 호스트 포트 접근도 필요합니다. Grafana는 이 overlay를 통해 Prometheus에 접근합니다. |
| **운영자 endpoint** | 브라우저 또는 API client에서 control 호스트로 연결 | Controller/Dashboard 8080, Prometheus 9090과 Grafana 3000이 운영자용 endpoint입니다. Swarm은 설정된 control 노드에 host mode로 publish합니다. Swarm에서 Agent metric은 기본적으로 host port 9091을 사용하며 Agent 제어 API는 비공개로 유지합니다. |

Docker Swarm 자체의 manager 및 node 제어 영역은 서비스를 배포하는 인프라입니다. v3는 각 실험 Peer를 Swarm service로 생성하지 않으며, Agent가 자신의 노드에 standalone 컨테이너로 생성합니다. 따라서 Swarm은 실행 중인 Peer를 다른 호스트로 옮기거나 자동으로 재스케줄링하지 않습니다.

## Peer별 격리와 네트워크 동작

각 Peer는 독립된 컨테이너와 Linux network namespace를 갖습니다. Agent는 활성 Swarm 노드를 요구하며 명시적으로 설정한 attachable Swarm overlay에만 Peer를 생성합니다. host network, bridge network와 attach 불가능한 overlay는 거부합니다. Peer 컨테이너에는 Docker socket, host bind mount 또는 published host port가 제공되지 않습니다. 모든 Linux capability를 제거하고 `no-new-privileges`를 활성화하며, 네트워크 조건을 설치할 Peer에만 `NET_ADMIN`을 추가합니다. Peer는 privileged 컨테이너가 아닙니다.

Peer는 P2P 연결을 열기 전에 자기 namespace 안에서 `tc` 규칙을 적용합니다. 지원하는 송신 조건은 delay, jitter, loss, duplication, corruption, reordering, netem rate 제한과 선택적인 TBF shaping입니다. 기본 `scope: p2p`에서는 TCP 20000만 대상으로 삼으므로 Peer HTTP 제어 및 telemetry 경로는 impairment를 우회합니다. `scope: all`에서는 loopback을 제외한 interface 전체에 적용되어 실험의 일부로 제어와 telemetry도 지연하거나 손실시킬 수 있습니다.

이 경계 덕분에 한 Peer의 traffic-control 규칙이 다른 Peer나 호스트 interface를 변경하지 않습니다. 다만 이는 process 및 network 격리이며 전용 hardware 또는 multi-tenant 보안 경계는 아닙니다. 같은 서버의 Peer는 host kernel, CPU, memory, storage, Docker daemon과 underlay 경로를 공유합니다. 기본 구성은 Peer마다 전용 CPU나 memory 제한을 설정하지 않습니다. Docker socket 접근은 넓은 노드 제어 권한을 주므로 Agent, network-manager, resource monitor는 신뢰하는 관리 컴포넌트입니다. Controller, Peer와 network gateway에는 Docker socket이 없습니다.

## Swarm 배치

단일 노드 Swarm도 다중 호스트 배포와 같은 stack과 overlay를 사용합니다. 이 구성에서는 `deploy --all`로 manager를 Agent 노드로 선택하고 `KPL_MIN_AGENTS=1`을 설정합니다.

`stack.swarm.yaml`은 Controller, network-manager, Prometheus와 Grafana replica를 각각 하나씩 `KPL_CONTROL_NODE_ID`가 가리키는 control manager에 배치합니다. Agent는 `kpl swarm`에서 선택한 노드로 제한한 global service입니다. 각 Agent는 자기 노드의 Docker daemon만 제어하고, Controller는 등록된 Agent의 가용 수용 용량에 따라 새 Peer를 분산합니다. Agent를 추가해도 기존 Peer를 재배치하지 않습니다. Agent 노드를 제거하면 그 Agent의 Peer도 중지되므로 [Swarm 배포 가이드](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)의 cleanup 절차를 따라야 합니다.

실험 overlay는 호스트 사이의 Peer 주소 연결성을 제공하지만 실제 지연과 손실에는 서버의 물리 네트워크와 Swarm VXLAN 경로도 포함됩니다. 호스트 시각 동기화와 underlay 용량은 별도의 배포 책임입니다.

## 관측 및 보존 경계

Dashboard는 Controller의 최신 상태와 이벤트를 표시합니다. Controller는 각 실행의 `scenario.yaml`, `experiment.json`과 수락한 전체 `events.jsonl`을 자신의 data volume에 저장합니다. 다운로드 시점에는 snapshot 경계를 고정하고 그 보존 prefix에서 ZIP용 `metrics.json`과 `export.json`을 계산합니다. Prometheus는 별도 volume에 scrape 기반 시계열을 저장하고 Grafana도 설정과 dashboard 상태를 별도로 저장합니다. Prometheus는 Peer별 exporter를 scrape하지 않으며 현재 Agent collector는 Peer별 CPU 또는 memory 사용량을 제공하지 않습니다. 결과 ZIP은 이식 가능한 실험 기록이며 Prometheus 또는 Grafana의 backup은 아닙니다.

Metric과 토폴로지는 수신된 보고를 바탕으로 한 관측 결과입니다. 오래되거나 연결할 수 없는 Agent, telemetry queue 손실, `scope: all` impairment, scrape 시점 또는 강제 종료 때문에 P2P 트래픽이 일부 발생했더라도 control plane의 관측량이 줄어들 수 있습니다. Metric 정의는 [실험 지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko), 수집 한계는 [모니터링](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko)과 [저장 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko), 그래프 의미는 [토폴로지](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko)를 참고하십시오.

Controller는 실행 중 그룹별 토폴로지·점수 요약을 `observations.jsonl`로 주기적으로 저장합니다. 신선한 Peer 보고에서 확인한 transport·Kademlia·GossipSub 간선과 노드도 함께 저장하여 백그라운드 분석에서 그래프 지표를 계산합니다. 평가자별 개별 점수는 보존하지 않습니다. 대역폭 표본은 이벤트로 저장하며 수신 기간의 대상 선정과 독립적으로 재계산합니다. [Bandwidth 측정](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth_ko)을 참고하십시오. 내장 Dashboard의 [저장 결과 시각화](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko)는 저장된 이벤트·관측치를 분석 API로 조회해 실행별 분포와 시계열을 표시하고 여러 실행을 비교합니다. Prometheus 보존 시계열과 독립적으로 동작합니다.

Controller의 백그라운드 분석은 저장한 이벤트·관측 파일의 경계를 잡아 계산하고 작업 상태·완료 분석·비교용 요약을 같은 데이터 디렉터리에 보존합니다. 재시작은 완료 분석을 유지하지만 실험 실행이나 미완료 계산을 자동 재개하지 않습니다. 브라우저는 완료 JSON에서 PNG·CSV와 비교 그림을 생성하며 창을 닫아도 접수된 서버 계산은 계속됩니다. [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석), [보존 파일](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#분석-파일과-이미지-보존), [시각화 사용법](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko)에서 각각의 계약을 설명합니다.

분석 기능을 알리는 활성 Agent가 자동으로 결과 계산 슬롯을 제공합니다. 공통 FIFO의 맨 앞에 도달한 연속 개별·배치 분석을 Agent의 물리 호스트별 하나와 Controller의 로컬 슬롯 하나에서 병렬로 실행합니다. Controller가 원본 경계를 고정하고 각 단기 분석 프로세스로 파일을 스트리밍한 뒤 검증한 산출물을 게시합니다. 후속 실험이나 호스트 작업은 실행 중인 분석 묶음과 자원 정리가 끝나기를 기다립니다. Run 실행·최종 telemetry·자동 지표 계산은 실험 수명에 포함합니다. [Agent 분석](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#agent-분석)을 참고하십시오.

로컬·Agent 계산 자식 프로세스는 공통 `KPL_ANALYSIS_CPUS` 실행 수 상한과 `KPL_ANALYSIS_MEMORY_MIB` Go GC 메모리 목표를 전달받습니다. CPU 기본값은 4이며 해당 자식 프로세스에서 사용 가능한 용량으로 제한합니다. 메모리 목표 기본값은 4096 MiB이며 컨테이너 RSS 제한은 아닙니다. 이벤트·관측 JSON 해석과 그래프 계산은 실제 실행 수에 맞춰 병렬 수행합니다. 작은 입력과 단일 실행 환경은 순차 경로를 사용합니다. 로그 스캐너는 최대 1 MiB 블록을 읽어 사설 원본 읽기·진행 보고 RPC 호출 횟수를 줄이며 작은 파일은 작은 버퍼를 유지합니다. 원본 읽기와 진행 보고는 순차로 유지하고, 해석한 행은 원래 파일 순서대로 집계합니다. 행 경계에서 취소되면 직렬 스캐너와 같이 뒤쪽 행의 해석 오류보다 취소를 우선하고, 마지막 저장소 읽기 오류는 계속 드러냅니다. 원본 읽기를 시작하기 전에 이미 취소된 분석은 새 읽기를 시작하지 않습니다. 독립적인 메시지 연구 계산은 제한된 배치에서 병렬 수행한 뒤 원래의 정렬된 메시지 순서대로 합치며, 수신 그룹 집계도 기존 메시지 순서를 유지합니다. Topic·Node별 참여 기간은 반개구간 색인으로 조회하고 그래프 정리는 Node·Topic 및 인접 간선 색인을 사용합니다. 순서가 필요한 이벤트 집계, 최종 병합과 직렬화에는 순차 작업이 남아 있으므로 CPU 할당을 늘려도 모든 단계의 CPU 사용량이 같은 비율로 늘어나지는 않습니다. 중복 처리, 누적 대역폭의 차이 계산, 점수 타임라인과 오류 행 번호를 유지하면서 독립적인 계산에 여러 CPU를 사용할 수 있습니다. 대기 배치는 바이트와 행 수로 제한하며, 이 한도가 전체 분석 결과나 그래프의 메모리까지 제한하지는 않습니다. 취소·실패 시 모든 계산 워커가 종료된 뒤 입력을 해제합니다. 과학적 분석 정의, 공통 큐와 원본 전송 한도는 유지합니다.

배치 분석은 NAS 원본 저장소와 독립적인 Controller 로컬 `analysis-run-cache/<run-id>/`에 Run별 파생 결과를 보존합니다. 체크섬 계산과 동기화를 마친 두 payload 슬롯 중 하나를 원자적 인덱스로 선택합니다. 기존 완료 배치 산출물에서 항목을 구성할 수 있으며 구성 확장 시 revision이 정확히 같고 호환되는 확정 결과를 재사용하여 새 Run이나 무효화된 Run의 원본만 읽습니다. 워커 bootstrap에는 캐시 내용 전체 대신 크기가 제한된 캐시 파일 descriptor를 전달하므로 재사용 Run의 원본 NAS 읽기·원시 로그 전송이 필요하지 않습니다. Run별 분석 경계·research overview는 보존하고 Controller는 원본·구성 식별자를 다시 확인하며 신뢰성과 전체 집계를 갱신합니다.

명시적 refresh는 Run별 캐시를 건너뜁니다. 분석 정의·버전 변경, 미성숙 publication window, 원본 revision 변경, 손상, 64 MiB 항목 한도 초과는 원본 분석으로 처리합니다. 기존 배치 전체 표본 해시 재사용 규칙은 별도로 유지합니다. 캐시는 원본 측정을 대체하거나 다시 쓰지 않으며 Run 삭제와 함께 정리하고 없으면 재구성할 수 있습니다. 개별 full 분석 산출물을 자동으로 캐시로 변환하지는 않습니다. 원격 캐시 입력 descriptor는 전송 프로토콜 2를 사용하므로 분석 전 Controller와 Agent 이미지를 함께 갱신합니다. 계산 버전은 [분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)에서 관리합니다.

Controller 로컬 분석과 Agent 분석은 모두 크기가 제한된 순차 원본 앞읽기 큐를 사용합니다. 로컬 분석에서는 Controller supervisor가 고정한 로컬 디스크·NAS 입력의 다음 블록을 읽고, 원격 분석에서는 Agent supervisor가 Controller를 통해 다음 블록을 받습니다. 현재 블록을 해석하는 동안 다음 블록을 받아두고 큐가 가득 차면 추가 읽기를 기다립니다. `KPL_ANALYSIS_PREFETCH_MIB`는 분석 작업별 원본 큐 크기이며 기본값 64 MiB, 범위 1~1024입니다. 보관 중인 현재 블록과 수신 중인 블록도 한도에 포함하며, 해석한 객체·집계·그래프의 메모리는 별도입니다. 공통 큐에서 분석 작업이 시작된 뒤 앞읽기를 시작하며, 계산 전에 원본 파일 전체를 복사할 필요는 없습니다. 원본 블록 읽기는 Controller의 저장소 슬롯 두 개를 공유합니다. 슬롯은 각 블록을 저장소에서 읽는 동안만 점유하고 큐 공간이나 전송 속도 제한으로 기다리기 전에 반환합니다. 원본·산출물 전송 상한의 기본값인 32 MiB/s는 원격 작업별로 적용하며 Controller 로컬 저장소 읽기에는 적용하지 않습니다. Agent는 NAS 결과를 Controller를 통해 읽으므로 병렬 워커도 NAS와 Controller 네트워크 용량을 공유합니다. 취소·오류 시 앞읽기를 종료하고 모든 읽기가 끝난 뒤 원본 핸들·핀과 분석 슬롯을 해제합니다. 이미 진행 중인 저장소 읽기는 완료한 뒤 해당 자원을 회수합니다.

설계 검토에서는 계산 병렬성을 유지하면서 전역 전송 예산과 청크 간 공정 배분을 추가하는 방안을 고려할 수 있습니다. 작업 하나에 전송을 독점시키면 원본에 의존하는 계산도 직렬화되고 다른 워커가 대기할 수 있습니다. 처리량 비교를 실측하지 않았으므로 성능 향상을 보장하지 않습니다. 전송 동시성을 바꾸기 전에 전체 완료 시간과 NAS·Controller 네트워크·CPU 사용량을 함께 평가해야 합니다.

## 지원 배포 경계

운영 대상은 Linux의 rootful Docker Engine입니다. Peer별 네트워크 조건은 Linux network namespace, `tc`, `NET_ADMIN`과 필요한 qdisc module에 의존합니다. 호스트 준비, 배치와 overlay 요구사항, Agent metric 접근, 저장소 및 cleanup은 [Swarm 배포 가이드](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)를 참고하십시오.

<a id="제안하는-run별-프로세스-수명"></a>

## Run별 프로세스 수명

초기화 단위는 배치의 각 회차를 포함한 개별 Run입니다. 새 Run은 Peer 제거, 수신 확인된 최종 telemetry 전달, 워커 프로세스 회수까지 끝낸 뒤 다음 Run을 시작합니다. 자연 종료한 단일 Run에도 적용합니다. 과거 `retained` 결과는 계속 읽고 복구할 수 있습니다.

```mermaid
flowchart TB
    subgraph control["Controller 컨테이너"]
        main["상주 서비스: API, 세션, 큐, journal, 아카이브"]
        run["Run마다 새 OS 프로세스: 스케줄러와 측정 상태"]
        analysis["분석·Run 지표 보정마다 새 OS 프로세스"]
        main -->|"비공개 IPC와 저장 완료한 원본 위치"| run
        main -->|"배타적 입장"| analysis
        run -->|"제한된 크기의 진행·요약 snapshot"| main
    end
    subgraph host["참여하는 각 Agent 컨테이너"]
        agent["상주 서비스: 신원, heartbeat, spool, fence, Docker 중개"]
        worker["Run마다 새 OS 프로세스: Peer 제어와 임시 상태"]
        agent -->|"비공개 IPC"| worker
        worker -->|"검증할 작업 요청"| agent
    end
    main -->|"Run 소유권, 제어, 최종 drain"| agent
    agent -->|"영구 저장하는 이벤트 전달"| main
    agent -->|"생성·제거 확인"| peers["Standalone Peer 컨테이너"]
```

각 자식은 부모가 현재 실행 중인 `bin/kpl` 빌드의 비공개 런타임 역할을 실행합니다. 상속한 pipe에서 버전·빌드와 새 워커 epoch를 확인합니다. Controller–Agent HTTP 기능 협상은 별개이며 참여 Agent는 `runProcesses: true`를 알립니다. 미지원 Agent에서는 새 실험을 시작하지 않습니다. 별도 바이너리, 공개 워커 endpoint나 로컬 실행 backend를 추가하지 않습니다. 각 OS 프로세스는 Go heap과 프로세스가 소유한 파일 디스크립터를 분리합니다.

| 상주 프로세스가 소유할 상태 | Run 워커와 함께 폐기할 상태 |
| --- | --- |
| Controller 인증, Dashboard/SSE, Agent 등록부, FIFO·배치 접수, 결과 소유권, 세대 fence와 정리 의무 | 시나리오 실행, phase/jobs, RNG 상태, 타이머, 전체 수신·세션·중복 인덱스와 실시간 측정 재구성 |
| Controller 로컬 journal·영구 수신 확인, 원본 revision, 아카이브, 결과 원자 게시와 작은 요약 캐시 | Run별 계산 버퍼와 큰 관측·토폴로지 snapshot; 예약 분석은 별도 단기 워커 사용 |
| Agent ID·`StartedAt`, 등록·heartbeat, 용량 설정, 영구 생성 intent·영수증, 컨테이너 소유권과 확인된 용량 반환 | Run별 Peer 제어, 토폴로지·점수 snapshot, 타이머, context와 transport |
| Agent telemetry spool, 전송 중·종료 근거, Controller 수신 확인, 이력·fence, 인증과 호스트 reboot 상태 | 별도 워커 instance·epoch로 식별하는 임시 실행 상태 |

운영 telemetry 수신 경로는 메인 서비스에 과학적 수신 인덱스를 만들지 않고 journal을 저장하고 중복을 제거합니다. Run 프로세스가 저장 완료한 원본 구간을 읽고 작은 요약을 반환합니다. 전체 분석과 그래프 배열은 계산 프로세스에 두고 고정한 임시 파일로 나누어 전송합니다. Agent 메인 서비스는 간결한 소유권 영수증을 유지하며 큰 Peer snapshot은 자식이 소유합니다. Docker 변경은 상주 소유자가 중개하여 생성 도중 중단되어도 실제 결과를 확인할 때까지 intent와 예약 용량을 유지합니다. 데이터 디렉터리 잠금과 Agent 전체 시작 복구는 상주 서비스가 계속 소유합니다.

Peer 생성은 daemon 요청이 시작됐을 가능성을 기록하고, 확인 응답으로 받은 container ID를 설정 복사·시작 전에 영구 저장합니다. CLI 연결이 끊기거나 입장 기한이 지나도 daemon 작업이 남을 수 있으므로 시도 이름이 보이지 않는다는 사실만으로 정리를 확정하지 않습니다. 복구는 정확한 시도 이름과 소유권 label을 확인하고 전체 container ID를 영구 저장한 뒤 해당 ID 제거를 확인해야 용량을 반환합니다. 시작 시 bulk 정리가 이 증거를 먼저 지우지 않도록 생성 intent를 먼저 복구합니다. 결과를 계속 관측할 수 없는 요청은 정리 의무를 유지하고 정확한 미확인 시도를 알리며, 준비만 하고 전송하지 않은 요청은 컨테이너 조회 없이 마무리할 수 있습니다.

종료와 제거를 확인한 비활성 과거 Run의 Peer 보고는 Controller 로컬 `node-history.db`에 원자적으로 저장하며, 실행 자원 회수 표식이 없는 이전 Run도 포함합니다. 원래 필드와 모니터링 라벨별 집계는 유지하고 과거 Node 전체를 제어 경로의 맵에 계속 적재하지 않습니다. 현재 Run과 제거를 확인하지 못한 기록은 실시간 인벤토리에 유지합니다. 명시적 REST 인벤토리는 제한된 크기의 과거 페이지와 현재 인벤토리를 병합하며 HTTP 출력 전에 디스크 트랜잭션을 해제합니다. 개별 종료 기록만으로 Run 전체의 drain이나 워커 회수를 확인한 것으로 간주하지 않습니다. 이미 종료를 기록한 ID는 늦게 도착한 실행 중 보고로 되살리지 않습니다. heartbeat는 디스크 I/O 후 실시간 상태를 바꾸기 전에 회수 revision을 다시 확인하므로, 회수 전에 준비한 보고가 완료된 Run을 다시 채우지 못합니다. 회수된 Run의 늦은 실행 중 보고는 Node 기록을 만들지 않으며, 새로운 Agent 물리 점유 보고와 기존 미확인 정리 의무는 유지합니다.

생성 권한은 broker 소유 lease로 예약한 Agent 인스턴스와 정확한 요청에 고정합니다. 첫 HTTP 전송 전에 Agent를 사용할 수 없게 되면 안전한 입장 유예로 처리합니다. 전송 가능성이 생긴 뒤의 통신·비공개 IPC 실패는 생성 불확실성과 해당 용량 의무를 유지합니다. 최초 확인 응답이 도착하기 전에 heartbeat가 예약을 소모할 수 있으므로, 복구는 이미 전송한 동일 lease·요청·Agent 인스턴스·세대·관측 Peer 신원이 일치할 때만 허용합니다. 예약하지 않았던 생성을 새로 허용하지 않습니다. Run 초기화를 검증한 뒤에는 해당 Run의 동일 Agent 인스턴스에 귀속된 입장 재시도 힌트만 해제하며, 세대 fence·미확인 생성·다른 Run의 힌트는 유지합니다. Agent가 계속 바쁘면 다음 Run의 첫 요청에서도 기존 입장 전 거부 응답을 반환할 수 있습니다.

부모는 마무리 과정 내내 telemetry 수신을 유지하고 수락한 batch마다 fsync한 뒤 수신 확인을 보냅니다. 정상 전환 순서는 발행·job 중지 → 추가 생성 차단 → 해당 Run의 모든 컨테이너 제거 확인 → Agent 최종 drain 확인 → 저장 완료한 journal 경계 고정 → 그 경계까지 계산하고 요약 원자 게시 → 모든 Run 워커 종료와 `Wait` 확인 → 다음 Run 실행입니다. 이 과정에서도 큐 예약 요청은 계속 접수합니다. 자식 종료만으로 컨테이너 제거나 로그 전달을 보증하지 않습니다. 실행 중인 실험·Agent Run 워커가 비정상 종료되면 해당 Run을 실패로 남기고 부모가 정리·전달 의무를 보존하며 이전 epoch의 명령을 거절합니다. 복구 확인 전까지 후속 실행을 막고, 시간에 민감한 실험을 자식 재생성만으로 투명하게 재실행하지 않습니다. 분석·보정 워커의 비정상 종료는 해당 계산을 실패로 남기되 원래 Run 상태와 이전 완료 산출물을 보존합니다. 영구 부모 프로세스는 정상 실행 후에도 같은 절대 마무리 기한을 감시합니다. 최종 계산과 프로세스 종료는 진행 보고마다 기한을 연장하지 않고 그 기한의 남은 예산 안에서 수행합니다. 계산 시간 초과는 명시적인 미전달 이벤트 보고와 구분합니다.

비공개 IPC는 protocol·build·워커 epoch·Run과 작업 식별자를 확인하고 수명 관리 요청에는 기존 execution·generation fence도 적용합니다. 프로토콜 **2**는 JSON 제어 메타데이터와 원본·산출물 바이트를 같은 제한 크기 프레임으로 전달하여 분석 데이터의 base64 인코딩을 생략합니다. 원시 payload는 1 MiB, 합산 프레임은 16 MiB, 쓰기 대기열은 32 MiB로 제한하며 기존 제어 우선순위와 취소 제한을 유지합니다. 전송 대기 프레임은 호출자 취소를 포함해 입력 바이트의 복사본을 소유합니다. 부모의 수신 확인은 영구 저장한 원본 위치를 기준으로 합니다. 요약에는 적용한 원본 revision·offset과 관측 시각을 포함합니다. Dashboard와 Prometheus는 Run을 동기 재계산하지 않고 작은 요약을 사용합니다. 워커에 명령행 인자나 상속 환경변수로 계정 자격 증명을 전달하지 않습니다. 초기화 중 취소는 연결의 확인된 종료 상태를 따르며, 애플리케이션 초기화 실패와 프로토콜 오류는 실패로 유지합니다. 성공한 워커 `Wait`는 OS 회수와 비공개 RPC handler·reader·writer의 작업 종료를 모두 요구합니다. 부모 쪽 I/O callback이 멈춰 있으면 자식이 사라져도 정리 장벽을 유지합니다. `Process.Done`에 도달하지 않은 journal 워커의 원본 FD와 삭제 방지 lease는 기존 미회수 워커 소유자가 유지합니다. OS와 부모 RPC의 작업 종료를 확인한 뒤 snapshot을 닫고 실제 close가 끝나야 해당 워커의 장벽을 해제합니다. 회수 대기 중 추가된 다른 워커는 보존합니다. 잠금 대기를 취소해도 이미 시작한 파일시스템 작업을 강제 취소하지는 않습니다. 이 프로세스 내부 프로토콜은 원격 분석 전송 프로토콜 2와 별개입니다. Controller·Agent 이미지를 함께 갱신하며 계산 버전은 [분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)에서 관리합니다.

여러 이전 Run을 함께 복구할 때 Controller는 개별 Agent 초기화를 요청하기 전에 모든 Run에 fence를 적용합니다. 뒤 Run이 Agent의 공유 상태나 네트워크 연결을 소유할 수 있으므로, 한 Run의 초기화가 대기 중이어도 fence에 성공한 다른 Run의 drain을 각각 시도합니다. 오류는 합쳐 반환하며 하나라도 증명이 실패하면 다음 실행과 runtime 회수를 차단합니다. 엄격한 drain에 성공한 Run의 전달 의무 해소는 유지합니다. Agent 초기화 대기 중 종료 인벤토리 수신 확인은 heartbeat를 연속 전송하지 않고 100ms 간격으로 재시도합니다.

Agent 초기화는 아직 수신 확인되지 않았고 제거가 확인된 종료 Peer의 간결한 partial 보고를 과거 이력 재전송과 독립적으로 보냅니다. 등록과 현재 인벤토리의 수신 확인은 계속 직렬화하며, 응답 시 Peer 상태·관측 시각·정리 완료 조건이 일치해야 확인으로 반영합니다. 과거 이력은 전송자 하나가 이 직렬화 구간 밖에서 디스크 읽기와 HTTP 전송을 수행합니다. 실패한 페이지는 보존하고 재등록 시 재전송 세대를 교체하며, 늦은 응답이 새 커서나 더 최신의 용량 revision을 덮어쓰지 못하게 합니다. 소비한 전체 snapshot의 임시 Run view는 과거 이력 전송을 기다리기 전에 해제합니다. 초기화 성공에는 계속 최종 telemetry 전달·컨테이너 제거 확인·Run 프로세스 회수가 필요합니다.

Agent Run 자식은 Peer 제어에 가상 origin인 `http://peer-control.invalid`를 사용하며, 비공개 transport로 Node ID와 논리 작업 경로 `/publish`·`/profile`·`/topology`·`/mesh-freeze`만 전달합니다. 부모는 Run 소유권·워커 epoch·준비 상태·generation fence를 확인한 뒤 자신이 보관한 실제 Peer 제어 base에 작업 경로를 붙입니다. 이 base에는 `/peers/<IP>`와 같은 overlay gateway 경로가 포함될 수 있습니다. Peer 인증은 부모가 담당합니다. 직접 연결과 gateway 연결에 같은 작업 허용 목록을 적용하며, 자식이 임의 목적지를 선택하거나 gateway 경로를 중복해서 전달하지 않습니다.

Peer 배치는 Controller 상태 잠금 안에서 후보 snapshot을 만들고, 잠금을 해제한 뒤 자식 RNG와 통신하며, 확정 전에 선택된 Agent 인스턴스·용량·생성 소유권을 다시 확인합니다. 동시에 진행한 다른 요청의 전송된 lease나 생성 불확실성은 보존합니다. 용량 예약과 broker 생성 권한은 같은 상태 잠금 안에서 게시합니다. generation fence나 broker 종료 시 전송되지 않았거나 명시적으로 거절된 요청의 일치하는 예약을 회수할 수 있습니다. 생성 가능성이 있는 요청은 자식의 후속 보고가 유실돼도 원래 Agent 신원과 독립적인 부모 정리 의무를 보존하며 기존 Agent fence·인스턴스 증명으로 해소합니다. 인벤토리 동기화에서는 취소 가능한 reader와 다른 동기화 소유자가 같은 대기열을 사용하므로, 연속 writer가 snapshot을 무기한 뒤로 미루지 못합니다. 로컬 journal 저장과 메타데이터 쓰기도 FIFO 직렬화를 공유합니다. 저장 시작 전 대기를 취소하면 재시도 의무를 보존하며 시도하지 않은 쓰기를 데이터 손상으로 기록하지 않습니다.

Peer 생성 전 소유권 기록은 저장 진입을 기다리는 동안 생성 요청과 비공개 callback의 취소를 따릅니다. 진입 전 취소되면 생성 요청을 보내거나 배치 소유자를 추가하지 않습니다. 정리 소유권 기록을 영구 저장한 뒤에는 호출자가 취소돼도 진행 중인 메타데이터 저장을 버리거나 그 작업의 워커 회수 장벽을 해제하지 않습니다.

Controller 인벤토리는 하나의 임시 snapshot lease와 바이트 크기를 제한한 페이지를 사용하므로 IPC frame보다 큰 Node·점수 상태도 전체 필드를 유지합니다. 마지막 페이지 전까지는 페이지를 보낼 때마다 다음 커서를 요청할 수 있는 15초가 주어집니다. 전송이 완료되거나 취소되거나 커서가 만료되면 스냅샷을 해제합니다. 첫 인벤토리는 전체를 전달하고 이후에는 마지막 적용에 성공한 revision 이후 교체된 Node만 전달하며, Agent와 실험 정보는 항상 전체를 전달합니다. 내용이 완전히 같은 제거 확인 종료 보고는 기존 관측 시각과 Node revision을 유지하며, 실제 payload 변경이나 미확인 정리는 인벤토리에 계속 반영합니다. Node를 삭제하면 전체 인벤토리를 다시 동기화합니다. 페이지 전송이 실패하거나 revision이 일치하지 않으면 자식의 인벤토리와 revision을 모두 유지하므로, 바뀌지 않은 종료 이력을 반복해서 직렬화하거나 디코딩하지 않습니다. 직렬화한 관측은 512 KiB 청크로 보내며 Run·epoch·길이·SHA256을 확인합니다. 전체 전송 상한은 30초이고 더 짧은 호출자 기한을 우선합니다. 부모는 완료한 임시 파일을 저장 잠금 안에서 관측 로그로 나누어 복사합니다. 반환된 실패는 부분 append를 되돌리거나 rollback 오류를 보존합니다. 부모 프로세스·전원 손실까지 관측 append를 완전히 원자적으로 만드는 것으로 기존 보장 범위를 확대하지는 않습니다.

Run 지표는 Run 수명 관리의 일부로 자동 계산합니다. 검증한 이벤트 입력이 같으면 메타데이터만 갱신해도 기존 완료 요약을 유지합니다. 늦게 도착한 유효 이벤트는 원래 Run에 저장합니다. 반복 회차 사이를 포함한 안전한 Run 경계에서는 기존 실험 슬롯이 자신이 소유한 Run에서 이미 처리 시점이 된 보정만 처리합니다. 유한한 목록을 한 번 확정하며 미래 도달 기한을 기다리거나 무관한 과거 Run을 처리하지 않습니다. 별도 `Refresh run metrics` 큐 항목을 만들거나 실행 중 실험을 중단하지 않습니다.

과거 보정은 큐가 비어 있을 때만 수행합니다. 새 FIFO 작업을 접수하면 진행 중인 유휴 보정을 취소한 뒤 계산 프로세스·원본 reader·비공개 RPC가 회수될 때까지 입장 장벽을 유지합니다. 새 작업은 과거 계산이 완료되거나 원래 제한시간이 끝나기를 기다리지 않습니다. 중단·실패한 보정은 이전 요약과 재시도 의무를 유지하며 Run별 유휴 재시도 간격은 해당 시도가 끝난 시점부터 최소 30초입니다. 프로세스 회수가 확인되지 않으면 다음 Run을 계속 차단합니다. 메인 서비스의 HTTP·metrics handler에서 과거의 큰 accumulator를 다시 만들지 않습니다.

실행 자원 초기화는 살아 있는 Run Peer, 생성 결과 미확인, 예약 용량, 미전달 Run telemetry, 미회수 워커, 실행 중 RPC callback과 살아 있는 워커 메모리의 전체 임시 계산 인덱스가 없는 상태입니다. 영구 결과·소유권·fence와 간결한 과거 요약은 보존합니다. Metrics 카드는 유지하며 실시간 실험 값은 초기화하고 완료 측정은 저장 결과와 모니터링 이력에 남깁니다. 근거가 없으면 실패나 정리 대기로 표시하며 초기화 성공으로 간주하지 않습니다. Go heap, RSS, cgroup·커널 캐시는 서로 다른 범위이므로 프로세스 교체가 호스트 메모리 수치의 완전한 일치를 뜻하지 않습니다. 기존 컨테이너 자원 합계와 제한은 메인과 자식 프로세스에 함께 적용합니다.

활성·대기 Run이 없는 유휴 상태에서 갱신하십시오. 과거 Controller는 모르는 등록 필드를 거부하므로 새 Controller를 먼저 배포하고 새 Agent를 배포한 뒤 일치하는 이미지로 실험을 시작하십시오. 소스 수정만으로 운영 컨테이너가 바뀌지는 않습니다. [배포와 종료](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#장애업데이트종료) 및 [런타임 상태 로그](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#런타임-상태-로그와-장애-자료-수집)를 참고하십시오.

## 구현 대응표

| 동작 | 구현 근거 |
|---|---|
| 컴포넌트 진입점과 Swarm 배치 | [`cmd/kpl-master/main.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/cmd/kpl-master/main.go), [`stack.swarm.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/stack.swarm.yaml) |
| API, scenario scheduling, admission, run cleanup | [`internal/controller/api.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/api.go), [`internal/controller/runner.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/runner.go), [`internal/controller/repeat.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/repeat.go) |
| Agent lifecycle과 Docker 격리 | [`internal/agent/agent.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/agent/agent.go), [`internal/agent/docker.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/agent/docker.go) |
| Peer 프로토콜, transport discovery, traffic control | [`internal/peer/peer.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/peer.go), [`internal/peer/discovery.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/discovery.go), [`internal/netem/netem.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/netem/netem.go) |
| Dashboard와 보존 기록 | [`internal/webui/static`](https://github.com/k-p2p-lab/kpl-v3/tree/master/internal/webui/static), [`internal/controller/scenarios.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/scenarios.go), [`internal/controller/results.go`](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/controller/results.go) |
