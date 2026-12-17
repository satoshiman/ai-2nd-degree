---
title: "Buổi 8 - Nhập môn lập trình cấu trúc và Mảng 2 chiều"
description: "Ghi chú buổi 8 môn Nhập môn Lập trình về lập trình cấu trúc và mảng 2 chiều."
date: 2026-12-16
---

# Buổi 8 - Nhập môn lập trình cấu trúc và Mảng 2 chiều

## Cú pháp định nghĩa cấu trúc

Có thể định nghĩa một cấu trúc theo cú pháp:

```c
struct TenCauTruc {
    kieuDuLieu bien1;
    kieuDuLieu bien2;
    // ...
    kieuDuLieu bienN;
};
```

Hoặc kết hợp định nghĩa cấu trúc với `typedef` để tạo tên kiểu mới:

```c
typedef struct TenCauTruc {
    kieuDuLieu bien1;
    kieuDuLieu bien2;
    // ...
    kieuDuLieu bienN;
} TenCauTrucKhac;
```

Trong đó:

- `kieuDuLieu` có thể là kiểu dữ liệu cơ sở như `char`, `int`, `float`, hoặc một kiểu `struct` khác.
- Các khai báo bên trong cấu trúc được gọi là **thành phần** hoặc **thuộc tính**.

### Khai báo và khởi tạo biến cấu trúc cùng lúc

Có thể khai báo một hoặc nhiều biến cấu trúc ngay sau dấu `}`. Giá trị khởi tạo được liệt kê theo thứ tự các thành phần:

```c
struct TenCauTruc {
    kieu_du_lieu bien_x;
    // ...
    kieu_du_lieu bien_y;
} bien1 = {gia_tri_x, gia_tri_y},
  bien2 = {gia_tri_x, gia_tri_y};
```

Ví dụ, định nghĩa cấu trúc `Diem` gồm hai thành phần kiểu `int`, rồi khởi tạo hai biến:

```c
struct Diem {
    int x;
    int y;
} diemA = {1, 3}, diemB = {2, 6};
```

## Dùng cấu trúc làm tham số cho hàm

Với hai điểm `A` và `B`, khoảng cách giữa chúng được tính theo công thức:

$$
AB = \sqrt{(x_A - x_B)^2 + (y_A - y_B)^2}
$$

- **Input**: hai điểm `A` và `B`, mỗi điểm có tọa độ `x` và `y`.
- **Output**: khoảng cách giữa hai điểm, kiểu `float`.

Có thể viết hàm tính khoảng cách như sau:

```cpp
#include <cmath>

float khoangCach(Diem A, Diem B) {
    float x = pow(A.x - B.x, 2);
    float y = pow(A.y - B.y, 2);
    return sqrt(x + y);
}
```

Hàm nhận hai biến kiểu `Diem`, tính bình phương độ chênh lệch trên từng tọa độ, rồi trả về căn bậc hai của tổng hai giá trị đó.

## Khởi tạo giá trị cho mảng cấu trúc

Ví dụ hàm khởi tạo một mảng các tọa độ:

```cpp
void khoiTao(Diem d[], int& n) {
    d[0] = {1, 2};
    d[1] = {3, 1};
    d[2] = {0, 2};
    d[3] = {5, 3};
    d[4] = {3, 6};

    n = 5;
}
```

Hàm gán giá trị tọa độ cho năm phần tử đầu tiên của mảng `d`, sau đó cập nhật `n` thành `5`. Tham số `int& n` là tham chiếu nên giá trị `n` bên ngoài hàm cũng được cập nhật.

**Bài tập:** Viết hàm nhập một mảng các tọa độ bằng `cin`.

> [!NOTE]
> **Ôn thi:** Đề thi sẽ có bài về cấu trúc (`struct`).

## Mảng hai chiều

### Ý tưởng: chia mảng một chiều thành nhiều dãy

Một mảng một chiều có thể được sắp xếp thành nhiều hàng và cột để quản lý dữ liệu thuận tiện hơn. Ví dụ, 500 phần tử có thể được trình bày thành **50 hàng, mỗi hàng 10 cột**:

- Hàng được đánh số từ `0` đến `49`.
- Cột được đánh số từ `0` đến `9`.
- Mỗi phần tử được xác định bằng cặp chỉ số hàng và cột, viết theo dạng `A[hàng][cột]`.

Vì vậy, có thể hình dung mảng này như một bảng `A[50][10]`; mỗi hàng chứa 10 phần tử liên tiếp của dãy ban đầu.

### Khái niệm mảng hai chiều

Mảng hai chiều (Two-dimensional array) lưu dữ liệu dưới dạng bảng gồm các **dòng** và **cột**. Cấu trúc này thường dùng để biểu diễn ma trận hoặc dữ liệu dạng lưới. Có thể hình dung nó là tập hợp nhiều mảng một chiều có cùng kích thước.

Với mảng có `m` dòng và `n` cột, chỉ số dòng chạy từ `0` đến `m - 1`, chỉ số cột chạy từ `0` đến `n - 1`. Truy cập một phần tử bằng cặp chỉ số `[dòng][cột]`.

### Cú pháp khai báo

```cpp
kieu_du_lieu ten_mang[kich_thuoc_dong][kich_thuoc_cot];
```

- `kieu_du_lieu`: kiểu dữ liệu của các phần tử trong mảng, chẳng hạn `int`, `float`, `double` hoặc `char`.
- `ten_mang`: tên dùng để quản lý mảng.
- `kich_thuoc_dong`: số dòng tối đa.
- `kich_thuoc_cot`: số cột tối đa.

### Ví dụ khai báo mảng

```cpp
int a[5][6];
```

Mảng `a` có 5 dòng và 6 cột; chỉ số dòng từ `0` đến `4`, chỉ số cột từ `0` đến `5`.

Có thể dùng tên hằng số để biểu diễn kích thước:

```cpp
const int DONG = 7;
const int COT = 8;
int b[DONG][COT];
```

Mảng `b` có 7 dòng và 8 cột; chỉ số dòng từ `0` đến `6`, chỉ số cột từ `0` đến `7`.

### Khởi tạo mảng hai chiều

Có thể khởi tạo các phần tử theo từng dòng bằng các cặp dấu ngoặc nhọn:

```cpp
int a[5][6] = {
    {1, 2, 3},
    {3, 5, 7},
    {0, 2, 4},
    {2, 4, 6}
};
```

Mỗi danh sách con khởi tạo một dòng. Các phần tử không được ghi rõ trong danh sách khởi tạo sẽ có giá trị `0`; vì vậy các cột còn thiếu và toàn bộ dòng thứ 5 của mảng `a` đều bằng `0`.

### Truyền mảng hai chiều vào hàm

Ví dụ tham số của hàm in mảng:

```cpp
void inMang2D(int a[DONG][COT], int dong, int cot);
```

Khi truyền vào hàm, mảng trở thành con trỏ tới một dòng. Trình biên dịch cần biết số cột `COT` để xác định kích thước mỗi dòng và tính vị trí của `a[i][j]`. Vì vậy, kích thước cột phải có sẵn khi khai báo tham số và phải khớp với số cột của mảng được truyền vào. Có thể bỏ kích thước dòng đầu tiên vì nó không nằm trong kiểu con trỏ của tham số:

```cpp
void inMang2D(int a[][COT], int dong, int cot);
```

Trong ví dụ, `DONG` và `COT` là kích thước khai báo của mảng; còn `dong` và `cot` là số dòng, số cột thực tế mà vòng lặp cần xử lý. Vì vậy, `dong` không được vượt quá `DONG` và `cot` không được vượt quá `COT`.

### Mảng vuông

Mảng hai chiều có số dòng bằng số cột được gọi là **mảng vuông (Square Array)**; dữ liệu dạng ma trận vuông được gọi là **ma trận vuông (Square Matrix)**.

```cpp
int arr[10][10];
```

Mảng `arr` có 10 dòng và 10 cột. Vì chỉ số bắt đầu từ `0`, chỉ số hợp lệ ở cả hai chiều là từ `0` đến `9`.

> [!NOTE]
> Trong hình minh họa, sơ đồ đánh chỉ số đến `10`, nhưng `arr[10][10]` chỉ có chỉ số từ `0` đến `9`. Nếu cần chỉ số đến `10`, phải khai báo 11 dòng và 11 cột: `int arr[11][11];`.

### Đường chéo của ma trận vuông

Với ma trận vuông kích thước `n × n` và chỉ số bắt đầu từ `0`:

- **Đường chéo chính**: phần tử có chỉ số dòng và cột bằng nhau, tức `i == j`.
- **Đường chéo phụ**: phần tử có tổng chỉ số dòng và cột bằng `n - 1`, tức `i + j == n - 1`.

## Hàm nhập mảng hai chiều

Hàm nhận mảng cùng hai biến tham chiếu `dong`, `cot`. Hàm đọc số dòng, số cột cần nhập, sau đó dùng hai vòng lặp để nhập từng phần tử:

```cpp
void nhap(int a[][COT], int& dong, int& cot) {
    cout << "Nhập số dòng và số cột: ";
    cin >> dong >> cot;

    for (int i = 0; i < dong; i++) {
        for (int j = 0; j < cot; j++) {
            cout << "Nhập a[" << i << "][" << j << "] = ";
            cin >> a[i][j];
        }
    }
}
```

Có thể gọi hàm như sau:

```cpp
int a[DONG][COT];
int dong = 0, cot = 0;
nhap(a, dong, cot);
```

Hai tham số `int&` cho phép hàm cập nhật số dòng và số cột ở bên gọi. Cần đảm bảo `dong <= DONG` và `cot <= COT` trước khi chạy các vòng lặp để không truy cập vượt giới hạn mảng.

## Bài tập tuần này

Xây dựng mảng hai chiều vuông (ma trận vuông) lưu trữ các số nguyên và viết hàm thực hiện các yêu cầu:

1. ~~Tạo giá trị ngẫu nhiên trong đoạn `[-39, 79]`, với số dòng và số cột trong đoạn `[4, 12]`.~~ *(Mục này bị gạch bỏ trên slide.)*
2. Xuất (in) mảng hai chiều theo dạng ma trận.
3. Tìm phần tử lớn nhất của mảng.
4. Đếm số nguyên tố có trong mảng.
5. In các phần tử nằm phía trên đường chéo chính.
6. In các phần tử nằm phía trên đường chéo phụ.
7. Trả về các phần tử nằm phía trên đường chéo chính.
8. Tính tổng các phần tử nằm phía dưới đường chéo phụ.
9. Tìm giá trị tại giao điểm của đường chéo chính và đường chéo phụ.

> [!NOTE]
> Hai đường chéo có chung một phần tử ở chính giữa khi ma trận có kích thước lẻ. Với ma trận kích thước chẵn, chúng không giao nhau tại một ô.
