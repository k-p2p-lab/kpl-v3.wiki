# 프로토콜 설정 레퍼런스

[Wiki home](https://github.com/k-p2p-lab/kpl-v3/wiki/Home) › [한국어 문서](https://github.com/k-p2p-lab/kpl-v3/wiki/home_ko) · [영어 원문](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options)

[문서 안내](https://github.com/k-p2p-lab/kpl-v3/wiki/documentation_index_ko) · [소스 저장소](https://github.com/k-p2p-lab/kpl-v3)

이 문서는 고정 의존성 `go-libp2p-pubsub v0.13.1`, `go-libp2p-kad-dht v0.31.0`에 대한 선언형 노드 설정을 설명합니다. 각 블록은 시나리오 profile 또는 join phase의 `node`에 작성합니다. [시나리오 설정](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko)과 [프로토콜 예제](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/protocol-options.yaml)를 참고하십시오. 실험은 [Swarm](https://github.com/k-p2p-lab/kpl-v3/wiki/swarm_deployment_ko)에서 실행하며 배포 전에 `kpl scenario validate --scenario FILE`로 YAML을 검증하십시오.

Duration에는 `250ms`, `1s`, `5m` 같은 Go 문자열을 사용합니다. 포인터로 표현하는 숫자·boolean 설정은 유효한 범위에서 명시적인 `0`·`false`를 보존합니다. List와 map은 상속된 list·map 전체를 교체합니다. `score`, `peerGater`, `discovery` 같은 선택적 객체 블록도 상속된 객체 전체를 교체하므로 유지하려는 설정을 다시 작성해야 합니다. `enabled: true`가 없는 `score` 블록은 활성 profile score를 교체한 경우에도 비활성입니다.

Version 3의 [profile schedules](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko#profile-schedules)는 선택한 기존·이후 입장 Peer의 정해진 routing parameter와 네트워크 조건을 바꿀 수 있습니다. 생성 시에만 설정하는 값은 유지합니다. 지원 필드·시간 기준·대상 선택·실패 동작은 schedule 레퍼런스를 기준으로 합니다.

## PubSub 활성화와 공통 설정

이 절의 필드는 모두 `gossipsub` 아래에 둡니다. 생략한 라이브러리 선택 설정은 고정 버전의 기본값을 유지합니다. 기본 노드 preset은 아래에서 설명하는 별도 mesh 설정을 제공할 수 있습니다.

| 필드 | 동작 |
|---|---|
| `enabled` | PubSub 활성화. 기본 true이며 `boot` preset은 명시적으로 재설정하지 않으면 비활성입니다. |
| `router` | `gossipsub`(기본), `floodsub`, `randomsub`. |
| `hopwave` | 선택적 [HopWave 전달](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko#hopwave). 기본 비활성이며 `true`로만 켭니다. GossipSub router에서만 지원합니다. |
| `meshFreeze` | 실행 중 [메시 프리즈 명령](https://github.com/k-p2p-lab/kpl-v3/wiki/protocol_options_ko#mesh-freeze)을 허용합니다. 기본 false이며 GossipSub가 활성화되어야 합니다. true는 이후 동결을 허용하는 설정으로, 명령 전까지 정상 메시 형성을 유지합니다. |
| `topics` | 참여할 토픽 이름이며 기본값은 `[kpl/default]`입니다. 빈 이름은 거부합니다. 중복 이름은 처음 등장한 순서대로 한 번만 가입합니다. 발행, 피어 검색, 지표 라벨은 앞뒤 공백을 포함한 이름을 그대로 사용합니다. |
| `topicMode` | `subscribe`(기본), `relay`, `publish`. Relay는 애플리케이션 구독 없이 전달하며 publish는 참여하되 구독하지 않습니다. |
| `subscribe` | 호환 설정. `topicMode`가 없을 때 false는 publish 모드를 선택합니다. |
| `allowPublish` | 애플리케이션 발행 요청 허용. 기본 true. |
| `randomDegree`, `randomNetworkSize` | RandomSub 라우터마다 최소 전달 목표와 추정 네트워크 크기를 설정합니다. 두 값 모두 양수여야 합니다. |
| `floodPublish`, `peerExchange` | GossipSub flood 발행과 PRUNE peer exchange. 명시적인 false를 보존합니다. |
| `maxMessageSize` | 직렬화된 PubSub RPC 최대 바이트 수. 기본 1 MiB이며 0도 실제 제한값으로 전달합니다. |
| `peerOutboundQueueSize` | 양수인 Peer별 송신 RPC 큐 크기. 라이브러리 기본 32. |
| `validateQueueSize` | 양수인 수신 검증 큐 크기. 라이브러리 기본 32. |
| `validateThrottle` | 동시 비동기 검증 한도. 라이브러리 기본 8192이며 0 이상입니다. 0은 비동기 검증을 허용하지 않습니다. |
| `validateWorkers` | 양수인 검증 worker 수. 기본값은 프로세스에서 보이는 CPU 수입니다. |
| `subscriptionBufferSize` | 0 이상인 애플리케이션 구독 버퍼 크기. Topic별 설정이 우선합니다. |
| `signaturePolicy` | `strict-sign`(라이브러리 기본), `strict-no-sign`, `lax-sign`, `lax-no-sign`. Strict 정책은 선택한 서명 규칙을 수신 메시지에도 적용하며 lax 정책은 수신 서명 요건을 완화합니다. |
| `seenMessagesTTL` | PubSub seen-message cache 보존 시간. 라이브러리 기본 `2m`이며 score 전달 기록 TTL과 구분합니다. |
| `seenMessagesStrategy` | `first-seen`(라이브러리 기본) 또는 `last-seen` cache 만료 전략. |
| `messageId` | `default`는 author·sequence, `sha256`은 메시지 데이터 hash, `topic-sha256`은 길이를 앞에 붙인 topic과 데이터의 hash를 사용합니다. 내용이 같은 raw 발행은 같은 PubSub 메시지로 합쳐질 수 있습니다. |
| `scoreInspectInterval` | 점수 관측 주기입니다. 스코어링을 명시적으로 켜면 기본값은 `1s`이며 `0s`는 관측을 끕니다. 이 필드만으로 스코어링을 켜지 않습니다. 관측 중인 Peer는 정상 종료 시 진행 중인 콜백과 마지막 점수 표본 처리가 끝나기를 기다린 후 전송 큐를 닫습니다. 대기 시간은 PubSub 종료 기한 5초에 포함됩니다. 기한이 지났을 때도 끝나지 않은 콜백이 있는 경우에만 시간 초과로 처리합니다. 강제 종료 시에는 마지막 표본이 누락될 수 있습니다. |

GossipSub mesh parameter, HopWave, mesh freeze, 활성 scoring, flood 발행, peer exchange, direct peer와 PeerGater는 GossipSub router에 적용됩니다. FloodSub는 mesh feature 없는 사용자 지정 protocol ID를 사용할 수 있으며 RandomSub는 사용자 지정 protocol 목록을 지원하지 않습니다. 공통 filter, validator, message ID, publication과 discovery 정책은 공통 PubSub API를 사용합니다.

## Mesh freeze

Profile 또는 join phase의 `node` 블록에 `gossipsub.meshFreeze: true`를 설정하면 해당 Peer의 GossipSub 메시를 나중에 동결할 수 있습니다. 기본값은 비활성입니다. 메시를 형성한 뒤 시나리오 v3의 [`mesh-freeze` action](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko#mesh-freeze)을 사용하십시오. 옵션만으로 시작 시점의 빈 메시를 동결하지 않습니다. 명령은 선택한 각 Peer의 현재 모든 topic 메시를 동결하며 topic 선택이나 해제 명령은 없습니다. 반복 호출은 고정된 구성원을 바꾸지 않고 성공합니다.

Peer adapter는 vendored `WithMeshFreeze()` 옵션과 `PubSub.FreezeMesh(ctx)`를 사용합니다. 성공 응답은 PubSub 이벤트 루프에서 적용을 마쳤다는 뜻입니다. 그 이후 heartbeat의 degree 복구, score 기반 prune, opportunistic graft는 메시 구성원을 바꿀 수 없습니다. 수신 GRAFT/PRUNE, 상대 구독 해제와 Peer 제거도 고정 구성원을 추가하거나 제거하지 못합니다. 대기 중이거나 재시도할 GRAFT/PRUNE 제어 메시지는 제거합니다. 이미 송신을 위해 큐에서 꺼냈거나 전송 중인 기존 제어 메시지는 응답 뒤에 도착할 수 있으므로 네트워크 전체에 같은 순간의 차단 경계를 보장하지 않습니다.

고정 메시에는 해당 PubSub 인스턴스가 끝날 때까지 한정된 topic/Peer ID 집합이 남습니다. 연결이 끊긴 구성원을 대체하지 않으며 transport 정리와 원래의 양수·음수 점수 보존 규칙을 유지합니다. 재접속 시 협상된 프로토콜이 메시 라우팅을 지원할 때만 활성 메시 연결을 복원합니다. 로컬 구독이나 relay를 잃으면 그 topic의 참여를 중단합니다. 원래 topic에 다시 참여하면 고정 구성원을 사용하며 기존 규칙대로 발행 전용 fanout을 정리합니다. 새로 참여한 topic에는 메시 구성원을 추가하지 않지만 IHAVE/IWANT와 heartbeat gossip은 교환할 수 있습니다. Peer 프로세스를 새로 시작하면 동결되지 않은 새 메시를 만듭니다.

실제 연결과 상대 구독은 계속 사라질 수 있으므로 고정 구성원만으로 사용 가능한 링크나 메시지 전달을 보장하지 않습니다. Cache, validation, scoring, lazy gossip, fanout, direct peer, flood 발행과 선택적 HopWave 전달은 각자의 규칙대로 계속됩니다. 이미 검증 중인 메시지는 로컬 구독 해제 뒤에도 원래 PubSub 동작대로 캐시 저장과 전달을 마칠 수 있습니다. 메시를 고정할 모든 참가자에서 옵션을 켜고 명령을 보내십시오. 여러 Peer에 대한 명령은 각 Peer에 개별 적용되므로 네트워크 전체의 한 시점 snapshot을 만들지 않으며, 시간 초과나 실패 시 일부만 동결된 상태일 수 있습니다. Controller·Agent·Peer 이미지를 함께 갱신해야 합니다.

시나리오 [`topology` action](https://github.com/k-p2p-lab/kpl-v3/wiki/scenario_reference_ko#topology-formation)도 `meshFreeze: true`를 사용하여 명시적 그래프를 설치한 뒤 동결합니다. Vendored `ValidateMeshPlan`과 `SetMeshAndFreeze` API는 요청한 모든 이웃을 검사하며, 후자는 참여 중인 토픽 하나를 교체하고 Router 이벤트 루프에서 모든 로컬 토픽 메시를 원자적으로 동결합니다. 같은 동결 멤버십은 멱등이며 다른 멤버십은 충돌합니다. 기존 점수 산식과 연결 accounting은 유지하고 GRAFT/PRUNE 교환을 합성해 기록하지 않습니다.

## HopWave

HopWave는 메시지의 hop 진행에 따라 제한적인 전달과 주기적인 전파 강화를 결합하는 브로드캐스트 프로토콜입니다. 학술 참고문헌은 [Sungwook Lee와 Hongtaek Ju의 HopWave 논문, APNOMS 2026](https://github.com/k-p2p-lab/kpl-v3/wiki/publications_ko#hopwave-reference)이며 **아직 출판되지 않았습니다**. 아래 동작은 KPL의 현재 구현을 설명합니다.

KPL은 기존 점수 관측 패치를 유지하면서 고정한 GossipSub 소스 내에 HopWave를 구현합니다. 발행 대상 선택을 바꾸며 mesh 유지와 scoring은 기존 동작을 유지합니다. 이식에 사용한 소스 리비전은 아래 패치 출처 안내에 기록합니다. PubSub를 켠 boot 노드를 포함하여 참여하는 모든 profile에 설정하십시오.

```yaml
gossipsub:
  hopwave: true
  params:
    hopwaveFactor: 0.5
    hopwaveInterval: 3
    hopwaveStart: crest
```

Peer는 서드파티 Go API의 `WithHopwavePublish(true)`로 기능을 켭니다. `GossipSubParams`에 `HopwaveFactor`와 `HopwaveInterval`을 설정하고, `hopwaveStart`가 `crest`이면 `HopwaveCrestStart`를 켭니다. `WithHopwave()`는 메타정보만 활성화합니다. Go 식별자는 `hopwave`를 한 단어로 쓰며 공개 이름에 필요한 첫 글자만 대문자로 표기합니다.

전체 [HopWave 시나리오](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/hopwave.yaml)는 Swarm에서 실행합니다. `kpl scenario validate --scenario examples/hopwave.yaml`로 검증하십시오.

| `gossipsub.params` 아래 필드 | 기본값 | 계약 |
|---|---|---|
| `hopwaveFactor` | `1` | `[0, 1]`의 유한한 비율. 전체 전송 사이에는 무작위로 섞은 후보에서 `floor(유효 대상 수 × 비율)`개를 선택합니다. 양수 비율은 후보가 있으면 최소 하나를 선택합니다. 0은 전체 전송 사이의 eager 전달을 끕니다. |
| `hopwaveInterval` | `1` | `[1, 2147483647]`의 정수. 전체 전송 사이의 hop 단계 수이며 실제 시간이나 heartbeat 주기와 독립적입니다. |
| `hopwaveStart` | `trough` | Peer 기동 시 설정합니다. 이 Peer가 발행하는 메시지의 첫 송신을 `crest` 또는 `trough`로 시작합니다. |

발행자의 첫 송신을 1홉으로 셉니다. `hopwaveInterval: 3`일 때 `crest`는 **C–T–T–C–T–T–C…**, `trough`는 **T–T–C–T–T–C…** 순서로 전파합니다. 지원하는 모든 시나리오 버전에서 `hopwaveStart`를 생략하면 `trough`를 사용합니다. 주기가 1이면 어느 설정에서나 모든 홉이 Crest입니다.

Crest에서는 송신 카운터가 0이고 유효한 대상 전체를 eager 전송 대상으로 선택합니다. Trough에서는 송신 카운터가 양수이고 전달 비율로 대상을 선택합니다. 중계 Peer는 수신한 카운터를 한 단계 진행시키고 주기에 도달하면 0으로 되돌립니다. 따라서 중계 Peer의 시작 설정이 달라도 발행자가 시작한 주기를 이어갑니다. 기존 발신자·원저자 제외와 protocol·score·IDONTWANT 규칙을 적용한 뒤 direct peer와 flood-publish 대상에도 선택을 적용합니다. IWANT 응답은 송신 카운터를 담고 비율 선택을 거치지 않으며 기존 요청 자격과 재전송 한도를 따릅니다. 활성화만 하고 조정하지 않으면 기본 `1`/`1`이 전체 전송을 유지합니다.

일반 발행 전달은 `eager-push`, IWANT 응답은 `lazy-pull`을 보고합니다. 송신용 복사본을 사용하므로 구독자·캐시의 수신 값·대기 중인 push는 유지되며 반복 pull 응답도 카운터를 누적하지 않습니다. 누락·음수·overflow 카운터는 unknown을 유지하고 전체 발행 전달을 사용합니다.

HopWave가 활성화되면 라이브러리는 기본·topic별 메시지 ID callback 입력에서 이 가변 필드를 제외합니다. 전달·중복 제거·IWANT 조회에서 같은 ID를 유지하기 위한 처리입니다. 선언형 `default`, `sha256`, `topic-sha256` 정책은 이미 변하지 않는 필드를 사용합니다. HopWave 비활성 시 callback 입력은 기존과 같으므로 설정을 혼합할 때는 사용자 지정 callback도 변하지 않는 필드를 사용해야 합니다.

Wire의 `hopCount`는 **순환하는 wave 카운터**이므로 연구 지표의 절대 경로 길이를 대신할 수 없습니다. 전파 타입은 보고된 마지막 송신 방식이며 발행자부터 수신자까지의 전체 경로 분류가 아닙니다. 두 필드는 서명하지 않는 가변 보고값이며 payload·topic·author·sequence는 계속 서명합니다. KPL은 [상세 Peer 로그](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#상세-peer-로그)에 별도로 보존하며 기존 복원 경로와 eager/lazy 추정의 정의를 유지합니다. 해당 필드가 없는 과거 로그에는 관측값을 만들지 않습니다.

참조 fork처럼 GossipSub protocol ID를 유지합니다. 패치가 없는 서명 검증기는 이 wire 필드를 지원하지 않습니다. 경로 전체에 호환되는 빌드를 사용하고, 실험에 고정된 Wave 주기가 필요하면 같은 `hopwaveInterval`을 적용하십시오. 기존 protocol 설정의 사용자 지정 ID로 관측 실험을 격리할 수 있습니다. Controller·Agent·Peer 이미지를 모두 갱신해야 합니다. [패치 출처와 업그레이드 안내](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md)에서 정확한 참조 소스와 이식 범위를 확인할 수 있습니다.

### 적응형 HopWave

버전 5 시나리오에서는 각 HopWave Peer가 메시지마다 Trough 전달 비율을 결정할 수 있습니다. 프로파일이나 join 단계의 `node`에서 `gossipsub.hopwave: true`를 설정하고 `gossipsub.params` 아래에 `hopwaveAdaptive`를 추가하십시오. Wave에서는 유효한 대상 전체에 전달합니다. IWANT 응답은 기존 lazy-pull 경로를 따릅니다.

```yaml
gossipsub:
  hopwave: true
  params:
    hopwaveInterval: 3
    hopwaveFactor: 0.4
    hopwaveAdaptive:
      payloadRanges:
        - {minBytes: 1024, maxBytes: 10240, factor: 0.5}
        - {minBytes: 10240, factor: 0.7}
      retentionWindow: 60s
```

메시지 크기가 속한 구간의 비율이 `F_base`입니다. 구간 경계는 애플리케이션 페이로드의 바이트 수이며 하한은 포함하고 상한은 제외합니다. KPL envelope 메시지는 디코딩한 페이로드 길이, raw 메시지는 데이터 자체의 길이를 사용합니다. 예시에서는 1 KiB 이상 10 KiB 미만이면 `0.5`, 정확히 10 KiB이거나 더 크면 `0.7`입니다. 다른 크기에는 해당 노드의 현재 `hopwaveFactor`(예시에서는 `0.4`)를 사용합니다. 크기 구간을 생략해도 이 값이 `F_base`가 됩니다.

구간은 서로 겹칠 수 없으며 각 `factor`는 `[0, 1]` 범위의 유한한 수입니다. `minBytes`를 생략하면 0에서 시작하고 `maxBytes`를 생략하면 상한을 두지 않습니다. join 단계에서 구간 배열을 지정하면 프로파일에서 상속한 배열을 교체하고, `[]`를 지정하면 상속한 구간을 지웁니다. join 단계에서 HopWave나 GossipSub를 끄면 상속한 정책도 해제됩니다. 구간과 관측 창은 Peer 시작 시 설정합니다.

| `retentionWindow` | Trough 동작 |
|---|---|
| `0s`(기본값) | `F_base`를 그대로 적용합니다. |
| `60s` | 각 노드가 heartbeat마다 토픽별 로컬 메시를 관측합니다. 연속된 각 창의 시작 시점에 속한 피어 ID 집합을 `A`, 끝 시점의 집합을 `B`라고 합니다. 60초에 도달한 첫 heartbeat에서 창을 마칩니다. `A`가 비어 있지 않으면 유지율 `R`을 계산해 다음 창이 끝날 때까지 사용합니다. 첫 창이 끝나기 전이거나 완료된 창의 시작 집합이 비어 있으면 `F_base`를 그대로 적용합니다. |

유효한 표본의 유지율은 `R = |A ∩ B| / |A|`이며, Trough 비율은 `F = min(0.9, F_base + (1 − F_base) × (1 − R))`입니다. `A = {a,b}`일 때 `c`만 추가되면 기존 두 이웃이 모두 남으므로 `R = 1`입니다. `b`가 떠나고 `c`가 들어오면 `R = 0.5`이므로 기본 비율 `0.5`는 `0.75`가 됩니다. 기존 두 이웃이 모두 사라지면 `R = 0`이고 상한 `0.9`가 적용됩니다. 계산에는 해당 노드가 그 토픽에서 관측한 값만 사용합니다. 시나리오 전역 churn 값 `C`는 사용하지 않습니다. 계산된 비율로 앞서 설명한 Trough 정수화 및 피어 선택을 수행합니다.

[두 가지 크기를 발행하는 Swarm 예제](https://github.com/k-p2p-lab/kpl-v3/blob/master/examples/scenario-v5-adaptive-hopwave.yaml)에서 워커 한 개를 교체하기 전후의 메시지를 비교할 수 있습니다. 크기만 비교하려면 `retentionWindow: 0s`를 지정하십시오. 고정 비율 HopWave 파일럿 분석기는 고정 `I/F` 라벨로 실행을 묶습니다. 적응형 실행에는 별도의 이름을 붙여 고정 비율 비교에서 제외하십시오.

#### F 보정 기록 조회

원본 결과 ZIP의 `events.jsonl`에서 확인할 수 있습니다. 적응형 HopWave를 활성화한 Peer는 측정 중에 기존 `measurement_checkpoint`와 `measurement_stop` 이벤트의 `fields.hopwaveAdaptive`에 보정 통계를 저장합니다. 여러 메시지에 같은 F 보정이 연속 적용되면 각 전달 결정을 한 건씩 셉니다. 카운터가 0이면 해당 조건에 맞는 결정이 없었다는 뜻입니다. 이전 버전의 Peer와 고정 비율 실행에서는 이 객체를 생략합니다.

| 누적 카운터 | 같은 `runId`, `nodeId`, `sessionId`에서 세는 항목 |
|---|---|
| `troughDecisions` | Trough에서 로컬 Peer가 전달 대상을 선택한 횟수. 선택한 피어가 0개인 경우도 포함합니다. |
| `payloadAdjustments` | 페이로드 크기 구간을 적용해 `configuredFactor`와 다른 `baseFactor`를 사용한 횟수. |
| `retentionAdjustments` | 이웃 유지율을 적용해 `baseFactor`와 다른 `effectiveFactor`를 사용한 횟수. 상한 0.9로 낮아진 경우도 포함합니다. |
| `adjustments` | 두 단계 중 하나 이상에서 F가 바뀐 결정 수. 두 단계의 변화가 상쇄되거나 정수화 결과 피어 수가 같아도 한 결정당 한 번 셉니다. |
| `omittedRecords` | 구간별 상세 기록 개수 한도나 토픽·원본 PubSub ID의 길이 한도를 초과해 상세 내역을 생략한 횟수. 나머지 카운터에는 이 결정도 포함합니다. |

실행 전체의 보정 횟수는 각 세션에서 보고한 최댓값을 더해 구합니다. 마지막 체크포인트나 종료 이벤트가 누락된 세션은 마지막으로 보고된 시점까지만 합계에 반영됩니다. 다음 명령은 JSON을 한 줄씩 읽으며, 어떤 Peer도 해당 객체를 보고하지 않았으면 `null`을 출력합니다.

```sh
jq -n 'reduce (inputs | select(.fields.hopwaveAdaptive != null)) as $e
  ({}; ($e | [.runId, .nodeId, .sessionId] | @json) as $key
       | .[$key] = ([.[$key], $e.fields.hopwaveAdaptive.adjustments] | max))
  | [.[]] | add' events.jsonl
```

`records`에는 직전 체크포인트를 전송 큐에 넣은 뒤 발생한 보정 중 기록 가능한 첫 64건을 담습니다. 각 기록에는 세션 내 보정 순번(`adjustment`), Peer가 결정을 내린 시각(`at`), `topic`, 16진수 `pubsubMessageId`, 순환 카운터 `hopCount`, 세 단계의 F 값과 구간 일치 여부(`rangeMatched`)가 있습니다. `payloadBytes`는 측정한 경우, `retention`은 관측 창에서 유효한 유지율을 얻은 경우에 기록합니다. `eligiblePeers`와 `selectedPeers`는 전송 전 후보 수와 실제 선택한 수입니다. 토픽이나 원본 PubSub ID가 1,024바이트를 넘으면 해당 결정의 상세 내역을 생략합니다. 아래 명령으로 상세 기록과 해당 세션을 함께 출력할 수 있습니다.

```sh
jq -c '. as $e | .fields.hopwaveAdaptive.records[]?
  | ($e | {runId, nodeId, sessionId}) + .' events.jsonl
```

## GossipSub mesh parameter 전체 32개

`gossipsub.params` 아래에 설정합니다. 아래 기본값은 노드 preset 또는 profile을 적용하기 전의 KPL 기본값입니다.

초기 heartbeat와 direct peer 연결 타이머는 Peer context가 취소되면 종료됩니다. 주기적인 direct peer 재연결은 크기가 제한된 connector 큐를 사용하며, 큐가 가득 차면 남은 Peer는 이후 재연결 주기에 다시 시도합니다.

Router는 주소록 이벤트 구독이 실패하거나 닫혀도 취소 시점까지 주소록을 유지하고 종료 시 해제합니다. 닫힌 이벤트 스트림을 반복 조회하지 않습니다.

| 필드 | 기본값 | 의미 |
|---|---|---|
| `d` | 6 | 목표 mesh degree. |
| `dLow` | 5 | Mesh 보충 기준. |
| `dHigh` | 12 | GossipSub의 메시 정리, 수신 GRAFT 허용 및 라우터의 `EnoughPeers` 판정에 쓰는 메시 상한입니다. KPL의 연결 수나 탐색량을 설정하지 않습니다. |
| `dScore` | 4 | Pruning할 때 유지할 고득점 Peer 수. |
| `dOut` | 2 | 최소 outbound mesh 연결 수. |
| `dLazy` | 6 | 최소 gossip 대상 수. |
| `historyLength` | 5 | 메시지 cache history slot 수. |
| `historyGossip` | 3 | Gossip으로 알릴 최근 history slot 수. |
| `gossipFactor` | 0.25 | 적격 Peer 중 gossip 대상으로 선택할 비율. |
| `gossipRetransmission` | 3 | IWANT 응답에서 메시지별 재전송 한도. |
| `heartbeatInitialDelay` | `100ms` | 첫 heartbeat 전 지연. |
| `heartbeatInterval` | `1s` | Mesh 유지보수 주기. |
| `slowHeartbeatWarning` | 0.1 | 느린 heartbeat 경고에 사용하는 heartbeat 주기의 비율. |
| `fanoutTTL` | `1m` | 비활성 fanout 상태 보존 시간. |
| `prunePeers` | 16 | PRUNE에 포함하는 peer exchange 항목 수의 상한. 0이면 항목은 생략하고 backoff는 유지합니다. |
| `pruneBackoff` | `1m` | Mesh Peer pruning 후 backoff. 15회 heartbeat마다 만료 항목을 정리하며, 만료 후 해당 Peer의 heartbeat 2회분을 여유로 둡니다. |
| `unsubscribeBackoff` | `10s` | 구독 해제 뒤 PRUNE backoff. |
| `connectors` | 8 | Peer 교환(PX)과 직접 연결에 함께 사용하는 동시 연결 worker 수. |
| `maxPendingConnections` | 128 | PX와 직접 연결 요청이 공유하는 대기 큐 한도. |
| `connectionTimeout` | `30s` | 해당 연결의 timeout. |
| `directConnectTicks` | 300 | Direct peer 재연결 검사 사이 heartbeat 수. |
| `directConnectInitialDelay` | `1s` | 최초 직접 연결 요청을 큐에 넣기 전 대기 시간. |
| `opportunisticGraftTicks` | 60 | Opportunistic graft 검사 사이 heartbeat 수. |
| `opportunisticGraftPeers` | 2 | Opportunistic graft에서 선택할 최대 Peer 수. 0이면 이 보충 방식을 끕니다. |
| `graftFloodThreshold` | `10s` | 이른 반복 GRAFT에 penalty를 적용하는 기준 시간. |
| `maxIHaveLength` | 5000 | 발신 IHAVE당 ID 수와 heartbeat당 각 Peer에 요청하는 ID 수의 상한. 0이면 IHAVE 전송과 이를 통한 요청을 끕니다. |
| `maxIHaveMessages` | 10 | Peer별 heartbeat당 처리하는 IHAVE 포함 RPC 수의 상한. |
| `maxIDontWantLength` | 10 | 보내는 IDONTWANT 목록 하나 또는 받은 RPC 하나당 ID 수의 상한. 0이면 IDONTWANT 전송과 처리를 끕니다. |
| `maxIDontWantMessages` | 1000 | Peer별 heartbeat당 처리하는 IDONTWANT 포함 RPC 수의 상한. |
| `iWantFollowupTime` | `3s` | IWANT 약속을 이행하지 않아 행동 penalty를 부여하기 전 대기 시간. |
| `iDontWantMessageThreshold` | 1024 | IDONTWANT 생성 기준 메시지 바이트 수. |
| `iDontWantMessageTTL` | 3 | 받은 IDONTWANT의 ID를 보존하는 heartbeat 수. 0이면 저장하지 않습니다. 발신에는 메시지 크기와 ID 수 기준을 적용합니다. |

Degree에는 `dLow <= d <= dHigh`, `0 <= dScore <= d`, `dOut < dLow`, `dOut <= d/2` 제약이 있습니다. History는 `0 <= historyGossip <= historyLength`이며 `d`, `dHigh`, `historyLength`는 양수입니다. Heartbeat interval과 두 tick counter도 양수이고 나머지 count와 duration은 0 이상입니다. Gossip factor는 유한한 `[0,1]`, slow-heartbeat warning은 유한한 0 이상 값입니다. 0은 동작을 억제할 수 있으며 자동으로 기본값으로 바꾸지 않습니다.

`boot`에서 PubSub를 켜면 preset의 `dScore: 3`을 사용합니다. Worker preset은 v2의 `dLow: 5`, `dScore: 3`, `maxIHaveLength: 5500`, `heartbeatInitialDelay: 1s`를 상속합니다. 실제 값은 [타입 schema](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_config.go)와 [기본값 처리](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/config.go)에서 확인할 수 있습니다.

## Peer scoring: 기본 비활성

**`gossipsub.score.enabled: true`**를 설정해야 PeerScore를 설치합니다. `score` 또는 `score.enabled`를 생략하거나 false로 설정하면 스코어링과 점수 관측을 실행하지 않습니다. 비활성 블록에는 미완성 tuning을 보존할 수 있지만 잘못된 duration, 비유한 수치, 잘못된 CIDR·Peer ID와 빈 topic key는 거부합니다. 활성 구성에서는 router가 요구하는 필드 간 관계까지 검증합니다.

| `gossipsub.score` 필드 | 의미와 활성 상태 검증 |
|---|---|
| `enabled` | 명시적 활성화. 기본 false. |
| `skipAtomicValidation` | 설정하지 않은 score group을 비활성으로 둘 수 있습니다. 기본 false는 라이브러리의 전체 group 검증을 유지합니다. |
| `topicScoreCap` | 양의 topic 기여 합계에 적용할 0 이상 상한. 0은 상한 없음. |
| `appSpecificWeight` | 유한한 P5 가중치. 양수·음수 모두 가능하며 0이 아니면 `appSpecificScore`가 필요합니다. |
| `appSpecificScore.default` | 기본 P5 원점수. 생략하면 0. |
| `appSpecificScore.peers` | libp2p Peer ID에서 P5 원점수로의 map. 명시적 0도 기본값보다 우선하며 같은 Peer ID의 중복 표기는 거부합니다. |
| `ipColocationFactorWeight` | 0 이하인 P6 가중치. 0은 penalty 비활성. |
| `ipColocationFactorThreshold` | P6 가중치가 0이 아니면 최소 1. |
| `ipColocationFactorWhitelist` | Colocation penalty에서 제외할 CIDR 문자열. |
| `behaviourPenaltyWeight` | 0 이하인 P7 가중치. 0은 비활성. |
| `behaviourPenaltyThreshold` | 0 이상인 penalty counter 기준. |
| `behaviourPenaltyDecay` | P7 활성 시 `(0,1)`인 counter decay factor. |
| `decayInterval` | Counter 유지보수 주기. 최소 `1s`. |
| `decayToZero` | `(0,1)`인 counter cutoff. |
| `retainScore` | 0 이상인 연결 해제 Peer의 점수 보존 시간. 0은 보존하지 않음. |
| `seenMessageTTL` | 0 이상인 score 전달 기록 보존 시간. 0은 라이브러리 기본 `2m`을 사용하며 `gossipsub.seenMessagesTTL`과 구분합니다. |
| `thresholds` | 아래 threshold 블록. |
| `topics` | 정확한 참여 topic 이름에서 아래 TopicScore 블록으로의 map. 활성 score key는 참여 topic을 가리켜야 합니다. |

P5는 선택한 원점수에 `appSpecificWeight`를 곱합니다. Peer별 map이 default보다 우선하며 각 Peer 인스턴스에서 값은 고정됩니다. Key는 시나리오 node ID·group·profile 이름이 아닌 libp2p Peer ID입니다. 모든 원점수와 가중치 적용 결과는 유한해야 합니다. Callback은 불변 메모리 map을 읽으며 네트워크 요청을 하지 않습니다.

활성 selective validation에서 `decayInterval`/`decayToZero` group 전체를 생략하면 `1s`/`0.01`을 적용합니다. 비활성 time-in-mesh group 전체를 생략하면 안전한 `timeInMeshQuantum: 1s`를 적용합니다. 이 ticker·나눗셈 설정의 명시적 `0s`는 거부합니다. 고정 라이브러리의 selective validator가 허용하는 panic 조건을 막기 위한 기본값이며 scoring 가중치를 켜지는 않습니다.

```yaml
gossipsub:
  topics: [kpl/default]
  score:
    enabled: true
    skipAtomicValidation: true
    appSpecificWeight: 1
    appSpecificScore:
      default: 2
    topics:
      kpl/default:
        skipAtomicValidation: true
        topicWeight: 1
        timeInMeshWeight: 0.01
        timeInMeshQuantum: 1s
        timeInMeshCap: 100
```

### PeerScore threshold 전체

`gossipsub.score.thresholds` 아래에 설정합니다.

| 필드 | 제약과 동작 |
|---|---|
| `skipAtomicValidation` | 설정하지 않은 threshold group 허용. 기본 false. |
| `gossipThreshold` | Gossip 전달의 0 이하 score 기준. |
| `publishThreshold` | `gossipThreshold` 이하. 이보다 낮으면 flood/fanout 발행을 억제합니다. |
| `graylistThreshold` | `publishThreshold` 이하. 이보다 낮으면 메시지 처리를 억제합니다. |
| `acceptPXThreshold` | Peer exchange를 수락하는 데 필요한 0 이상 score. |
| `opportunisticGraftThreshold` | Opportunistic graft를 위한 0 이상 mesh score 중앙값 기준. |

### TopicScore parameter 전체

`gossipsub.score.topics.<참여-topic>` 아래에 설정합니다.

| 필드 | 의미 |
|---|---|
| `skipAtomicValidation` | 설정하지 않은 score group 허용. 기본 false. |
| `topicWeight` | Topic 전체 기여의 0 이상 배수. |
| `timeInMeshWeight` | 0 이상 P1 가중치. 0은 비활성. |
| `timeInMeshQuantum` | 양수인 mesh 시간 제수. |
| `timeInMeshCap` | P1 활성 시 양수인 상한. |
| `firstMessageDeliveriesWeight` | 0 이상 P2 가중치. |
| `firstMessageDeliveriesDecay` | P2 활성 시 `(0,1)`인 factor. |
| `firstMessageDeliveriesCap` | P2 활성 시 양수인 counter 상한. |
| `meshMessageDeliveriesWeight` | 0 이하 P3 전달 부족 가중치. |
| `meshMessageDeliveriesDecay` | P3 활성 시 `(0,1)`인 factor. |
| `meshMessageDeliveriesThreshold` | P3 활성 시 양수인 전달 목표. |
| `meshMessageDeliveriesCap` | P3 활성 시 양수인 counter 상한. |
| `meshMessageDeliveriesActivation` | P3 활성 시 최소 `1s`. |
| `meshMessageDeliveriesWindow` | 0 이상인 near-first 전달 계측 기간. |
| `meshFailurePenaltyWeight` | 0 이하 P3b sticky mesh-failure 가중치. |
| `meshFailurePenaltyDecay` | P3b 활성 시 `(0,1)`인 factor. |
| `invalidMessageDeliveriesWeight` | 0 이하 P4 invalid-delivery 가중치. |
| `invalidMessageDeliveriesDecay` | 설정된 P4 group에서 `(0,1)`인 factor. Atomic validation에서는 가중치가 0이어도 필요합니다. |

비활성 가중치 항목을 포함해 모든 score 부동소수점 값은 유한해야 합니다. Topic score 블록을 생략하면 해당 topic은 점수를 계산하지 않습니다. 전체 group 검증에서는 가중치가 0이어도 유효한 time-in-mesh quantum과 invalid-delivery decay를 제공하십시오. 비활성이면 토폴로지 UI에 **Peer scores: Disabled**로 표시합니다. 활성 점수 snapshot은 node/network/snapshot API와 SSE의 `peerScores`에 있습니다. Router 관측값이며 실험 결과의 고정 기대값은 아닙니다.

### 스코어 구성 항목 측정

Scoring은 계속 명시적으로 활성화해야 합니다(`gossipsub.score.enabled: true`). 양수 `scoreInspectInterval`(활성 시 기본 `1s`)마다 가중치를 적용한 P1~P7 기여도를 기록하며 `0s`는 inspection을 끕니다. 기존 총점도 유지합니다. P3b와 topic 상한 조정값을 별도로 제공하여 총점과 비교할 때 해당 효과가 숨겨지지 않도록 합니다.

| 항목 | 기록하는 기여도 |
|---|---|
| P1 | 상한을 적용한 정수 time-in-mesh quantum 수 × 시간 가중치 × topic 가중치. mesh 밖에서는 0. |
| P2 | 최초 메시지 전달 counter × 전달 가중치 × topic 가중치. |
| P3 | 전달 부족분의 제곱 × 전달 가중치 × topic 가중치. router의 전달 페널티 활성 flag가 참일 때만 적용. |
| P3b | 보존된 mesh 실패 counter × 실패 가중치 × topic 가중치. |
| P4 | 잘못된 메시지 counter의 제곱 × 해당 가중치 × topic 가중치. |
| P5 | 애플리케이션 점수 × 애플리케이션 가중치. |
| P6 | router가 이미 임계값·제곱을 적용한 IP colocation factor × 가중치. |
| P7 | 행동 임계값 초과분의 제곱 × 행동 가중치. |
| Topic cap | 모든 topic 기여도를 합산한 뒤의 상한 조정값. 상한에 걸리지 않으면 0. |
| Total | 같은 측정 쌍에 대한 실제 router 총점. |

각 관측에서 P5 애플리케이션 점수와 P6 IP colocation factor는 라우터가 해당 총점 계산에 사용한 값을 그대로 씁니다. Topic 항목은 점수를 매기는 topic 전체를 합산합니다. 가중치가 0이면 측정된 0이며, 측정 누락·inspection 비활성은 빈 구간입니다. Router inspector와 동일하게 연결 해제 후 보존 중인 상대 Peer 점수도 포함합니다. P3는 prune 후에도 활성 상태일 수 있으며, P3b는 상한이 적용된 총점에서 정확히 역산할 수 없습니다. 고정한 libp2p-pubsub 소스에 [점수 관측 확장](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/KPL-CHANGES.md)을 적용하여 실제 활성 flag·누적 counter·snapshot 시각을 제공합니다. Router의 점수·감쇠·라우팅 산식은 유지하며, 늦게 실행된 callback이 최신 측정을 되돌리지 못하도록 합니다.

Inspection마다 관측 Peer당 `peer_score` 이벤트 하나에 유효한 상대 Peer들의 항목별 count/mean/min/max를 기록합니다. 개별 상대 Peer·topic 행렬은 직렬화하지 않아 관측자·상대·topic 조합 수만큼 이벤트 크기가 늘어나지 않도록 합니다. 기존 telemetry 버퍼·유실 보고와 로컬 우선 결과 저장을 따릅니다. Node 상태에는 최신 `scoreSample`도 보고하며, Controller는 기존 5초 관측 주기에 측정 쌍 수로 가중한 그룹 통계를 `observations.jsonl`에 기록합니다. 측정 시각이 `max(30초, 검사 간격 × 2 + 5초)`보다 오래됐거나 관측 시각보다 5초 넘게 앞서면 전체 및 그룹별 관측에서 해당 구성요소와 함께 측정한 대상별 총점을 모두 제외합니다. 최신 상태 보고는 `reporting`에 계속 포함합니다. 총점만 보내는 구버전 Peer는 상태 보고 시각을 기준으로 합니다. 그룹은 **관측자** 기준입니다.

점수 표본은 각 Peer 프로세스 내 inspection 순번을 포함하므로 시계 offset이 뒤로 보정되어도 Agent가 더 최신인 표본이나 빈 snapshot을 거부하지 않습니다. `observedAt`은 신선도 판단과 분석에 사용할 실제 보정 시각을 유지하며, 순서를 맞추려고 앞으로 당기지 않습니다. [점수 API 필드](https://github.com/k-p2p-lab/kpl-v3/wiki/api_ko#score-components)를 참고하십시오.

**Saved Results → Metrics → GossipSub → Peer Scores**에 구성 항목별 그래프와 P3b·상한 조정·같은 표본의 총점 그래프를 추가합니다. 기존 전체 총점 그래프도 유지합니다. 그룹 선은 관측자마다 동일 비중이 아니라 실제 측정 쌍 수로 가중합니다. 반복 실험 그래프는 Run별 동일 비중과 기존 표본 표준편차 음영을 사용합니다. 기존 이미지 저장 기능으로 그래프를 내보낼 수 있으며 Run ZIP에는 이벤트와 관측값이 보존됩니다. 총점만 저장한 과거 기록에서 이 항목들을 복원할 수는 없습니다. Controller·Agent·Peer를 함께 업데이트해야 합니다.

## PeerGater parameter 전체 11개

`gossipsub.peerGater` 블록을 지정하면 검증 부하 gate를 설치합니다. 블록을 생략하면 비활성이며 PeerScore와 독립적입니다. 기본값은 고정 라이브러리의 `DefaultPeerGaterParams`를 사용합니다.

| 필드 | 기본값·제약 |
|---|---|
| `threshold` | 0.33. 유한한 양수인 throttled/validated 메시지 비율 기준. |
| `globalDecay` | `ScoreParameterDecay(2m)`. `(0,1)`인 유한한 factor. |
| `sourceDecay` | `ScoreParameterDecay(1h)`. IP별 통계의 `(0,1)`인 유한한 factor. |
| `decayInterval` | `1s`. 최소 `1s`. |
| `decayToZero` | 0.01. `(0,1)`인 유한한 factor. |
| `retainStats` | `6h`. 0 이상이며 0은 보존하지 않음. |
| `quiet` | `1m`. Throttle 없이 지낸 뒤 gate를 끄기까지 최소 `1s`. |
| `duplicateWeight` | 0.125. 유한한 양수. |
| `ignoreWeight` | 1. 유한한 1 이상 값. |
| `rejectWeight` | 16. 유한한 1 이상 값. |
| `topicDeliveryWeights` | Topic에서 weight로의 map. 유한한 양수 값. |

## Filter, topic과 protocol 선택

| `gossipsub` 아래 경로 | 설정과 동작 |
|---|---|
| `topicOptions.<topic>` | `messageId`, `subscriptionBufferSize`, `validator`. Key는 참여 topic이어야 합니다. Topic별 ID·buffer 설정이 전역 설정보다 우선하며 buffer에는 subscribe 모드가 필요합니다. |
| `peerFilter` | Peer-ID 목록 `allow`, `deny`, `topics.<topic>.allow/deny`. 전역·topic allow 제한을 모두 적용하며 어느 쪽 deny도 우선합니다. 빈 allow 목록은 allow 제한을 두지 않습니다. |
| `directPeers` | GossipSub direct peer의 `/p2p/<Peer ID>`로 끝나는 transport multiaddress. Peer 컨테이너에서 접근할 수 있어야 하며 direct-peer 관계의 양쪽에 대칭적으로 설정해야 합니다. |
| `subscriptionFilter` | Topic `allowlist` 또는 정규식 `pattern`, 선택적인 수신 구독 RPC당 양수 `maxSubscriptions`. 설정된 자신의 topic도 filter를 통과해야 합니다. |
| `blacklist` | 최초 Peer-ID 목록 `peers`. `ttl` 생략은 Peer 인스턴스 내 영구 보존입니다. 양수 TTL이면 Add/Contains가 다른 ID의 만료 항목도 `min(ttl, 1m)` 간격당 최대 한 번 정리합니다. 별도 background 정리 worker는 필요하지 않습니다. |
| `protocols` | 순서가 있는 `{id, features}` 목록. ID는 중복 없는 `/` 시작 문자열입니다. Feature는 `mesh`, `px`, `idontwant` 또는 단독 `none`이며 PX/IDONTWANT에는 mesh가 필요합니다. |
| `protocolMatch` | `exact`(기본) 또는 `prefix`. Prefix에는 명시적 protocol 목록이 필요하며 가장 긴 일치 prefix의 capability를 적용합니다. |

알려진 protocol ID에서 feature 목록을 생략하면 라이브러리의 feature 대응을 사용합니다. Feature를 선언하지 않은 사용자 지정 ID에는 mesh feature가 없습니다. 같은 실험의 Peer는 호환되는 wire protocol과 message ID 정책을 사용해야 합니다.

### 메시지 validator와 RPC inspector

`defaultValidators`는 공통 validator 목록이며 `topicOptions.<topic>.validator`는 해당 topic의 validator를 추가합니다. 제공한 validator는 모두 검증에 참여합니다. 각 validator는 다음 필드를 지원합니다.

| 필드 | 의미 |
|---|---|
| `result` | 검사 성공 시 `accept`(기본), `reject`, `ignore`. |
| `failureResult` | 검사 실패 시 `reject`(기본) 또는 `ignore`. Reject는 invalid-message 점수에 반영되며 ignore는 전달 성공을 의미하지 않습니다. |
| `minBytes`, `maxBytes` | PubSub 메시지 데이터의 0 이상 바이트 범위. 최소는 최대 이하이며 envelope 데이터에는 인코딩 overhead가 포함됩니다. |
| `pattern` | 메시지 데이터에 적용하는 Go 정규식. |
| `format` | `any`(기본), `json`, KPL `envelope`. Envelope는 필수 ID·run·publisher와 양수 timestamp를 검사합니다. |
| `delay` | 0 이상인 인위적 검증 지연. 취소된 작업은 ignore를 반환합니다. |
| `timeout` | 0 이상인 validator timeout. `0s`는 라이브러리의 timeout 없음 동작입니다. |
| `concurrency` | 양수인 validator별 동시 실행 한도. 라이브러리 기본 1024. |
| `inline` | 검증 경로에서 동기 실행. 기본 false. |
| `basicSeqno` | 기본 false. True이면 메모리 nonce 저장소로 라이브러리의 기본 sequence validator를 사용합니다. 기본·strict-sign 정책이 필요하며 이전·반복 sequence는 ignore, 잘못된 sequence는 `failureResult`로 처리합니다. |
| `useValidatorData` | 내용 검사 후 프로세스 내부 `ValidatorData.result`로 accept/reject/ignore를 선택할 수 있습니다. |

`rpcInspector`는 수신 RPC envelope를 검사합니다. 선택적인 0 이상 `maxMessages`, `maxSubscriptions`, `maxControlEntries`, `maxMessageIds`, `maxBytes`를 넘으면 거부하며 0도 실제 0 제한입니다. `rejectPeers`는 지정한 Peer ID 발신자를 거부합니다. Control entry는 IHAVE·IWANT·GRAFT·PRUNE·IDONTWANT protobuf entry 수이며 message ID 수는 IHAVE·IWANT·IDONTWANT의 참조 합계입니다. 바이트 제한에는 protobuf 직렬화 RPC 크기를 사용합니다.

### Discovery, author와 publication

`gossipsub.discovery`를 생략하거나 `mode: none`으로 지정하면 토픽 탐색이 꺼집니다. `discovery: {mode: controller}`를 지정하면 Controller 후보를 libp2p에 제공합니다. 빈 블록 `{}`을 명시해도 `controller`를 사용합니다. `routing` 모드는 Kademlia를 사용하고 namespace 앞에 run ID를 붙입니다. 이 모드에는 Kademlia와 provider 기능·저장소가 필요합니다. [최초 bootstrap](https://github.com/k-p2p-lab/kpl-v3/wiki/topology_ko#bootstrap과-topic-discovery)은 독립적으로 동작합니다.

탐색을 켜면 [libp2p PubSub](https://github.com/k-p2p-lab/kpl-v3/blob/master/third_party/go-libp2p-pubsub/discovery.go)가 참여 중인 각 토픽을 약 1초마다 확인합니다. 라우터의 `EnoughPeers(topic, 0)`이 false인 동안 조회를 반복할 수 있습니다. 예를 들어 한 토픽에 GossipSub 피어 4명만 있으면 각 피어의 메시 이웃은 최대 3명으로 `dLow` 기본값 5보다 적습니다. 따라서 모두 연결된 상태에서도 조회가 이어질 수 있습니다. `limit`은 조회 한 번에 받을 후보 수를 제한합니다. 커넥터는 실제 연결 시도에 별도로 backoff를 적용합니다.

`discovery.ttl`은 양수 advertisement TTL이며 `limit`은 요청할 양수 결과 한도입니다. Controller discovery의 TTL은 실제 광고를 새로 만들지 않는 callback의 갱신 주기이며 Controller 생존 판단은 계속 Agent 보고를 따릅니다. 선택적인 `connector`는 지수 connection backoff를 설정합니다.

| Connector 필드 | Connector 블록이 있을 때 기본값 |
|---|---|
| `cacheSize` | 100. 양수. |
| `dialTimeout` | `2m`. 양수. |
| `minBackoff`, `maxBackoff` | `10s`, `1h`. 양수이며 최소는 최대 이하. |
| `timeUnit` | `1s`. 양수. |
| `base` | 5. 유한한 1 초과 값. |
| `offset` | `0s`. 0 이상. |
| `jitter` | `full` 또는 `none`. 기본 full. |
| `seed` | 1. Backoff jitter의 정수 seed. |

Connector 블록이 없으면 libp2p 기본 connector를 사용합니다. Routing discovery는 DHT admission·storage·provider·refresh 설정의 영향을 받습니다.

`author`는 Peer transport identity와 별도로 PubSub author를 선택합니다. 필드는 `peerId`, base64 libp2p-marshaled `privateKey`, 또는 `noAuthor`입니다. Peer ID를 함께 제공하면 private key와 일치해야 하며 ID만으로 서명 author를 지정하면 host peerstore에 해당 key가 있어야 합니다. `noAuthor: true`는 다른 두 필드와 충돌하며 unsigned 서명 정책과 모든 topic의 content 기반 message ID가 필요합니다. 명시적 private key는 저장된 시나리오와 다운로드 archive에 포함되므로 실험용 key를 사용하십시오.

`publish`는 애플리케이션의 각 발행을 설정합니다.

| 필드 | 동작 |
|---|---|
| `readinessMinPeers` | Payload·timestamp 생성 전에 검사하는 0 이상 최소 `pubsub.ListPeers(topic)` 수. 알려진 원격 topic Peer 수이며 upstream `MinTopicSize`의 mesh 조건이나 수렴 보장이 아닙니다. |
| `readinessTimeout` | 최대 `10s`인 선택적 양수 시간입니다. `readinessMinPeers`가 필요합니다. 라우터가 연결된 토픽 Peer 수를 집계하는 대기 시간도 포함하며 전체 발행 요청 기한 안에서 적용합니다. |
| `local` | 기본값은 false입니다. true이면 현재 프로세스 안에서만 발행하고 원격 준비 확인을 건너뜁니다. 세션 지표와 연구 지표 모두 이 발행을 원격 전달 계산에서 제외합니다. |
| `validatorData` | 프로세스 내부 map. 지원하는 `result`는 accept/reject/ignore이며 `useValidatorData`인 validator가 필요합니다. P2P wire에 직렬화하지 않습니다. |
| `author` | 같은 identity 필드를 사용하는 발행별 author override. Private key와 signing 정책이 필수이며 `noAuthor` 또는 `local: true`와 함께 사용할 수 없습니다. |

## Kademlia 설정

아래 필드는 모두 `kademlia` 아래에 있으며 Kademlia 활성 시 적용합니다. 라이브러리 datastore·provider interface는 아래 이름 있는 정책으로 제공합니다.

| 필드·group | 의미 |
|---|---|
| `enabled`, `mode` | 기본 활성. Mode는 기본 `server` 또는 `client`, `auto`, `auto-server`. |
| `protocolPrefix` | 기본 `/k-p2p-lab/v3`. DHT protocol prefix. |
| `protocolId` | 정확한 V1 protocol override. Prefix·extension과 상호 배타적입니다. |
| `protocolExtension` | Prefix 뒤에 붙이는 extension. |
| `bucketSize` | 양수 bucket 용량. KPL 기본 20. |
| `concurrency` | 양수 lookup 병렬 수. |
| `resiliency` | 0 이상 lookup resiliency. |
| `lookupCheckConcurrency` | 양수인 동시 routing-table admission 검사 수. |
| `routingTableLatencyTolerance` | 0 이상 Peer 지연 admission 기준. 고정된 upstream v0.31.0은 이 옵션을 받지만 routing table을 고정 `1m` 기준으로 생성하므로 설정한 override는 적용되지 않습니다. 설정 호환성을 위해 필드는 유지합니다. |
| `routingTableRefreshPeriod` | 양수 자동 routing-table refresh 주기. |
| `routingTableRefreshTimeout` | 양수 refresh query timeout. |
| `maxRecordAge` | 0 이상 value-record 최대 age. |
| `disableAutoRefresh`, `disableProviders`, `disableValues` | 각 DHT 기능의 명시적 비활성화 switch. |
| `optimisticProvide`, `optimisticProvideJobsPoolSize` | Optimistic provide 활성화와 양수 백그라운드 job pool 크기. |
| `bootstrapTimeout`, `bootstrapRetryInterval` | KPL 최초 transport bootstrap 예산·재시도 주기. 기본 `60s`·`1s`, 모두 양수. |
| `bootstrapSource`, `bootstrapPeers` | DHT bootstrap 원천인 `none`, `static`, `controller`. Static에는 transport `/p2p/<Peer ID>` multiaddress가 필요하며 controller는 run 범위 bootstrap Peer를 읽습니다. KPL 최초 transport bootstrap과 별도로 DHT 복구 bootstrap을 설정합니다. |
| `queryFilter`, `routingTableFilter`, `addressFilter` | 각각 `policy`, `allowCIDRs`, `denyCIDRs`를 포함합니다. 아래 설명을 참고하십시오. |
| `routingTableDiversity` | `enabled`, 양수 `maxPerCpl`, 양수 `maxForTable`. 블록이 있으면 기본 활성이고 생략한 한도는 고정 라이브러리 기본값을 사용합니다. |
| `datastore` | `memory`(기본 동작) 또는 `null`. Memory는 Peer별 저장소로 컨테이너 종료 시 소멸하며 null은 기록을 버립니다. |
| `validator` | `mode: default`는 기본 `pk`·`ipns`를 유지하고 namespace를 추가할 수 있습니다. `mode: namespaced`는 전체 namespace map을 지정합니다. `namespaces.<이름>`은 `public-key`, `ipns`, `bytes`, `reject` 중 선택합니다. |
| `providerStore` | `mode: manager`(기본 동작) 또는 `null`. Manager는 양수 `cleanupInterval`, `cacheSize`를 받으며 null은 provider 기록을 버리고 해당 tuning을 받지 않습니다. |
| `requestHook` | `none`(기본) 또는 수신 DHT 요청 INFO log를 남기는 `log`. |

Filter policy는 `all`(빈 값·기본), `public`, `private`, `non-loopback`입니다. Query/routing-table의 public/private는 해당 라이브러리 filter를 사용하며, 특히 라이브러리의 private query는 비어 있지 않은 주소 목록을 모두 허용합니다. 정확한 실험 주소 범위에는 CIDR 제한을 사용하십시오. Address filter는 주소별로 적용합니다. 어느 주소든 deny CIDR에 포함되면 query/routing-table 후보 전체를 거부하며 allow 목록은 일치하는 IP가 최소 하나 필요합니다. `non-loopback`은 private unicast를 포함해 loopback이 아닌 global-unicast IP를 요구합니다.

DHT bootstrap source를 생략하면 라이브러리 option 기본값을 유지하며 KPL 최초 Controller bootstrap을 대체하지 않습니다. 명시적으로 빈 static 목록 또는 `none`을 설정하면 DHT 복구 bootstrap Peer를 제공하지 않습니다. `public-key` 정책은 `pk` namespace에서만, `ipns`는 `ipns` namespace에서만 사용합니다. `bytes` record validator는 불투명 값을 수락하고 바이트 사전식 순서에서 가장 큰 후보를 선택하며 `reject`는 모든 record를 거부합니다. 이 정책은 프로토콜 동작을 설정하며 DHT Put/Get/Provide 시나리오 action을 추가하지는 않습니다.

정확한 `protocolId: /ipfs/kad/1.0.0`을 포함한 표준 `/ipfs` namespace에는 upstream 제약인 bucket size 20, value/provider 활성, 표준 `pk`·`ipns` validator만 적용합니다. 사용자 지정 실험 prefix 또는 정확한 protocol ID에서는 다른 정책을 사용할 수 있습니다. 사용자 지정 exact ID에서는 upstream 기본 namespace 검사가 tuning을 거부하지 않도록 내부 검증 prefix도 설정하며, 지정한 정확한 wire ID는 유지합니다. Public address filter는 Swarm의 private overlay 주소를 제외할 수 있으므로 실험 네트워크에 맞는 filter를 선택하십시오.

## 구현 경계

Schema는 [공통 노드 설정](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/config.go), [GossipSub parameter](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_config.go), [PubSub 정책](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/gossipsub_policies.go), [scoring](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/score_config.go), [Kademlia 정책](https://github.com/k-p2p-lab/kpl-v3/blob/master/internal/model/kademlia_config.go)으로 나뉩니다. Runtime adapter는 대응하는 `internal/peer` 파일에 있습니다.


Scalar struct 필드는 typed schema로 제공합니다. Go 함수나 interface를 받는 라이브러리 옵션에는 이 문서의 이름 있는 정책을 사용합니다. 임의 score 함수·validator·store·discovery provider·feature test·tracer·request hook 및 Kademlia `WithCustomMessageSender` 구현에는 코드 확장이 필요하며 YAML은 Go 코드를 실행하거나 임의 구현을 로드하지 않습니다. KPL telemetry tracer와 Peer 네트워크 격리는 유지하여 실험 시스템 안에서 protocol 동작을 관측합니다.

## 워커 공격 옵션

스키마 v4는 일반 프로토콜 설정과 별도의 워커별 수신·연결·제어 정책을 추가합니다. 필드와 관측의 기준은 [워커 공격](https://github.com/k-p2p-lab/kpl-v3/wiki/worker_attacks_ko)입니다. Scoring은 별도의 정상 피어 방어 설정으로 유지합니다.
