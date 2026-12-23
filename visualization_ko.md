# 실험 결과 이미지

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

**Saved results → Images**에서 백그라운드 분석을 시작합니다. 서버가 로그 읽기·그래프 지표·전파 경로·분포 적합·저장 단계를 처리하고, 완료 데이터를 브라우저가 흰 배경의 가로 1,600px PNG로 만듭니다. **Graph images**는 기본으로 접힌 차트 제목 목록이며, 제목을 펼치면 이미지와 **PNG ↓ / CSV ↓** 링크를 표시합니다. **Analysis tools → Download analysis JSON**으로 서버에 저장된 전체 분석을 받으며 같은 메뉴에서 **Reanalyze**를 사용할 수 있습니다.

PNG를 생성하지 않고 여러 저장 결과의 CSV를 내려받으려면 **Saved results → Actions → CSV ZIP**을 사용합니다. 다회 실행 배치는 구성원을 따로 분석하지 않고 저장된 배치 평균을 재사용하며 독립 Run은 개별 CSV를 유지합니다. 내부 ZIP 구성, 스냅샷 메타데이터, 진행·취소 계약은 [선택 내보내기](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#선택한-결과-다운로드)를 참고하십시오.

**Metrics**에서 **Common**(기본값), **GossipSub**, **Kademlia**, **Transport**를 구분해서 표시합니다. Common에는 **Node Count**, 보고 중인 피어 수, 피어 상태와 전체·스트림별 트래픽을 둡니다. Node Count는 각 프로토콜에서 최신 관측 조건을 만족하는 참여 노드 수를 한 차트에서 비교합니다. 프로토콜 활성화 여부와 overlay 보고 조건에 따라 값이 다를 수 있으므로 하나의 합계로 더하지 않습니다. GossipSub에는 전달·전파·점수·제어·mesh 지표를, Kademlia와 Transport에는 각각의 그래프 지표를 표시합니다.

선택한 분류 안에서 **Search Metrics**로 이름·키워드·지표 ID를 대소문자 구분 없이 검색합니다. **Metric Type**은 Nodes & Peers, Topology, Delivery & Propagation, Control Traffic, Peer Scores, Bandwidth 등의 종류별 그룹을 필터링합니다. **Sort Within Groups**는 기본 순서, A–Z, Z–A를 지원하며 현재 조건에 맞는 지표 수를 표시합니다. **Clear Filters**는 검색과 종류 조건을 초기화합니다. 검색·정렬·분류를 바꿨다가 돌아와도 펼친 차트를 유지하며 준비된 이미지를 재사용합니다. 지표 제목은 단어 첫 글자의 대문자 표기를 통일하고 GossipSub·PageRank·FRT·ms 등 고유 표기와 단위를 유지합니다.

**Peer Group**에서 개별 실행, 배치 평균과 요약 표의 대상 그룹을 선택합니다. 선택을 바꾸면 브라우저가 현재 분석 자료로 미리 보기를 다시 만듭니다. 지표 검색어와 정렬 순서는 유지합니다. 배치에는 해당 그룹이 관측된 완료 실행 수를 표시하며 각 통계에도 그 값에 기여한 실행 수를 따로 표시합니다. **Incomplete evidence**는 선택한 범위의 측정 기록에 누락이 있음을 나타냅니다. 시도 이력, 실행 환경과 신뢰성 경고는 배치 전체를 기준으로 합니다.

**All Peers**를 선택하면 Delivery & Propagation에서는 지연·전파·중복·홉·메시지별 FRT/도달률/DRC·eager/lazy 추정을 All Peers와 수신 피어 그룹별로 함께 봅니다. 배치 평균과 PNG·CSV에도 같은 그룹 구분을 유지하며 과거 그룹 정보가 없으면 Unknown Group으로 표시합니다. [수신 그룹별 집계 기준](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#수신-그룹별-집계)을 참고하십시오.

**Message images**는 선택한 그룹의 수신자를 집계하고 전달 경로상의 중간 피어도 그림에 남깁니다. 테두리만 있는 원은 그룹 밖의 중간 피어입니다. 경로 CSV에는 노드당 한 행을 기록합니다. 선택한 `peer_group`에서 수신한 피어를 셀 때는 `path_context=false`인 행만 사용합니다. 실행 비교에는 같은 그룹이 있는 결과를 선택합니다. 업로드한 곡선과 과거 참조 자료는 원래 범위를 유지합니다.

**Download ZIP**은 검색·종류 필터·펼침 상태와 관계없이 선택한 그룹의 모든 분류에 대한 PNG와 CSV를 ZIP으로 저장합니다. 이미지 출처, CSV 및 차트 정의에 선택한 그룹을 기록합니다. **Download full analysis JSON**은 항상 전체 분석 결과를 반환합니다. 개별 결과와 배치 결과에 같은 구성을 적용합니다. 배치 요약 표도 Common과 GossipSub를 구분하며, 저장된 `research.node_count` 통계는 기존 GossipSub 모집단을 유지하므로 **GossipSub Node Count**로 명시합니다.

창이나 브라우저를 닫아도 접수한 서버 분석은 계속됩니다. 같은 실행의 중복 요청은 기존 작업을 재사용합니다. 새 분석·원본 확인은 실험과 같은 [실행 큐](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko#다음-실험-예약)를 사용합니다. 실험 대기·실행 중에도 Images·배치 평균을 예약할 수 있고 선행 작업·Peer 정리 후 계산합니다. 접수 한도·취소는 [분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)를 따릅니다. 읽기 100% 이후에도 그래프 계산과 저장이 남을 수 있습니다. 완료 데이터는 Controller 재시작 후에도 보존됩니다. 진행 중 재시작한 작업은 `interrupted`가 되며 **Retry**로 다시 시작합니다. 네트워크 요청만 실패한 경우 Retry는 기존 작업에 연결합니다. PNG 변환과 비교 수식 계산은 창을 열었을 때 브라우저에서 수행합니다.

**Reanalyze**는 원본 해시가 같아도 새로 계산합니다. 완료된 개별·배치 분석 파일을 불러오거나 해석하지 못한 경우에도 이 버튼으로 보존된 원본의 재계산을 요청할 수 있습니다. 이때 Retry는 기존 분석 파일 요청을 다시 수행합니다. 원본 revision이 같으면 캐시를 즉시 재사용하며 Controller의 아카이브 이동이나 동일한 실험 메타데이터 저장도 이를 보존합니다. 자세한 계약은 [원본 변경](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#원본-변경과-신뢰성-표시)을 참고하십시오. 변경 가능성이 있으면 먼저 백그라운드에서 콘텐츠 해시를 확인하고, 같으면 **Source unchanged; saved analysis reused**와 함께 기존 결과를 재사용합니다. 원본이 바뀌었거나 분석기 버전이 오래되었거나 해시가 없는 이전 분석이면 다시 계산합니다. 원본 로그가 없는 정보는 캐시 갱신으로 복원되지 않습니다. 새 분석·재시도·재분석은 대시보드 로그인 세션을 사용하며 추가 인증 입력은 없습니다. 창을 닫으면 전체 분석 데이터·준비된 이미지·메시지 선택 목록을 해제합니다. 완료된 가져오기 데이터는 **Clear imports** 전까지 유지합니다. 실행 삭제 시 분석 작업과 아티팩트도 삭제됩니다.

변동 범위는 해당 시리즈 색상의 반투명 음영으로 표시하며 모든 평균선·데이터 점보다 뒤에 그립니다. 선형·계단형 차트는 연속 음영, 단독 점·막대·산점도는 해당 위치의 음영 범위를 사용합니다. 오차 값이 없으면 음영을 끊고 그래프 영역 밖으로 나가지 않도록 제한합니다. 통계 정의(예: 배치 평균의 ±1 표본 SD)와 CSV의 원래 오차 값은 유지하며 미리보기와 PNG에 동일하게 적용합니다.

차트 CSV는 음수와 빈 셀을 포함한 수치 표본을 보존합니다. 스프레드시트 수식 시작 문자(`=`, `+`, `-`, `@`)로 시작하거나 앞쪽 공백 뒤에 해당 문자가 오는 텍스트 라벨에는 작은따옴표를 붙여 문자로 취급하게 합니다. 화면의 차트와 원본 분석은 바꾸지 않습니다.

점 표시를 최소화하여 연결된 시리즈는 선으로 보이게 하고, 단독 관측값과 독립 산점도도 작은 점으로 유지합니다. 시리즈는 20색 팔레트를 사용하고 추가 그룹에는 색상을 생성합니다. 선·변동 음영·범례는 시리즈마다 같은 색상을 사용하며 산점도의 색상 그라데이션은 선택한 지표의 의미를 유지합니다.

상세 점수는 **GossipSub → Peer Scores**에 P1~P7, P3b, 토픽 cap 조정값, 대응하는 총점으로 표시합니다. 구성요소 관측값이 없어도 개별 결과와 배치 평균의 항목을 유지하고, 이미지에 **N/A · No recorded score component samples**를 표시합니다. 실제로 측정한 0은 0으로 그립니다. 배치 평균은 구성요소 표본이 없는 Run을 제외하고 기여 Run 수를 유지합니다. 재분석은 독립된 [점수 구성요소 시계열](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#score-component-timelines)을 사용해 이전 일반 관측 축약에서 제외된 원본 측정값을 복원합니다. 원본 관측에 없는 측정값을 만들지는 않습니다. [수집 한계](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko#스코어-구성-항목-측정)를 참고하십시오.

이미지 ZIP 파일명은 기존 이름 앞에 대괄호로 감싼 실험 이름을 붙입니다. 개별 결과는 `[ER 실험]-<run-id>-images.zip`, 배치 평균은 `[ER 실험]-<batch-id>-batch-mean-images.zip` 형식입니다. Unicode 이름은 유지하고 파일명에 사용할 수 없는 문자는 치환하며 긴 접두사는 줄입니다. 이름이 없으면 결과 ID를 사용합니다. ZIP 안의 파일명은 기존 Run·배치 식별자를 유지합니다.

## 결과별 이미지

- 기존 v3 지연 CDF·히스토그램, 메시지 활동, Peer 점수, lifecycle.
- GossipSub·Kademlia·Transport별 평균 차수, v2의 비잎 분모 차수, 직경·평균 최단 경로, clustering, betweenness·PageRank·degree·closeness·eigenvector 중심성, assortativity, modularity, 연결된 노드 쌍의 비율을 별도 이미지로 표시.
- GossipSub 분류에서 전체 피어 또는 선택한 그룹의 차수 확률·누적분포와 가중 Student-t 적합을 볼 수 있습니다.
- 전파·중복 누적곡선, 선형·로그 시간 축과 복합 패널, hop 확률·누적분포, 메시지별 FRT·reachability·DRC, eager/lazy 추정과 미확인 경로.
- IHAVE/IWANT 등의 RPC 수, control entry 수, message-ID 참조 수, GRAFT/PRUNE 전이와 reciprocal 논리 간선 수.
- 전체·프로토콜별 송수신 kbit/s와 누적 KiB. 대역폭은 libp2p 스트림 사용량이며 회선 용량, IP/TCP 헤더·재전송·관리 API 트래픽을 포함하지 않습니다.

**Advanced analysis**를 펼쳐 메시지를 선택하고 **Message images**를 누르면 해당 메시지의 지연 CDF, hop 분포, 중복 누적곡선, 최초 수신 경로를 만듭니다. 같은 영역에 반복 Run과 v2 비교 기능도 있습니다. 전체 노드 ID·부모·시각·모집단은 분석 JSON에 있으며 근거 부족과 정의되지 않는 통계는 N/A 이미지로 표시합니다.

## 같은 실험의 반복 run 통합 평균

**Saved results**는 단회 실험을 포함해 동일한 `batchId`의 run을 시리즈 하나로 묶습니다. 각 시리즈는 처음에 접힌 상태로 표시합니다. 헤더를 펼치면 개별 **Run m of n** 행의 **Images**·다운로드·삭제를 각각 사용할 수 있습니다. 목록 갱신은 펼침 상태를 유지하며 페이지를 새로 로드하면 다시 접힌 상태로 시작합니다.

시리즈 헤더의 **More → Delete batch**를 누르면 저장된 run 수를 보여주는 확인창이 열립니다. 확인하면 실패·취소 run과 개별 분석을 포함한 해당 배치의 모든 저장 run 및 통합 평균 분석을 영구 삭제합니다. 그룹을 접은 상태에서도 사용할 수 있습니다. 활성 배치와 다운로드 중인 구성원은 보호하며, 시나리오 이름이 같은 다른 그룹에는 영향을 주지 않습니다.

배치의 모든 run이 정지한 뒤 시리즈 헤더의 **Analyze batch mean**을 누르면 동일 `batchId`의 완료 run을 통합합니다. 이 분석 버튼은 그룹을 접어도 사용할 수 있습니다. 시나리오 이름이 같아도 다른 실행 제출이면 합치지 않습니다. 완료 run이 하나만 있어도 분석할 수 있습니다. 지표에 기여한 run이 하나이면 그 측정값을 평균으로 표시하고 기여 수는 1, 표본 표준편차는 N/A로 표시합니다. 실패·취소·중단 run은 제외하고, 누락되거나 읽을 수 없는 run은 요청한 반복 수와의 차이로 표시합니다. 시리즈 헤더와 완료 화면에서 포함 수를 확인할 수 있습니다. 완료됐지만 관측 수신이 0건인 run도 대상에 남습니다.

서버는 완료 run의 저장 원본을 각각 해시로 확인하고 개별 분석과 제한된 작업 큐를 공유합니다. 배치 해시가 같으면 통계를 재사용하며 원본 내용·구성원·시도 결과가 달라지면 계산합니다. 서로 다른 run의 메시지·노드 ID를 합치거나 개별 분석 파일을 덮어쓰지 않습니다. 창이나 브라우저를 닫아도 작업은 계속되며 시리즈 헤더의 분석 버튼으로 다시 열어 진행 상황과 결과를 확인합니다. **Reanalyze**는 배치를 강제로 다시 계산합니다. 선택된 run의 로그가 잘못되면 해당 run을 제외한 채 계산하지 않고 실패로 표시합니다. 유효한 메인 지표의 측정 정의가 서로 다른 경우에도 다른 모집단을 섞어 평균하지 않고 실패로 알립니다.

**Mean metrics and contributing run counts**에서 지표별 산술평균, run 간 표본 표준편차와 유효 run 수를 확인합니다. 각 유효 run은 메시지·표본 수와 무관하게 같은 가중치를 갖습니다. 정의되지 않는 값은 0으로 바꾸지 않고 제외합니다. P95는 각 run의 P95를 평균한 값이며 전체 수신 표본을 합쳐 계산한 백분위가 아닙니다. 송수신 바이트와 처리율은 실제 수집된 libp2p 대역폭 근거를 사용합니다. 유효한 대역폭 표본이 없는 run은 바이트 합계의 평균에서 제외하고, 유효한 0바이트 표본은 실측값 0으로 반영합니다.

그래프·점수·메시지 활동·전파·control·대역폭 개요 이미지를 평균 차트로 제공합니다. 시계열은 run 시작 시점을 기준으로 정렬하고 선형 차트는 관측 구간 안에서 보간하며 계단형 차트는 기록 구간 안에서 값을 유지합니다. 관측 공백이나 마지막 관측 이후 구간은 제외하므로 점별 `n`은 달라질 수 있습니다. 큰 양수·음수도 유한한 관측값이면 보간과 기여 Run 수에 포함합니다. 선형·계단형 표시 격자는 최대 720점입니다. CDF는 공통 축에서 run별 분포를 평균하고 이산분포는 전체 지지집합을 유지합니다. 지연 히스토그램은 공통 30개 bin을 사용하며 원래 bin 내부를 균등 배분하므로 건수는 보존하지만 bin 내부 위치는 근사입니다. 적합 밀도는 run별 관측 범위 안에서 선형 보간한 곡선을 평균하며 합친 표본으로 재적합하지 않습니다. 개별 메시지 트리는 각 run의 **Images**에서 확인합니다.

PNG/CSV ZIP에는 평균 차트 정의, 포함·제외 run 정보와 전체 요약 평균·표본 SD·유효 수를 담은 `*-summary.csv`가 들어갑니다. 차트 CSV의 `n`은 각 점에 기여한 run 수입니다. **Download analysis JSON**에는 서버에 보존한 평균과 개요 재현용 run별 경량 입력이 포함되며 전체 메시지·노드 경로는 개별 분석 JSON에 남습니다. PNG 변환과 곡선 평균화는 서버 계산 완료 후 브라우저에서 수행합니다.

## 반복 실험과 비교

1. **Load saved results**를 누르고 결과를 선택합니다. **Series**는 비교 집단, **Case**는 동일 조건입니다. 동일 Series/Case만 반복 실험으로 묶습니다. 실패한 전달이나 낮은 도달률 표본을 자동 제외하지 않습니다.
2. Metric·X axis·Scatter color를 고릅니다. Baseline series는 같은 Case끼리의 기준 집단, Reference case는 화살표와 D 파라미터 변화의 기준 조건입니다. 생략하면 첫 집단/조건을 사용합니다.
3. 모델이 필요하면 Parameters에 `i=1,f=0.5,p=90` 또는 `dLow=4,d=8,dHigh=12`를 입력합니다. `i1-f0.5-p90`, `4-8-12` 형태의 Case에서는 자동으로 읽습니다. 일반 실행 이름에서 값을 추측하지 않습니다. p는 백분율입니다.
4. **Compare selected runs**를 누릅니다. 선택된 서버 분석은 창을 닫아도 계속됩니다. 다시 비교할 때 완료 캐시를 사용합니다.

저장 목록을 다시 불러오거나 창을 닫으면 이전 브라우저 작업을 취소합니다. 취소한 작업의 늦은 응답은 현재 선택이나 이미지를 덮어쓰거나 추가 분석 요청을 보내지 않습니다. 이미 접수된 서버 작업은 계속 실행됩니다.

반복 평균과 범용 산점도의 CSV에서 `n`은 Y값을 측정한 실행 수입니다. 관측한 0은 세고 결측은 제외합니다. 분포를 겹쳐 표시할 때는 기여한 곡선 수를 셉니다. 적합한 차수 분포의 밀도는 차수마다 표본 수가 다를 수 있습니다. 서로 다른 평균 두 개를 비교하거나 표본 수가 없는 요약을 불러와서 하나의 기여 수를 정할 수 없으면 비워 둡니다.

생성 항목은 반복 평균·표본 SD 음영, 차이/`target/(target+baseline)`/비율, 범용 산점도, FRT–DRC와 도달률 색상, 기준점 화살표, 2목적/3목적 Pareto, 가중 점수, i/f 그룹 그림, lazy 기여 추정, v2의 중복 회귀식 4개, Student-t 파라미터의 단변량·다변량 이차 회귀, 관측·적합·예측 비교 및 곡선 overlay입니다. Degree predictions에는 `Dlow,D,Dhigh`를 한 줄씩 입력하여 모델 분포를 만듭니다.

반복 1회에는 표본 SD가 없습니다. 비교 오차는 독립 표본의 1차 오차 전파이고, 같은 입력 자체를 비교하면 오차가 0입니다. 회귀는 case 평균에 적합하며 독립 파라미터가 부족하면 계수를 만들지 않습니다. R²는 학습 자료 내 적합도입니다. 가중 점수는 선택 집합의 min–max 값에 의존하고, 변화 없는 차원은 0.5로 둡니다. Lazy 기여 추정에는 동일 조건의 **lazy-off 기준 집단**을 사용해야 합니다. 도달률 차이를 이용한 관측적 추정이며 인과 효과로 단정하지 않습니다.

점수 가중치는 유한한 음이 아닌 값이어야 하며 모두 0일 수 없습니다. 절댓값이 매우 크거나 작아도 점수에는 가중치의 비율만 영향을 줍니다.

## v2 자료와 정의

Import에서 v2 `metrics.jsonl`, 전파 tree JSON/JSONL, 중복 시간 map, `x_case/y/yerr`·`x/y` JSON, 숫자 CSV, v3 분석 JSON을 읽습니다. 파일당 최대 32MiB이며 브라우저 안에서 처리합니다. `x_case/y/yerr`를 읽기 전에 해당 Metric을 선택하십시오. CSV overlay는 단위가 같은 파일끼리 사용합니다. 명시적인 단절이 있는 곡선의 차트 CSV에는 `true`/`false` 값의 `break_before` 열을 포함합니다. Import는 이 단절을 유지하고 빈 y 값을 원본·peak 정규화 overlay 모두에서 결측 표본으로 처리합니다. Peak-normalized overlay는 각 곡선과 제공된 오차 범위를 그 곡선의 양수 최댓값으로 함께 나눕니다. 양수 최댓값이 없는 곡선은 정규화 값을 표시하지 않습니다. 이 값은 원래 확률/횟수가 아닙니다. **v2 historical / ER references**는 v2 코드에 들어 있던 고정 참고자료이며 선택한 실험의 관측값이 아닙니다.

v2 숫자 자료는 유한한 숫자와 숫자 문자열을 허용하며 boolean과 배열을 측정값으로 바꾸지 않습니다. x/y 기록을 담은 JSONL 파일은 모든 기록을 서로 다른 원본 식별자와 곡선 이름으로 가져옵니다. 동일한 Series/Case는 계속 반복 실험으로 묶습니다. 한 파일 안에 x/y 기록과 다른 JSON 구조를 섞으면 일부 기록이 알림 없이 누락되지 않도록 가져오기를 거부합니다.

## 지표와 수집 근거 확인

같은 이름의 메인 Metrics와 추가 `research` 값은 모집단·기간·집계가 다릅니다. 특히 연구 reachability는 수신 관측 시각에 조건부이고, raw 메시지도 시각 근거가 있으면 연구용 로그 지연 추정이 나올 수 있습니다. [저장 결과 연구 지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#저장-결과-연구-지표)에서 정의·단위·표본·그래프 정규화를 확인하십시오. 서로 다른 정의의 결과를 동일 Series/Case 반복으로 묶지 마십시오. 가져온 v2 값은 원래 정의를 유지하며 자동 변환되지 않습니다.

Eager Push/Lazy Pull 색상과 기여 값은 메타정보 추정입니다. 분류된 eager/lazy가 0이어도 unknown 수신이 남을 수 있으므로 미분류 수를 함께 확인하십시오. [추정 규칙](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko#eager-push와-lazy-pull-추정)은 메시지 ID·GRAFT·IHAVE·IWANT의 사용과 근거 충돌을 설명합니다. [상세 Peer 로그](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#상세-peer-로그)는 실제 수집 필드와 생략 한도를 정의합니다.

과거 기록에 없는 메시지 ID·그래프 간선·세션 증거는 재분석으로 복원되지 않습니다. 현재 이미지를 Controller·Agent에 배포하고 새 Peer로 실험하면 해당 버전의 로그를 수집합니다. [Swarm 업데이트](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko#장애업데이트종료)를 따르십시오. 현재 구현은 upstream libp2p의 관측값을 사용하며 별도 Python 실행 환경이나 이미지 생성 서비스는 필요하지 않습니다.

## 분석 결과 보존과 API

[백그라운드 분석 API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#백그라운드-분석)는 작업 상태·버전·원본 snapshot 시점과 전체/경량 응답을 정의합니다. 원본 경계는 대기열 접수 시점이 아니라 해당 작업이 계산 슬롯을 얻은 뒤 잡힙니다. 완료 작업은 이 경계를 유지하므로 나중에 도착한 로그를 포함하려면 **Reanalyze**를 사용하십시오.

서버는 완료 분석 JSON을 보존하고, PNG·CSV·비교 ZIP은 창을 열었을 때 브라우저에서 생성합니다. **Download results**의 원본 ZIP과 이 화면의 **Download analysis JSON**, 차트의 **Download ZIP**은 서로 다른 파일입니다. 파일별 구성·보존 범위는 [분석 파일과 이미지 보존](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko#분석-파일과-이미지-보존)을 참고하십시오.

[실험 지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko) · [v2 기능 대조](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage_ko) · [Bandwidth](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth_ko)
