---
title: "Buổi 5 - Chương 3: Tầng vận chuyển"
description: "Ghi chú buổi 5 môn Nhập môn mạng máy tính: chương 3 tầng vận chuyển (Transport Layer)."
date: 2026-12-06
---

# Buổi 5 - Chương 3: Tầng vận chuyển

- **Ngày**: 06/12/2026
- **Môn**: Nhập môn mạng máy tính (IT005.G13.CN2.TTNT)
- **Giảng viên**: Đỗ Thị Hương Lan
- **Lịch học**: Chủ nhật, 8h00 - 11h45
- **Nội dung**: Chương 3 - Tầng vận chuyển (Transport Layer)

## Tầng vận chuyển - Tổng quan

### Mục đích

Hiểu được các nguyên tắc/cơ chế hoạt động:

- Ghép kênh và tách kênh (Multiplexing, Demultiplexing)
- Truyền dữ liệu tin cậy (Reliable data transfer - ==Rdt==)
- Điều khiển luồng (Flow control)
- Điều khiển tắc nghẽn (Congestion control)

### Tìm hiểu

Hiểu các giao thức:

- ==UDP==: truyền tải không kết nối (Connectionless transport)
- ==TCP==: truyền tải tin cậy hướng kết nối (Connection-oriented reliable transport)
- Điều khiển tắc nghẽn TCP (TCP Congestion control)

### Nội dung chương 3

1. Các dịch vụ tầng vận chuyển (Transport-layer services)
2. Ghép kênh và tách kênh (Multiplexing and demultiplexing)
3. UDP
4. Nguyên lý truyền tin cậy (Principles of reliable data transfer)
5. TCP
6. TCP - Điều khiển tắc nghẽn (Congestion control)
7. Sự phát triển của các tính năng của tầng vận chuyển (Evolution of transport-layer functionality)

## Các dịch vụ tầng vận chuyển

### Giao thức và dịch vụ

- Cung cấp ==truyền thông luận lý (logical communication)== giữa các **tiến trình** (processes) chạy trên các host khác nhau.
- Các giao thức vận chuyển hoạt động trên các **thiết bị đầu cuối** (end systems):
  - **Bên gửi**: chia các thông điệp (==messages==) thành các **segments** và chuyển xuống tầng mạng.
  - **Bên nhận**: ghép các segment thành messages, chuyển đến tầng ứng dụng.
- 2 giao thức chính: ==TCP== và ==UDP==.

> [!NOTE]
> Tầng vận chuyển giao tiếp ở mức ==tiến trình với tiến trình (process-to-process)==, trong khi tầng mạng giao tiếp ở mức **host với host** (host-to-host).

> [!TIP]
> **Tiến trình (process) là gì?** - Một chương trình đang chạy trên máy tính, được hệ điều hành quản lý và cấp tài nguyên riêng (bộ nhớ, CPU...). Ví dụ: mở Firefox, Netflix, Skype đồng thời là 3 tiến trình khác nhau. Tiến trình không tự giao tiếp mạng trực tiếp - nó gửi/nhận dữ liệu qua **socket** (cửa ngõ giữa tầng ứng dụng và tầng vận chuyển).

### Hoạt động của tầng vận chuyển

![Sơ đồ hoạt động tầng vận chuyển: truyền thông luận lý tiến trình - tiến trình giữa bên gửi và bên nhận](../assets/hoat_dong_tang_van_chuyen.png)

**Bên gửi**:

1. Nhận message từ tầng ứng dụng (nhận thư).
2. Xác định giá trị header (thông tin phong bì): cổng nguồn/đích, số thứ tự, kiểm tra lỗi.
3. Tạo segment (bỏ thư vào phong bì): chia message, gắn header vận chuyển vào từng phần.
4. Chuyển segment đến tầng mạng.

**Bên nhận**:

1. Nhận segment từ tầng mạng.
2. Tách header và kiểm tra: đọc thông tin cổng, kiểm tra tính toàn vẹn.
3. Ghép segment và tách kênh (demultiplexing): tái tạo message, giao đúng tiến trình.
4. Giao message lên tầng ứng dụng.

Cấu trúc segment: $[\,T_h \mid \text{app. msg}\,]$ - gồm ==header tầng vận chuyển== ($T_h$: thông tin điều khiển như cổng, seq, ack...) và thông điệp tầng ứng dụng (dữ liệu của tiến trình).

### Giao thức tầng vận chuyển

**TCP - Transmission Control Protocol**:

- ==Tin cậy, vận chuyển đúng thứ tự== (reliable, in-order delivery)
- Điều khiển tắc nghẽn (congestion control)
- Điều khiển luồng (flow control)
- Thiết lập kết nối (connection-oriented)

**UDP - User Datagram Protocol**:

- ==Không tin cậy, truyền nhận không đúng thứ tự==
- Phần mở rộng của giao thức IP "best-effort"

**Cả 2 đều không cung cấp**:

- Đảm bảo độ trễ (delay guarantee)
- Đảm bảo băng thông (bandwidth guarantee)

## UDP

### Header UDP - Cấu trúc segment

UDP header gồm ==4 trường, mỗi trường 16 bit== (tổng 8 byte), xếp theo hàng 32 bit (✅ = trường có ở cả TCP header):

```mermaid
packet-beta
0-15: "source port # ✅"
16-31: "dest port # ✅"
32-47: "length"
48-63: "checksum ✅"
64-95: "application data (payload) ✅"
```

- **source port #**, **dest port #**: số cổng nguồn/đích.
- **length**: độ dài của UDP segment (UDP header + data), tính bằng byte - ==không tính IP header== (IP có trường Total Length riêng đếm cả IP datagram). Trường này 16 bit → ghi được tối đa $2^{16}-1 = 65.535$ byte, tức payload tối đa $65.535 - 8 = 65.527$ byte theo lý thuyết. Nhưng UDP segment phải nằm vừa trong IP datagram (IP datagram cũng tối đa 65.535 byte, gồm 20 byte IP header) nên ==payload UDP thực tế tối đa 65.507 byte== ($65.535 - 20 - 8$, IPv4).
- **checksum**: kiểm tra lỗi.

### UDP checksum

- ==Mục tiêu==: phát hiện lỗi trong quá trình truyền - các bit bị lật (từ 0 thành 1 hoặc ngược lại).

Ví dụ:

|      | 1st number | 2nd number | sum |
| ---- | ---------- | ---------- | --- |
| Gửi  | 5          | 6          | 11  |
| Nhận | **4**      | 6          | 11  |

- Bên gửi: cộng các số liệu → gửi kèm tổng (checksum = 11).
- Trong quá trình truyền, số thứ nhất bị lỗi $5 \to 4$.
- Bên nhận tính lại checksum: $4 + 6 = 10 \neq 11$ (sender-computed checksum nhận được) → ==phát hiện lỗi==.

### Internet checksum

![Sơ đồ cơ chế Internet checksum: tính tổng bù 1 ở bên gửi và kiểm tra toàn vẹn dữ liệu ở bên nhận](../assets/internet_checksum_diagram.png)

**Sender**:

1. Chia nội dung của segment (bao gồm các trường tiêu đề UDP và địa chỉ IP) thành ==chuỗi 16 bit== - trường checksum tạm đặt = 0 khi tính.
2. Tính ==tổng bù 1 (one's complement sum)==: cộng lần lượt các từ 16 bit; nếu tràn bit nhớ (carry-out) thì cộng vòng (wrap-around) bit nhớ vào bit cuối (LSB).
3. Đảo bit kết quả (lấy phần bù 1) rồi gán vào trường UDP checksum trong header.

**Receiver**:

1. Tính tổng bù 1 của segment nhận được - cộng tất cả chuỗi 16 bit, ==bao gồm cả trường checksum đi kèm==.
2. So sánh kết quả với chuỗi toàn bit 1:
   - Tổng = `1111 1111 1111 1111` → không phát hiện lỗi, chấp nhận dữ liệu.
   - Tổng ≠ `1111...1` → ==có lỗi bit==, loại bỏ segment.

> [!WARNING]
> Checksum vẫn có thể **sót lỗi**: nếu 2 bit ở cùng vị trí của 2 từ 16 bit khác nhau bị lật ngược chiều nhau (một bit 0→1 và một bit 1→0), tổng vẫn ra toàn bit 1 nên lỗi không bị phát hiện.

**Ví dụ điểm yếu** - cộng 2 chuỗi 16 bit, 2 bit cuối của 2 từ bị lật ngược nhau (từ 1: `10`→`01`, từ 2: `01`→`10`):

![Ví dụ điểm yếu của Internet checksum: 2 bit lật bù trừ nhau nên tổng và checksum không đổi](../assets/diem_yeu_checksum.png)

→ Khi có 2 bit bị thay đổi bù trừ nhau, ==checksum không thay đổi== nên lỗi không bị phát hiện.

**Ví dụ phép tính nhị phân 16 bit** (cộng vòng bit nhớ):

Bên gửi - tính checksum từ 2 từ 16 bit:

```text
                1 1 1 0 0 1 1 0 0 1 1 0 0 1 1 0
              + 1 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1
              ----------------------------------
wraparound  1 | 1 0 1 1 1 0 1 1 1 0 1 1 1 0 1 1
              ----------------------------------
sum             1 0 1 1 1 0 1 1 1 0 1 1 1 1 0 0
checksum        0 1 0 0 0 1 0 0 0 1 0 0 0 0 1 1
```

- Tổng tràn ra **17 bit** → lấy ==bit nhớ ngoài cùng bên trái cộng vòng (wrap-around) vào kết quả==: `1011 1011 1011 1011` + 1 = `1011 1011 1011 1100`.
- Checksum = đảo bit toàn bộ tổng: `0100 0100 0100 0011`.

Bên nhận - cộng dữ liệu nhận được + checksum:

| Bước      | Giá trị                                     |
| --------- | ------------------------------------------- |
| Tổng 2 từ | `1011 1011 1011 1100`                       |
| Checksum  | `+ 0100 0100 0100 0011`                     |
| Kết quả   | `1111 1111 1111 1111` - toàn bit 1 → hợp lệ |

**Bài tập**: Cho 2 chuỗi 16 bit: `10101100 01010001` và `11001001 11001100`. Hỏi 2 bit cuối của checksum là gì?

- A. `10`
- B. `00`
- C. `01`
- D. `11`

<details>
<summary><strong>Lời giải</strong></summary>

```text
                1 0 1 0 1 1 0 0 0 1 0 1 0 0 0 1
              + 1 1 0 0 1 0 0 1 1 1 0 0 1 1 0 0
              ----------------------------------
wraparound  1 | 0 1 1 1 0 1 1 0 0 0 0 1 1 1 0 1
              ----------------------------------
sum             0 1 1 1 0 1 1 0 0 0 0 1 1 1 1 0
checksum        1 0 0 0 1 0 0 1 1 1 1 0 0 0 0 1
```

→ 2 bit cuối của checksum = `01` → ==đáp án C==.

</details>

### Tổng kết: UDP

- Giao thức ==đơn giản==:
  - Segment có thể bị mất, sai thứ tự.
  - "**Best-effort**": gửi và hy vọng có kết quả tốt nhất.
- UDP vẫn có điểm cộng:
  - Không có quá trình thiết lập kết nối.
  - Có checksum để kiểm tra lỗi.
- Các tính năng bổ sung thì đưa lên tầng ứng dụng (e.g., ==HTTP/3==).

## Nguyên lý truyền tin cậy (Reliable data transfer - rdt)

![Trừu tượng hóa kênh truyền tin cậy: tiến trình gửi đưa data xuống tầng vận chuyển, kênh tin cậy chuyển dữ liệu đến tiến trình nhận](../assets/kenh_tin_cay.png)

- Truyền dữ liệu tin cậy (rdt) đưa ra trừu tượng hóa ==kênh truyền tin cậy (reliable channel)== giữa **sending process** và **receiving process**.
- Tầng ứng dụng bên gửi giao data xuống tầng vận chuyển → kênh tin cậy đảm bảo dữ liệu đến bên nhận đúng, đủ, đúng thứ tự → tầng vận chuyển giao data lên tầng ứng dụng bên nhận.

**Triển khai cụ thể của dịch vụ truyền tin cậy**:

- Bên gửi và bên nhận ==không biết "trạng thái" của nhau== - ví dụ: bên gửi không biết bên nhận đã nhận được thông điệp chưa.
- Chỉ biết được trạng thái của nhau **khi liên lạc qua các thông điệp** (messages) trên kênh truyền.

### rdt1.0 - truyền tin cậy qua kênh tin cậy hoàn hảo

- Giả định: kênh truyền bên dưới ==hoàn toàn tin cậy== - không lỗi bit, không mất gói.
- Không cần kiểm tra lỗi, không cần phản hồi (feedback).
- FSM bên gửi và bên nhận tách biệt, mỗi bên chỉ có 1 trạng thái:
  - **Bên gửi**: nhận data từ tầng trên (`rdt_send`) → tạo packet (`make_pkt`) → gửi xuống kênh (`udt_send`).
  - **Bên nhận**: nhận packet từ kênh (`rdt_rcv`) → tách data (`extract`) → giao lên tầng trên (`deliver_data`).

**FSM bên gửi (sender)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for call from above" as s
    [*] --> s
    s --> s : rdt_send(data) → make_pkt, udt_send
```

**FSM bên nhận (receiver)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for call from below" as r
    [*] --> r
    r --> r : rdt_rcv(packet) → extract, deliver_data
```

### rdt2.0 - kênh truyền có lỗi bit

- Giả định: kênh truyền có thể ==lật bit trong packet==, nhưng không mất gói.
- Bên nhận kiểm tra lỗi (checksum) và báo lại cho bên gửi bằng thông điệp phản hồi:
  - ==ACK== (positive acknowledgment): gói nhận đúng.
  - ==NAK== (negative acknowledgment): gói bị lỗi → bên gửi gửi lại (retransmit).
- Cơ chế này là ==ARQ (Automatic Repeat reQuest)==, dạng **stop-and-wait**: gửi 1 gói rồi đứng chờ ACK/NAK mới gửi tiếp.

**FSM bên gửi (sender)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for call" as w1
    state "Wait for ACK or NAK" as w2
    [*] --> w1
    w1 --> w2 : rdt_send(data) → make_pkt + checksum, udt_send
    w2 --> w2 : nhận NAK → gửi lại packet
    w2 --> w1 : nhận ACK
```

**FSM bên nhận (receiver)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for call from below" as r
    [*] --> r
    r --> r : packet lỗi → gửi NAK
    r --> r : packet tốt → gửi ACK, extract, deliver_data
```

> [!WARNING]
> Điểm yếu của rdt2.0: ==bản thân ACK/NAK cũng có thể bị lỗi== khi truyền trên kênh. Nếu ACK/NAK hỏng, bên gửi gửi lại thì bên nhận không phân biệt được gói mới hay gói trùng → dẫn tới rdt2.1 bổ sung số thứ tự (sequence number).

### rdt2.1 - xử lý ACK/NAK bị lỗi

- Vấn đề của rdt2.0: ACK/NAK bị lỗi → bên gửi gửi lại → bên nhận không biết đó là ==gói mới hay gói trùng (duplicate)==.
- Giải pháp: gắn ==số thứ tự (sequence number)== vào mỗi packet - với stop-and-wait chỉ cần **1 bit** (0 và 1 luân phiên).
- **Bên gửi**:
  - Đóng gói `make_pkt(seq, data, checksum)`, gửi kèm seq.
  - Nhận NAK **hoặc** reply bị lỗi → gửi lại packet cùng seq.
  - Nhận ACK không lỗi → chuyển sang seq kế tiếp ($0 \to 1$, $1 \to 0$).
- **Bên nhận**: kiểm tra gói nhận được là mới hay trùng:
  - Packet lỗi → gửi NAK.
  - Packet trùng seq (đã nhận trước đó) → ==bỏ qua nhưng vẫn gửi lại ACK==.
  - Packet đúng seq mong đợi → gửi ACK, extract, deliver_data.
- ACK/NAK của rdt2.1 không cần mang seq - bên nhận không cần biết ACK của mình đã được bên gửi nhận hay chưa.

**FSM bên gửi (sender)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait call 0" as w0
    state "Wait ACK/NAK 0" as a0
    state "Wait call 1" as w1
    state "Wait ACK/NAK 1" as a1
    [*] --> w0
    w0 --> a0 : gửi pkt seq 0
    a0 --> a0 : NAK / reply lỗi → gửi lại pkt 0
    a0 --> w1 : nhận ACK
    w1 --> a1 : gửi pkt seq 1
    a1 --> a1 : NAK / reply lỗi → gửi lại pkt 1
    a1 --> w0 : nhận ACK
```

**FSM bên nhận (receiver)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for 0" as r0
    state "Wait for 1" as r1
    [*] --> r0
    r0 --> r0 : pkt lỗi → NAK / pkt trùng seq 1 → bỏ, gửi lại ACK
    r0 --> r1 : pkt seq 0 tốt → ACK, extract, deliver
    r1 --> r1 : pkt lỗi → NAK / pkt trùng seq 0 → bỏ, gửi lại ACK
    r1 --> r0 : pkt seq 1 tốt → ACK, extract, deliver
```

> [!WARNING]
> Điểm yếu của rdt2.1: vẫn cần **2 loại phản hồi** (ACK và NAK). Nhưng nhận thấy ==ACK trùng có tác dụng giống hệt NAK== - nếu bên nhận cứ gửi lại ACK của gói đúng gần nhất thay vì NAK thì bên gửi nhận được ACK trùng cũng biết gói vừa gửi bị lỗi mà gửi lại. → rdt2.2 ==bỏ hẳn NAK (NAK-free)==, ACK mang theo số thứ tự của gói nhận đúng cuối cùng.

### rdt2.2 - giao thức không NAK (NAK-free)

- Cùng giả định kênh truyền như rdt2.1: có lỗi bit, không mất gói.
- ==Bỏ hẳn NAK==: bên nhận chỉ gửi ACK, nhưng ACK mang theo ==số thứ tự của gói nhận đúng cuối cùng== (`make_pkt(ACK, seq, checksum)`).
- Nguyên tắc: ==ACK trùng (duplicate ACK) đóng vai trò như NAK== - bên gửi nhận ACK sai seq đang chờ (hoặc reply lỗi) → gửi lại packet.
- **Bên gửi**:
  - Gửi packet kèm seq (0/1), chờ ACK.
  - Nhận ACK đúng seq đang chờ → chuyển seq kế tiếp.
  - Nhận ACK sai seq (ACK trùng) hoặc reply lỗi → gửi lại packet.
- **Bên nhận**:
  - Packet lỗi → gửi lại ACK của gói đúng gần nhất.
  - Packet trùng seq → bỏ qua, gửi lại ACK của gói đó.
  - Packet đúng seq mong đợi → gửi ACK mang seq đó, extract, deliver_data.

**FSM bên gửi (sender)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait call 0" as w0
    state "Wait ACK 0" as a0
    state "Wait call 1" as w1
    state "Wait ACK 1" as a1
    [*] --> w0
    w0 --> a0 : gửi pkt seq 0
    a0 --> a0 : reply lỗi / ACK sai seq → gửi lại pkt 0
    a0 --> w1 : nhận ACK 0
    w1 --> a1 : gửi pkt seq 1
    a1 --> a1 : reply lỗi / ACK sai seq → gửi lại pkt 1
    a1 --> w0 : nhận ACK 1
```

**FSM bên nhận (receiver)**:

```mermaid
stateDiagram-v2
    direction LR
    state "Wait for 0" as r0
    state "Wait for 1" as r1
    [*] --> r0
    r0 --> r0 : pkt lỗi / trùng seq 1 → gửi lại ACK 1
    r0 --> r1 : pkt seq 0 tốt → gửi ACK 0, extract, deliver
    r1 --> r1 : pkt lỗi / trùng seq 0 → gửi lại ACK 0
    r1 --> r0 : pkt seq 1 tốt → gửi ACK 1, extract, deliver
```

> [!WARNING]
> Điểm yếu của rdt2.2: chỉ chịu được ==lỗi bit==, chưa xử lý ==mất gói (packet loss)==. Nếu data hoặc ACK bị mất, bên gửi cứ chờ ACK còn bên nhận cứ chờ gói mới → cả 2 đứng chờ vô hạn → rdt3.0 bổ sung timer để phát hiện mất gói và gửi lại.

### rdt3.0 - kênh truyền có lỗi và mất gói

- Giả định mới: kênh truyền có thể ==mất gói (packet loss)== - cả data lẫn ACK.
- Checksum + seq + ACK + gửi lại của rdt2.x chưa đủ xử lý mất gói - gói mất thì cả 2 bên đều đứng chờ vô hạn.
- Giải pháp: ==hẹn giờ (countdown timer)== - bên gửi chờ ACK trong một khoảng thời gian "hợp lý"; quá hạn (timeout) → gửi lại.
- Nếu gói (hoặc ACK) chỉ bị **delay** chứ không mất:
  - Việc gửi lại sẽ gây trùng - nhưng seq number đã xử lý được trùng lặp.
  - Bên nhận phải ==xác định số thứ tự của gói vừa gửi ACK== (ACK mang seq).
- Bên nhận giữ nguyên FSM như rdt2.2 (không cần timer - chỉ phản hồi khi nhận được gói).
- rdt3.0 còn gọi là ==giao thức bit luân phiên (alternating-bit protocol)== - vẫn stop-and-wait, seq 0/1.

```mermaid
stateDiagram-v2
    direction LR
    state "Wait call 0" as w0
    state "Wait ACK 0" as a0
    state "Wait call 1" as w1
    state "Wait ACK 1" as a1
    [*] --> w0
    w0 --> a0 : gửi pkt 0, start_timer
    a0 --> a0 : timeout → gửi lại pkt 0, start_timer
    a0 --> a0 : reply lỗi / ACK 1 → bỏ qua, chờ tiếp
    a0 --> w1 : nhận ACK 0 → stop_timer
    w1 --> a1 : gửi pkt 1, start_timer
    a1 --> a1 : timeout → gửi lại pkt 1, start_timer
    a1 --> a1 : reply lỗi / ACK 0 → bỏ qua, chờ tiếp
    a1 --> w0 : nhận ACK 1 → stop_timer
```

**rdt3.0 hoạt động - các kịch bản**:

- ==Timeout sớm (premature timeout)==: ACK chỉ bị trễ chứ không mất → bên gửi vẫn gửi lại khi hết giờ → tạo gói trùng, bên nhận phát hiện trùng nhờ seq:

![rdt3.0 - timeout sớm: ACK bị trễ, bên gửi gửi lại tạo gói trùng và bên nhận phát hiện trùng](../assets/rdt3-delayed-ack.png)

- ==Mất ACK==: gói đến được bên nhận nhưng ACK trên đường về bị mất → timeout → gửi lại → bên nhận phát hiện trùng gói, gửi lại ACK:

![rdt3.0 - mất ACK: timeout gửi lại, bên nhận phát hiện trùng gói](../assets/rdt3-mat-ack.png)

- ==Mất gói dữ liệu==: data packet bị mất trên đường đi → timeout → gửi lại → truyền lại bình thường:

![rdt3.0 - mất gói dữ liệu: timeout rồi gửi lại thành công](../assets/rdt3-mat-goi.png)

### Tổng kết các phiên bản rdt

Mỗi phiên bản giải quyết thêm một vấn đề của kênh truyền, kế thừa toàn bộ cơ chế của phiên bản trước:

```mermaid
mindmap
  root((rdt))
    rdt1.0 ✅
      Kênh hoàn toàn tin cậy
      Không lỗi bit, không mất gói
      Chỉ gửi và nhận, không phản hồi
    rdt2.0 🔧
      Kênh có lỗi bit
      Checksum phát hiện lỗi
      Phản hồi ACK và NAK
      Stop-and-wait ARQ
      ⚠️ ACK/NAK có thể bị lỗi
    rdt2.1 🔢
      Thêm số thứ tự seq 0/1
      Phát hiện gói trùng
      Gói trùng: bỏ, gửi lại ACK
      ⚠️ Vẫn cần 2 loại phản hồi
    rdt2.2 🚫
      Bỏ NAK - NAK-free
      ACK mang seq gói đúng cuối
      ACK trùng thay cho NAK
      ⚠️ Chưa xử lý mất gói
    rdt3.0 ⏱️
      Kênh có lỗi và mất gói
      Timer đếm ngược, timeout thì gửi lại
      Alternating-bit protocol
      ⚠️ Hiệu suất rất thấp
```

### Hiệu suất của rdt3.0 (stop-and-wait)

- $U_{sender}$ (**utilization**): ==tỉ lệ thời gian truyền của bên gửi== - tức bên gửi bận truyền dữ liệu bao nhiêu % thời gian.
- Ví dụ: link 1 Gbps, truyền gói 8000 bit trên kênh truyền có độ trễ lan truyền (propagation delay) 15 ms.

Thời gian truyền gói tin lên kênh truyền (transmission delay):

$$D_{trans} = \frac{L}{R} = \frac{8000 \text{ bits}}{10^9 \text{ bits/sec}} = 8 \text{ microsecs}$$

Với stop-and-wait, mỗi chu kỳ gồm: truyền gói ($L/R$) → chờ gói đi tới bên nhận và ACK quay về ($RTT = 30$ ms):

$$U_{sender} = \frac{L/R}{RTT + L/R} = \frac{0.008}{30.008} \approx 0.00027$$

- Bên gửi chỉ bận truyền ==0.027% thời gian== → hiệu suất rdt3.0 rất kém.
- Giao thức ==giới hạn hiệu suất của cơ sở hạ tầng kênh truyền== - đường truyền 1 Gbps nhưng thực tế chỉ dùng được ~270 kbps.

### Pipelining

![So sánh stop-and-wait và pipelined: stop-and-wait chỉ có 1 gói trên đường, pipelined cho nhiều data packet và ACK cùng bay trên kênh](../assets/so_sanh_pipelining.png)

- ==Pipelining==: bên gửi gửi **nhiều packet cùng một lúc** mà không cần chờ ACK của từng gói.
- Hệ quả:
  - ==Dãy số thứ tự (sequence number space) phải được tăng lên== - không còn chỉ 1 bit 0/1.
  - Cần ==bộ đệm (buffer)== tại bên gửi hoặc bên nhận để lưu các gói đang trên đường.
- 2 cách tiếp cận của pipelined protocol: **Go-Back-N (GBN)** và **Selective Repeat (SR)**.

![Minh họa cơ chế Go-Back-N và Selective Repeat: cửa sổ trượt, phản hồi ACK và cách xử lý khi gói #2 mất](../assets/minh_hoa_gbn_vs_sr.png)

### Go-Back-N (GBN)

- Bên gửi được phép có tối đa ==N gói chưa được ACK== đang trên đường - N gọi là **kích thước cửa sổ (window size)**.
- Cửa sổ trượt (sliding window): `base` = seq gói chưa ACK sớm nhất, `nextseqnum` = seq sẽ gửi kế tiếp; cửa sổ $[base, base+N-1]$ trượt về trước khi nhận ACK.
- ==ACK tích lũy (cumulative ACK)==: ACK n nghĩa là "đã nhận đúng tất cả các gói có seq ≤ n" - 1 ACK xác nhận cả dải.
- **Bên nhận đơn giản**: chỉ chấp nhận gói đúng thứ tự; gói đến sai thứ tự → ==bỏ luôn, không đệm==, gửi lại ACK của gói đúng cuối cùng.
- **Bên gửi**: chỉ có ==1 timer duy nhất== cho gói chưa ACK sớm nhất; hết giờ → ==gửi lại toàn bộ cửa sổ== (go back N) - tức mọi gói đã gửi mà chưa được ACK.
- Ưu điểm: bên nhận đơn giản. Nhược điểm: 1 gói lỗi/mất kéo theo gửi lại cả cửa sổ → lãng phí băng thông.

Cửa sổ bên gửi GBN (sender view):

![Cửa sổ bên gửi GBN trên không gian số thứ tự k bit: send_base, nextseqnum và window size N](../assets/gbn_sender_window.png)

- **xanh lá** (đã ACK) | **vàng** (đã gửi, chưa ACK) | **xanh dương** (dùng được, chưa gửi) | **trắng** (chưa dùng được).

Cửa sổ bên nhận GBN (receiver view):

![Cửa sổ bên nhận GBN trên không gian số thứ tự: gói đã nhận và ACK, gói sai thứ tự, gói chưa nhận - với con trỏ rcv_base](../assets/gbn_receiver_view.png)

- `rcv_base`: seq của gói đúng thứ tự bên nhận đang chờ; gói sai thứ tự đến bị bỏ (không đệm).

Ví dụ GBN hoạt động (cửa sổ N=4, pkt2 bị mất):

![Go-Back-N hoạt động: pkt2 mất, bên nhận bỏ pkt3-5 và gửi lại ACK tích lũy; timeout khiến bên gửi gửi lại toàn bộ cửa sổ](../assets/gbn_hoat_dong.png)

- pkt3, pkt4, pkt5 đến nhưng sai thứ tự → bên nhận **bỏ hết**, gửi lại `ack1` (ACK tích lũy của gói đúng cuối cùng).
- pkt2 hết giờ → bên gửi ==gửi lại toàn bộ 4 gói== trong cửa sổ (pkt2, pkt3, pkt4, pkt5).
- Bên nhận nhận lại pkt2 → giao liên tục, gửi `ack2`...`ack5`.

**Bài tập**: Với GBN, giả sử gửi các gói PKT0, 1, 2, 3, 4. Bên gửi sẽ làm gì khi nhận được các ACK gồm ACK0, 1, 2, 4?

- A. Sẽ gửi tiếp 5, 6, 7, 8, 9
- B. Sẽ gửi 3, 4, 5, 6, 7
- C. Sẽ gửi 0, 1, 2, 3, 4
- D. Sẽ gửi 3, 5, 6, 7, 8

<details>
<summary>Đáp án</summary>

GBN dùng ==ACK tích lũy (cumulative ACK)==: ACK4 xác nhận ==tất cả các gói có seq ≤ 4== → thiếu ACK3 không ảnh hưởng. `send_base` trượt tới 5, cửa sổ mới là `[5, 9]` → gửi tiếp 5, 6, 7, 8, 9 → ==đáp án A==.

</details>

### Selective Repeat (SR)

- Khắc phục việc GBN gửi lại cả cửa sổ: ==chỉ gửi lại đúng gói bị lỗi/mất (selective retransmission)==.
- Bên nhận ==ACK riêng từng gói (individual/selective ACK)== và ==đệm các gói sai thứ tự== trong cửa sổ nhận; khi gói còn thiếu về thì giao cả dải liên tục lên tầng trên.
- Bên gửi: ==mỗi gói chưa ACK có timer riêng==; hết giờ chỉ gửi lại gói đó.
- Cửa sổ kích thước N ở cả 2 phía; ràng buộc: ==N tối đa bằng nửa không gian số thứ tự== ($N \le 2^{k-1}$ với seq k bit) để tránh nhầm gói mới với gói trùng.

Ví dụ SR hoạt động (cửa sổ N=4, pkt2 bị mất):

![Selective Repeat hoạt động: pkt2 mất, bên nhận đệm pkt3-5 và gửi ACK riêng; timeout chỉ gửi lại đúng pkt2](../assets/sr_hoat_dong.png)

- pkt3, pkt4, pkt5 đến trước pkt2 → bên nhận **đệm lại**, gửi ACK riêng `ack3`, `ack4`, `ack5`.
- pkt2 hết giờ → bên gửi ==chỉ gửi lại đúng pkt2== (không gửi lại 3,4,5).
- Bên nhận nhận pkt2 → ==giao liền mạch pkt2-pkt5== lên tầng trên, gửi `ack2`.

**So sánh**:

|                 | Go-Back-N                 | Selective Repeat           |
| --------------- | ------------------------- | -------------------------- |
| ACK             | Tích lũy (cumulative)     | Riêng từng gói (selective) |
| Bộ đệm bên nhận | Không - bỏ gói sai thứ tự | Có - đệm gói sai thứ tự    |
| Timer           | 1 cho cả cửa sổ           | 1 cho mỗi gói              |
| Timeout         | Gửi lại toàn bộ cửa sổ    | Chỉ gửi lại gói hết giờ    |
| Hiệu quả        | Thấp hơn khi kênh hay lỗi | Tốt hơn khi kênh hay lỗi   |

> [!TIP]
> Mô phỏng tương tác (Pearson - Kurose):
>
> - [Go-Back-N Protocol](https://media.pearsoncmg.com/aw/ecs_kurose_compnetwork_7/cw/content/interactiveanimations/go-back-n-protocol/index.html)
> - [Selective Repeat Protocol](https://media.pearsoncmg.com/aw/ecs_kurose_compnetwork_7/cw/content/interactiveanimations/selective-repeat-protocol/index.html)

## TCP

### Cấu trúc của TCP segment

```mermaid
packet-beta
0-15: "source port # ✅"
16-31: "dest port # ✅"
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
128-143: "checksum ✅"
144-159: "urgent data ptr"
160-191: "options (variable)"
192-223: "application data (variable) ✅"
```

- **sequence number**: đếm theo ==byte của dữ liệu trong byte stream (không phải đếm segment)==.
- **acknowledgement number**: seq # của byte kỳ vọng nhận tiếp theo; bit **A** (ACK): segment này là một ACK.
- **receive window**: điều khiển luồng (flow control) - số byte bên nhận sẵn sàng chấp nhận.
- **head len**: độ dài của TCP header.
- **checksum**: Internet checksum.
- **C, E**: thông báo tắc nghẽn (congestion notification).
- **U, P**: urgent data và push data now (thực tế ít dùng).
- **RST, SYN, FIN**: quản lý kết nối (connection management).
- **options**: TCP options (độ dài thay đổi).
- **application data**: dữ liệu ứng dụng gửi vào TCP socket (độ dài thay đổi).

## Ghép kênh và tách kênh (Multiplexing và demultiplexing)

### Ví dụ đặt vấn đề

- Một client chạy **nhiều tiến trình ứng dụng** cùng lúc: Skype, Netflix, trình duyệt Firefox.
- Server Apache gửi HTTP msg về client.
- ==Câu hỏi==: làm thế nào tầng vận chuyển biết gửi đúng message tới **trình duyệt Firefox** thay vì Netflix hoặc Skype?

### Multiplexing/demultiplexing

- **Multiplexing (ghép kênh) tại bên gửi**: nhận dữ liệu từ socket, thêm ==header của tầng vận chuyển==.
- **Demultiplexing (tách kênh) tại bên nhận**: sử dụng thông tin trong header để chuyển ==segment nhận được đến đúng socket==.

**Demultiplexing làm việc thế nào?**

- Khi host nhận được một IP **datagram**:
  - Mỗi datagram có ==địa chỉ IP nguồn và IP đích==.
  - Mỗi datagram chứa 1 segment (đơn vị dữ liệu của tầng vận chuyển).
- Mỗi segment có ==port nguồn và port đích==.
- Host dùng **địa chỉ IP & port** để chuyển segment đến đúng socket tương ứng.

### Ví dụ connectionless - không kết nối

3 host, mỗi host chạy 1 tiến trình với socket riêng:

- **P1** (host giữa - server): `socket(AF_INET, SOCK_DGRAM)`, `bind(myaddr, 6428)`
- **P3** (host trái): `socket(AF_INET, SOCK_DGRAM)`, `bind(myaddr, 9157)`
- **P4** (host phải): `socket(AF_INET, SOCK_DGRAM)`, `bind(myaddr, 5775)`

Các segment trao đổi (điền source/dest port cho C và D):

| Segment | Chiều   | source port | dest port |
| ------- | ------- | ----------- | --------- |
| A       | P3 → P1 | 9157        | 6428      |
| B       | P1 → P3 | 6428        | 9157      |
| C       | P1 → P4 | ? (6428)    | ? (5775)  |
| D       | P4 → P1 | ? (5775)    | ? (6428)  |

```mermaid
sequenceDiagram
    participant P3 as P3 (port 9157)
    participant P1 as P1 (port 6428)
    participant P4 as P4 (port 5775)
    P3->>P1: A - src 9157, dst 6428
    P1->>P3: B - src 6428, dst 9157
    P1->>P4: C - src 6428, dst 5775
    P4->>P1: D - src 5775, dst 6428
```

> [!NOTE]
> P3 và P4 đều gửi datagram đến ==cùng cổng 6428== của P1 - một socket duy nhất của P1 nhận tất cả, rồi trả lời đúng cổng nguồn của từng bên.

### Ví dụ connection-oriented - hướng kết nối

![Sơ đồ tách kênh hướng kết nối: server Apache phục vụ các kết nối TCP từ 2 host qua nhiều socket riêng](../assets/tach_kenh_huong_ket_noi.png)

Server Apache (HTTP, địa chỉ IP **B**, cổng 80) phục vụ nhiều kết nối TCP - mỗi kết nối một socket riêng (P4, P5, P6):

- **Host A** (địa chỉ IP A): tiến trình P1 dùng cổng 9157.
- **Host C** (địa chỉ IP C): 2 tiến trình P2 (cổng 9157) và P3 (cổng 5775) cùng kết nối tới server.

| Chiều                     | source IP, port | dest IP, port |
| ------------------------- | --------------- | ------------- |
| A → B (P1 gửi)            | A, 9157         | B, 80         |
| B → A (server trả lời P1) | B, 80           | A, 9157       |
| C → B (P3 gửi)            | C, 5775         | B, 80         |
| C → B (P2 gửi)            | C, 9157         | B, 80         |

> [!NOTE]
> Hai segment từ ==cùng host C== gửi đến ==cùng đích B:80== nhưng khác **port nguồn** (9157 và 5775) được đưa vào **2 socket khác nhau** trên server. Tách kênh hướng kết nối định danh socket bằng bộ tứ (4-tuple): IP nguồn, port nguồn, IP đích, port đích - khác với connectionless chỉ cần (IP đích, port đích).

## Ôn tập

Phần này gom lại những ý cần **nhớ lâu** của buổi 5 - đọc nhanh trước khi thi rồi tự kiểm bằng flashcard và bài điền khuyết bên dưới.

Ba câu chốt buổi học: ==tầng vận chuyển nối tiến trình với tiến trình==; ==tin cậy = checksum + ACK + seq + timer + gửi lại==; và ==pipelining (GBN, SR) cứu hiệu suất của stop-and-wait==.

### Flashcards: khái niệm cốt lõi

```flashcard
[
  {"front": "Tầng vận chuyển khác tầng mạng ở mức giao tiếp nào?", "back": "Tầng vận chuyển: **tiến trình với tiến trình** (process-to-process), qua socket. Tầng mạng: **host với host** (host-to-host)."},
  {"front": "So sánh nhanh dịch vụ của TCP và UDP. Cả 2 đều **không** đảm bảo gì?", "back": "**TCP**: tin cậy, đúng thứ tự, điều khiển luồng, điều khiển tắc nghẽn, hướng kết nối. **UDP**: không tin cậy, không đúng thứ tự, không kết nối - phần mở rộng của IP best-effort. Cả 2 **không** đảm bảo độ trễ và băng thông."},
  {"front": "UDP header gồm những trường nào? Kích thước?", "back": "4 trường, mỗi trường 16 bit (tổng **8 byte**): source port, dest port, length, checksum."},
  {"front": "Trường length của UDP đếm gì? Payload UDP tối đa bao nhiêu (IPv4)?", "back": "Độ dài **UDP header + data** (không tính IP header). Lý thuyết: $2^{16} - 1 - 8 = 65.527$ byte; thực tế phải vừa IP datagram nên tối đa $65.535 - 20 - 8 = 65.507$ byte."},
  {"front": "Các bước tính Internet checksum ở bên gửi?", "back": "1. Chia segment thành các từ **16 bit** (trường checksum đặt = 0). 2. Cộng **bù 1**: tràn bit nhớ thì **cộng vòng** (wrap-around) vào LSB. 3. **Đảo bit** tổng → checksum."},
  {"front": "Bên nhận kiểm tra checksum thế nào?", "back": "Cộng mọi từ 16 bit **kể cả checksum**. Kết quả toàn bit 1 (`1111 1111 1111 1111`) → không phát hiện lỗi; khác → có lỗi, bỏ segment."},
  {"front": "Khi nào Internet checksum bỏ sót lỗi?", "back": "Khi 2 bit ở **cùng vị trí** của 2 từ 16 bit bị lật **ngược chiều nhau** (0→1 và 1→0) - tổng không đổi nên checksum không đổi."},
  {"front": "rdt2.0 thêm cơ chế gì so với rdt1.0? Điểm yếu?", "back": "Kênh có **lỗi bit** → thêm checksum + phản hồi **ACK/NAK** + gửi lại (ARQ, stop-and-wait). Điểm yếu: bản thân **ACK/NAK có thể bị lỗi**."},
  {"front": "rdt2.1 giải quyết ACK/NAK bị lỗi bằng cách nào?", "back": "Gắn **số thứ tự (seq)** 1 bit (0/1 luân phiên) vào mỗi packet → bên nhận phân biệt được gói mới và gói **trùng** (bỏ gói trùng nhưng vẫn gửi lại ACK)."},
  {"front": "rdt2.2 khác rdt2.1 ở điểm nào?", "back": "**Bỏ NAK** (NAK-free): ACK mang seq của gói nhận đúng cuối cùng; bên gửi nhận **ACK trùng** thì coi như NAK và gửi lại."},
  {"front": "rdt3.0 bổ sung gì? Tên gọi khác?", "back": "Kênh có thể **mất gói** → bên gửi thêm **countdown timer**, timeout thì gửi lại; gói trùng do trễ đã có seq xử lý. Còn gọi là **alternating-bit protocol**."},
  {"front": "Công thức hiệu suất bên gửi của stop-and-wait?", "back": "$U_{sender} = \\frac{L/R}{RTT + L/R}$. Vd 1 Gbps, $L = 8000$ bit, $RTT = 30$ ms → $U \\approx 0.00027$ (0.027%), chỉ dùng được ~270 kbps."},
  {"front": "Pipelining là gì? Hệ quả?", "back": "Gửi **nhiều packet** mà không chờ ACK từng gói. Hệ quả: phải **mở rộng không gian seq** và cần **bộ đệm** ở bên gửi/nhận. 2 cách: Go-Back-N và Selective Repeat."},
  {"front": "Đặc điểm của Go-Back-N?", "back": "Cửa sổ tối đa **N gói chưa ACK**; **ACK tích lũy** (ACK n = đã nhận mọi gói seq ≤ n); bên nhận **bỏ gói sai thứ tự**; **1 timer** cho gói chưa ACK sớm nhất, timeout → gửi lại **toàn bộ** gói chưa ACK."},
  {"front": "Đặc điểm của Selective Repeat?", "back": "**ACK riêng từng gói**; bên nhận **đệm gói sai thứ tự**; **mỗi gói 1 timer**, timeout chỉ gửi lại đúng gói đó. Ràng buộc $N \\le 2^{k-1}$ (nửa không gian seq k bit)."},
  {"front": "Trong TCP segment, sequence number và acknowledgement number nghĩa là gì?", "back": "**seq**: số thứ tự theo **byte** trong byte stream (không đếm segment). **ack**: seq của **byte kế tiếp** bên nhận đang chờ; bit A bật = segment là ACK."},
  {"front": "Các cờ C, E, U, A, P, R, S, F trong TCP header dùng để làm gì?", "back": "**C, E**: thông báo tắc nghẽn. **U, P**: urgent / push (ít dùng). **A**: ACK hợp lệ. **R, S, F** (RST, SYN, FIN): quản lý kết nối."},
  {"front": "Ghép kênh và tách kênh là gì?", "back": "**Ghép kênh** (bên gửi): nhận dữ liệu từ nhiều socket, thêm header tầng vận chuyển. **Tách kênh** (bên nhận): dùng thông tin header (IP & port) để chuyển segment tới **đúng socket**."},
  {"front": "Tách kênh UDP và TCP định danh socket bằng gì?", "back": "**UDP** (connectionless): cặp **(IP đích, port đích)** - segment từ nhiều nguồn đến cùng port vào chung 1 socket. **TCP** (connection-oriented): bộ tứ **(IP nguồn, port nguồn, IP đích, port đích)** - mỗi kết nối 1 socket riêng."}
]
```

### Điền khuyết: đọc lại bản tóm tắt

Nhấn vào từng ô trống để lật đáp án, hoặc "Reveal all" để hiện tất cả.

```cloze
Tầng vận chuyển cung cấp truyền thông luận lý giữa các {{c1::tiến trình}} trên các host khác nhau. Bên gửi chia message thành các {{c2::segment}} rồi chuyển xuống tầng mạng. Hai giao thức chính là {{c3::TCP}} (tin cậy, hướng kết nối) và {{c4::UDP}} (không tin cậy, không kết nối). Cả hai đều không đảm bảo {{c5::độ trễ}} và {{c6::băng thông}}.
```

```cloze
UDP header dài {{c1::8 byte}}, gồm 4 trường 16 bit: source port, dest port, {{c2::length}} và {{c3::checksum}}. Khi tính Internet checksum, bên gửi cộng các từ 16 bit theo {{c4::bù 1}}, bit nhớ tràn ra được {{c5::cộng vòng (wrap-around)}} vào LSB, rồi {{c6::đảo bit}} tổng để được checksum. Bên nhận cộng tất cả kể cả checksum, kết quả phải là {{c7::toàn bit 1}}.
```

```cloze
rdt1.0 giả định kênh {{c1::hoàn toàn tin cậy}}. rdt2.0 xử lý lỗi bit bằng checksum và phản hồi {{c2::ACK/NAK}}. rdt2.1 thêm {{c3::số thứ tự (seq)}} để phát hiện gói trùng. rdt2.2 bỏ NAK, dùng {{c4::ACK trùng}} thay cho NAK. rdt3.0 thêm {{c5::timer}} để xử lý mất gói và còn gọi là {{c6::alternating-bit protocol}}.
```

```cloze
Stop-and-wait có hiệu suất rất thấp vì bên gửi phải chờ một {{c1::RTT}} sau mỗi gói. Pipelining cho phép gửi nhiều gói cùng lúc. Go-Back-N dùng ACK {{c2::tích lũy}}, bên nhận {{c3::bỏ}} gói sai thứ tự, timeout thì gửi lại {{c4::toàn bộ gói chưa ACK}}. Selective Repeat ACK {{c5::riêng từng gói}}, bên nhận {{c6::đệm}} gói sai thứ tự, mỗi gói có {{c7::timer riêng}}, và kích thước cửa sổ tối đa bằng {{c8::nửa không gian số thứ tự}}.
```

```cloze
Tách kênh dùng {{c1::địa chỉ IP và port}} trong header để giao segment tới đúng socket. Socket UDP được định danh bằng {{c2::(IP đích, port đích)}}, còn socket TCP được định danh bằng {{c3::bộ tứ (4-tuple)}}. Trong TCP, sequence number đếm theo {{c4::byte}}, còn trường {{c5::receive window}} dùng cho điều khiển luồng.
```
