---
title: "Buổi 6 - Ngôn ngữ SQL (tiếp theo)"
description: "Ghi chú buổi 6 môn Cơ sở dữ liệu: ngôn ngữ truy vấn SQL (tiếp theo)."
date: 2026-12-17
---

# Buổi 6 - Ngôn ngữ SQL (tiếp theo)

- **Ngày**: 17/12/2026
- **Môn**: Cơ sở dữ liệu (IT004.G13.CN2.TTNT)
- **Giảng viên**: Ths. Trần Anh Dũng
- **Nội dung**: Ngôn ngữ SQL (tiếp theo)

## Ngôn ngữ thao tác dữ liệu - DML: lệnh DELETE

`INSERT` và `UPDATE` đã học ở [buổi 4](./04-03-12-buoi-4-sql); phần DML còn lại là `DELETE`:

```sql
DELETE FROM <tên_bảng> [WHERE <điều_kiện>];
```

```sql
-- Xóa toàn bộ nhân viên
DELETE FROM NHANVIEN;

-- Xóa sản phẩm Trung Quốc giá dưới 10000
DELETE FROM SANPHAM
WHERE Gia < 10000 AND Nuocsx = 'TrungQuoc';
```

> [!CAUTION]
> `DELETE` ==không có `WHERE` sẽ xóa TẤT CẢ các hàng== - cùng nguyên tắc với `UPDATE` ở buổi 4. Nên chạy thử `SELECT` với cùng điều kiện trước.

## Ngôn ngữ truy vấn dữ liệu SQL

Dữ liệu thực tế nằm rải rác trên nhiều bảng - muốn trả lời câu hỏi phải ==nối (join)== các bảng lại theo khóa chung. Buổi này học ==phép nối trong (INNER JOIN)==.

### Thứ tự xử lý logic của câu SELECT

Thứ tự ==viết== trong câu lệnh khác thứ tự ==xử lý== của HQTCSDL:

```
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY -> (kết quả)
```

- `FROM` + `JOIN`: lấy và nối các bảng trước (kể cả điều kiện `ON`).
- `WHERE`: lọc ==từng dòng== của kết quả nối.
- `GROUP BY`: chia các dòng thành nhóm.
- `HAVING`: lọc ==các nhóm== sau khi gom.
- `SELECT`: mới chiếu cột / tính hàm tổng hợp - nên không dùng được alias cột ở `WHERE`/`GROUP BY`/`HAVING` (alias chỉ tồn tại sau `SELECT`).
- `ORDER BY`: sắp xếp cuối cùng trên kết quả.

> [!TIP]
> Đây là lý do `WHERE` không gọi được hàm tổng hợp (`WHERE COUNT(*) > 5` là sai - đếm chưa xảy ra) và `HAVING` mới lọc được `COUNT`, `SUM`... Nhớ thứ tự này khi đọc/viết truy vấn phức tạp.

### INNER JOIN - phép nối trong

- ==INNER JOIN== kết hợp dòng của 2 bảng theo điều kiện nối; chỉ giữ lại ==các dòng có khóa khớp nhau ở cả hai bảng==.
- Tương ứng đại số quan hệ: ==phép nối trong $\bowtie$== (kết tự nhiên khi điều kiện nối là các khóa chung trùng tên nhau).
- Dòng nào ==không tìm được bạn ghép sẽ bị loại khỏi kết quả== - kể cả khi bảng kia có dữ liệu.

Cú pháp:

```sql
SELECT danh_sách_cột
FROM Bảng1
[INNER] JOIN Bảng2 ON điều_kiện_nối
[INNER] JOIN Bảng3 ON điều_kiện_nối
[WHERE điều_kiện];
```

> [!NOTE]
> - Chữ `INNER` có thể **bỏ** - `JOIN` trần mặc định là inner join.
> - Cách viết cũ tách điều kiện nối xuống `WHERE`: `FROM Bảng1, Bảng2 WHERE Bảng1.k = Bảng2.k` - cũng ra inner join.
> - Với `INNER JOIN`, điều kiện trong `ON` và `WHERE` cho kết quả **tương đương** - khác `OUTER JOIN` (học sau) thì `ON` quyết định dòng nào được giữ lại.

### Ví dụ: Nhân viên - phòng ban

Dữ liệu mẫu của lược đồ đề án ở buổi 5:

**PHONGBAN**

| MaPH | TenPH | TRPH |
|---|---|---|
| NC | Nghiên cứu | NV01 |
| DH | Phát triển | NV02 |

**NHANVIEN**

| MaNV | HoTen | MaPH |
|---|---|---|
| NV01 | Nguyễn Văn An | NC |
| NV02 | Trần Thị Bình | NC |
| NV03 | Lê Văn Cường | DH |
| NV04 | Phạm Thị Dung | XX |

```sql
SELECT NhanVien.HoTen, PHONGBAN.TenPH
FROM NhanVien
INNER JOIN PHONGBAN ON NhanVien.MaPH = PHONGBAN.MaPH;
```

Kết quả:

| HoTen | TenPH |
|---|---|
| Nguyễn Văn An | Nghiên cứu |
| Trần Thị Bình | Nghiên cứu |
| Lê Văn Cường | Phát triển |

==NV04 bị loại== vì `MaPH = 'XX'` không tồn tại trong `PHONGBAN` - dù bản thân nhân viên đó có trong bảng `NHANVIEN`.

> [!TIP]
> Khi nối nhiều bảng, ==cột nào trùng tên ở hai bảng phải ghi rõ tên bảng đứng trước== (`NhanVien.MaPH = PHONGBAN.MaPH`). Viết `MaPH = MaPH` là lỗi nhập nhằng - SQL Server báo lỗi ambiguous column.

### Nối nhiều hơn 2 bảng

Các `JOIN` được thực hiện **tuần tự từ trái sang phải**: kết quả của `JOIN` trước trở thành bảng bên trái cho `JOIN` sau.

```sql
-- Nhân viên, số giờ tham gia, tên đề án
SELECT NhanVien.HoTen, DEAN.TenDA, PHANCONG.ThoiGian
FROM NhanVien
INNER JOIN PHANCONG ON NhanVien.MaNV = PHANCONG.MaNV
INNER JOIN DEAN     ON PHANCONG.MaDA = DEAN.MaDA;
```

> [!NOTE]
> Dòng nhân viên chỉ xuất hiện nếu ==đi qua đủ cả hai điều kiện nối==: có bản ghi phân công (`PHANCONG`) **và** đề án đó tồn tại trong `DEAN`. Một nhân viên chưa được phân công đề án nào sẽ không có trong kết quả.

### Điều kiện nối không nhất thiết là khóa

`ON` nhận mọi điều kiện so sánh - kể cả nối bảng theo quan hệ không phải khóa ngoại. Ví dụ: mỗi phòng ban có trưởng phòng (`TRPH` là `MaNV`), muốn lấy **tên** trưởng phòng:

```sql
SELECT PHONGBAN.TenPH, TRPH.HoTen AS TenTruongPhong
FROM PHONGBAN
INNER JOIN NHANVIEN AS TRPH ON PHONGBAN.TRPH = TRPH.MaNV;
```

> [!TIP]
> - `NHANVIEN AS TRPH` là ==bí danh bảng (table alias)== - bắt buộc khi nối một bảng với chính nó (self join) vì tên thật chỉ xuất hiện một lần trong `FROM`. Có thể viết tắt `NHANVIEN TRPH`.
> - Cột hiển thị cũng nên đặt bí danh bằng `AS`: `HoTen AS TenTruongPhong` để đầu ra dễ đọc.

### `USING` và `NATURAL JOIN`

Khi cột nối **trùng tên và trùng kiểu** ở cả hai bảng, có 2 cách viết ngắn hơn:

```sql
-- USING: chỉ liệt kê cột khóa chung
SELECT *
FROM NhanVien JOIN PhanCong USING (MaNV);

-- NATURAL JOIN: tự nối theo TẤT CẢ cột trùng tên
SELECT *
FROM NhanVien NATURAL JOIN PhanCong;
```

> [!CAUTION]
> `NATURAL JOIN` ==nguy hiểm==: nó tự lấy mọi cột cùng tên làm điều kiện nối - thêm một cột trùng tên ngoài ý muốn (vd cả hai bảng đều có `MaPH`) là kết quả sai ngay, rất khó phát hiện. Bài tập và thực tế nên viết `ON` tường minh.

> [!CAUTION]
> ==INNER JOIN làm mất dòng không khớp==: nhân viên chưa phân công phòng, phiếu đặt báo của khách không tồn tại... đều biến mất khỏi kết quả. Nếu đề yêu cầu "tất cả X, kể cả chưa có Y" thì cần ==LEFT JOIN / OUTER JOIN== - sẽ học ở phần sau.

## Phép kết theo slide

Trên slide, phép kết được giới thiệu theo hướng ==tích Descartes + điều kiện chọn==: `FROM` liệt kê nhiều bảng tạo ==tích Descartes== (mọi tổ hợp dòng của các bảng), rồi `WHERE` chọn ra các cặp có khóa khớp. Viết `INNER JOIN ... ON` chỉ là cách viết gọn tương đương.

```sql
SELECT column_name(s)
FROM table1 INNER JOIN table2
ON table1.column_name = table2.column_name;
```

### Self join - nối bảng với chính nó

Khi cần nối một bảng với chính nó (vd nhân viên với người quản lý trực tiếp của họ), bắt buộc đặt ==bí danh cho cả hai lần xuất hiện==:

```sql
-- A: vai trò nhân viên, B: vai trò người quản lý
SELECT A.HoTen, B.HoTen
FROM NhanVien AS A, NhanVien AS B
WHERE A.Ma_NQL = B.MaNV;
```

*Đọc: lấy mọi cặp (nhân viên A, người B); điều kiện `A.Ma_NQL = B.MaNV` giữ lại đúng cặp mà B chính là quản lý trực tiếp của A - nên `B.HoTen` là họ tên người quản lý.*

> [!NOTE]
> Đây là self join qua `Ma_NQL` (khóa ngoại trỏ về chính bảng), khác ví dụ `TRPH` ở trên: `TRPH` nối `PHONGBAN` với `NHANVIEN` (2 bảng khác nhau), còn đây `NHANVIEN` nối với chính `NHANVIEN`.

### Bài tập phép kết

**Câu 1:** Cho biết mã số, họ tên, ngày tháng năm sinh của những nhân viên đã tham gia đề án? *(phép chiếu + phép kết)*

Cách 1 - tích Descartes + điều kiện chọn:

```sql
SELECT MaNV, HoTen, NTNS
FROM NhanVien, PhanCong
WHERE NhanVien.MaNV = PhanCong.MaNV;
```

Cách 2 - viết lại bằng `INNER JOIN`:

```sql
SELECT NhanVien.MaNV, HoTen, NTNS
FROM NhanVien
INNER JOIN PhanCong ON NhanVien.MaNV = PhanCong.MaNV;
```

> [!TIP]
> Hai cách viết ==cho kết quả y hệt nhau== - đề thi chấp nhận cả hai. `INNER JOIN ... ON` dễ đọc và ít lỗi quên điều kiện nối hơn; cách phẩy + `WHERE` là di sản SQL-92.

**Câu 2:** Cho biết họ tên nhân viên tham gia đề án `'TH01'`? *(phép kết + phép chọn)*

```sql
SELECT HoTen
FROM NhanVien
INNER JOIN PhanCong ON NhanVien.MaNV = PhanCong.MaNV
WHERE MaDA = 'TH01';
```

*Đọc: nối nhân viên với phân công theo `MaNV`, rồi lọc chỉ giữ phiếu phân công vào đề án `TH01`.*

> [!NOTE]
> Điều kiện đề án (`MaDA = 'TH01'`) đặt ở `WHERE` vì nó là ==phép chọn== lọc dòng sau khi nối - không phải điều kiện nối. Điều kiện nối chỉ là `MaNV = MaNV`.

## Dữ liệu mẫu: lược đồ quản lý đề án

Slide có kèm dữ liệu mẫu cho 4 bảng - dùng để chạy thử các câu truy vấn bên dưới:

<details>
<summary>NHANVIEN (8 dòng)</summary>

| MaNV | HoTen | NTNS | Phai | Ma_NQL | MaPH | Luong |
|---|---|---|---|---|---|---|
| 001 | Vuong Ngoc Quyen | 22/10/1957 | Nu | | QL | 3.000.000 |
| 002 | Nguyen Thanh Tung | 09/01/1955 | Nam | 001 | NC | 2.500.000 |
| 003 | Le Thi Nhan | 18/12/1960 | Nu | 001 | DH | 2.500.000 |
| 004 | Dinh Van Tien | 09/01/1968 | Nam | 002 | NC | 2.200.000 |
| 005 | Bui Thuy Vu | 19/07/1972 | Nam | 003 | DH | 2.200.000 |
| 006 | Nguyen Manh Hung | 15/09/1973 | Nam | 002 | NC | 2.000.000 |
| 007 | Tran Thanh Tam | 31/07/1975 | Nu | 002 | NC | 2.200.000 |
| 008 | Tran Hong Minh | 04/07/1976 | Nu | 004 | NC | 1.800.000 |

</details>

<details>
<summary>PHONGBAN (3 dòng)</summary>

| MaPH | TenPH | TRPH |
|---|---|---|
| QL | Quan Ly | 001 |
| DH | Dieu Hanh | 003 |
| NC | Nghien Cuu | 002 |

</details>

<details>
<summary>DEAN (4 dòng)</summary>

| MaDA | TenDA | Phong | NamThucHien |
|---|---|---|---|
| TH001 | Tin hoc hoa 1 | NC | 2002 |
| TH002 | Tin hoc hoa 2 | NC | 2003 |
| DT001 | Dao tao 1 | DH | 2004 |
| DT002 | Dao tao 2 | DH | 2004 |

</details>

<details>
<summary>PHANCONG (13 dòng)</summary>

| MaNV | MaDA | ThoiGian |
|---|---|---|
| 001 | TH001 | 30,0 |
| 001 | TH002 | 12,5 |
| 002 | TH001 | 10,0 |
| 002 | TH002 | 10,0 |
| 002 | DT001 | 10,0 |
| 002 | DT002 | 10,0 |
| 003 | TH001 | 37,5 |
| 004 | DT001 | 22,5 |
| 004 | DT002 | 10,0 |
| 006 | DT001 | 30,5 |
| 007 | TH001 | 20,0 |
| 007 | TH002 | 10,0 |
| 008 | DT002 | 12,5 |

</details>

## Phép kết ngoài - OUTER JOIN

Khác `INNER JOIN` (bỏ dòng không khớp), phép kết ngoài ==giữ lại== cả dòng không tìm được bạn ghép - phía không khớp sẽ ==được đệm `NULL`==.

```sql
SELECT NhanVien.MaNV, HoTen, MaDA
FROM NhanVien
LEFT JOIN PhanCong ON NhanVien.MaNV = PhanCong.MaNV;
```

- **Kết trái** (`LEFT JOIN`): trả về ==tất cả bản ghi bảng trái== + bản ghi khớp được từ bảng phải; không khớp thì phía phải là `NULL`.
- **Kết phải** (`RIGHT JOIN`): ngược lại - giữ hết bảng phải, đệm `NULL` phía trái.
- **Kết ngoài cả hai phía** (`FULL OUTER JOIN` / `FULL JOIN`): giữ hết cả hai bảng, đệm `NULL` cả hai phía với dòng không khớp.

**Ví dụ kết phải** - tên phòng ban và họ tên nhân viên trực thuộc phòng đó (nếu có):

```sql
SELECT TenPH, HoTen
FROM NhanVien
RIGHT JOIN PhongBan ON NhanVien.MaPH = PhongBan.MaPH;
```

> [!NOTE]
> `RIGHT JOIN` ít dùng trong thực tế vì dễ nhầm hướng - thường viết lại thành `LEFT JOIN` với thứ tự hai bảng đảo nhau cho đồng nhất.

> [!TIP]
> Mẹo đọc kết quả: `A LEFT JOIN B` nghĩa là "==lấy hết A==, có B thì ghép, không có B thì `NULL`". Nhân viên `005` (không có dòng nào trong `PHANCONG`... thực tế 005 không phân công) sẽ vẫn xuất hiện với `MaDA = NULL`.

## Phép hợp và phép giao

Hai phép toán tập hợp, tương ứng `UNION` và `INTERSECT`:

- **Phép hợp** (`UNION`): hợp hai tập hợp - lấy dòng thuộc ==một trong hai== truy vấn; `UNION` tự ==loại trùng== (muốn giữ trùng dùng `UNION ALL`).
- **Phép giao** (`INTERSECT`): lấy dòng thuộc ==cả hai== truy vấn.

Điều kiện để `UNION`/`INTERSECT` được: hai `SELECT` phải ==cùng số cột, cùng kiểu tương ứng== - tên cột lấy theo truy vấn đầu.

```sql
-- Họ tên nhân viên thuộc phòng 'NC' HOẶC 'DH'
(SELECT HoTen FROM NhanVien WHERE MaPH = 'NC')
UNION
(SELECT HoTen FROM NhanVien WHERE MaPH = 'DH');

-- Họ tên nhân viên thuộc CẢ HAI phòng 'NC' và 'DH'
(SELECT HoTen FROM NhanVien WHERE MaPH = 'NC')
INTERSECT
(SELECT HoTen FROM NhanVien WHERE MaPH = 'DH');
```

> [!CAUTION]
> `INTERSECT` trên ==cùng một bảng== với điều kiện loại trừ nhau (`MaPH = 'NC'` và `MaPH = 'DH'`) luôn ra ==tập rỗng== - một nhân viên chỉ thuộc một phòng. Muốn "cả hai điều kiện" phải xét trên hai bảng/quan hệ khác nhau, vd `MaNV` tham gia cả hai đề án.

### Phép giao - các cách viết

**Câu:** Mã nhân viên tham gia cả hai đề án `'TH001'` và `'TH002'`:

Cách 1 - `INTERSECT` trực tiếp:

```sql
(SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH001')
INTERSECT
(SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH002');
```

Cách 2 - dùng `IN` với truy vấn con chứa `INTERSECT`:

```sql
SELECT HoTen FROM NhanVien
WHERE MaNV IN (
    (SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH001')
    INTERSECT
    (SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH002')
);
```

Cách 3 - kết quả phép giao là bảng tạm `Temp`, nối như bảng thường:

```sql
SELECT HoTen
FROM NhanVien,
     ((SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH001')
      INTERSECT
      (SELECT MaNV FROM PHANCONG WHERE MaDA = 'TH002')) AS Temp
WHERE NhanVien.MaNV = Temp.MaNV;
```

> [!TIP]
> ==Nên dùng `INTERSECT` cho các case "có cả A và B"== (mua cả 2 sản phẩm, tham gia cả 2 đề án, cung ứng cả 2 mặt hàng...) - mỗi điều kiện một `SELECT` rồi `INTERSECT`. Viết `WHERE MASP = 'BB01' AND MASP = 'BB02'` là sai vì một dòng chỉ có một `MASP`.
>
> Ví dụ trên lược đồ bán hàng (buổi 4): tìm số hóa đơn mua cùng lúc 2 sản phẩm `BB01` và `BB02`, mỗi sản phẩm số lượng từ 10 đến 20:
>
> ```sql
> SELECT SOHD
> FROM   CTHD
> WHERE  MASP = 'BB01' AND SL BETWEEN 10 AND 20
> INTERSECT
> SELECT SOHD
> FROM   CTHD
> WHERE  MASP = 'BB02' AND SL BETWEEN 10 AND 20;
> ```
>
> *Đọc: tập 1 = hóa đơn có `BB01` với `SL` 10-20, tập 2 = hóa đơn có `BB02` với `SL` 10-20; `INTERSECT` giữ lại hóa đơn xuất hiện ở ==cả hai== tập.*

## Phép trừ

- **Phép trừ** (`EXCEPT`): lấy dòng thuộc tập thứ nhất mà ==không thuộc== tập thứ hai (SQL Server dùng `EXCEPT`; chuẩn SQL và Oracle dùng `MINUS`).
- Tương đương có thể viết bằng `NOT IN` hoặc `NOT EXISTS`.

**Câu 1:** Mã số của những nhân viên không tham gia đề án nào?

```sql
-- EXCEPT: tập A = mọi nhân viên, trừ tập B = nhân viên có phân công
(SELECT MaNV FROM NhanVien)
EXCEPT
(SELECT MaNV FROM PhanCong);
```

```sql
-- NOT IN: MaNV không nằm trong tập nhân viên đã phân công
SELECT MaNV, HoTen, NTNS FROM NhanVien
WHERE MaNV NOT IN (SELECT MaNV FROM PhanCong);

-- NOT EXISTS: không tồn tại dòng PHANCONG khớp MaNV
SELECT MaNV, HoTen, NTNS FROM NhanVien
WHERE NOT EXISTS (
    SELECT * FROM PhanCong
    WHERE PhanCong.MaNV = NhanVien.MaNV
);
```

**Câu 2:** Tên phòng ban không chủ trì các đề án triển khai năm 2005?

```sql
(SELECT MaPH FROM PhongBan)
EXCEPT
(SELECT Phong AS MaPH FROM DEAN WHERE NamThucHien = 2005);
```

```sql
SELECT TenPH FROM PhongBan
WHERE MaPH NOT IN (
    SELECT DISTINCT Phong FROM DEAN WHERE NamThucHien = 2005
);
```

> [!NOTE]
> Mẹo làm bài: "X **không** làm Y" = tìm tập B "X làm Y" rồi lấy phần bù - hoặc viết `NOT IN` / `NOT EXISTS` với truy vấn con tìm B. Lưu ý `Phong` trong `DEAN` là mã phòng chủ trì đề án (FK → `PHONGBAN`).

> [!CAUTION]
> `NOT IN` ==sẽ loại luôn cả kết quả== nếu tập con chứa `NULL` (vì `x NOT IN (..., NULL)` luôn không xác định). Khi cột so sánh có thể chứa `NULL` nên dùng `NOT EXISTS` an toàn hơn.

## Hàm tổng hợp trên toàn bộ quan hệ

5 hàm `COUNT`, `SUM`, `MAX`, `MIN`, `AVG` áp trên ==một nhóm lớn duy nhất== (toàn bộ quan hệ) khi ==không có `GROUP BY`==:

```sql
-- Số nhân viên công ty
SELECT COUNT(MaNV) AS SoNV FROM NhanVien;

-- Số người quản lý trực tiếp nhân viên khác
-- (COUNT DISTINCT bỏ qua NULL nên Ma_NQL rỗng của NV 001 không đếm)
SELECT COUNT(DISTINCT Ma_NQL) FROM NhanVien;

-- Lương lớn nhất, trung bình, tổng lương công ty
SELECT MAX(Luong), AVG(Luong), SUM(Luong) FROM NhanVien;

-- Nhân viên có lương lớn nhất
SELECT HoTen FROM NhanVien
WHERE Luong = (SELECT MAX(Luong) FROM NhanVien);

-- Nhân viên có lương trên mức lương trung bình công ty
SELECT HoTen FROM NhanVien
WHERE Luong > (SELECT AVG(Luong) FROM NhanVien);
```

> [!NOTE]
> Câu "nhân viên có lương X nhất/trên trung bình" không so sánh trực tiếp với hàm được - phải viết ==truy vấn con== trả về giá trị hàm rồi so sánh cột với kết quả đó.

## Phép gom nhóm - GROUP BY

- `GROUP BY` ==chia các dòng thành các nhóm nhỏ== dựa trên ==tập thuộc tính chia nhóm==.
- Hàm tổng hợp (`COUNT`, `SUM`, `MIN`, `MAX`, `AVG`) thực hiện ==trên từng nhóm==.
- ==Quy tắc: cột nào trong `SELECT` mà ==không== bọc trong hàm tổng hợp thì ==bắt buộc== phải nằm trong `GROUP BY`== - tức `SELECT` chỉ được lấy thuộc tính chia nhóm hoặc kết quả hàm. Vi phạm → ==lỗi==, vì trong một nhóm cột đó có nhiều giá trị khác nhau, SQL không biết lấy giá trị nào.
- Chiều ngược lại được phép: `GROUP BY` thuộc tính mà `SELECT` không liệt kê (vd `SELECT COUNT(*) ... GROUP BY MaPH` vẫn hợp lệ).

```sql
-- SAI: HoTen không nằm trong GROUP BY và không qua hàm tổng hợp
SELECT MaPH, HoTen, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH;
```

```sql
-- Số lượng nhân viên theo từng phái
SELECT Phai, COUNT(MaNV) AS SoNV
FROM NhanVien
GROUP BY Phai;

-- Số lượng nhân viên theo từng phòng
SELECT MaPH, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH;

-- Số lượng nhân viên theo từng phòng VÀ từng phái
-- (tập chia nhóm gồm 2 thuộc tính)
SELECT MaPH, Phai, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH, Phai;
```

Khi cần cột hiển thị nằm ở bảng khác (vd `TenPH`), phải ==kết bảng đó vào trước khi gom nhóm== - giống quy tắc của đại số quan hệ:

```sql
-- Tên phòng và số lượng nhân viên từng phòng
SELECT TenPH, COUNT(MaNV) AS SoLuongNV
FROM NhanVien n, PhongBan p
WHERE n.MaPH = p.MaPH
GROUP BY TenPH;
```

```sql
-- Mỗi nhân viên tham gia bao nhiêu đề án
SELECT MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV;

-- Mã, tên nhân viên và số đề án đã tham gia
SELECT n.MaNV, HoTen, COUNT(MaDA) AS SoDATG
FROM PhanCong pc, NhanVien n
WHERE pc.MaNV = n.MaNV
GROUP BY n.MaNV, HoTen;
```

> [!TIP]
> Tương tự có thể `SUM(ThoiGian)`, `MIN`, `MAX`, `AVG(ThoiGian)` trên `PHANCONG` để có tổng giờ, giờ thấp nhất/cao nhất/trung bình làm việc của từng nhân viên.

## Điều kiện nhóm - HAVING

- `HAVING` ==lọc các nhóm== sau khi `GROUP BY` - điều kiện viết trên ==hàm tổng hợp và thuộc tính trong `GROUP BY`==, không viết được trên cột dữ liệu thô (dùng `WHERE` cho việc đó).
- `HAVING` đứng ==sau== `GROUP BY`.

```sql
-- Nhân viên tham gia từ 2 đề án trở lên
SELECT MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= 2;

-- Mã phòng ban có trên 4 nhân viên
SELECT MaPH, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH
HAVING COUNT(MaNV) > 4;
```

Chọn nhóm lớn nhất / nhỏ nhất trong các nhóm kết quả bằng `>= ALL` / `<= ALL` với truy vấn con:

```sql
-- Nhân viên tham gia NHIỀU đề án nhất
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= ALL (
    SELECT COUNT(MaDA) FROM PhanCong GROUP BY MaNV
);

-- Nhân viên tham gia ÍT đề án nhất
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) <= ALL (
    SELECT COUNT(MaDA) FROM PhanCong GROUP BY MaNV
);
```

> [!NOTE]
> `>= ALL (...)` = lớn hơn hoặc bằng ==mọi== giá trị trong tập con (tức max), `<= ALL (...)` = min. Có thể thay `ALL` bằng `ANY`/`SOME` tùy ngữ cảnh.

## Phép chia

**Câu:** Cho biết nhân viên tham gia ==tất cả== các đề án?

Cách 1 - dựa trên phép gom nhóm: nhóm nào có ==số đề án đếm được == số đề án trong bảng `DEAN`== thì thỏa điều kiện chia hết:

```sql
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) = (SELECT COUNT(*) FROM DEAN);
```

Cách 2 - sử dụng ==phủ định của phủ định== (`NOT EXISTS` lồng nhau): "tìm nhân viên không tồn tại đề án nào mà họ không tham gia":

```sql
SELECT * FROM NhanVien
WHERE NOT EXISTS (
    SELECT * FROM DEAN
    WHERE NOT EXISTS (
        SELECT * FROM PhanCong pc
        WHERE pc.MaDA = DEAN.MaDA AND pc.MaNV = NhanVien.MaNV
    )
);
```

> [!NOTE]
> Cách 2 đọc từ trong ra: với mỗi `DEAN`, kiểm tra có `PHANCONG` nào của nhân viên đó với đề án ấy không; `NOT EXISTS` trong hỏi "có đề án nào *không* được tham gia không"; `NOT EXISTS` ngoài hỏi "có tồn tại đề án không-tham-gia không" - phủ định hai lần = tham gia tất cả.

## Bài tập tổng kết: nhà cung cấp - mặt hàng

Cho cơ sở dữ liệu quan hệ sau (mô hình `S` - nhà cung cấp/Supplier, `P` - mặt hàng/Product, `SP` - cung ứng):

**S (Supplier)**

| S# | SNAME | STATUS | CITY |
|---|---|---|---|
| S1 | Smith | 20 | London |
| S2 | Jones | 10 | Paris |
| S3 | Kery | 30 | Roma |

**P (Product)**

| P# | PNAME | COLOR | WEIGHT |
|---|---|---|---|
| P1 | Nut | Red | 12 |
| P2 | Bolt | Green | 17 |
| P3 | Screw | Blue | 17 |
| P4 | Screw | Red | 14 |

**SP (cung ứng)**

| S# | P# | QTY |
|---|---|---|
| S1 | P1 | 300 |
| S1 | P2 | 200 |
| S1 | P3 | 400 |
| S2 | P1 | 300 |
| S2 | P2 | 400 |
| S3 | P4 | 200 |

<details>
<summary>10 câu hỏi và đáp án SQL</summary>

**Câu 1:** Liệt kê danh sách các mặt hàng màu đỏ.

```sql
SELECT * FROM P WHERE Color = 'Red';
```

**Câu 2:** Liệt kê `P#`, `PName` các mặt hàng màu đỏ và có `Weight > 15`.

```sql
SELECT P#, PName FROM P
WHERE Color = 'Red' AND Weight > 15;
```

**Câu 3:** Liệt kê `S#` của các nhà cung cấp cung ứng mặt hàng `'P1'` hoặc `'P2'`.

```sql
SELECT S# FROM SP WHERE P# = 'P1' OR P# = 'P2';
-- hoặc:
(SELECT S# FROM SP WHERE P# = 'P1')
UNION
(SELECT S# FROM SP WHERE P# = 'P2');
```

**Câu 4:** Liệt kê `S#` của các nhà cung cấp cung ứng ==cả hai== mặt hàng `'P1'` và `'P2'`.

```sql
(SELECT S# FROM SP WHERE P# = 'P1')
INTERSECT
(SELECT S# FROM SP WHERE P# = 'P2');
```

**Câu 5:** Liệt kê `S#` của các nhà cung cấp ==không== cung ứng mặt hàng `'P1'`.

```sql
(SELECT S# FROM S)
EXCEPT
(SELECT S# FROM SP WHERE P# = 'P1');
-- hoặc:
SELECT S# FROM S
WHERE S# NOT IN (SELECT S# FROM SP WHERE P# = 'P1');
```

**Câu 6:** Liệt kê `S#` của các nhà cung cấp cung ứng ít nhất một mặt hàng màu đỏ.

```sql
SELECT S# FROM SP, P
WHERE SP.P# = P.P# AND Color = 'Red';
```

**Câu 7:** Liệt kê `S#` của các nhà cung cấp cung ứng ==tất cả== các mặt hàng.

```sql
SELECT S# FROM SP
GROUP BY S#
HAVING COUNT(P#) = (SELECT COUNT(*) FROM P);
-- hoặc:
SELECT * FROM S WHERE NOT EXISTS (
    SELECT * FROM P WHERE NOT EXISTS (
        SELECT * FROM SP
        WHERE SP.P# = P.P# AND SP.S# = S.S#
    )
);
```

**Câu 8:** Với mỗi nhà cung cấp, liệt kê mã NCC, tổng lượng hàng đã cung ứng.

```sql
SELECT S#, SUM(QTY) FROM SP GROUP BY S#;
```

**Câu 9:** Chỉ liệt kê những nhà cung cấp có tổng lượng hàng đã cung ứng trên 1000.

```sql
SELECT S#, SUM(QTY) FROM SP
GROUP BY S#
HAVING SUM(QTY) > 1000;
```

**Câu 10:** Liệt kê nhà cung cấp có tổng lượng hàng cung ứng lớn nhất.

```sql
SELECT S#, SUM(QTY) FROM SP
GROUP BY S#
HAVING SUM(QTY) >= ALL (
    SELECT SUM(QTY) FROM SP GROUP BY S#
);
```

</details>

