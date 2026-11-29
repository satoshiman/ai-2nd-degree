---
title: "Buổi 4 - Chương 2: Tầng ứng dụng (tiếp) và lab"
description: "Ghi chú buổi 4 môn Nhập môn mạng máy tính: chương 2 tầng ứng dụng phần tiếp theo (E-mail, SMTP, POP/IMAP, DNS, lập trình socket) và bài lab."
date: 2026-11-29
---

# Buổi 4 - Chương 2: Tầng ứng dụng (tiếp) và lab

- **Ngày**: 29/11/2026
- **Môn**: Nhập môn mạng máy tính (IT005.G13.CN2.TTNT)
- **Giảng viên**: Đỗ Thị Hương Lan
- **Lịch học**: Chủ nhật, 8h00 - 11h45
- **Nội dung**: Chương 2 - Tầng ứng dụng (tiếp): E-mail (SMTP, POP/IMAP), DNS, lập trình socket TCP/UDP; Lab

> [!NOTE]
> Tiếp nối [buổi 3](./03-22-11-buoi-3-chuong-2-tang-ung-dung) - buổi trước kết thúc ở phần Cookie, buổi này đi tiếp mục 3 của chương 2 (E-mail: SMTP, POP/IMAP), sau đó là DNS và lập trình socket.

## E-mail - Thư điện tử

### Ba thành phần chính

Hệ thống e-mail gồm **3 thành phần**:

1. **User agents** (tác tử người dùng)
2. **Máy chủ thư điện tử** (mail server)
3. **Giao thức truyền thư đơn giản** (Simple Mail Transfer Protocol - **SMTP**)

```mermaid
flowchart LR
    subgraph sender["📤 Phía gửi"]
        UA1["👩 user agent"] -->|"SMTP"| MS1["🖥️ mail server"]
    end
    subgraph receiver["📥 Phía nhận"]
        MS2["🖥️ mail server"] --> UA2["👨 user agent"]
    end
    MS1 -->|"SMTP"| MS2
```

### User Agent

- Còn gọi là **"mail reader"** (trình đọc thư).
- Cho phép người dùng **soạn thảo, chỉnh sửa, đọc** thư điện tử.
- **Ví dụ**: Outlook, ứng dụng mail trên iPhone.
- Thư đi và thư đến được **lưu trữ trên máy chủ** (không nằm cố định trên máy người dùng).

### Máy chủ thư điện tử (mail server)

Trên mỗi mail server có 2 cấu trúc dữ liệu quan trọng:

| Cấu trúc | Vai trò |
|---|---|
| **Hộp thư người dùng** (user mailbox) | Chứa **thư đến** của người dùng - mỗi người dùng có một hộp thư riêng trên máy chủ |
| **Hàng đợi thông điệp đi** (outgoing message queue) | Chứa các thư **đang chờ được gửi đi** tới mail server của người nhận |

### SMTP - giao thức truyền thư (RFC 5321)

- SMTP sử dụng **TCP** để truyền thông điệp thư điện tử một cách **tin cậy** từ máy khách đến **cổng 25** của máy chủ.
- **Truyền trực tiếp**: máy chủ gửi thư đến máy chủ nhận.
- Là giao thức kiểu **"đẩy" (push)**: bên gửi chủ động đẩy thư sang bên nhận, khác với HTTP là kiểu **"kéo" (pull)**.

**Ba giai đoạn truyền:**

1. **Bắt tay** (handshaking - lời chào)
2. **Truyền thông điệp**
3. **Đóng** kết nối

**Tương tác lệnh/phản hồi** (như HTTP):

- **Lệnh**: văn bản **ASCII**.
- **Phản hồi**: **mã trạng thái** và **cụm từ** mô tả.

```mermaid
sequenceDiagram
    participant C as 🖥️ "client"<br/>SMTP server
    participant S as 🖥️ "server"<br/>SMTP server
    C->>S: Khởi tạo kết nối TCP (cổng 25)
    S->>C: Kết nối TCP bắt đầu
    Note over C,S: ⏱️ ~1 RTT thiết lập TCP
    S->>C: 220
    C->>S: HELO
    S->>C: 250 Hello
    Note over C,S: 🤝 SMTP handshaking
    C->>S: SMTP transfers (MAIL FROM / RCPT TO / DATA / ...)
    Note over C,S: 📨 Truyền thông điệp → đóng kết nối
```

> [!TIP]
> **So sánh nhanh SMTP và HTTP** (câu hỏi hay gặp khi thi):
>
> - **Giống**: đều dùng TCP, trao đổi lệnh/phản hồi bằng văn bản ASCII, phản hồi có mã trạng thái.
> - **Khác chiều**: HTTP là **pull** (client kéo dữ liệu về), SMTP là **push** (bên gửi đẩy thư đi).
> - **Khác cách đóng gói**: HTTP gói mỗi đối tượng trong một response riêng, SMTP gửi nhiều đối tượng trong **một thư multipart**.
> - **Kết nối**: SMTP dùng **kết nối bền vững** (persistent): một kết nối TCP gửi được nhiều thư cho cùng mail server đích.

## Tình huống: Alice gửi e-mail cho Bob

**Kịch bản**: Alice dùng user agent soạn thư gửi đến `bob@someschool.edu`. Cả Alice và Bob đều có hộp thư trên mail server của riêng mình.

| Bước | Hành động |
|---|---|
| **1** | Alice sử dụng **UA** để soạn e-mail gửi đến `bob@someschool.edu` |
| **2** | UA của Alice **gửi tin nhắn đến máy chủ thư của cô ấy bằng SMTP**; thư được đặt trong **hàng đợi thư** |
| **3** | **Phía máy khách của SMTP** tại máy chủ thư (của Alice) **mở kết nối TCP** với máy chủ thư điện tử của Bob |
| **4** | Máy khách SMTP **gửi tin nhắn của Alice qua kết nối TCP** |
| **5** | Máy chủ thư của Bob **đặt thư trong hộp thư của Bob** |
| **6** | Bob dùng **UA** của mình để **đọc** tin nhắn |

```mermaid
sequenceDiagram
    participant UA_A as 👩 UA của Alice
    participant MS_A as 🖥️ Mail server của Alice
    participant MS_B as 🖥️ Mail server của Bob
    participant UA_B as 👨 UA của Bob
    UA_A->>UA_A: 1. Soạn thư đến bob@someschool.edu
    UA_A->>MS_A: 2. Gửi thư bằng SMTP → vào hàng đợi thư
    MS_A->>MS_B: 3. Mở kết nối TCP (cổng 25)
    MS_A->>MS_B: 4. Gửi thư của Alice qua TCP (SMTP)
    MS_B->>MS_B: 5. Đặt thư vào hộp thư của Bob
    UA_B->>MS_B: 6. Bob đọc thư bằng UA
```

> [!WARNING]
> **SMTP chỉ để đẩy e-mail đi - KHÔNG phải để lấy e-mail về.** SMTP chỉ lo phần đẩy thư: UA của Alice → mail server của Alice → mail server của Bob (bước 2 - 4). Ở **bước 6**, thư đã nằm sẵn trong hộp thư của Bob trên máy chủ; Bob **kéo** thư về bằng giao thức **truy cập thư** (mail access protocol) như POP3, IMAP hoặc qua webmail - chứ không dùng SMTP. Đây là lý do hệ thống e-mail cần tới 2 loại giao thức: một cho đường đi, một cho đường đọc.

> [!TIP]
> Khớp lại với bảng cổng ở buổi 3: SMTP dùng **TCP cổng 25**, POP3 dùng **TCP cổng 110**. Mail server của Alice đóng **hai vai trò**: là *server* khi nhận thư từ UA của Alice (bước 2), là *client* khi chủ động kết nối sang mail server của Bob (bước 3 - 4).

### Tương tác SMTP mẫu

Phiên SMTP mẫu giữa máy khách `crepes.fr` (máy chủ thư của Alice) và máy chủ `hamburger.edu` (máy chủ thư của Bob). `C:` là dòng máy khách gửi, `S:` là dòng máy chủ trả lời:

```text
S: 220 hamburger.edu
C: HELO crepes.fr
S: 250 Hello crepes.fr, pleased to meet you
C: MAIL FROM: <alice@crepes.fr>
S: 250 alice@crepes.fr... Sender ok
C: RCPT TO: <bob@hamburger.edu>
S: 250 bob@hamburger.edu ... Recipient ok
C: DATA
S: 354 Enter mail, end with "." on a line by itself
C: Do you like ketchup?
C: How about pickles?
C: .
S: 250 Message accepted for delivery
C: QUIT
S: 221 hamburger.edu closing connection
```

Các lệnh SMTP của máy khách:

| Lệnh | Ý nghĩa |
|---|---|
| `HELO crepes.fr` | **Bắt tay** (handshake): máy khách chào máy chủ, tự giới thiệu tên miền của mình |
| `MAIL FROM: <alice@crepes.fr>` | Khai báo **địa chỉ người gửi** |
| `RCPT TO: <bob@hamburger.edu>` | Khai báo **địa chỉ người nhận** (lặp lại được nếu nhiều người nhận) |
| `DATA` | Bắt đầu gửi **nội dung thư**; kết thúc bằng dòng chỉ chứa dấu chấm `.` |
| `QUIT` | Yêu cầu **đóng kết nối** |

Các mã trả lời của máy chủ:

| Mã | Ý nghĩa |
|---|---|
| `220` | Máy chủ sẵn sàng (gửi ngay khi kết nối TCP được mở) |
| `250` | Lệnh thành công (`Sender ok`, `Recipient ok`, `Message accepted for delivery`) |
| `354` | Chấp nhận `DATA` - mời máy khách nhập thư, kết thúc bằng `.` trên dòng riêng |
| `221` | Máy chủ đóng kết nối (sau `QUIT`) |

> [!NOTE]
> Giống HTTP, SMTP trao đổi bằng **văn bản ASCII** dễ đọc: client gửi **lệnh** (command), server trả **mã trạng thái + cụm từ mô tả** (status code + phrase). Toàn phiên gồm 3 giai đoạn: **bắt tay** (`HELO`/`220`/`250`), **truyền thư** (`MAIL FROM` → `RCPT TO` → `DATA` → nội dung → `.`), **đóng kết nối** (`QUIT`/`221`).

> [!TIP]
> Có thể tự tương tác SMTP bằng tay giống lab `telnet`/HTTP ở buổi 3: `nc -v <mail-server> 25` rồi gõ `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`... Chú ý `MAIL FROM`/`RCPT TO` là **envelope** (phong bì) - địa chỉ dùng để định tuyến thư, khác với các dòng `From:`/`To:` **trong nội dung thư** mà người nhận nhìn thấy.

### Định dạng thư - email

- **SMTP** là giao thức **trao đổi** thư e-mail, định nghĩa trong **RFC 5321**.
- **RFC 2822** định nghĩa **cú pháp cho thông điệp** email (định dạng của chính lá thư được truyền đi).

Cấu trúc một thông điệp thư:

```text
┌─────────────────────────────┐
│ header                      │
│   To: ...                   │
│   From: ...                 │
│   Subject: ...              │
├─────────────────────────────┤
│ (dòng trống)                │
├─────────────────────────────┤
│ body                        │
│   "thông điệp"              │
└─────────────────────────────┘
```

| Phần | Nội dung |
|---|---|
| **Header** | Các dòng header nằm **trong phần nội dung DATA** của thư, ví dụ: `To:`, `From:`, `Subject:` |
| **Dòng trống** | Ngăn cách header và body |
| **Body** | "Thông điệp" - **chỉ các ký tự ASCII** |

> [!NOTE]
> Body chỉ chứa ASCII 7 bit, vậy thư tiếng Việt có dấu, ảnh hay file đính kèm gửi bằng cách nào? Dùng chuẩn **MIME** (Multipurpose Internet Mail Extensions): thêm các header như `Content-Type`, `Content-Transfer-Encoding` và mã hóa dữ liệu nhị phân thành ASCII (thường là **base64**). Vì vậy file đính kèm khi gửi đi to hơn file gốc khoảng 33%.

> [!WARNING]
> Các dòng header `To:`/`From:` trong thư **khác với** lệnh SMTP `MAIL FROM:` và `RCPT TO`. Lệnh SMTP là **phong bì** (envelope) - địa chỉ dùng để máy chủ định tuyến thư; header `To:`/`From:` nằm **trong nội dung** - là phần người nhận nhìn thấy khi mở thư. Một thư có thể ghi `From:` một địa chỉ nhưng `MAIL FROM` lại là địa chỉ khác - đây là cơ sở của thủ thuật **giả mạo người gửi** (email spoofing).

### Truy xuất email: các giao thức truy cập thư

```mermaid
flowchart LR
    UA1["👩 user agent"] -->|"SMTP"| MS1["🖥️ Máy chủ thư<br/>của người gửi"]
    MS1 -->|"SMTP"| MS2["🖥️ Máy chủ thư<br/>của người nhận"]
    MS2 -->|"Giao thức truy cập thư<br/>POP / IMAP / HTTP"| UA2["👨 user agent"]
```

| Giao thức | Vai trò |
|---|---|
| **SMTP** | **Gửi / lưu trữ** thư e-mail đến máy chủ của người nhận |
| **Giao thức truy cập thư** (mail access protocol) | **Truy xuất** thư e-mail từ máy chủ về user agent |

Ba giao thức truy cập thư chính:

| Giao thức | Chuẩn | Đặc điểm |
|---|---|---|
| **POP** (Post Office Protocol) | RFC 1939 | **Xác thực**, **tải thư về** máy người dùng |
| **IMAP** (Internet Mail Access Protocol) | RFC 3501 | Thư được **lưu trữ trên máy chủ**; IMAP cung cấp truy xuất, xóa và các **thư mục thư** (folder) được lưu trữ trên máy chủ |
| **HTTP** | - | Gmail, Hotmail, Yahoo!Mail, v.v. cung cấp **giao diện web** trên SMTP (để gửi), IMAP (hoặc POP) để truy xuất thư e-mail |

#### So sánh POP và IMAP

| Tiêu chí | POP (POP3) | IMAP |
|---|---|---|
| Nơi lưu thư | **Tải thư về** máy người dùng (mặc định xóa trên server sau khi tải - "download and delete") | **Lưu trữ trên máy chủ**, chỉ truy xuất khi đọc |
| Đọc trên nhiều thiết bị | ❌ Không - thư đã tải về máy A thì máy B không thấy | ✅ Có - thư nằm trên server nên máy nào cũng truy cập được |
| Thư mục (folder) | ❌ Không hỗ trợ - thư về một chỗ trên máy local | ✅ Hỗ trợ tạo/xóa/di chuyển thư giữa các thư mục **trên server** |
| Trạng thái giữa các phiên | Không lưu (đã tải thư nào, đọc thư nào...) | Lưu trên server: đã đọc/chưa đọc, cờ (flag), thư đã xóa... đồng bộ giữa mọi thiết bị |
| Dung lượng server | Nhẹ - thư xóa khỏi server sau khi tải | Nặng - toàn bộ hộp thư nằm trên server |
| Phù hợp | Một thiết bị duy nhất, muốn đọc offline toàn bộ | Nhiều thiết bị (điện thoại + laptop + web), cần đồng bộ |

> [!TIP]
> Cách nhớ: **POP = Post Office** - giống lấy thư tại bưu cục rồi mang về nhà (server không giữ bản); **IMAP = Internet Mail Access** - chỉ *truy cập* thư đặt sẵn trên server, giống xem hòm thư dùng chung. Thực tế POP3 có chế độ "download and keep" (giữ bản trên server), nhưng vẫn không đồng bộ được thư mục và trạng thái như IMAP.

> [!NOTE]
> Đây chính là câu trả lời cho câu hỏi đặt ra ở bước 6 của tình huống Alice - Bob: SMTP **đẩy** thư tới tận máy chủ của người nhận, còn việc **đọc** thư dùng một giao thức riêng. POP tải thư về hẳn máy người dùng; IMAP giữ thư trên server nên đọc được từ nhiều thiết bị với cùng thư mục đồng bộ; HTTP là webmail - trình duyệt làm giao diện, còn phía sau vẫn là SMTP để gửi và IMAP/POP để truy xuất.

> [!TIP]
> **Cổng thực tế khi cấu hình mail client** (Outlook, Thunderbird...). Cổng 25 trên slide là cổng giữa **mail server với mail server**; còn từ UA lên mail server, ngày nay dùng các cổng có mã hóa TLS và xác thực:
>
> | Giao thức | Cổng gốc | Cổng có mã hóa (TLS) |
> |---|---|---|
> | SMTP (UA gửi thư lên server) | 25 | 587 (STARTTLS, *submission*) hoặc 465 (SMTPS) |
> | POP3 | 110 | 995 (POP3S) |
> | IMAP | 143 | 993 (IMAPS) |
>
> Nhiều ISP chặn cổng 25 từ máy người dùng để chống máy nhiễm mã độc phát tán spam.

## DNS - Hệ thống tên miền (Domain Name System)

### Vấn đề: ánh xạ giữa địa chỉ IP và tên

Con người có **nhiều định danh**: SSN, họ tên, số hộ chiếu... Tương tự, các host và router trên Internet có **hai cách định danh**:

| Định danh | Ví dụ | Dùng bởi |
|---|---|---|
| **Địa chỉ IP** (32 bit) | `203.113.5.24` | Máy tính - dùng để **định địa chỉ gói tin** |
| **"Tên"** (hostname) | `uit.edu.vn` | Con người - dễ nhớ, dễ đọc |

→ **Câu hỏi**: làm sao để **ánh xạ** giữa địa chỉ IP và tên, và ngược lại? → Đó là việc của DNS.

### DNS là gì?

- **Cơ sở dữ liệu phân tán** (distributed database) được triển khai trong **hệ thống phân cấp** của **nhiều máy chủ DNS**.
- **DNS làm việc ở tầng ứng dụng**: các hệ thống đầu cuối và các máy chủ DNS giao tiếp để **phân giải tên** (ánh xạ địa chỉ ⇔ tên).

> [!NOTE]
> **Lưu ý quan trọng**: DNS phục vụ một chức năng **nằm trong phần lõi** của Internet (phân giải tên - việc mọi ứng dụng đều cần), nhưng được **thực hiện như một giao thức tầng ứng dụng** - tức là chạy trên các hệ thống đầu cuối, đẩy **sự phức tạp ra "biên" của mạng**. Đây đúng với triết lý thiết kế Internet: giữ mạng lõi đơn giản, để phần phức tạp cho đầu cuối xử lý.

### Các dịch vụ của DNS

Ngoài dịch vụ chính là **phân giải tên máy → địa chỉ IP**, DNS còn cung cấp:

| Dịch vụ | Mô tả |
|---|---|
| **Phân giải tên** (hostname → IP) | Dịch vụ cốt lõi - trình duyệt hỏi DNS trước khi mở kết nối TCP tới web server |
| **Bí danh máy** (host aliasing) | Lưu các **tên gốc** và **bí danh tương ứng** - một máy có tên chuẩn (canonical) và nhiều tên bí danh (alias) |
| **Bí danh máy chủ thư** (mail server aliasing) | Cho phép địa chỉ email và địa chỉ web của một tổ chức **giống nhau** |
| **Cân bằng tải** (load distribution) | Các **bản sao web server**: **nhiều địa chỉ IP** tương ứng cho **một tên miền** - DNS xoay vòng thứ tự IP trong phản hồi để chia tải |

#### Bí danh máy (host aliasing)

- Máy chủ thực có **tên chuẩn** (canonical hostname) thường dài và khó nhớ, ví dụ: `relay1.west-coast.enterprise.com`.
- Tổ chức đặt thêm các **bí danh** (alias) ngắn gọn, dễ nhớ, ví dụ: `enterprise.com`, `www.enterprise.com` - cả hai trỏ về **cùng một máy** `relay1.west-coast.enterprise.com`.
- Khi truy vấn một bí danh, DNS có thể trả về **cả tên chuẩn lẫn địa chỉ IP** của máy.

| Loại tên | Ví dụ | Vai trò |
|---|---|---|
| Canonical hostname | `relay1.west-coast.enterprise.com` | Tên "thật" của máy trong hệ thống - mô tả vị trí/vai trò vật lý |
| Alias hostname | `enterprise.com`, `www.enterprise.com` | Tên "đẹp" cho người dùng - trỏ về cùng máy canonical |

**Bí danh máy chủ thư** là ứng dụng tương tự cho email: địa chỉ email dùng tên đẹp `bob@enterprise.com`, nhưng mail server có canonical name khác như `relay1.west-coast.enterprise.com` - DNS cũng dùng để tìm tên chuẩn và IP của mail server đứng sau.

> [!TIP]
> Cách nhớ: bí danh giống **nickname** của một người - nhiều nickname có thể chỉ cùng một người. MX record (bản ghi mail) chính là cơ chế DNS thực hiện mail server aliasing, còn CNAME record ghi ánh xạ alias → canonical hostname.

#### Thử truy vấn MX record bằng nslookup (demo trên lớp)

```text
C:\Users\Lan Do>nslookup -type=MX gm.uit.edu.vn
Server:  UnKnown
Address:  2402:800:20ff:109c::1

Non-authoritative answer:
gm.uit.edu.vn   MX preference = 10, mail exchanger = aspmx.l.google.com
gm.uit.edu.vn   MX preference = 20, mail exchanger = alt1.aspmx.l.google.com
gm.uit.edu.vn   MX preference = 20, mail exchanger = alt2.aspmx.l.google.com
```

Đọc từng phần kết quả:

| Dòng | Giải thích |
|---|---|
| `nslookup -type=MX gm.uit.edu.vn` | Hỏi DNS: **máy chủ thư nào nhận email** cho tên miền `gm.uit.edu.vn`? `-type=MX` = chỉ lấy bản ghi MX (Mail eXchanger) |
| `Server: UnKnown` + `Address: 2402:800:20ff:109c::1` | Máy chủ DNS (resolver) mà máy đang hỏi - ở đây là một địa chỉ **IPv6**; `UnKnown` vì resolver không phân giải ngược được tên của IP này |
| `Non-authoritative answer` | Câu trả lời lấy từ **cache** của resolver (hoặc từ server trung gian), **không phải** trực tiếp từ máy chủ DNS có thẩm quyền của `gm.uit.edu.vn` |
| `MX preference = 10, mail exchanger = aspmx.l.google.com` | Bản ghi MX: máy chủ nhận thư là `aspmx.l.google.com` với **độ ưu tiên 10** - thấp nhất nên được **thử trước** (máy chủ chính) |
| `MX preference = 20, alt1/alt2...` | Hai máy chủ **dự phòng** (ưu tiên 20) - chỉ dùng khi máy chủ chính không liên lạc được |

> [!NOTE]
> Đây chính là **mail server aliasing** trong thực tế: địa chỉ email kiểu `mssv@gm.uit.edu.vn` trông "của UIT" nhưng bản ghi MX chỉ ra thư thực sự đổ về **máy chủ của Google** (`aspmx.l.google.com`) - tức UIT dùng Google Workspace làm hạ tầng email cho sinh viên. Quy tắc ưu tiên MX: **preference càng nhỏ càng được ưu tiên**, nhiều bản ghi cùng preference thì phân tán tải/dự phòng.

### Suy nghĩ về DNS: bài toán thiết kế

DNS phải giải một bài toán "không hề dễ":

- **Cơ sở dữ liệu phân tán khổng lồ**: ~ **hàng tỷ bản ghi**, mỗi bản ghi đơn giản.
- **Xử lý hàng nghìn tỷ truy vấn mỗi ngày**:
  - **Đọc nhiều hơn ghi** (truy vấn phân giải chiếm áp đảo, cập nhật bản ghi rất ít).
  - **Hiệu suất quan trọng**: hầu hết mọi giao dịch Internet đều tương tác với DNS - độ trễ tính bằng **mili giây**.
- **Về mặt tổ chức, phân cấp vật lý**: **hàng triệu tổ chức** khác nhau chịu trách nhiệm về thông tin của họ (mỗi tổ chức tự quản lý tên miền riêng - không thể tập trung hóa).

→ **"Vấn đề"** còn lại cần giải quyết: **độ tin cậy** và **bảo mật**.

> [!TIP]
> Ba đặc điểm trên giải thích vì sao DNS được thiết kế **phân tán + phân cấp** chứ không một máy chủ tập trung duy nhất: không server nào chứa nổi hàng tỷ bản ghi và gánh hàng nghìn tỷ truy vấn/ngày, đồng thời mỗi tổ chức muốn tự quản dữ liệu tên miền của mình. Chính vì vậy "đọc nhiều" cũng là lý do **caching** đóng vai trò cốt lõi của DNS.

### Tại sao không tập trung hóa DNS?

Nếu thiết kế DNS chỉ với **một máy chủ tập trung**, sẽ gặp 4 vấn đề:

| Vấn đề | Hệ quả |
|---|---|
| **Một điểm chịu lỗi** (single point of failure) | Server sập → **toàn bộ Internet tê liệt** (không phân giải được tên nào) |
| **Lưu lượng** (traffic volume) | Mọi truy vấn DNS của thế giới đổ về một nơi - quá tải đường truyền |
| **CSDL tập trung cách xa nơi yêu cầu** | Người dùng ở châu Á truy vấn server ở châu Mỹ → độ trễ lớn |
| **Bảo trì** (maintenance) | Một cơ sở dữ liệu chứa *tất cả* tên miền thế giới: cập nhật liên tục, không thể quản lý nổi |

→ **Kết luận: không biến đổi được theo quy mô** (doesn't scale). Quy mô thực tế:

- Chỉ riêng máy chủ DNS của **Comcast**: **600 tỷ** truy vấn DNS/ngày.
- Chỉ riêng máy chủ DNS của **Akamai**: **2.2 nghìn tỷ** truy vấn DNS/ngày.

> [!NOTE]
> Vậy nên DNS được làm theo hướng **phân tán + phân cấp**: chia dữ liệu ra nhiều máy chủ (root → TLD → authoritative) để không ai phải gánh toàn bộ, và chịu lỗi cục bộ không làm sập cả hệ thống.

### Cơ sở dữ liệu phân tán, phân cấp

DNS tổ chức các máy chủ thành **3 tầng phân cấp**:

```mermaid
flowchart TD
    ROOT["🌐 Máy chủ DNS gốc<br/>(Root)"]
    ROOT --> COM["Máy chủ DNS .com"]
    ROOT --> ORG["Máy chủ DNS .org"]
    ROOT --> EDU["Máy chủ DNS .edu"]
    COM --> YAHOO["Máy chủ DNS<br/>yahoo.com"]
    COM --> AMAZON["Máy chủ DNS<br/>amazon.com"]
    ORG --> PBS["Máy chủ DNS<br/>pbs.org"]
    EDU --> NYU["Máy chủ DNS<br/>nyu.edu"]
    EDU --> UMASS["Máy chủ DNS<br/>umass.edu"]
```

| Tầng | Tên gọi | Vai trò | Ví dụ |
|---|---|---|---|
| 1 | **Root** (gốc) | Trả lời truy vấn bằng cách chỉ về máy chủ **TLD** tương ứng | 13 cụm root server logic trên thế giới |
| 2 | **TLD** (Top Level Domain) | Chịu trách nhiệm một tên miền cấp cao, chỉ về máy chủ **authoritative** của từng tổ chức | `.com`, `.org`, `.edu`, `.vn` |
| 3 | **Authoritative** (có thẩm quyền) | Lưu bản ghi DNS **thật** của tổ chức - nơi ra câu trả lời cuối cùng | `amazon.com`, `umass.edu` |

**Ví dụ**: client muốn địa chỉ IP của `www.amazon.com`, lần đầu tiên sẽ truy vấn **lần lượt 3 tầng**:

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant R as 🌐 Root
    participant T as 🖥️ TLD .com
    participant A as 🖥️ Auth amazon.com
    C->>R: 1. Máy chủ DNS của .com là ai?
    R->>C: Máy chủ DNS .com
    C->>T: 2. Máy chủ DNS của amazon.com là ai?
    T->>C: Máy chủ DNS amazon.com
    C->>A: 3. IP của www.amazon.com?
    A->>C: Địa chỉ IP của www.amazon.com
```

1. Client truy vấn **máy chủ gốc (root)** để tìm máy chủ DNS `.com`.
2. Client truy vấn **máy chủ DNS `.com`** để tìm máy chủ DNS `amazon.com`.
3. Client truy vấn **máy chủ DNS `amazon.com`** để lấy địa chỉ IP của `www.amazon.com`.

> [!TIP]
> Cách đọc tên miền `www.amazon.com` trong phân cấp: đi từ **phải sang trái** - root → `.com` → `amazon.com` → `www`. Mỗi tầng chỉ cần trả lời "hỏi tiếp ai" chứ không cần biết câu trả lời cuối cùng - đó chính là tinh thần phân tán.

#### Máy chủ DNS gốc (root)

- Là điểm **liên hệ cuối cùng** của máy chủ tên miền khi **không thể phân giải tên** - chính thức, có thẩm quyền cao nhất trong phân cấp.
- Chức năng Internet **cực kỳ quan trọng**: **Internet không thể hoạt động mà không có nó!**
- **DNSSEC**: cung cấp **bảo mật** cho DNS (xác thực, tính toàn vẹn của tin nhắn).
- **ICANN** (Internet Corporation for Assigned Names and Numbers) là tổ chức **quản lý miền DNS gốc**.
- Trên toàn thế giới có **13 máy chủ gốc** (13 cụm logic), mỗi máy chủ được **sao chép nhiều lần** (~200 máy chủ ở Mỹ) - nhân bản để chịu tải và chống lỗi.

#### Máy chủ miền cấp cao nhất (TLD)

- **Chịu trách nhiệm** cho các tên miền cấp cao: `.com`, `.org`, `.net`, `.edu`, `.aero`, `.jobs`, `.museums` và **tất cả các miền quốc gia cấp cao nhất**, ví dụ: `.cn`, `.uk`, `.fr`, `.ca`, `.jp`.
- Mỗi TLD do một tổ chức quản lý riêng:
  - **Network Solutions**: đăng ký có thẩm quyền cho TLD `.com`, `.net`.
  - Tổ chức **Educause**: TLD `.edu`.

#### Máy chủ DNS có thẩm quyền (authoritative)

- Là (các) máy chủ DNS **riêng của tổ chức**: cung cấp **tên được cấp phép** và ánh xạ **địa chỉ IP** cho các **hệ thống đầu cuối được đặt tên** của tổ chức đó.
- Có thể được **quản lý bởi chính tổ chức** hoặc **nhà cung cấp dịch vụ** (ví dụ: công ty thuê dịch vụ DNS bên ngoài).

> [!NOTE]
> Khớp lại 3 tầng với ví dụ `www.amazon.com`: root chỉ biết "hỏi TLD `.com`", TLD `.com` (do Network Solutions quản lý) chỉ biết "hỏi authoritative của `amazon.com`", chỉ máy chủ authoritative mới trả lời được IP thật của `www`.

#### Máy chủ DNS cục bộ (local DNS)

- Khi host (hệ thống đầu cuối) thực hiện truy vấn DNS, truy vấn được gửi đến **máy chủ DNS cục bộ** của nó - đóng vai trò **trung gian/proxy**.
- Máy chủ DNS cục bộ trả lời bằng 1 trong 2 cách:
  - Từ **bộ nhớ đệm cục bộ** (local cache): các cặp dịch **tên - địa chỉ** gần đây (nhưng **có thể hết hạn**).
  - **Chuyển tiếp yêu cầu** vào hệ thống phân cấp DNS (root → TLD → authoritative) để phân giải.
- **Mỗi ISP có máy chủ DNS cục bộ** riêng. Cách tìm xem máy đang dùng DNS nào:

```bash
scutil --dns        # macOS
ipconfig /all       # Windows (Command Prompt)
```

> [!WARNING]
> Máy chủ DNS cục bộ **không hoàn toàn thuộc về hệ thống phân cấp** - nó nằm **ngoài** cây root/TLD/authoritative. Trong ví dụ `www.amazon.com` ở trên, "client" thực ra là **local DNS server** của ISP đi hỏi thay host; chính nó cache kết quả nên các lần hỏi sau không cần đi qua cả 3 tầng nữa.

> [!TIP]
> **Bộ nhớ đệm DNS (caching) và TTL**: mỗi bản ghi DNS có **TTL** (Time To Live, tính bằng giây). Hết TTL, bản ghi bị xóa khỏi cache và phải hỏi lại. Hệ quả thực tế: vừa đổi IP cho tên miền mà vài người vẫn vào IP cũ, vì cache của họ chưa hết hạn. Khi cần xóa cache DNS trên máy mình:
>
> - Windows: `ipconfig /flushdns`
> - macOS: `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
>
> Cache ở local DNS còn giúp **giảm tải cho root**: địa chỉ của các máy chủ TLD thường đã có sẵn trong cache, nên phần lớn truy vấn không phải hỏi tới root.

##### Máy chủ DNS mở (Open DNS / public resolver)

Thay vì dùng local DNS của ISP, host có thể trỏ thẳng tới **máy chủ DNS công cộng** - resolver mở cho **bất kỳ ai** truy vấn. Vai trò giống local DNS: nhận truy vấn, đi hỏi thay trong hệ phân cấp, cache kết quả.

| Dịch vụ | Địa chỉ | Ghi chú |
|---|---|---|
| Google Public DNS | `8.8.8.8`, `8.8.4.4` | Phổ biến nhất, dễ nhớ |
| Cloudflare | `1.1.1.1` | Quảng cáo nhanh + chú trọng riêng tư |
| OpenDNS (Cisco) | `208.67.222.222` | Có tùy chọn lọc nội dung (FamilyShield) |
| Quad9 | `9.9.9.9` | Chặn sẵn tên miền độc hại |

> [!TIP]
> Khi nào đổi sang public DNS: DNS của ISP chậm hoặc hay lỗi, muốn chính sách riêng tư/lọc nội dung khác, hoặc DNS ISP trả kết quả sai (hijack sang trang quảng cáo). Đổi DNS ở cài đặt mạng của máy hoặc trong router.
>
> Lưu ý: "open resolver" cũng chỉ kiểu máy chủ DNS **nhận truy vấn từ mọi địa chỉ IP** - nếu cấu hình sai trên server riêng, nó có thể bị lợi dụng làm bàn đạp trong tấn công **DNS amplification** (DDoS).

### Phân giải tên DNS: truy vấn tuần tự (iterated query)

**Ví dụ**: máy tại `engineering.nyu.edu` muốn có địa chỉ IP của `gaia.cs.umass.edu`.

```mermaid
sequenceDiagram
    participant H as 💻 Host<br/>engineering.nyu.edu
    participant L as 🖥️ Local DNS<br/>dns.nyu.edu
    participant R as 🌐 Root
    participant T as 🖥️ TLD .edu
    participant A as 🖥️ Auth<br/>dns.cs.umass.edu
    H->>L: 1. IP của gaia.cs.umass.edu?
    L->>R: 2. IP của gaia.cs.umass.edu?
    R->>L: 3. Hãy hỏi TLD .edu
    L->>T: 4. IP của gaia.cs.umass.edu?
    T->>L: 5. Hãy hỏi dns.cs.umass.edu
    L->>A: 6. IP của gaia.cs.umass.edu?
    A->>L: 7. Địa chỉ IP của gaia.cs.umass.edu
    L->>H: 8. Địa chỉ IP của gaia.cs.umass.edu
```

Trong **truy vấn tuần tự**:

- Máy chủ được hỏi sẽ **trả lời với tên của máy chủ quản lý vùng liên quan** (referral) thay vì tự đi hỏi tiếp.
- Kiểu trả lời: *"tôi không biết tên này, nhưng hãy hỏi thêm thông tin từ máy chủ này"*.
- Máy chủ DNS cục bộ (`dns.nyu.edu`) là bên **chủ động** lần lượt hỏi: root → TLD `.edu` → authoritative `dns.cs.umass.edu`, rồi trả kết quả cuối cho host.

### Phân giải tên DNS: truy vấn đệ quy (recursive query)

Cùng ví dụ: `engineering.nyu.edu` muốn IP của `gaia.cs.umass.edu`, nhưng lần này mỗi máy chủ **đi hỏi thay** máy chủ bên dưới:

```mermaid
sequenceDiagram
    participant H as 💻 Host<br/>engineering.nyu.edu
    participant L as 🖥️ Local DNS<br/>dns.nyu.edu
    participant R as 🌐 Root
    participant T as 🖥️ TLD .edu
    participant A as 🖥️ Auth<br/>dns.cs.umass.edu
    H->>L: 1. IP của gaia.cs.umass.edu?
    L->>R: 2. IP của gaia.cs.umass.edu?
    R->>T: 3. IP của gaia.cs.umass.edu?
    T->>A: 4. IP của gaia.cs.umass.edu?
    A->>T: 5. Địa chỉ IP
    T->>R: 6. Địa chỉ IP
    R->>L: 7. Địa chỉ IP
    L->>H: 8. Địa chỉ IP
```

Trong **truy vấn đệ quy**:

- **Đặt gánh nặng phân giải tên lên máy chủ được liên hệ**: mỗi server phải tự đi hỏi tiếp và trả về **kết quả cuối** chứ không chỉ referral.
- Đáp án **"chảy ngược"** lên chuỗi: authoritative → TLD → root → local DNS → host.
- Vấn đề: **tải nặng tập trung ở các cấp trên** của hệ thống phân cấp (root, TLD phải chờ và chuyển tiếp kết quả) - nên thực tế root/TLD thường **không phục vụ truy vấn đệ quy**, chỉ client → local DNS là đệ quy, còn đường local DNS → root → TLD → authoritative là **tuần tự**.

#### So sánh truy vấn tuần tự và đệ quy

| | Tuần tự (iterated) | Đệ quy (recursive) |
|---|---|---|
| Ai đi hỏi tiếp? | **Local DNS** tự lần lượt hỏi các tầng | Mỗi server **được hỏi sẽ hỏi tiếp** cho tới khi có đáp án |
| Server trả gì? | **Referral** - "không biết, hỏi máy chủ X" | **Kết quả cuối cùng** (đã tự phân giải xong) |
| Gánh nặng | Nằm ở local DNS | Dồn lên các server cấp trên (root, TLD) |
| Trả lời đi | Local DNS tổng hợp rồi trả host một lần | Đáp án chảy ngược từng bước về host |

> [!TIP]
> **Mẹo làm bài**: cả hai ví dụ đều có **8 thông điệp**; muốn phân biệt thì xem **ai gửi truy vấn tới TLD và authoritative**. Nếu là local DNS (mũi tên luôn đi ra từ local DNS) thì đó là tuần tự. Nếu là root/TLD thì đó là đệ quy. Thực tế thường **kết hợp**: host → local DNS đệ quy, local DNS → các tầng tuần tự.
>
> Muốn tận mắt thấy truy vấn tuần tự thì chạy `dig +trace gaia.cs.umass.edu` (macOS/Linux): lệnh này in ra từng bước hỏi root → TLD `.edu` → authoritative.

### Các thông điệp của giao thức DNS

Thông điệp **truy vấn (query)** và **trả lời (reply)** đều có **cùng một định dạng**:

```text
       2 bytes                2 bytes
┌─────────────────────┬─────────────────────┐
│   identification    │        flags        │
├─────────────────────┼─────────────────────┤
│   # questions       │    # answer RRs     │
├─────────────────────┼─────────────────────┤
│   # authority RRs   │  # additional RRs   │
├─────────────────────┴─────────────────────┤
│        questions (variable # of questions)│
├───────────────────────────────────────────┤
│         answers (variable # of RRs)       │
├───────────────────────────────────────────┤
│        authority (variable # of RRs)      │
├───────────────────────────────────────────┤
│      additional info (variable # of RRs)  │
└───────────────────────────────────────────┘
```

**Phần header** của thông điệp:

| Trường | Ý nghĩa |
|---|---|
| `identification` | Số **16 bit** xác định một truy vấn - câu trả lời cho truy vấn mang **cùng số này** (để client khớp reply với query đã gửi) |
| `flags` | Các cờ điều khiển (bảng dưới) |
| `# questions` | Số câu hỏi trong phần questions |
| `# answer RRs` | Số bản ghi tài nguyên (Resource Record) trong phần answers |
| `# authority RRs` | Số bản ghi trong phần authority |
| `# additional RRs` | Số bản ghi trong phần additional info |

**Các cờ (flags)**:

| Cờ | Ý nghĩa |
|---|---|
| Truy vấn hoặc trả lời | Thông điệp này là **query** hay **reply** |
| Mong muốn đệ quy | Client yêu cầu **truy vấn đệ quy** (recursion desired) |
| Đệ quy có sẵn | Server **hỗ trợ** truy vấn đệ quy (recursion available) |
| Trả lời có thẩm quyền | Câu trả lời đến từ máy chủ **authoritative** (không phải cache) |

> [!NOTE]
> Cờ "trả lời có thẩm quyền" giải thích dòng `Non-authoritative answer` trong ví dụ `nslookup` phía trên: khi cờ này **tắt**, câu trả lời đến từ cache của resolver chứ không phải máy chủ authoritative của tên miền. Cặp cờ "mong muốn đệ quy" ↔ "đệ quy có sẵn" chính là cách client xin và server báo khả năng phục vụ truy vấn đệ quy.

#### Quan sát cờ DNS thực tế bằng Wireshark

![Gói DNS response bắt bằng Wireshark với phần Flags được bung ra - thấy rõ các bit Recursion desired và Recursion available đều bật](../assets/dns-wireshark-flags.png)

*Gói `Standard query response 0x88ea` (bản ghi AAAA cho `ssl.gstatic...`) bắt trên máy thật - phần `Flags: 0x8180` được Wireshark giải mã thành từng bit.*

Phân tích trường `Flags: 0x8180` trong gói response - trường flags là **16 bit**, `0x8180` đổi ra nhị phân là `1000 0001 1000 0000`, chia theo từng trường:

```text
Flags: 0x8180  =  1000 0001 1000 0000  (16 bit)
┌───┬─────────┬────┬────┬────┬────┬───┬────┬────┬───────┐
│QR │ Opcode  │ AA │ TC │ RD │ RA │ Z │ AD │ CD │ RCODE │
│ 1 │  0000   │ 0  │ 0  │ 1  │ 1  │ 0 │ 0  │ 0  │ 0000  │
└───┴─────────┴────┴────┴────┴────┴───┴────┴────┴───────┘
```

| Trường | Bit (đủ 16 vị trí, bit 15 → bit 0) | Giá trị | Ý nghĩa trong gói |
|---|---|---|---|
| **QR** (Query/Response) | `1... .... .... ....` | `1` | Thông điệp là **response** |
| **Opcode** | `.000 0... .... ....` | `0000` | Truy vấn chuẩn (standard query) |
| **AA** (Authoritative) | `.... .0.. .... ....` | `0` | Server **không phải** authority của tên miền (trả từ cache) |
| **TC** (Truncated) | `.... ..0. .... ....` | `0` | Thông điệp không bị cắt |
| **RD** (Recursion desired) | `.... ...1 .... ....` | `1` | Client **yêu cầu đệ quy** |
| **RA** (Recursion available) | `.... .... 1... ....` | `1` | Server **hỗ trợ đệ quy** |
| **Z** (reserved) | `.... .... .0.. ....` | `0` | Bit dự trữ |
| **AD** (Answer authenticated) | `.... .... ..0. ....` | `0` | Phần answer/authority không được xác thực |
| **CD** (Checking disabled) | `.... .... ...0 ....` | `0` | Non-authenticated data: Unacceptable |
| **RCODE** (Reply code) | `.... .... .... 0000` | `0000` | No error |

> [!TIP]
> **Chỉ ra cờ đệ quy trong gói**: hai bit `Recursion desired` (.... ...1) và `Recursion available` (.... 1...) đều = `1` - nghĩa là client **xin** truy vấn đệ quy và local DNS **nhận** làm đệ quy thay. Đây đúng với mô hình đã học: host → local DNS là **đệ quy**, còn local DNS đi hỏi các tầng phân cấp là **tuần tự**. Các trường khác khớp định dạng thông điệp: `Transaction ID: 0x88ea` = trường `identification`, `Questions: 1`, `Answer RRs: 8`.

#### DNS dùng giao thức gì ở tầng vận chuyển?

![Các gói DNS trong Wireshark - phần chi tiết gói cho thấy DNS chạy trên User Datagram Protocol, cổng domain 53](../assets/dns-wireshark-udp.png)

*Danh sách gói lọc theo `dns`: các truy vấn `Standard query` (A, AAAA, HTTPS, PTR) và `query response`; phần chi tiết gói 5837 cho thấy tầng vận chuyển là **UDP**.*

Nhìn vào phần chi tiết gói tin:

```text
Internet Protocol Version 6, Src: 2402:800:20ff:109c::3, Dst: 2402:800:63af:fffc...
User Datagram Protocol, Src Port: domain (53), Dst Port: 52526
    Source Port: domain (53)
    Destination Port: 52526 (52526)
    Length: 220
    Checksum: 0x9f90 [correct]
Domain Name System (response)
```

→ **DNS chạy trên UDP cổng 53** - khớp bảng giao thức ở phần TCP/UDP.

Đọc kỹ hai dòng cổng - đây là gói **response** (server → client) nên chiều cổng "đảo" so với query:

| Trường | Giá trị | Ý nghĩa |
|---|---|---|
| `Src Port: domain (53)` | **53** | Cổng **nguồn** của gói = cổng mà máy chủ DNS **gửi trả lời từ đó** - chính là **cổng dịch vụ chuẩn** của DNS. `domain` chỉ là **tên dịch vụ** Wireshark ánh xạ cho port 53 (tra trong `/etc/services`), gói tin trên dây vẫn mang số `53` |
| `Dst Port: 52526` | **52526** | Cổng **đích** = cổng **tạm (ephemeral)** mà client chọn ngẫu nhiên khi gửi query - server trả lời đúng về cổng này |

Ghép hai chiều lại:

| Gói | Chiều | Src Port | Dst Port |
|---|---|---|---|
| **Query** | client → server | `52526` (cổng tạm client) | `domain (53)` (server) |
| **Response** | server → client | `domain (53)` (server) | `52526` (cổng tạm client) |

> [!NOTE]
> Quy tắc chung của TCP/UDP: **cổng 53 thuộc về máy chủ** (well-known port - máy khách phải biết trước để gửi đến), còn **cổng tạm (ephemeral port) thuộc về máy khách** - IANA khuyến nghị dải 49152 - 65535, tùy hệ điều hành (Linux mặc định 32768 - 60999) (hệ điều hành cấp ngẫu nhiên mỗi khi mở kết nối/truy vấn, xong thì đóng). Server trả lời ngược về **đúng cổng tạm đó** - kết hợp `Transaction ID` - nên client biết phân phối câu trả lời cho đúng tiến trình đã hỏi. `Length: 220` là độ dài phần UDP (8 byte header + 212 byte dữ liệu), `Checksum` là mã kiểm lỗi của UDP.

> [!NOTE]
> Thấy cả chuỗi giao tiếp DNS thật trong danh sách gói: client gửi `Standard query` (hỏi bản ghi **A**, **AAAA**, **HTTPS** cho `accounts.google.com`...) và server trả `query response` kèm **cùng Transaction ID** (`0x89f9`, `0x4d92`...) - đúng cơ chế `identification` khớp query-reply. Gói `PTR ... No such name` là truy vấn **phân giải ngược** (IP → tên) không có kết quả: `No such name` (mã lỗi NXDOMAIN) nghĩa là không tồn tại bản ghi PTR cho IP đó. Đây cũng là lý do `nslookup` ở trên hiện `Server: UnKnown`.

## Lập trình Socket

- **Mục tiêu**: tìm hiểu cách xây dựng các ứng dụng **máy khách/máy chủ** liên lạc với nhau bằng **sockets**.
- **Socket**: một **cánh cửa** nằm giữa **tiến trình ứng dụng** và **giao thức vận chuyển** giữa 2 đầu cuối.

```mermaid
flowchart LR
    subgraph hostA["🖥️ Host 1"]
        direction TB
        PA["application<br/>⚙️ process"] --> SA["🚪 socket"]
        SA --> TA["transport<br/>network<br/>link<br/>physical"]
    end
    subgraph hostB["🖥️ Host 2"]
        direction TB
        PB["application<br/>⚙️ process"] --> SB["🚪 socket"]
        SB --> TB2["transport<br/>network<br/>link<br/>physical"]
    end
    TA <-->|"🌐 Internet"| TB2
```

| Phần của stack | Điều khiển bởi |
|---|---|
| application + process (phía trên socket) | **Nhà phát triển ứng dụng** |
| transport, network, link, physical (phía dưới socket) | **Hệ điều hành (OS)** |

> [!NOTE]
> Nhắc lại buổi 3: lập trình viên chỉ điều khiển được phía **trên** socket - logic ứng dụng và **chọn giao thức vận chuyển** (TCP hay UDP); mọi thứ phía dưới socket do OS lo. Socket chính là API nối giữa phần "viết được" và phần "hệ thống lo hộ".

### Lập trình Socket với UDP

UDP: **không có "kết nối"** giữa máy khách và máy chủ:

- **Không bắt tay** trước khi gửi dữ liệu.
- Bên gửi **đính kèm rõ ràng địa chỉ IP đích và số cổng** vào **mỗi gói** (packet).
- Bên nhận **trích xuất địa chỉ IP của người gửi và số cổng** từ gói đã nhận.

> [!WARNING]
> **Phải có IP + CỔNG trong mỗi gói UDP.** Vì không có kết nối định sẵn đường đi, mỗi datagram phải "tự mang địa chỉ" - gói nào cũng ghi rõ gửi đến đâu (IP + cổng đích) và từ đâu ra (IP + cổng nguồn) để bên nhận biết trả lời ngược về ai. Khác TCP: kết nối một lần rồi dữ liệu cứ thế chảy, không cần gắn địa chỉ từng gói.

- **UDP: dữ liệu được truyền có thể bị mất hoặc nhận không theo thứ tự.**

**Quan điểm ứng dụng**: UDP cung cấp cơ chế truyền các nhóm bytes (**"datagrams"**) **không tin cậy** giữa các tiến trình của máy khách và máy chủ.

#### Tương tác socket máy khách/máy chủ: UDP

```mermaid
sequenceDiagram
    participant S as 🖥️ Máy chủ (IP máy chủ, port = x)
    participant C as 💻 Máy khách
    Note over S: Tạo socket, port = x:<br/>serverSocket = socket(AF_INET, SOCK_DGRAM)
    Note over C: Tạo socket:<br/>clientSocket = socket(AF_INET, SOCK_DGRAM)
    Note over C: Tạo datagram với IP máy chủ + port = x
    C->>S: Gửi datagram qua clientSocket
    Note over S: Đọc dữ liệu từ serverSocket
    S->>C: Ghi phản hồi đến (chỉ định IP + số cổng client)
    Note over C: Đọc dữ liệu từ clientSocket
    Note over C: Đóng clientSocket
```

| Bên | Các bước |
|---|---|
| **Máy chủ** | Tạo `serverSocket = socket(AF_INET, SOCK_DGRAM)` với `port = x` → **đọc** dữ liệu từ `serverSocket` → **ghi phản hồi** về client (**chỉ định địa chỉ IP và số cổng** của client - lấy được từ gói đã nhận) |
| **Máy khách** | Tạo `clientSocket = socket(AF_INET, SOCK_DGRAM)` → **tạo datagram** với IP máy chủ + `port = x` → **gửi** datagram qua `clientSocket` → **đọc** dữ liệu từ `clientSocket` → **đóng** `clientSocket` |

- `AF_INET`: họ địa chỉ **IPv4** (Address Family Internet).
- `SOCK_DGRAM`: kiểu socket **datagram** = **UDP** (đối lập `SOCK_STREAM` = TCP).

> [!TIP]
> Đọc kỹ chiều tương tác: server **không cần biết trước** client là ai - khi datagram đến, nó trích xuất **IP + cổng nguồn** từ gói rồi dùng ngay cặp đó để gửi phản hồi ngược lại. Đúng nguyên tắc "mỗi gói tự mang địa chỉ" ở trên. Còn client phải **biết sẵn** `port = x` của server để gắn vào datagram - cổng này cố định trước trong code.

### Lập trình Socket với TCP

**Máy khách phải liên lạc với máy chủ:**

- Tiến trình máy chủ phải được **chạy trước**.
- Máy chủ phải **tạo socket để "mời"** máy khách đến liên lạc (welcome socket).

**Máy khách tiếp xúc máy chủ bằng:**

- Tạo **socket TCP**, xác định **địa chỉ IP + số cổng** của tiến trình máy chủ.
- Khi máy khách tạo socket: máy khách TCP **thiết lập kết nối** đến máy chủ TCP.

**Khi được máy khách liên lạc, máy chủ TCP tạo socket mới** cho tiến trình máy chủ để trao đổi với máy khách đó:

- Cho phép máy chủ **nói chuyện với nhiều máy khách** (mỗi client một socket riêng).
- **Số cổng nguồn** được dùng để phân biệt các máy khách (xem tiếp chương 3).

**Quan điểm ứng dụng**: TCP cung cấp việc truyền các byte **đáng tin cậy và theo thứ tự** giữa máy khách và máy chủ.

> [!TIP]
> Điểm hay của TCP server: có **2 loại socket** - *welcome socket* (mở sẵn để "mời" client, ở cổng dịch vụ như 80, 25) và *socket kết nối* (tạo mới cho mỗi client khi liên lạc). Nhờ đó một server phục vụ nhiều client cùng lúc mà vẫn biết gói nào của client nào nhờ cặp (IP nguồn, cổng nguồn).

#### Tương tác socket máy khách/máy chủ: TCP

```mermaid
sequenceDiagram
    participant S as 🖥️ Máy chủ (chạy trên HostID)
    participant C as 💻 Máy khách
    Note over S: Tạo socket, port = x, cho các yêu cầu đến:<br/>serverSocket = socket()
    Note over C: Tạo socket, kết nối đến hostid, port = x:<br/>clientSocket = socket()
    C-->>S: TCP connection setup (bắt tay 3 bước)
    Note over S: Chờ yêu cầu kết nối:<br/>connectionSocket = serverSocket.accept()
    Note over C: Gửi yêu cầu sử dụng clientSocket
    C->>S: request
    Note over S: Đọc yêu cầu từ connectionSocket
    S->>C: Viết phản hồi đến connectionSocket
    Note over C: Đọc phản hồi từ clientSocket
    Note over C: Đóng clientSocket
    Note over S: Đóng connectionSocket<br/>↩️ quay lại accept() chờ client khác
```

| Bên | Các bước |
|---|---|
| **Máy chủ** | Tạo `serverSocket = socket()` ở `port = x` (welcome socket) → `connectionSocket = serverSocket.accept()` **chờ** client kết nối → đọc yêu cầu từ `connectionSocket` → viết phản hồi → đóng `connectionSocket` → **lặp lại** `accept()` cho client kế tiếp |
| **Máy khách** | Tạo `clientSocket = socket()` + **kết nối** đến `hostid, port = x` (TCP connection setup) → gửi yêu cầu qua `clientSocket` → đọc phản hồi → đóng `clientSocket` |

> [!NOTE]
> Điểm khác cốt lõi so với UDP: server TCP có **hai socket** - `serverSocket` chỉ để `accept()` (nghe client mới), còn `connectionSocket` do `accept()` trả về **riêng cho client này** để đọc/ghi dữ liệu. Vòng lặp `accept()` chính là cơ chế "nói chuyện với nhiều máy khách" đã nói ở slide trước. Bên client, chỉ cần **một** `clientSocket` cho cả kết nối lẫn trao đổi dữ liệu - không phải gắn IP/cổng vào từng gói như UDP.

### So sánh lập trình socket: TCP vs UDP

| Tiêu chí | Socket TCP | Socket UDP |
|---|---|---|
| Kiểu socket | `SOCK_STREAM` (dòng byte) | `SOCK_DGRAM` (datagram - giữ ranh giới từng gói) |
| Kết nối | **Có** - thiết lập kết nối (bắt tay) trước khi truyền | **Không** - gửi ngay, không bắt tay |
| Địa chỉ đích | Chỉ định **một lần** lúc `connect` | **Gắn IP + cổng đích vào từng gói** khi gửi |
| Socket phía server | **Hai loại**: `serverSocket` (welcome, `listen`/`accept`) + `connectionSocket` (riêng từng client) | **Một loại**: `serverSocket` duy nhất nhận/gửi mọi datagram |
| Server biết client | `accept()` trả về `connectionSocket` - socket riêng của client đó | **Trích IP + cổng nguồn** từ gói đã nhận, gắn vào gói phản hồi |
| Độ tin cậy | Tin cậy, **đúng thứ tự**, không mất/không trùng | **Không tin cậy** - gói có thể mất, sai thứ tự |
| Nhiều client | Vòng lặp `accept()` → mỗi client một `connectionSocket` | Cùng một socket nhận gói của mọi client, phân biệt bằng địa chỉ nguồn |
| Đóng socket | Đóng `connectionSocket` (server) + `clientSocket` (client) | Đóng `clientSocket`/`serverSocket` khi xong |
| Trình tự client | `socket()` → `connect()` → gửi/nhận → `close()` | `socket()` → tạo datagram (IP + port đích) → gửi/nhận → `close()` |

> [!TIP]
> Cách nhớ nhanh: **UDP = gửi thư thường** - mỗi lá thư (datagram) phải ghi đủ địa chỉ người nhận và người gửi, bưu điện không đảm bảo đến hay đúng thứ tự. **TCP = gọi điện thoại** - quay số (connect) một lần rồi hai đầu nói chuyện tự do, đầu kia nghe được trọn vẹn và đúng thứ tự những gì mình nói.

> [!WARNING]
> **Lỗi hay gặp khi viết code socket TCP**: TCP là **dòng byte**, không giữ ranh giới thông điệp. Gọi `send()` 2 lần, bên kia có thể nhận gộp trong 1 lần `recv()`; ngược lại, một thông điệp lớn có thể bị chia ra nhiều lần `recv()`. Ứng dụng phải tự quy ước ranh giới, ví dụ kết thúc bằng ký tự xuống dòng (như HTTP, SMTP dùng `\r\n`) hoặc gửi kèm độ dài ở đầu. UDP thì ngược lại: mỗi `recvfrom()` trả về đúng **một** datagram.

## Phân biệt TCP và UDP

Hai giao thức tầng vận chuyển (transport layer) mà ứng dụng chọn khi lập trình socket:

| Tiêu chí | TCP | UDP |
|---|---|---|
| Kết nối | **Hướng kết nối** (connection-oriented): phải bắt tay 3 bước trước khi truyền | **Không kết nối** (connectionless): gửi ngay, không thiết lập |
| Độ tin cậy | **Tin cậy**: đảm bảo dữ liệu đến đủ, **đúng thứ tự**, không trùng lặp (có ACK, gửi lại gói mất) | **Không tin cậy**: gói có thể mất, đến sai thứ tự, trùng lặp |
| Kiểm soát | Có **kiểm soát luồng** (flow control) và **kiểm soát tắc nghẽn** (congestion control) | Không có - gửi nhanh bao nhiêu tùy ý |
| Đơn vị dữ liệu | **Dòng byte** (byte stream) - không giữ ranh giới thông điệp | **Datagram** - giữ nguyên ranh giới từng gói |
| Chi phí | Header lớn hơn (tối thiểu 20 byte), overhead thiết lập/duy trì kết nối | Header nhỏ (8 byte), nhẹ, nhanh |
| Dùng khi | Dữ liệu **không được phép mất**: web, email, file | Cần **nhanh/nhẹ**, chấp nhận mất mát: truy vấn nhỏ, streaming, VoIP, game |

### Các giao thức tầng ứng dụng phổ biến

| Giao thức | Chức năng | Cổng | Tầng vận chuyển |
|---|---|---|---|
| HTTP | Web | 80 | TCP |
| DNS | Phân giải tên miền | 53 | UDP/TCP |
| FTP | Truyền file | 20, 21 | TCP |
| SMTP | Email - gửi/đẩy thư | 25 | TCP |
| IMAP | Email - truy cập thư | 143 | TCP |
| POP3 | Email - truy cập thư | 110 | TCP |
| DHCP | Cấp phát động địa chỉ IP | 67 (server), 68 (client) | UDP |

> [!NOTE]
> Email (SMTP), Web (HTTP), FTP, POP3, IMAP đều chạy trên **TCP** vì nội dung truyền **không được mất hay sai thứ tự**. DNS và DHCP dùng **UDP** vì truy vấn gọn (1 request - 1 response), thêm TCP handshake sẽ làm chậm mà không cần thiết - nếu gói mất, client cứ hỏi lại. DNS dùng thêm TCP khi phản hồi lớn hoặc zone transfer.

> [!NOTE]
> DHCP (cấp phát địa chỉ IP động cho máy trong mạng) sẽ học kỹ ở **chương 4 - Tầng mạng** (Network layer).

## Chương 2: Bảng chú giải - Glossary

| Tiếng Anh | Tiếng Việt | Chú giải |
|---|---|---|
| Application Layer | Tầng Ứng dụng | Tầng trên cùng của mô hình - nơi các ứng dụng mạng (Web, email, DNS) chạy, chỉ có ở hệ thống đầu cuối |
| Client | Máy khách | Bên chủ động khởi tạo liên lạc, yêu cầu dịch vụ từ máy chủ |
| Server | Máy chủ | Bên luôn hoạt động, IP cố định, chờ và phục vụ yêu cầu từ máy khách |
| P2P (Peer-to-peer) | Mạng ngang hàng | Kiến trúc không có server cố định - các đầu cuối giao tiếp trực tiếp, vừa là client vừa là server |
| Process | Tiến trình | Chương trình đang chạy trên hệ thống đầu cuối - là bên gửi/nhận thông điệp qua socket |
| Socket | | "Cánh cửa" giữa tiến trình ứng dụng và giao thức vận chuyển - API để ứng dụng dùng mạng |
| Protocol | Giao thức | Quy ước về định dạng và trình tự trao đổi thông điệp giữa các bên |
| Message | Thông điệp | Đơn vị dữ liệu các tiến trình trao đổi qua tầng ứng dụng |
| Request | Yêu cầu | Thông điệp client gửi lên server để xin dịch vụ/tài nguyên |
| Round-Trip-Time (RTT) | | Thời gian cho một gói nhỏ di chuyển từ máy khách đến máy chủ và ngược lại |
| Response | Phản hồi | Thông điệp server trả về cho client sau khi xử lý request |
| Header | Phần mào đầu | Phần đầu thông điệp chứa thông tin điều khiển (tên trường + giá trị), đứng trước phần dữ liệu |
| IP Address | Địa chỉ IP | Định danh 32 bit của host trên mạng - dùng để định địa chỉ gói tin |
| Port | Cổng | Số hiệu xác định **tiến trình** trên một host - kết hợp IP + cổng mới chỉ đúng được socket đích |
| Transport Layer | Tầng Vận chuyển | Tầng ngay dưới tầng ứng dụng - chuyển dữ liệu giữa các **tiến trình** trên 2 đầu cuối, gồm TCP và UDP |
| UDP | | Giao thức vận chuyển **không kết nối**, không tin cậy, nhẹ - truyền theo datagram |
| TCP | | Giao thức vận chuyển **hướng kết nối**, tin cậy, đúng thứ tự - truyền theo dòng byte |
| Connection-oriented | Kết nối có hướng | Phải **thiết lập kết nối** (bắt tay) trước khi truyền dữ liệu - đặc trưng của TCP |
| Reliable | Tin cậy | Dữ liệu đến **đầy đủ, đúng thứ tự, không trùng lặp** - có xác nhận và gửi lại gói mất |
| Unreliable | Không tin cậy | Không đảm bảo dữ liệu đến - có thể **mất, sai thứ tự, trùng lặp** |
| Datagram | | Đơn vị dữ liệu của UDP - một gói độc lập, **giữ ranh giới từng gói**, tự mang địa chỉ đích/nguồn |

## Lab

> [!NOTE]
> Phần lab buổi 4 - nội dung sẽ được bổ sung khi có tài liệu bài lab.

---

> [!NOTE]
> Ghi chú buổi 4 đã gồm: E-mail (SMTP, định dạng thư, POP/IMAP/HTTP), DNS (phân cấp, truy vấn tuần tự/đệ quy, định dạng thông điệp, phân tích bằng Wireshark) và lập trình socket TCP/UDP. Phần bài lab sẽ được bổ sung khi có tài liệu.
