# K-P2PLab v3 문서 안내

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index)

[저장소와 빠른 시작](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started_ko) · [공통 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko) · [문서 관리 기준](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko)

통합 위키 안의 v3 작업별 문서 지도입니다. 프로젝트 공통 개념·연구 설계·출판물은 위키의 별도 페이지에서, 명령·화면 사용 절차·스키마·수식·운영 제약은 이 안내에서 찾을 수 있습니다.

## 읽는 순서

- **처음 배포:** [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko) → [Agent 용량](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) → [실험 실행](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko) → [결과 보존](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko).
- **실험 설계:** [시나리오 라이브러리](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko) → [시나리오 참조](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko) → [프로토콜 옵션](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko) → [실험 예제](#실험-예제).
- **실패·중단 복구:** [복구 방식](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko#저장된-실험-복구) → [Agent 정리와 용량](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) → [로그와 연결 진단](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko).
- **해석과 보고:** [지표 정의](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko) → [대역폭 범위](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth_ko) → [결과 이미지](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko) → [보고 원칙](https://github.com/k-p2p-lab/kpl-v3/wiki/research_ko).
- **구현 변경:** [개발·검토 철학](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko) → [아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko) → [개발](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko) → 아래의 해당 참조 문서.

## 배포와 운영

| 문서 | 담당 내용 |
| --- | --- |
| [Swarm 배포](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko) | 호스트 준비, CLI·자동완성, 네트워크, 갱신·종료, 저장소와 배포 검증 |
| [Agent 용량과 배치](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) | 시작 기본값, Agent별 예외, 비례 배치, 생성 예약과 정리 |
| [모니터링과 진단](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko) | Prometheus/Grafana, 지표 노출, 접근·인증 로그와 SSE 진단 |

## 실험 사용 절차

| 문서 | 담당 내용 |
| --- | --- |
| [시나리오 라이브러리](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko) | 시나리오 입력 저장·검증·편집·재사용 |
| [실행과 복구](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko) | 실행·반복·정지·이어하기·재시도, 진행 정렬과 예상 종료 |
| [대시보드](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard_ko) | 실시간 패널, 지표 카드, 키보드·터치 조작과 연결 상태 |
| [토폴로지 뷰어](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko) | 노드·간선 의미, 계층·필터, 최신성·생명주기와 그래프 관측 |
| [저장 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko) | 원본·분석 파일 조회, 내보내기, 삭제, 보존과 백업 |
| [결과 이미지와 비교](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko) | 분석 작업, 반복 평균, 그림·비교와 PNG/CSV/JSON 내보내기 |

## 참조

| 문서 | 담당 내용 |
| --- | --- |
| [시나리오 스키마](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko) | YAML 필드, phase·job, 분포, 네트워크 조건, 기본값과 한도 |
| [워커 공격](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks_ko) | v4 sink·검열·지연·연결/제어 정책과 공격 근거 |
| [프로토콜 옵션](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko) | PubSub, 점수, 검증기, discovery와 Kademlia 설정 |
| [HTTP API와 이벤트 계약](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko) | 엔드포인트, 인증, SSE 형식, 로그 스키마, 다운로드 헤더와 분석 작업 |
| [실험 지표 정의](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko) | 모집단, 도달률 경계, 지연, 중복, 그래프 지표와 추정 |
| [대역폭 측정](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth_ko) | 측정 계층, 전송률·바이트, 프로토콜 구분과 수집 품질 |

## 실험 예제

| 문서 | 담당 내용 |
| --- | --- |
| [연속 churn과 발행](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example_ko) | 다중 호스트 실행, 누적 진입 일정, 기대 규모와 관측 |
| [세 지연 그룹의 Prysm 점수](https://github.com/k-p2p-lab/kpl-v3/wiki/prysm_scoring_example_ko) | 합성 워크로드, 기준 파라미터, 그룹 일정과 해석 한계 |

## 개발과 호환성

| 문서 | 담당 내용 |
| --- | --- |
| [구현 아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko) | 구성 요소, 통신, 네트워크, 격리와 소스 연결 |
| [개발·검토 철학](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko) | 원인 조사·독립 검토·Run 격리·회귀 테스트·검증 기록에 적용하는 원칙 |
| [개발 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko) | 빌드·테스트·검증, 개발 이미지 배포와 문서 유지보수 |
| [성능 조사](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance_ko) | 과거 churn·SSE 근거, 벤치마크 입력과 검증 범위 |
| [v2 재현 매핑](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction_ko) | 실행·네트워크 대응, 의도적인 차이와 과거 검증 |
| [v2 분석 지원 범위](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage_ko) | 소스 목록, 분석·시각화 대응, 정의와 근거의 한계 |

[버전 비교 manifest](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/v2-analysis-coverage.json)는 v2 감사를 뒷받침합니다. 실행 YAML은 `kpl-v3` 소스 저장소의 [`examples/`](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples)에 둡니다. 과거 결과와 벤치마크는 기록된 환경의 근거이며 현재 배포 검증은 아닙니다.
