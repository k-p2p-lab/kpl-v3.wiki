# 워커 공격

[한국어 홈](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [시나리오 참조](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks)

시나리오 스키마 **버전 4**는 워커별 GossipSub 공격 옵션을 추가합니다. 애플리케이션의 v3 제품 이름과 별개입니다. 정적 sink와 확률적 메시지 폐기는 같은 `sink` 옵션으로 표현합니다. 연결 획득·메시지 선택·제어 메시지 동작을 각각 정의하므로, 정책 활성화를 Eclipse 성공으로 오해하지 않아야 합니다.

## 워커 구성

```yaml
version: 4
name: Probabilistic sink
seed: 42
profiles:
  attacker:
    type: worker
    sink:
      enabled: true
      probability: 0.3
    gossipsub:
      topics: [blocks]
phases:
  - {action: join, group: attackers, role: worker, profile: attacker, count: 2}
  - {action: stop-all}
```

위 최소 예제는 옵션 위치를 보여 줍니다. [전체 예제](https://github.com/k-p2p-lab/kpl-v3/tree/master/examples/attacks)는 정상 집단·발행·관측 기간·정리를 포함합니다. 정상 피어의 scoring은 별도로 명시하는 방어 설정입니다. 이 예제들이 과거 벤치마크 재현이나 공격 성공을 증명하지는 않습니다.

실행 예제의 `publish.count`는 총 메시지 수가 아니라 발행 Peer 선택 수이며 `repeat`는 단계를 반복합니다. 일반적인 8명 예제는 `count: 8`, `repeat: 15`로 120회 발행을 시도하고, publish-load는 2명·2,500회 반복으로 5,000회를 시도합니다. 1초 간격은 각 회차 안에 적용하므로 Covert Flash의 명목 발행 기간은 105초이며 30–90초 공격 구간 전·중·후를 포함합니다. 실제 준비 상태와 요청 지연에 따라 시간과 완료 여부가 달라지며 수신 성공을 보장하지 않습니다.

옵션은 profile 또는 join의 `node` 블록에서 `gossipsub`, `libp2p`, `kademlia`, `network`와 같은 수준에 둡니다. join 이외 단계의 `node`에 선언한 공격 필드는 비활성이어도 거부하며, runtime 변경은 `schedule.changes[].set`에 둡니다. phase 바로 아래 필드나 새로운 노드 타입이 아닙니다. `type: worker`는 기존대로 `full`의 별칭입니다. 활성 공격은 `role: worker`와 활성 GossipSub를 요구하며, 수신 폐기·지연은 subscribe 또는 relay 모드도 필요합니다. 비활성 템플릿을 보관할 수 있습니다.

| 규칙 | 계약 |
| --- | --- |
| 활성화 | 모든 공격의 `enabled` 기본값은 **false**입니다. 다른 필드만으로 활성화되지 않습니다. boolean인 `sink: true`/`false` 축약형은 지원하지 않습니다. |
| 확률 | 유한한 `[0,1]` 값이며 기본값은 **1**입니다. 활성 sink의 확률 1은 전체 폐기, 0과 1 사이는 확률적 폐기, 0은 공격에 의한 폐기가 없습니다. |
| 상속 | 기본 타입 → profile → inline `node` 순서로 명시한 공격 하위 필드를 병합합니다. false와 0도 상속값을 덮어씁니다. 배열은 교체하며 빈 필터 배열은 해당 제한을 해제합니다. |
| 검증 | 비활성 확률을 포함한 잘못된 선언값과 알 수 없는 필드는 거부합니다. 필드 간 조건은 최종 유효 설정으로 검사합니다. 비활성이어도 공격 필드는 버전 4가 필요하며, 버전 1–3의 기존 계약은 유지합니다. |
| Seed | 실제 피어별 seed·actor ID·공격 이름·토픽·PubSub 메시지 ID를 해시합니다. IWANT는 요청자, forwarding은 모든 경로에서 대상 수신자도 포함합니다. 같은 입력의 판단은 같지만 분산 Run 전체의 메시지 ID·시간표가 같아진다고 보장하지 않습니다. |

[타입 모델](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/attacks.go)과 [시나리오 parser](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/scenario/scenario.go)가 기준입니다. [JSON Schema 부분 정의](https://github.com/k-p2p-lab/kpl-v3/blob/master/scripts/data/scenario-v4-attack-options.schema.json)는 공격 옵션과 runtime patch를 설명하며 전체 시나리오 스키마가 아닙니다. ID 해석·유효 설정·역할/router·Go 정수/기간 한도·generation 검사는 Go validator도 필요합니다.

## 수신 정책

수신 정책은 IWANT 응답의 data를 포함한 원격 GossipSub **data**에 적용합니다. 로컬 발행·HTTP/telemetry·Kademlia·구독/제어 메시지는 제외합니다. 서명 정책과 seen ID 검사를 통과한 뒤 공격을 판단하고, 그 뒤 애플리케이션 validation·로컬 전달·라우터 캐시가 이어집니다. 의도적 폐기는 이웃을 invalid 메시지 발신자로 벌점 처리하는 reject 대신 ignore 의미를 따릅니다.

검열을 먼저 적용하고, 통과한 메시지에 sink, 다시 통과한 메시지에 지연을 적용합니다. 고려 수는 해당 단계까지 도달한 메시지를 기준으로 합니다. 일반 validation 거부·검증 과부하·실제 네트워크 손실은 별도입니다. 정책상 허용은 중계나 원격 수신의 증거가 아닙니다.

seen 캐시에 들어간 메시지는 중복 수신이나 정책 변경 때마다 다시 판단하지 않습니다. 정상적인 캐시 만료나 Peer 재생성 뒤에는 새 처리 기회가 생길 수 있습니다. 확률은 기대 비율이며 유한한 메시지 집합에서 정확한 개수를 할당하는 방식이 아닙니다.

| 옵션 | 필드와 기본값 |
| --- | --- |
| `sink` | `enabled: false`, `probability: 1`. 모든 대상 원격 data에 적용합니다. |
| `censorship` | `enabled: false`, `probability: 1`, 선택적 `topics`·`publishers`. 활성 검열에는 비어 있지 않은 제한이 하나 이상 필요합니다. |
| `messageDelay` | `enabled: false`, `probability: 1`. 활성화 시 양의 `delay`가 필요합니다. `maxPendingMessages: 1024`, `maxPendingBytes: 16777216`이며 한도는 양수입니다. |

```yaml
censorship:
  enabled: true
  probability: 1
  topics: [blocks]
  publishers:
    groups: [victim-publishers]
```

publishers를 생략하면 선택 토픽의 모든 발행자, topics를 생략하면 선택 발행자의 모든 참여 토픽이 대상입니다. 제한 없는 검열은 거부하며 sink로 표현합니다. payload의 JSON `publisher` 필드는 원 발행자 선택기가 아닙니다.

지연은 제한된 비동기 대기 작업을 사용해 제어 루프의 응답성을 유지합니다. 어느 큐 한도든 초과하면 새 지연 대상 메시지를 폐기하고 overflow를 따로 기록합니다. 취소된 대기 작업도 계산합니다. 종료 시 지연 작업과 진행 중인 라우팅 callback의 정리를 기다리며, 최종 이벤트에 이 장벽의 완료 여부를 기록합니다. 해제된 메시지는 기존 유한 validation 큐로 돌아가 `validateWorkers` 제한을 지키며, 애플리케이션 검증 전 큐 압력으로 별도 거부될 수 있습니다. 지연 해제 후 큐 포화는 validation throttling으로 기록하며, 잘못된 메시지에 대한 패널티 없이 score·연결 tag의 추적 상태를 정리합니다. 바이트 한도는 대기 data 크기이며 메시지 수로 메시지별 부가 비용도 제한합니다. 큐의 초기 설정은 실행 중 바꾸지 않습니다. 이미 대기 중인 메시지는 정책을 비활성화해도 원래 선택한 지연을 유지하며, 취소 시에는 남은 작업을 폐기합니다. 표본 지연 선택·overflow·취소 trace는 이후 정책 변경과 관계없이 선택 당시 revision을 보존합니다.

## 대상과 발행자 선택

selector는 선택적 `groups`, `nodeIds`, `peerIds` 배열을 가집니다. 배열 안에서는 OR, 비어 있지 않은 배열 사이에서는 AND입니다. 토픽과 발행자 제한도 AND입니다. 정확한 필터를 사용하며 대상을 해석하지 못했다고 모든 피어로 넓히지 않습니다.

- `publishers.peerIds`는 별도 발행 서명 ID도 포함하는 서명된 wire `From`입니다.
- 연결·제어·전달 억제·손상 메시지의 `targets.peerIds`는 transport Peer ID입니다. 그룹/Node 필터가 같은 transport ID를 공유하는 레코드 중 일부만 선택하면 모호한 대상으로 처리합니다. 연결 획득도 해당 대상을 건너뛰고 `unknown`으로 셉니다. 모든 alias가 선택되면 ready 레코드의 주소를 합쳐 하나의 transport에 대한 dial 후보로 제공합니다.
- 발행자 그룹과 Node ID는 Controller의 설정된 서명 ID registry로 해석합니다. 발행자 선택은 기본값을 포함한 strict-sign을 요구합니다. 대상 익명 발행자나 같은 서명 ID를 공유하는 노드 중 일부만 선택하는 경우는 해석 시 거부합니다. runtime prepare도 활성화 전에 해석된 ID를 검사하며, 이후 모호한 ID가 생기면 해당 Peer를 오류로 종료합니다.
- 그룹 이름은 이후 join을 포함해 같은 시나리오 generation의 선언을 가리켜야 합니다. 선언된 집단이 아직 없으면 후보를 기다립니다. ID selector는 runtime에 해석할 수 있습니다.

[내부 registry API](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#공격-대상-registry)는 살아 있는 요청자의 Run·generation으로 제한합니다. 네트워크 자동 초기화 사용 시 Peer는 실험 gateway의 인증된 `GET /controller/api/v1/attack-targets` 경로로 registry를 조회합니다. 보존된 종료 ID는 늦은 메시지 선택에 쓰되, 실제 연결은 ready 상태의 유효 후보만 시도합니다. 응답 캐시는 하나이며 최대 50,000개 ID·8 MiB로 제한하고 최소 1초 간격으로 재생성합니다. 공격 Peer는 1초마다 조회하고 받은 snapshot이 5초를 넘으면 unknown으로 처리합니다. 주기 갱신과 runtime prepare의 조회는 취소 가능한 단일 경로에서 직렬화하여 늦은 응답이 더 새 snapshot을 덮어쓰지 않도록 합니다. 해석 불가 발행자·연결 선택은 건너뛰고 수를 기록하며 payload 헤더로 추정하지 않습니다. registry 실패도 별도 기록합니다. 참가·실패·제어 네트워크 장애 시 이 해석 공백을 결과와 함께 고려해야 합니다.

## 연결과 제어 정책

| 옵션 | 필드와 동작 |
| --- | --- |
| `connectionAttack` | 기본 비활성. 비어 있지 않은 `targets`가 필요합니다. `targetConnections: 8`, `retryInterval: 1s`이며 양수입니다. 공격 피어당 서로 다른 대상 Peer 연결 목표이고 중복 연결이나 확정 mesh 멤버 수가 아닙니다. |
| `graftFlood` | 기본 비활성. 명시적인 설정 토픽이 필요하고 targets는 선택입니다. `interval: 1s`, `graftsPerPeer: 1`, `respectBackoff: false`. 개수 범위는 1–65,536입니다. |
| `ihaveSpam` | 기본 비활성. 명시적인 설정 토픽이 필요하고 targets는 선택입니다. `interval: 1s`, `idsPerRPC: 100`, `rpcsPerPeer: 1`이며 두 개수 범위는 1–65,536입니다. 로컬 캐시에 없는 ID를 광고합니다. |
| `iwantWithholding` | 기본 비활성, `probability: 1`. topics와 요청자 targets는 선택입니다. 원래 응답 가능한 개별 캐시 메시지를 IWANT 응답에서 억제합니다. |

연결 공격은 일반 발견과 병행해 대상을 향한 추가 dial을 수행합니다. 자신은 제외하고 기존 대상 연결도 세며 전체 libp2p 하드 상한을 지킵니다. 양의 하드 상한보다 큰 목표는 거부합니다. 후보가 적으면 실제 연결도 적습니다. 다음 회차는 남은 유효 후보를 이어서 순회하므로 앞쪽 후보가 연결 불가여도 뒤의 대상이 계속 배제되지 않습니다. 한 회차는 최대 8개 동시 dial과 5초 취소 deadline을 사용합니다. 다른 정상 연결을 강제로 없애지 않습니다. 후보·연결 관측 수는 회차별 합계이며 순간 gauge나 Run 전체의 고유 Peer 수가 아닙니다.

GRAFT/IHAVE는 기존 PubSub transport와 제한된 outbound queue, 기존 RPC 크기·분할을 사용합니다. 새로운 연결·로컬 mesh 멤버를 만들거나 폐기된 공격 control을 재시도하지 않습니다. 회차마다 5초 취소 deadline을 두며 충돌 처리·분할·큐 접수 중에도 확인합니다. 큰 공격 batch도 기존 분할 경계를 유지하면서 커지는 메시지 전체의 크기를 반복 계산하지 않습니다. 작업이 늦으면 설정 생성률을 보장하지 않습니다. 요청한 경우에만 GRAFT backoff를 지키며 mesh freeze는 여전히 GRAFT 전송 항목을 억제합니다. IHAVE ID가 캐시와 충돌하면 다시 생성합니다. 상대의 제한·scoring도 그대로 적용됩니다.

IWANT 억제는 캐시 내용·정상 IHAVE·eager 전달을 유지합니다. 없는 캐시 ID와 점수·peer filter·요청 제한상 응답 불가한 ID는 정책의 응답 기회로 세지 않습니다. 같은 RPC의 중복 ID는 한 번 세고 이후 유효 요청은 별도 응답 기회입니다. 억제 trace의 원격 피어는 실제 요청자입니다. 전체 sink와 함께 쓰면 캐시가 없어 응답 기회 자체가 사라질 수 있습니다.

## 전달 억제와 손상된 wire 데이터

`forwarding`은 `enabled: false`, `probability: 1`, 선택적 `topics`와 수신 대상 `targets`를 받습니다. 유효한 원격 메시지를 수신·캐시하고 로컬 구독자에게 전달한 뒤, 선택 대상의 eager/direct/fanout 데이터·캐시된 IHAVE 광고·응답 가능한 IWANT를 억제합니다. 로컬에서 발행한 메시지는 제외합니다. 같은 메시지·대상 쌍은 모든 경로에서 같은 결정적 확률 판정을 사용하므로 재시도·lazy pull에서 다시 추첨하지 않습니다. 수치는 고유 메시지 수가 아닌 전달 기회 수입니다. 대상을 해석하지 못하면 통과시키고 `unknown`을 셉니다. 이웃 연결·구독을 변경하지 않습니다. RPC 조각이 큐에 들어갈 때 필터를 적용하며 이후 정책이 바뀌어도 이미 큐에 들어간 RPC는 회수하지 않습니다. 정상 캐시 만료·재전송 제한은 유지합니다.

```yaml
forwarding:
  enabled: true
  probability: 1
  topics: [blocks]
  targets: {groups: [honest]}
```

`invalidMessage`는 이미 연결된 토픽 transport에 의도적으로 손상된 wire 데이터를 생성합니다. 필드는 `enabled: false`, 활성화 시 명시적인 비어 있지 않은 `topics`, 선택적 transport `targets`, `interval: 1s`, `messagesPerPeer: 1`(1–1,024), `mode: invalid-signature`, `payloadSize: 256`(1–1,048,576)입니다. 회차마다 5초 취소 deadline을 두고 유한한 비차단 송신 큐를 사용하며 큐 폐기를 재시도하지 않습니다. 새 연결을 dial하지 않습니다. 명시적인 주입 인터페이스이므로 로컬 `allowPublish: false`나 애플리케이션 validator가 차단하지 않습니다.

- `invalid-signature`: 호스트 서명과 고유한 공격 sequence를 가진 데이터를 만든 뒤 서명을 손상합니다. `payloadSize`는 data 바이트 수이며 완성된 RPC가 설정된 RPC 한도를 초과하면 폐기합니다. 실제 거부 여부는 수신자의 signature policy에 달려 있습니다. 별도로 지정한 애플리케이션 발행 author와 독립적으로 호스트 ID를 사용합니다.
- `malformed-protobuf`: 정상적인 길이 prefix 뒤에 잘못된 protobuf wire type 7을 가진 한 바이트를 씁니다. 이 모드에서 `payloadSize`는 영향을 주지 않습니다. 수신자는 해당 inbound PubSub 스트림을 reset하며 이후 연결은 정상 재연결 동작을 따릅니다. 초과 크기 프레임이나 메모리 고갈 생성기가 아닙니다. 해독할 수 없는 프레임에 메시지 거부나 P4 점수 사건을 만들어 넣지 않습니다.

주입 데이터는 공격자의 로컬 메시지 캐시나 정상 애플리케이션 발행 수에 들어가지 않습니다. `generatedMessages`, 큐 접수·폐기, 없는 transport, 생성 오류와 취소 불확실성은 공격 통계이며 접수만으로 상대 수신·거부·점수 벌점을 증명하지 않습니다. 기존 raw 데이터와 envelope validator의 애플리케이션 invalid 예제와 구분합니다. [손상 서명](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/invalid-signature.yaml)·[잘못된 protobuf](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/malformed-protobuf.yaml)·[전달 억제](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/forwarding-suppression.yaml) 시나리오를 참고하십시오. 정상 토폴로지에 우회 경로가 있을 수 있으므로 전달 억제 활성화만으로 전체 네트워크 손실을 보장하지 않습니다.

## 이름 있는 공격 실험 구성

| 실험 | 조합 |
| --- | --- |
| 정적 sink·degradation | 같은 sink 옵션의 확률 1 또는 0과 1 사이 값. |
| 선택 검열 | 토픽·서명 원 발행자 selector를 적용한 censorship. |
| Covert Flash | 같은 ID·세션에서 초기 비활성 sink/검열을 schedule로 활성화. 정상 피어 scoring과 워밍업 발행량은 별도로 정합니다. |
| Sybil·Eclipse | `join.count`로 공격 컨테이너를 배치하고 연결 획득·sink/검열, 필요하면 반복 GRAFT를 결합. 실제 연결·mesh 점유율을 측정하십시오. |
| Cold Boot | 같은 초기 형성 기간에 정상·공격 join job을 시작하고 두 job·readiness를 기다립니다. |
| Attack at Dawn | 공격자 배치와 대기 뒤 정상 워커를 참가시킵니다. 발견 조건과 실제 참가 시각은 실험 입력입니다. |
| 발행 부하·애플리케이션 invalid data | 기존 publish의 count·interval·parallelism. 후자는 raw data와 정상 envelope validator 조합이며 잘못된 protobuf·손상 서명을 생성하지 않습니다. |

IP collocation은 관측할 배포 조건이며 자동 boolean 공격 모드가 아닙니다. 같은 Agent에 두어도 실제 원격 IP가 같다고 단정하지 않습니다. directPeers와 동결된 topology도 방어 동작을 바꿉니다. 경로 격리 검사에 이용할 수 있지만 일반 mesh/scoring의 적응 검사와 구분합니다.

## Runtime 변경

버전 4의 `schedule.changes[].set`에는 `sink`, `censorship`, `messageDelay`, `forwarding`을 추가하며 각 객체는 `enabled`·`probability`만 받습니다. 빈 patch는 거부합니다. 옵션을 비활성화하는 경우도 포함해 모든 공격 runtime patch에는 활성 GossipSub runtime이 필요합니다. 필터·지연 시간/큐·연결·제어 생성 설정은 초기 구성으로 유지합니다.

```yaml
- action: schedule
  group: attackers
  job: attack-window
  await: false
  schedule:
    reference: phase-start
    changes:
      - after: 30s
        set: {sink: {enabled: true, probability: 1}}
      - after: 90s
        set: {sink: {enabled: false}}
```

[Covert Flash 예제](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/attacks/covert-flash.yaml)처럼 발행·background job을 공격 기간과 겹치게 구성하십시오. 기존 prepare/apply·revision·ACK·부분 실패·generation fence 계약을 유지합니다. 성공한 patch는 이후 일치하는 join에도 적용합니다. deadline은 변경 요청 시각이며 피어별 실제 적용 시각이 실행 근거입니다. 클러스터 전체의 동시 전환을 보장하지 않습니다. [profile schedule](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko#profile-schedules)을 참고하십시오.

## 관측과 근거 보존

`attack_stats` 이벤트에는 정책별 누적 `counters`, 유효 `options`, 피어별 `seed`, 정책 `revision`, `final`을 기록합니다. 변경이 있으면 일반 동작에서 최대 1초에 한 번 내보내며, 종료 시 취소된 정책 작업을 정리한 뒤 최종 기록합니다. `attack_decision`은 Peer당 초당 최대 8개 표본으로, PubSub 메시지 ID·원 발행자·토픽·결정·revision과 `sampled: true`를 포함합니다. 완전한 결정 로그가 아닙니다. 기존 telemetry 용량·관측 품질 계약도 적용됩니다. 구성한 GossipSub 공격 runtime의 정책 counter는 실제 0회에서 시작하고 정책 변경에도 누적합니다. 과거 로그에 없는 정책 값을 0으로 만들어 넣지 않습니다.

| Counter 종류 | 의미 |
| --- | --- |
| Sink·검열 | `considered`, `dropped`. 검열은 해석 불가 선택을 `unknown`으로도 기록합니다. |
| 지연 | `considered`, `selected`, `queued`, `released`, `overflow`, `canceled`, `dropped`. 큐 손실·취소와 확률 선택을 구분합니다. |
| IWANT | `considered`, `withheld`, `unknown`. 원래 응답 가능한 개별 메시지 단위입니다. |
| 연결 | 회차·후보/연결 관측·dial 시도/성공/실패. 요청 목표는 options에 남습니다. |
| 제어 생성 | 생성 GRAFT 항목 또는 IHAVE RPC/ID 수. `queuedRPCs`·`droppedRPCs`는 실제 fragment, `suppressedGrafts`는 논리 항목, `skippedRequests`는 transport 부재 요청, `sendUncertain`은 취소·실패 명령입니다. 큐 접수는 wire 전송이나 상대 수신이 아닙니다. |
| 전달 억제 | `publishConsidered`/`publishWithheld`, `ihaveConsidered`/`ihaveWithheld`, `unknown`. 대상별 기회이며 IWANT 데이터는 별도 IWANT 필터를 통과한 publish 기회입니다. |
| 손상 wire 데이터 | `generatedMessages`, `queuedRPCs`, `droppedRPCs`, `skippedRequests`, `generationErrors`, `sendUncertain`, `unknown`. 애플리케이션 발행 수를 만들지 않습니다. |
| Registry | 조회 실패. 각 정책에서도 ID 해석 불가 판단을 unknown으로 기록합니다. |

최종 `attack_stats` 이벤트에는 `policyDrainComplete`를 포함합니다. true는 이 snapshot 전에 로컬 지연 결정과 라우팅 callback의 정리가 끝났다는 뜻입니다. false이면 `drainError`를 추가하며, counter는 마지막 관측일 뿐 timeout 뒤에도 바뀔 수 있습니다. 이 필드가 telemetry 전달이나 실험 전체 coverage를 보증하지는 않습니다. 주기 이벤트에는 포함하지 않고, 과거 최종 이벤트에 필드가 없으면 정리 완료 여부는 unknown입니다.

Node metadata에는 `attackOptions`, `attackStats`, `attackStatsObservedAt`, `attackRevision`, 조회한 경우 `attackRegistryObservedAt`을 노출합니다. `pubsubAuthorId`·`pubsubAuthorMode`는 공개 서명 ID입니다. Agent는 완성된 공격 관측을 자체 revision·관측 시각으로 보존합니다. 이전 revision이나 같은 revision의 더 새롭지 않은 관측은 이를 교체하지 않으며, 불완전하거나 없는 과거 필드로 기존 counter를 새 관측인 것처럼 표시하지 않습니다. 공개 서명 ID는 명시적 익명 ID까지 독립적으로 보존하며 종료 heartbeat도 이 필드를 유지합니다. 마지막으로 관측한 counter의 기준은 최종 이벤트 스트림이며, 로컬 정책 작업의 정리 여부는 `policyDrainComplete`로 확인합니다. metadata 값은 관측 시각과 함께 확인하십시오. metadata 관측 시각은 Peer wall clock이며 이벤트 시각은 기존 telemetry의 clock·품질 필드를 따릅니다. 동기화가 유효할 때 `attack_stats`와 `attack_decision`은 `clockBasis`·`clockOffsetMs`·`clockUncertaintyMs`를 포함하며, 동기화가 만료되었거나 없으면 이 품질을 주장하지 않습니다. 이 metadata에 비공개 서명 키를 추가하지 않습니다.

기존 [session-window-v1 도달률·bounds·coverage](https://github.com/k-p2p-lab/kpl-v3/wiki/experiment_metrics_ko)를 유지합니다. 공격자의 구독은 의도적으로 수신을 무시할 수 있으므로 원래 전체 구독자 결과와 정상 수신 집단의 결과를 함께 비교하십시오. 우회 경로가 성공하면 정상 도달률이 유지될 수 있습니다. 정책 정확성·실제 공격 배치·네트워크 피해·관측 완전성을 각각 판정하십시오.

## 개발과 배포

[Peer 정책·수명](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/attacks.go), [연결·제어 생성기](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/peer/attack_network.go), [모델](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/attacks.go), [PubSub 패치 내역](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md)을 기준으로 합니다. 로컬 회귀는 directPeers로 확실한 중계 경로를 만들 수 있지만 Swarm 복원력 결과는 아닙니다. race·패치 PubSub를 포함한 [개발 검사](https://github.com/k-p2p-lab/kpl-v3/wiki/development_ko)를 수행하십시오. v4 필드와 runtime ACK를 사용하려면 Controller·Agent·Peer 이미지를 함께 재빌드·배포해야 합니다.
