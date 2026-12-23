# 대시보드 사용 안내

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

`bin/kpl swarm access`의 Controller 주소를 열고 설정한 계정으로 로그인합니다. 이 문서는 실시간 패널과 조작을 설명합니다. 실행 절차는 [실험 실행·복구](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko), 기록 보존은 [저장 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko), 노드·간선의 의미는 [토폴로지](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko)를 참고하십시오.

## Dashboard 내장 시각화

**Metrics** 아래의 **Network Overview**, **Exp Progress**, **Agent Status**, **Controller & Services**, **Recent Network Events**, **Saved Results** 탭으로 화면을 전환합니다. 한 번에 하나의 작업 화면을 표시하며 메트릭 행은 모든 탭 위에서 공통으로 볼 수 있습니다. 키보드 사용자는 **Skip to dashboard** 링크로 상단 메뉴를 건너뛸 수 있습니다.

상단 **Tools** 메뉴에는 **Prometheus**, **Grafana**, **Log out**이 있습니다. 보조 기능은 **More** 같은 메뉴에 모았습니다. Enter/Space로 메뉴를 열고 Up/Down과 Home/End로 사용 가능한 항목을 이동합니다. Escape는 메뉴를 닫고 버튼으로 초점을 돌려보냅니다. 메뉴 바깥을 클릭해도 닫힙니다.

작업 화면 제목 옆 **Version**을 열면 실행 중 Controller의 릴리스 버전·소스 revision·빌드 시각·Go 버전·실행 파일 SHA-256·배포 이미지·전체 이미지 digest를 확인할 수 있습니다. 패널은 버튼 옆에 떠서 표시되며 Metrics와 아래 작업 화면을 밀지 않습니다. 텍스트를 클릭하거나 드래그하여 선택·복사하는 동안 패널은 열린 상태를 유지합니다. **Version**·닫기 버튼·바깥 클릭·**Escape**로 닫습니다. 긴 식별자는 PC와 모바일 패널 내부에서 줄바꿈하고, 내용이 길면 패널 안에서 스크롤합니다. 확인하지 못한 값은 **Unknown**이며 태그나 실행 파일 해시를 이미지 digest로 표시하지 않습니다. 이미지는 인증된 [버전 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#런타임-버전)가 보고하는 시작 시 배포 참조이며 실시간 Docker 검사는 아닙니다. 갱신에 실패하면 마지막 값을 유지하면서 실패 상태를 함께 표시하여 최신 관측과 구분합니다. 운영자의 로컬 실행 파일과 설정은 `kpl version`, `kpl config version`으로 별도 확인할 수 있습니다.

**Metrics**는 클러스터·전달·대역폭·관측 지표 카드 11개를 가로 한 행에 표시합니다. 가로로 스크롤하거나 **Previous metrics / Next metrics** 화살표 버튼으로 이동하십시오. 카드에 마우스를 올리면 해당 카드 하나만 가로로 넓어지면서 상세 수치와 설명을 보여 줍니다. 긴 상세 내용은 펼친 카드 안에서 세로로 스크롤합니다. 폭이 좁은 모바일 화면에서는 상세 내용을 지표 수치 아래로 펼쳐 텍스트를 읽기 쉽게 표시합니다.

- 카드를 클릭하거나 탭하면 상세를 열고, 다시 선택하면 닫습니다. 터치 화면에서는 가로로 밀어 행을 이동합니다.
- 키보드 초점을 받으면 상세가 열립니다. Left/Right로 이전·다음 카드, Home/End로 첫·마지막 카드로 이동합니다. Enter/Space는 상세를 열고 닫으며, Escape 또는 행 바깥 클릭·탭으로 닫습니다.
- **How delivery is measured**는 행 바로 아래에 유지합니다. 설명과 펼침 상태는 실시간 갱신 중에도 유지됩니다.

**All peers**를 선택하면 **Online Agents**와 **Ready Peers**는 클러스터 전체를, 메시지·대역폭 카드는 **Run metrics**에 표시된 실행을 기준으로 합니다. **Peer group**에서 그룹을 선택하면 해당 실행에서 그 그룹에 속한 Ready Peer 수, 연결 수와 [그룹별 측정값](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#수신-그룹별-집계)을 확인할 수 있습니다. **Windows**에는 그룹이 발행한 메시지의 수신 기간과 이 그룹의 수신자에 대해 평가를 마친 기간이 표시됩니다. 수신만 하는 그룹은 처음 기간이 끝나기 전까지 **N/A**로 표시될 수 있습니다. **Mature**와 **Pending**은 이 그룹에서 발행한 메시지를 세고, 도달률은 이 그룹의 수신 대상을 기준으로 계산합니다. 그룹 내 전송 연결과 다른 그룹에 닿은 연결을 각각 한 번씩 셉니다. Overview를 끄면 피어 수는 유지하고 연결 수는 미상으로 표시합니다. Agent 상태와 여유 용량은 항상 클러스터 전체 기준입니다. 실행이 바뀌면 선택을 초기화합니다.

**Observation quality**의 대표 값은 `Receipt / Continuity / Start` 순서의 각 unknown 수이며, 서로 겹칠 수 있는 범주를 합산하지 않습니다. 펼치면 전체 항목명과 수신 결과별 건수를 확인할 수 있습니다. 선택한 범위의 측정 기록에 누락이 있으면 **Incomplete evidence**가 표시됩니다. 위 세 가지 건수가 모두 0이어도 표시될 수 있습니다.

Run이 완료·실패·취소되면 해당 실험의 캐러셀 수치는 초기 N/A·0으로 돌아갑니다. 카드는 그대로 유지하며 다음 run이 시작되면 새 수치를 표시합니다. 클러스터 수치는 실시간 상태를 유지하고 최종 측정값은 **Saved results**에서 확인합니다.

**Available slots**는 online Agent가 보고한 여유 Peer 수를 합산하며 offline Agent는 포함하지 않습니다. Capacity는 CPU·메모리 예약이 아닌 생성 허용 개수입니다. 값을 늘리기 전 [Peer 배치와 capacity](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko)를 확인하십시오.

**Saved results → Images**에서 서버 백그라운드 분석을 접수하고 개요·메시지·반복 비교 그림을 PNG/CSV/ZIP으로 다운로드합니다. 저장 기록을 사용하며 Prometheus 보존과 독립적입니다. 조작 방법은 [결과 이미지](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko), 계산 정의는 [실험 지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#저장-결과-연구-지표)를 참고하십시오.

<a id="패널-접기와-펼치기"></a>

### 작업 화면 탭

| 탭 | 내용 |
| --- | --- |
| Network Overview | 실시간 토폴로지, 레이어, 화면 조작과 Peer 상세 |
| Exp Progress | 실행 큐, 단계·작업 진행률, 종료 예상과 정지 |
| Agent Status | Agent 상태, 용량 설정과 메트릭 링크 |
| Controller & Services | Controller와 보조 서비스 상태·자원 사용량 |
| Recent Network Events | 최근 Peer 활동과 전달 이벤트 |
| Saved Results | 검색, 복구, 다운로드, 분석과 삭제 |

클릭·터치로 탭의 작업 화면을 전체 폭으로 엽니다. 탭에 포커스가 있을 때 좌우 방향키로 전환하고 Home/End로 첫 번째·마지막 탭을 선택합니다. Tab 키는 선택한 패널로 이동합니다. 좁은 화면에서는 탭 막대를 가로로 스크롤합니다. 패널의 Collapse/Expand 버튼은 사용하지 않습니다.

URL의 `#network`, `#experiments`, `#agents`, `#services`, `#events`, `#results`가 선택한 탭을 나타내므로 새로고침·직접 링크·브라우저 뒤로/앞으로 이동 시 해당 화면을 복원합니다. URL에 탭이 없으면 Network Overview를 먼저 표시합니다. 시나리오 편집기에서 실행을 제출하거나 저장된 배치를 이어하기·재시도하면 Exp Progress로 이동합니다.

**Overview** 스위치는 페이지를 열 때마다 **Off**로 시작합니다. **On**으로 바꾸면 상세 토폴로지를 불러와 그래프를 만듭니다. Off 동안 그래프 계산·렌더링 없이 피어 수와 실험 지표를 계속 갱신합니다. 탭 전환으로 자동 활성화하지 않습니다. Off로 바꾸면 그래프 데이터와 선택을 해제합니다. [토폴로지 조작](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko#화면-사용법)을 참고하십시오.

**Agent Status → Refresh**는 Offline을 포함한 등록 Agent를 다시 조회하여 Agent·Peer 상태를 갱신합니다. 버튼에 진행 상태를 표시하고, 갱신 수와 조회에 실패한 Agent를 알려주면서 기존 목록을 유지합니다. 실행 중인 Peer를 재시작하지 않고 현재 상태를 확인합니다. **More → Discover Agents**는 누락된 Swarm Agent도 찾아 재등록을 시도합니다.

Agent Status·설정·서비스 호스트 참조·호스트 재부팅 대화상자·분석 카드의 Agent 표시는 기존 **Agent Status → No.** 번호를 사용하는 **Agent N**으로 통일합니다. 번호는 브라우저가 Agent ID별로 보존합니다. Agent 칼럼은 Agent 번호·Agent ID·호스트명을 세 줄로 표시하며 별도의 Host 칼럼은 두지 않습니다. Swarm 노드 ID는 호스트명 툴팁에서 확인합니다. Controller & Services에서는 설정된 컨트롤러 호스트의 모든 서비스에 Host를 **Controller**로 표시합니다. 나머지 서비스 호스트는 Agent 번호를 사용하며, 등록된 Agent가 없으면 호스트명을 표시합니다.

**Agent Status**는 Agent 번호 옆에 호스트 체크박스도 제공합니다. **Select hosts**는 Agent·boot 식별자가 확인된 online 호스트를 선택하며, 같은 Swarm 노드의 여러 Agent는 선택 상태를 공유하고 호스트 하나로 셉니다. 재부팅 opt-in이 꺼진 호스트도 검토를 위해 선택할 수 있으며 화면과 대화상자에 차단 사유·활성화 안내를 표시합니다. **Queue reboot**는 선택한 모든 호스트가 기존 실행 조건을 만족할 때까지 비활성화합니다. 지원 불가가 확인됐거나 식별자를 확인하지 못한 호스트, offline 또는 재부팅 대기 호스트는 새로 선택할 수 없습니다. 선택 뒤 사용할 수 없게 된 호스트도 체크를 해제할 수 있으며 **Clear**는 선택을 지웁니다. **Reboot selected…**를 누르고 **Reboot Linux hosts**에서 호스트 이름·노드 ID·준비 상태를 확인한 뒤 활성화된 **Queue reboot**를 누릅니다. 기본 초점은 Cancel이며 대화상자를 여는 것만으로 재부팅 요청을 보내지 않습니다. **Reboot status**는 접수한 작업을 다시 엽니다.

재부팅은 실험·분석과 같은 큐에서 차례를 기다립니다. **Reboot requested**는 접수 상태이며 **Reboot confirmed**는 인증된 증거로 새로운 호스트 boot와 Agent 준비를 확인한 상태입니다. Controller는 대상 호스트를 새 배치에서 임시 제외하고 복귀를 검증하면 이전 참여 설정으로 자동 복원합니다. 원래 비활성화한 Agent는 계속 비활성화합니다. 결과가 불명확하면 제외 상태를 유지하며 재부팅 요청을 자동 재전송하지 않습니다. 복원을 확인하지 못하면 호스트별 오류를 확인하십시오. 기존 Agent 비활성화 스위치만으로 실행 중 Peer가 종료되지는 않습니다. 복구 규칙·opt-in·Linux 호스트 준비 조건은 [호스트 재부팅 배포](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#선택적-linux-호스트-재부팅)를 참고하십시오.

**Exp Progress → Execution queue**는 실험 제출·개별 분석·배치 평균 분석·호스트 재부팅을 내용에 맞춰 높이가 늘어나는 가로 행에 표시합니다. 큐 앞부분의 연속된 분석은 Controller와 분석 기능을 지원하는 활성 Agent 호스트에서 함께 실행할 수 있습니다. 실행 중인 분석 카드에는 **Controller** 또는 **Agent N**을 진행 단계 아래의 별도 줄에 표시합니다. 상단에는 작업 종류와 상태 배지를 표시합니다. 가로 스크롤·스와이프 또는 **Previous queue tasks / Next queue tasks**로 이동합니다. 한 실험의 전체 반복이 카드 하나를 사용하며, 현재 회차·단계와 작업 진행률·Run 및 그룹 종료 예상·데이터 경고·오류·snapshot 다운로드를 표시합니다. 긴 상세 내용은 줄바꿈하며 행 높이를 늘리고 카드 내부에 별도의 세로 스크롤을 만들지 않습니다. **Stop** 또는 **Stop batch**는 실행 중 실험을 멈추고 **Cancel**은 대기 작업을 취소합니다. **View**는 분석이나 재부팅 상태를 엽니다. 실행 슬롯은 정리가 끝날 때까지 유지합니다. 공통 FIFO의 앞선 작업 시간이 불명확하면 뒤 실험의 종료 시각도 unknown으로 유지합니다. 완료 Run과 복구 기능은 **Saved Results**에서 제공하며 큐 아래의 중복 Run 목록은 표시하지 않습니다. **Exp Progress → Refresh**는 **Saved Results → Refresh**와 같은 저장 결과 갱신을 수행하며 요청과 처리 중 상태를 공유합니다. 필터·펼친 그룹을 유지하고 실패 시 마지막 목록을 보존합니다.

**Agent Status**는 Agent + Peers, Agent only, Peers only 요약을 Agent 표 위에 표시합니다. **Controller & Services**는 Controller와 보조 서비스를 위한 별도 상위 탭입니다. 두 영역은 표 내부 슬라이더 없이 페이지의 일반 세로 흐름을 사용합니다. 넓은 화면에서는 값을 줄바꿈하고 좁은 화면에서는 행을 항목명이 붙은 카드로 표시합니다. 측정 설명은 해당 영역에서 펼쳐 볼 수 있습니다. 일부 측정 실패 시에도 측정된 값은 유지하고 **46/47 containers**처럼 범위를 함께 표시합니다. CPU 환산·측정 범위·메모리 정의는 [리소스 측정 범위와 단위](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#kpl-cpu와-메모리)를 참고하십시오.

- **More → Current CSV**로 최신 자원 사용량을 다운로드합니다.
- **Measurement & exports**를 열고 **Start measurement → Stop**으로 구간을 정합니다. 완료 구간을 선택한 뒤 **Actions → Interval CSV** 또는 **Interval summary CSV**로 다운로드합니다. 같은 메뉴에서 **Delete interval**을 사용할 수 있습니다.
- **Resource history**에서는 기간을 선택한 뒤 **Export → History CSV** 또는 **Summary CSV**를 사용합니다.

측정·내보내기 조작은 **Agent Status**에 유지하며 **Controller & Services**에서 링크로 이동할 수 있습니다. **Measurement & exports**가 접혀 있어도 측정 상태는 표시합니다. 공유 구간은 페이지 새로고침과 Controller 재시작 후에도 유지되며 최대 24시간 후 종료합니다. 다운로드는 Prometheus에 보존된 표본을 사용합니다. 갱신 상태·측정 오류·CSV 결과 안내도 접힌 조작 영역 밖에 표시합니다.

**Saved Results**의 개별 Run에는 **Images**와 ZIP 다운로드를, 배치 헤더에는 **Analyze batch mean**을 바로 표시합니다. 해당 행의 **More** 메뉴에서 사용 가능한 **Add runs**, **Retry**, **Continue remaining**, 삭제 기능을 선택합니다. 배치를 펼치면 개별 Run에 접근합니다. 좁은 화면에서도 같은 기능을 메뉴로 제공하여 모든 버튼이 결과 위에 쌓이지 않게 합니다.

결과나 그룹을 선택한 뒤 **Actions → Start analysis**로 Run별 분석을 예약하거나 **Retry unfinished runs**로 범위를 확인하고 실패·취소·중단 회차의 재시도를 예약할 수 있습니다. 확인된 접수, 건너뛴 항목·실패와 결과 미확인을 구분하며 제출 중지는 이미 접수된 작업을 취소하지 않습니다. [선택 결과의 큐 작업](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#선택한-결과의-큐-작업)을 참고하십시오.

탭을 바꿔도 실험·백그라운드 분석·실시간 갱신은 계속됩니다. Overview가 On이면 Network Overview를 벗어날 때 배치 애니메이션을 멈추며 돌아오면 최신 토폴로지를 표시합니다. 필터, 여전히 존재하는 Peer 선택과 Pause motion 설정을 유지합니다. 메트릭 행과 실시간 값은 모든 탭에서 공유하며 탭 전환 중에도 카드의 펼침 상태를 유지합니다.

## 로그인과 실시간 갱신

세션이 만료되면 **Login required**를 표시하며 다시 로그인해 대시보드로 돌아옵니다. 페이지를 닫거나 숨기면 실시간 연결은 끊지만 접수된 실험과 분석은 Controller에서 계속됩니다. 페이지가 다시 보이면 현재 상태를 동기화합니다. **Reconnecting**은 브라우저 연결 상태이며 실험 결과를 뜻하지 않습니다.

복구 상태가 계속되면 [스트림 진단](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko#대시보드-스트림-전송량)을 확인하십시오. 세션 동작은 [인증](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#인증), 전송 형식은 [Dashboard SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#dashboard-sse)가 정의합니다.

Dashboard는 몰려오는 telemetry를 초당 최대 4회 화면 갱신으로 병합하고, 동일한 텍스트·목록·토폴로지 요소를 유지합니다. 지표 갱신은 펼친 카드와 가로 스크롤 위치를 유지하면서 수치를 업데이트합니다.
