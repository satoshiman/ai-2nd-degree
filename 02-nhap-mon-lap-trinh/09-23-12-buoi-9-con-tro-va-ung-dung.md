---
title: "Buổi 9 - Con trỏ và ứng dụng"
description: "Ghi chú buổi 9 môn Nhập môn Lập trình về con trỏ và ứng dụng."
date: 2026-12-23
---

# Buổi 9 - Con trỏ và ứng dụng

## Xem chương trình sau

```cpp
#include <iostream>
using namespace std;

int main()
{
    char c = 'F';
    int x = 10;
    double y = 1.8;

    return 0;
}
```

Các biến `c`, `x`, `y` được quản lý như thế nào?

## Vùng nhớ RAM (Random Access Memory)

- RAM là vùng nhớ được sử dụng để lưu trữ các dữ liệu và chương trình đang hoạt động trong thời gian thực.
- Trong RAM có nhiều `cell`, mỗi `cell` trong RAM có một ==địa chỉ== duy nhất để truy cập vào `cell` đó.
- Vùng nhớ RAM dùng để lưu trữ dữ liệu và dữ liệu có thể được truy cập bất kỳ vị trí nào trong RAM một cách ngẫu nhiên và ==nhanh chóng==. Tức là có thể truy cập vào bất kỳ `cell` nào trong RAM một cách nhanh chóng.
- Nhưng, RAM là vùng nhớ tạm thời, tức là dữ liệu chỉ tồn tại trong khi máy tính đang hoạt động và bị xóa khi máy tính tắt.

Mỗi `cell` lưu trữ 1 byte và được xác định bằng một địa chỉ duy nhất:

| Địa chỉ | `cell` |
|---|---|
| `0xf919a0` | 1 byte |
| `0xf919a1` |  |
| `0xf919a2` |  |
| `0xf919a3` |  |
| `0xf919a4` |  |
| `0xf919a5` |  |
| `0xf919a6` |  |
| `0xf919a7` |  |
| `0xf919a8` |  |
| `0xf919a9` |  |
| `0xf919aa` |  |
| `0xf919ab` |  |
| `0xf919ac` |  |
| ...... | ...... |

### Biến và vùng nhớ RAM

Với đoạn chương trình ở trên, các biến `c`, `x`, `y` được lưu trong RAM như sau:

| Biến | Kiểu | Giá trị | Địa chỉ bắt đầu | Vùng nhớ chiếm |
|---|---|---|---|---|
| `c` | `char` | `'F'` | `0xf919a1` | 1 byte (`0xf919a1`) |
| `x` | `int` | `10` | `0xf919a2` | 4 byte (`0xf919a2` đến `0xf919a5`) |
| `y` | `double` | `1.8` | `0xf919a6` | 8 byte (`0xf919a6` đến `0xf919ad`) |

Địa chỉ của một biến là địa chỉ của byte đầu tiên trong vùng nhớ của biến đó.

## Toán tử `&`

- Toán tử `&` dùng để lấy địa chỉ của biến.
- Phương pháp dùng:

```cpp
&tên_biến
```

Minh họa: biến `x` lưu giá trị `value` tại địa chỉ `0xb369`.

## Toán tử `*`

- Toán tử `*` được sử dụng để truy cập vào giá trị mà một con trỏ đang trỏ đến.
- (Toán tử `*` dùng để truy cập giá trị mà một địa chỉ đang quản lý.)
- Phương pháp dùng:

```cpp
*địa_chỉ_biến
```

## Con trỏ (Pointer)

- Con trỏ là một ==kiểu dữ liệu đặc biệt== dùng để lưu địa chỉ trong bộ nhớ.
- Con trỏ cho phép truy cập và thay đổi dữ liệu của biến được quản lý bởi một địa chỉ.
- Sử dụng con trỏ thì cần cẩn thận và chắc chắn sử dụng chính xác để tránh các vấn đề liên quan đến quản lý bộ nhớ.

### Khai báo con trỏ

```cpp
Kiểu_Dữ_Liệu* ten_con_tro;
```

Trong đó:

- `Kiểu_Dữ_Liệu` là kiểu dữ liệu của biến mà con trỏ sẽ trỏ tới. Ví dụ: `int`, `float`, `char`, `double`... hoặc kiểu dữ liệu khác.
- `*` gọi là toán tử con trỏ, đặt sau kiểu dữ liệu để khai báo là một con trỏ.
- `ten_con_tro` tên của con trỏ.

Ví dụ khai báo con trỏ:

```cpp
int* iP;
float* fP;

int *p1, *p2, *p3;

SinhVien* pSV;
ToaDo* pTD;
```

Khi khai báo nhiều con trỏ trên cùng một dòng, mỗi tên con trỏ đều cần dấu `*` riêng.

### Con trỏ có giá trị NULL

- Khi khai báo kiểu con trỏ và không gán giá trị địa chỉ nào hết thì con trỏ đó ==chưa khởi tạo==.
- Nếu gán giá trị `NULL`/`nullptr` cho con trỏ thì gọi là con trỏ NULL, sẽ không trỏ vào địa chỉ của biến nào cả.

Ví dụ:

```cpp
int* p1;          // Con trỏ chưa khởi tạo
int* p2 = NULL;   // Con trỏ NULL

int n = 36;
int* p3 = &n;     // Con trỏ có địa chỉ
```

Trong hình minh họa, `p2` lưu giá trị `NULL`, còn `p3` lưu địa chỉ `0xf123` của biến `n` (có giá trị `36`) nên `p3` trỏ tới `n`.

> [!NOTE]
> Phải khai báo con trỏ `NULL` nếu chưa gán giá trị gì để phân biệt con trỏ có trỏ đến giá trị hay không.
> Trên giấy dùng `NULL`, khi viết code thực tế dùng `nullptr`.

## Tính kích thước bằng `sizeof()`

Để xác định kích thước của kiểu dữ liệu hoặc biến thì dùng `sizeof()`. Đơn vị: ==byte==.

Cú pháp:

```cpp
sizeof(kiểu_dữ_liệu)
sizeof ten_bien
```

Ví dụ:

```cpp
double x = 9.6;
double* p;

cout << sizeof(int) << endl;     // 4
cout << sizeof(double) << endl;  // 8
cout << sizeof x << endl;        // 8
cout << sizeof p << endl;        // 4
```

Kích thước của một con trỏ trong C++ có thể khác nhau trên các nền tảng và trình biên dịch khác nhau: 32-bit (4 byte), 64-bit (8 byte).

## Khái niệm cấp phát bộ nhớ

### Cấp phát bộ nhớ tĩnh (Static Memory Allocation)

- Được thực hiện bằng cách khai báo mảng hoặc biến với kích thước cụ thể tại thời điểm biên dịch.
- Các biến và mảng được cấp phát bộ nhớ tĩnh ==tồn tại== trong suốt thời gian chạy chương trình và không thay đổi kích thước khi chạy.

### Cấp phát động (Dynamic Memory Allocation)

- Cho phép cấp phát bộ nhớ trong quá trình chạy chương trình và giải phóng bộ nhớ khi không cần sử dụng nữa.

Môn học chỉ học C++ nên chỉ dùng `new` để cấp phát và `delete` để thu hồi/giải phóng:

| Ngôn ngữ | Cấp phát | Thu hồi – Giải phóng |
|---|---|---|
| **C++** | `new` | `delete` |

Ví dụ cấp phát bộ nhớ cho một số nguyên bằng `new` và kiểm tra kết quả cấp phát:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int* p = new int;

    if (p == NULL)
    {
        cout << "Cap phat khong thanh cong" << endl;
    }

    return 0;
}
```

Con trỏ `p` tại địa chỉ `0xb369` lưu địa chỉ `0xf123`, là vùng nhớ do `new int` cấp phát.

Cấp phát vừa đồng thời gán giá trị khởi tạo:

```cpp
int* p = new int(6789);
```

### Thu hồi – Giải phóng bộ nhớ

- Dùng toán tử `delete` để thu hồi vùng nhớ.
- Sau khi thu hồi vùng nhớ bằng `delete` thì con trỏ vẫn trỏ đến vùng nhớ đó.
- Có thể gọi tham chiếu nhưng kết quả không lường trước được.
- Đây là hiện tượng ==lạc con trỏ (Dangling Pointer)==.

Ví dụ:

```cpp
int main()
{
    int* p = new int(6789);
    cout << "truoc thu hoi:" << endl;

    cout << p << endl;
    cout << *p << endl;

    delete p;
    cout << "sau thu hoi:" << endl;
    cout << p << endl;
    cout << *p << endl;

    return 0;
}
```

> [!NOTE]
> Sau khi `delete p` phải gán `p = nullptr` ngay. `delete` chỉ thu hồi vùng nhớ mà con trỏ đang trỏ tới, chứ không tự thay đổi giá trị của `p` nên `p` trở thành con trỏ lạc (Dangling Pointer). Gán `p = nullptr` giúp phân biệt được con trỏ không còn trỏ tới dữ liệu hợp lệ, tránh truy xuất vào vùng nhớ đã giải phóng và tránh `delete` lần hai trên cùng một vùng nhớ.

## Con trỏ và mảng 1 chiều

> [!NOTE]
> **Ôn thi:** Con trỏ trong mảng 1 chiều có thi (cơ bản); con trỏ trong mảng 2 chiều không thi.

### Các địa chỉ trong mảng 1 chiều

```cpp
int a[] = {5, 3, 7, 5, 9, 1};
cout << "Dia chi mang: " << a << endl;
for (int i = 0; i < 6; i++)
{
    cout << i << "  " << &a[i] << endl;
}

double b[] = {5.1, 3.6, 7.9, 5.3, 9.3, 1.9};
cout << "Dia chi mang: " << b << endl;
for (int i = 0; i < 6; i++)
{
    cout << i << "  " << &b[i] << endl;
}
```

Kết quả in ra:

```text
Dia chi mang: 0x61fea0
0  0x61fea0
1  0x61fea4
2  0x61fea8
3  0x61feac
4  0x61feb0
5  0x61feb4

Dia chi mang: 0x61fe70
0  0x61fe70
1  0x61fe78
2  0x61fe80
3  0x61fe88
4  0x61fe90
5  0x61fe98
```

- In tên mảng `a` (hay `b`) ra ==địa chỉ của phần tử đầu tiên== `&a[0]` (hay `&b[0]`).
- Các phần tử nằm liên tiếp trong bộ nhớ, địa chỉ của mỗi phần tử cách nhau đúng kích thước của kiểu phần tử: mảng `int` cách nhau 4 byte, mảng `double` cách nhau 8 byte.

### Phép cộng và trừ con trỏ với số nguyên

```cpp
int a[] = {5, 3, 7, 5, 9, 1};
```

Cho `p = &a[1]`:

| `index` | Địa chỉ | Giá trị | Con trỏ tương ứng |
|---|---|---|---|
| 0 | `0x61fea0` | 5 | `p - 1` |
| 1 | `0x61fea4` | 3 | `p = &a[1]` |
| 2 | `0x61fea8` | 7 | `p + 1` |
| 3 | `0x61feac` | 5 | `p + 2` |
| 4 | `0x61feb0` | 9 | `p + 3` |
| 5 | `0x61feb4` | 1 | `p + 4` |

Khi con trỏ cộng/trừ với một số nguyên, địa chỉ của con trỏ sẽ tăng/giảm lên một số lượng bộ nhớ tương ứng với ==số nguyên nhân với kích thước của kiểu dữ liệu mà con trỏ đang trỏ tới==. Ví dụ, `p` đang trỏ tới `int` nên `p + 1` tăng địa chỉ thêm 4 byte, tới `&a[2]`.

### Cấp phát bộ nhớ cho mảng 1 chiều

```cpp
Kiểu_Dữ_Liệu* ten_mang = new Kiểu_Dữ_Liệu[kích_thước];
```

Ví dụ:

```cpp
int main()
{
    int* a = new int[100];
    int n = 0;

    khoiTao(a, n);
    xuat(a, n);
    return 0;
}
```

### Thu hồi bộ nhớ cho mảng 1 chiều

```cpp
delete[] ten_mang;
```

Mảng được cấp phát bằng `new[...]` thì thu hồi bằng `delete[]`.
