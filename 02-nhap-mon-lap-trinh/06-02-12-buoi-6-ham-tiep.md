---
title: "Buổi 6 - Hàm (tiếp)"
description: "Ghi chú buổi 6 môn Nhập môn Lập trình: hàm trả về tham chiếu, đệ quy, phạm vi biến, prototype, lưu ý thiết kế hàm và bài tập."
date: 2026-12-02
---

# Buổi 6 - Hàm (tiếp)

- **Ngày**: 02/12/2026
- **Môn**: Nhập môn Lập trình (IT001.G13.CN2.TTNT)
- **Giảng viên**: Phạm Thế Sơn

> [!NOTE]
> Phạm vi thi phần hàm: ==tham chiếu có thi==; ==hàm trả về tham chiếu không thi== nhưng nội dung này có ích cho các môn học tiếp theo.

## Sau khi học xong bài này

- Hiểu được hàm trả về tham chiếu và tránh trả về tham chiếu tới biến cục bộ
- Viết được hàm đệ quy với điều kiện dừng
- Phân biệt biến toàn cục / cục bộ và dùng được toán tử phạm vi `::`
- Khai báo prototype khi định nghĩa hàm nằm sau chỗ gọi
- Chọn đúng cách đưa input / output vào hàm và giải được các bài tập vận dụng

## Nội dung buổi học

1. Hàm trả về tham chiếu
2. Đệ quy
3. Phạm vi biến và hàm
4. Prototype
5. Các lưu ý khi viết hàm
6. Bài tập

## Hàm trả về tham chiếu

- **Hàm trả về tham chiếu** là hàm mà kết quả trả về là một **tham chiếu đến đối tượng**, thay vì một giá trị mới hay một con trỏ.
- Cho phép **truy cập trực tiếp đối tượng gốc** mà không tạo ra bản sao.
- Cú pháp: dùng `&` sau kiểu dữ liệu của hàm.

```cpp
#include <iostream>
using namespace std;

int& func(int& x)
{
    x = 69;
    return x;
}

int main()
{
    int value = 369;
    cout << "Value ban dau: " << value << endl;
    int& result = func(value);
    cout << "Ket qua goi ham: " << result << endl;
    cout << "Value sau goi ham: " << value << endl;
    return 0;
}
```

Kết quả:

```
Value ban dau: 369
Ket qua goi ham: 69
Value sau goi ham: 69
```

- `value`, `x` và `result` cùng tham chiếu đến **một vùng nhớ duy nhất** (slide minh họa cùng địa chỉ `0xf123`) - nên sửa qua biến nào thì đọc qua biến kia cũng thấy giá trị mới.

> [!CAUTION]
> Tuyệt đối không trả về tham chiếu tới **biến cục bộ** của hàm - biến bị hủy khi hàm kết thúc, tham chiếu trỏ vào vùng nhớ không còn hợp lệ.

## Đệ quy (Recursion)

- **Đệ quy** là kỹ thuật cho phép một hàm **gọi lại chính nó**.
- Cho phép giải quyết vấn đề bằng cách chia nhỏ thành các bài toán nhỏ hơn, **cùng cấu trúc** với vấn đề gốc.
- Khi xây dựng hàm đệ quy phải định nghĩa **điều kiện dừng**: khi đó hàm không gọi chính nó nữa mà trả về một kết quả cụ thể.
- Nếu không có điều kiện dừng, hàm gọi chính nó tạo thành chuỗi gọi đệ quy **không dừng**.

Ví dụ - dùng đệ quy in dãy số từ 1 đến 10:

```cpp
#include <iostream>
using namespace std;

void inSo(int n)
{
    if (n > 10)
    {
        return; // Điều kiện DỪNG: khi n > 10
    }
    cout << n << " "; // In ra giá trị hiện tại
    inSo(n + 1);      // Gọi lại hàm với giá trị tăng 1
}

int main()
{
    inSo(1);
    return 0;
}
```

Kết quả: `1 2 3 4 5 6 7 8 9 10`

- `inSo(1)` in `1` rồi gọi `inSo(2)`, hàm này in `2` rồi gọi `inSo(3)`... đến `inSo(11)` gặp điều kiện `n > 10` nên `return`, chuỗi gọi kết thúc.

> [!CAUTION]
> Thiếu điều kiện dừng thì đệ quy chạy vô hạn - mỗi lần gọi hàm chiếm thêm bộ nhớ stack nên nhanh chóng **tràn stack** (stack overflow). Nguyên tắc giống vòng lặp: phải có lệnh làm điều kiện tiến tới chỗ dừng, ở đây là `n + 1` tiến dần tới `10`.

## Phạm vi biến và hàm

- **Biến toàn cục** (Global variable):
  - Khai báo **bên ngoài tất cả các hàm**.
  - Truy cập được ở **mọi nơi** trong chương trình.
- **Biến cục bộ** (Local variable):
  - Khai báo **trong một khối** (hàm, khối lệnh `{…}`, cấu trúc rẽ nhánh hoặc lặp).
  - Chỉ truy cập được **bên trong khối** đó.

### Minh họa biến toàn cục

```cpp
// Khai báo biến toàn cục
int x = 36;

void funcA()
{
    x = 369;
    cout << "funcA x = " << x << endl;
}

void funcB()
{
    // Hoặc dùng từ khóa 'extern' để chỉ ra
    // biến x là biến toàn cục
    extern int x;
    x = 123;
    cout << "funcB x = " << x << endl;
}

int main()
{
    cout << "1. Bien x = " << x << endl; // x = 36
    funcA();                             // x = 369
    cout << "2. Bien x = " << x << endl; // x = 369
    funcB();                             // x = 123
    cout << "3. Bien x = " << x << endl; // x = 123
    return 0;
}
```

- `funcA` và `funcB` đều sửa trực tiếp biến `x` toàn cục nên thay đổi còn giữ lại sau khi hàm kết thúc.
- `extern int x` chỉ là cách **tường minh** chỉ ra `x` là biến toàn cục đã khai báo ở chỗ khác.

### Minh họa biến cục bộ

```cpp
void funcA()
{
    int x = 369; // Biến x cục bộ bên trong hàm funcA
    cout << "funcA x = " << x << endl;
}

int main()
{
    int x = 36;
    cout << "1. Bien x = " << x << endl; // x = 36
    funcA();                           // x = 369
    cout << "2. Bien x = " << x << endl; // x = 36
    return 0;
}
```

- `x` trong `funcA` là biến **cục bộ riêng**, chỉ sống trong lúc `funcA` chạy - không đụng tới `x` của `main` dù trùng tên.

### Toán tử `::` - toán tử phạm vi

- Toán tử `::` trong C++ là **toán tử phạm vi** (scope resolution operator).
- Dùng để truy cập các thành phần (biến, hàm, lớp, hằng số...) của một phạm vi (scope), bao gồm **biến toàn cục** và thành phần của lớp.
- Khi biến toàn cục **trùng tên** với biến cục bộ trong một hàm → dùng `::ten_bien` để truy cập biến toàn cục.

```cpp
int x = 36;

int main()
{
    int x = 369;
    cout << "1. x = " << x << endl;   // 369
    {
        cout << "2. x = " << x << endl;   // 369
        int x = 123;
        cout << "3. x = " << x << endl;   // 123
        cout << "4. x = " << ::x << endl; // 36
    }
    cout << "5. x = " << x << endl;   // 369
    cout << "6. x = " << ::x << endl; // 36
    return 0;
}
```

- Trong khối `{…}`, `x` trần luôn chỉ **biến cục bộ gần nhất**; `::x` luôn chỉ biến toàn cục `36`.

> [!WARNING]
> ==Đề thi có thể cho đoạn code dạng này rồi hỏi kết quả in ra màn hình== - cần đọc kỹ biến cục bộ nào đang che biến toàn cục ở từng vị trí.

## Prototype - Nguyên mẫu hàm

- **Prototype** định nghĩa "giao diện" của hàm: gồm **tên hàm**, **số lượng và kiểu các tham số**, và **kiểu trả về**.
- Khi prototype đã được khai báo:
  - Có thể sử dụng hàm ở **bất kỳ đâu** trong chương trình, kể cả trước khi hàm được định nghĩa.
  - Thể hiện sự tách biệt giữa **khai báo hàm** và **định nghĩa hàm** ở những vị trí khác nhau.

Gọi hàm trước khi định nghĩa mà không có prototype → lỗi:

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << tinh(1, 9) << endl; // LỖI: chưa biết hàm tinh
    return 0;
}

int tinh(int a, int b)
{
    return a + b;
}
```

Thêm prototype thì chạy được:

```cpp
#include <iostream>
using namespace std;

int tinh(int, int); // Khai báo prototype

int main()
{
    cout << tinh(1, 9) << endl;
    return 0;
}

int tinh(int a, int b)
{
    return a + b;
}
```

- Trong prototype chỉ cần kiểu tham số (`int, int`), tên tham số có thể bỏ - vì trình biên dịch chỉ cần biết "giao diện" để kiểm tra lời gọi.

## Các lưu ý khi viết hàm

- Luôn **phân tích trước khi code**:
  - **Input**: đại diện cho dữ liệu đưa vào.
  - **Output**: đại diện cho kết quả mong đợi.

Mỗi vai trò trong phân tích tương ứng một cách cài đặt:

| Phân tích | Cài đặt trong hàm |
|---|---|
| Input | Dùng `cin` trong thân hàm, hoặc đặt tại `(…)` làm **tham số** |
| Output | Dùng `cout` (in ra màn hình), `return`, hoặc tham số **tham chiếu** `&` ref |

### Chọn `cin`/`cout` hay tham số/`return`

- **Input**: nếu đề bài **yêu cầu cụ thể** phải nhập từ bàn phím → dùng `cin`; không thì mặc định nhận input qua **tham số hàm**.
- **Output**: tương tự - nếu đề bài **yêu cầu** in kết quả ra màn hình → dùng `cout`; không thì mặc định trả kết quả bằng `return`.

> [!TIP]
> Thiết kế mặc định nên là "input qua tham số, output qua `return`" - hàm như vậy dễ tái sử dụng, gọi được từ hàm khác và dễ kiểm thử. Chỉ đưa `cin`/`cout` vào thân hàm khi đề bài yêu cầu rõ.

Một signature tổng quát có thể trông như sau:

```cpp
float ten_ham(int a, int b, float& ref, int arr[])
{
    // Code xử lý để đạt kết quả mong đợi
    float kq;
    ref = 12;
    return kq;
}
```

- `a`, `b`: input qua tham số (tham trị).
- `ref`: output phụ qua tham chiếu.
- `arr[]`: input dạng mảng - mảng truyền vào hàm vốn đã là tham chiếu ngầm.
- `kq`: output chính qua `return`.

## Bài tập

### Bài 1: kiểm tra số chính phương và số nguyên tố

a) Viết hàm kiểm tra số `n` có phải là **số chính phương**.

b) Viết hàm kiểm tra số `n` có phải là **số nguyên tố**.

Phân tích chung:

- Input: `int n` - đặt tại `(…)`
- Output: `return bool`

Hướng dẫn a) - số chính phương:

- **Số chính phương** là số bằng bình phương của một số nguyên. Ví dụ: `0` ($0^2$), `1` ($1^2$), `4` ($2^2$), `9` ($3^2$)...
- Cách 1: nếu `n < 0` thì không chính phương; ngược lại lấy `sqrt_n` là phần nguyên của `sqrt(n)`, nếu `sqrt_n * sqrt_n == n` thì chính phương.
- Cách 2: cho `i` chạy từ `0` đến `(int)sqrt(n) + 1`, nếu `i * i == n` thì `n` chính phương.

Hướng dẫn b) - số nguyên tố:

- **Số nguyên tố** là số chỉ có 2 ước số dương là `1` và chính nó. Ví dụ: `2, 3, 5, 7`...
- Nếu `n < 2`: không là số nguyên tố.
- Nếu `n == 2`: là số nguyên tố.
- Cho `i` chạy từ `2` đến `n - 1`, nếu `n % i == 0` thì không là số nguyên tố.

### Bài 2: tổng các số thỏa tính chất

a) Viết hàm tính tổng các **số nguyên tố** nhỏ hơn `n`.

b) Viết hàm tính tổng các **số chính phương** nhỏ hơn `n`.

c) Mở rộng: viết hàm tính **đồng thời** tổng các số nguyên tố nhỏ hơn `n` và tổng các số chính phương nhỏ hơn `n`.

> [!TIP]
> Tái sử dụng 2 hàm `bool` của Bài 1 để kiểm tra từng số trong vòng lặp - đây chính là lợi ích của việc tách hàm. Câu c) có 2 output nên một kết quả đi qua `return`, kết quả còn lại qua tham chiếu.

### Bài 3: tổng và tích các ước số dương

Viết hàm tính tổng, tích các ước số dương của `n`.

- Input: `int n`
- Output: `return tong`, `int& tich`

### Bài 4: hình chữ nhật

a) Viết hàm tính **chu vi** và **diện tích** hình chữ nhật khi biết độ dài 2 cạnh.

- Input: `dai`, `rong` - kiểu `float`
- Output: `chuVi` - `return float`; `dienTich` - `float&`

b) Viết hàm **vẽ (in)** hình chữ nhật ra màn hình bằng các dấu `*`.

- Input: `dai`, `rong` - kiểu `float`; khi in thì lấy phần nguyên (`9.5` lấy `9`, `5.7` lấy `5`)
- Output: dùng `cout` để in dấu `*`

### Bài 5: xét tính chất tam giác

Viết hàm xét tính chất (**vuông, vuông cân, cân, đều, thường**) của tam giác khi biết độ dài 3 cạnh.

- Input: cạnh `a`, `b`, `c` - đặt tại `(…)`
- Output: `return int` (`-1, 1, 2, 3, 0`) hoặc `return char` (`v, g, c, d, t`)

> [!NOTE]
> Tự quy ước mã trả về cho rõ nghĩa, ví dụ: `-1` = không phải tam giác; `v` = vuông, `g` = vuông cân, `c` = cân, `d` = đều, `t` = thường. Nhớ kiểm tra **điều kiện tồn tại tam giác** (tổng 2 cạnh lớn hơn cạnh còn lại) trước khi xét tính chất.

### Bài 6: tính tổng các số lẻ

a) Viết hàm tính giá trị biểu thức sau với `n` là số lẻ:

$$S(n) = 1 + 3 + 5 + \dots + n$$

b) Viết lại hàm trên nhưng dùng **đệ quy**.

### Bài 7: giải phương trình bậc hai

Viết hàm giải phương trình bậc hai:

$$ax^2 + bx + c = 0$$

- Input: `float a`, `float b`, `float c`
- Output: **vô số nghiệm** / **vô nghiệm** / **có nghiệm**

> [!TIP]
> Bài này có nhiều output (trạng thái nghiệm + giá trị nghiệm): dùng `return` cho trạng thái (ví dụ `int` hoặc `bool`) và đưa nghiệm ra ngoài qua tham số tham chiếu. Nhớ xét riêng trường hợp `a == 0` suy biến về bậc nhất.

### Bài 8: tính các biểu thức dạng tổng

a) Viết hàm tính giá trị biểu thức sau:

$$S(n) = \frac{1}{2} + \frac{2}{3} + \dots + \frac{n}{n+1}$$

b) Viết hàm tính giá trị biểu thức sau:

$$S(n) = 1 + \frac{1}{3} + \frac{1}{5} + \dots + \frac{1}{2n+1}$$

### Bài 9: số đảo

Viết hàm trả về **số đảo** của số `n`.

Ví dụ: `n = 12345` thì số đảo là `54321`.

### Bài 10: hoán vị và tính tổng - tích

a) Viết hàm **hoán vị** hai số. Ví dụ: `a = 3, b = 6` thì kết quả `a = 6, b = 3`.

b) Viết hàm tính **tổng và tích** của 2 số - **không dùng `return`** và chỉ được khai báo **tối đa 2 tham số**.

> [!TIP]
> Cả hai câu đều cần thay đổi biến bên ngoài nên phải dùng **tham chiếu**. Ở câu b), trick là truyền 2 tham số tham chiếu rồi ghi đè kết quả lên chính 2 tham số đó - nhớ lưu giá trị gốc vào biến tạm trước khi ghi đè.

## Ôn tập

Phần này gom lại những ý cần **nhớ lâu** của toàn phần hàm (buổi 5 và 6) - đọc nhanh trước khi thi rồi tự kiểm bằng flashcard và bài điền khuyết bên dưới.

Ba câu chốt phần hàm: ==input qua tham số, output qua return== là thiết kế mặc định; ==tham chiếu & cho phép hàm sửa biến gốc và trả về nhiều output==; và ==đệ quy bắt buộc có điều kiện dừng==.

### Flashcards: khái niệm cốt lõi

```flashcard
[
  {"front": "Hàm là gì? Nêu 3 lợi ích chính của việc chia chương trình thành hàm.", "back": "Khối lệnh thực hiện một nhiệm vụ cụ thể, viết 1 lần gọi nhiều lần. Lợi ích: **tái sử dụng** code, **mô-đun hóa** (chia nhỏ dễ kiểm soát), **quản lý lỗi** theo từng hàm."},
  {"front": "Prototype là gì? Khi nào bắt buộc?", "back": "Khai báo 'giao diện' hàm trước `main`: kiểu trả về, tên, **kiểu** tham số - vd `int tinh(int, int);`. Bắt buộc khi **định nghĩa hàm nằm dưới chỗ gọi** - trình biên dịch cần biết giao diện để kiểm lời gọi."},
  {"front": "Tham trị và tham chiếu khác nhau thế nào?", "back": "**Tham trị** `int a`: đối số được **sao chép** - hàm sửa không ảnh hưởng biến gốc. **Tham chiếu** `int& a`: tham số là **tên gọi khác của biến gốc** - cùng một vùng nhớ, sửa trong hàm thì bên ngoài đổi theo."},
  {"front": "Làm sao hàm trả về nhiều kết quả?", "back": "`return` chỉ trả được 1 giá trị → chọn 1 kết quả chính cho `return`, các kết quả phụ đưa ra qua **tham số tham chiếu** `kiểu&`. Vd `float tinh(float dai, float rong, float& dienTich)`."},
  {"front": "Vì sao không được trả về tham chiếu tới biến cục bộ?", "back": "Biến cục bộ bị **hủy khi hàm kết thúc** → tham chiếu trỏ vào vùng nhớ không còn hợp lệ, giá trị đọc được là rác."},
  {"front": "Đệ quy là gì? Điều bắt buộc khi viết hàm đệ quy?", "back": "Hàm **gọi lại chính nó** để giải bài toán cùng cấu trúc nhỏ hơn. Bắt buộc có **điều kiện dừng** - thiếu nó thì gọi vô hạn → tràn stack (stack overflow)."},
  {"front": "Biến cục bộ trùng tên biến toàn cục thì `x` trần chỉ biến nào?", "back": "Luôn chỉ **biến cục bộ gần nhất**. Muốn chạm biến toàn cục dùng **toán tử phạm vi** `::x`."},
  {"front": "Quy tắc chọn `cin`/`cout` hay tham số/`return` khi thiết kế hàm?", "back": "Mặc định: **input qua tham số, output qua `return`** - hàm tái sử dụng được mọi ngữ cảnh. Chỉ đưa `cin`/`cout` vào khi đề yêu cầu rõ nhập từ bàn phím / in ra màn hình."},
  {"front": "Khi nào chọn `void` làm kiểu trả về?", "back": "Khi hàm không cần trả giá trị nào - kết quả (nếu có) đi ra qua `cout` hoặc qua tham số tham chiếu."}
]
```

### Điền khuyết: đọc lại bản tóm tắt

Nhấn vào từng ô trống để lật đáp án, hoặc "Reveal all" để hiện tất cả.

```cloze
Hàm là khối lệnh thực hiện một {{c1::nhiệm vụ}} cụ thể, gồm kiểu trả về, tên hàm, danh sách {{c2::tham số}} và lệnh {{c3::return}}. Khi định nghĩa hàm nằm dưới chỗ gọi phải khai báo {{c4::prototype}} trước - chỉ cần ghi {{c5::kiểu}} của các tham số, tên tham số có thể bỏ.
```

```cloze
Truyền tham trị thì đối số được {{c1::sao chép}} - sửa trong hàm không ảnh hưởng biến gốc. Truyền tham chiếu (thêm dấu {{c2::&}} sau kiểu) thì tham số là tên gọi khác của biến gốc - hàm có thể {{c3::sửa giá trị}} biến ngoài, và là cách để trả về {{c4::nhiều}} kết quả. Tuyệt đối không trả về tham chiếu tới {{c5::biến cục bộ}}.
```

```cloze
Đệ quy là hàm gọi lại {{c1::chính nó}} - phải có {{c2::điều kiện dừng}} nếu không sẽ {{c3::tràn stack}}. Biến toàn cục khai báo {{c4::ngoài tất cả hàm}}, truy cập được mọi nơi; biến cục bộ chỉ sống trong {{c5::khối}} khai báo nó; `::x` truy cập biến {{c6::toàn cục}} khi bị che bởi biến cục bộ trùng tên.
```

### Mẫu giải nhanh theo dạng đề

```tabs
[
  {"label": "Hàm bool kiểm tra", "content": "**Dạng**: kiểm tra `n` có tính chất X (nguyên tố, chính phương...).\n\n```cpp\nbool laNguyenTo(int n)\n{\n    if (n < 2) return false;\n    for (int i = 2; i * i <= n; i++)\n        if (n % i == 0)\n            return false;\n    return true;\n}\n```\n\nPhân tích: input `int n` → tham số; output đúng/sai → `return bool`. Viết kiểu **early return**: gặp phản ví dụ là `return false` luôn."},
  {"label": "Nhiều output qua &", "content": "**Dạng**: hàm tính 2 kết quả trở lên (chu vi và diện tích, tổng và tích...).\n\n```cpp\nfloat tinh(float dai, float rong, float& dienTich)\n{\n    dienTich = dai * rong;      // output phụ qua tham chiếu\n    return 2 * (dai + rong);    // output chính qua return\n}\n```\n\nChọn 1 kết quả chính cho `return`, còn lại đi qua `kiểu&`."},
  {"label": "Hoán vị 2 số", "content": "**Dạng**: đổi giá trị 2 biến - **bắt buộc tham chiếu**.\n\n```cpp\nvoid hoanVi(int& a, int& b)\n{\n    int tmp = a;\n    a = b;\n    b = tmp;\n}\n```\n\nViết `void hoanVi(int a, int b)` (tham trị) thì chỉ đổi **bản sao** - biến gốc y nguyên. Đây là ví dụ kinh điển phân biệt tham trị / tham chiếu."},
  {"label": "Đệ quy tính tổng", "content": "**Dạng**: viết lại bài tổng bằng đệ quy, vd $S(n) = 1 + 3 + \\dots + n$ ($n$ lẻ).\n\n```cpp\nint S(int n)\n{\n    if (n <= 1)            // điều kiện DỪNG\n        return n;\n    return n + S(n - 2);   // bài toán cùng dạng, nhỏ hơn\n}\n```\n\nHai phần bắt buộc: **điều kiện dừng** trả kết quả cụ thể, và lời gọi đệ quy làm bài toán **nhỏ dần** về chỗ dừng."}
]
```

### Checklist tự chấm trước khi thi

- [ ] Phân tích input/output trước khi viết hàm: input → tham số hay `cin`; output → `return`, `cout` hay `&`
- [ ] Viết được hàm theo mẫu "input tham số, output `return`" và giải thích vì sao tốt hơn gộp `cin`/`cout`
- [ ] Dùng được prototype khi định nghĩa hàm đặt dưới `main`
- [ ] Viết được hàm nhiều output bằng tham số tham chiếu, và hàm `hoanVi(int&, int&)`
- [ ] Giải thích được vì sao tham trị không đổi được biến gốc còn tham chiếu thì đổi được
- [ ] Viết được hàm đệ quy có điều kiện dừng; chỉ ra được bài toán nhỏ hơn cùng dạng
- [ ] Đọc được output chương trình có biến toàn cục/cục bộ trùng tên và toán tử `::`
- [ ] Giải được 10 bài tập ở trên (đặc biệt bài 9, 10 cần tham chiếu)
