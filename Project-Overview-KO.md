<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/k-p2p-lab/kpl-v3/images/logo.png" alt="K-P2PLab 로고" width="200">

  <h1>K-P2PLab</h1>

  <p>
    <strong>K-P2PLab: 피어별 컨테이너 격리를 제공하는 중앙 오케스트레이션 기반 탄력적 다중 호스트 P2P 테스트베드</strong>
  </p>

  <p>
    <b>개요</b> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO">개념</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO">연구</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3/wiki/Publications-KO">출판·인용</a> ·
    <a href="https://github.com/k-p2p-lab/kpl-v3">공개 구현체</a>
  </p>
</div>


---

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/Home-KO) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/Project-Overview)

## 개요

**K-P2PLab**은 통제된 실험 조건에서 피어 투 피어(P2P) 네트워크를 구성하고 실행하며 분석하는 연구용 테스트베드입니다. 실제 P2P 소프트웨어를 피어별 컨테이너에서 실행하고, 중앙에서 실험을 조정하면서 여러 호스트에 워크로드를 분산합니다.

이 페이지는 통합 K-P2PLab 위키의 **프로젝트 개요**입니다. 프로젝트의 목표, 설계 원칙, 개념 아키텍처, 발전 과정과 연구 논문으로 연결합니다.

> **실험 제어는 중앙에서, 피어 실행은 분산해서 수행합니다.**
>
> 플랫폼은 실험을 중앙에서 조정하며, 실험 대상 P2P 메시지는 피어 사이에서 교환됩니다.

## 문서 범위

| 알고 싶은 내용 | 기준 문서 |
| --- | --- |
| 프로젝트의 목적과 버전 발전 | 이 페이지 |
| 설계 원칙, 역할, 공통 아키텍처 | [공통 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO) |
| 실험 설계, 관측의 의미와 결과 보고 원칙 | [연구 설계와 결과 보고](https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO) |
| 플랫폼 논문, 활용 연구, 버전별 인용 | [출판물과 인용](https://github.com/k-p2p-lab/kpl-v3/wiki/Publications-KO) |
| 설치, 설정, 실행·복구, 결과 분석 | [v3 문서 안내][v3-docs] |
| 문서를 어느 저장소·파일에 작성할지 | [위키 문서 관리 기준](https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Guide-KO) |

이 위키 안에서 프로젝트 공통 개념·연구 맥락과 v3 구현 계약을 구분합니다. 주제가 겹치면 개념에서 v3 기준 문서로 연결하고 명령·기본값·수식을 복제하지 않습니다. `kpl-v3` 저장소의 README는 위키로 연결하며 소스 코드와 실행 예제는 `kpl-v3`에 둡니다.

## 현재 v3의 주요 기능

[v3 기능과 사용 순서][v3-docs]에서 배포, Agent 용량 설정, 실행·복구, 관측과 결과 분석 문서를 찾을 수 있습니다.

## 설계 원칙

[공통 개념의 설계 원칙](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO#설계-원칙)을 참고하십시오.

## 용량과 워크로드 배치

[용량과 배치의 개념](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO#용량과-워크로드-배치)과 [v3의 설정·스케줄링 규칙][v3-capacity]을 구분해 설명합니다.

## 개념 아키텍처

[공통 개념의 아키텍처 그림](https://github.com/k-p2p-lab/kpl-v3/wiki/Concepts-KO#개념-아키텍처)은 역할을, [v3 아키텍처][v3-architecture]는 실제 구성 요소를 설명합니다.

## 실험 주기

[연구 설계의 실험 주기](https://github.com/k-p2p-lab/kpl-v3/wiki/Research-KO#실험-주기)에서 질문부터 결과 비교까지의 흐름을 설명합니다.

## 프로젝트 발전 과정

K-P2PLab은 여러 연구 구현을 거치며 발전했습니다. 각 버전은 같은 연구 계보를 공유하지만 아키텍처, 실험 제어와 측정 기능은 서로 다릅니다.

| 버전 | 중심 내용 | 공개 여부 |
| :---: | :--- | :--- |
| **v3** | 시나리오 기반 제어, Peer별 컨테이너 격리, 실시간 관측과 저장 결과 분석. | [공개 소스 저장소][v3-repo]. |
| **v2** | 다중 호스트 P2P 실험과 토폴로지 분석을 위한 후속 플랫폼 설계. | [플랫폼 논문][v2-paper]; 소스 코드는 공개하지 않음. |
| **v1** | P2P 네트워크 구성과 토폴로지 분석을 위한 최초 플랫폼. | [플랫폼 논문][v1-paper]; 소스 코드는 공개하지 않음. |

설치, 설정, 지원 기능과 구현별 제한사항은 해당 저장소와 논문을 참고하십시오.

---

<div align="center">
  <sub>
    <b><a href="https://github.com/k-p2p-lab">K-P2PLab</a> · <a href="https://comnet.kmu.ac.kr">컴퓨터네트워크 연구실</a></b>, <i><a href="https://www.kmu.ac.kr">계명대학교</a>, 대한민국 대구</i>
  </sub>
</div>

[v3-capacity]: https://github.com/k-p2p-lab/kpl-v3/wiki/Agent-Capacity-KO
[v3-repo]: https://github.com/k-p2p-lab/kpl-v3
[v3-architecture]: https://github.com/k-p2p-lab/kpl-v3/wiki/Architecture-KO
[v1-paper]: https://doi.org/10.22670/knom.2024.27.2.40
[v2-paper]: https://doi.org/10.23919/APNOMS67058.2025.11181317
[v3-docs]: https://github.com/k-p2p-lab/kpl-v3/wiki/Documentation-Index-KO
