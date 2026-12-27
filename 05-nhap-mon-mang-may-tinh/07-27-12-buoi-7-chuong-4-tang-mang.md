---
title: "Buổi 7 - Chương 4: Tầng mạng"
description: "Ghi chú buổi 7 môn Nhập môn mạng máy tính: chương 4 - Tầng mạng."
date: 2026-12-27
---

# Buổi 7 - Chương 4: Tầng mạng

- **Ngày**: 27/12/2026
- **Môn**: Nhập môn mạng máy tính (IT005.G13.CN2.TTNT)
- **Giảng viên**: Đỗ Thị Hương Lan
- **Lịch học**: Chủ nhật, 8h00 - 11h45
- **Nội dung**: Chương 4 - Tầng mạng (Network Layer)

## Cấu trúc địa chỉ IPv4

- Địa chỉ IPv4 dài ==32 bit==, chia thành 4 **octet**, mỗi octet 8 bit.
- Có thể trình bày ở:
  - **Dạng thập phân** (dotted decimal): `172.16.30.56`
  - **Dạng nhị phân**: `10101100 00010000 00011110 00111000`
- Địa chỉ gồm ==2 phần==: **NETWORK ID** (phần mạng) và **HOST ID** (phần host) - ranh giới giữa hai phần do subnet mask quy định.

| Octet | Thập phân | Nhị phân |
|---|---|---|
| 1 | 172 | 10101100 |
| 2 | 16 | 00010000 |
| 3 | 30 | 00011110 |
| 4 | 56 | 00111000 |

![Cấu trúc địa chỉ IPv4 32 bit: 4 octet, gồm NETWORK ID và HOST ID](../assets/ipv4-address-structure.png)

## Phân lớp địa chỉ (Classful addressing)

Địa chỉ IPv4 được chia thành 5 lớp ==A, B, C, D, E== dựa vào bit đầu tiên của octet đầu.

| Class | netid (bytes) | hostid (bytes) | Codification | Range |
|---|---|---|---|---|
| A | 1 | 3 | `0xxxx...x` | 0.0.0.0 ~ 127.255.255.255 |
| B | 2 | 2 | `10xxx...x` | 128.0.0.0 ~ 191.255.255.255 |
| C | 3 | 1 | `110xx...x` | 192.0.0.0 ~ 223.255.255.255 |
| D | - | - | `1110x...x` | 224.0.0.0 ~ 239.255.255.255 |
| E | - | - | `1111x...x` | 240.0.0.0 ~ 255.255.255.255 |

| Class | Octet đầu của địa chỉ IP | Subnet mask mặc định | Network / Host | Số mạng | Số node tối đa mỗi mạng |
|---|---|---|---|---|---|
| A | 1 - 126 | 255.0.0.0 | N.H.H.H | 126 | 16,777,214 |
| B | 128 - 191 | 255.255.0.0 | N.N.H.H | 16,384 | 65,534 |
| C | 192 - 223 | 255.255.255.0 | N.N.N.H | 2,097,152 | 254 |
| D | 224 - 239 | | | | |
| E | 240 - 254 | | | | |

> [!NOTE]
> Lớp D (224.0.0.0 ~ 239.255.255.255) dùng cho ==multicast==, lớp E (240.0.0.0 trở lên) dự phòng - hai lớp này không dùng cho địa chỉ host thông thường. Lớp A có 0 và 127 dành riêng nên octet đầu hợp lệ là 1 - 126.

## Phân loại địa chỉ IP trong quá trình truyền thông

Dựa vào phần **HostID** của địa chỉ:

- **Địa chỉ mạng (Network)**: ==tất cả bit HostID = 0==
- **Địa chỉ quảng bá (Broadcast)**: ==tất cả bit HostID = 1==
- **Địa chỉ dùng cho host**: ==trường hợp còn lại== (HostID không toàn 0 và không toàn 1)

Ví dụ:

- `192.168.1.0` (`11000000 10101000 00000001` **00000000**) là ==địa chỉ mạng== của lớp C (3 octet NetID, octet cuối HostID = 0).
- `10.255.255.255` (`00001010` **11111111 11111111 11111111**) là ==địa chỉ quảng bá== lớp A (1 octet NetID, 3 octet HostID = 1).
- `129.16.0.10` (`10000001 00010000` **00000000 00001010**) là ==địa chỉ cho host== của lớp B (2 octet NetID, 2 octet HostID không toàn 0/1).

## Phân loại địa chỉ IP theo phạm vi hoạt động

- **Private IP** (địa chỉ riêng): dùng trong mạng ==LAN==, có thể ==dùng lặp lại== ở các mạng LAN khác nhau.
  - Lớp A: `10.0.0.0` → `10.255.255.255`
  - Lớp B: `172.16.0.0` → `172.31.255.255`
  - Lớp C: `192.168.0.0` → `192.168.255.255`
- **Public IP** (địa chỉ công cộng): dùng trong mạng ==WAN== (A, B, C), dùng để ==định tuyến trên Internet==, là ==duy nhất== cho mỗi host tham gia Internet.
- **Loopback IP**: khối địa chỉ cho các mục đích ==loopback== (tự liên lạc với chính máy mình).
  - Dải địa chỉ: `127.0.0.1` → `127.255.255.254`
  - Vai trò:
    - Tự kiểm tra network stack trên chính máy: packet đi vòng trong máy qua đủ các tầng TCP/IP, ==không ra card mạng== và không cần mạng thật.
    - Test/chẩn đoán dịch vụ local: mở `http://127.0.0.1:8080` để kiểm tra web server, hoặc `ping 127.0.0.1` để kiểm tra TCP/IP.
    - Liên lạc giữa các tiến trình ==cùng máy== (client - server trên cùng host).
    - Cô lập dịch vụ: bind vào `127.0.0.1` thì chỉ máy đó truy cập được, không lộ ra mạng ngoài.
    - Packet gửi tới loopback ==không bao giờ đi ra ngoài máy== nên địa chỉ này không cấp cho host thật trên LAN/Internet.

## Subnet mask và số prefix (CIDR)

**CIDR** = Classless Inter-Domain Routing.

- **Subnet mask** gồm ==32 bit nhị phân==, đi kèm một địa chỉ IP.
- Một số subnet mask chuẩn:
  - `255.0.0.0` (Lớp A)
  - `255.255.0.0` (Lớp B)
  - `255.255.255.0` (Lớp C) = `11111111.11111111.11111111.00000000` ~ **/24**
  - `192.168.1.100 / 255.255.255.192` (= /26)
- **Prefix /x**: x là ==số bit dùng cho NetID==.
  - Ví dụ: `192.168.1.0/24` thì NetID có ==24 bit==.
- Trong CIDR, có thể dùng prefix ==khác /8, /16, /24== (không bắt buộc theo lớp).
  - Ví dụ: `172.16.1.20/20` thì NetID có ==20 bit== (không phải 16 bit).

### Địa chỉ IP dạng CIDR

- **CIDR** = Classless Inter-Domain Routing (phát âm là "cider").
- Phần mạng con của địa chỉ có ==độ dài tuỳ ý==.
- Định dạng địa chỉ: ==`abcd/x`==, trong đó `x` là ==số bit trong phần mạng con== của địa chỉ.
- Ví dụ `200.23.16.0/23`:
  - Nhị phân: `11001000 00010111 00010000 00000000`
  - Phần mạng con (23 bit): `11001000 00010111 0001000`
  - Phần host (9 bit): `0 00000000`

## Địa chỉ IP: làm thế nào để có được một địa chỉ?

Đó thực sự là ==hai câu hỏi==:

1. Làm cách nào để **host** nhận được địa chỉ IP trong mạng của nó (phần địa chỉ host)?
2. Làm thế nào để một **mạng** có được địa chỉ IP cho chính nó (phần mạng của địa chỉ)?

Làm thế nào để host có được địa chỉ IP?

- Được ==mã hoá cứng== bởi sysadmin trong file cấu hình (ví dụ: `/etc/rc.config` trong UNIX).
- **DHCP** (Dynamic Host Configuration Protocol): ==tự động lấy địa chỉ từ máy chủ DHCP==.
  - "Cắm là chạy" (plug-and-play).

## Giao thức DHCP

Quá trình xin địa chỉ IP giữa client và máy chủ DHCP (ví dụ `223.1.2.5`):

![Sơ đồ DHCP discover, offer, request, ACK giữa máy chủ DHCP và client vào mạng](../assets/dhcp-dora-sequence.png)

| Bước | Thông điệp | Chiều gửi | Nội dung |
|---|---|---|---|
| 1 | **DHCP discover** | Client → Server | Quảng bá: "Có máy chủ DHCP ngoài đó không?" |
| 2 | **DHCP offer** | Server → Client | Quảng bá: "Tôi là máy chủ DHCP! Đây là một địa chỉ IP bạn có thể sử dụng" |
| 3 | **DHCP request** | Client → Server | Quảng bá: "OK. Tôi muốn sử dụng địa chỉ IP này!" |
| 4 | **DHCP ACK** | Server → Client | Quảng bá: "OK. Bạn đã có địa chỉ IP đó!" |

> [!NOTE]
> Hai bước đầu (discover, offer) có thể được bỏ qua "nếu client nhớ và muốn sử dụng lại địa chỉ mạng đã cấp phát trước đó" [RFC 2131].

## Chia subnet

Gọi:

- $n$: ==số bit mượn== từ phần HostID để làm Subnet ID
- $m$: ==số bit host còn lại== trên mỗi subnet

Công thức:

- Số subnet có thể chia được: ==$2^n$==
- Số host có trên mỗi subnet: ==$2^m - 2$== (*)
- Quan hệ: ==$n + m$ = số bit phần host của mạng ban đầu==

```mermaid
flowchart TD
  subgraph before["Mạng ban đầu"]
    direction LR
    net1["NETWORK ID"] --- host1["HOSTID"]
  end
  subgraph after["Sau khi chia subnet"]
    direction LR
    net2["NETWORK ID"] --- sub["SUBNET (n bit)"] --- host2["HOSTID (m bit)"]
  end
  before --> after
```

> [!NOTE]
> (*) Trừ 2 địa chỉ: ==địa chỉ mạng== (HostID toàn 0) và ==địa chỉ quảng bá== (HostID toàn 1).

### Ví dụ chia subnet

**Hỏi**: Cho mạng ban đầu là `192.168.1.0/24`. Nếu chia mạng này ra **4 mạng**, hãy cho biết thông tin của mỗi mạng?

Phân tích mạng ban đầu dạng nhị phân: 24 bit đầu là NetID, 8 bit cuối là HostID `XXXXXXXX`:

`11000000.10101000.00000001.XXXXXXXX` = `192.168.1.0/24`

Mạng này có ==256 địa chỉ== (`2^8`), từ `192.168.1.0` đến `192.168.1.255`:

| Thập phân | Nhị phân |
|---|---|
| 192.168.1.0 | `11000000.10101000.00000001.00000000` |
| 192.168.1.1 | `11000000.10101000.00000001.00000001` |
| 192.168.1.2 | `11000000.10101000.00000001.00000010` |
| ... | ... |
| 192.168.1.253 | `11000000.10101000.00000001.11111101` |
| 192.168.1.254 | `11000000.10101000.00000001.11111110` |
| 192.168.1.255 | `11000000.10101000.00000001.11111111` |

1. Xác định số bit mượn $n$:
   - Số subnet $2^n = 4 \Rightarrow ==n = 2==$.
2. Xác định số bit $m$ còn lại và số host trong mỗi mạng con:
   - Số bit host ban đầu: $32 - 24 = 8$.
   - Số bit $m$: $8 - n = 8 - 2 = ==6==$.
   - Số host/mỗi mạng con: $2^m - 2 = 2^6 - 2 = ==62==$.

Prefix mới: $24 + 2 = /26$ (mask `255.255.255.192`).

4 subnet sau khi chia (2 bit mượn ở octet cuối `00`, `01`, `10`, `11`):

| Subnet | Nhị phân octet cuối | Địa chỉ mạng |
|---|---|---|
| 1 | `00xxxxxx` | `192.168.1.0/26` |
| 2 | `01xxxxxx` | `192.168.1.64/26` |
| 3 | `10xxxxxx` | `192.168.1.128/26` |
| 4 | `11xxxxxx` | `192.168.1.192/26` |

Dạng nhị phân đầy đủ:

- `192.168.1.0` → `11000000.10101000.00000001.00xxxxxx`
- `192.168.1.64` → `11000000.10101000.00000001.01xxxxxx`
- `192.168.1.128` → `11000000.10101000.00000001.10xxxxxx`
- `192.168.1.192` → `11000000.10101000.00000001.11xxxxxx`

Mỗi subnet còn ==6 bit host== (`xxxxxx`) → 64 địa chỉ, 62 host dùng được.

## VLSM (Variable Length Subnet Mask)

### Ví dụ 3 (VLSM)

Cho lớp địa chỉ IP `192.168.1.0/24`. Chia subnet cho 4 mạng với số host lớn nhất lần lượt là ==120, 60, 15, 10==. Hãy xác định các subnet được chia (địa chỉ mạng, subnet mask, dải IP có thể dùng cho host, địa chỉ broadcast).

**Giải**:

- Sắp xếp theo thứ tự ==giảm dần== dựa trên khối các yêu cầu.
  - Ví dụ: 120, 60, 15, 10
- Phân bổ cho các mạng theo thứ tự trên, và lựa chọn prefix phù hợp với số lượng host (tham chiếu bảng).

| Prefix | Số lượng host |
|---|---|
| /24 | 254 |
| /25 | 126 |
| /26 | 62 |
| /27 | 30 |
| /28 | 14 |
| /29 | 6 |
| /30 | 2 |

- Ví dụ: Lần chia thứ 1
  - Dùng mạng ==`192.168.1.0/25`== để phục vụ cho mạng 120 máy (`192.168.1.0` – `192.168.1.127`).
  - Còn lại mạng ==`192.168.1.128/25`== (128 địa chỉ).

## Định dạng của IP datagram

IP datagram gồm **header** (20 byte cơ bản, có thể thêm options) và **payload data**. Các trường xếp theo hàng 32 bit:

| Trường | Độ rộng (bit) | Ý nghĩa |
|---|---|---|
| `ver` | 4 | Số phiên bản giao thức IP |
| `head. len` | 4 | Kích thước header (byte) |
| `type of service` | 8 | "Loại" dịch vụ: Diffserv (bit 0:5), ECN (bit 6:7) |
| `length` | 16 | Tổng độ dài datagram (byte) |
| `16-bit identifier` | 16 | Định danh datagram, dùng khi phân mảnh |
| `flags` | 3 | Cờ điều khiển phân mảnh (fragment) |
| `fragment offset` | 13 | Vị trí mảnh trong datagram gốc |
| `time to live` (TTL) | 8 | Số hop tối đa còn lại, ==giảm 1 ở mỗi router== |
| `upper layer` | 8 | Giao thức tầng trên (ví dụ TCP hoặc UDP) |
| `header checksum` | 16 | Kiểm tra tính toàn vẹn của header |
| `source IP address` | 32 | Địa chỉ IP nguồn |
| `destination IP address` | 32 | Địa chỉ IP đích |
| `options (if any)` | tuỳ chọn | Tuỳ chọn |
| `payload data` | thay đổi | Dữ liệu, thường là TCP hoặc UDP segment |

- ==Độ dài tối đa== của IP datagram: 64K byte; thông thường 1500 byte trở lại (MTU Ethernet).
- **Overhead** cho TCP + IP:
  - 20 byte TCP
  - 20 byte IP
  - ==40 byte + app layer overhead== cho TCP+IP.

## Chuyển tiếp dựa trên địa chỉ đích đến

Bảng chuyển tiếp (forwarding table) tra cứu dải địa chỉ đích để chọn interface đầu ra:

![Bảng forwarding table: các dải địa chỉ đích theo nhị phân ánh xạ tới Link Interface 0, 3, 1, 2 và otherwise](../assets/ipv4-forwarding-table.png)

**Hỏi**: điều gì sẽ xảy ra nếu các phạm vi không được phân chia hợp lý?

<details>
<summary>Giải thích</summary>

- Các phạm vi cần ==không chồng lấn== (hoặc phải có quy tắc rõ ràng) để mỗi địa chỉ đích ánh xạ tới đúng một interface.
- Trong bảng trên, dải của interface 3 (`...00010000 00000100` - `...00010000 00000111`) ==nằm lồng bên trong== dải của interface 0 (`...00010000 00000000` - `...00010111 11111111`). Khi đó router áp dụng quy tắc ==khớp tiền tố dài nhất (longest prefix match)==: địa chỉ nào khớp cả hai thì chọn dải cụ thể hơn → interface 3.
- Nếu các dải chồng lấn mà không có luật ưu tiên hợp lý → ==không xác định được interface== (chuyển tiếp mơ hồ, sai hướng).
- Nếu các dải không phủ hết không gian địa chỉ → các địa chỉ còn lại rơi vào dòng ==otherwise== (mặc định) → interface 3.
- Nếu dải bị chồng lấn/không liên tục không hợp lý thì việc ==tổng hợp tuyến (route aggregation)== và tra bảng trở nên phức tạp, dễ cấu hình sai.

</details>

## Kết hợp tiền tố dài nhất (Longest Prefix Match)

Khi tìm mục nhập bảng chuyển tiếp cho một địa chỉ đích, hãy sử dụng ==tiền tố địa chỉ dài nhất khớp với địa chỉ đích==.

| Phạm vi địa chỉ đích | Cổng kết nối |
|---|---|
| `11001000 00010111 00010*** ********` | 0 |
| `11001000 00010111 00011000 ********` | 1 |
| `11001000 00010111 00011*** ********` | 2 |
| Ngược lại | 3 |

Ví dụ:

- `11001000 00010111 00010110 10100001` → cổng nào?
- `11001000 00010111 00011000 10101010` → cổng nào?

<details>
<summary>Giải ví dụ</summary>

- `11001000 00010111 00010110 10100001`: octet 3 = `00010110` khớp mẫu `00010***` (mục 0), không khớp `00011000` (mục 1), không khớp `00011***` (mục 2) → ==cổng 0==.
- `11001000 00010111 00011000 10101010`: octet 3 = `00011000` khớp cả mẫu `00011000` (mục 1, tiền tố 24 bit) và `00011***` (mục 2, tiền tố 21 bit). Chọn tiền tố dài nhất → ==cổng 1==.

</details>

## Bài tập

**1.** Để biết một địa chỉ IP thuộc lớp địa chỉ nào, ta căn cứ vào thành phần nào?

a. Mặt nạ mạng (Subnet Mask)
b. Địa chỉ của DHCP
c. Số dấu chấm trong địa chỉ
d. Giá trị của octet (byte) đầu

<details>
<summary>Giải bài 1</summary>

Đáp án: **d. Giá trị của octet (byte) đầu**

Bit đầu (hoặc vài bit đầu) của octet đầu quy định lớp: `0` → lớp A, `10` → lớp B, `110` → lớp C, `1110` → lớp D, `1111` → lớp E. Ví dụ octet đầu 1 - 126 → lớp A, 128 - 191 → lớp B, 192 - 223 → lớp C.

</details>

**2.** Byte đầu tiên của một địa chỉ IP có dạng `11100001`. Vậy nó thuộc lớp nào?

a. Lớp B
b. Lớp D
c. Lớp C
d. Lớp E

<details>
<summary>Giải bài 2</summary>

Đáp án: **b. Lớp D**

`11100001` = 225, nằm trong dải 224 - 239 và có tiền tố bit `1110` → ==lớp D== (dùng cho multicast).

</details>

**3.** Một địa chỉ mạng lớp C được chia thành 5 mạng con (Subnet). Mặt nạ mạng (Subnet Mask) cần dùng là?

a. 255.255.255.252
b. 255.255.255.240
c. 255.255.255.224
d. 255.255.255.248

<details>
<summary>Giải bài 3</summary>

Đáp án: **c. 255.255.255.224**

Mạng lớp C mặc định /24, còn 8 bit host. Cần 5 subnet → mượn $m$ bit sao cho $2^m \ge 5$: $m = 3$ (vì $2^2 = 4 < 5$, $2^3 = 8 \ge 5$).

Prefix mới: $24 + 3 = 27$ → `/27` = `255.255.255.224`.

</details>

**4.** Một mạng lớp B cần chia thành 3 mạng con. Sử dụng Subnet Mask nào sau đây?

a. 255.255.224.0
b. 255.255.192.0
c. 255.0.0.255
d. 255.255.255.224

<details>
<summary>Giải bài 4</summary>

Đáp án: **b. 255.255.192.0**

Mạng lớp B mặc định /16. Cần 3 subnet → mượn $m$ bit sao cho $2^m \ge 3$: $m = 2$ ($2^2 = 4 \ge 3$).

Prefix mới: $16 + 2 = 18$ → `/18` = `255.255.192.0`.

</details>

**5.** Cho địa chỉ IP: `192.168.5.39/28`. Cho biết địa chỉ mạng của địa chỉ IP này?

a. 192.168.5.0
b. 192.168.5.32
c. 192.168.5.39
d. Tất cả đều sai

<details>
<summary>Giải bài 5</summary>

Đáp án: **b. 192.168.5.32**

`/28` nghĩa là 28 bit đầu là ==NetID==, còn 4 bit cuối là ==Host ID==. Ba octet đầu `192.168.5` giữ nguyên, chỉ xét octet cuối (8 bit):

| | Nhị phân 8 bit | Thập phân |
|---|---|---|
| Địa chỉ IP (`.39`) | `0010 0111` | 39 |
| Subnet mask `/28` | `1111 0000` | 240 |
| IP AND mask | `0010 0000` | 32 |

- 4 bit đầu của octet cuối (`0010`) là phần **NetID** → giữ lại.
- 4 bit cuối (`0111`) là phần **Host ID** → đặt về `0000` để được địa chỉ mạng.
- Kết quả `0010 0000` = 32 → ==địa chỉ mạng: `192.168.5.32`==.
- (Host cuối `0111` → broadcast `0010 1111` = 47; dải host dùng được là .33 - .46.)

> [!NOTE]
> Phân biệt **subnet mask** và **địa chỉ mạng**:
> - Subnet mask có các bit `1` liên tục từ trái sang → số bit `1` cho biết ==có bao nhiêu bit đầu là NetID== (ở `/28` là 28 bit 1, cắt ngay sau bit thứ 4 của octet cuối).
> - Địa chỉ mạng = ==lấy IP đó, giữ nguyên phần NetID theo IP và đặt các bit host về 0== (tức IP AND mask), **không phải** lấy giá trị của mask.
> - Vậy với `192.168.5.39/28`: mask `255.255.255.240` chỉ cho biết cắt ở đâu; địa chỉ mạng là `192.168.5.32` (giữ 28 bit đầu của IP, 4 bit host cuối đặt về 0).

</details>

### Câu 3: Kết hợp các cặp IP thuộc cùng subnet?

(1) `192.168.1.10/27`
(2) `192.168.1.140/27`
(3) `192.168.1.127/27`
(4) `192.168.1.70/27`
(5) `192.168.1.93/27`
(6) `192.168.1.31/27`
(7) `192.168.1.128/27`
(8) `192.168.1.100/27`

<details>
<summary>Giải câu 3</summary>

`/27` → mask `255.255.255.224`, còn $32 - 27 = 5$ bit host → bước nhảy $2^5 = 32$. Các subnet ở octet cuối: `.0`, `.32`, `.64`, `.96`, `.128`, `.160`, `.192`, `.224` (mỗi subnet 32 địa chỉ).

| IP | Octet cuối | Subnet chứa nó |
|---|---|---|
| (1) 192.168.1.10/27 | 10 | 192.168.1.0/27 (0 - 31) |
| (2) 192.168.1.140/27 | 140 | 192.168.1.128/27 (128 - 159) |
| (3) 192.168.1.127/27 | 127 | 192.168.1.96/27 (96 - 127) |
| (4) 192.168.1.70/27 | 70 | 192.168.1.64/27 (64 - 95) |
| (5) 192.168.1.93/27 | 93 | 192.168.1.64/27 (64 - 95) |
| (6) 192.168.1.31/27 | 31 | 192.168.1.0/27 (0 - 31) |
| (7) 192.168.1.128/27 | 128 | 192.168.1.128/27 (128 - 159) |
| (8) 192.168.1.100/27 | 100 | 192.168.1.96/27 (96 - 127) |

Các cặp cùng subnet:

- **(1) - (6)**: cùng subnet `192.168.1.0/27`
- **(2) - (7)**: cùng subnet `192.168.1.128/27`
- **(3) - (8)**: cùng subnet `192.168.1.96/27`
- **(4) - (5)**: cùng subnet `192.168.1.64/27`

</details>
