## TCP

### TCP 헤더

TCP는 전송 계층(4계층)에서 연결을 관리하고 신뢰성 있는 데이터 전송을 제공하는 프로토콜이다.

- 기본 헤더: **20 Byte**
- 옵션 포함 최대 헤더: **60 Byte**
- 헤더 길이가 가변적이다.
- 연결 설정 및 종료 과정에서는 실제 사용자 데이터(Payload)가 없어도 TCP 세그먼트를 전송할 수 있다.

| 필드                       | 크기   | 역할                                       |
| -------------------------- | ------ | ------------------------------------------ |
| Source Port                | 16 bit | 출발지 포트                                |
| Destination Port           | 16 bit | 목적지 포트                                |
| Sequence Number (SN)       | 32 bit | 송신 데이터의 순서 번호                    |
| Acknowledgment Number (AN) | 32 bit | 다음에 수신하기를 기대하는 바이트의 번호   |
| Header Length (HLEN)       | 4 bit  | TCP 헤더 길이                              |
| Reserved                   | 6 bit  | 예약 영역                                  |
| Flags                      | 6 bit  | 연결 설정, 종료, 확인 등 제어              |
| Window Size                | 16 bit | 수신 측에서 광고하는 수신 가능 데이터 크기 |
| Checksum                   | 16 bit | 전송 오류 검출                             |
| Urgent Pointer             | 16 bit | 긴급 데이터 관련 위치                      |
| Options & Padding          | 가변   | 추가 기능과 헤더 길이 정렬                 |

#### TCP Flags

| Flag | 의미                                                |
| ---- | --------------------------------------------------- |
| SYN  | 연결 설정, 순서 번호 동기화                         |
| ACK  | 확인 응답 번호가 유효함을 표시                      |
| FIN  | 송신 측의 데이터 전송 종료 요청                     |
| RST  | 연결 거절 또는 강제 초기화                          |
| PSH  | 수신 데이터를 애플리케이션에 신속히 전달하도록 요청 |
| URG  | Urgent Pointer가 유효함을 표시                      |

- `SYN=1, FIN=0`: 연결을 설정하는 과정에서 사용한다.
- `FIN=1, SYN=0`: 연결을 종료하는 과정에서 사용한다.
- `SYN=0, FIN=0`: 일반적인 데이터 전송이나 ACK 등의 제어 패킷에서 나타날 수 있다.
- `SYN=1, FIN=1`: 정상적인 연결 설정·종료 흐름에 맞지 않는 비정상적인 조합이다.

> FIN은 ACK와 함께 설정될 수 있으며, SYN과 FIN이 모두 0이라고 해서 반드시 사용자 데이터가 포함된 것은 아니다. TCP Checksum은 TCP 헤더와 데이터 및 의사 헤더를 이용해 오류를 검출한다.

### TCP 연결 관리

| 단계           | 동작                              |
| -------------- | --------------------------------- |
| 데이터 전송 전 | 3-Way Handshake로 연결 설정       |
| 데이터 전송 중 | 신뢰성 확보, 오류 제어, 흐름 제어 |
| 데이터 전송 후 | 4-Way Handshake로 연결 종료       |

### TCP 연결 설정 — 3-Way Handshake

송수신 호스트가 통신하기 전에 연결 상태를 확인하고 각자의 초기 Sequence Number를 동기화한다.

```text
Client                                  Server
CLOSED                                  LISTEN
   | ----------- SYN ------------------> |
SYN_SENT                             SYN_RECEIVED
   | <-------- SYN + ACK --------------- |
ESTABLISHED                              |
   | ----------- ACK ------------------> |
                                     ESTABLISHED
```

1. Client가 SYN을 보내 연결을 요청한다.
2. Server가 SYN + ACK를 보내 요청에 응답하면서 자신의 초기 SN도 전달한다.
3. Client가 ACK를 전송하고 Server도 이를 수신하면 연결이 설정된다.

- Client와 Server의 SN은 각각 독립적으로 관리된다.
- `AN = SN + Data Length` (연속적으로 정상 수신했을 때).
- SYN 요청에 대해 RST + ACK가 반환되는 경우는 연결이 거절된 상황의 예이다.

> SYN과 FIN은 사용자 데이터가 없어도 각각 시퀀스 번호 1을 소비한다. 데이터 없는 ACK 자체는 시퀀스 번호를 증가시키지 않는다. 따라서 모든 핸드셰이크 패킷의 데이터 길이가 1인 것은 아니다. RST 응답만으로 서버 전체가 비활성 상태라고 단정할 수는 없다.

#### SN/AN 계산 예

Client의 초기 SN이 767, Server의 초기 SN이 373인 경우:

| 단계 | 방향             | SYN | ACK |  SN |       AN |
| ---- | ---------------- | --: | --: | --: | -------: |
| 1    | Client → Server |   1 |   0 | 767 | 0 (무효) |
| 2    | Server → Client |   1 |   1 | 373 |      768 |
| 3    | Client → Server |   0 |   1 | 768 |      374 |

- ② 응답에서 `AN = 767 + 1 = 768`
- ③ 응답에서 `AN = 373 + 1 = 374`

TCP 연결의 Sequence Number 등 연결 상태 정보를 악용하여 이미 설정된 통신을 가로채는 공격을 TCP Session Hijacking(4계층 세션 하이재킹)이라고 한다.

### 정상적인 트래픽 전송

SN은 전송 데이터의 시작 바이트 번호이고, AN은 다음에 기대하는 바이트 번호이다.

AN = SN + Data Size

| 전송 SN | 데이터 크기 | 수신 AN | 다음 전송 SN |
| ------: | ----------: | ------: | -----------: |
|    5000 |    500 Byte |    5500 |         5500 |
|    5500 |    600 Byte |    6100 |         6100 |
|    6100 |    300 Byte |    6400 |         6400 |

즉, SN이 5000인 데이터 500바이트를 연속해서 받았다면 다음에는 5500번 바이트부터 받기를 기대한다.

### 비정상적인 트래픽 전송과 재전송

#### 수신 확인 번호가 기대와 다른 경우

예) SN=5000, Data Size=500을 보냈을 때 AN이 5200 → 5400 → 5500으로 변화하는 상황을 보여 준다.

- AN=5200: 5199번까지 연속적으로 수신했음을 의미한다.
- AN=5400: 5399번까지 연속적으로 수신했음을 의미한다.
- AN=5500: 최초 500바이트 전체에 대한 수신 확인이 이루어졌다.
- 아직 확인되지 않은 데이터는 재전송의 대상이 될 수 있다.
- 

#### ACK가 돌아오지 않는 경우

```text
송신 측                              수신 측
  | ---- SN=5000, Data=500 Byte -----> |
  | <--- AN=5500 (전송 중 유실) ------ X
  |        타임아웃 발생               |
  | ---- SN=5000 재전송 ------------> |
  | <------------ AN=5500 ---------- |
  | ---- SN=5500, 다음 데이터 -------> |
```

- RTT (Round Trip Time): 데이터를 보내고 응답을 받기까지 걸리는 왕복 시간.
- 일정 시간 내에 확인 응답이 오지 않으면 송신 측은 재전송할 수 있다.

### 트래픽 흐름 제어와 SACK

Flow Control(흐름 제어)은 송신 측이 수신 측의 처리 능력과 버퍼 크기에 맞춰 전송량을 조절하는 기능이다.

#### Window Size와 누락된 데이터

- 예) Window Size=1500일 때 1400 Byte를 전송한다.
- 수신 측이 Window Size=5000으로 늘리면 여러 세그먼트를 연속하여 전송할 수 있다.
- SN=4400, 5800, 7200인 세그먼트를 보냈는데 SN=5800이 누락되면, 수신 측은 SN을 보고 누락 구간을 확인할 수 있다.
- SACK(Selective Acknowledgment, 선택적 확인 응답)을 사용하면 이미 수신한 데이터 구간을 별도로 알려 누락 구간 위주로 재전송할 수 있다.

#### Window Size가 0인 경우

- 수신 측이 `Window Size = 0`을 알리면 일반적인 신규 데이터 전송을 멈춘다.
- 수신 가능한 공간이 생기면 그 크기에 맞추어 전송을 재개한다.

> 실제 TCP에서 0 윈도우가 다시 열렸는지 확인하는 동작은 Zero Window Probe(제로 윈도우 탐사)이다. TCP Keepalive는 유휴 연결의 상대방이 살아 있는지 확인하는 기능이므로 구분한다.

### TCP 연결 종료 — 4-Way Handshake

TCP 연결은 양방향 송신이 각각 종료되어야 하므로 일반적으로 다음 순서로 종료된다.

```text
Client                                  Server
ESTABLISHED                          ESTABLISHED
   | ------------ FIN ----------------> |
FIN_WAIT_1                            CLOSE_WAIT
   | <----------- ACK ----------------- |
FIN_WAIT_2                               | 애플리케이션 종료 처리
   | <----------- FIN ----------------- |
TIME_WAIT                             LAST_ACK
   | ------------ ACK ----------------> |
   |                                  CLOSED
   | 2MSL 대기                           |
CLOSED
```

| 상태       | 의미                                                            |
| ---------- | --------------------------------------------------------------- |
| FIN_WAIT_1 | FIN 전송 후 상대의 확인 응답 대기                               |
| CLOSE_WAIT | 상대 FIN을 받고 로컬 애플리케이션 종료 대기                     |
| FIN_WAIT_2 | 자신의 FIN에 대한 ACK를 받고 상대 FIN 대기                      |
| LAST_ACK   | 자신의 마지막 FIN에 대한 ACK 대기                               |
| TIME_WAIT  | 최종 ACK 유실에 대비하고 지연된 이전 세그먼트가 사라지도록 대기 |
| CLOSED     | 연결이 종료된 상태                                              |

#### TIME_WAIT가 필요한 이유

- 마지막 ACK가 유실되면 Server는 FIN에 대한 ACK를 받지 못한다.
- Client가 즉시 CLOSED 상태로 전환하면 재전송된 FIN에 정상적으로 대응하기 어렵다.
- TIME_WAIT 상태에서는 재전송된 FIN에 다시 ACK를 보낼 수 있다.
- `MSL = Maximum Segment Lifetime`, `2MSL = 최대 세그먼트 생존 시간의 두 배`이다.

---

## UDP (User Datagram Protocol)

### UDP 헤더

- TCP와 달리 전송 전에 연결을 설정하는 별도의 Handshake가 없다.
- Best-Effort Delivery 방식으로 도착 여부, 순서, 재전송을 보장하지 않는다.
- 헤더는 **8 Byte 고정 길이**이다.

| 필드                  | 크기   | 의미                          |
| --------------------- | ------ | ----------------------------- |
| Source Port           | 16 bit | 송신지 포트 번호              |
| Destination Port      | 16 bit | 수신지 포트 번호              |
| Total Length (Length) | 16 bit | UDP 헤더와 데이터의 전체 길이 |
| Checksum              | 16 bit | 전송 오류 검출                |

> UDP에는 TCP와 같은 연결 설정·종료를 위한 세그먼트가 없지만, Payload가 0 Byte인 UDP 데이터그램도 전송할 수 있다. UDP Checksum은 오류 검출 기능이며 TCP처럼 오류 복구를 보장하지는 않는다.

### 2-2. Message 방식과 Stream 방식

| 구분        | UDP                           | TCP                           |
| ----------- | ----------------------------- | ----------------------------- |
| 전송 방식   | Message-oriented              | Stream-oriented               |
| 데이터 처리 | 애플리케이션 메시지 단위 유지 | 연속된 바이트 스트림으로 처리 |
| 메시지 경계 | 유지                          | 유지하지 않음                 |

- UDP: 하나의 메시지를 하나의 UDP 데이터그램으로 전송한다. 전송 계층에서 메시지를 TCP처럼 여러 세그먼트로 나누지 않는다.
- TCP: 데이터를 필요한 크기로 나누어 전송하며 수신 측에서 연속적인 바이트 스트림으로 전달한다.

```text
UDP: [Message A] [Message B] → [Message A] [Message B]
TCP: [Message A] [Message B] → [연속된 바이트 스트림]
```

## TCP와 UDP 비교

| 구분           | TCP                               | UDP                                              |
| -------------- | --------------------------------- | ------------------------------------------------ |
| 연결 방식      | 연결 지향 (Connection-oriented)   | 비연결 (Connectionless)                          |
| 연결 설정/종료 | 3-Way / 4-Way Handshake           | 별도의 Handshake 없음                            |
| Sequencing     | SN을 이용한 순서 관리             | 순서 관리 없음                                   |
| Error Control  | SN, AN 등을 이용한 확인 및 재전송 | 자체 재전송 및 오류 복구 없음                    |
| Flow Control   | Window Size 이용                  | 제공하지 않음                                    |
| 전송 대상      | Unicast                           | Unicast, Multicast, Broadcast (IPv4)             |
| 전송 단위      | 바이트 스트림                     | 메시지(데이터그램)                               |
| 헤더 크기      | 20~60 Byte (가변)                 | 8 Byte (고정)                                    |
| 주요 사용 목적 | 신뢰성 있는 데이터 전송           | 지연에 민감한 실시간 트래픽(VoIP, 멀티미디어 등) |

### 전송 대상 구분

- Unicast: 한 송신자가 특정 수신자 한 명에게 전송한다 (1:1).
- Multicast: 지정된 그룹에 속한 여러 수신자에게 전송한다 (1:N).
- Broadcast: 해당 브로드캐스트 범위의 모든 호스트에 전송한다 (1:All).

TCP는 연결 관리, 순서 관리, 확인 응답, 재전송, 흐름 제어에 필요한 정보를 헤더에 담는다. UDP는 단순한 헤더로 연결 없이 데이터그램을 전달한다.

---



## IP (Internet Protocol)

#### IP 헤더

IP헤더는 TCP 헤더와 마찬가지로 가변 길이이다.

- 기본 20 Byte, 옵션 포함 최대 60 Byte.
- Header Length는 헤더만의 길이, Total Length는 IP 헤더와 Payload를 포함한 패킷 길이이다.
- IP Header Checksum은 IP 헤더의 오류만 검출하고 Payload의 오류는 검사하지 않는다.

| 필드                     | 크기   | 역할                                      |
| ------------------------ | ------ | ----------------------------------------- |
| Version (VER)            | 4 bit  | IP 버전 구분 (IPv4, IPv6 등)              |
| Header Length (IHL/HLEN) | 4 bit  | 헤더 길이 (4 Byte 단위)                   |
| Service Type             | 8 bit  | 서비스 처리 및 QoS 관련 정보              |
| Total Length             | 16 bit | IP 헤더 + IP Payload의 크기               |
| Identification           | 16 bit | 단편화된 데이터그램 식별                  |
| Flags                    | 3 bit  | 단편화 제어                               |
| Fragment Offset          | 13 bit | 원본 IP Payload에서 해당 조각의 시작 위치 |
| Time To Live (TTL)       | 8 bit  | 라우터를 경유할 때 감소하는 값            |
| Protocol                 | 8 bit  | 상위 프로토콜 식별 (예: TCP=6, UDP=17)    |
| Header Checksum          | 16 bit | IP 헤더 오류 검출                         |
| Source IP Address        | 32 bit | 출발지 IPv4 주소                          |
| Destination IP Address   | 32 bit | 목적지 IPv4 주소                          |
| Options                  | 가변   | 선택적 제어 정보                          |

- QoS(Quality of Service)는 멀티미디어 등 트래픽에 필요한 서비스 품질 관리와 관련된다.
- 단편화 관련 핵심 필드: **Identification, Flags, Fragment Offset**.

### TCP / UDP / IPv4 헤더 길이 비교

| 프로토콜 | 헤더 크기  | 길이 관련 필드              |
| -------- | ---------- | --------------------------- |
| TCP      | 20~60 Byte | Header Length(Data Offset)  |
| UDP      | 8 Byte     | Length                      |
| IPv4     | 20~60 Byte | Header Length, Total Length |

---



## MTU와 IP 단편화

### MTU (Maximum Transmission Unit)

네트워크 링크가 한 번에 운반할 수 있는 네트워크 계층 패킷의 최대 크기이다. 교재는 Maximum Transfer Unit으로 표기한다.

- 일반적인 Ethernet MTU: **1500 Byte**
- 네트워크 환경에 따라 MTU가 달라질 수 있다.
- IPv4 패킷 크기가 경로의 MTU보다 크면 단편화가 필요할 수 있다.

### 단편화 (Fragmentation)

MTU가 큰 링크에서 MTU가 작은 링크로 IPv4 데이터그램을 보내야 할 때, 단편화를 통해 여러 작은 IP 패킷으로 나누어 전송할 수 있다.

- 송신 측에서 단편화가 발생할 수 있으며, 최종 목적지에서 재조립한다.
- 전송 중간에 각 조각을 다시 합치지 않는다.
- 단편화된 조각도 각각 IP 헤더를 가진다.

| 관련 필드       | 역할                                          |
| --------------- | --------------------------------------------- |
| Identification  | 같은 원본 데이터그램의 조각을 식별하는 값     |
| Flags           | 단편화 가능 여부와 뒤에 조각이 더 있는지 표시 |
| Fragment Offset | 원본 Payload에서 조각이 시작하는 위치를 표시  |


### 단편화 계산 예

예: 원본 IPv4 데이터그램의 Payload가 4000 Byte이고 IP 헤더가 20 Byte인 경우.

```text
원본 Total Length = 20 + 4000 = 4020 Byte
Identification = 14567
```

이를 Payload 1400, 1400, 1200 Byte로 나누면 다음과 같다.

| 조각 | 원본 데이터 범위(Byte) | Payload | Total Length | Identification | MF | Offset |
| ---- | ---------------------- | ------: | -----------: | -------------: | -: | -----: |
| 1    | 0~1399                 |    1400 |         1420 |          14567 |  1 |      0 |
| 2    | 1400~2799              |    1400 |         1420 |          14567 |  1 |    175 |
| 3    | 2800~3999              |    1200 |         1220 |          14567 |  0 |    350 |

```text
Fragment Offset = 원본 Payload에서의 시작 위치 / 8
조각 1:    0 / 8 =   0
조각 2: 1400 / 8 = 175
조각 3: 2800 / 8 = 350
```

#### 조각 2가 다시 단편화되는 경우

| 조각       | 원본 데이터 범위(Byte) | Payload | Total Length | Identification | MF | Offset |
| ---------- | ---------------------- | ------: | -----------: | -------------: | -: | -----: |
| 재단편화 A | 1400~2199              |     800 |          820 |          14567 |  1 |    175 |
| 재단편화 B | 2200~2799              |     600 |          620 |          14567 |  1 |    275 |

- 재단편화하더라도 Identification은 동일하게 유지된다.
- Offset은 바로 앞 조각이 아니라 **최초 원본 Payload의 시작점**을 기준으로 한다.
- 뒤에 원본 조각 3이 남아 있으므로 재단편화된 두 조각 모두 MF=1이다.
- 최종 목적지는 조각의 위치를 확인하여 원본을 복원한다.

---



## MTU와 MSS의 차이

### Ethernet 프레임 기준 크기

```text
| Ethernet Header | IP Header | TCP Header |  Payload  | FCS |
|      14 B       |   20 B    |    20 B    |  1460 B   | 4 B |
                  |----------- MTU 1500 B ------------|
                                           |-- MSS --|
```

- MTU: IP 헤더 + TCP 헤더 + Payload를 포함한 IP 패킷의 최대 크기(일반 Ethernet 기준).
- MSS(Maximum Segment Size): TCP 세그먼트가 담을 수 있는 사용자 데이터의 최대 크기. TCP/IP 헤더는 포함하지 않는다.

### MSS 계산

```text
MSS = MTU - IP Header - TCP Header
    = 1500 - 20 - 20
    = 1460 Byte
```

| 구분            |      크기 | 설명                                 |
| --------------- | --------: | ------------------------------------ |
| Ethernet Header |   14 Byte | 2계층 헤더                           |
| IP Header       |   20 Byte | 3계층 기본 헤더                      |
| TCP Header      |   20 Byte | 4계층 기본 헤더                      |
| TCP Payload     | 1460 Byte | 사용자 데이터                        |
| FCS             |    4 Byte | 2계층 오류 검출 정보                 |
| Ethernet MTU    | 1500 Byte | IP 패킷 크기 기준                    |
| Ethernet Frame  | 1518 Byte | 헤더와 FCS 포함 (일반 비태그 프레임) |

- 1460 Byte는 MTU=1500이고 기본 IPv4/TCP 헤더를 사용하는 경우의 값이다. 모든 네트워크에서 고정되는 값은 아니다.
