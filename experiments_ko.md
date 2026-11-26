# 실험 실행·정지·복구

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

[Swarm 배포](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)와 [Agent 용량 설정](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) 이후의 절차입니다. 저장 시나리오는 재사용할 입력, run은 한 번의 실행, batch는 반복 회차의 묶음, retry는 미완료 회차의 새 시도입니다.

## 준비와 시작

1. [대시보드](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard_ko)의 **Run experiment**를 엽니다. [저장 시나리오](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko)를 불러오거나 YAML을 입력합니다. 필드는 [시나리오 참조](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko)가 정의합니다.
2. **Validate**를 누르고 Agent 가용 상태를 확인합니다. 검증은 입력을 검사하며 실행 용량·연결까지 확인하지 않습니다. 작은 첫 실험은 [`examples/monitoring.yaml`](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/monitoring.yaml)을 사용할 수 있습니다.
3. **Runs**를 지정하고 **Run**을 누릅니다. **Experiment progress**에서 진행을 확인하고 기록은 [Saved results](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko)에서 확인합니다.

## 다음 실험 예약

다른 작업이 실행 중이어도 **Run experiment → Run**을 여러 번 제출할 수 있습니다. 실험·결과 분석·호스트 재부팅은 Controller의 FIFO 실행 큐를 공유합니다. 한 실험 제출의 전체 반복은 하나의 슬롯을 유지하므로 중간에 이후 작업이 끼어들지 않습니다. 재시도·이어하기·**Add runs**도 같은 큐를 사용합니다. YAML·seed·상속한 결과 그룹은 접수 시 확정하며 브라우저를 닫아도 접수한 작업은 유지됩니다.

자동 Run 지표 계산과 보정은 별도 큐 작업 없이 실험 수명 관리에 포함합니다. 안전한 회차 경계에서는 해당 Run에서 이미 처리 시점이 된 보정의 유한한 목록만 처리하며, 무관한 과거 Run을 현재 실험의 슬롯 안에서 다시 계산하지 않습니다. 미래 도달 기한 때문에 다음 회차를 지연하지 않습니다. 실험 단계에 **Refreshing run metrics**를 표시할 수 있습니다.

과거 Run 보정은 큐가 비어 있을 때만 수행합니다. 새 FIFO 작업을 접수하면 실행 중인 유휴 계산을 취소하며, 새 작업은 자신의 순서를 유지한 채 계산 프로세스·원본 reader·비공개 RPC가 회수되기를 기다립니다. 과거 계산이 완료되거나 원래 계산 제한시간이 끝나기를 기다리지는 않습니다. **Finishing previous Run metrics**는 이 취소·회수 구간을 나타냅니다. 완료하지 못한 보정은 이전 요약과 재시도 의무를 유지하며, 해당 시도가 끝난 뒤 최소 30초가 지나야 다음 유휴 시도를 시작할 수 있습니다. 프로세스 정리가 확인되지 않으면 장벽을 유지합니다. 준비가 끝난 뒤 Run 시작 시각을 기록하며 준비 시간이 불확실한 동안 종료 예상은 **Estimating…**으로 유지합니다. 개별 Run의 **Analyze/Reanalyze**는 공통 FIFO를 사용합니다. [Run 프로세스 경계](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko#run별-프로세스-수명)를 참고하십시오.

저장 시나리오를 한 번에 여러 개 예약하려면 **Saved scenarios**에서 체크하고 시나리오별 **Runs**를 설정한 뒤 **Run selected**를 누릅니다. 선택한 시나리오마다 같은 FIFO에 별도 제출을 등록합니다. 등록 순서·저장 YAML·부분 실패·안전한 재시도는 [선택한 시나리오 실행](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko#선택한-시나리오-실행)을 참고하십시오.

**Exp Progress → Execution queue**는 실험·분석·호스트 재부팅을 가로 슬라이더에 표시합니다. 실행 중인 분석 카드에는 배정된 **Controller** 또는 **Agent N**을 진행 단계 아래 세부 영역에 표시합니다. Agent 번호는 **Agent Status → No.**와 같습니다. 실험 제출 하나의 전체 반복을 카드 하나에 표시하며 현재 회차·단계와 작업 진행률·종료 예상·snapshot 다운로드를 제공합니다. 실행 중 실험은 **Stop** 또는 **Stop batch**, 대기 작업은 **Cancel**을 사용합니다. 이 조작은 해당 큐 항목의 고유 ID를 대상으로 합니다. 대기 작업은 취소 시 큐에서 빠지며, 실행 중인 작업은 원본 reader·job·정리가 끝날 때까지 슬롯을 유지합니다. 실패·중지된 실험은 자신의 남은 반복만 취소합니다. Peer 정리와 최종 telemetry 수집이 완료되어야 공통 FIFO의 다음 실험·분석·호스트 재부팅을 시작합니다. 새 Run은 Peer 제거와 워커 회수를 마친 뒤 슬롯을 반환하며 과거에 유지한 Peer도 분석·호스트 재부팅 전에 정리합니다. 현재 대기 항목을 취소해도 정리 실패 장벽은 유지하며 다음 작업이 정리를 재시도합니다. 완료 Run과 복구 기능은 **Saved Results**에서 제공하며 큐 아래의 두 번째 Run 목록은 표시하지 않습니다.

Controller 재시작 후에도 실험·호스트 작업·분석 묶음 시작 전 로컬에 남은 manifest와 관측한 실행 Peer에서 정리 장벽을 복구합니다. 미완료 정리 표식은 결과 삭제 후에도 유지하며 생성 차단·제거·최종 telemetry 확인이 끝나야 지웁니다. 소유 Agent에 연결할 수 없으면 다음 작업은 대기합니다. 표식 도입 전에 이미 결과를 삭제했고 현재 Peer 관측도 없는 과거 상태는 정리를 입증할 수 없습니다. 남아 있는 소유 기록만으로 Peer가 아직 실행 중이라고 판단하지는 않습니다.

예약 대기 시간은 Run 시작 시각·phase timeout·`schedule` 시계에 포함하지 않습니다. Controller 재시작 시 예약한 결과는 `interrupted`로 남으며 **Retry experiment** / **Retry from run**으로 수동 복구합니다. 재시작 후 대기열을 자동 재실행하지 않습니다.

**Saved results → Images**, **Analyze batch mean**, **Reanalyze**로 분석을 예약합니다. 접수된 대기·실행 Run이나 배치도 예약할 수 있으며, 실제 작업을 시작할 때 원본 경계와 분석할 배치 구성원을 확정합니다. 대기 중에도 기존 완료 분석과 다운로드를 사용할 수 있습니다. 큐 맨 앞에 분석이 왔을 때 연속된 개별·배치 분석을 Controller와 사용 가능한 Agent에서 병렬로 실행합니다. 분석 묶음을 시작할 때 [Agent 실행기 풀](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#agent-분석)을 고정하고 각 실행기는 작업 하나씩 처리합니다. 다음 실험이나 호스트 재부팅이 나오면 분석 묶음의 범위가 끝납니다. 해당 작업은 실행 중인 분석이 모두 끝나고 자원을 회수할 때까지 기다립니다. 앞선 분석이나 호스트 재부팅이 끝날 때까지 후속 실험의 종료 시각을 예측할 수 없는 경우가 있습니다. 접수·취소 규칙은 [분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)를 따릅니다. 실험 중 observation 기록은 측정의 일부로 계속됩니다.

호스트 재부팅을 예약하려면 **Agent Status**에서 지원하는 Linux 호스트를 선택하고 **Reboot selected… → Queue reboot**를 사용합니다. 선택한 호스트 묶음은 FIFO 슬롯 하나를 사용합니다. **View**로 상태를 확인하고 **Cancel**로 미전송 요청과 대기만 중단할 수 있으며 호스트가 이미 재부팅을 접수했을 수 있습니다. 호스트 배치 제외 상태는 점검 후 명시적으로 해제할 때까지 유지합니다. [호스트 재부팅 준비와 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#선택적-linux-호스트-재부팅)를 참고하십시오.

<a id="선택적-네트워크-초기화"></a>

## 네트워크 초기화

[실험 네트워크 준비 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#선택적-실험-네트워크-준비)는 반복 회차·재시도·이어하기·추가 Run을 포함하여 매 Run 전에 새 Peer overlay를 준비합니다. Peer 정리 확인을 기다리고 모든 Agent가 새 네트워크를 수락한 뒤 실험 시계를 시작합니다. **Preparing network** 시간은 시나리오 phase와 schedule 시간에 포함하지 않습니다. 초기화 실패 시 첫 phase를 시작하지 않고 기존 실패·예약 규칙을 따릅니다. 제공되는 Swarm stack에서는 초기화를 활성화합니다. 기존 배포에는 갱신한 이미지와 stack이 필요합니다. [자동 네트워크 초기화](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#automatic-network-initialization)를 참고하십시오.

## 같은 시나리오 여러 번 실행

**Run experiment**에서 YAML을 입력하고 **Run** 옆의 **Runs**를 1~100 정수로 지정하십시오. Controller가 모든 회차를 대기열에 등록한 뒤 순서대로 실행하므로 브라우저를 닫아도 계속됩니다. 회차마다 고유 run ID, 별도 결과 디렉터리, 메타데이터의 `batchId`, `iteration`, `repetitions`가 부여됩니다. **Runs = 1**도 Run 한 개짜리 그룹이며 batch ID는 해당 Run ID, 초기 값은 `iteration: 1`, `repetitions: 1`입니다. Saved Results는 회차 수와 관계없이 같은 펼침형 그룹으로 표시합니다.

2회 이상이면 각 회차의 종료 정책에 따라 백그라운드 작업을 취소하거나 완료까지 기다리고, 해당 회차의 Peer 생성을 차단하고 제거한 뒤 Agent 상태를 갱신해야 다음 회차가 시작됩니다. 실행·정리 실패는 해당 배치의 남은 회차를 취소합니다. 실행 중이거나 대기 중인 항목의 **Stop batch**는 그 제출의 현재 회차와 나머지 반복만 취소합니다. 다른 제출의 대기 순서는 유지합니다.

모든 회차의 YAML은 동일합니다. 명시한 0이 아닌 `seed`는 재사용하고, 0이거나 생략되면 회차별로 새 seed를 생성해 기록합니다. 동일 seed는 표본 추출 입력을 반복하지만 Docker 타이밍, 후보 집합, 네트워크 실행 결과까지 동일하게 만들지는 않습니다. Controller 재시작 시 대기열을 자동으로 재개하지 않으며 남은 `queued`·`running` 기록은 `interrupted`로 표시합니다.

자동화는 [실험 제출 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#실행-제출-중지와-관측)를 참고하십시오.

## 완료 그룹에 Run 추가

**Saved results**의 완료 그룹에서 **Add runs**를 누르고 **Additional runs**에 추가 수량을 입력한 뒤 총합을 확인하고 **Add and start**를 선택합니다. 10회 완료 그룹에 10회를 더하면 같은 배치 ID로 **Run 11 of 20**부터 **Run 20 of 20**까지 진행합니다. 저장된 YAML과 seed 정책을 재사용하고 기존 결과·개별 메모·Group 메모를 보존합니다. 완료된 한 개짜리 그룹도 같은 조작을 사용합니다. 1회 완료에 2회를 추가하면 총 3회가 되며 Run 2부터 시작합니다. 그룹 필드가 없는 기존 단일 결과는 원본 파일을 다시 쓰지 않고 기존 Run ID로 한 개짜리 그룹을 구성합니다. 그룹 총합은 기존과 같이 **최대 100회**입니다.

현재 회차가 빠짐없이 완료된 그룹만 확장할 수 있습니다. 해당 그룹의 실행·종료 정리, 결과 다운로드 또는 개별/배치 분석이 진행 중이면 추가 접수를 막습니다. 다른 제출이 실행 중이어도 확장은 FIFO 대기열에 접수할 수 있으며, 미완료 그룹은 기존 재시도·이어하기 기능으로 먼저 마무리하십시오. 새 회차 전에 이전 Peer를 정리하고 로컬 여유 공간 검사를 적용합니다. 중지·실패하면 새 대기 회차를 취소하며 **Retry from run**은 완료 회차를 반복하지 않고 미완료 추가분을 재시도합니다. 브라우저를 닫아도 접수된 실행은 계속됩니다.

추가 실행이 끝나면 **Analyze batch mean**으로 그룹 전체를 다시 분석합니다. 구성원이 바뀌면 기존 분석 캐시를 최신 결과로 재사용하지 않습니다. 10 + 10이면 20회 전체에서 정의된 지표의 기여 표본 수는 20이며 각 Run을 동일 가중치로 집계합니다. 이전 실패 시도는 계속 제외합니다. **Completed** 필터에서 추가했다면 그룹이 계속 보이도록 상태 필터를 **All**로 전환합니다.

최초 제출·재시도·이어하기·추가 접수는 모두 로컬 `result-groups/<batch-id>/batch.json` 기록으로 확정합니다. 확정 전 준비 중 중단된 예약은 롤백하고, 확정 후 재시작된 미완료 Run은 interrupted로 보존하여 재시도할 수 있습니다. 실패·시간 초과 요청은 결과를 새로고침한 뒤 재요청 여부를 판단하십시오. `result-groups/`도 백업에 포함해야 합니다. 기존 `experiment.json`과 과거 분석 스냅샷은 당시 총합을 유지하고 현재 목록·새 통합 분석은 확정된 그룹 총합을 사용합니다.

브라우저는 성공 응답에 비어 있지 않은 Run ID가 있을 때까지 최초 제출 키를 유지합니다. 응답이 유실되거나 잘못된 뒤 같은 입력을 재전송하면 기존 그룹을 반환합니다. session storage를 사용할 수 없으면 같은 페이지에서 이 보호를 유지하며, 새로고침 후 복구하려면 session storage가 정상 동작해야 합니다. 자동화에서는 API 가이드의 `Idempotency-Key`를 직접 지정하고 재사용하십시오.

최신 시도 정보는 개별 결과 삭제 후에도 유지됩니다. 최신 재시도를 삭제하면 해당 회차가 누락으로 남으며 이전 실패가 현재 회차로 되살아나지 않습니다. **Retry from run**으로 보존된 배치 입력을 사용해 누락 회차를 새 Run ID와 관측으로 실행할 수 있습니다. 유실된 결과를 복원하지는 않습니다. 누락 회차를 완료한 뒤 그룹을 확장하십시오. `batch.json`과 함께 `result-groups/<batch-id>/replay.json`을 백업하십시오. 시나리오 스냅샷 하나와 SHA-256, 회차별 확정 seed를 보존합니다. 기존 그룹은 남아 있는 시도의 저장 입력이 일치해야 합니다. 시나리오가 없거나 해당 누락 회차에서 자동 생성한 seed가 보존되지 않았다면 복원해야 할 입력을 행에 표시하며, 편집 가능한 시나리오 라이브러리로 대체하지 않습니다. 그룹 예약 기록이 손상되면 해당 그룹의 작업을 막고 Controller 로그에 남기며 다른 그룹은 사용할 수 있습니다.

## 실행 또는 배치 정지

진행 중 실험의 정지 버튼이나 반복 그룹의 **Stop batch**를 사용합니다. 취소가 접수되면 작업과 Peer를 정리하는 동안 **Stopping…**를 표시합니다. 반복해서 누를 필요 없이 상태가 확정될 때까지 기다립니다. 활성 배치를 정지하면 실행·대기 회차를 취소합니다. Controller가 정상 종료를 시작하면 대기 실험은 시작 시각 없이 취소되고 새 실험 접수도 중단됩니다. Controller 종료·비정상 종료의 정리 범위는 [장애와 종료](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#장애업데이트종료)를 참고하십시오.

Peer 종료 시 HTTP 발행 요청에도 같은 취소 신호를 전달합니다. 발행 잠금이나 topic 준비를 기다리는 요청은 최종 telemetry drain 전에 신속히 종료됩니다.

접수된 실행 묶음마다 새 `executionId`를 부여하며 run ID를 재사용하는 이어하기도 마찬가지입니다. UI는 중지 요청에 이 값을 전달하고 대시보드를 새로고침해도 **Stopping…**를 유지합니다. 이전 실행의 지연된 중지 요청이 새 재시도·추가 실행을 취소할 수 없습니다. API 클라이언트도 `X-KPL-Execution`을 전달해야 합니다.

실행 상태, Peer 정리와 로그 수집 상태는 별개입니다. `canceled`만으로 정리 성공을 판단하지 마십시오. 저장 결과는 정리 실패와 불완전·미확인 로그를 함께 표시합니다. 새 단일 Run과 배치 회차는 모두 Peer 제거·최종 telemetry 수신 확인·Run 프로세스 회수를 마쳐야 최종 완료됩니다. 과거 `cleanupState: retained`, `dataState: collecting` 결과는 계속 읽을 수 있으며 후속 작업 전에 정리해야 합니다. [프로세스 수명과 초기화 경계](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko#run별-프로세스-수명)를 참고하십시오.

`onError: continue`는 개별 발행 실패를 `phase-operation-failed` 이벤트로 기록하며 Run의 최종 상태는 `completed`일 수 있습니다. 완료 상태·정리 성공·전체 telemetry 수집만으로 메시지 발행을 증명하지는 않습니다. 결과를 해석하기 전에 발행 수와 저장된 개별 작업 오류를 확인하십시오. 분석은 보존된 증거를 다시 계산하지만 실제로 발행하지 않은 메시지를 만들어내지 않습니다. 실행 경로 오류를 수정한 뒤 새 Run을 수행하고 원래 결과는 실패한 작업의 증거로 보존합니다.

Run별 정리와 최종 상태 갱신은 기록된 소유 Agent를 대상으로 하므로 무관한 Agent의 오류가 해당 Run의 정리를 실패시키지 않습니다. 과거 소유 정보의 fallback과 공유 overlay 초기화 장벽은 기존의 더 넓은 Agent 확인 범위를 유지합니다. 컨테이너 제거가 확인된 실패 Peer는 이후 상태 보고에도 원래 실패를 보존합니다.

## 저장된 실험 복구

재시작 후 저장 상태가 `running` 또는 `queued`인 실험은 `interrupted`로 표시하며 단순 목록 조회는 ZIP 원본 메타데이터를 변경하지 않습니다. 이는 표시 상태이며 실제 Peer 종료를 증명하지 않습니다. 실행을 자동 재개하거나 실시간 카운터를 복원하지 않으며 ZIP 지표는 보존된 로그에서 재계산합니다. 분석은 Peer 정리와 증거 확정을 위해서만 남은 manifest를 다시 읽을 수 있습니다. 메타데이터를 읽을 수 없는 항목은 `unreadable`로 표시하므로 로그·저장 파일을 확인하십시오.

Runs 1–3 완료 후 Run 4 of 10이 실패했다면 목적에 맞게 선택합니다.

| 작업 | 다음 실행 | 이전 시도 |
| --- | --- | --- |
| **Continue remaining** | 아직 시작하지 않은 Runs 5–10만 실행 | Run 4는 실패로 남으며 성공 10회를 채우는 대체 회차는 추가하지 않음 |
| **Retry from run 4** | 미완료 Runs 4–10을 각각 첫 phase부터 실행 | 완료 회차는 보존하고 재시도 회차는 새 run ID를 사용하며 이전 로그를 유지 |

수동 복구 기능이며 phase 중간 지점 복원이나 자동 장애 전환은 아닙니다. 여러 저장 결과를 재시도하려면 **Saved results → Actions → Retry unfinished runs**를 사용합니다. 실패·취소·중단된 현재 시도를 대상으로 하며 시작하지 않은 interrupted 기록도 포함합니다. 미리보기와 제출 동작은 [선택 결과 재시도](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#선택한-결과의-큐-작업)를 참고하십시오.

### 실패 후 남은 회차 이어서 실행

**Saved results**에서 중단된 시리즈의 **Continue remaining (N)**을 누르면 아직 시작하지 않은 회차만 재개합니다. 완료·실패한 회차와 그 밖의 이미 시작한 회차는 보존하고 다시 실행하지 않습니다. 원래 batch ID, run ID, 회차 번호, 전체 반복 수, 저장 YAML과 회차별 seed를 유지합니다. 예를 들어 Run 2 of 5에서 실패했다면 Runs 3–5를 실행하며, 성공 5회를 채우기 위한 대체 회차를 추가하지 않습니다. 배치 평균에는 계속 완료된 회차만 포함합니다.

Controller 재시작 후에도 저장 결과에서 재개할 수 있습니다. 실패 회차 또는 시작 후 interrupted가 된 회차가 있고 미시작 회차가 보존되어 있어야 합니다. Controller는 피어 생성 전에 기록한 소유 Agent에 정리를 재요청한 뒤 나머지를 시작합니다. Controller 재시작 후 Agent가 아직 재등록하지 않아도 저장된 소유 정보를 사용하며, 해당 Agent에 연결할 수 없으면 새 회차를 시작하지 않습니다. 소유 기록이 없는 과거 결과는 현재 등록된 Agent를 사용하므로 알려지지 않은 호스트의 정리까지 증명하지 못합니다. 정리가 실패하면 남은 회차는 시작하지 않고 오류를 표시하며 **Continue remaining**을 다시 시도할 수 있습니다. 이후 회차가 또 실패하면 나머지는 다시 중단됩니다. 같은 그룹의 중복 재개, 실행·종료 처리, 결과 다운로드와 개별/배치 분석은 재개 접수를 막습니다. 다른 제출이 실행 중이어도 이어하기는 FIFO 대기열에 접수할 수 있습니다. **Stop batch**로 재개 전 정리 단계도 취소할 수 있고, 브라우저를 닫아도 접수된 작업은 계속됩니다.

### 미완료 회차 재시도

**Saved results → Retry from run N (수량)**으로 실패·중단된 회차를 포함한 미완료 회차부터 다시 실행할 수 있습니다. 완료된 회차의 결과는 유지합니다. 단일 실험 실패에는 **Retry experiment**를 사용합니다. Controller가 먼저 이전 Peer를 정리한 뒤 원래 시나리오·회차 번호·seed로 각 회차의 첫 phase부터 실행합니다. 정리가 실패하면 새 회차는 취소 상태로 남으며 원인을 해결한 뒤 다시 이어하기를 누를 수 있습니다. 이전 로그는 **Previous attempts**에 보존하고 배치 진행률·평균에서 제외합니다. 기존 **Continue remaining**은 시도했던 회차를 건너뛰고 미시작 잔여 회차만 실행합니다.

두 방식 모두 이전 Peer를 정리한 뒤 새 실행을 시작합니다. Agent 연결·정리 오류를 해결한 뒤 재시도하십시오. 복구 대상 그룹의 활성 실행·종료 처리·결과 다운로드·개별/배치 분석이 있으면 접수가 거절될 수 있습니다. 다른 제출은 복구 접수를 막지 않으며, 접수한 복구는 FIFO 대기열에서 차례를 기다립니다. 접수 조건은 [복구 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#실행-제출-중지와-관측), 비교에 포함할 시도 이력 보고는 [연구 원칙](https://github.com/k-p2p-lab/kpl-v3/wiki/research_ko)을 참고하십시오.

## 진행과 결과의 정렬

**Experiment progress**는 진행 중 → 제출 순서의 대기 항목 → 종료 순서로 표시합니다. 대기 중인 같은 제출의 반복은 회차 숫자 순서를 유지합니다. **Saved results**의 배치 내부는 **Run n of M**의 회차 숫자 순서를 유지하며 이전 시도는 별도로 표시합니다. 검색·내보내기·삭제는 [결과 관리](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko)를 참고하십시오.

## 예상 종료 시각

**Experiment progress**의 실행 중·대기 중인 각 Run에 **Est. finish**와 대략적인 남은 시간을 표시합니다. 카드 위 요약에는 진행 중인 반복 실행 그룹별 **Group est. finish**가 표시됩니다. 종료 시각은 브라우저의 현지 시간대입니다. Controller는 FIFO 대기열의 모든 선행 제출에 남은 예상 시간과 현재 제출에서 먼저 실행할 Run의 시간을 누적합니다. 따라서 아직 시작하지 않은 실험도 예상 시각을 표시할 수 있습니다. 실제 정리·저장 공간 대기, 중지 중인 선행 작업, 유효한 소요 시간을 계산할 수 없는 선행 작업이 있으면 해당 예측은 불확실성이 해소될 때까지 **Estimating…**으로 유지합니다.

초기 **Scenario estimate**는 대기 시간, 반복 횟수와 샘플링한 interval을 계산하고 백그라운드 작업의 겹침, `wait-jobs`, `stop-all`, `onExit`을 반영합니다. 준비 배리어는 처음에 설정된 timeout을 시간 여유로 사용합니다. 토폴로지 단계는 명시한 timeout을 사용하고, 생략하면 대상 수, 명시한 ID 또는 격자 크기로 기본 시간을 계산합니다. 실행 시점에 그룹 크기가 결정되는 경우 초기 예상치에는 최소 시간인 2분을 반영합니다. 요청 수는 설정된 최댓값을 사용하므로 실제 publish·leave 후보가 적으면 더 빨리 끝날 수 있습니다. 노드 기동, 용량 대기, 요청 처리와 정리 시간은 사전에 알 수 없습니다. 단계가 끝나면 실제 시작·종료 시각으로 예측을 갱신하고, 같은 실행 세대에서 성공한 Run의 평균 단계 시간과 정리를 포함한 전체 소요 시간으로 이후 추정치를 보정합니다. 이때 **Based on N completed runs**로 보정 근거를 표시합니다. 재시도·이어하기·추가 Run은 새 실행 ID로 구분하므로 같은 그룹의 과거 실패·취소·중단 시도가 새 예측을 지우지 않습니다. 과거 실패 시도는 성공 소요 시간의 표본으로 사용하지 않습니다. Controller 재시작 후 복구한 작업은 새 실행의 관측값이 쌓일 때까지 시나리오 기반 예측을 사용합니다.

예상치는 종료 기한이 아닙니다. 시간 정보가 부족하면 **Estimating…**, 예상을 초과하면 **Taking longer than estimated**를 표시하고 뒤의 대기 Run과 그룹의 예상 시각을 늦춥니다. Run 중지·종료 후에는 해당 예측을 제거합니다. 이 값으로 자동 중지하지 않으며 Saved results에 예측을 보존하지 않습니다.
