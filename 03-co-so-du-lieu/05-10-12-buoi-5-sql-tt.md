---
title: "Buổi 5 - Ngôn ngữ SQL (tt)"
description: "Ghi chú buổi 5 môn Cơ sở dữ liệu: ngôn ngữ truy vấn SQL (tiếp theo)."
date: 2026-12-10
---

# Buổi 5 - Ngôn ngữ SQL (tt)

- **Ngày**: 10/12/2026
- **Môn**: Cơ sở dữ liệu (IT004.G13.CN2.TTNT)
- **Giảng viên**: Ths. Trần Anh Dũng
- **Nội dung**: Ngôn ngữ SQL (tiếp theo)

## Ngôn ngữ truy vấn dữ liệu SQL

- Là ==ngôn ngữ chuẩn, có cấu trúc== dùng để truy vấn dữ liệu.
- Câu truy vấn tổng quát:

```sql
SELECT [DISTINCT] danh_sách_cột | hàm
FROM danh_sách_các_quan_hệ (hay bảng, table)
[WHERE điều_kiện]
[GROUP BY danh_sách_cột_gom_nhóm]
[HAVING điều_kiện_trên_nhóm]
[ORDER BY cột1 ASC | DESC, cột2 ASC | DESC, ...]
```

Chỉ `SELECT` và `FROM` là ==bắt buộc==, các mệnh đề còn lại tùy chọn:

- `SELECT` - danh sách cột hoặc hàm cần lấy; `DISTINCT` ==loại bỏ giá trị trùng==.
- `FROM` - các quan hệ (bảng) chứa dữ liệu nguồn.
- `WHERE` - lọc **từng dòng** theo điều kiện.
- `GROUP BY` - gom các dòng cùng giá trị thành nhóm.
- `HAVING` - lọc **nhóm** (dùng sau `GROUP BY`, áp điều kiện lên hàm tập hợp).
- `ORDER BY` - sắp xếp kết quả: `ASC` tăng dần (mặc định), `DESC` giảm dần.

### Toán tử trong điều kiện truy vấn

- **Toán tử so sánh**: `=`, `>`, `<`, `>=`, `<=`, `<>` (khác); `BETWEEN`; `IS NULL`, `IS NOT NULL`; `LIKE` (`%`, `_`); `IN`, `NOT IN`; `EXISTS`, `NOT EXISTS`; `SOME`, `ALL`, `ANY`, `>=ALL(...)`, `>=ANY(...)`, ...
- **Toán tử logic**: `AND`, `OR`.
- **Các phép toán**: `+`, `-`, `*`, `/`.
- **Hàm xử lý thời gian**: `DAY()` (ngày), `MONTH()` (tháng), `YEAR()` (năm).

> [!CAUTION]
> ==Đừng viết điều kiện SQL theo kiểu lập trình (C, Python, Java...)==:
>
> - `=` trong SQL là **so sánh bằng** (`WHERE Nuocsx = 'Trung Quoc'`), không phải phép gán - lập trình thường `=` gán, `==` so sánh.
> - `<>` trong SQL là "khác / không bằng" - lập trình dùng `!=`.
> - `AND`, `OR`, `NOT` viết bằng **chữ** - lập trình dùng `&&`, `||`, `!`.
> - So sánh với `NULL` bắt buộc `IS NULL` / `IS NOT NULL` - viết `= NULL` luôn sai, khác `x == null` hay `x is None` trong lập trình.
> - `BETWEEN a AND b` ==gồm cả hai đầu mút== - tương đương `x >= a AND x <= b`.
> - `IN (...)` kiểm tra phần tử trong danh sách giá trị - tương đương `in` của Python hay `includes` của JavaScript.
> - `LIKE` dùng wildcard `%` (0 hoặc nhiều ký tự) và `_` (đúng 1 ký tự) - không phải regex.

### Hàm gom nhóm và phân loại truy vấn

- 5 hàm: `COUNT()`, `SUM()`, `MAX()`, `MIN()`, `AVG()`.
- Phân loại câu truy vấn: theo các phép đại số quan hệ.

## Bài tập: Quản lý đề án công ty

Cho lược đồ CSDL "quản lý đề án công ty":

```
NHANVIEN (MaNV, HoTen, Phai, Luong, NTNS, Ma_NQL, MaPH)
PHONGBAN (MaPH, TenPH, TRPH)
DEAN (MaDA, TenDA, Phong, NamThucHien)
PHANCONG (MaNV, MaDA, ThoiGian)
```

- `NHANVIEN` - PK: <u>MaNV</u>. `Ma_NQL` là mã người quản lý trực tiếp (trỏ lại chính `NHANVIEN`), `MaPH` là phòng ban công tác (FK → `PHONGBAN`).
- `PHONGBAN` - PK: <u>MaPH</u>. `TRPH` là mã trưởng phòng (FK → `NHANVIEN`).
- `DEAN` - PK: <u>MaDA</u>. `Phong` là mã phòng chủ trì đề án (FK → `PHONGBAN`), `NamThucHien` là năm thực hiện.
- `PHANCONG` - PK: <u>MaNV, MaDA</u> - cả hai cột đều là FK. `ThoiGian` là số giờ nhân viên tham gia đề án.

> [!NOTE]
> Ánh xạ sang đại số quan hệ: `WHERE` tương ứng ==phép chọn== $\sigma$ (lọc dòng), danh sách cột sau `SELECT` tương ứng ==phép chiếu== $\pi$ (lọc cột). Đề bài ghi "(phép chọn)" / "(phép chiếu)" là nói câu truy vấn cần dùng phép nào.

### `=`, `BETWEEN`, `ORDER BY`, `IS NULL`

**Câu 1:** Danh sách các nhân viên sinh trong khoảng từ năm 1978 đến 1983? Hiển thị mã nhân viên, họ tên.
*Phép chọn (`>=`, `<=`) + phép chiếu.*

```sql
SELECT MaNV, HoTen FROM NhanVien
WHERE Year(NTNS) >= 1978 AND Year(NTNS) <= 1983;
```

**Câu 2:** Danh sách các nhân viên sinh trong khoảng từ năm 1978 đến 1983? Sắp xếp theo mức lương giảm dần.
*Phép chọn dùng `BETWEEN` + `ORDER BY` sắp xếp kết quả.*

```sql
SELECT * FROM NhanVien
WHERE Year(NTNS) BETWEEN 1978 AND 1983
ORDER BY Luong DESC;
```

**Câu 3:** Cho biết những nhân viên không có người quản lý trực tiếp?
*Phép chọn dùng `IS NULL` + phép chiếu.*

```sql
SELECT MaNV, HoTen, NTNS, Ma_NQL FROM NhanVien
WHERE Ma_NQL IS NULL;
```

### So sánh `LIKE`

`%` ==thay thế một chuỗi ký tự== (dài bất kỳ), `_` ==thay thế đúng 1 ký tự== bất kỳ.

**Câu 4:** Liệt kê mã nhân viên, ngày tháng năm sinh, mức lương của nhân viên có tên "Nguyễn Tường Linh"?
*Phép chọn so sánh bằng chuỗi + phép chiếu.*

```sql
SELECT MaNV, NTNS, Luong FROM NhanVien
WHERE HoTen = 'Nguyễn Tường Linh';
```

**Câu 5:** Tìm những nhân viên có họ Nguyễn.
*Phép chọn dùng `LIKE`.*

```sql
SELECT * FROM NhanVien WHERE HoTen LIKE 'Nguyễn %';
```

**Câu 6:** Tìm những nhân viên có tên Lan.
*Phép chọn + phép chiếu.*

```sql
SELECT MaNV, HoTen FROM NhanVien WHERE HoTen LIKE '% Lan';
```

**Câu 7:** Tìm những nhân viên có tên lót là "Văn".
*Phép chọn + phép chiếu.*

```sql
SELECT MaNV, HoTen FROM NhanVien WHERE HoTen LIKE '% Văn %';
```

**Câu 8:** Tìm những nhân viên có tên 'Nguyễn La_' (ví dụ Lam, Lan).
*Phép chọn dùng `LIKE` với `_`.*

```sql
SELECT * FROM NhanVien WHERE HoTen LIKE 'Nguyễn La_';
```

> [!TIP]
> Vị trí của `%` / `_` quyết định ý nghĩa: `'Nguyễn %'` bắt đầu bằng (họ Nguyễn), `'% Lan'` kết thúc bằng (tên Lan), `'% Văn %'` chứa ở giữa (tên lót Văn). Khoảng trắng trong pattern cũng phải khớp - `'Nguyễn %'` không khớp chuỗi `"Nguyễn"` trần.

### So sánh `IN`, `IS NOT NULL`

**Câu 9:** Cho biết những nhân viên có người quản lý trực tiếp? Hiển thị mã nhân viên, họ tên, mã người quản lý.
*Phép chọn dùng `IS NOT NULL` + phép chiếu.*

```sql
SELECT MaNV, HoTen, Ma_NQL FROM NhanVien
WHERE Ma_NQL IS NOT NULL;
```

**Câu 10:** Cho biết họ tên nhân viên thuộc phòng 'NC' hoặc 'DH'?
*Phép chọn dùng `IN` - so sánh với ==tập giá trị cụ thể== + phép chiếu.*

```sql
SELECT DISTINCT HoTen FROM NhanVien
WHERE MaPH IN ('NC', 'DH');
```

**Câu 11:** Cho biết họ tên nhân viên thuộc phòng 'NC' hoặc phòng 'DH'?
*Phép chọn dùng `IN` - so sánh với ==tập giá trị lấy từ câu `SELECT` khác== (truy vấn lồng).*

```sql
SELECT HoTen FROM NhanVien
WHERE MaPH IN (SELECT MaPH FROM PHONGBAN
               WHERE MaPH = 'NC' OR MaPH = 'DH');
```

> [!NOTE]
> Câu 10 và 11 ra cùng kết quả nhưng `IN` nhận 2 loại đối số: **danh sách literal** `IN ('NC','DH')` hoặc **truy vấn con** `IN (SELECT ...)` - truy vấn con phải trả về ==đúng 1 cột== cùng kiểu với cột so sánh.
