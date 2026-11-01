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
| 프로젝트 이해 | [개요](https://github.com/k-p2p-lab/kpl-v3/wiki/Project-Overview-KO) → [개념](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO) → [연구](https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO) |
| 처음 배포하고 실험 실행 | [빠른 시작](https://github.com/k-p2p-lab/kpl-v3/wiki/Getting-Started-KO) → [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/Swarm-Deployment-KO) → [용량](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity-KO) → [실행](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments-KO) |
| 실패·중단 복구 | [복구 방식](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments-KO) → [정리·용량](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity-KO) → [로그](https://github.com/k-p2p-lab/kpl-v3/wiki/Monitoring-KO) |
| 결과 해석·보존·비교 | [지표](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiment-Metrics-KO) → [결과](https://github.com/k-p2p-lab/kpl-v3/wiki/Results-KO) → [그림](https://github.com/k-p2p-lab/kpl-v3/wiki/Visualization-KO) → [보고 원칙](https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO) |
| 연동·개발 | [아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/Architecture-KO) → [API](https://github.com/k-p2p-lab/kpl-v3/wiki/API-KO) → [개발](https://github.com/k-p2p-lab/kpl-v3/wiki/Development-KO) |

명령과 예제 경로는 **`kpl-v3` 소스 저장소 루트**를 기준으로 실행합니다. 위키에서 문서를 읽고 수정하며 실행 코드·YAML 예제·검증 입력은 [`kpl-v3` 저장소](https://github.com/k-p2p-lab/kpl-v3)에 있습니다.

## 문서 찾아보기

| 분류 | 페이지 |
| --- | --- |
| 프로젝트 | [개요](https://github.com/k-p2p-lab/kpl-v3/wiki/Project-Overview-KO) · [공통 개념·아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO) · [연구·보고](https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO) · [출판·인용](https://github.com/k-p2p-lab/kpl-v3/wiki/Publications-KO) |
| 시작과 운영 | [빠른 시작](https://github.com/k-p2p-lab/kpl-v3/wiki/Getting-Started-KO) · [Swarm 배포](https://github.com/k-p2p-lab/kpl-v3/wiki/Swarm-Deployment-KO) · [Agent 용량](https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity-KO) · [모니터링·로그](https://github.com/k-p2p-lab/kpl-v3/wiki/Monitoring-KO) |
| 실험 사용 절차 | [시나리오 라이브러리](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Library-KO) · [실행·복구](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiments-KO) · [대시보드](https://github.com/k-p2p-lab/kpl-v3/wiki/Dashboard-KO) · [토폴로지](https://github.com/k-p2p-lab/kpl-v3/wiki/Topology-KO) · [저장 결과](https://github.com/k-p2p-lab/kpl-v3/wiki/Results-KO) · [그림·비교](https://github.com/k-p2p-lab/kpl-v3/wiki/Visualization-KO) |
| 참조 | [시나리오 스키마](https://github.com/k-p2p-lab/kpl-v3/wiki/Scenario-Reference-KO) · [프로토콜 옵션](https://github.com/k-p2p-lab/kpl-v3/wiki/Protocol-Options-KO) · [워커 공격](https://github.com/k-p2p-lab/kpl-v3/wiki/Worker-Attacks-KO) · [HTTP API·SSE](https://github.com/k-p2p-lab/kpl-v3/wiki/API-KO) · [지표 정의](https://github.com/k-p2p-lab/kpl-v3/wiki/Experiment-Metrics-KO) · [대역폭](https://github.com/k-p2p-lab/kpl-v3/wiki/Bandwidth-KO) |
| 실험 예제 | [Churn과 발행](https://github.com/k-p2p-lab/kpl-v3/wiki/Churn-Publish-Example-KO) · [Prysm 점수](https://github.com/k-p2p-lab/kpl-v3/wiki/Prysm-Scoring-Example-KO) |
| 개발과 호환성 | [구현 아키텍처](https://github.com/k-p2p-lab/kpl-v3/wiki/Architecture-KO) · [개발](https://github.com/k-p2p-lab/kpl-v3/wiki/Development-KO) · [성능 근거](https://github.com/k-p2p-lab/kpl-v3/wiki/Churn-Performance-KO) · [v2 재현](https://github.com/k-p2p-lab/kpl-v3/wiki/V2-Reproduction-KO) · [v2 분석 범위](https://github.com/k-p2p-lab/kpl-v3/wiki/V2-Analysis-Coverage-KO) |

[v3 전체 문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Index-KO) · [문서 관리·이식 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Guide-KO)

## 문서 범위와 근거

이 위키에서도 프로젝트 공통 원칙과 v3 구현 계약을 구분합니다. 정확한 필드·기본값·수식·실패 처리는 해당 참조 페이지에서 관리합니다. 과거 벤치마크·검증은 당시 조건의 기록이며 현재 배포를 검증한 결과는 아닙니다.

[v3 소스](https://github.com/k-p2p-lab/kpl-v3) · [위키 로컬 편집](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Guide-KO#로컬-편집과-검증)
