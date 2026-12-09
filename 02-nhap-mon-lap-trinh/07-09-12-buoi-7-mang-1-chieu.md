---
title: "Buổi 7 - Mảng 1 chiều và Chuỗi ký tự"
description: "Ghi chú buổi 7 môn Nhập môn Lập trình: mảng 1 chiều (khai báo, khởi tạo, các thao tác) và chuỗi ký tự C-style (khai báo, nhập xuất, thư viện string.h)."
date: 2026-12-09
---

# Buổi 7 - Mảng 1 chiều và Chuỗi ký tự

- **Ngày**: 09/12/2026
- **Môn**: Nhập môn Lập trình (IT001.G13.CN2.TTNT)
- **Giảng viên**: Phạm Thế Sơn

## Nội dung

1. Ý tưởng
2. Khái niệm và cú pháp
3. Các thao tác xử lý mảng
4. Chuỗi ký tự (String)

## Ý tưởng

- **Vấn đề 1**: muốn lưu trữ 5 giá trị cân nặng → khai báo 5 biến. Đánh giá: thủ công, chỉ tạm thời giải quyết được vấn đề.
- **Vấn đề 2**: muốn lưu trữ 50 giá trị cân nặng → ==không thể khai báo 50 biến== → cần một cấu trúc lưu trữ khả thi hơn: **mảng**.

## Khái niệm mảng 1 chiều

**Mảng (Array)**

- Mảng 1 chiều là một ==cấu trúc dữ liệu== cho phép lưu trữ một tập hợp các phần tử ==cùng kiểu dữ liệu== trong một ==vùng nhớ liên tiếp==*.
- Mỗi phần tử trong mảng được truy cấp thông qua ==một chỉ số (index)== là một số ==nguyên không âm==, bắt đầu từ ==0== đến ==kích thước mảng - 1==.

Ví dụ mảng số nguyên `int`:

| index | 0  | 1  | 2  | 3  | 4  | 5  | 6  | ... | n - 1 |
|-------|----|----|----|----|----|----|----|-----|-------|
| value | 10 | 98 | 75 | 26 | 79 | 50 | 35 | ... | 79    |

Ví dụ mảng số thực `float`:

| index | 0   | 1   | 2   | 3   | 4   | 5   | 6   | ... | n - 1 |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|-------|
| value | 8.9 | 7.5 | 5.6 | 9.1 | 7.9 | 8.8 | 9.5 | ... | 7.6   |

*\* Vùng nhớ liên tiếp sẽ được nhắc lại, giải thích tại bài học về con trỏ (pointer).*

## Cú pháp khai báo

```cpp
kiểu_dữ_liệu tên_mảng[kích_thước];
```

- `kiểu_dữ_liệu`: kiểu dữ liệu của các phần tử trong mảng, có thể là `int`, `float`, `double`, `char`... hay kiểu khác.
- `tên_mảng`: tên dùng để quản lý mảng.
- `kích_thước`: số lượng phần tử mảng có thể chứa, nên đặt tên bằng `#define` hoặc hằng số.

Minh họa khai báo:

```cpp
#include <iostream>
using namespace std;
#define SIZE 500

int main()
{
    int a[5];
    float b[100];
    int arr[SIZE];
    return 0;
}
```

| index | 0 | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|---|
| value | 0 | 0 | 0 | 0 | 0 |

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | ... | 99 |
|-------|---|---|---|---|---|---|---|-----|----|
| value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0  |

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | ... | 499 |
|-------|---|---|---|---|---|---|---|-----|-----|
| value | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0   |

> [!CAUTION]
> Trên slide minh họa giá trị 0, nhưng thực tế mảng khai báo trong hàm mà ==không khởi tạo sẽ chứa giá trị rác== (garbage). Muốn toàn 0 phải viết `int a[5] = {0};` hoặc `int a[5] = {};`.

> [!NOTE]
> **Sau khi khai báo không thay đổi được kích thước**: mảng tĩnh `int a[5]` có kích thước cố định, vùng nhớ cấp phát liên tiếp một lần, không mở rộng hay thu nhỏ được.
>
> - Đổi `n` trong các hàm `nhap`/`xuat` chỉ là đổi ==số phần tử đang dùng==, kích thước khai báo vẫn không đổi. Đây là lý do mọi hàm đều phải truyền kèm `n`.
> - Muốn mảng đổi kích thước thật: dùng `vector<int>` của STL (học sau) hoặc cấp phát động bằng con trỏ `new`/`delete` (gặp ở bài con trỏ).

## Khởi tạo mảng

Vừa khai báo vừa khởi tạo giá trị:

```cpp
int a[5] = {36, 26, 79, 59, 66};
float b[100] = {3.6, 2.6, 7.9, 5.9, 6.6};
int arr[SIZE] = {36, 26, 79, 59, 66};
float c[] = {3.6, 2.6, 7.9, 5.9, 6.6};
```

- ==Phần tử không được liệt kê trong danh sách khởi tạo sẽ nhận giá trị 0== (`b[5]` đến `b[99]` đều bằng 0).
- Có thể ==bỏ trống kích thước `[]`== khi khởi tạo đủ, trình biên dịch tự suy ra (`float c[]` → 5 phần tử).

| index | 0  | 1  | 2  | 3  | 4  |
|-------|----|----|----|----|----|
| value | 36 | 26 | 79 | 59 | 66 |

| index | 0   | 1   | 2   | 3   | 4   | 5 | 6 | ... | 99 |
|-------|-----|-----|-----|-----|-----|---|---|-----|----|
| value | 3.6 | 2.6 | 7.9 | 5.9 | 6.6 | 0 | 0 | ... | 0  |

## Chỉ số (index)

- Chỉ số mảng là một giá trị nguyên ==bắt đầu từ 0== cho phần tử đầu tiên.
- Chỉ số phần tử cuối cùng là ==Size - 1==, với `Size` là kích thước mảng.

| index | 0  | 1  | 2  | 3  | 4  | 5  | 6  | ... | Size - 1 |
|-------|----|----|----|----|----|----|----|-----|----------|
| value | 10 | 98 | 75 | 26 | 79 | 50 | 35 | ... | 79       |

## Truy xuất và cập nhật phần tử

Lấy giá trị: `tên_mảng[index]`

```cpp
float b[100] = {3.6, 2.6, 7.9, 5.9, 6.6};
cout << b[0] << endl;   // 3.6
cout << b[2] << endl;   // 7.9
cout << b[4] << endl;   // 6.6
cout << b[5] << endl;   // 0 (chưa liệt kê nên = 0)
```

Cập nhật giá trị: `tên_mảng[index] = giá_trị_mới;`

```cpp
b[0] = 6.3;
b[2] = 9.7;
b[4] = 5.5;
b[5] = 9.1;
```

| index | 0   | 1   | 2   | 3   | 4   | 5   | 6 | ... | 99 |
|-------|-----|-----|-----|-----|-----|-----|---|-----|----|
| value | 6.3 | 2.6 | 9.7 | 5.9 | 5.5 | 9.1 | 0 | ... | 0  |

## Các thao tác xử lý mảng

### In mảng

Không dùng hàm:

```cpp
int a[10] = {36, 26, 79, 59, 66};
int n = 5;
for (int i = 0; i < 5; i++)
{
    cout << a[i] << " ";
}
```

Xây dựng hàm in mảng:

```cpp
void xuat(int a[], int n)
{
    for (int i = 0; i < n; i++)
    {
        cout << a[i] << " ";
    }
}
```

> [!NOTE]
> Truyền mảng vào hàm viết `int a[]` (không ghi kích thước), luôn truyền kèm `n` là ==số phần tử đang dùng== (không phải kích thước khai báo).
>
> - Bản thân mảng ==đã là tham chiếu== (hàm thao tác trực tiếp trên mảng gốc, thay đổi bên trong hàm ảnh hưởng bên ngoài) nên ==không thể khai báo tham số mảng kèm `&`==: `int& a[]` là sai cú pháp. Tham chiếu `&` chỉ đi kèm `n` (và các biến kết quả) vì `n` cần thay đổi ra bên ngoài.

### Nhập mảng

Theo phương pháp thủ công:

```cpp
void nhap(int a[], int& n)
{
    cout << "Nhap so phan tu: ";
    cin >> n;
    for (int i = 0; i < n; i++)
    {
        cout << "\tNhap a[" << i << "] = ";
        cin >> a[i];
    }
}
```

- `n` truyền ==tham chiếu `int&`== vì hàm thay đổi số phần tử, `main` cần nhận lại giá trị mới.

Theo phương pháp tự động (random):

```cpp
void nhapTD(int a[], int& n)
{
    n = 5 + rand() % 6;              // số phần tử trong [5;10]
    for (int i = 0; i < n; i++)
    {
        a[i] = -5 + rand() % 11;     // giá trị trong [-5;5]
    }
}

int main()
{
    srand(time(0));                  // khởi tạo seed cho rand()
    int a[100];
    int n = 0;
    nhapTD(a, n);
    xuat(a, n);
    return 0;
}
```

> [!TIP]
> Công thức random trong đoạn `[a; b]`: ==`a + rand() % (b - a + 1)`==.

### Tìm kiếm

Yêu cầu: hàm kiểm tra một giá trị có trong mảng hay không.

- Input: mảng `int a[]`, số lượng `int n`, giá trị cần tìm `int value`
- Output: `true`/`false` → kiểu trả về `bool`

```cpp
bool tim(int a[], int n, int value)
{
    for (int i = 0; i < n; i++)
    {
        if (a[i] == value)
            return true;
    }
    return false;
}
```

==Gặp phần tử thỏa điều kiện thì return ngay==, không cần duyệt hết mảng.

### Kỹ thuật đếm

Yêu cầu: đếm các giá trị lẻ có trong mảng.

- Input: `int a[]`, `int n` → Output: số lượng phần tử lẻ → `return int`

```cpp
int demLe(int a[], int n)
{
    int dem = 0;
    for (int i = 0; i < n; i++)
    {
        if (a[i] % 2 == 1)   // số âm?
            dem++;
    }
    return dem;
}
```

> [!WARNING]
> `a[i] % 2 == 1` ==sai với số lẻ âm== (`-3 % 2` cho kết quả `-1`). Điều kiện đúng cho mọi số lẻ: `a[i] % 2 != 0`.

Pattern chung: `dem = 0` → duyệt mảng → `if (điều_kiện) dem++` → `return dem`.

### Tìm giá trị lớn nhất / nhỏ nhất

```cpp
int gtMax(int a[], int n)
{
    int m = a[0];
    for (int i = 1; i < n; i++)
    {
        if (a[i] > m)
            m = a[i];
    }
    return m;
}
```

- ==Khởi tạo `m = a[0]`== và duyệt từ `i = 1`.
- Tìm nhỏ nhất tương tự, đổi `>` thành `<`.
- Mở rộng: tìm giá trị lẻ nhỏ nhất.

### Tính tổng

```cpp
int tinhTong(int a[], int n)
{
    int t = 0;
    for (int i = 0; i < n; i++)
    {
        t += a[i];
    }
    return t;
}
```

### Xét tính chất

Kiểm tra mảng toàn dương:

```cpp
bool ktToanDuong(int a[], int n)
{
    for (int i = 0; i < n; i++)
    {
        if (a[i] < 0)
            return false;
    }
    return true;
}
```

- Kiểu ==phản ví dụ==: chỉ cần một phần tử vi phạm là `false` ngay; duyệt hết không vi phạm mới `true`.

Kiểm tra mảng đối xứng (so sánh cặp `a[i]` và `a[n - 1 - i]`):

```cpp
bool ktDoiXung(int a[], int n)
{
    for (int i = 0; i < n / 2; i++)
    {
        if (a[i] != a[n - 1 - i])
            return false;
    }
    return true;
}
```

| index | 0  | 1  | 2  | 3  | 4  |
|-------|----|----|----|----|----|
| value | 36 | 26 | 79 | 26 | 36 |

`n = 5` → ==đối xứng== (`a[0]=a[4]`, `a[1]=a[3]`).

| index | 0  | 1  | 2  | 3  | 4  |
|-------|----|----|----|----|----|
| value | 36 | 16 | 79 | 26 | 36 |

`n = 5` → ==không đối xứng== (`a[1] ≠ a[3]`).

### Thao tác nâng cao

Trả về **nhiều kết quả** bằng tham chiếu - tìm đồng thời min và max:

- Output: giá trị min → `return int`, giá trị max → ==tham chiếu `int&`==
- Ví dụ: `[1, 3, -3, 7, -8, 9, 5, -6]` → min `-8`, max `9`

```cpp
int timMin(int a[], int n, int& ma)
{
    int mi = a[0];
    ma = a[0];
    for (int i = 1; i < n; i++)
    {
        if (a[i] < mi) mi = a[i];
        if (a[i] > ma) ma = a[i];
    }
    return mi;
}
```

Trả về **một mảng kết quả** - tìm các giá trị dương:

- Hàm không `return` được mảng → truyền thêm ==mảng kết quả `kq[]` và số lượng `int& m`==
- Ví dụ: `[1, 3, -3, 7, -8, 9, 5, -6]` → `[1, 3, 7, 9, 5]`

```cpp
void timDuong(int a[], int n, int kq[], int& m)
{
    m = 0;
    for (int i = 0; i < n; i++)
    {
        if (a[i] > 0)
        {
            kq[m] = a[i];
            m++;
        }
    }
}
```

## Bài tập mảng 1 chiều

Viết **hàm** thực hiện các chức năng trên mảng 1 chiều:

1. Tạo mảng gồm `n` phần tử ngẫu nhiên, số lượng trong [8;15], giá trị phần tử không trùng nhau và thuộc [-369;369].
2. Tạo mảng đối xứng theo phương pháp tự động, số lượng [8;15], giá trị mảng [-51;78].
3. Tạo mảng số thực gồm các giá trị: `0.8, 5.6, 9.1, 7.3, 10, 5.9, 7.2, 9.3, 8.0, 8.7`
4. In mảng ra màn hình.
5. Kiểm tra mảng có đối xứng.
6. Kiểm tra mảng có tăng dần.
7. Kiểm tra một mảng có phải là mảng con của một mảng khác.
8. Kiểm tra trong mảng có chứa số nguyên tố, số chính phương.
9. Tìm một giá trị có trong mảng.
10. Tìm các số nguyên tố có trong mảng.
11. Tìm các số chính phương có trong mảng.
12. Tìm số lần xuất hiện của một phần tử trong mảng.
13. Đếm số lần xuất hiện của một phần tử `x` bất kỳ.
14. Trả về các số âm trong mảng.
15. Tìm các số dương trong mảng và tính tổng của chúng.
16. Đảo ngược các phần tử trong mảng.
17. Tìm tất cả các cặp phần tử có tổng bằng một số nguyên `K` cho trước.
18. Tìm phần tử có giá trị lớn thứ 2 và nhỏ thứ 2 trong mảng.
19. In ra các cặp phần tử có giá trị đảo ngược nhau.

## Chuỗi ký tự (String)

### Khái niệm

**Mảng ký tự - C-style strings**

- `char` là kiểu ==chỉ lưu trữ 1 ký tự==.
- Trong C, một chuỗi là một ==mảng ký tự== kết thúc bằng ký tự ==`'\0'` (null terminator)==.
- Chuỗi bản chất vẫn là mảng 1 chiều: cùng kiểu `char`, vùng nhớ liên tiếp, truy cập qua index, truyền vào hàm đã là tham chiếu.

> [!NOTE]
> Phạm vi buổi học ==chỉ dùng C-style string== (mảng `char` + `'\0'`), ==không dùng kiểu `string`== (`std::string`) của C++.

### Khai báo - khởi tạo

```cpp
char tên[kích_thước];
```

```cpp
char s1[100];
char s2[20] = {'T', 'h', 'u', ' ', 'D', 'u', 'c', '\0'};
char s3[] = {'T', 'h', 'u', ' ', 'D', 'u', 'c', '\0'};
char s4[20] = "Thu Duc";
```

- Chuỗi literal `"Thu Duc"` ==tự động thêm `'\0'`== ở cuối, không cần viết tay.
- Kích thước khai báo phải ==đủ chứa cả `'\0'`==: chuỗi "Thu Duc" 7 ký tự cần mảng ≥ 8 ô.

### Xuất chuỗi

```cpp
char str[20] = {'T', 'h', 'u', ' ', 'D', 'u', 'c', '\0'};
printf("%s", str);
puts(str);
cout << str << endl;
```

### Nhập chuỗi

```cpp
char str[100];
fgets(str, sizeof(str), stdin);
```

> [!WARNING]
> `gets(str)` ==không nên dùng== vì có thể gây lỗi tràn bộ đệm (buffer overflow). Dùng `fgets` với giới hạn `sizeof(str)`.

### Thư viện `string.h`

| Hàm | Tác dụng |
|-----|----------|
| `strlen(s)` | Trả về độ dài chuỗi `s` |
| `strcpy(s1, s2)` | Sao chép chuỗi `s2` vào `s1` |
| `strncpy(s1, s2, n)` | Sao chép `n` ký tự từ `s2` vào `s1` |
| `strcat(s1, s2)` | Nối `s2` vào cuối `s1` |
| `strncat(s1, s2, n)` | Nối `n` ký tự từ `s2` vào cuối `s1` |
| `strcmp(s1, s2)` | So sánh 2 chuỗi: `0` nếu giống nhau, âm nếu `s1 < s2`, dương nếu `s1 > s2` |
| `strncmp(s1, s2, n)` | So sánh `n` ký tự đầu tiên của 2 chuỗi |
| `strdup(s)` | Sao chép chuỗi `s`, trả về con trỏ đến bản sao |
| `strchr(s, c)` | Con trỏ đến lần xuất hiện đầu tiên của `c` trong `s`, `NULL` nếu không có |
| `strrchr(s, c)` | Con trỏ đến lần xuất hiện cuối cùng của `c` trong `s`, `NULL` nếu không có |
| `strstr(s1, s2)` | Con trỏ đến lần xuất hiện đầu tiên của `s2` trong `s1`, `NULL` nếu không có |
| `strtok(s, delimiters)` | Phân tách `s` thành các token dựa trên `delimiters` |
| `strspn(s1, s2)` | Số ký tự liên tiếp đầu tiên của `s1` có xuất hiện trong `s2` |
| `strcspn(s1, s2)` | Số ký tự liên tiếp đầu tiên của `s1` không xuất hiện trong `s2` |

Minh họa:

```cpp
char s[] = "Hello";
char s1[100];
char s2[] = " World!";
int n = 5;

int length = strlen(s);          // 5
strcpy(s1, s);                   // s1 = "Hello"
strncpy(s1, s2, n);
s1[n] = '\0';                    // đảm bảo chuỗi kết thúc bằng null
strcat(s, s2);                   // s = "Hello World!"
```

> [!WARNING]
> `strncpy` ==không tự thêm `'\0'`== khi copy đủ `n` ký tự, phải gán `s1[n] = '\0'` thủ công.

### Bảng mã ASCII

- `'A'` = 65 ... `'Z'` = 90
- `'a'` = 97 ... `'z'` = 122
- `'0'` = 48 ... `'9'` = 57
- Khoảng cách hoa - thường: `'a' - 'A' = 32`

### Các thao tác xử lý chuỗi

**Liệt kê ký tự hoa**: input `Ky Thuat Lap Trinh C++` → output `KTLTC`

```cpp
void lietKeHoa(char s[])
{
    for (int i = 0; i < strlen(s); i++)
    {
        if (s[i] >= 'A' && s[i] <= 'Z')
            cout << s[i];
    }
}
```

- Ký tự so sánh trực tiếp với `'A'`, `'Z'` theo bảng ASCII.
- Nâng cao: hàm trả về chuỗi các ký tự hoa (dùng mảng kết quả + `int&` như thao tác nâng cao của mảng).

**Đếm ký tự thường**: input `Ky Thuat Lap Trinh C++` → output `11`

```cpp
int demThuong(char s[])
{
    int dem = 0;
    for (int i = 0; i < strlen(s); i++)
    {
        if (s[i] >= 'a' && s[i] <= 'z')
            dem++;
    }
    return dem;
}
```

**Đếm khoảng trắng**: input `Ky Thuat Lap Trinh C++` → output `4`

```cpp
int demKhoangTrang(char s[])
{
    int dem = 0;
    for (int i = 0; i < strlen(s); i++)
    {
        if (s[i] == ' ')
            dem++;
    }
    return dem;
}
```

**Chuyển ký tự thường thành hoa**: input `Ky Thuat Lap Trinh C++` → output `KY THUAT LAP TRINH C++`

```cpp
void chuyenThuongHoa(char s[])
{
    for (int i = 0; i < strlen(s); i++)
    {
        if (s[i] >= 'a' && s[i] <= 'z')
            s[i] = s[i] - ('a' - 'A');
    }
}
```

Hoặc dùng hàm `toupper()`:

```cpp
void chuyenThuongHoa2(char s[])
{
    for (int i = 0; i < strlen(s); i++)
    {
        s[i] = toupper(s[i]);
    }
}
```

### Bài tập chuỗi

Viết các hàm xử lý chuỗi:

1. In ký tự số có trong chuỗi.
2. Đếm ký tự (hoa, thường, đặc biệt...) trong chuỗi.
3. Đảo ngược chuỗi.
4. Kiểm tra chuỗi có đối xứng.
5. Kiểm tra chuỗi có ký tự đặc biệt.
6. Kiểm tra chuỗi có ký tự số.

## Ôn tập

Phần này gom lại những ý cần **nhớ lâu** của buổi 7 - đọc nhanh trước khi thi rồi tự kiểm bằng flashcard và bài điền khuyết bên dưới.

Chốt về mảng: ==cùng kiểu dữ liệu, vùng nhớ liên tiếp, index chạy từ 0 đến kích thước - 1==; ==kích thước cố định sau khai báo==; và ==mảng truyền hàm đã là tham chiếu, `&` chỉ đi với `n` và biến kết quả==.

Chốt về chuỗi: ==chuỗi C-style = mảng `char` + `'\0'`==; ==nhập chuỗi dùng `fgets`, không dùng `gets`==; và ==ký tự so sánh trực tiếp theo mã ASCII==.

### Flashcards: khái niệm cốt lõi

```flashcard
[
  {"front": "Mảng 1 chiều là gì?", "back": "Cấu trúc dữ liệu lưu tập phần tử **cùng kiểu dữ liệu** trong một **vùng nhớ liên tiếp**, truy cập qua chỉ số nguyên không âm."},
  {"front": "Chỉ số mảng chạy từ mấy đến mấy?", "back": "Từ `0` đến `kích thước - 1`. Mảng `int a[5]` có index hợp lệ 0-4."},
  {"front": "Sau khi khai báo `int a[5]` có đổi kích thước được không?", "back": "**Không** - mảng tĩnh có kích thước cố định. Biến `n` trong các hàm chỉ đổi số phần tử *đang dùng*, kích thước khai báo không đổi. Muốn đổi thật thì dùng `vector` hoặc cấp phát động (bài con trỏ)."},
  {"front": "`float b[100] = {3.6, 2.6, 7.9, 5.9, 6.6};` - các phần tử từ `b[5]` trở đi bằng mấy?", "back": "Bằng **0**. Phần tử không được liệt kê trong danh sách khởi tạo tự nhận giá trị 0. Còn `float c[]` thì tự suy kích thước = 5."},
  {"front": "`int a[5];` không khởi tạo thì các phần tử chứa gì?", "back": "**Giá trị rác** (garbage), không đảm bảo 0. Muốn toàn 0 viết `int a[5] = {0};` hoặc `= {};`."},
  {"front": "Truyền mảng vào hàm viết thế nào? Vì sao không cần `&`?", "back": "`int a[]` kèm `int n` số phần tử đang dùng. Mảng **đã là tham chiếu** (hàm thao tác trên mảng gốc) nên `int& a[]` sai cú pháp. `&` chỉ đi với `n` và biến kết quả."},
  {"front": "Công thức random số nguyên trong đoạn [a; b]?", "back": "`a + rand() % (b - a + 1)`. Nhớ gọi `srand(time(0))` một lần ở `main` trước khi dùng `rand()`."},
  {"front": "Điều kiện kiểm tra số lẻ đúng cho cả số âm?", "back": "`a[i] % 2 != 0`. Viết `== 1` sai với số âm vì `-3 % 2` cho `-1`."},
  {"front": "Kỹ thuật tìm max: khởi tạo và duyệt thế nào?", "back": "`m = a[0]` rồi duyệt từ `i = 1`, gặp `a[i] > m` thì cập nhật `m = a[i]`. Tìm min đổi `>` thành `<`."},
  {"front": "C-style string là gì? Ký tự nào đánh dấu kết thúc?", "back": "Mảng `char` kết thúc bằng `\\0` (null terminator). `char` chỉ lưu 1 ký tự nên chuỗi phải dùng mảng."},
  {"front": "`strlen(\"Hello\")` trả về mấy? Có tính `'\\0'` không?", "back": "**5** - `strlen` đếm các ký tự *trước* `'\\0'`, không tính ký tự kết thúc."},
  {"front": "Nhập chuỗi an toàn dùng hàm nào? Vì sao tránh `gets`?", "back": "`fgets(str, sizeof(str), stdin)`. `gets` không giới hạn số ký tự nhập nên có thể gây **tràn bộ đệm**."},
  {"front": "`strcmp(s1, s2)` trả về gì trong từng trường hợp?", "back": "`0` nếu giống nhau, **âm** nếu `s1 < s2`, **dương** nếu `s1 > s2`."},
  {"front": "`strncpy` cần lưu ý gì so với `strcpy`?", "back": "Copy đúng `n` ký tự và **không tự thêm `\\0`** - phải gán tay `s1[n] = '\\0';` sau khi gọi."},
  {"front": "Mã ASCII của 'A', 'Z', 'a', 'z', '0', '9'?", "back": "'A'=65, 'Z'=90, 'a'=97, 'z'=122, '0'=48, '9'=57. Khoảng cách hoa-thường `'a' - 'A' = 32`."},
  {"front": "Hai cách chuyển ký tự thường thành hoa?", "back": "Cách tay: `s[i] = s[i] - ('a' - 'A')` khi `s[i]` thuộc 'a'-'z'. Cách hàm: `s[i] = toupper(s[i])`."},
  {"front": "Hàm cần trả về *một mảng* kết quả thì viết sao?", "back": "Không `return` được mảng → truyền thêm **mảng kết quả `kq[]` và số lượng `int& m`**. Vd `void timDuong(int a[], int n, int kq[], int& m)`."}
]
```

### Điền khuyết: đọc lại bản tóm tắt

Nhấn vào từng ô trống để lật đáp án, hoặc "Reveal all" để hiện tất cả.

```cloze
Mảng 1 chiều lưu trữ một tập phần tử {{c1::cùng kiểu dữ liệu}} trong một {{c2::vùng nhớ liên tiếp}}. Mỗi phần tử được truy cập qua {{c3::chỉ số (index)}} là số nguyên không âm, bắt đầu từ {{c4::0}} đến {{c5::kích thước - 1}}. Kích thước mảng {{c6::không thay đổi}} được sau khi khai báo.
```

```cloze
Khai báo `float b[100] = {3.6, 2.6, 7.9, 5.9, 6.6};` khởi tạo {{c1::5}} phần tử đầu, {{c2::95}} phần tử còn lại tự bằng {{c3::0}}. Truyền mảng vào hàm viết `int a[]` kèm `n` là {{c4::số phần tử đang dùng}}; mảng đã là {{c5::tham chiếu}} nên không viết `int& a[]`. Hàm `nhap` phải truyền `n` kiểu {{c6::int&}} vì cần mang số phần tử ra ngoài cho `main`.
```

```cloze
Chuỗi C-style là mảng {{c1::char}} kết thúc bằng ký tự {{c2::'\0' (null terminator)}} - literal `"Thu Duc"` tự thêm ký tự này nên cần mảng tối thiểu {{c3::8}} ô. `strlen("Hello")` trả về {{c4::5}}. Nhập chuỗi an toàn dùng {{c5::fgets}}, tránh {{c6::gets}} vì tràn bộ đệm. `strcmp` trả về {{c7::0}} khi hai chuỗi giống nhau. Trong ASCII `'A'` = {{c8::65}}, `'a'` = {{c9::97}}, nên chuyển thường → hoa bằng cách trừ {{c10::32}} (tức `'a' - 'A'`).
```

### Mẫu giải nhanh theo dạng đề

```tabs
[
  {"label": "Tìm kiếm", "content": "**Dạng**: kiểm tra giá trị `x` có trong mảng không → duyệt, **gặp thì return ngay**.\n\n```cpp\nbool tim(int a[], int n, int value)\n{\n    for (int i = 0; i < n; i++)\n        if (a[i] == value) return true;\n    return false;\n}\n```\n\nBiến thể 'đếm số lần xuất hiện': đổi `return true` thành `dem++`, cuối hàm `return dem` (duyệt hết, không return sớm)."},
  {"label": "Đếm", "content": "**Pattern**: `dem = 0` → duyệt → `if (điều_kiện) dem++` → `return dem`.\n\n```cpp\nint demLe(int a[], int n)\n{\n    int dem = 0;\n    for (int i = 0; i < n; i++)\n        if (a[i] % 2 != 0)\n            dem++;\n    return dem;\n}\n```\n\nNhớ `% 2 != 0` chứ không phải `== 1` (bẫy số âm)."},
  {"label": "Max / Min / Tổng", "content": "**Max**: `m = a[0]`, duyệt từ `i = 1`:\n\n```cpp\nif (a[i] > m) m = a[i];\n```\n\n**Min**: đổi `>` thành `<`. **Tổng**: `t = 0` rồi `t += a[i]`.\n\nTìm đồng thời min + max: `return` min, max mang ra bằng `int&`."},
  {"label": "Xét tính chất", "content": "**Kiểu phản ví dụ**: duyệt, gặp phần tử vi phạm thì `return false` ngay; hết vòng lặp mới `return true`.\n\n```cpp\nbool ktToanDuong(int a[], int n)\n{\n    for (int i = 0; i < n; i++)\n        if (a[i] < 0) return false;\n    return true;\n}\n```\n\n**Đối xứng**: so sánh cặp `a[i]` với `a[n - 1 - i]`, chỉ cần duyệt `n / 2` phần tử đầu."},
  {"label": "Trả kết quả", "content": "**Trả 2 giá trị**: `return` một cái, cái còn lại dùng `int&`:\n\n```cpp\nint timMin(int a[], int n, int& ma) // return min, ma = max\n```\n\n**Trả mảng**: không `return` được mảng → thêm tham số `kq[]` + `int& m`:\n\n```cpp\nvoid timDuong(int a[], int n, int kq[], int& m)\n{\n    m = 0;\n    for (int i = 0; i < n; i++)\n        if (a[i] > 0) { kq[m] = a[i]; m++; }\n}\n```"},
  {"label": "Xử lý chuỗi", "content": "Duyệt chuỗi bằng `for (i = 0; i < strlen(s); i++)` (hoặc `s[i] != '\\0'`), so sánh ký tự theo ASCII:\n\n- Hoa: `s[i] >= 'A' && s[i] <= 'Z'`\n- Thường: `'a'`-`'z'`\n- Số: `'0'`-`'9'`\n- Khoảng trắng: `s[i] == ' '`\n\n**Chuyển thường → hoa**: `s[i] - ('a' - 'A')` hoặc `toupper(s[i])`."}
]
```

### Checklist tự chấm trước khi thi

- [ ] Khai báo, khởi tạo mảng đúng cú pháp; nhớ phần tử không liệt kê tự = 0 và mảng chưa khởi tạo chứa rác
- [ ] Nhớ index hợp lệ chạy `0` đến `n - 1`; kích thước khai báo cố định
- [ ] Truyền mảng vào hàm đúng (`int a[], int n`); giải thích được vì sao không cần `&` cho mảng nhưng cần cho `n`
- [ ] Viết được hàm `nhap`, `xuat`; random trong `[a;b]` bằng `a + rand() % (b - a + 1)` với `srand(time(0))`
- [ ] Tự viết lại được các hàm `tim`, `demLe`, `gtMax`, `tinhTong`, `ktToanDuong`, `ktDoiXung` không xem slide
- [ ] Trả được 2 giá trị qua `int&` và trả mảng kết quả qua `kq[] + int& m`
- [ ] Chuỗi: nhớ `'\\0'`, `strlen` không tính `'\0'`, nhập bằng `fgets` thay `gets`
- [ ] Thuộc ASCII `'A'..'Z'`, `'a'..'z'`, `'0'..'9'`; biết so sánh ký tự hoa/thường/số và 2 cách chuyển hoa-thường
- [ ] Nhớ tác dụng các hàm `string.h`: `strlen`, `strcpy`/`strncpy`, `strcat`/`strncat`, `strcmp`/`strncmp`
