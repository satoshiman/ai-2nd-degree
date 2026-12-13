---
title: "Buổi 6 - TCP (tiếp) và bài tập"
description: "Ghi chú buổi 6 môn Nhập môn mạng máy tính: chương 3 - TCP (tiếp) và bài tập."
date: 2026-12-13
---

# Buổi 6 - TCP (tiếp) và bài tập

- **Ngày**: 13/12/2026
- **Môn**: Nhập môn mạng máy tính (IT005.G13.CN2.TTNT)
- **Giảng viên**: Đỗ Thị Hương Lan
- **Lịch học**: Chủ nhật, 8h00 - 11h45
- **Nội dung**: Chương 3 - TCP (tiếp) và bài tập

## Ôn lại: Giao thức và dịch vụ tầng vận chuyển

- Cung cấp ==truyền thông luận lý (logical communication)== giữa các **tiến trình** trên các host khác nhau.
- Các giao thức vận chuyển hoạt động trên các **thiết bị đầu cuối**:
  - **Bên gửi**: chia các messages (thông điệp) thành các ==segments== và chuyển xuống tầng mạng.
  - **Bên nhận**: ghép các segment thành messages, chuyển đến tầng ứng dụng.
- 2 giao thức chính: ==TCP== và ==UDP==.

### Tổng kết về Multiplexing, demultiplexing

- Ghép kênh/tách kênh (multiplexing, demultiplexing): ==dựa trên giá trị trong header== của segment, datagram.
  - **UDP**: tách kênh chỉ sử dụng ==destination port number==.
  - **TCP**: tách kênh sử dụng ==4 thông tin== - source và destination IP addresses, port numbers (bộ tứ 4-tuple).
- Ghép kênh/tách kênh hoạt động ở ==tất cả các tầng==.

## TCP

### Tổng quan

TCP được mô tả trong các RFCs: 793, 1122, 2018, 5681, 7323.

- **Point-to-point**: 1 bên gửi, 1 bên nhận.
- ==Tin cậy, dữ liệu đúng thứ tự theo byte==.
- **Full duplex data**: ==luồng dữ liệu 2 chiều== trong cùng một kết nối.
  - **MSS**: maximum segment size - ==độ dài tối đa của 1 segment==.
- ==ACKs tích lũy== (cumulative ACKs).
- **Cơ chế pipelining**: điều khiển tắc nghẽn và điều khiển luồng với ==window size==.
- **Hướng kết nối**: handshaking - trao đổi các thông điệp ==thiết lập và đóng kết nối==.
- **Flow controlled**: bên gửi không gửi nhiều làm ==quá tải bên nhận==.

### 4 cơ chế chính của TCP

```mermaid
mindmap
  root((TCP))
    Truyền tin cậy
      Không sai, không mất, đúng thứ tự
      Seq, Checksum, ACK
      ⭐ Retransmit Timer
    Quản lý kết nối
      Thiết lập, đóng, khởi động lại kết nối
      SYN, FIN, RST
    Điều khiển luồng
      Không truyền quá khả năng nhận
      Rwnd
    Quản lý tắc nghẽn
      Không truyền quá nhanh gây nghẽn
      Cwnd, ssthresh, Tahoe, Reno
      ⭐ Slow Start, CA, Fast Recovery
```

- **Truyền tin cậy** (reliable transfer): đảm bảo ==không sai, không mất, đúng thứ tự== - dùng Seq, Checksum, ACK và ==Retransmit Timer==.
- **Quản lý kết nối** (connection management): ==thiết lập, đóng, khởi động lại kết nối== - dùng cờ SYN, FIN, RST.
- **Điều khiển luồng** (flow control): không truyền ==quá khả năng nhận== - dùng **Rwnd** (receive window).
- **Quản lý tắc nghẽn** (congestion management): không truyền quá nhanh gây nghẽn - dùng **Cwnd**, **ssthresh**, các phiên bản Tahoe/Reno và các pha ==Slow Start, Congestion Avoidance (CA), Fast Recovery==.

### Cấu trúc của TCP segment

```mermaid
packet-beta
0-15: "source port #"
16-31: "dest port #"
32-63: "sequence number"
64-95: "acknowledgement number"
96-99: "head len"
100-103: "not used"
104: "C"
105: "E"
106: "U"
107: "A"
108: "P"
109: "R"
110: "S"
111: "F"
112-127: "receive window"
128-143: "checksum"
144-159: "urgent data ptr"
160-191: "options (variable)"
192-223: "application data (variable)"
```

- **sequence number**: đếm theo ==byte của dữ liệu trong byte stream (không phải đếm segment)==.
- **acknowledgement number**: seq # của ==byte kỳ vọng nhận tiếp theo==; bit **A** bật = segment này là một ACK.
- **receive window**: điều khiển luồng - ==số byte bên nhận sẵn sàng chấp nhận==.
- **head len** (data offset): độ dài của TCP header, tính theo đơn vị ==từ 32 bit (4 byte)== - trường này chỉ 4 bit nên biểu diễn được giá trị $5$ đến $15$:
  - Không có options: header = 20 byte → head len = $20/4 = 5$.
  - Options tối đa: header = 60 byte → head len = $15$.
  - Cần trường này vì ==options có độ dài thay đổi== - bên nhận phải biết header kết thúc ở đâu để tìm điểm bắt đầu của application data.
- **checksum**: Internet checksum.
- **C, E**: thông báo tắc nghẽn (congestion notification).
- **U, P**: urgent data và push data now (ít dùng).
- **RST, SYN, FIN**: quản lý kết nối (connection management).
- **options**: TCP options - ==độ dài thay đổi, tối đa 40 byte== ($60 - 20$ byte header cố định), độ dài luôn là bội số của 4 byte (padding bằng NOP nếu thiếu). Một số option phổ biến:
  - **MSS** (maximum segment size): báo kích thước segment tối đa bên nhận chấp nhận - chỉ gửi trong gói ==SYN== lúc thiết lập kết nối.
  - **Window scale**: nhân trường receive window lên $2^n$ lần - vì receive window chỉ 16 bit (tối đa 65.535 byte), muốn cửa sổ lớn hơn phải dùng option này (RFC 7323).
  - **SACK** (selective acknowledgment): báo các dải byte đã nhận không liên tục để bên gửi chỉ gửi lại phần bị hổng (RFC 2018).
  - **Timestamps**: gắn nhãn thời gian để đo RTT chính xác và chống seq trùng - PAWS (RFC 7323).
  - **EOL** (end of options) và **NOP**: đánh dấu kết thúc / đệm cho đủ bội số 4 byte.
- **application data**: dữ liệu ứng dụng gửi vào TCP socket (độ dài thay đổi).

### Truyền tin cậy (Reliable data transfer)

- TCP dùng ==ACK tích lũy (cumulative ACK)==, ==không có NAK== - ACK n nghĩa là "đã nhận đúng tất cả các byte có seq < n" (giống tinh thần rdt2.2: ACK trùng đóng vai trò NAK).
- **Truyền theo thứ tự**: dùng ==sequence number== và ==ACK==.
- **Truyền lại (retransmission)**:
  - Segment **lỗi** → bên nhận báo lại bằng ==ACK== (ACK trùng - duplicate ACK).
  - Segment **bị mất** → ==timeout== - bên gửi hết giờ thì gửi lại.

![Không gian số thứ tự bên gửi TCP: cửa sổ N gồm 4 vùng - đã gửi đã ACK, đã gửi chưa ACK (in-flight), dùng được chưa gửi, chưa dùng được - và vai trò của sequence number, acknowledgement number trong segment 2 chiều](../assets/tcp-khong-gian-seq-ben-gui.png)

- **Segment đi ra từ bên gửi**: mang ==sequence number== của byte đầu tiên trong data.
- **Segment đi ra từ bên nhận**: mang ==acknowledgement number== + cờ ==A== - báo byte kế tiếp đang chờ.
- **Không gian seq bên gửi** chia 4 vùng theo cửa sổ $N$:
  - **Sent, ACKed** (xanh lá): đã gửi và đã được xác nhận.
  - **Sent, not-yet ACKed** (vàng): đã gửi, đang trên đường - ==in-flight==.
  - **Usable but not yet sent** (xanh dương): trong cửa sổ, được gửi ngay.
  - **Not usable** (xám): ngoài cửa sổ, chưa được gửi.

### Ví dụ: sequence numbers và ACKs

- Thông điệp tầng ứng dụng: ==9000 bytes== (byte #0 đến byte #8999).
- Mỗi segment chứa tối đa ==2000 bytes== → chia thành **5 segments**: `0-1999`, `2000-3999`, `4000-5999`, `6000-7999`, `8000-8999`.

| Segment | Bên gửi - sequence number  | Bên nhận - ACK |
| ------- | -------------------------- | -------------- |
| 1       | `Seq = 0`, length = 2000B  | `ACK = 2000`   |
| 2       | `S = 2000`, length = 2000B | `ACK = 4000`   |
| 3       | `S = 4000`, length = 2000B | `ACK = 6000`   |
| 4       | `S = 6000`, length = 2000B | `ACK = 8000`   |
| 5       | `S = 8000`, length = 1000B | `ACK = 9000`   |

> [!NOTE]
>
> - ==Seq = số thứ tự byte đầu tiên== của segment ("tôi gửi cho bạn từ byte #2000").
> - ==ACK = byte kế tiếp bên nhận mong đợi== ("tôi đã nhận đến #1999, giờ muốn byte #2000") - đây chính là ACK tích lũy.
> - Segment cuối chỉ có 1000 byte ($8999 - 8000 + 1$) nên `S = 8000, length = 1000B` và ACK tổng = 9000.

### Ví dụ: trao đổi seq/ack giữa 2 host

![Trao đổi TCP segment giữa host A và host B: A gửi 30 byte với seq 42 và ACK 79, B vừa ACK vừa gửi 50 byte, rồi A ACK lại](../assets/tcp-seq-ack-trao-doi-2-host.png)

- **A gửi 30B**: `Seq = 42` (data bắt đầu từ byte 42), `ACK = 79` (A đang chờ byte 79 từ B).
- **B trả lời**: `Seq = 79` (gửi data tiếp nối từ byte 79), `ACK = 72` ($= 42 + 30$, đã nhận hết 30 byte của A), `data = 50B` → ==piggyback==: 1 segment vừa chở data vừa mang ACK.
- **A ACK lại 50B**: `Seq = 72` (không gửi data mới nhưng seq vẫn tiếp nối: $42 + 30$), `ACK = 129` ($= 79 + 50$, đã nhận hết 50 byte của B).

> [!TIP]
> Cách tính nhanh: ==ACK mới = Seq đối phương + số byte data nhận được==; ==Seq mới = byte đầu tiên chưa được bên kia ACK==.

### Các trường hợp truyền lại

![Hai kịch bản truyền lại TCP: trái - mất ACK nên timeout gửi lại Seq=92; phải - ACK trễ, timeout gửi lại Seq=92 và bên nhận trả ACK tích lũy 120](../assets/tcp-cac-truong-hop-truyen-lai.png)

**Kịch bản 1 - mất ACK**: A gửi `Seq=92, 8 bytes` → B trả `ACK=100` nhưng ==ACK bị mất== → A hết giờ (timeout) → gửi lại `Seq=92, 8 bytes` → B trả lại `ACK=100`.

- Bên nhận phát hiện ==gói trùng== nhờ seq number: gói `Seq=92` gửi lại có cùng dải byte đã nhận → bỏ data trùng, chỉ gửi lại ACK.

**Kịch bản 2 - timeout khi ACK chỉ bị trễ**: `SendBase=92`, A gửi liền 2 segment `Seq=92, 8 bytes` và `Seq=100, 20 bytes` → timeout, A gửi lại `Seq=92, 8 bytes`. Các `ACK=100` và `ACK=120` của B đến trễ vẫn cập nhật cửa sổ: `SendBase=92 → 100 → 120`.

- ==ACK tích lũy==: B nhận gói `Seq=92` trùng thì trả lại ==ACK tích lũy cho byte 120== (`send cumulative ACK for 120`) - xác nhận cả 2 segment ($92 + 8 + 20 = 120$), `SendBase` tiến thẳng tới 120.

**Kịch bản 3 - ACK tích lũy "cứu" ACK bị mất**: A gửi liền 2 segment `Seq=92, 8 bytes` và `Seq=100, 20 bytes` → `ACK=100` ==bị mất== nhưng `ACK=120` vẫn đến được → A coi như cả 2 segment đã được xác nhận, ==không cần gửi lại==, gửi tiếp `Seq=120, 15 bytes`.

![Kịch bản ACK tích lũy: ACK=100 bị mất nhưng ACK=120 đến được nên xác nhận luôn cả 2 segment, không cần truyền lại](../assets/tcp-ack-tich-luy.png)

- Đây là sức mạnh của ==ACK tích lũy==: mất một ACK ở giữa không sao, miễn ACK sau đó (mang số lớn hơn) còn đến được.

### Truyền lại nhanh (Fast retransmit)

> [!NOTE]
> Khi bên gửi nhận được ==3 ACK yêu cầu cùng segment== (3 duplicate ACKs), bên gửi **gửi lại segment được yêu cầu ngay**, ==không cần chờ timeout==.

- Nhận 3 ACK trùng lặp nghĩa là bên nhận đã nhận được ==3 segment đến sau một segment bị thiếu== → segment đó nhiều khả năng bị mất → truyền lại.

Ví dụ: A gửi `Seq=92, 8 bytes` (đến được) rồi `Seq=100, 20 bytes` (==bị mất==) và tiếp 3 segment nữa (đều đến được). B mỗi lần nhận segment sau lỗ hổng lại trả `ACK=100` - 3 ACK trùng → A gửi lại `Seq=100, 20 bytes` ngay, trước khi hết timeout.

![Truyền lại nhanh TCP: segment Seq=100 bị mất, 3 ACK=100 trùng lặp khiến bên gửi truyền lại ngay mà không chờ hết timeout](../assets/tcp-truyen-lai-nhanh.png)

### Điều khiển luồng (Flow control)

- **Vấn đề**: điều gì xảy ra nếu tầng mạng truyền dữ liệu ==nhanh hơn tốc độ tầng ứng dụng lấy dữ liệu ra khỏi bộ đệm của socket==? → bộ đệm bên nhận bị tràn.
- **Flow control**: bên nhận ==kiểm soát bên gửi==, sao cho bên gửi không làm ==tràn bộ đệm của bên nhận== bằng cách truyền quá nhiều, quá nhanh.
- Data từ sender đi lên chồng giao thức bên nhận: IP code → TCP code → ==TCP socket receiver buffers== → application process lấy data ra khỏi buffer.

**Cơ chế với rwnd**:

- **Bên nhận** thông báo ==dung lượng bộ đệm còn trống== qua trường `rwnd` (receive window) trong TCP header.
- **Bên gửi** ==giới hạn lượng dữ liệu được gửi== theo `rwnd` nhận được → đảm bảo bên nhận không bị quá tải.

![Bộ đệm phía bên nhận TCP: RcvBuffer gồm buffered data và free buffer space - rwnd là phần trống còn lại](../assets/tcp-bo-dem-ben-nhan.png)

- `RcvBuffer`: tổng kích thước bộ đệm nhận; `rwnd` = ==phần còn trống== = `RcvBuffer` − data đang đệm.
- `rwnd` được đặt trong trường **receive window** của TCP segment (xem lại [cấu trúc segment](#cấu-trúc-của-tcp-segment)) - nghĩa là mỗi segment/ACK gửi về đều mang theo thông báo cửa sổ nhận mới nhất.

### SACK - xác nhận chọn lọc (Selective Acknowledgment)

- **Vấn đề của ACK tích lũy**: ACK chỉ báo được ==byte liên tục cuối cùng đã nhận== - nếu byte 100-199 mất nhưng 200-499 đã về, bên nhận chỉ nói "tôi còn thiếu từ 100" mà không báo được phần đã có → bên gửi phải gửi lại cả vùng 100-499.
- **SACK** (RFC 2018): TCP option cho phép bên nhận báo ==các block byte đã nhận không liên tục== (non-contiguous) - bên gửi chỉ truyền lại đúng ==phần hổng==.
- 2 option liên quan:
  - ==**SACK Permitted**==: gửi trong gói **SYN** lúc handshake - thông báo "tôi có hỗ trợ SACK". Chỉ xuất hiện trong SYN/SYNACK, cả 2 phía đều phải bật thì mới dùng được.
  - ==**SACK**==: gắn vào segment ACK, mang các block `[Left Edge, Right Edge)` - mỗi block là một dải byte đã nhận đầy đủ (Left Edge = byte đầu của dải, Right Edge = byte tiếp sau cuối dải). Tối đa 4 block trong 1 option.

**Quan sát bằng Wireshark**:

- Trong gói **SYN**: mục `TCP Options` sẽ có `SACK permitted` (kèm MSS, Window scale, Timestamps).
- Trong gói **ACK** khi có lỗ hổng: `TCP Options > SACK` liệt kê `left edge` / `right edge` của từng block đã nhận.
- Trường `Acknowledgment number` vẫn là ==ACK tích lũy== (byte tiếp theo của phần liên tục) - SACK chỉ bổ sung thông tin vùng **đã nhận phía sau lỗ hổng**, không thay thế cumulative ACK.
- Ví dụ đọc SACK: `ACK=100, SACK block [120, 200)` nghĩa là "vẫn thiếu byte 100-119, nhưng đã nhận đủ 120-199" → bên gửi chỉ cần truyền lại 20 byte thiếu thay vì gửi lại từ 100.

> [!TIP]
> Trong Wireshark có thể lọc `tcp.options.sack` để chỉ xem các gói mang SACK block, hoặc `tcp.options.sack_perm` cho các gói SYN có SACK Permitted.

### Quản lý kết nối (Connection management)

- Trước khi trao đổi dữ liệu, bên gửi/bên nhận ==handshake - bắt tay==:
  - ==Đồng ý thiết lập kết nối== - mỗi bên đều biết bên kia sẵn sàng thiết lập kết nối.
  - ==Đồng ý về các thông số kết nối== - ví dụ: bắt đầu từ seq #s nào.

![Trạng thái kết nối TCP ở client và server: connection state ESTAB, các biến kết nối gồm seq # hai chiều và rcvBuffer size ở cả 2 đầu](../assets/tcp-trang-thai-ket-noi.png)

- Sau khi thiết lập, cả 2 phía duy trì **trạng thái kết nối (connection state)**: `ESTAB` và các **biến kết nối (connection variables)**:
  - `seq #` chiều client-to-server, `seq #` chiều server-to-client.
  - `rcvBuffer` size ở cả server và client.
- Phía code socket:
  - **Client**: `Socket clientSocket = newSocket("hostname", "port number");`
  - **Server**: `Socket connectionSocket = welcomeSocket.accept();`

#### Bắt tay 3 bước (3-way handshake)

![Sơ đồ bắt tay 3 bước TCP: client gửi SYN seq=x, server trả SYNACK seq=y ack=x+1, client trả ACK ack=y+1 - trạng thái chuyển SYNSENT/SYN RCVD sang ESTAB ở cả 2 phía](../assets/tcp-3-way-handshake.png)

| Bước | Gói tin                                                                                                                       | Trạng thái chuyển tới |
| ---- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| 1    | Client chọn seq khởi đầu `x`, gửi **SYN** (`SYNbit=1, Seq=x`)                                                                 | Client: `SYNSENT`     |
| 2    | Server chọn seq khởi đầu `y`, gửi **SYNACK** (`SYNbit=1, Seq=y, ACKbit=1, ACKnum=x+1`) - vừa báo seq của mình vừa ACK gói SYN | Server: `SYN RCVD`    |
| 3    | Client gửi **ACK** (`ACKbit=1, ACKnum=y+1`) - segment này ==có thể chứa luôn data== client→server                             | Cả 2: `ESTAB`         |

- Nhận được SYNACK → client biết ==server đang sống==; nhận được ACK → server biết ==client đang sống==.
- `x` và `y` là ==số thứ tự khởi đầu (initial sequence number - ISN)== do mỗi bên tự chọn - đây chính là "đồng ý thông số kết nối" của handshake.
- Code phía 2 đầu:
  - **Client**: `clientSocket = socket(AF_INET, SOCK_STREAM)` → `clientSocket.connect((serverName, serverPort))` - `connect()` chính là hành động bắt đầu handshake.
  - **Server**: `serverSocket = socket(AF_INET, SOCK_STREAM)` → `bind(('', serverPort))` → `listen(1)` → `connectionSocket, addr = serverSocket.accept()` - `accept()` trả về socket riêng cho kết nối mới.

#### Đóng kết nối

![Sơ đồ đóng kết nối TCP 4 bước: client gửi FIN, server ACK rồi gửi FIN, client ACK - trạng thái client FIN_WAIT_1/2, TIMED_WAIT; server CLOSE_WAIT, LAST_ACK](../assets/tcp-dong-ket-noi.png)

Đóng kết nối cần ==4 bước== (mỗi bên tự đóng chiều gửi của mình - FIN + ACK riêng):

| Bước | Gói tin                                 | Ý nghĩa                                              |
| ---- | --------------------------------------- | ---------------------------------------------------- |
| 1    | Client → Server: `FINbit=1, seq=x`      | `clientSocket.close()` - client xin đóng chiều gửi   |
| 2    | Server → Client: `ACKbit=1, ACKnum=x+1` | Server xác nhận FIN - server ==vẫn có thể gửi data== |
| 3    | Server → Client: `FINbit=1, seq=y`      | Server xin đóng chiều gửi của mình                   |
| 4    | Client → Server: `ACKbit=1, ACKnum=y+1` | Client xác nhận FIN của server                       |

Trạng thái phía **client** (bên chủ động đóng):

- `ESTAB` → `FIN_WAIT_1`: đã gửi FIN, ==không gửi được nữa nhưng vẫn nhận data==.
- `FIN_WAIT_2`: đã nhận ACK, chờ FIN của server.
- `TIMED_WAIT`: đã gửi ACK cuối, ==chờ 2 × max segment lifetime== trước khi `CLOSED` - phòng trường hợp ACK cuối bị mất và server gửi lại FIN.

Trạng thái phía **server** (bên bị động):

- `ESTAB` → `CLOSE_WAIT`: nhận FIN, đã ACK - ==vẫn có thể gửi data== nốt.
- `LAST_ACK`: đã gửi FIN của mình, ==không gửi được nữa==, chờ ACK cuối → `CLOSED`.

## Địa chỉ IPv4

### Cấu trúc địa chỉ IPv4

- Địa chỉ IP là ==địa chỉ logic== được sử dụng trong giao thức IP của lớp Network.
- Địa chỉ IPv4 gồm ==32 bit nhị phân==, chia làm ==4 octet== (1 octet = 8 bit).

```text
 octet 1 | octet 2 | octet 3 | octet 4
 8 bit   | 8 bit   | 8 bit   | 8 bit
<--------------- 32 bit --------------->

<--- NETWORK ID ---><----- HOST ID ---->
```

- Địa chỉ gồm 2 phần: ==NETWORK ID== (định danh mạng) và ==HOST ID== (định danh máy trong mạng).

### Cách viết và đọc địa chỉ IPv4

- Viết dạng ==dotted decimal==: mỗi octet đổi sang số thập phân ($0$ đến $255$), nối bằng dấu chấm - vd `192.168.1.10`.
- **Subnet mask**: dải ==bit 1 liên tục từ trái sang== đánh dấu phần NETWORK ID, phần bit 0 còn lại là HOST ID - viết `255.255.255.0` hoặc gọn `/24`.
- Vì sao cần mask? Vì địa chỉ IP tự nó ==không cho biết== network kết thúc ở bit nào - mask quyết định chỗ chia NETWORK ID / HOST ID.

**Bài tập**: `255.255.255.240` có bao nhiêu bit 1?

- A. 24
- B. 26
- C. 28
- D. 30

<details>
<summary>Lời giải</summary>

```text
255 = 11111111   → 8 bit 1
255 = 11111111   → 8 bit 1
255 = 11111111   → 8 bit 1
240 = 11110000   → 4 bit 1
                  ──────────
                  28 bit 1
```

→ Mask **/28**: 28 bit cho NETWORK ID, còn $32 - 28 = 4$ bit cho HOST ID → mỗi mạng có $2^4 = 16$ địa chỉ. → ==đáp án C==.

</details>

### Cách chia subnet mask

- Bit 1 của mask luôn ==liên tục từ trái sang phải== → chỉ có các giá trị octet nhất định: `128, 192, 224, 240, 248, 252, 254, 255` (tương ứng 1-8 bit 1 trong octet đó).
- Ký hiệu `/n` (CIDR): `n` = số bit 1 của mask = số bit network. Số bit host = $32 - n$.

| Octet | Nhị phân   | Số bit 1 lũy tiến | Mask tương ứng    |
| ----- | ---------- | ----------------- | ----------------- |
| `0`   | `00000000` | +0                | /0                |
| `128` | `10000000` | +1                | /1, /9, /17, /25  |
| `192` | `11000000` | +2                | /2, /10, /18, /26 |
| `224` | `11100000` | +3                | /3, /11, /19, /27 |
| `240` | `11110000` | +4                | /4, /12, /20, /28 |
| `248` | `11111000` | +5                | /5, /13, /21, /29 |
| `252` | `11111100` | +6                | /6, /14, /22, /30 |
| `254` | `11111110` | +7                | /7, /15, /23, /31 |
| `255` | `11111111` | +8                | /8, /16, /24, /32 |

- Mượn thêm $m$ bit host làm subnet → tạo được ==$2^m$ subnet==, mỗi subnet còn $32 - n - m$ bit host.

### Cách tính số thiết bị khả dụng

- Phần host có $h$ bit ($h = 32 - n$) → tổng số địa chỉ trong mạng: ==$2^h$==.
- Trừ ==2 địa chỉ không dùng được==:
  - Toàn bit host = 0 → ==địa chỉ mạng (network address)== - định danh cả mạng.
  - Toàn bit host = 1 → ==địa chỉ broadcast== - gửi tới mọi máy trong mạng.
- ==Số host khả dụng = $2^h - 2$==.

| Mask | Bit host $h$ | Tổng địa chỉ | Host khả dụng |
| ---- | ------------ | ------------ | ------------- |
| /24  | 8            | 256          | 254           |
| /25  | 7            | 128          | 126           |
| /26  | 6            | 64           | 62            |
| /27  | 5            | 32           | 30            |
| /28  | 4            | 16           | 14            |
| /29  | 3            | 8            | 6             |
| /30  | 2            | 4            | 2             |

> [!NOTE]
> `/31` chỉ có 2 địa chỉ ($2^1$) - theo công thức thì 0 host khả dụng, nhưng thực tế được dùng đặc biệt cho ==liên kết điểm-điểm== (point-to-point) giữa 2 router (RFC 3021), không cần network/broadcast.

**Bài tập**: Mạng `192.168.1.0/26` có tối đa bao nhiêu thiết bị khả dụng?

- A. 62
- B. 64
- C. 30
- D. 126

<details>
<summary>Lời giải</summary>

- `/26` → bit host $h = 32 - 26 = 6$ → tổng $2^6 = 64$ địa chỉ.
- Trừ network address `192.168.1.0` và broadcast `192.168.1.63` → host khả dụng = $64 - 2 = 62$. → ==đáp án A==.

</details>

## Ôn tập

Phần này gom lại những ý cần **nhớ lâu** của buổi 6 - đọc nhanh trước khi thi rồi tự kiểm bằng flashcard và bài điền khuyết bên dưới.

Ba câu chốt buổi học: ==seq đếm theo byte, ACK = byte kế tiếp mong đợi (tích lũy, không NAK)==; ==truyền lại khi timeout hoặc 3 ACK trùng (fast retransmit)==; và ==handshake 3 bước mở, FIN/ACK 4 bước đóng==.

### Flashcards: khái niệm cốt lõi

```flashcard
[
  {"front": "4 cơ chế chính của TCP và công cụ của từng cơ chế?", "back": "**Truyền tin cậy**: Seq, Checksum, ACK, Retransmit Timer. **Quản lý kết nối**: SYN, FIN, RST. **Điều khiển luồng**: Rwnd. **Quản lý tắc nghẽn**: Cwnd, ssthresh, Slow Start/CA/Fast Recovery."},
  {"front": "Trong TCP, sequence number đếm theo đơn vị gì? acknowledgement number nghĩa là gì?", "back": "Seq đếm theo **byte** trong byte stream (không đếm segment). ACK = seq của **byte kế tiếp** bên nhận đang mong đợi - đây là cơ chế ACK tích lũy."},
  {"front": "TCP dùng loại ACK nào? Có NAK không?", "back": "**ACK tích lũy** (cumulative ACK) - ACK n xác nhận mọi byte có seq < n. **Không có NAK**: ACK trùng đóng vai trò NAK."},
  {"front": "Khi nào TCP truyền lại segment?", "back": "2 trường hợp: **timeout** (hết retransmit timer) và **fast retransmit** - nhận **3 ACK trùng** yêu cầu cùng segment thì gửi lại ngay, không chờ timeout."},
  {"front": "3 ACK trùng lặp báo hiệu điều gì?", "back": "Bên nhận đã nhận **3 segment đến sau một segment bị thiếu** → segment đó nhiều khả năng bị mất → bên gửi truyền lại ngay."},
  {"front": "ACK tích lũy 'cứu' ACK bị mất thế nào?", "back": "ACK giữa bị mất không sao - ACK **sau đó** mang số lớn hơn đến được thì xác nhận luôn cả các segment trước, không cần truyền lại."},
  {"front": "rwnd là gì? Ai quảng bá, ai giới hạn?", "back": "**rwnd** = phần bộ đệm **còn trống** của bên nhận = RcvBuffer − buffered data. Bên **nhận** quảng bá qua trường receive window; bên **gửi** giới hạn lượng gửi theo rwnd."},
  {"front": "SACK là gì? Gồm những option nào?", "back": "**Selective Acknowledgment** (RFC 2018) - bên nhận báo các block byte đã nhận **không liên tục** để bên gửi chỉ gửi lại phần hổng. `SACK Permitted` trong SYN (đàm phán), `SACK` trong ACK mang block `[Left Edge, Right Edge)` (tối đa 4 block)."},
  {"front": "3 bước của 3-way handshake?", "back": "1. Client → **SYN** (`SYNbit=1, Seq=x`). 2. Server → **SYNACK** (`SYNbit=1, Seq=y, ACKnum=x+1`). 3. Client → **ACK** (`ACKnum=y+1`, có thể chứa data). Trạng thái: client `SYNSENT`→`ESTAB`, server `SYN RCVD`→`ESTAB`."},
  {"front": "4 bước đóng kết nối TCP và các trạng thái?", "back": "FIN → ACK → FIN → ACK. Client: `ESTAB`→`FIN_WAIT_1`→`FIN_WAIT_2`→`TIMED_WAIT` (chờ 2×MSL)→`CLOSED`. Server: `ESTAB`→`CLOSE_WAIT`→`LAST_ACK`→`CLOSED`."},
  {"front": "Vì sao client phải đứng ở TIMED_WAIT 2×MSL?", "back": "Phòng trường hợp **ACK cuối bị mất** - nếu server không nhận được sẽ gửi lại FIN, client còn ở TIMED_WAIT thì trả ACK lại được. Đóng sớm thì gói FIN gửi lại không ai xử lý."},
  {"front": "Địa chỉ IPv4 có cấu trúc thế nào?", "back": "**32 bit** chia **4 octet** (8 bit/octet), viết dạng dotted decimal. Gồm **NETWORK ID** (định danh mạng) và **HOST ID** (định danh máy) - ranh giới do subnet mask quyết định."},
  {"front": "Subnet mask hoạt động thế nào? `/n` nghĩa là gì?", "back": "Dải **bit 1 liên tục** từ trái sang đánh dấu phần NETWORK ID, bit 0 còn lại là HOST ID. `/n` = số bit 1 = số bit network; bit host = $32 - n$. Octet mask chỉ nhận giá trị 128, 192, 224, 240, 248, 252, 254, 255."},
  {"front": "Công thức tính số host khả dụng của một mạng?", "back": "Phần host $h$ bit → $2^h$ địa chỉ, trừ **network address** (host = toàn 0) và **broadcast** (host = toàn 1) → khả dụng = $2^h - 2$. Vd /26: $2^6 - 2 = 62$."}
]
```

### Điền khuyết: đọc lại bản tóm tắt

Nhấn vào từng ô trống để lật đáp án, hoặc "Reveal all" để hiện tất cả.

```cloze
TCP là giao thức {{c1::point-to-point}} (1 gửi - 1 nhận), {{c2::tin cậy}} và đúng thứ tự theo {{c3::byte}}, hỗ trợ {{c4::full duplex}} trên cùng một kết nối. TCP dùng {{c5::ACK tích lũy}} và không có {{c6::NAK}}.
```

```cloze
Sequence number đếm theo {{c1::byte}} trong byte stream; acknowledgement number là số thứ tự của {{c2::byte kế tiếp}} bên nhận mong đợi. Segment lỗi được báo bằng {{c3::ACK trùng}}, segment mất được phát hiện nhờ {{c4::timeout}}. Nhận {{c5::3}} ACK trùng thì bên gửi truyền lại ngay - cơ chế {{c6::fast retransmit}}.
```

```cloze
Điều khiển luồng dùng trường {{c1::rwnd}} trong TCP header: bên {{c2::nhận}} quảng bá dung lượng bộ đệm còn trống, bên {{c3::gửi}} giới hạn lượng gửi tương ứng. SACK là TCP {{c4::option}} cho phép báo các block byte đã nhận {{c5::không liên tục}}.
```

```cloze
Bắt tay 3 bước: client gửi {{c1::SYN}} seq=x, server trả {{c2::SYNACK}} seq=y ack=x+1, client trả {{c3::ACK}} ack=y+1 rồi cả hai vào trạng thái {{c4::ESTAB}}. Đóng kết nối cần {{c5::4}} bước với cờ {{c6::FIN}} và ACK; bên chủ động đóng phải đứng ở {{c7::TIMED_WAIT}} trong 2 × max segment lifetime trước khi CLOSED.
```

```cloze
IPv4 dài {{c1::32}} bit chia {{c2::4}} octet, gồm phần {{c3::NETWORK ID}} và {{c4::HOST ID}}. Subnet mask là dải bit {{c5::1}} liên tục từ trái sang; mask /n nghĩa là {{c6::n}} bit network. Phần host h bit cho {{c7::$2^h$}} địa chỉ, số host khả dụng là {{c8::$2^h - 2$}} sau khi trừ địa chỉ {{c9::network}} và {{c10::broadcast}}.
```

### Các dạng bài tập

```tabs
[
  {"label": "Tính seq/ack", "content": "Bên gửi gửi `Seq=s`, `length=L` byte → bên nhận trả `ACK = s + L`. ACK mới = **Seq đối phương + số byte data nhận được**. Vd: nhận `Seq=42, 30B` → trả `ACK=72`; segment ACK-only không tốn byte nên seq mình gửi tiếp vẫn tiếp nối."},
  {"label": "Đếm bit 1 của mask", "content": "Đổi từng octet sang nhị phân rồi đếm bit 1: 255 → 8, 254 → 7, 252 → 6, 248 → 5, 240 → 4, 224 → 3, 192 → 2, 128 → 1, 0 → 0. Vd `255.255.255.240` = 8+8+8+4 = **28 bit** → /28."},
  {"label": "Tính host khả dụng", "content": "Mask /n → bit host $h = 32 - n$ → host khả dụng $= 2^h - 2$ (trừ network và broadcast). Vd /27: $h=5$, $2^5 - 2 = 30$ host."},
  {"label": "Tìm số subnet", "content": "Mượn $m$ bit từ phần host làm subnet → tạo được $2^m$ subnet. Vd mạng /24 mượn 2 bit → 4 subnet /26, mỗi subnet còn 6 bit host = 62 host."}
]
```

### Checklist tự chấm

- [ ] Giải thích được 4 cơ chế của TCP và công cụ từng cơ chế.
- [ ] Tính được seq/ack cho chuỗi segment bất kỳ (seq đếm byte, ack = byte kế tiếp).
- [ ] Nêu được 2 điều kiện truyền lại: timeout và 3 duplicate ACKs.
- [ ] Vẽ/nêu được 3 bước handshake và 4 bước đóng kết nối kèm tên trạng thái.
- [ ] Giải thích được vai trò của rwnd và SACK.
- [ ] Đếm bit 1 của một subnet mask bất kỳ và đổi sang ký hiệu /n.
- [ ] Tính được số host khả dụng và số subnet của một mạng cho trước.
