---
title: "Giải tích vector (cont.); mô hình Hồi quy tuyến tính; ôn tập XSTK"
description: "Buổi học: tiếp tục Giải tích vector, giới thiệu mô hình Hồi quy tuyến tính và ôn tập Xác suất - Thống kê."
date: 2026-12-18
---

# Giải tích vector (cont.); mô hình Hồi quy tuyến tính; ôn tập XSTK

<details>
<summary>Cách tính định thức (determinant)</summary>

Định thức (determinant) của ma trận vuông $A$, ký hiệu $\det(A)$ hoặc $\lvert A \rvert$, là một số đặc trưng cho biết ma trận có khả nghịch không: $\det(A) \neq 0 \iff A$ khả nghịch. Định thức dùng để giải phương trình đặc trưng $\det(A - \lambda I) = 0$ tìm trị riêng.

**Ma trận $2 \times 2$**

Với $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$:

$$\det(A) = \begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc$$

==Tích đường chéo chính trừ tích đường chéo phụ.==

**Ví dụ.** $A = \begin{pmatrix} -6 & 3 \\ 4 & 5 \end{pmatrix}$:

$$\det(A) = (-6) \cdot 5 - 3 \cdot 4 = -30 - 12 = -42$$

Khớp với tích hai trị riêng ở phần dưới: $\lambda_1 \lambda_2 = (-7)(6) = -42$.

**Ma trận $3 \times 3$**

Với $A = \begin{pmatrix} a & b & c \\ d & e & f \\ g & h & i \end{pmatrix}$:

**Cách 1: Khai triển theo hàng (cofactor expansion / quy tắc Laplace).** Khai triển theo hàng đầu tiên:

$$\det(A) = a\begin{vmatrix} e & f \\ h & i \end{vmatrix} - b\begin{vmatrix} d & f \\ g & i \end{vmatrix} + c\begin{vmatrix} d & e \\ g & h \end{vmatrix}$$

$$= a(ei - fh) - b(di - fg) + c(dh - eg)$$

Dấu xen kẽ theo vị trí $(i, j)$: $(-1)^{i+j}$, tức hàng đầu là $+ - +$. Có thể khai triển theo bất kỳ hàng hoặc cột nào — nên chọn hàng/cột ==có nhiều số 0== để đơn giản hóa.

**Cách 2: Quy tắc Sarrus** (chỉ dùng cho $3 \times 3$): viết thêm hai cột đầu sang bên phải, cộng ba tích chéo xuôi, trừ ba tích chéo ngược:

$$\det(A) = (aei + bfg + cdh) - (ceg + bdi + afh)$$

**Ví dụ.** $A = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 1 & 0 & 6 \end{pmatrix}$:

- Khai triển hàng đầu: $\det(A) = 1(4 \cdot 6 - 5 \cdot 0) - 2(0 \cdot 6 - 5 \cdot 1) + 3(0 \cdot 0 - 4 \cdot 1) = 24 + 10 - 12 = 22$.
- Sarrus: $(1 \cdot 4 \cdot 6 + 2 \cdot 5 \cdot 1 + 3 \cdot 0 \cdot 0) - (3 \cdot 4 \cdot 1 + 2 \cdot 0 \cdot 6 + 1 \cdot 5 \cdot 0) = 34 - 12 = 22$.

**Ma trận $4 \times 4$ trở lên**

- **Khai triển cofactor tổng quát:** chọn một hàng $i$ (hoặc cột $j$) bất kỳ, đặc biệt là hàng/cột có nhiều số 0:

$$\det(A) = \sum_j (-1)^{i+j}\, a_{ij}\, M_{ij}$$

trong đó $M_{ij}$ là định thức con khi bỏ hàng $i$, cột $j$ (nhỏ hơn $A$ một cấp, tiếp tục khai triển tới $2 \times 2$).

- **Khử Gauss (Gaussian elimination)** — nhanh hơn cho ma trận lớn: biến đổi sơ cấp trên hàng đưa $A$ về ma trận tam giác, rồi lấy tích đường chéo.

| Phép biến đổi hàng              | Ảnh hưởng lên định thức          |
| ------------------------------- | -------------------------------- |
| Đổi chỗ hai hàng                | Đổi dấu ($\det \to -\det$)       |
| Nhân một hàng với $k \neq 0$    | Nhân định thức với $k$           |
| Cộng bội một hàng vào hàng khác | Không thay đổi                   |
| Ma trận tam giác (trên/dưới)    | Bằng tích các phần tử đường chéo |

**Ví dụ (ma trận tam giác trên):**

$$A = \begin{pmatrix} 2 & 1 & 0 & 3 \\ 0 & 1 & 4 & 2 \\ 0 & 0 & 3 & 1 \\ 0 & 0 & 0 & 5 \end{pmatrix} \implies \det(A) = 2 \cdot 1 \cdot 3 \cdot 5 = 30$$

Với ma trận tổng quát, dùng các phép biến đổi hàng ở bảng trên đưa về dạng tam giác trước rồi nhân đường chéo.

**Tính chất hay dùng:**

- $\det(I) = 1$; $\det(A^{-1}) = \dfrac{1}{\det(A)}$.
- $\det(AB) = \det(A)\det(B)$; $\det(A^T) = \det(A)$.
- $\det(cA) = c^n \det(A)$ với $A$ cỡ $n \times n$.
- Có hàng hoặc cột toàn số 0, hoặc hai hàng/cột tỉ lệ với nhau $\implies \det(A) = 0$.
- Ma trận suy biến $\iff \det(A) = 0$.

</details>

<details>
<summary>Nhắc lại: Trị riêng và vector riêng (eigenvalue – eigenvector)</summary>

**Định nghĩa.** Với ma trận vuông $A$, vector $\mathbf{v} \neq \mathbf{0}$ là ==vector riêng== (eigenvector) của $A$ nếu

$$A\mathbf{v} = \lambda\mathbf{v}$$

trong đó số $\lambda$ tương ứng gọi là ==trị riêng== (eigenvalue). Ý nghĩa hình học: $A$ tác động lên $\mathbf{v}$ chỉ **kéo giãn / co** theo hệ số $\lambda$, **không đổi hướng** (nếu $\lambda < 0$ thì đảo chiều).

> [!NOTE]
> ==Vector riêng là bất biến khi nhân với $A$ về phương và chiều, chỉ bị $A$ biến đổi về chiều dài.==

**Cách tìm:**

1. Giải ==phương trình đặc trưng== (characteristic equation): $\det(A - \lambda I) = 0$ — với ma trận $2 \times 2$ cho ra phương trình bậc 2 theo $\lambda$.
2. Với mỗi trị riêng $\lambda_i$, giải hệ $(A - \lambda_i I)\mathbf{v} = \mathbf{0}$ để tìm các vector riêng tương ứng. Các vector riêng của cùng một trị riêng lập thành không gian riêng (eigenspace).

**Suy ra phương trình đặc trưng (procedure).**

```math
\begin{aligned}
A\mathbf{v} = \lambda\mathbf{v}
&\iff A\mathbf{v} - \lambda\mathbf{v} = \mathbf{0} \\
&\iff A\mathbf{v} - \lambda I\mathbf{v} = \mathbf{0} \\
&\iff (A - \lambda I)\mathbf{v} = \mathbf{0}
\end{aligned}
```

Nếu $\mathbf{v} \neq \mathbf{0}$ thì hệ thuần nhất $(A - \lambda I)\mathbf{v} = \mathbf{0}$ có nghiệm không tầm thường, tức ma trận $A - \lambda I$ suy biến, nên $\lambda$ được giải chỉ từ điều kiện định thức:

$$|A - \lambda I| = 0$$

**Ví dụ.** Cho

$$A = \begin{pmatrix} -6 & 3 \\ 4 & 5 \end{pmatrix}$$

Bắt đầu với $|A - \lambda I| = 0$:

```math
\begin{aligned}
\left| \begin{pmatrix} -6 & 3 \\ 4 & 5 \end{pmatrix} - \lambda \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \right| &= 0 \\
\begin{vmatrix} -6 - \lambda & 3 \\ 4 & 5 - \lambda \end{vmatrix} &= 0 \\
(-6 - \lambda)(5 - \lambda) - 3 \times 4 &= 0 \\
\lambda^2 + \lambda - 42 &= 0 \\
(\lambda + 7)(\lambda - 6) &= 0
\end{aligned}
```

Giải ra được ==$\lambda = -7$ hoặc $\lambda = 6$==.

**Tính chất hay dùng:**

- Trị riêng của ma trận **đối xứng** luôn là **số thực**, và các vector riêng ứng với trị riêng khác nhau thì **trực giao**.
- Với ma trận đối xứng: $A = Q\Lambda Q^T$ (chéo hóa trực giao — orthogonal diagonalization), $Q$ là ma trận trực giao gồm các vector riêng trực chuẩn.
- Nếu $\mathbf{v}$ là vector riêng ứng với $\lambda$ thì $A^k\mathbf{v} = \lambda^k\mathbf{v}$.
- Tổng các trị riêng bằng vết ma trận: $\sum_i \lambda_i = \operatorname{tr}(A)$; tích các trị riêng bằng định thức: $\prod_i \lambda_i = \det(A)$.

**Liên hệ với ma trận xác định dấu (phần dưới):**

- $A$ xác định dương $\iff$ mọi trị riêng $> 0$ (tương đương $\mathbf{x}^T A \mathbf{x} > 0,\ \forall \mathbf{x} \neq \mathbf{0}$).
- Trị riêng trái dấu ($\lambda > 0$ và $\lambda < 0$) $\implies$ không xác định (indefinite) $\implies$ điểm yên ngựa (saddle point).
- Tiêu chuẩn Sylvester (thay thế khi ma trận nhỏ): xác định dương $\iff$ mọi định thức con chính góc trên-trái $> 0$.

**Liên hệ học máy:**

- **PCA**: vector riêng của ma trận hiệp phương sai là các thành phần chính, trị riêng cho biết lượng phương sai theo từng hướng.
- **Hessian**: dấu trị riêng quyết định cực tiểu / cực đại / yên ngựa.
- **Gradient descent**: learning rate an toàn cỡ $\eta < 2/\lambda_{\max}$.

> [!TIP]
> Xem chi tiết thêm ở [buổi 2](./02-06-11-buoi-2-tong-quan-machine-learning) (mục 6) và [buổi 5](./05-11-12-buoi-5-hinh-chieu-tri-rieng-vector-rieng-ma-tran-xac-dinh-duong-giai-tich-vector).
>
> Trang tương tác trực quan: [Trị riêng và vector riêng: nhìn bằng mắt](./assets/tri-rieng-vector-rieng-dau-ma-tran.html) — kéo vector để thấy $A\mathbf{v}$ đổi hướng/thay đổi độ dài ra sao, và kéo ma trận đối xứng để xem dạng toàn phương $x^T S x$ cùng dấu của ma trận (xác định dương / âm / không xác định).

</details>

## Ma trận xác định dấu (definite matrix)

Ma trận $A$ được gọi là **xác định dương** (positive definite) / **bán xác định dương** (positive semi-definite) / **xác định âm** (negative definite) / **bán xác định âm** (negative semi-definite) nếu nó thỏa mãn các điều kiện sau:

1. $A$ là ma trận vuông.
2. $A$ là ma trận đối xứng, tức $A = A^T$.
3. $\forall x \neq \theta,\ x \in \mathbb{R}^n$, dấu của dạng toàn phương $x^T A x$ thỏa mãn điều kiện tương ứng:

| Loại ma trận                                | Điều kiện với $x \neq 0$ |
| ------------------------------------------- | ------------------------ |
| Xác định dương (positive definite)          | $x^T A x > 0$            |
| Bán xác định dương (positive semi-definite) | $x^T A x \geq 0$         |
| Xác định âm (negative definite)             | $x^T A x < 0$            |
| Bán xác định âm (negative semi-definite)    | $x^T A x \leq 0$         |

> [!NOTE]
> Điểm khác biệt duy nhất giữa "xác định" và "bán xác định" là **dấu bất đẳng thức**: bản đầy đủ yêu cầu **nghiêm ngặt** ($>$, $<$), bản bán cho phép **dấu bằng** ($\geq$, $\leq$), tức tồn tại $x \neq 0$ làm dạng toàn phương bằng 0.

> [!TIP]
> Nhớ nhanh: chữ **"xác định"** = mọi giá trị đều cùng dấu **chặt**; chữ **"bán"** = cùng dấu nhưng **cho phép chạm 0**. Chữ **"dương"** hay **"âm"** nói về dấu của $x^T A x$, không phải dấu của các phần tử $a_{ij}$.

## Tính chất của ma trận xác định dương (positive definite)

- **Trị riêng dương**: $A$ xác định dương **khi và chỉ khi** tất cả trị riêng của nó là số thực dương, tức $\forall \lambda \in \sigma(A):\ \lambda > 0$.
- **Định thức dương**: nếu $A$ xác định dương thì $\det(A) > 0$.
- **Đối xứng**: mọi ma trận xác định dương đều đối xứng, tức $A = A^T$.
- **Dạng toàn phương dương**: với mọi $x \in \mathbb{R}^n$, $x^T A x > 0$.
- **Tích vô hướng dương**: với mọi $x \neq \theta$, $x^T A x > 0$.
- **Bảo toàn dưới phép biến đổi đồng dạng**: nếu $A$ xác định dương và $B$ là ma trận vuông bất kỳ thì $B^T A B$ cũng xác định dương.
- **Tích hai ma trận xác định dương**: nếu $A$ và $B$ đều xác định dương, khả nghịch và giao hoán ($AB = BA$) thì $AB$ cũng xác định dương.

## Kiểm tra ma trận xác định dấu qua trị riêng (eigenvalue)

Đây là phương pháp nhanh và phổ biến nhất: tính các trị riêng $\lambda_1, \lambda_2, \dots, \lambda_n$ của $A$ rồi nhìn dấu của chúng.

| Loại ma trận                                | Điều kiện về trị riêng                                |
| ------------------------------------------- | ----------------------------------------------------- |
| Xác định dương (positive definite)          | Tất cả trị riêng **dương** ($\lambda_i > 0$)          |
| Bán xác định dương (positive semi-definite) | Tất cả trị riêng **không âm** ($\lambda_i \geq 0$)    |
| Xác định âm (negative definite)             | Tất cả trị riêng **âm** ($\lambda_i < 0$)             |
| Bán xác định âm (negative semi-definite)    | Tất cả trị riêng **không dương** ($\lambda_i \leq 0$) |
| Không xác định (indefinite)                 | Có cả trị riêng **dương và âm**                       |

> [!NOTE]
> Trị riêng có thể là số thực hoặc phức. Với ma trận đối xứng thì trị riêng luôn là số thực, nên bảng trên áp dụng trực tiếp.

### Kiểm tra qua định thức con chính (Test 2 – tiêu chuẩn Sylvester)

**Test 2:** một phép thử khác để xét tính xác định dương của ma trận $A$ cấp $n$ là tính các ==định thức con chính== (leading principal minors) — định thức của các ma trận con vuông lấy từ góc trên-trái:

$$A_1 = \lvert a_{11} \rvert = a_{11}$$

$$A_2 = \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix}$$

$$A_3 = \begin{vmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{vmatrix}$$

Tổng quát, $A_j$ là định thức con chính cấp $j$:

$$A_j = \begin{vmatrix} a_{11} & a_{12} & \cdots & a_{1j} \\ a_{21} & a_{22} & \cdots & a_{2j} \\ \vdots & \vdots & \ddots & \vdots \\ a_{j1} & a_{j2} & \cdots & a_{jj} \end{vmatrix}, \qquad A_n = \det(A)$$

**Kết luận:**

- $A$ **xác định dương** (positive definite) $\iff$ tất cả $A_1, A_2, A_3, \dots, A_n$ đều **dương** ($A_j > 0$).
- $A$ **xác định âm** (negative definite) $\iff$ dấu của $A_j$ là $(-1)^j$ với $j = 1, 2, \dots, n$, tức dấu xen kẽ bắt đầu bằng âm: $A_1 < 0,\ A_2 > 0,\ A_3 < 0,\ A_4 > 0, \dots$
- Nếu một số $A_j$ dương và các $A_j$ còn lại bằng 0 $\implies$ $A$ **bán xác định dương** (positive semidefinite).

> [!NOTE]
> Với ma trận $2 \times 2$: $A_1 = a_{11}$ và $A_2 = \det(A)$. Do đó xác định dương $\iff a_{11} > 0$ và $\det(A) > 0$; xác định âm $\iff a_{11} < 0$ và $\det(A) > 0$ (vì $(-1)^2 = +1$).

**Ví dụ** (làm theo hướng đơn giản của slide: áp tiêu chuẩn Sylvester trực tiếp lên $A$). Xác định tính xác định dấu của

$$A = \begin{pmatrix} 6 & 5 & 12 \\ 5 & 19 & 0 \\ 12 & 3 & 7 \end{pmatrix}$$

- **Tính các định thức con chính của $A$:**

$$A_1 = 6 > 0$$

$$A_2 = \begin{vmatrix} 6 & 5 \\ 5 & 19 \end{vmatrix} = 6 \cdot 19 - 5 \cdot 5 = 114 - 25 = 89 > 0$$

$$\begin{aligned} A_3 = \det(A) &= 6(19 \cdot 7 - 0 \cdot 3) - 5(5 \cdot 7 - 0 \cdot 12) + 12(5 \cdot 3 - 19 \cdot 12) \\ &= 798 - 175 - 2556 = -1933 < 0 \end{aligned}$$

- **Kết luận:** $A_3 < 0$ nên không phải mọi $A_j$ đều dương $\implies$ $A$ ==không xác định dương== (cũng không phải bán xác định dương); $A_1 = 6 > 0$ nên dấu không xen kẽ bắt đầu bằng âm $\implies$ $A$ ==không xác định âm==. Vậy $A$ là ==không xác định (indefinite)==.

> [!NOTE]
> Slide áp tiêu chuẩn Sylvester thẳng lên $A$ mà không kiểm tra tính đối xứng, dù ví dụ này $a_{23} = 0 \neq 3 = a_{32}$ (không đối xứng). Ghi chú bám theo cách làm đơn giản của slide; cách xử lý chặt chẽ hơn về lý thuyết nằm ở khối mở rộng cuối mục.

### Sơ đồ quyết định: phân loại ma trận xác định dấu

Sơ đồ theo hướng đơn giản của slide — áp tiêu chuẩn Sylvester (hoặc xét dấu trị riêng) trực tiếp lên $A$, không xét điều kiện đối xứng:

```mermaid
flowchart LR
    A["Ma trận A cấp n × n"] --> D{"Chọn cách kiểm tra"}
    D -- "theo trị riêng" --> E["Giải phương trình đặc trưng<br/>det của A − λI bằng 0"]
    D -- "theo định thức con chính<br/>tiêu chuẩn Sylvester" --> F["Tính A₁, A₂, …, Aₙ<br/>các góc trên-trái"]
    E --> G{"Dấu của các trị riêng λᵢ"}
    G -- "mọi λ dương" --> P["Xác định dương ✅"]
    G -- "mọi λ không âm<br/>có λ bằng 0" --> PS["Bán xác định dương ✅"]
    G -- "mọi λ âm" --> N["Xác định âm ✅"]
    G -- "mọi λ không dương<br/>có λ bằng 0" --> NS["Bán xác định âm ✅"]
    G -- "vừa dương vừa âm" --> I["Không xác định<br/>điểm yên ngựa ❌"]
    F --> H{"Dấu của A₁, …, Aₙ"}
    H -- "mọi Aⱼ dương" --> P
    H -- "đan dấu, bắt đầu A₁ âm" --> N
    H -- "một số Aⱼ dương<br/>còn lại bằng 0" --> PS
    H -- "còn lại" --> I
```

> [!TIP]
> Đọc sơ đồ: chọn cách kiểm tra (trị riêng hoặc định thức con chính) rồi ==nhìn dấu để ra kết luận==. Với ma trận $2 \times 2$ hoặc $3 \times 3$ thì Sylvester nhanh hơn; với ma trận lớn hoặc đã có sẵn trị riêng thì xét dấu $\lambda_i$ trực tiếp.

<details>
<summary>Cách chặt chẽ hơn (ngoài slide): điều kiện đối xứng và phần đối xứng $S$</summary>

Theo định nghĩa, ma trận xác định dấu phải là **ma trận đối xứng** ($A = A^T$). Nếu $A$ không đối xứng thì không phân loại trực tiếp được; dạng toàn phương $x^T A x$ chỉ phụ thuộc ==phần đối xứng== (symmetric part):

$$S = \frac{A + A^T}{2}$$

vì $x^T A x = x^T S x$ với mọi $x$. Với ví dụ trên, $A$ không đối xứng ($a_{23} = 0 \neq 3 = a_{32}$), $\operatorname{tr}(S) = 32 > 0$ và $\det(S) = -\frac{3893}{2} < 0$, nên $S$ có cả trị riêng dương lẫn âm $\implies$ không xác định. Kết luận cuối cùng vẫn trùng với cách làm đơn giản ở trên.

Sơ đồ đầy đủ: kiểm tra điều kiện tiên quyết (vuông, đối xứng) → chọn một trong hai cách kiểm tra (trị riêng hoặc định thức con chính) → nhìn dấu để ra kết luận.

```mermaid
flowchart LR
    A["Ma trận A cấp n × n"] --> B{"A có vuông?"}
    B -- "không" --> X1["Không xét được<br/>tính xác định dấu"]
    B -- "có" --> C{"A đối xứng?<br/>A = Aᵀ"}
    C -- "không" --> C1["Lấy phần đối xứng<br/>S = 0.5 × A + Aᵀ<br/>rồi xét S"]
    C1 --> D
    C -- "có" --> D{"Chọn cách kiểm tra"}
    D -- "theo trị riêng" --> E["Giải phương trình đặc trưng<br/>det của A − λI bằng 0"]
    D -- "theo định thức con chính<br/>tiêu chuẩn Sylvester" --> F["Tính A₁, A₂, …, Aₙ<br/>các góc trên-trái"]
    E --> G{"Dấu của các trị riêng λᵢ"}
    G -- "mọi λ dương" --> P["Xác định dương ✅"]
    G -- "mọi λ không âm<br/>có λ bằng 0" --> PS["Bán xác định dương ✅"]
    G -- "mọi λ âm" --> N["Xác định âm ✅"]
    G -- "mọi λ không dương<br/>có λ bằng 0" --> NS["Bán xác định âm ✅"]
    G -- "vừa dương vừa âm" --> I["Không xác định<br/>điểm yên ngựa ❌"]
    F --> H{"Dấu của A₁, …, Aₙ"}
    H -- "mọi Aⱼ dương" --> P
    H -- "đan dấu, bắt đầu A₁ âm" --> N
    H -- "có Aⱼ bằng 0<br/>phần còn lại dương" --> PS
    H -- "dấu hỗn hợp khác" --> I
```

> [!TIP]
> Đọc sơ đồ theo hai câu hỏi: ==ma trận có hợp lệ để phân loại không== (vuông, đối xứng) và ==dấu của đại lượng kiểm tra ra sao== (trị riêng hoặc định thức con chính).

</details>

### Trị riêng lúc dương lúc âm kết luận gì?

Nếu ma trận đối xứng $A$ có **cả trị riêng dương lẫn trị riêng âm** ($\exists \lambda_i > 0$ và $\exists \lambda_j < 0$) thì kết luận:

==$A$ là ma trận không xác định (indefinite).==

- Dạng toàn phương $x^T A x$ **đổi dấu** tùy theo $x$: có hướng làm nó dương, có hướng làm nó âm.
- Nhìn qua chéo hóa $A = Q\Lambda Q^T$, đặt $y = Q^T x$ thì:

$$x^T A x = \sum_i \lambda_i y_i^2$$

Chỉ cần một $\lambda_i > 0$ (chọn $x$ theo vector riêng đó → giá trị $> 0$) và một $\lambda_j < 0$ (chọn theo vector riêng kia → giá trị $< 0$) là dạng toàn phương đổi dấu.

**Liên hệ Hessian / tối ưu:** nếu đây là **Hessian tại một điểm tới hạn** ($\nabla L = 0$) thì điểm đó là ==điểm yên ngựa (saddle point)== — không phải cực tiểu, cũng không phải cực đại: hàm cong lên theo hướng có $\lambda > 0$, cong xuống theo hướng có $\lambda < 0$. Hàm cũng **không lồi** (không thể là cực tiểu toàn cục đảm bảo).

Phân biệt 3 trường hợp theo dấu trị riêng:

| Trị riêng                     | Loại ma trận                | Ý nghĩa tại điểm tới hạn       |
| ----------------------------- | --------------------------- | ------------------------------ |
| Tất cả $> 0$                  | Xác định dương              | Cực tiểu địa phương            |
| Tất cả $< 0$                  | Xác định âm                 | Cực đại địa phương             |
| Có cả $> 0$ và $< 0$          | Không xác định (indefinite) | Điểm yên ngựa                  |
| Tất cả $\geq 0$ (có số $= 0$) | Nửa xác định dương          | Cần xét bậc cao hơn (suy biến) |

## Giải tích vector: hàm nhiều biến và gradient

**Học máy (Machine learning)** là việc giải một ==bài toán tối ưu hóa (optimization problem)== mà các biến chính là ==các tham số (parameters) của một mô hình (model)== cho trước.

Để giải bài toán tối ưu hóa, ta cần ==thông tin gradient (gradient information)==.

Khái niệm trung tâm của chương này là hàm số (function), thường được viết dưới dạng (với $D$ biến):

$$f: \mathbb{R}^D \to \mathbb{R}$$

$$\mathbf{x} \mapsto f(\mathbf{x})$$

- Đầu vào: $\mathbf{x} \in \mathbb{R}^D$ — vector $D$ tham số (variables/parameters) của mô hình.
- Đầu ra: $f(\mathbf{x}) \in \mathbb{R}$ — một số thực (vô hướng), ví dụ ==giá trị hàm mất mát (loss)== cần tối thiểu hóa.

## Đạo hàm của hàm một biến (differentiation of univariate functions)

**Thương sai (difference quotient).** Độ dốc trung bình (average slope) của $f$ giữa $x$ và $x + \partial x$:

$$\frac{\partial y}{\partial x} := \frac{f(x + \partial x) - f(x)}{\partial x}$$

(Slide ký hiệu gia số là $\partial x$; cách viết thông thường là $\Delta x$, với $\partial y = f(x + \Delta x) - f(x)$.)

**Đạo hàm (derivative).** Đạo hàm chỉ ==hướng dốc lên nhanh nhất (steepest ascent)== của $f$:

$$\frac{df}{dx} := \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

Khi không gây nhầm lẫn, ta thường viết gọn $f' = \dfrac{df}{dx}$.

**Ý nghĩa hình học:**

- $\Delta x$, $\Delta y$ trên đồ thị $y(x)$ là độ thay đổi theo hai trục; tỉ số $\dfrac{\Delta y}{\Delta x}$ là độ dốc của cát tuyến (độ dốc trung bình).
- Cho $h \to 0$, cát tuyến tiến tới ==tiếp tuyến (tangent)== tại $(x_0, y_0)$; đạo hàm $y'(x_0)$ là độ dốc của tiếp tuyến.
- Phương trình tiếp tuyến tại $(x_0, y_0)$:

$$y = y'(x_0)(x - x_0) + y_0$$

## Chuỗi Taylor (Taylor series)

**Ý tưởng:** biểu diễn một hàm số thành ==tổng vô hạn các số hạng==, dùng các ==đạo hàm của hàm tại $x_0$==.

**Đa thức Taylor (Taylor polynomial).** Đa thức Taylor bậc $n$ của $f: \mathbb{R} \to \mathbb{R}$ tại $x_0$ là:

$$T_n(x) := \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k$$

trong đó $f^{(k)}(x_0)$ là ==đạo hàm cấp $k$== của $f$ tại $x_0$ (quy ước $f^{(0)} = f$, $0! = 1$).

**Chuỗi Taylor (Taylor series).** Với hàm trơn $f \in \mathcal{C}^\infty$ (khả vi vô hạn lần), chuỗi Taylor của $f$ tại $x_0$ là:

$$T_\infty(x) := \sum_{k=0}^{\infty} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k$$

Nếu $f(x) = T_\infty(x)$ thì $f$ được gọi là ==hàm giải tích (analytic)==.

> [!NOTE]
> Đa thức Taylor $T_n$ là bản cắt ngắn (truncated) của chuỗi Taylor ở bậc $n$ — càng tăng $n$, $T_n(x)$ càng xấp xỉ $f(x)$ tốt hơn quanh $x_0$. Khai triển tại $x_0 = 0$ còn gọi là chuỗi Maclaurin (Maclaurin series).

## Xấp xỉ hàm: tuyến tính hóa và khai triển Taylor nhiều biến (function approximation: linearization and more)

**Xấp xỉ bậc một (first-order approximation)** của $f(\mathbf{x})$ — tức ==tuyến tính hóa (linearization)== bằng cách lấy hai số hạng đầu của chuỗi Taylor:

$$f(\mathbf{x}) \approx f(\mathbf{x}_0) + (\nabla_{\mathbf{x}} f)(\mathbf{x}_0)(\mathbf{x} - \mathbf{x}_0)$$

trong đó $(\nabla_{\mathbf{x}} f)(\mathbf{x}_0)$ là gradient của $f$ tại $\mathbf{x}_0$. Đây chính là mặt phẳng tiếp xúc (tangent hyperplane) với đồ thị hàm tại $\mathbf{x}_0$.

**Chuỗi Taylor nhiều biến (multivariate Taylor series)** cho $f: \mathbb{R}^D \to \mathbb{R}$ tại $\mathbf{x}_0$:

$$f(\mathbf{x}) = \sum_{k=0}^{\infty} \frac{D_{\mathbf{x}}^k f(\mathbf{x}_0)}{k!}\,\delta^k, \qquad \delta := \mathbf{x} - \mathbf{x}_0$$

trong đó $D_{\mathbf{x}}^k f(\mathbf{x}_0)$ là ==đạo hàm cấp $k$ của $f$ theo $\mathbf{x}$==, tính tại $\mathbf{x}_0$.

- ==Tổng riêng (partial sum)== đến bậc $n$ có thể dùng làm xấp xỉ của $f(\mathbf{x})$.
- $D_{\mathbf{x}}^k f(\mathbf{x}_0)$ và $\delta^k$ là ==tensor cấp $k$== (kth order tensor), tức mảng $k$ chiều.
- $\delta^k$ là ==tích ngoài $k$ lần (k-fold outer product)==, ký hiệu $\otimes$. Ví dụ: $\delta^2 = \delta \otimes \delta = \delta\delta^T$, $\delta^3 = \delta \otimes \delta \otimes \delta$.

## Đạo hàm riêng và gradient (partial differentiation and gradients)

Xét $f: \mathbb{R}^n \to \mathbb{R}$.

**Gradient của $f$ theo $\mathbf{x}$, ký hiệu $\nabla_{\mathbf{x}} f$:** ==thay đổi từng biến một, giữ các biến còn lại cố định==.

**Đạo hàm riêng (partial derivative).** Với $f: \mathbb{R}^n \to \mathbb{R}$:

$$\frac{\partial f}{\partial x_1} = \lim_{h \to 0} \frac{f(x_1 + h, x_2, \dots, x_n) - f(\mathbf{x})}{h}$$

$$\vdots$$

$$\frac{\partial f}{\partial x_n} = \lim_{h \to 0} \frac{f(x_1, x_2, \dots, x_n + h) - f(\mathbf{x})}{h}$$

**Gradient.** Lấy các đạo hàm riêng và ==gom chúng thành vector hàng==:

$$\nabla_{\mathbf{x}} f = \frac{df}{d\mathbf{x}} = \begin{pmatrix} \dfrac{\partial f(\mathbf{x})}{\partial x_1} & \cdots & \dfrac{\partial f(\mathbf{x})}{\partial x_n} \end{pmatrix} \in \mathbb{R}^{1 \times n}$$

> [!NOTE]
> Slide định nghĩa gradient là **vector hàng** ($\mathbb{R}^{1 \times n}$). Một số tài liệu (và nhiều thư viện học máy) dùng quy ước vector cột — cần để ý quy ước khi nhân ma trận. Ý nghĩa vẫn như ở hàm một biến: gradient chỉ ==hướng tăng nhanh nhất== của $f$; đi ngược gradient là hướng giảm nhanh nhất (cơ sở của gradient descent).

> [!NOTE]
> Trên lớp cô ghi chú thêm trường hợp tổng quát (ngoài $f: \mathbb{R}^n \to \mathbb{R}$):
>
> - $f: \mathbb{R}^n \to \mathbb{R}^m$ — đầu ra là vector $m$ chiều. Đạo hàm bậc một là ==ma trận Jacobian== cỡ $m \times n$: mỗi hàng là gradient của một thành phần đầu ra.
> - $f: \mathbb{R}^{m \times n} \to \mathbb{R}$ — đầu vào là ma trận. Đạo hàm là một ma trận cùng cỡ $m \times n$, gồm đạo hàm riêng theo từng phần tử.
>
> Khi $m = 1$, ma trận Jacobian thu về đúng gradient vector hàng $\mathbb{R}^{1 \times n}$ ở trên.

## Gradient của hàm trị vector (gradients of vector-valued function)

Với hàm $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$ và vector $\mathbf{x} = (x_1 \ \dots \ x_n)^T \in \mathbb{R}^n$, hàm trị vector (vector-valued function) là:

$$\mathbf{f}(\mathbf{x}) = \begin{pmatrix} f_1(\mathbf{x}) \\ \vdots \\ f_m(\mathbf{x}) \end{pmatrix} \in \mathbb{R}^m$$

**Đạo hàm riêng theo $x_i$** là một ==vector cột==:

$$\frac{\partial \mathbf{f}}{\partial x_i} = \begin{pmatrix} \dfrac{\partial f_1}{\partial x_i} \\ \vdots \\ \dfrac{\partial f_m}{\partial x_i} \end{pmatrix} \in \mathbb{R}^m$$

**Gradient (hay Jacobian)** gom các vector cột đó lại:

$$J = \nabla_{\mathbf{x}} \mathbf{f} = \frac{d\mathbf{f}(\mathbf{x})}{d\mathbf{x}} = \begin{pmatrix} \dfrac{\partial \mathbf{f}(\mathbf{x})}{\partial x_1} & \cdots & \dfrac{\partial \mathbf{f}(\mathbf{x})}{\partial x_n} \end{pmatrix} = \begin{pmatrix} \dfrac{\partial f_1}{\partial x_1} & \cdots & \dfrac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \dfrac{\partial f_m}{\partial x_1} & \cdots & \dfrac{\partial f_m}{\partial x_n} \end{pmatrix} \in \mathbb{R}^{m \times n}$$

> [!NOTE]
> Với hàm $\mathbb{R}^n \to \mathbb{R}^m$, ==Jacobian là ma trận $m \times n$==: $m$ hàng ứng với $m$ thành phần đầu ra, $n$ cột ứng với $n$ biến đầu vào. Cụ thể, ==mỗi cột là $\partial \mathbf{f}/\partial x_i$== (đạo hàm của cả vector đầu ra theo một biến), còn mỗi hàng là gradient của một thành phần $f_j$ theo toàn bộ $\mathbf{x}$. Khi $m = 1$ (đầu ra vô hướng), Jacobian thu về gradient vector hàng ở phần trước.

> [!WARNING]
> ==Bắt BUỘC phải tính được ma trận JACOBIAN== vì phần tìm cực trị chiếm ==2/5 điểm==.

**Ví dụ.** Cho ba hàm

$$u(x,y,z) = 9x^2y^2 + ze^x, \quad v(x,y,z) = xy + x^2y^3 + 2z, \quad w(x,y,z) = \cos(x)\sin(z)e^y$$

Tính ma trận Jacobian và đánh giá tại điểm $(0, 0, 0)$.

<details>
<summary>Lời giải</summary>

Xem $\mathbf{f} = (u, v, w)^T: \mathbb{R}^3 \to \mathbb{R}^3$. Ma trận Jacobian là $3 \times 3$: hàng 1–3 lần lượt là gradient của $u, v, w$; cột 1–3 ứng với $x, y, z$.

Ký hiệu gọn: $u'_x = \dfrac{\partial u}{\partial x}$, $u'_y = \dfrac{\partial u}{\partial y}$, $u'_z = \dfrac{\partial u}{\partial z}$, tương tự cho $v, w$.

**Đạo hàm riêng:**

$$u'_x = 18xy^2 + ze^x, \qquad u'_y = 18x^2y, \qquad u'_z = e^x$$

$$v'_x = y + 2xy^3, \qquad v'_y = x + 3x^2y^2, \qquad v'_z = 2$$

$$w'_x = -\sin(x)\sin(z)e^y, \qquad w'_y = \cos(x)\sin(z)e^y, \qquad w'_z = \cos(x)\cos(z)e^y$$

**Ma trận Jacobian tổng quát:**

$$J(x,y,z) = \begin{pmatrix} u'_x & u'_y & u'_z \\ v'_x & v'_y & v'_z \\ w'_x & w'_y & w'_z \end{pmatrix} = \begin{pmatrix} 18xy^2 + ze^x & 18x^2y & e^x \\ y + 2xy^3 & x + 3x^2y^2 & 2 \\ -\sin(x)\sin(z)e^y & \cos(x)\sin(z)e^y & \cos(x)\cos(z)e^y \end{pmatrix}$$

**Tại $(0, 0, 0)$:** $\sin 0 = 0$, $\cos 0 = 1$, $e^0 = 1$, các số hạng chứa $x, y, z$ đều triệt tiêu:

$$J(0,0,0) = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 2 \\ 0 & 0 & 1 \end{pmatrix}$$

</details>

**Ví dụ: hàm tuyến tính $\mathbf{f}(\mathbf{x}) = A\mathbf{x}$.** Cho $\mathbf{f}(\mathbf{x}) = A\mathbf{x}$ với $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$, $A \in \mathbb{R}^{m \times n}$, $\mathbf{x} \in \mathbb{R}^n$. Thành phần thứ $i$:

$$f_i(\mathbf{x}) = \sum_{j=1}^{n} A_{ij}x_j \implies \frac{\partial f_i}{\partial x_j} = A_{ij}$$

Do đó ma trận Jacobian:

$$\frac{d\mathbf{f}}{d\mathbf{x}} = \begin{pmatrix} \dfrac{\partial f_1}{\partial x_1} & \cdots & \dfrac{\partial f_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \dfrac{\partial f_m}{\partial x_1} & \cdots & \dfrac{\partial f_m}{\partial x_n} \end{pmatrix} = \begin{pmatrix} A_{11} & \cdots & A_{1n} \\ \vdots & \ddots & \vdots \\ A_{m1} & \cdots & A_{mn} \end{pmatrix} = A$$

Tức ==gradient/Jacobian của $\mathbf{f}(\mathbf{x}) = A\mathbf{x}$ theo $\mathbf{x}$ chính là $A$==.

## Gradient của hàm biến ma trận (gradient of vectors for matrices)

Xét $\mathbf{f}(\mathbf{x}) = A\mathbf{x}$ với $\mathbf{f} \in \mathbb{R}^m$, $A \in \mathbb{R}^{m \times n}$, $\mathbf{x} \in \mathbb{R}^n$. Câu hỏi: $\dfrac{d\mathbf{f}}{dA} = ?$

- $\dfrac{d\mathbf{f}}{dA}$ là mảng kích thước $m \times (m \times n)$:

$$\frac{d\mathbf{f}}{dA} \in \mathbb{R}^{m \times (m \times n)}$$

$$\frac{d\mathbf{f}}{dA} = \begin{pmatrix} \dfrac{\partial f_1}{\partial A} \\ \vdots \\ \dfrac{\partial f_m}{\partial A} \end{pmatrix}, \qquad \frac{\partial f_i}{\partial A} \in \mathbb{R}^{1 \times (m \times n)}$$

**Tính $\dfrac{\partial f_i}{\partial A}$.** Từ $f_i = \displaystyle\sum_{j=1}^{n} A_{ij}x_j$, $i = 1, \dots, m$:

$$\frac{\partial f_i}{\partial A_{iq}} = x_q$$

- Theo hàng $i$ của $A$ (ký hiệu $A_{i\cdot}$): $\dfrac{\partial f_i}{\partial A_{i\cdot}} = \mathbf{x}^T \in \mathbb{R}^{1 \times 1 \times n}$.
- Theo hàng $k \neq i$: $\dfrac{\partial f_i}{\partial A_{k\cdot}} = \mathbf{0}^T \in \mathbb{R}^{1 \times 1 \times n}$, $k \neq i$.

Xếp các khối theo hàng của $A$:

$$\frac{\partial f_i}{\partial A} = \begin{pmatrix} \mathbf{0}^T \\ \vdots \\ \mathbf{x}^T \\ \vdots \\ \mathbf{0}^T \end{pmatrix} \in \mathbb{R}^{1 \times (m \times n)}$$

với $\mathbf{x}^T$ nằm ở vị trí thứ $i$ (hàng $i$ của $A$), các hàng còn lại là $\mathbf{0}^T$.

## Một số công thức đạo hàm ma trận thường dùng

Các công thức theo quy ước vector hàng như trên slide:

```math
\begin{aligned}
\frac{\partial}{\partial X}\mathbf{f}(X)^T &= \left(\frac{\partial \mathbf{f}(X)}{\partial X}\right)^T \\
\frac{\partial}{\partial X}\operatorname{tr}(\mathbf{f}(X)) &= \operatorname{tr}\left(\frac{\partial \mathbf{f}(X)}{\partial X}\right) \\
\frac{\partial}{\partial X}\det(\mathbf{f}(X)) &= \det(\mathbf{f}(X))\operatorname{tr}\left(\mathbf{f}(X)^{-1}\frac{\partial \mathbf{f}(X)}{\partial X}\right) \\
\frac{\partial}{\partial X}\mathbf{f}(X)^{-1} &= -\mathbf{f}(X)^{-1}\frac{\partial \mathbf{f}(X)}{\partial X}\mathbf{f}(X)^{-1} \\
\frac{\partial}{\partial X}\mathbf{a}^T X^{-1}\mathbf{b} &= -(X^{-1})^T\mathbf{a}\mathbf{b}^T(X^{-1})^T
\end{aligned}
```

```math
\begin{aligned}
\frac{\partial \mathbf{x}^T\mathbf{a}}{\partial \mathbf{x}} &= \mathbf{a}^T \\
\frac{\partial \mathbf{a}^T\mathbf{x}}{\partial \mathbf{x}} &= \mathbf{a}^T \\
\frac{\partial \mathbf{a}^T X\mathbf{b}}{\partial X} &= \mathbf{a}\mathbf{b}^T \\
\frac{\partial \mathbf{x}^T B\mathbf{x}}{\partial \mathbf{x}} &= \mathbf{x}^T(B + B^T) \\
\frac{\partial}{\partial \mathbf{s}}(\mathbf{x} - A\mathbf{s})^T W(\mathbf{x} - A\mathbf{s}) &= -2(\mathbf{x} - A\mathbf{s})^T W A
\end{aligned}
```

> [!NOTE]
> Dòng cuối chính là gradient của ==hàm mất mát bình phương có trọng số (weighted least squares)== theo $\mathbf{s}$: $\nabla_{\mathbf{s}}\big((\mathbf{x} - A\mathbf{s})^T W(\mathbf{x} - A\mathbf{s})\big)$, khi $W$ đối xứng. Đặt bằng 0 cho phương trình chuẩn (normal equation) của linear regression.

## Các quy tắc đạo hàm riêng (rules for partial differentiation)

**Quy tắc tích (product rule):**

$$\frac{\partial}{\partial \mathbf{x}}\big(f(\mathbf{x})g(\mathbf{x})\big) = \frac{\partial f}{\partial \mathbf{x}}g(\mathbf{x}) + f(\mathbf{x})\frac{\partial g}{\partial \mathbf{x}}$$

**Quy tắc tổng (sum rule):**

$$\frac{\partial}{\partial \mathbf{x}}\big(f(\mathbf{x}) + g(\mathbf{x})\big) = \frac{\partial f}{\partial \mathbf{x}} + \frac{\partial g}{\partial \mathbf{x}}$$

**Quy tắc chuỗi (chain rule):**

$$\frac{\partial}{\partial \mathbf{x}}g(f(\mathbf{x})) = \frac{\partial g}{\partial f}\frac{\partial f}{\partial \mathbf{x}}$$

> [!TIP]
> Quy tắc chuỗi là ==nền tảng của lan truyền ngược (backpropagation)==: mỗi lớp của mạng nơ-ron là một hàm lồng nhau, đạo hàm của hàm hợp bằng tích các đạo hàm thành phần theo chuỗi.

> [!WARNING]
> ==PHẢI THUỘC CÁC ĐẠO HÀM CƠ BẢN MỚI ĐI THI ĐƯỢC.==

**Ví dụ — đạo hàm toàn phần theo $t$.** Cho $f: \mathbb{R}^2 \to \mathbb{R}$ là hàm hai biến $x_1, x_2$, trong đó $x_1(t)$ và $x_2(t)$ là các hàm của $t$. Áp dụng quy tắc chuỗi:

$$\frac{df}{dt} = \frac{\partial f}{\partial x_1}\frac{dx_1}{dt} + \frac{\partial f}{\partial x_2}\frac{dx_2}{dt}$$

Tổng quát với $n$ biến $x_i = x_i(t)$:

$$\frac{df}{dt} = \sum_{i=1}^{n} \frac{\partial f}{\partial x_i}\frac{dx_i}{dt}$$

> [!NOTE]
> Đây là ==đạo hàm toàn phần (total derivative)== theo $t$, khác với đạo hàm riêng $\dfrac{\partial f}{\partial x_i}$ (chỉ xét một biến, giữ các biến khác cố định). Trực giác: $f$ thay đổi theo từng biến, nhân với tốc độ biến đó thay đổi theo $t$, rồi cộng lại.

## Đạo hàm cấp cao và ma trận Hessian (higher-order derivatives)

**Đạo hàm riêng cấp hai** (với $f(x, y)$):

$$f_{xx} = (f_x)_x = \frac{\partial}{\partial x}\frac{\partial f}{\partial x} = \frac{\partial^2 f}{\partial x^2}$$

$$f_{xy} = (f_x)_y = \frac{\partial}{\partial y}\frac{\partial f}{\partial x} = \frac{\partial^2 f}{\partial x \partial y}$$

$$f_{yy} = (f_y)_y = \frac{\partial}{\partial y}\frac{\partial f}{\partial y} = \frac{\partial^2 f}{\partial y^2}$$

$$f_{yx} = (f_y)_x = \frac{\partial}{\partial x}\frac{\partial f}{\partial y} = \frac{\partial^2 f}{\partial y \partial x}$$

==Nếu $f_{xy}$ và $f_{yx}$ liên tục thì $f_{xy} = f_{yx}$== — đạo hàm riêng hỗn hợp không phụ thuộc thứ tự lấy đạo hàm.

**Với $f: \mathbb{R}^n \to \mathbb{R}$.** Gradient là vector hàng:

$$\nabla_{\mathbf{x}} f = \frac{df}{d\mathbf{x}} = \begin{pmatrix} \dfrac{\partial f(\mathbf{x})}{\partial x_1} & \cdots & \dfrac{\partial f(\mathbf{x})}{\partial x_n} \end{pmatrix} \in \mathbb{R}^{1 \times n}$$

Nếu $f$ khả vi hai lần (twice-differentiable), ==thứ tự lấy đạo hàm không quan trọng==. Ma trận **Hessian** $H_{\mathbf{x}} f$ (cỡ $n \times n$, đối xứng):

$$H_{\mathbf{x}} f = \begin{pmatrix} \dfrac{\partial^2 f}{\partial x_1^2} & \dfrac{\partial^2 f}{\partial x_1 \partial x_2} & \cdots & \dfrac{\partial^2 f}{\partial x_1 \partial x_n} \\ \vdots & \vdots & \ddots & \vdots \\ \dfrac{\partial^2 f}{\partial x_n \partial x_1} & \dfrac{\partial^2 f}{\partial x_n \partial x_2} & \cdots & \dfrac{\partial^2 f}{\partial x_n^2} \end{pmatrix} \in \mathbb{R}^{n \times n}$$

**Với $f: \mathbb{R}^n \to \mathbb{R}^m$:** $\nabla_{\mathbf{x}} f \in \mathbb{R}^{m \times n}$, do đó $H_{\mathbf{x}} f \in \mathbb{R}^{m \times n \times n}$ (a tensor).

> [!WARNING]
> ==Đi thi cô chỉ cho đến đạo hàm cấp 2 $H_{\mathbf{x}} f$ với $f: \mathbb{R}^n \to \mathbb{R}$ thôi.== Phần $H_{\mathbf{x}} f \in \mathbb{R}^{m \times n \times n}$ (tensor) cho hàm trị vector chỉ để biết.

> [!TIP]
> Liên hệ phần ma trận xác định dấu: Hessian là ma trận đối xứng nên dùng ==trị riêng== hoặc ==định thức con chính (Test 2)== để phân loại điểm tới hạn — xác định dương → cực tiểu, xác định âm → cực đại, không xác định → điểm yên ngựa.
