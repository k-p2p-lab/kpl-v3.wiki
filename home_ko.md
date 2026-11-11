# 한국어 문서

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › 한국어 문서

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/logo.png" alt="K-P2PLab 로고" width="200">

  <h1>K-P2PLab</h1>

  <p>
    <strong>K-P2PLab: 피어별 컨테이너 격리를 제공하는 중앙 오케스트레이션 기반 탄력적 다중 호스트 P2P 테스트베드</strong>
  </p>
</div>

영어 문서를 기본으로 하는 K-P2PLab 위키의 한국어 문서 섹션입니다. 아래 목차에서 프로젝트 개념·연구와 v3 배포·실험·운영·참조를 한국어로 읽을 수 있습니다. 각 문서 상단의 **영어 원문** 링크로 해당 영어 페이지를 확인할 수 있습니다.

## 시작하기

| 할 일 | 읽는 순서 |
| --- | --- |
| 프로젝트 이해 | [개요](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview_ko) → [개념](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko) → [연구](https://github.com/k-p2p-lab/kpl-v3/wiki/research_ko) |
| 처음 배포하고 실험 실행 | [빠른 시작](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started_ko) → [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko) → [용량](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) → [실행](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko) |
| 실패·중단 복구 | [복구 방식](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko) → [정리·용량](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) → [로그](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko) |
| 결과 해석·보존·비교 | [지표](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko) → [결과](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko) → [그림](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko) → [보고 원칙](https://github.com/k-p2p-lab/kpl-v3/wiki/research_ko) |
| 연동·개발 | [개발·검토 철학](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko) → [아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko) → [API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko) → [개발](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko) |

명령과 예제 경로는 **`kpl-v3` 소스 저장소 루트**를 기준으로 실행합니다. 위키에서 문서를 읽고 수정하며 실행 코드·YAML 예제·검증 입력은 [`kpl-v3` 저장소](https://github.com/k-p2p-lab/kpl-v3)에 있습니다.

## 문서 찾아보기

| 분류 | 페이지 |
| --- | --- |
| 프로젝트 | [개요](https://github.com/k-p2p-lab/kpl-v3/wiki/project_overview_ko) · [공통 개념·아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/concepts_ko) · [연구·보고](https://github.com/k-p2p-lab/kpl-v3/wiki/research_ko) · [출판·인용](https://github.com/k-p2p-lab/kpl-v3/wiki/publications_ko) |
| 시작과 운영 | [빠른 시작](https://github.com/k-p2p-lab/kpl-v3/wiki/getting_started_ko) · [Swarm 배포](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko) · [Agent 용량](https://github.com/k-p2p-lab/kpl-v3/wiki/agent_capacity_ko) · [모니터링·로그](https://github.com/k-p2p-lab/kpl-v3/wiki/monitoring_ko) |
| 실험 사용 절차 | [시나리오 라이브러리](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_library_ko) · [실행·복구](https://github.com/k-p2p-lab/kpl-v3/wiki/experiments_ko) · [대시보드](https://github.com/k-p2p-lab/kpl-v3/wiki/dashboard_ko) · [토폴로지](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko) · [저장 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/results_ko) · [그림·비교](https://github.com/k-p2p-lab/kpl-v3/wiki/visualization_ko) |
| 참조 | [시나리오 스키마](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko) · [프로토콜 옵션](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko) · [워커 공격](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks_ko) · [HTTP API·SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko) · [지표 정의](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko) · [대역폭](https://github.com/k-p2p-lab/kpl-v3/wiki/bandwidth_ko) |
| 실험 예제 | [Churn과 발행](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_publish_example_ko) · [Prysm 점수](https://github.com/k-p2p-lab/kpl-v3/wiki/prysm_scoring_example_ko) |
| 개발과 호환성 | [개발·검토 철학](https://github.com/k-p2p-lab/kpl-v3/wiki/development_philosophy_ko) · [구현 아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/architecture_ko) · [개발](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko) · [성능 근거](https://github.com/k-p2p-lab/kpl-v3/wiki/churn_performance_ko) · [v2 재현](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_reproduction_ko) · [v2 분석 범위](https://github.com/k-p2p-lab/kpl-v3/wiki/v2_analysis_coverage_ko) |

[v3 전체 문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [문서 관리·이식 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko)

## 문서 범위와 근거

이 위키에서도 프로젝트 공통 원칙과 v3 구현 계약을 구분합니다. 정확한 필드·기본값·수식·실패 처리는 해당 참조 페이지에서 관리합니다. 과거 벤치마크·검증은 당시 조건의 기록이며 현재 배포를 검증한 결과는 아닙니다.

[v3 소스](https://github.com/k-p2p-lab/kpl-v3) · [위키 로컬 편집](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_guide_ko#로컬-편집과-검증)
