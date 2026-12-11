## TTL

- 패킷이 네트워크에서 무한히 순환하는 것을 방지하기 위한 값이다.
- IPv4 패킷이 라우터를 통과할 때마다 일반적으로 TTL이 1씩 감소한다.
- TTL이 0이 되면 라우터가 해당 패킷을 폐기한다.

### Hop(홉)

- 패킷이 목적지로 이동하면서 거치는 경로의 한 단계를 의미한다.

```text
송신지 ──> Router 1 ──> Router 2 ──> Router 3 ──X 목적지
TTL=3       TTL=2        TTL=1        TTL=0
                                      패킷 폐기
```

**TTL은 패킷의 수명을 제한하는 값이고, Hop은 패킷이 이동하는 경로의 한 단계이다.**

## ICMP (Internet Control Message Protocol)

IP 프로토콜의 단점을 보완하여 오류 보고 및 네트워크 진단 기능을 제공하는 프로토콜이다.

IP 프로토콜의 특징:

- 비연결형(Connectionless) 프로토콜이다.
- 패킷 전달의 신뢰성을 보장하지 않는다.
- 자체적으로 오류 원인 및 진단 정보를 제공하지 않는다.

### 캡슐화 구조

ICMP 메시지는 IP 패킷의 데이터 영역에 포함된다. TCP나 UDP 헤더를 사용하지 않는다.

```text
ICMP 메시지:                 [ ICMP 메시지 ]
IP 패킷:          [ IP Header | ICMP 메시지 ]
Ethernet Frame: [ Ethernet Header | IP Header | ICMP 메시지 | FCS ]
```

### ICMP 메시지 종류

| 구분 | 오류 보고 메시지                 | 질의 메시지                              |
| ---- | -------------------------------- | ---------------------------------------- |
| 영문 | Error Reporting Message          | Query Message                            |
| 역할 | IP 패킷 처리 중 발생한 문제 보고 | 다른 호스트의 정보 획득 및 네트워크 진단 |

**IP는 패킷 전달을 담당하고, ICMP는 오류 보고와 네트워크 진단을 담당한다.**

## Ethernet Frame

데이터 링크 계층(2계층)에서 데이터를 전달하기 위해 사용하는 프레임이다.

### Ethernet II (DIX 2.0)

```text
| Preamble+SFD | Dst MAC | Src MAC | Type |    DATA    | FCS |
|    8 Byte    | 6 Byte  | 6 Byte  |  2 B | 46~1500 B  | 4 B |
```

| 필드            |         크기 | 역할                         |
| --------------- | -----------: | ---------------------------- |
| Preamble + SFD  |       8 Byte | 동기화 및 프레임 시작 표시   |
| Destination MAC |       6 Byte | 수신지 MAC 주소              |
| Source MAC      |       6 Byte | 송신지 MAC 주소              |
| Type            |       2 Byte | 캡슐화된 프로토콜 식별       |
| Data            | 46~1500 Byte | 전송할 데이터 및 필요한 패딩 |
| FCS             |       4 Byte | 오류 검출                    |

- 최소 프레임: 64 Byte (6 + 6 + 2 + 46 + 4)
- 최대 프레임: 1518 Byte (6 + 6 + 2 + 1500 + 4)
- Preamble과 SFD는 위 프레임 길이 계산에서 제외한다. (VLAN 태그 없는 일반 프레임 기준)

### Ethernet II와 IEEE 802.3 + IEEE 802.2

| 구분             | Ethernet II | IEEE 802.3 + IEEE 802.2 |
| ---------------- | ----------- | ----------------------- |
| 명칭             | DIX 2.0     | IEEE 802.3 / 802.2      |
| 주요 필드        | Type        | Length                  |
| 프로토콜 식별    | EtherType   | LLC 등                  |
| 802.2 LLC Header | 없음        | 있음                    |

Ethernet II는 호스트에서, IEEE 802.3은 스위치 등의 장비들에서

## ARP(Address Resolution Protocol)

IPv4 주소를 기반으로 같은 링크에 있는 장비의 MAC 주소를 알아내는 프로토콜이다.

### ARP Request

상대방의 IP 주소는 알고 있지만 필요한 MAC 주소가 없을 때 ARP Request를 전송한다.

```text
A (130.23.43.20)
        |
        | ARP Request (Broadcast)
        | "130.23.43.25의 MAC 주소는?"
        v
     같은 LAN의 장비들
        └── B (130.23.43.25)
```

| 항목                | 값                                      |
| ------------------- | --------------------------------------- |
| 전송 방식           | Broadcast                               |
| Operation           | 1 (0x0001)                              |
| Ethernet Type       | 0x0806 (ARP)                            |
| Ethernet 목적지 MAC | FF:FF:FF:FF:FF:FF                       |
| ARP 내부 목적지 MAC | 00:00:00:00:00:00 (교재 예시)           |
| ARP 메시지 크기     | 28 Byte (Ethernet/IPv4 기준, 패딩 제외) |

### Ethernet 헤더와 ARP 헤더의 목적지 MAC 차이

- Ethernet 헤더: 모든 장비에게 요청을 전달하기 위해 Broadcast MAC 주소를 사용한다.
- ARP 헤더: 알아내려는 상대방의 MAC 주소를 아직 모르기 때문에 0으로 채운다.
- Ethernet의 Type 필드는 프레임 내부에 어떤 프로토콜이 들어 있는지를 알려준다. ARP의 EtherType은 `0x0806`이다.

## 5. ARP Reply

ARP Request를 받은 목적지 호스트가 요청한 호스트에게 자신의 MAC 주소를 알려주는 응답이다.

```text
A (130.23.43.20) <──── ARP Reply (Unicast) ──── B (130.23.43.25)
     요청한 장비                                  응답 장비
```

| 항목          | 값                                  |
| ------------- | ----------------------------------- |
| 전송 방식     | Unicast (일반적인 요청에 대한 응답) |
| Operation     | 2 (0x0002)                          |
| Ethernet Type | 0x0806 (ARP)                        |
| 송신지 MAC    | 응답하는 호스트의 MAC               |
| 수신지 MAC    | 요청한 호스트의 MAC                 |

### ARP Request와 Reply 비교

| 구분      | ARP Request   | ARP Reply     |
| --------- | ------------- | ------------- |
| 역할      | MAC 주소 요청 | MAC 주소 응답 |
| 전송 방식 | Broadcast     | Unicast       |
| Operation | 1             | 2             |
| EtherType | 0x0806        | 0x0806        |

**일반적인 ARP 주소 확인 과정에서 Request는 Broadcast, Reply는 Unicast이다.**

## ARP Cache Table 업데이트

ARP Cache Table은 IP 주소와 MAC 주소의 매핑 정보를 저장하는 테이블이다. 기존 정보를 이용하여 불필요한 ARP 요청을 줄일 수 있다.

## ex)

| 장비    | IP 주소      | MAC 주소       |
| ------- | ------------ | -------------- |
| Client  | 192.168.1.10 | 1111.1111.1111 |
| Server  | 192.168.1.20 | 2222.2222.2222 |
| 다른 PC | 192.168.1.30 | 3333.3333.3333 |

```text
                 다른 PC (.30)
                       |
Server (.20) ----- Switch ----- Client (.10)

Client가 Server의 MAC 주소를 알아내기 위해 ARP Request 전송
→ Switch가 브로드캐스트 프레임을 같은 LAN의 다른 포트로 전달
```

### 기존 ARP 정보가 있는 경우

다른 PC가 ARP Request를 수신하면

- Cache Table에 Client IP 주소에 대한 기존 매핑 정보가 있으면 수신한 송신지 MAC 주소로 업데이트한다.
- 자신이 요청 대상이 아니므로 ARP Reply는 전송하지 않는다.

### 자신이 ARP Request의 대상인 경우

Server가 ARP Request를 수신하면

- ARP 요청의 목적지 IP가 자신의 IP와 일치하는지 확인한다.
- 송신지의 기존 매핑 정보가 없다면 신규 등록한다.
- 요청한 Client에게 ARP Reply를 전송한다.

Server의 ARP Cache Table에 등록되는 정보:

| IP 주소      | MAC 주소       |
| ------------ | -------------- |
| 192.168.1.10 | 1111.1111.1111 |

### 자신이 대상이 아니며 기존 정보도 없는 경우

다른 PC가 ARP Request를 수신하면

- 요청의 목적지 IP가 자신의 IP와 일치하지 않는다.
- 송신지의 기존 매핑 정보도 없다.
- Cache Table에 신규 등록하지 않고 Reply도 전송하지 않는다.

### ARP Reply를 수신한 경우

Client가 Server의 ARP Reply를 수신하면

- Server의 IP 주소와 MAC 주소를 ARP Cache Table에 신규 등록한다.
- 이후 해당 MAC 주소를 목적지 MAC으로 사용하여 데이터를 전송할 수 있다.

| IP 주소      | MAC 주소       |
| ------------ | -------------- |
| 192.168.1.20 | 2222.2222.2222 |

### ARP Cache Table 처리 조건

| 기존 송신지 정보 | 자신이 요청 대상인가? | Cache Table 처리 | Reply 전송 |
| ---------------- | --------------------- | ---------------- | ---------- |
| 있음             | O                     | 업데이트         | O          |
| 있음             | X                     | 업데이트         | X          |
| 없음             | O                     | 신규 등록        | O          |
| 없음             | X                     | 등록하지 않음    | X          |
