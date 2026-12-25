---
title: "Buổi 7 - Ngôn ngữ SQL (tiếp theo): gom nhóm, điều kiện nhóm và phép chia"
description: "Ghi chú buổi 7 môn Cơ sở dữ liệu: ngôn ngữ SQL (tiếp theo) - gom nhóm, điều kiện nhóm và phép chia."
date: 2026-12-24
---

# Buổi 7 - Ngôn ngữ SQL (tiếp theo): gom nhóm, điều kiện nhóm và phép chia

- **Ngày**: 24/12/2026
- **Môn**: Cơ sở dữ liệu (IT004.G13.CN2.TTNT)
- **Giảng viên**: Ths. Trần Anh Dũng
- **Nội dung**: Phép gom nhóm (`GROUP BY`), điều kiện nhóm (`HAVING`) và phép chia

## Câu hỏi: nhân viên có lương trên mức lương trung bình công ty

```sql
SELECT HoTen
FROM NhanVien
WHERE Luong > (SELECT AVG(Luong) FROM NhanVien);
```

- Truy vấn con `(SELECT AVG(Luong) FROM NhanVien)` ==tính mức lương trung bình toàn công ty trước== thành một giá trị duy nhất.
- `WHERE Luong > ...` mới lọc ra các nhân viên có lương lớn hơn giá trị đó - vì ==không so sánh trực tiếp cột với hàm tổng hợp trong `WHERE` được== (xem [buổi 6](./06-17-12-buoi-6-sql-tt-tiep)).

> [!NOTE]
> Đây vẫn là hàm tổng hợp trên ==toàn bộ quan hệ== (1 nhóm duy nhất) - chưa có `GROUP BY`. Phần tiếp theo gom dữ liệu thành **nhiều nhóm nhỏ** để tính hàm trên từng nhóm.

## Phép gom nhóm - GROUP BY

### Ý nghĩa

Sử dụng các hàm `COUNT`, `SUM`, `MIN`, `MAX`, `AVG` trên ==từng nhóm nhỏ== - mệnh đề `GROUP BY`:

- ==Chia các dòng thành các nhóm nhỏ== dựa trên ==tập thuộc tính chia nhóm==.
- Thực hiện các ==phép toán trên nhóm== như:
  - `COUNT` - thực hiện phép đếm
  - `SUM` - tính tổng
  - `MIN` - lấy giá trị nhỏ nhất
  - `MAX` - lấy giá trị lớn nhất
  - `AVG` - lấy giá trị trung bình

```mermaid
flowchart LR
    nv["NV: 12 dòng"] -->|"GROUP BY Q"| g["4 nhóm: a, b, c, d"]
    g --> agg["COUNT(S) / SUM / MIN / MAX / AVG"]
```

### Ví dụ minh họa - quan hệ NV

Cho quan hệ `NV` gồm 2 thuộc tính `Q`, `S`:

**Quan hệ NV**

| Q | S |
|---|---|
| a | 10 |
| a | 2 |
| b | 9 |
| b | 5 |
| c | 10 |
| c | 8 |
| c | 6 |
| c | 4 |
| c | 10 |
| d | 16 |
| d | 18 |
| d | 50 |

**Thuộc tính chia nhóm (`GROUP BY`): `Q`** → các dòng được chia thành 4 nhóm: `a` (2 dòng), `b` (2 dòng), `c` (5 dòng), `d` (3 dòng).

```sql
SELECT Q, COUNT(S)
FROM NV
GROUP BY Q;
```

**Kết quả:**

| Q | COUNT(S) |
|---|---|
| a | 2 |
| b | 2 |
| c | 5 |
| d | 3 |

- `COUNT(S)` ==đếm số dòng trong từng nhóm== - mỗi nhóm trả về 1 dòng kết quả (thay vì 12 dòng gốc).
- Tương tự có thể dùng `SUM(S)`, `MIN(S)`, `MAX(S)`, `AVG(S)` để tính tổng / nhỏ nhất / lớn nhất / trung bình của `S` trên từng nhóm `Q`.

> [!NOTE]
> Slide viết `Select Q, count(S) From NV Group by Q` - SQL không phân biệt hoa thường từ khóa; viết hoa tên bảng/cột như quy ước các buổi trước được khuyến khích cho dễ đọc. `COUNT(S)` chỉ đếm các giá trị `S` khác `NULL`; dùng `COUNT(*)` để đếm mọi dòng trong nhóm.

### Gom nhóm theo một thuộc tính - bảng NhanVien

#### Số lượng nhân viên theo từng phái

- Cột `Phai` có 2 giá trị `Nam` và `Nu` → chia bảng `NhanVien` thành ==2 nhóm nhỏ==.
- ==Thuộc tính chia nhóm là `Phai`==.

```sql
SELECT Phai, COUNT(MaNV) AS SoNV
FROM NhanVien
GROUP BY Phai;
```

#### Số lượng nhân viên theo từng phòng

- Cột `MaPH` có 3 giá trị `NC`, `DH`, `QL` → chia bảng nhân viên thành ==3 nhóm nhỏ==.
- ==Thuộc tính chia nhóm là `MaPH`==.

```sql
SELECT MaPH, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH;
```

Tương tự, áp hàm tổng hợp lên cột `Luong` theo nhóm `MaPH`:

```sql
-- Tổng lương của mỗi phòng
SELECT MaPH, SUM(Luong) FROM NhanVien GROUP BY MaPH;

-- Lương thấp nhất / cao nhất / trung bình của từng phòng
SELECT MaPH, MIN(Luong) FROM NhanVien GROUP BY MaPH;
SELECT MaPH, MAX(Luong) FROM NhanVien GROUP BY MaPH;
SELECT MaPH, AVG(Luong) FROM NhanVien GROUP BY MaPH;
```

#### Tên phòng và số lượng nhân viên theo từng phòng

Giống câu hỏi trước nhưng ==bổ sung thêm bảng `PhongBan` để lấy tên phòng==. Thuộc tính chia nhóm là `TenPH` thay cho `MaPH`.

```sql
SELECT TenPH, COUNT(MaNV) AS SoLuongNV
FROM NhanVien n, PhongBan p
WHERE n.MaPH = p.MaPH
GROUP BY TenPH;
```

> [!NOTE]
> Vẫn theo thứ tự xử lý logic: ==nối bảng trước (`FROM`/`WHERE`), rồi mới `GROUP BY`==. Lý do: tên phòng `TenPH` nằm ở bảng `PhongBan`, phải nối vào thì mới chia nhóm và hiển thị được.

### Gom nhóm theo nhiều thuộc tính

#### Với mỗi phòng, số lượng nhân viên theo từng phái

- Cột `MaPH` có 3 giá trị `NC`, `DH`, `QL`; trong mỗi phòng lại chia nhỏ theo 2 phái `Nam`, `Nu` → bảng nhân viên được chia thành ==6 nhóm nhỏ==.
- ==Tập thuộc tính chia nhóm là `(MaPH, Phai)`== - nhóm được xác định bởi ==tổ hợp giá trị của cả hai cột==.

```sql
SELECT MaPH, Phai, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH, Phai;
```

> [!NOTE]
> Khi `GROUP BY` nhiều thuộc tính, mỗi nhóm là một ==tổ hợp giá trị== khác nhau của các thuộc tính đó - vd `(NC, Nam)` khác `(NC, Nu)`, khác `(DH, Nam)`.

### Gom nhóm trên bảng PhanCong

#### Với mỗi nhân viên, số đề án mà họ tham gia

- Cột `MaNV` của bảng `PHANCONG` có 7 giá trị `NV001`, ..., `NV008` (==không có nhân viên `005`==) → chia bảng `PhanCong` thành 7 nhóm nhỏ.
- Với mỗi nhóm nhỏ (`MaNV`), ==đếm số đề án (`COUNT(MaDA)`)== mà nhân viên đó tham gia.
- ==Thuộc tính chia nhóm là `MaNV`==.

```sql
SELECT MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV;
```

Tương tự, áp hàm tổng hợp lên cột `ThoiGian` theo nhóm `MaNV`:

- Tổng số giờ làm việc của mỗi nhân viên (`SUM`)
- Thời gian làm việc thấp nhất của mỗi nhân viên (`MIN`)
- Thời gian làm việc lớn nhất của mỗi nhân viên (`MAX`)
- Thời gian làm việc trung bình của mỗi nhân viên (`AVG`)

#### Mã, tên nhân viên và số đề án đã tham gia

```sql
SELECT n.MaNV, HoTen, COUNT(MaDA) AS SoDATG
FROM PhanCong pc, NhanVien n
WHERE pc.MaNV = n.MaNV
GROUP BY n.MaNV, HoTen;
```

- Nối `PhanCong` với `NhanVien` theo `MaNV` để lấy thêm cột `HoTen`.
- Tập thuộc tính chia nhóm là ==`(n.MaNV, HoTen)`== - mọi cột không bọc trong hàm tổng hợp ở `SELECT` đều phải có mặt trong `GROUP BY` (xem [buổi 6](./06-17-12-buoi-6-sql-tt-tiep)).

## Điều kiện nhóm - mệnh đề HAVING

- ==Lọc kết quả theo điều kiện, sau khi đã gom nhóm==.
- Điều kiện của `HAVING` là điều kiện về ==các hàm tính toán trên nhóm== (`COUNT`, `SUM`, `MIN`, `MAX`, `AVG`) và ==các thuộc tính trong danh sách `GROUP BY`==.

> [!NOTE]
> `WHERE` lọc ==từng dòng== trước khi gom nhóm; `HAVING` lọc ==các nhóm== sau khi gom nhóm. Vì vậy không viết hàm tổng hợp trong `WHERE`, còn điều kiện trên hàm tổng hợp phải đặt ở `HAVING`.

### Nhân viên tham gia từ 2 đề án trở lên

```sql
SELECT MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= 2;
```

### Mã phòng ban có trên 4 nhân viên

```sql
SELECT MaPH, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH
HAVING COUNT(MaNV) > 4;
```

### Chọn nhóm lớn nhất, nhỏ nhất trong các nhóm kết quả

Dùng `>= ALL` / `<= ALL` so với ==tập kết quả đếm của tất cả các nhóm== (truy vấn con):

**Nhân viên tham gia nhiều đề án nhất:**

```sql
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= ALL (
    SELECT COUNT(MaDA)
    FROM PhanCong
    GROUP BY MaNV
);
```

**Nhân viên tham gia ít đề án nhất:**

```sql
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) <= ALL (
    SELECT COUNT(MaDA)
    FROM PhanCong
    GROUP BY MaNV
);
```

> [!NOTE]
> `>= ALL (truy vấn con)` = lớn hơn hoặc bằng ==mọi== giá trị của tập con (tức bằng giá trị lớn nhất); `<= ALL` = nhỏ hơn hoặc bằng mọi giá trị (bằng giá trị nhỏ nhất).

### Lưu ý: `TOP 1` và `TOP (1) WITH TIES`

SQL Server có `TOP` để ==giới hạn số dòng trả về==; khi câu hỏi kiểu "lớn nhất/nhỏ nhất" mà ==nhiều dòng cùng giá trị== thì 2 cách viết cho kết quả khác nhau:

| Cách viết | Kết quả khi có nhiều dòng cùng giá trị top |
|---|---|
| `SELECT TOP 1 ... ORDER BY ...` | Trả về ==đúng 1 dòng== - SQL Server lấy **một dòng bất kỳ** trong số các dòng đồng hạng, không hề báo lỗi |
| `SELECT TOP (1) WITH TIES ... ORDER BY ...` | Trả về ==tất cả các dòng đồng hạng== với dòng cuối cùng trong thứ tự `ORDER BY` |

Ví dụ - nhân viên tham gia nhiều đề án nhất:

```sql
-- Chỉ lấy đúng 1 nhân viên, dù có nhiều người cùng số đề án cao nhất
SELECT TOP 1 MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
ORDER BY COUNT(MaDA) DESC;

-- Lấy TẤT CẢ nhân viên cùng đạt số đề án cao nhất (đồng hạng)
SELECT TOP (1) WITH TIES MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
ORDER BY COUNT(MaDA) DESC;
```

> [!WARNING]
> - `TOP 1` ==không có `ORDER BY`== thì thứ tự dòng là tùy ý - kết quả vô nghĩa với câu hỏi "lớn nhất/nhỏ nhất".
> - Dùng `WITH TIES` bắt buộc phải có `ORDER BY`, và `TOP` phải đặt trong ngoặc: ==`TOP (1) WITH TIES`== - viết `TOP 1 WITH TIES` là lỗi cú pháp.
> - Kết quả `TOP (1) WITH TIES` tương đương cách viết `HAVING COUNT(...) >= ALL (truy vấn con)` ở trên: đều giữ ==mọi nhóm đồng hạng==. Còn `TOP 1` chỉ giữ 1 nhóm đồng hạng bất kỳ - muốn chọn đúng 1 dòng nhưng biết chắc là ai thì thêm cột phụ vào `ORDER BY` để phá đồng hạng (vd `ORDER BY COUNT(MaDA) DESC, MaNV`).

## Phép chia

**Câu hỏi:** Cho biết nhân viên tham gia ==tất cả== các đề án?

### Cách 1 - dựa trên phép gom nhóm

==Với mỗi nhóm thực hiện phép đếm, nhóm nào có tổng đếm bằng tất cả giá trị theo yêu cầu thì nhóm đó thỏa điều kiện chia hết.==

```sql
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) = (SELECT COUNT(*) FROM DeAn);
```

*Đọc: gom `PhanCong` theo từng nhân viên và đếm số đề án họ tham gia; giữ lại nhân viên có ==số đề án tham gia đúng bằng tổng số đề án trong bảng `DeAn`==.*

### Cách 2 - sử dụng phủ định của phủ định (NOT EXISTS)

==Phủ định hai lần = khẳng định==: tìm nhân viên **không tồn tại** đề án nào mà họ **không** tham gia (làm việc).

```sql
SELECT *
FROM NhanVien
WHERE NOT EXISTS (
    SELECT *
    FROM DeAn
    WHERE NOT EXISTS (
        SELECT *
        FROM PhanCong pc
        WHERE pc.MaDA = DeAn.MaDA AND pc.MaNV = NhanVien.MaNV
    )
);
```

> [!NOTE]
> Đọc từ trong ra ngoài:
> 1. Truy vấn trong cùng: với mỗi cặp (đề án, nhân viên), kiểm tra có dòng phân công nào trong `PhanCong` không.
> 2. `NOT EXISTS` ở giữa: với mỗi nhân viên, hỏi "có đề án nào mà nhân viên đó ==không== tham gia không?".
> 3. `NOT EXISTS` ngoài cùng: chỉ giữ nhân viên ==không có== đề án nào thuộc diện "không tham gia" → tức là tham gia tất cả đề án.

## Mẹo và thủ thuật viết truy vấn gom nhóm

### Xác định tập thuộc tính `GROUP BY` từ câu hỏi

Gạch chân cụm **"theo từng ..."** hoặc **"mỗi ..."** trong đề - đó chính là ==tập thuộc tính chia nhóm==:

| Cụm trong đề | `GROUP BY` |
|---|---|
| "số nhân viên **theo từng phái**" | `GROUP BY Phai` |
| "số nhân viên **theo từng phòng**" | `GROUP BY MaPH` |
| "**mỗi phòng**, số lượng nhân viên **theo từng phái**" | `GROUP BY MaPH, Phai` |
| "**mỗi nhân viên**, số đề án tham gia" | `GROUP BY MaNV` |
| "lương trung bình **của công ty**" (không có "từng") | không có `GROUP BY` |

Khung truy vấn chung cần nhớ:

```sql
SELECT <cột trong GROUP BY>, <hàm tổng hợp>
FROM ...
WHERE <lọc từng dòng trước khi gom>
GROUP BY <tập thuộc tính chia nhóm>
HAVING <lọc nhóm sau khi gom>
ORDER BY ...;
```

> [!TIP]
> Mỗi nhóm luôn cho ==đúng 1 dòng kết quả==. Muốn kiểm tra nhanh kết quả có bao nhiêu dòng, đếm số giá trị khác nhau (kể cả tổ hợp) của tập thuộc tính `GROUP BY`.

### `WHERE` hay `HAVING` - nhìn vào "dòng" hay "nhóm"

- Điều kiện trên ==giá trị của một dòng== → `WHERE` (trước khi gom nhóm).
- Điều kiện trên ==kết quả hàm tổng hợp của nhóm== → `HAVING` (sau khi gom nhóm).

**Ví dụ:** "Cho biết nhân viên phòng `'NC'` tham gia từ 2 đề án trở lên."

```sql
SELECT n.MaNV, COUNT(pc.MaDA) AS SoDATG
FROM NhanVien n
INNER JOIN PhanCong pc ON n.MaNV = pc.MaNV
WHERE n.MaPH = 'NC'                 -- điều kiện từng dòng (lọc nhân viên phòng NC)
GROUP BY n.MaNV
HAVING COUNT(pc.MaDA) >= 2;         -- điều kiện nhóm (đếm đề án sau khi gom)
```

> [!CAUTION]
> Đừng lọc điều kiện "từ 2 đề án trở lên" vào `WHERE` - `WHERE` chạy ==trước khi đếm== nên không thể biết số đề án của nhóm là bao nhiêu. Ngược lại, đưa `n.MaPH = 'NC'` vào `HAVING` cũng sai: khi đó các nhân viên phòng khác đã tham gia gom nhóm rồi mới bị lọc - vừa sai chỗ vừa phải lặp lại điều kiện.

### `SELECT` chỉ được chứa cột chia nhóm hoặc hàm tổng hợp

- Cứ thấy cột thường nào trong `SELECT` → ==phải có mặt trong `GROUP BY`==.
- Cần hiển thị cột của bảng khác (vd `TenPH`, `HoTen`) → ==nối bảng đó vào trước, rồi đưa cột vào `GROUP BY`==.

```sql
-- SAI: HoTen không nằm trong GROUP BY
SELECT MaNV, HoTen, COUNT(MaDA)
FROM PhanCong pc, NhanVien n
WHERE pc.MaNV = n.MaNV
GROUP BY n.MaNV;
```

> [!NOTE]
> SQL Server không tự suy ra phụ thuộc hàm: dù `MaNV` là khóa nên `HoTen` chỉ có 1 giá trị trong mỗi nhóm, vẫn phải viết `GROUP BY n.MaNV, HoTen`. Đừng cố đưa các cột không liên quan vào `GROUP BY` cho đủ - hãy thêm đúng cột cần hiển thị.

### Thứ tự xử lý - vì sao không dùng được alias ở `WHERE`/`HAVING`

```
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY
```

- Alias đặt ở `SELECT` (vd `AS SoDATG`) ==chỉ có tác dụng từ sau `SELECT`== → dùng được ở `ORDER BY`, nhưng ==không dùng được ở `WHERE`, `GROUP BY`, `HAVING`== (SQL Server báo "Invalid column name").
- Trong `HAVING` phải viết lại biểu thức hàm: `HAVING COUNT(MaDA) >= 2` (hoặc `ORDER BY SoDATG DESC` ở cuối thì được).

### Dạng bài "tất cả / mọi" - phép chia

| Cách | Khi nào dùng | Ghi chú |
|---|---|---|
| `GROUP BY ... HAVING COUNT(y) = (SELECT COUNT(*) FROM Y)` | Bảng trung gian không trùng cặp (như `PHANCONG` có khóa ghép `(MaNV, MaDA)`) | Nhanh, gọn; nhớ `COUNT(DISTINCT y)` nếu dữ liệu có thể trùng |
| `NOT EXISTS` lồng nhau | Dữ liệu có thể trùng, hoặc điều kiện lọc phức tạp | An toàn nhất, đọc từ trong ra |

> [!TIP]
> Dùng `COUNT(DISTINCT MaDA)` thay cho `COUNT(MaDA)` khi một nhân viên có thể xuất hiện nhiều dòng cho cùng một đề án - nếu không sẽ đếm dư. Kiểm tra khóa của bảng trung gian: khóa ghép gồm đủ `(MaNV, MaDA)` thì mỗi cặp chỉ có 1 dòng, không cần `DISTINCT`.
>
> Nếu phép chia có điều kiện lọc (vd "tất cả đề án **năm 2004**"), truy vấn con đếm tổng cũng phải thêm ==cùng điều kiện lọc đó==: `(SELECT COUNT(*) FROM DeAn WHERE NamThucHien = 2004)`.

### Dạng bài "có cả A và B" / "đủ cả bộ"

Thay vì `INTERSECT`, có thể ==gom nhóm rồi đếm số giá trị đặc trưng==:

```sql
-- Hóa đơn mua CẢ HAI sản phẩm 'BB01' và 'BB02'
SELECT SOHD
FROM CTHD
WHERE MASP IN ('BB01', 'BB02')
GROUP BY SOHD
HAVING COUNT(DISTINCT MASP) = 2;
```

*Đọc: lọc trước các dòng thuộc 2 mặt hàng, gom theo hóa đơn, giữ hóa đơn có đủ 2 mặt hàng khác nhau (`COUNT(DISTINCT) = 2`). Tổng quát: "có đủ $k$ giá trị trong danh sách" → `COUNT(DISTINCT cột) = k`.*

### Dạng bài "nhiều nhất / ít nhất"

- Cần ==nhóm== đạt max/min → dùng `HAVING COUNT(...) >= ALL (truy vấn con)` để giữ ==mọi nhóm đồng hạng==.
- Cần ==giá trị== max/min → `SELECT MAX(...)` bình thường; không lồng được `MAX(COUNT(...))` nên phải qua truy vấn con hoặc `TOP 1 ... ORDER BY ... DESC`.
- Dùng `TOP (1) WITH TIES` nếu đề không nói "một" hay "bất kỳ", còn `TOP 1` khi đề yêu cầu đúng 1 kết quả (nhớ thêm cột phụ `ORDER BY` để chọn đúng người).

> [!WARNING]
> Đừng quên `ORDER BY` khi dùng `TOP` để tìm giá trị lớn nhất/nhỏ nhất - không có `ORDER BY`, SQL Server trả về dòng tùy ý chứ không phải dòng có giá trị lớn nhất.

### Dạng bài "kể cả khi chưa có" - tránh mất nhóm rỗng

Khi đề yêu cầu "số đề án của **mọi** nhân viên (kể cả chưa tham gia đề án nào)", nối thường (`INNER JOIN`) sẽ ==làm mất nhân viên chưa có đề án==. Dùng `LEFT JOIN` và đếm cột phía bảng phải:

```sql
SELECT n.MaNV, COUNT(pc.MaDA) AS SoDATG
FROM NhanVien n
LEFT JOIN PhanCong pc ON n.MaNV = pc.MaNV
GROUP BY n.MaNV;
```

> [!TIP]
> `COUNT(pc.MaDA)` trả về `0` cho nhân viên chưa tham gia đề án nào (vì `pc.MaDA` là `NULL` và `COUNT(cột)` bỏ qua `NULL`). Nếu viết `COUNT(*)` sẽ ra `1` - đó là lỗi kinh điển của `LEFT JOIN` + gom nhóm.

### Các lỗi thường gặp cần soát trước khi nộp

- [ ] Cột nào trong `SELECT` không bọc hàm tổng hợp thì đã có trong `GROUP BY` chưa?
- [ ] Điều kiện đếm/gom nhóm đặt ở `HAVING` (không phải `WHERE`) chưa?
- [ ] Có dùng alias trong `WHERE`/`HAVING` không? (sai - viết lại biểu thức)
- [ ] Cột bảng khác đã `JOIN` trước khi `GROUP BY` chưa?
- [ ] `NULL`: dùng `IS NULL`/`IS NOT NULL`, không dùng `= NULL`; `COUNT(cột)` không đếm `NULL`, `AVG`/`SUM` bỏ qua `NULL`.
- [ ] "Tất cả" không trùng lặp? Đã cân nhắc `COUNT(DISTINCT ...)` hay `NOT EXISTS` chưa?
- [ ] "Mọi đối tượng kể cả chưa có" → đã dùng `LEFT JOIN` và `COUNT(cột bảng phải)` chưa?
- [ ] Kết quả có đúng số nhóm bằng số giá trị khác nhau của cột chia nhóm không?

## Ôn tập SQL và cheatsheet

Tổng hợp từ [buổi 5](./05-10-12-buoi-5-sql-tt), [buổi 6](./06-17-12-buoi-6-sql-tt-tiep) và các phần trên của buổi 7.

### Mindmap kiến thức

```mermaid
mindmap
  root((Ôn tập SQL))
    Truy vấn cơ bản
      SELECT và FROM
      DISTINCT
      WHERE
      ORDER BY
      Toán tử lọc
        So sánh
        LIKE
        BETWEEN
        IN
        IS NULL
    Hàm tổng hợp
      COUNT
      SUM
      MIN
      MAX
      AVG
    Gom nhóm
      GROUP BY
      HAVING
      Phép chia
        Đếm bằng tổng
        NOT EXISTS lồng nhau
    Kết nối bảng
      INNER JOIN
      LEFT JOIN
      RIGHT JOIN
      FULL OUTER JOIN
      Self join
      Tích Descartes
    Phép tập hợp
      UNION và UNION ALL
      INTERSECT
      EXCEPT
    Truy vấn con
      IN và NOT IN
      EXISTS và NOT EXISTS
      ALL và ANY
    Thao tác dữ liệu
      INSERT
      UPDATE
      DELETE
    Mẹo thi
      Thứ tự xử lý
      TOP 1 WITH TIES
      LEFT JOIN đếm 0
```

### Khung câu lệnh SQL

```sql
SELECT [DISTINCT] danh_sách_cột | biểu_thức_hàm [AS bí_danh]
FROM bảng_1 [bí_danh_1]
[INNER | LEFT | RIGHT | FULL OUTER JOIN bảng_2 [bí_danh_2] ON điều_kiện_nối]
[WHERE điều_kiện_từng_dòng]
[GROUP BY cột_1, cột_2, ...]
[HAVING điều_kiện_nhóm]
[ORDER BY cột_sắp_xếp [ASC | DESC], ...];
```

==Thứ tự xử lý logic==: `FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`.

| Mệnh đề | Vai trò | Lọc trên | Bắt buộc |
|---|---|---|---|
| `SELECT` | Chọn cột / biểu thức hiển thị; `DISTINCT` bỏ giá trị trùng | — | Có |
| `FROM` | Khai báo bảng nguồn (có thể kèm bí danh) | — | Có |
| `JOIN ... ON` | Nối bảng theo điều kiện khóa | Dòng | Không |
| `WHERE` | Lọc dòng trước khi gom nhóm | Từng dòng | Không |
| `GROUP BY` | Chia dòng thành nhóm theo tập thuộc tính | Gom dòng | Không |
| `HAVING` | Lọc nhóm sau khi gom (hàm tổng hợp) | Nhóm | Không |
| `ORDER BY` | Sắp xếp kết quả cuối (`ASC` mặc định, `DESC` giảm dần) | Kết quả | Không |

### Cheatsheet toán tử lọc

| Toán tử | Ý nghĩa | Ví dụ |
|---|---|---|
| `=`, `<>` | Bằng, khác | `Phai <> 'Nam'` |
| `BETWEEN a AND b` | Trong đoạn từ `a` đến `b`, gồm cả hai đầu mút | `Year(NTNS) BETWEEN 1978 AND 1983` |
| `IN (...)` | Thuộc danh sách giá trị hoặc truy vấn con 1 cột | `MaPH IN ('NC', 'DH')` |
| `LIKE` | So khớp mẫu: `%` = nhiều ký tự, `_` = đúng 1 ký tự | `HoTen LIKE 'Nguyễn %'` |
| `IS NULL` / `IS NOT NULL` | Kiểm tra rỗng / không rỗng | `Ma_NQL IS NULL` |
| `EXISTS (...)` | Truy vấn con có trả về dòng nào không | `WHERE EXISTS (SELECT ...)` |
| `ALL` / `ANY` / `SOME` | So sánh với mọi / một vài giá trị của tập con | `HAVING COUNT(MaDA) >= ALL (...)` |

> [!CAUTION]
> Không viết điều kiện kiểu lập trình: SQL dùng `=` để so sánh bằng (không phải gán), `<>` cho "khác" (không phải `!=`), `AND`/`OR`/`NOT` viết bằng chữ, và ==không bao giờ viết `= NULL`== - phải dùng `IS NULL` / `IS NOT NULL`.

### Cheatsheet hàm tổng hợp

| Hàm | Ý nghĩa | Với `NULL` |
|---|---|---|
| `COUNT(*)` | Đếm số dòng | Đếm cả dòng có `NULL` |
| `COUNT(cột)` | Đếm số giá trị khác rỗng | Bỏ qua `NULL` |
| `COUNT(DISTINCT cột)` | Đếm số giá trị khác nhau | Bỏ qua `NULL` |
| `SUM(cột)` | Tính tổng | Bỏ qua `NULL` |
| `MIN(cột)` / `MAX(cột)` | Giá trị nhỏ nhất / lớn nhất | Bỏ qua `NULL` |
| `AVG(cột)` | Giá trị trung bình | Bỏ qua `NULL` |

- Không có `GROUP BY` → hàm tổng hợp chạy trên ==toàn bộ quan hệ== (1 nhóm duy nhất).
- Có `GROUP BY` → hàm tổng hợp chạy trên ==từng nhóm== (mỗi nhóm 1 dòng kết quả).
- Cột trong `SELECT` không bọc hàm tổng hợp → ==bắt buộc có trong `GROUP BY`==.

### Cheatsheet kết nối bảng

| Kiểu nối | Kết quả | Khi nào dùng |
|---|---|---|
| `INNER JOIN` | Chỉ giữ dòng khớp ở cả hai bảng | Mặc định - dữ liệu phải tồn tại ở cả hai |
| `LEFT JOIN` | Giữ hết bảng trái; phải không khớp thì đệm `NULL` | "Mọi X kể cả chưa có Y" |
| `RIGHT JOIN` | Giữ hết bảng phải; trái không khớp thì `NULL` | Ít dùng - đảo lại thành `LEFT JOIN` |
| `FULL OUTER JOIN` | Giữ hết cả hai bảng, thiếu bên nào đệm `NULL` bên đó | Dữ liệu ghép đôi từ hai phía |
| Self join | Nối bảng với chính nó qua 2 bí danh | Nhân viên - người quản lý trực tiếp |
| Tích Descartes | `FROM A, B` - mọi tổ hợp dòng | Viết gọn cũ, ==đừng quên điều kiện nối ở `WHERE`== |

> [!TIP]
> - Nối nhiều bảng: `JOIN` chạy ==tuần tự trái sang phải==; cột trùng tên phải ghi rõ tên bảng hoặc bí danh (`n.MaNV`).
> - Với `INNER JOIN`, điều kiện đặt ở `ON` hay `WHERE` cho kết quả như nhau; với `OUTER JOIN`, điều kiện lọc bảng phải ==phải đặt ở `ON`== (đặt ở `WHERE` sẽ thành điều kiện bắt buộc khớp, làm mất dòng `NULL`).

### Cheatsheet phép tập hợp

| Phép | Từ khóa | Kết quả |
|---|---|---|
| Hợp | `UNION` (bỏ trùng), `UNION ALL` (giữ trùng) | Dòng thuộc ít nhất một trong hai tập |
| Giao | `INTERSECT` | Dòng thuộc cả hai tập |
| Trừ | `EXCEPT` | Dòng thuộc tập đầu mà không thuộc tập sau |

Điều kiện: hai câu `SELECT` ==cùng số cột, cùng kiểu dữ liệu tương ứng==; tên cột kết quả lấy theo truy vấn đầu tiên.

### Cheatsheet theo dạng đề

| Dạng đề | Ý tưởng / từ khóa |
|---|---|
| Lọc dòng, chiếu cột | `SELECT ... FROM ... WHERE ...` (phép chọn $\sigma$ + phép chiếu $\pi$) |
| Bỏ giá trị trùng | `SELECT DISTINCT ...` |
| Sắp xếp | `ORDER BY cột ASC` hoặc `DESC` |
| Số lượng / tổng / min / max / trung bình theo từng nhóm | `GROUP BY` + hàm tổng hợp |
| Lọc theo kết quả đếm / tổng | `HAVING` |
| Nhóm lớn nhất / nhỏ nhất | `HAVING COUNT(...) >= ALL (...)` hoặc `TOP (1) WITH TIES ... ORDER BY ... DESC` |
| So với trung bình toàn bảng | Truy vấn con `(SELECT AVG(...) FROM ...)` ở `WHERE` |
| Có cả A và B | `INTERSECT` hoặc `GROUP BY ... HAVING COUNT(DISTINCT ...) = 2` |
| Tất cả mọi giá trị (phép chia) | `HAVING COUNT(...) = (SELECT COUNT(*) ...)` hoặc `NOT EXISTS` lồng nhau |
| Không có / chưa tham gia | `NOT IN`, `NOT EXISTS`, `EXCEPT` |
| Mọi đối tượng kể cả chưa có dữ liệu | `LEFT JOIN` + đếm cột của bảng phải |
| Lấy tên từ bảng khác | Nối bảng trước khi chiếu / gom nhóm |

### Các mẫu câu thuộc lòng

```sql
-- 1. Lọc + sắp xếp
SELECT MaNV, HoTen FROM NhanVien
WHERE Year(NTNS) BETWEEN 1978 AND 1983
ORDER BY Luong DESC;

-- 2. Đếm theo nhóm
SELECT Phai, COUNT(MaNV) AS SoNV
FROM NhanVien
GROUP BY Phai;

-- 3. Lọc nhóm
SELECT MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= 2;

-- 4. Gom nhóm theo nhiều cột
SELECT MaPH, Phai, COUNT(MaNV)
FROM NhanVien
GROUP BY MaPH, Phai;

-- 5. Nhóm nhiều nhất (giữ mọi nhóm đồng hạng)
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) >= ALL (
    SELECT COUNT(MaDA) FROM PhanCong GROUP BY MaNV
);

-- 6. Có cả A và B
SELECT SOHD
FROM CTHD
WHERE MASP IN ('BB01', 'BB02')
GROUP BY SOHD
HAVING COUNT(DISTINCT MASP) = 2;

-- 7. Tất cả (phép chia - cách đếm bằng tổng)
SELECT MaNV, COUNT(MaDA)
FROM PhanCong
GROUP BY MaNV
HAVING COUNT(MaDA) = (SELECT COUNT(*) FROM DeAn);

-- 8. So với trung bình toàn bảng
SELECT HoTen FROM NhanVien
WHERE Luong > (SELECT AVG(Luong) FROM NhanVien);

-- 9. Mọi đối tượng kể cả chưa có (đếm ra 0)
SELECT n.MaNV, COUNT(pc.MaDA) AS SoDATG
FROM NhanVien n
LEFT JOIN PhanCong pc ON n.MaNV = pc.MaNV
GROUP BY n.MaNV;

-- 10. Nhóm nhiều nhất - TOP (1) WITH TIES
SELECT TOP (1) WITH TIES MaNV, COUNT(MaDA) AS SoDATG
FROM PhanCong
GROUP BY MaNV
ORDER BY COUNT(MaDA) DESC;
```

```sql
-- 11. Tất cả - NOT EXISTS lồng nhau (an toàn cả khi dữ liệu trùng lặp)
SELECT *
FROM NhanVien
WHERE NOT EXISTS (
    SELECT *
    FROM DeAn
    WHERE NOT EXISTS (
        SELECT *
        FROM PhanCong pc
        WHERE pc.MaDA = DeAn.MaDA AND pc.MaNV = NhanVien.MaNV
    )
);

-- 12. Không tham gia (phủ định)
SELECT MaNV, HoTen
FROM NhanVien
WHERE MaNV NOT IN (SELECT MaNV FROM PhanCong);

-- 13. Nối bảng để lấy tên hiển thị kèm số đề án
SELECT n.MaNV, n.HoTen, COUNT(pc.MaDA) AS SoDATG
FROM NhanVien n
LEFT JOIN PhanCong pc ON n.MaNV = pc.MaNV
GROUP BY n.MaNV, n.HoTen;
```

### Thao tác dữ liệu (DML)

```sql
INSERT INTO <bảng> (<cột1>, <cột2>, ...) VALUES (<giá_trị1>, <giá_trị2>, ...);
UPDATE <bảng> SET <cột> = <giá_trị> [WHERE <điều_kiện>];
DELETE FROM <bảng> [WHERE <điều_kiện>];
```

> [!CAUTION]
> `UPDATE` và `DELETE` ==không có `WHERE` sẽ áp lên TOÀN BỘ bảng==. Luôn chạy thử `SELECT` với cùng điều kiện trước khi sửa/xóa.

### Tips & trick viết câu truy vấn dễ hiểu

#### Dịch đề thành câu tiếng Việt trước khi viết SQL

Đọc đề và điền vào khung câu:

> *"Lấy **[cột / hàm gì]** từ **[bảng nào]** cho các dòng thỏa **[điều kiện gì]**, nhóm theo **[thuộc tính nào]**, chỉ giữ nhóm thỏa **[điều kiện nhóm]**, sắp xếp theo **[cột nào]**."*

Ví dụ: *"Cho biết mã, tên nhân viên và số đề án đã tham gia"* → lấy `MaNV, HoTen, COUNT(MaDA)` từ `NhanVien` nối `PhanCong`, nhóm theo `MaNV, HoTen`.

#### Xác định "1 dòng kết quả là gì" trước tiên

Đây là ==hạt (grain)== của kết quả - quyết định luôn `GROUP BY`:

- Mỗi dòng là **1 nhân viên** → `GROUP BY MaNV`.
- Mỗi dòng là **1 phòng** → `GROUP BY MaPH`.
- Mỗi dòng là **1 cặp phòng - phái** → `GROUP BY MaPH, Phai`.
- Mỗi dòng là **cả công ty** (không "từng") → không `GROUP BY`.

#### Viết theo thứ tự đề bài, suy nghĩ theo thứ tự xử lý

Viết câu lệnh theo thứ tự tự nhiên `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY`, nhưng khi kiểm tra thì theo thứ tự máy chạy `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`.

> [!TIP]
> Nhờ thứ tự xử lý: ==không dùng alias cột ở `WHERE`/`GROUP BY`/`HAVING` được== (alias sinh ra sau `SELECT`) - phải viết lại biểu thức. Còn `ORDER BY` thì dùng alias được.

#### Cây quyết định chọn công cụ

| Câu hỏi tự đặt | Nếu Có | Nếu Không |
|---|---|---|
| Điều kiện có liên quan hàm tổng hợp? | `HAVING` | `WHERE` |
| Có cần giữ đối tượng không có dữ liệu đối ứng? | `LEFT JOIN` | `INNER JOIN` |
| Chỉ cần giá trị của một cột ở bảng khác? | `IN (...)` truy vấn con | `JOIN` |
| Đề hỏi "có cả A và B"? | `INTERSECT` hoặc `HAVING COUNT(DISTINCT) = 2` | `OR` / `IN` nếu chỉ cần một trong hai |
| Đề hỏi "tất cả" (chia hết)? | `HAVING COUNT = tổng` hoặc `NOT EXISTS` lồng | — |
| Đề hỏi "không có / chưa"? | `NOT EXISTS` / `NOT IN` / `EXCEPT` | — |
| Có nguy cơ trùng lặp khi đếm? | `COUNT(DISTINCT cột)` | `COUNT(cột)` hoặc `COUNT(*)` |

#### Đặt bí danh và định dạng cho dễ đọc

- Bí danh bảng ==ngắn mà có nghĩa==: `NhanVien n`, `PhongBan p`, `PhanCong pc`, `DeAn da`.
- Bí danh cột không dấu, mô tả nội dung: `COUNT(MaDA) AS SoDATG`, `COUNT(MaNV) AS SoNV`.
- Xuống dòng ==mỗi mệnh đề một dòng==, lùi thêm cho truy vấn con. Câu lệnh khó đọc thường là câu dễ sai.

#### Viết từng bước nhỏ và tự kiểm

1. Viết `SELECT * FROM ...` với `WHERE` - xem mình đang lọc đúng dòng chưa.
2. Thêm `JOIN` - kiểm tra có làm mất dòng nào không (nhất là khi đề yêu cầu "mọi").
3. Thêm `GROUP BY` + hàm tổng hợp - kiểm tra số nhóm = số giá trị khác nhau của thuộc tính chia nhóm.
4. Thêm `HAVING` - lọc nhóm.
5. Đổi `SELECT *` thành đúng danh sách cột / bí danh theo đề.
6. Thêm `ORDER BY` nếu đề yêu cầu sắp xếp.

> [!NOTE]
> Khi làm bài thi trên giấy không chạy được SQL, vẫn làm theo 6 bước trên bằng cách viết nháp ra giấy, đối chiếu với một nhóm dữ liệu mẫu nhỏ tự nghĩ để kiểm tra logic.

#### Liên tưởng dạng đề với phép đại số quan hệ

Đề đôi khi ghi "(phép chọn)", "(phép chiếu)", "(phép kết)"... - ánh xạ nhanh:

| Đề ghi | Trong SQL |
|---|---|
| Phép chọn $\sigma$ | `WHERE` |
| Phép chiếu $\pi$ | Danh sách cột sau `SELECT` |
| Phép kết $\bowtie$ | `JOIN ... ON` (hoặc `FROM A, B WHERE ...`) |
| Phép hợp $\cup$, giao $\cap$, trừ $-$ | `UNION`, `INTERSECT`, `EXCEPT` |
| Phép chia $\div$ | "Thỏa tất cả" - các mẫu phép chia |

#### Những bẫy hay mất điểm

- ==Quên điều kiện nối== khi viết `FROM A, B` → thành tích Descartes, kết quả nhân số dòng.
- ==Lọc nhóm bằng `WHERE`== thay vì `HAVING` → không đếm được trước khi lọc.
- ==`COUNT(*)` với `LEFT JOIN`== → đối tượng không có dữ liệu đối ứng vẫn ra 1 thay vì 0 (dùng `COUNT(cột_bảng_phải)`).
- ==`NOT IN` khi tập con có `NULL`== → trả về rỗng; an toàn hơn khi dùng `NOT EXISTS`.
- ==Quên `DISTINCT`== khi cần đếm giá trị khác nhau.
- ==`TOP` thiếu `ORDER BY`== hoặc dùng `TOP 1` khi đề cần mọi nhóm đồng hạng (`TOP (1) WITH TIES`).
- ==`UPDATE`/`DELETE` thiếu `WHERE`== → sửa/xóa toàn bảng.
- ==So sánh `NULL` bằng `=`== → luôn sai, phải dùng `IS NULL` / `IS NOT NULL`.

### Checklist tự kiểm trước khi nộp

- [ ] Viết được khung câu `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ...` đúng thứ tự?
- [ ] Biết phân biệt `WHERE` (lọc dòng) và `HAVING` (lọc nhóm)?
- [ ] Cột không bọc hàm tổng hợp đã có trong `GROUP BY` chưa?
- [ ] Dùng `IS NULL` thay cho `= NULL`; `LIKE` đúng vị trí `%`, `_`; `BETWEEN` gồm hai đầu mút?
- [ ] `JOIN` có `ON` rõ ràng, cột trùng tên có bí danh bảng?
- [ ] Câu "mọi đối tượng kể cả chưa có" đã dùng `LEFT JOIN` + `COUNT(cột phải)`?
- [ ] Câu "tất cả" dùng đúng mẫu (đếm bằng tổng hoặc `NOT EXISTS` lồng), đã cân nhắc `COUNT(DISTINCT)`?
- [ ] Câu "nhiều nhất / ít nhất" dùng `>= ALL` / `<= ALL` hoặc `TOP (1) WITH TIES` + `ORDER BY`?
- [ ] `UNION`/`INTERSECT`/`EXCEPT`: hai `SELECT` cùng số cột và kiểu tương ứng?
- [ ] `UPDATE`/`DELETE` có `WHERE`; đã chạy thử `SELECT` với cùng điều kiện trước chưa?
