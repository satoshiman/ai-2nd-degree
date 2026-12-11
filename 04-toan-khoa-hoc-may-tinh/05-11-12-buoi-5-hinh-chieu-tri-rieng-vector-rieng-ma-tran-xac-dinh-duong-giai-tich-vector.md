---
title: "Buổi 5 – Hình chiếu vuông góc, Trị riêng, Vector riêng, Ma trận xác định dương (âm), Giải tích vector"
description: "Ghi chú buổi 5 môn Toán cho Khoa học máy tính: hình chiếu vuông góc (orthogonal projection), trị riêng (eigenvalue), vector riêng (eigenvector), ma trận xác định dương/âm (positive/negative definite) và giải tích vector."
date: 2026-12-11
---

# Buổi 5 – Hình chiếu vuông góc, Trị riêng, Vector riêng, Ma trận xác định dương (âm), Giải tích vector

- **Ngày**: 11/12/2026
- **Môn**: Toán cho Khoa học máy tính (CS115.G11.CN2.TTNT)
- **Giảng viên**: Dương Việt Hằng
- **Lịch học**: Thứ 6, 18h15 – 22h00

> [!WARNING]
> **Quan trọng: nội dung buổi hôm nay có trong đề thi.** Cô nhấn mạnh các phần sau:
>
> - Phép chiếu trực giao (orthogonal projection): **chắc chắn có thi** phần chiếu lên đường thẳng và ma trận chiếu
> - Các bài tập cô cho trên lớp (vector trong đề có thể lấy từ mã số học viên)
> - Thuật toán Gram-Schmidt
>
> Ôn nhanh trước khi thi: xem phần [Ôn tập](#on-tap) cuối bài.

## Big picture: vì sao học các thành phần này

Trong học máy, ==dữ liệu là vector/ma trận== và ==huấn luyện là bài toán tối ưu== (tìm tham số $\mathbf{w}$ làm hàm mất mát $L(\mathbf{w})$ nhỏ nhất). Bốn chủ đề của buổi này trả lời bốn câu hỏi nối tiếp nhau trong quá trình đó:

| Chủ đề | Câu hỏi nó trả lời | Dùng ở đâu trong ML |
|---|---|---|
| Hình chiếu vuông góc (Orthogonal projection) | Không giải đúng được thì ==xấp xỉ tốt nhất== là gì? | Linear regression (least squares), PCA, nén/giảm chiều |
| Trị riêng, vector riêng (Eigenvalue, Eigenvector) | Ma trận "thực chất" làm gì, theo ==hướng nào quan trọng nhất==? | PCA, PageRank, spectral clustering, phân tích hội tụ |
| Ma trận xác định dương/âm (Positive/Negative definite) | Điểm tìm được là ==cực tiểu, cực đại hay điểm yên ngựa==? Hàm có lồi không? | Kiểm tra cực trị qua Hessian, hàm lồi, ma trận hiệp phương sai, kernel |
| Giải tích vector (Vector calculus) | Làm sao ==tìm hướng đi xuống== để tối ưu? | Gradient descent, backpropagation (chain rule), Jacobian, Hessian |

```mermaid
flowchart LR
    D["📊 Dữ liệu = vector, ma trận"] --> P["📐 Hình chiếu: xấp xỉ tốt nhất"]
    D --> E["🧭 Trị riêng, vector riêng: hướng quan trọng"]
    E --> PD["✅ Xác định dương: cong lên hay cong xuống"]
    G["📉 Giải tích vector: gradient, Hessian"] --> PD
    G --> O["🎯 Tối ưu hàm mất mát"]
    P --> O
    PD --> O
```

### Hình chiếu vuông góc: xấp xỉ tốt nhất

Dữ liệu thực tế có nhiễu nên hệ $\mathbf{X}\mathbf{w} = \mathbf{y}$ thường ==vô nghiệm== (nhiều phương trình hơn ẩn). Thay vì nghiệm đúng, ta tìm $\hat{\mathbf{y}} = \mathbf{X}\mathbf{w}$ **gần $\mathbf{y}$ nhất** – chính là hình chiếu vuông góc của $\mathbf{y}$ lên không gian cột của $\mathbf{X}$. Phần sai số $\mathbf{y} - \hat{\mathbf{y}}$ vuông góc với không gian đó, dẫn tới phương trình chuẩn (normal equation):

$$\mathbf{X}^\top\mathbf{X}\,\mathbf{w} = \mathbf{X}^\top\mathbf{y}$$

PCA cũng là phép chiếu: chiếu dữ liệu nhiều chiều xuống một không gian con ít chiều mà ==mất ít thông tin nhất==. Đây là phần nối tiếp tự nhiên của buổi 3–4 (tích vô hướng, góc, trực giao).

### Trị riêng, vector riêng: bộ khung của ma trận

Vector riêng là hướng mà ma trận ==chỉ kéo giãn, không xoay==: $\mathbf{A}\mathbf{v} = \lambda\mathbf{v}$. Biết các cặp $(\lambda, \mathbf{v})$ là biết ma trận "làm gì" với không gian:

- **PCA**: các thành phần chính là vector riêng của ma trận hiệp phương sai; trị riêng cho biết phương sai (lượng thông tin) theo từng hướng.
- **Chéo hóa** $\mathbf{A} = \mathbf{Q}\boldsymbol{\Lambda}\mathbf{Q}^\top$ (ma trận đối xứng): biến bài toán phức tạp thành các bài toán 1 chiều độc lập, tính $\mathbf{A}^k$ dễ dàng.
- **PageRank, spectral clustering**: kết quả chính là một vector riêng của ma trận đồ thị.
- **Gradient descent**: trị riêng của Hessian quyết định tốc độ hội tụ và learning rate tối đa (cỡ $\eta < 2/\lambda_{\max}$).

### Ma trận xác định dương: hình dạng của hàm mất mát

Ma trận đối xứng $\mathbf{A}$ ==xác định dương== nếu $\mathbf{x}^\top\mathbf{A}\mathbf{x} > 0$ với mọi $\mathbf{x} \neq \mathbf{0}$, tương đương ==mọi trị riêng đều dương== – đây là chỗ nối với phần trị riêng. Ý nghĩa trong ML:

- Hessian xác định dương tại điểm có gradient bằng 0 → **cực tiểu địa phương**; xác định âm → cực đại; trị riêng trái dấu → điểm yên ngựa (saddle point).
- Hessian nửa xác định dương ở mọi nơi → hàm **lồi** (convex), cực tiểu địa phương cũng là toàn cục, gradient descent "an toàn".
- Ma trận hiệp phương sai, ma trận Gram $\mathbf{X}^\top\mathbf{X}$, ma trận kernel trong SVM luôn nửa xác định dương.

### Giải tích vector: công cụ để tối ưu

Hàm mất mát nhận vào cả vector tham số nên cần đạo hàm theo vector:

- **Gradient** $\nabla L(\mathbf{w})$: hướng tăng nhanh nhất → đi ngược gradient để giảm loss (gradient descent).
- **Jacobian** và **chain rule** cho hàm vector lồng nhau → nền tảng của lan truyền ngược (backpropagation) trong mạng nơ-ron.
- **Hessian** $\nabla^2 L$: độ cong của hàm → kiểm tra bằng tiêu chuẩn xác định dương ở trên.

### Một ví dụ gom tất cả: Linear regression

Với $L(\mathbf{w}) = \Vert \mathbf{X}\mathbf{w} - \mathbf{y} \Vert_2^2$:

1. **Giải tích vector**: $\nabla L = 2\mathbf{X}^\top(\mathbf{X}\mathbf{w} - \mathbf{y})$, cho bằng 0 ra phương trình chuẩn.
2. **Hình chiếu**: phương trình chuẩn chính là điều kiện "sai số vuông góc với không gian cột" → $\mathbf{X}\mathbf{w}^*$ là hình chiếu của $\mathbf{y}$.
3. **Xác định dương**: Hessian $2\mathbf{X}^\top\mathbf{X}$ nửa xác định dương → $L$ lồi, nghiệm tìm được là cực tiểu toàn cục; nếu xác định dương thì nghiệm duy nhất.
4. **Trị riêng**: trị riêng của $\mathbf{X}^\top\mathbf{X}$ cho biết bài toán "dễ hay khó" (số điều kiện $\lambda_{\max}/\lambda_{\min}$) và chọn learning rate khi giải bằng gradient descent.

> [!TIP]
> Khi học từng phần, luôn tự hỏi: "phần này giúp gì cho việc ==biểu diễn dữ liệu== hay ==tối ưu hàm mất mát=="? Hầu hết kiến thức đại số tuyến tính và giải tích trong môn đều quy về một trong hai câu hỏi đó.

## Nội dung buổi học

### Chuẩn, khoảng cách, góc, trực giao trong không gian tích vô hướng tổng quát

Chuẩn (norm, hay độ dài), khoảng cách (distance), góc (angle), trực giao (orthogonal) và chuẩn hóa (normalizing) trong ==không gian tích vô hướng tổng quát (inner product space)== được định nghĩa ==song song với các khái niệm dựa trên tích vô hướng (dot product)== trong không gian Euclid $n$ chiều. Chỉ khác ở chỗ thay $\mathbf{u} \cdot \mathbf{v}$ bằng tích vô hướng tổng quát $\langle \mathbf{u}, \mathbf{v} \rangle$.

| Khái niệm | Công thức |
|---|---|
| Chuẩn (độ dài) của $\mathbf{u}$ | $\Vert \mathbf{u} \Vert = \sqrt{\langle \mathbf{u}, \mathbf{u} \rangle}$ |
| Khoảng cách giữa $\mathbf{u}$ và $\mathbf{v}$ | $d(\mathbf{u}, \mathbf{v}) = \Vert \mathbf{u} - \mathbf{v} \Vert = \sqrt{\langle \mathbf{u} - \mathbf{v}, \mathbf{u} - \mathbf{v} \rangle}$ |
| Góc giữa hai vector khác $\mathbf{0}$ | $\cos\theta = \dfrac{\langle \mathbf{u}, \mathbf{v} \rangle}{\Vert \mathbf{u} \Vert \, \Vert \mathbf{v} \Vert}, \quad 0 \le \theta \le \pi$ |
| Trực giao $(\mathbf{u} \perp \mathbf{v})$ | $\langle \mathbf{u}, \mathbf{v} \rangle = 0$ |

> [!NOTE]
> Cả bốn khái niệm đều được ==suy ra từ tích vô hướng==. Chọn tích vô hướng khác (ví dụ có trọng số $\langle \mathbf{u}, \mathbf{v} \rangle = \mathbf{u}^\top \mathbf{A} \mathbf{v}$ với $\mathbf{A}$ xác định dương) thì độ dài, khoảng cách, góc và quan hệ trực giao cũng thay đổi theo. Trực giao là điều kiện nền tảng cho phần hình chiếu vuông góc tiếp theo.

### Góc, trực giao và trực chuẩn (Angle, Orthogonal, Orthonormal)

**Vì sao định nghĩa góc được?** Theo bất đẳng thức Cauchy-Schwarz (C-S inequality) $\lvert \langle \mathbf{x}, \mathbf{y} \rangle \rvert \le \Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert$, nên với $\mathbf{x}, \mathbf{y} \neq \mathbf{0}$:

$$-1 \le \frac{\langle \mathbf{x}, \mathbf{y} \rangle}{\Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert} \le 1$$

Do đó ==tồn tại duy nhất== $\omega \in [0, \pi]$ sao cho

$$\cos\omega = \frac{\langle \mathbf{x}, \mathbf{y} \rangle}{\Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert}$$

Ta định nghĩa $\omega$ là ==góc giữa $\mathbf{x}$ và $\mathbf{y}$==.

> [!NOTE]
> Bất đẳng thức C-S chính là điều kiện để công thức góc có nghĩa: tỉ số luôn nằm trong $[-1, 1]$, đúng miền giá trị của $\cos$, và $\cos$ đơn ánh trên $[0, \pi]$ nên góc là duy nhất.

**Định nghĩa.**

- Nếu $\langle \mathbf{x}, \mathbf{y} \rangle = 0$, tức góc giữa chúng bằng $\pi/2$, ta nói $\mathbf{x}$ và $\mathbf{y}$ ==trực giao (orthogonal)==, ký hiệu $\mathbf{x} \perp \mathbf{y}$.
- Nếu thêm điều kiện $\Vert \mathbf{x} \Vert = \Vert \mathbf{y} \Vert = 1$, ta nói chúng ==trực chuẩn (orthonormal)==.

```mermaid
flowchart LR
    A["📏 Tích vô hướng ⟨x, y⟩"] --> B["📐 Góc ω qua cos ω"]
    B --> C["⊥ Trực giao: ⟨x, y⟩ = 0"]
    C --> D["⭐ Trực chuẩn: trực giao + độ dài 1"]
```

**Trực giao phụ thuộc vào tích vô hướng.** Tính trực giao được định nghĩa ==theo một tích vô hướng cho trước==, nên các tích vô hướng khác nhau có thể cho kết luận khác nhau về trực giao.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Ví dụ.** Xét $\mathbf{x} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}$, $\mathbf{y} = \begin{pmatrix} -1 \\ 1 \end{pmatrix}$ với tích vô hướng

$$\langle \mathbf{x}, \mathbf{y} \rangle = \mathbf{x}^\top \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} \mathbf{y}$$

thì $\mathbf{x}, \mathbf{y}$ ==không trực giao==:

$$\cos\omega = \frac{\langle \mathbf{x}, \mathbf{y} \rangle}{\Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert} = -\frac{1}{3} \implies \omega \approx 1.91 \text{ rad} \approx 109.5^\circ$$

<details>
<summary>Chi tiết tính toán</summary>

- $\langle \mathbf{x}, \mathbf{y} \rangle = 2 \cdot 1 \cdot (-1) + 1 \cdot 1 \cdot 1 = -1$
- $\Vert \mathbf{x} \Vert = \sqrt{\langle \mathbf{x}, \mathbf{x} \rangle} = \sqrt{2 \cdot 1 + 1 \cdot 1} = \sqrt{3}$
- $\Vert \mathbf{y} \Vert = \sqrt{\langle \mathbf{y}, \mathbf{y} \rangle} = \sqrt{2 \cdot 1 + 1 \cdot 1} = \sqrt{3}$
- $\cos\omega = \dfrac{-1}{\sqrt{3} \cdot \sqrt{3}} = -\dfrac{1}{3}$

</details>

> [!NOTE]
> Với tích vô hướng thông thường (dot product) thì $\mathbf{x}^\top \mathbf{y} = -1 + 1 = 0$, tức ==cùng hai vector này lại trực giao==. Chuẩn $\Vert \cdot \Vert$ cũng phải tính theo đúng tích vô hướng đang dùng.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Ví dụ.** Kiểm tra hai vector sau có trực giao không:

$$\mathbf{a} = \begin{bmatrix} 4 \\ 2 \\ -1 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} 1 \\ -3 \\ -2 \end{bmatrix}$$

Tính tích vô hướng (dot product):

$$\langle \mathbf{a}, \mathbf{b} \rangle = 4 \cdot 1 + 2 \cdot (-3) + (-1) \cdot (-2) = 4 - 6 + 2 = 0$$

→ $\mathbf{a} \perp \mathbf{b}$, ==hai vector trực giao==.

Tuy nhiên chúng ==chưa trực chuẩn== vì $\Vert \mathbf{a} \Vert = \sqrt{16 + 4 + 1} = \sqrt{21} \neq 1$ và $\Vert \mathbf{b} \Vert = \sqrt{1 + 9 + 4} = \sqrt{14} \neq 1$.

**Chuẩn hóa (Normalization):** chia mỗi vector cho chuẩn của nó để được ==vector đơn vị (unit vector)== cùng hướng, ký hiệu mũ $\hat{\mathbf{a}}$:

$$\hat{\mathbf{a}} = \frac{\mathbf{a}}{\Vert \mathbf{a} \Vert} = \frac{1}{\sqrt{21}} \begin{bmatrix} 4 \\ 2 \\ -1 \end{bmatrix} = \begin{bmatrix} 4/\sqrt{21} \\ 2/\sqrt{21} \\ -1/\sqrt{21} \end{bmatrix}$$

$$\hat{\mathbf{b}} = \frac{\mathbf{b}}{\Vert \mathbf{b} \Vert} = \frac{1}{\sqrt{14}} \begin{bmatrix} 1 \\ -3 \\ -2 \end{bmatrix} = \begin{bmatrix} 1/\sqrt{14} \\ -3/\sqrt{14} \\ -2/\sqrt{14} \end{bmatrix}$$

$\hat{\mathbf{a}}$ và $\hat{\mathbf{b}}$ vẫn trực giao (nhân vô hướng mỗi vector không đổi góc) và có độ dài 1 → ==cặp trực chuẩn được sinh ra từ phép chuẩn hóa==.

> [!TIP]
> Trực giao + chuẩn hóa = trực chuẩn. Muốn có hệ trực chuẩn, chỉ cần tìm hệ trực giao trước rồi chia từng vector cho chuẩn của nó.

#### Ví dụ trong không gian Euclid (Euclidean space)

- ==Trực giao (orthogonal) $\sim$ vuông góc (perpendicular)==.
- Hai vector $\mathbf{x}, \mathbf{y}$ trực giao khi:

$$\mathbf{x}^\top \mathbf{y} = x_1 y_1 + x_2 y_2 + \dots + x_n y_n = 0$$

**Định lý cosin (Law of Cosines)**, với $\theta$ là góc giữa $\mathbf{x}$ và $\mathbf{y}$:

$$\Vert \mathbf{x} - \mathbf{y} \Vert^2 = \Vert \mathbf{x} \Vert^2 + \Vert \mathbf{y} \Vert^2 - 2 \Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert \cos\theta$$

Hai vector trực giao có $\cos\theta = 0$, công thức trở thành ==định lý Pythagoras (Pythagoras Law)==:

$$\Vert \mathbf{x} - \mathbf{y} \Vert^2 = \Vert \mathbf{x} \Vert^2 + \Vert \mathbf{y} \Vert^2$$

Hình học: $\mathbf{x}$ (cạnh nằm ngang) và $\mathbf{y}$ (cạnh thẳng đứng) là hai cạnh góc vuông, $\mathbf{x} - \mathbf{y}$ là cạnh huyền của tam giác vuông.

**Chứng minh.** Viết bình phương chuẩn dưới dạng tích vô hướng $\Vert \mathbf{v} \Vert^2 = \mathbf{v}^\top \mathbf{v}$:

$$
\begin{aligned}
(\mathbf{x} - \mathbf{y})^\top (\mathbf{x} - \mathbf{y}) &= \mathbf{x}^\top \mathbf{x} + \mathbf{y}^\top \mathbf{y} \\
\mathbf{x}^\top \mathbf{x} + \mathbf{y}^\top \mathbf{y} - \mathbf{x}^\top \mathbf{y} - \mathbf{y}^\top \mathbf{x} &= \mathbf{x}^\top \mathbf{x} + \mathbf{y}^\top \mathbf{y} \\
\mathbf{x}^\top \mathbf{y} &= 0
\end{aligned}
$$

Bước cuối dùng $\mathbf{x}^\top \mathbf{y} = \mathbf{y}^\top \mathbf{x}$ nên $-\mathbf{x}^\top \mathbf{y} - \mathbf{y}^\top \mathbf{x} = -2\,\mathbf{x}^\top \mathbf{y} = 0$. Các bước biến đổi tương đương, nên ==Pythagoras đúng khi và chỉ khi $\mathbf{x}^\top \mathbf{y} = 0$== (hai vector trực giao).

### Ma trận trực giao (Orthogonal matrix)

**Định nghĩa.** Ma trận vuông $\mathbf{A} \in \mathbb{R}^{n \times n}$ là ==ma trận trực giao== khi và chỉ khi các cột (hoặc các hàng) của nó ==trực chuẩn (orthonormal)==, tức

$$\mathbf{A}\mathbf{A}^\top = \mathbf{I} = \mathbf{A}^\top\mathbf{A}, \quad \text{suy ra } \mathbf{A}^{-1} = \mathbf{A}^\top$$

- Có thể dùng luôn ==$\mathbf{A}^{-1} = \mathbf{A}^\top$== làm định nghĩa ma trận trực giao.
- **Tính chất 1.** $\mathbf{A}, \mathbf{B}$ trực giao $\implies$ $\mathbf{A}\mathbf{B}$ trực giao.
- **Tính chất 2.** $\mathbf{A}$ trực giao $\implies$ ==$\det(\mathbf{A}) = \pm 1$==.

<details>
<summary>Chứng minh nhanh hai tính chất</summary>

- **Tính chất 1**: $(\mathbf{A}\mathbf{B})^\top(\mathbf{A}\mathbf{B}) = \mathbf{B}^\top\mathbf{A}^\top\mathbf{A}\mathbf{B} = \mathbf{B}^\top\mathbf{I}\mathbf{B} = \mathbf{B}^\top\mathbf{B} = \mathbf{I}$.
- **Tính chất 2**: $1 = \det(\mathbf{I}) = \det(\mathbf{A}^\top\mathbf{A}) = \det(\mathbf{A}^\top)\det(\mathbf{A}) = \det(\mathbf{A})^2$, nên $\det(\mathbf{A}) = \pm 1$.

</details>

**Bảo toàn độ dài và góc.** Ánh xạ tuyến tính $\Phi: \mathbf{x} \mapsto \mathbf{A}\mathbf{x}$ với $\mathbf{A}$ trực giao ==giữ nguyên độ dài và góc== (theo tích vô hướng thông thường):

$$\Vert \Phi(\mathbf{x}) \Vert^2 = \Vert \mathbf{A}\mathbf{x} \Vert^2 = (\mathbf{A}\mathbf{x})^\top(\mathbf{A}\mathbf{x}) = \mathbf{x}^\top\mathbf{A}^\top\mathbf{A}\mathbf{x} = \mathbf{x}^\top\mathbf{x} = \Vert \mathbf{x} \Vert^2$$

$$\cos\omega = \frac{(\mathbf{A}\mathbf{x})^\top(\mathbf{A}\mathbf{y})}{\Vert \mathbf{A}\mathbf{x} \Vert \, \Vert \mathbf{A}\mathbf{y} \Vert} = \frac{\mathbf{x}^\top\mathbf{A}^\top\mathbf{A}\mathbf{y}}{\sqrt{\mathbf{x}^\top\mathbf{A}^\top\mathbf{A}\mathbf{x} \; \mathbf{y}^\top\mathbf{A}^\top\mathbf{A}\mathbf{y}}} = \frac{\mathbf{x}^\top\mathbf{y}}{\Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert}$$

Mấu chốt ở cả hai dòng: ==$\mathbf{A}^\top\mathbf{A} = \mathbf{I}$== nên mọi cụm $\mathbf{A}^\top\mathbf{A}$ đều biến mất.

Hình dung: phép biến đổi bằng ma trận trực giao chỉ ==quay hoặc lật (phản xạ)== không gian, không co giãn hay bóp méo hình.

> [!NOTE]
> Hiểu cho chính xác:
>
> - **Giữ nguyên**: độ dài từng vector, ==góc giữa các vector với nhau== sau khi cùng biến đổi, và cả khoảng cách: $\Vert \mathbf{A}\mathbf{x} - \mathbf{A}\mathbf{y} \Vert = \Vert \mathbf{A}(\mathbf{x} - \mathbf{y}) \Vert = \Vert \mathbf{x} - \mathbf{y} \Vert$.
> - **Vẫn thay đổi**: bản thân vector, vì $\mathbf{A}\mathbf{x}$ bị quay/lật sang hướng khác. Ví dụ quay $30^\circ$ thì góc giữa $\mathbf{x}$ và $\mathbf{A}\mathbf{x}$ là $30^\circ$.
> - Chỉ đúng với ==tích vô hướng thông thường==; với tích vô hướng khác như $\mathbf{x}^\top \mathbf{M} \mathbf{y}$ thì nói chung không còn bảo toàn.
> - Cột chỉ trực giao mà chưa chuẩn hóa (như $\mathbf{B}$ ở bài tập dưới) thì ==không bảo toàn độ dài==: $\mathbf{B}^\top\mathbf{B} = \text{diag}(6, 14, 21) \neq \mathbf{I}$, nên $\mathbf{B}$ co giãn vector theo từng hướng.

> [!TIP]
> Lợi ích lớn nhất: ==nghịch đảo chỉ cần chuyển vị==, không phải tính toán phức tạp. Ví dụ quen thuộc là ma trận quay $\begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}$ ($\det = 1$).

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Bài tập.** Ma trận nào là ma trận trực giao (có các cột trực chuẩn)? Tìm ma trận nghịch đảo của ma trận trực giao.

$$\mathbf{A} = \frac{1}{\sqrt{6}} \begin{bmatrix} \sqrt{3} & 1 & \sqrt{2} \\ 0 & -2 & \sqrt{2} \\ -\sqrt{3} & 1 & \sqrt{2} \end{bmatrix}, \qquad \mathbf{B} = \begin{bmatrix} 1 & 1 & -4 \\ 2 & -2 & 1 \\ 1 & 3 & 2 \end{bmatrix}$$

<details>
<summary>Lời giải</summary>

Cách làm: kiểm tra từng cặp cột có ==tích vô hướng bằng 0== (trực giao) và mỗi cột có ==chuẩn bằng 1== (chuẩn hóa).

**Ma trận $\mathbf{A}$.** Bỏ hệ số $\frac{1}{\sqrt{6}}$, các cột là $\mathbf{a}_1 = (\sqrt{3}, 0, -\sqrt{3})$, $\mathbf{a}_2 = (1, -2, 1)$, $\mathbf{a}_3 = (\sqrt{2}, \sqrt{2}, \sqrt{2})$.

- Trực giao: $\mathbf{a}_1 \cdot \mathbf{a}_2 = \sqrt{3} + 0 - \sqrt{3} = 0$, $\mathbf{a}_1 \cdot \mathbf{a}_3 = \sqrt{6} + 0 - \sqrt{6} = 0$, $\mathbf{a}_2 \cdot \mathbf{a}_3 = \sqrt{2} - 2\sqrt{2} + \sqrt{2} = 0$.
- Chuẩn: $\Vert \mathbf{a}_1 \Vert^2 = 3 + 0 + 3 = 6$, $\Vert \mathbf{a}_2 \Vert^2 = 1 + 4 + 1 = 6$, $\Vert \mathbf{a}_3 \Vert^2 = 2 + 2 + 2 = 6$. Nhân hệ số $\frac{1}{\sqrt{6}}$ thì mỗi cột có chuẩn $\frac{\sqrt{6}}{\sqrt{6}} = 1$.

→ ==$\mathbf{A}$ là ma trận trực giao==.

**Ma trận $\mathbf{B}$.** Các cột $\mathbf{b}_1 = (1, 2, 1)$, $\mathbf{b}_2 = (1, -2, 3)$, $\mathbf{b}_3 = (-4, 1, 2)$.

- Trực giao: $\mathbf{b}_1 \cdot \mathbf{b}_2 = 1 - 4 + 3 = 0$, $\mathbf{b}_1 \cdot \mathbf{b}_3 = -4 + 2 + 2 = 0$, $\mathbf{b}_2 \cdot \mathbf{b}_3 = -4 - 2 + 6 = 0$.
- Chuẩn: $\Vert \mathbf{b}_1 \Vert = \sqrt{6}$, $\Vert \mathbf{b}_2 \Vert = \sqrt{14}$, $\Vert \mathbf{b}_3 \Vert = \sqrt{21}$, đều $\neq 1$.

→ Các cột trực giao nhưng ==không trực chuẩn==, nên ==$\mathbf{B}$ không phải ma trận trực giao==. (Chia mỗi cột cho chuẩn của nó thì sẽ được ma trận trực giao.)

**Nghịch đảo của $\mathbf{A}$:** vì $\mathbf{A}$ trực giao nên $\mathbf{A}^{-1} = \mathbf{A}^\top$:

$$\mathbf{A}^{-1} = \mathbf{A}^\top = \frac{1}{\sqrt{6}} \begin{bmatrix} \sqrt{3} & 0 & -\sqrt{3} \\ 1 & -2 & 1 \\ \sqrt{2} & \sqrt{2} & \sqrt{2} \end{bmatrix}$$

</details>

> [!WARNING]
> Bẫy hay gặp: ==cột trực giao chưa đủ==, mỗi cột còn phải có chuẩn bằng 1. Tên gọi "ma trận trực giao" nhưng điều kiện thực chất là các cột **trực chuẩn**.

### Cơ sở trực chuẩn (Orthonormal basis)

- ==Cơ sở trực chuẩn== là cơ sở mà các vector ==đôi một trực giao và có độ dài bằng 1==.
- Cơ sở chuẩn tắc (standard basis) của $\mathbb{R}^n$, $\{\mathbf{e}_1, \dots, \mathbf{e}_n\}$, là cơ sở trực chuẩn.

**Câu hỏi.** Làm sao để có được một cơ sở trực chuẩn?

1. Dùng ==khử Gauss (Gaussian elimination)== để tìm cơ sở cho không gian sinh bởi một tập vector: cho tập $\{\mathbf{b}_1, \dots, \mathbf{b}_n\}$ gồm các vector cơ sở chưa trực giao, chưa chuẩn hóa, áp dụng khử Gauss lên ma trận mở rộng $(\mathbf{B}\mathbf{B}^\top \mid \mathbf{B})$.
2. Cách xây dựng trực tiếp: ==quá trình Gram-Schmidt (Gram-Schmidt process)== (học ở phần sau).

> [!NOTE]
> Liên hệ với buổi 4: với cơ sở trực chuẩn, tọa độ của $\mathbf{x}$ chỉ cần tính bằng tích vô hướng $\lambda_i = \langle \mathbf{x}, \mathbf{b}_i \rangle$, không phải giải hệ phương trình. Xếp các vector cơ sở trực chuẩn thành cột thì được đúng một ==ma trận trực giao==.

#### Thuật toán Gram-Schmidt (Gram-Schmidt algorithm)

> [!WARNING]
> **Trọng tâm thi** (cô nhấn mạnh trên lớp).

1. Cho $B = \{\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n\}$ là một cơ sở của không gian tích vô hướng $V$.
2. Đặt $B' = \{\mathbf{w}_1, \mathbf{w}_2, \dots, \mathbf{w}_n\}$ với

```math
\begin{aligned}
\mathbf{w}_1 &= \mathbf{v}_1 \\
\mathbf{w}_2 &= \mathbf{v}_2 - \frac{\langle \mathbf{v}_2, \mathbf{w}_1 \rangle}{\langle \mathbf{w}_1, \mathbf{w}_1 \rangle} \mathbf{w}_1 \\
\mathbf{w}_3 &= \mathbf{v}_3 - \frac{\langle \mathbf{v}_3, \mathbf{w}_1 \rangle}{\langle \mathbf{w}_1, \mathbf{w}_1 \rangle} \mathbf{w}_1 - \frac{\langle \mathbf{v}_3, \mathbf{w}_2 \rangle}{\langle \mathbf{w}_2, \mathbf{w}_2 \rangle} \mathbf{w}_2 \\
&\;\;\vdots \\
\mathbf{w}_n &= \mathbf{v}_n - \frac{\langle \mathbf{v}_n, \mathbf{w}_1 \rangle}{\langle \mathbf{w}_1, \mathbf{w}_1 \rangle} \mathbf{w}_1 - \frac{\langle \mathbf{v}_n, \mathbf{w}_2 \rangle}{\langle \mathbf{w}_2, \mathbf{w}_2 \rangle} \mathbf{w}_2 - \dots - \frac{\langle \mathbf{v}_n, \mathbf{w}_{n-1} \rangle}{\langle \mathbf{w}_{n-1}, \mathbf{w}_{n-1} \rangle} \mathbf{w}_{n-1}
\end{aligned}
```

   Khi đó $B'$ là ==cơ sở trực giao== của $V$.

3. Đặt $\mathbf{u}_i = \dfrac{\mathbf{w}_i}{\Vert \mathbf{w}_i \Vert}$. Khi đó $B'' = \{\mathbf{u}_1, \mathbf{u}_2, \dots, \mathbf{u}_n\}$ là ==cơ sở trực chuẩn== của $V$.

> [!TIP]
> Hiểu đơn giản: mỗi số hạng bị trừ $\frac{\langle \mathbf{v}_k, \mathbf{w}_j \rangle}{\langle \mathbf{w}_j, \mathbf{w}_j \rangle} \mathbf{w}_j$ chính là ==hình chiếu vuông góc của $\mathbf{v}_k$ lên $\mathbf{w}_j$==. Trừ hết các phần "nằm theo hướng" các vector đã có, phần còn lại của $\mathbf{v}_k$ sẽ vuông góc với tất cả chúng. Cuối cùng chia cho độ dài để chuẩn hóa.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Ví dụ.** Áp dụng Gram-Schmidt cho

$$\mathbf{v}_1 = \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}, \quad \mathbf{v}_2 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix}, \quad \mathbf{v}_3 = \begin{bmatrix} 1 \\ 1 \\ 2 \end{bmatrix}$$

(Slide ký hiệu các vector trực giao là $\mathbf{u}_i$, tương ứng với $\mathbf{w}_i$ trong thuật toán ở trên.)

```math
\begin{aligned}
\mathbf{u}_1 &= \mathbf{v}_1 = \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix} \\
\mathbf{u}_2 &= \mathbf{v}_2 - \frac{\mathbf{v}_2 \cdot \mathbf{u}_1}{\mathbf{u}_1 \cdot \mathbf{u}_1} \mathbf{u}_1 = \begin{bmatrix} 1/3 \\ 2/3 \\ 1/3 \end{bmatrix} \\
\mathbf{u}_3 &= \mathbf{v}_3 - \frac{\mathbf{v}_3 \cdot \mathbf{u}_1}{\mathbf{u}_1 \cdot \mathbf{u}_1} \mathbf{u}_1 - \frac{\mathbf{v}_3 \cdot \mathbf{u}_2}{\mathbf{u}_2 \cdot \mathbf{u}_2} \mathbf{u}_2 = \begin{bmatrix} -1/2 \\ 0 \\ 1/2 \end{bmatrix}
\end{aligned}
```

<details>
<summary>Chi tiết tính toán và chuẩn hóa</summary>

**Tính $\mathbf{u}_2$:** $\mathbf{v}_2 \cdot \mathbf{u}_1 = 1 + 0 + 1 = 2$, $\mathbf{u}_1 \cdot \mathbf{u}_1 = 3$:

$$\mathbf{u}_2 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} - \frac{2}{3} \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix} = \begin{bmatrix} 1/3 \\ 2/3 \\ 1/3 \end{bmatrix}$$

**Tính $\mathbf{u}_3$:** $\mathbf{v}_3 \cdot \mathbf{u}_1 = 1 - 1 + 2 = 2$; $\mathbf{v}_3 \cdot \mathbf{u}_2 = \frac{1}{3} + \frac{2}{3} + \frac{2}{3} = \frac{5}{3}$, $\mathbf{u}_2 \cdot \mathbf{u}_2 = \frac{1}{9} + \frac{4}{9} + \frac{1}{9} = \frac{2}{3}$ nên hệ số thứ hai là $\frac{5/3}{2/3} = \frac{5}{2}$:

$$\mathbf{u}_3 = \begin{bmatrix} 1 \\ 1 \\ 2 \end{bmatrix} - \frac{2}{3} \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix} - \frac{5}{2} \begin{bmatrix} 1/3 \\ 2/3 \\ 1/3 \end{bmatrix} = \begin{bmatrix} 1 - \frac{2}{3} - \frac{5}{6} \\ 1 + \frac{2}{3} - \frac{5}{3} \\ 2 - \frac{2}{3} - \frac{5}{6} \end{bmatrix} = \begin{bmatrix} -1/2 \\ 0 \\ 1/2 \end{bmatrix}$$

**Kiểm tra trực giao:** $\mathbf{u}_1 \cdot \mathbf{u}_2 = \frac{1}{3} - \frac{2}{3} + \frac{1}{3} = 0$, $\mathbf{u}_1 \cdot \mathbf{u}_3 = -\frac{1}{2} + 0 + \frac{1}{2} = 0$, $\mathbf{u}_2 \cdot \mathbf{u}_3 = -\frac{1}{6} + 0 + \frac{1}{6} = 0$.

**Chuẩn hóa** (bước 3) để được cơ sở trực chuẩn:

$$\hat{\mathbf{u}}_1 = \frac{1}{\sqrt{3}} \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}, \quad \hat{\mathbf{u}}_2 = \frac{1}{\sqrt{6}} \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix}, \quad \hat{\mathbf{u}}_3 = \frac{1}{\sqrt{2}} \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}$$

</details>

> [!TIP]
> Có thể ==nhân $\mathbf{u}_i$ với một hằng số== trước khi tính tiếp để tránh phân số (ví dụ dùng $(1, 2, 1)$ thay cho $(1/3, 2/3, 1/3)$): hướng không đổi nên tính trực giao vẫn giữ nguyên, kết quả sau chuẩn hóa vẫn như nhau.

### Phần bù trực giao (Orthogonal complement)

Xét không gian vector $V$ có số chiều $D$ và không gian con $U \subset V$ có số chiều $M$. ==Phần bù trực giao== $U^\perp$ là ==không gian con $(D - M)$ chiều== của $V$, chứa ==mọi vector của $V$ trực giao với mọi vector trong $U$==.

- $U \cap U^\perp = \{\mathbf{0}\}$: hai không gian chỉ chung nhau vector không.
- Mọi vector $\mathbf{x} \in V$ ==phân tích được duy nhất== thành

$$\mathbf{x} = \sum_{m=1}^{M} \lambda_m \mathbf{b}_m + \sum_{j=1}^{D-M} \psi_j \mathbf{b}_j^\perp, \quad \lambda_m, \psi_j \in \mathbb{R}$$

trong đó $(\mathbf{b}_1, \dots, \mathbf{b}_M)$ và $(\mathbf{b}_1^\perp, \dots, \mathbf{b}_{D-M}^\perp)$ lần lượt là cơ sở của $U$ và $U^\perp$.

> [!NOTE]
> Slide viết "subspace $W \subset V$" nhưng các dòng sau dùng $U$; ở đây thống nhất ký hiệu là $U$.

> [!TIP]
> Ví dụ trong $\mathbb{R}^3$ ($D = 3$): $U$ là mặt phẳng $Oxy$ ($M = 2$) thì $U^\perp$ là trục $Oz$ ($3 - 2 = 1$ chiều). Vector $\mathbf{x} = (2, 3, 5) = \underbrace{(2, 3, 0)}_{\in U} + \underbrace{(0, 0, 5)}_{\in U^\perp}$. Phần nằm trong $U$ chính là ==hình chiếu vuông góc của $\mathbf{x}$ lên $U$==, phần còn lại vuông góc với $U$.

### Hình chiếu vuông góc (Orthogonal projections)

> [!WARNING]
> **Trọng tâm thi** (cô nhấn mạnh trên lớp).

- Dữ liệu lớn (big data) thường có ==số chiều cao (high dimensional)==.
- Tuy nhiên ==phần lớn thông tin chỉ nằm trong một vài chiều==.
- ==Phép chiếu (projection)==: quá trình ==giảm số chiều== mà (hy vọng) ==không mất nhiều thông tin==.
- **Ví dụ**: chiếu tập dữ liệu 2D lên không gian con 1D.

Hình minh họa trên slide: các điểm dữ liệu 2D (màu xanh) nằm rải quanh một đường thẳng đi qua gốc tọa độ (không gian con 1D). Từ mỗi điểm kẻ đoạn ==vuông góc== xuống đường thẳng, chân đoạn vuông góc (màu cam) là hình chiếu của điểm đó. Sau khi chiếu, mỗi điểm chỉ cần ==1 con số== (vị trí trên đường thẳng) thay vì 2 tọa độ.

> [!NOTE]
> Liên hệ phần bù trực giao: mỗi điểm $\mathbf{x}$ tách thành phần nằm trên đường thẳng $U$ (hình chiếu, được giữ lại) và phần thuộc $U^\perp$ (đoạn vuông góc màu cam, bị bỏ đi). Chọn đường thẳng sao cho các đoạn vuông góc ==ngắn nhất== thì mất ít thông tin nhất; đây là ý tưởng của PCA.

#### Vì sao cần giảm chiều? (Why reduce dimensions?)

==Số chiều cao gây ra nhiều chi phí==:

- Các đặc trưng ==dư thừa và không liên quan== (redundant and irrelevant features) làm giảm hiệu năng của một số thuật toán ML.
- ==Khó diễn giải và trực quan hóa== (interpretation and visualization).
- Việc tính toán có thể trở nên ==bất khả thi== (computation may become infeasible).

#### Các cách giảm chiều (Approaches to dimensionality reduction)

1. **Chọn đặc trưng (Feature selection)**: chọn ==một tập con các đặc trưng có sẵn==, giữ nguyên không biến đổi.
2. **Chính quy hóa mô hình (Model regularization)**:
   - L2 giảm số chiều ==hiệu dụng (effective)==.
   - L1 giảm số chiều ==thực sự (actual)==.
3. **Kết hợp (ánh xạ) các đặc trưng có sẵn thành ít đặc trưng mới hơn**:
   - Tổ hợp tuyến tính (linear combination), chính là ==phép chiếu (projection)==.
   - Tổ hợp phi tuyến (nonlinear combination).

> [!NOTE]
> - L2 kéo các trọng số ==nhỏ lại gần 0== nhưng hiếm khi bằng đúng 0: đặc trưng vẫn còn, chỉ ảnh hưởng ít đi (giảm "hiệu dụng"). L1 đẩy nhiều trọng số ==về đúng 0==: đặc trưng đó bị loại hẳn (giảm "thực sự").
> - Ví dụ cách 3: tuyến tính có PCA (chiếu lên vài hướng quan trọng); phi tuyến có autoencoder, t-SNE, UMAP.

#### Chiếu lên đường thẳng (Projection onto lines, 1D subspaces)

> [!CAUTION]
> **CHẮC CHẮN CÓ THI.** Nắm vững cách suy ra công thức $\pi_U(\mathbf{x}) = \frac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2}\mathbf{b}$ và làm được ví dụ tính toán.

- Xét không gian con 1 chiều $U \subset \mathbb{R}^n$ ==sinh bởi vector cơ sở $\mathbf{b}$==.
- Với $\mathbf{x} \in \mathbb{R}^n$, hình chiếu $\pi_U(\mathbf{x})$ của $\mathbf{x}$ lên $U$ là gì (dùng tích vô hướng thông thường)?

Hình trên slide: trong $\mathbb{R}^2$, $\mathbf{x}$ tạo góc $\omega$ với đường thẳng $U$ theo hướng $\mathbf{b}$; từ đầu mút $\mathbf{x}$ kẻ đoạn vuông góc (nét đứt) xuống $U$, chân đoạn đó là $\pi_U(\mathbf{x})$.

**Suy ra công thức.** Vì $\pi_U(\mathbf{x}) \in U$ nên $\pi_U(\mathbf{x}) = \lambda\mathbf{b}$. Điều kiện chiếu vuông góc: ==phần dư $\mathbf{x} - \pi_U(\mathbf{x})$ vuông góc với $\mathbf{b}$==:

$$\langle \mathbf{x} - \pi_U(\mathbf{x}), \mathbf{b} \rangle = 0 \;\overset{\pi_U(\mathbf{x}) = \lambda\mathbf{b}}{\Longleftrightarrow}\; \langle \mathbf{x} - \lambda\mathbf{b}, \mathbf{b} \rangle = 0$$

$$\implies \lambda = \frac{\langle \mathbf{b}, \mathbf{x} \rangle}{\Vert \mathbf{b} \Vert^2} = \frac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2}, \qquad \boxed{\pi_U(\mathbf{x}) = \lambda\mathbf{b} = \frac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2}\,\mathbf{b}}$$

> [!TIP]
> - Đây chính là số hạng bị trừ trong ==Gram-Schmidt==: $\frac{\langle \mathbf{v}_k, \mathbf{w}_j \rangle}{\langle \mathbf{w}_j, \mathbf{w}_j \rangle}\mathbf{w}_j$ là hình chiếu của $\mathbf{v}_k$ lên đường thẳng sinh bởi $\mathbf{w}_j$.
> - Nếu $\Vert \mathbf{b} \Vert = 1$ thì gọn hơn: $\lambda = \mathbf{b}^\top\mathbf{x}$, $\pi_U(\mathbf{x}) = (\mathbf{b}^\top\mathbf{x})\,\mathbf{b}$.

**Ví dụ nhanh.** $\mathbf{b} = (2, 1)$, $\mathbf{x} = (1, 3)$: $\mathbf{b}^\top\mathbf{x} = 2 + 3 = 5$, $\Vert \mathbf{b} \Vert^2 = 5$ nên $\lambda = 1$, $\pi_U(\mathbf{x}) = (2, 1)$. Kiểm tra: phần dư $\mathbf{x} - \pi_U(\mathbf{x}) = (-1, 2)$ có $(-1, 2) \cdot (2, 1) = 0$, đúng là vuông góc với $\mathbf{b}$.

> [!CAUTION]
> **CHẮC CHẮN CÓ THI.** Thuộc công thức ma trận chiếu $\mathbf{P}_\pi = \frac{\mathbf{b}\mathbf{b}^\top}{\Vert \mathbf{b} \Vert^2}$ và tính được $\mathbf{P}_\pi$, $\pi_U(\mathbf{x}) = \mathbf{P}_\pi\mathbf{x}$ với vector bất kỳ.

**Ma trận chiếu (Projection matrix).** Tìm $\mathbf{P}_\pi \in \mathbb{R}^{n \times n}$ sao cho $\pi_U(\mathbf{x}) = \mathbf{P}_\pi\mathbf{x}$:

$$\pi_U(\mathbf{x}) = \lambda\mathbf{b} = \mathbf{b}\lambda = \frac{\mathbf{b}\mathbf{b}^\top}{\Vert \mathbf{b} \Vert^2}\mathbf{x}, \qquad \boxed{\mathbf{P}_\pi = \frac{\mathbf{b}\mathbf{b}^\top}{\Vert \mathbf{b} \Vert^2}}$$

Mẹo biến đổi: $\lambda$ là số nên ==đổi chỗ được== $\lambda\mathbf{b} = \mathbf{b}\lambda$; thay $\lambda = \frac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2}$ rồi dùng tính kết hợp $\mathbf{b}(\mathbf{b}^\top\mathbf{x}) = (\mathbf{b}\mathbf{b}^\top)\mathbf{x}$. Lưu ý $\mathbf{b}\mathbf{b}^\top$ là ==ma trận $n \times n$== (tích ngoài), còn $\mathbf{b}^\top\mathbf{b} = \Vert \mathbf{b} \Vert^2$ là một số.

Tiếp ví dụ trên với $\mathbf{b} = (2, 1)$:

$$\mathbf{P}_\pi = \frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}, \qquad \mathbf{P}_\pi\mathbf{x} = \frac{1}{5}\begin{bmatrix} 4 \cdot 1 + 2 \cdot 3 \\ 2 \cdot 1 + 1 \cdot 3 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \end{bmatrix}$$

khớp với kết quả $\pi_U(\mathbf{x}) = (2, 1)$ tính trực tiếp.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Bài tập.** Cho $\mathbf{b} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}$, $\mathbf{x} = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}$. Tìm ma trận chiếu $\mathbf{P}_\pi$ và hình chiếu $\pi_U(\mathbf{x})$.

<details>
<summary>Lời giải</summary>

**Bước 1: Tính $\Vert \mathbf{b} \Vert^2$ và $\mathbf{b}\mathbf{b}^\top$.**

$$\Vert \mathbf{b} \Vert^2 = \mathbf{b}^\top\mathbf{b} = 1 + 4 + 4 = 9, \qquad \mathbf{b}\mathbf{b}^\top = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}\begin{pmatrix} 1 & 2 & 2 \end{pmatrix} = \begin{pmatrix} 1 & 2 & 2 \\ 2 & 4 & 4 \\ 2 & 4 & 4 \end{pmatrix}$$

**Bước 2: Ma trận chiếu.**

$$\mathbf{P}_\pi = \frac{\mathbf{b}\mathbf{b}^\top}{\Vert \mathbf{b} \Vert^2} = \frac{1}{9}\begin{pmatrix} 1 & 2 & 2 \\ 2 & 4 & 4 \\ 2 & 4 & 4 \end{pmatrix}$$

**Bước 3: Hình chiếu.**

$$\pi_U(\mathbf{x}) = \mathbf{P}_\pi\mathbf{x} = \frac{1}{9}\begin{pmatrix} 1 + 2 + 2 \\ 2 + 4 + 4 \\ 2 + 4 + 4 \end{pmatrix} = \frac{1}{9}\begin{pmatrix} 5 \\ 10 \\ 10 \end{pmatrix} = \begin{pmatrix} 5/9 \\ 10/9 \\ 10/9 \end{pmatrix}$$

**Cách khác (nhanh hơn):** $\lambda = \dfrac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2} = \dfrac{1 + 2 + 2}{9} = \dfrac{5}{9}$, nên $\pi_U(\mathbf{x}) = \dfrac{5}{9}\begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}$, cùng kết quả.

**Kiểm tra:** phần dư $\mathbf{x} - \pi_U(\mathbf{x}) = \left(\frac{4}{9}, -\frac{1}{9}, -\frac{1}{9}\right)$ có tích vô hướng với $\mathbf{b}$ là $\frac{4}{9} - \frac{2}{9} - \frac{2}{9} = 0$, đúng là vuông góc.

</details>

> [!CAUTION]
> **Đề thi**: vector sẽ ==không cố định như $(1, 1, 1)$== mà có thể lấy từ ==mã số học viên== (các chữ số của MSHV). Cần thuộc quy trình để áp dụng cho số bất kỳ:
>
> 1. Tính $\Vert \mathbf{b} \Vert^2 = \mathbf{b}^\top\mathbf{b}$ (một số).
> 2. Tính $\mathbf{b}\mathbf{b}^\top$ (ma trận $n \times n$, phần tử hàng $i$ cột $j$ là $b_i b_j$), suy ra $\mathbf{P}_\pi = \frac{\mathbf{b}\mathbf{b}^\top}{\Vert \mathbf{b} \Vert^2}$.
> 3. Tính $\pi_U(\mathbf{x}) = \mathbf{P}_\pi\mathbf{x}$, đối chiếu bằng $\lambda = \frac{\mathbf{b}^\top\mathbf{x}}{\Vert \mathbf{b} \Vert^2}$, $\pi_U(\mathbf{x}) = \lambda\mathbf{b}$.
> 4. Kiểm tra phần dư $\mathbf{x} - \pi_U(\mathbf{x})$ vuông góc với $\mathbf{b}$ (tích vô hướng bằng 0).
>
> Nên ==giữ dạng phân số==, không làm tròn số thập phân.

#### Chiếu lên không gian con tổng quát (Projection onto general subspace)

| | $\mathbb{R}^n \to$ 1 chiều | $\mathbb{R}^n \to$ $m$ chiều ($m < n$) |
|---|---|---|
| Cơ sở | Vector cơ sở $\mathbf{b}$ | Ma trận cơ sở $\mathbf{B} = (\mathbf{b}_1, \dots, \mathbf{b}_m) \in \mathbb{R}^{n \times m}$ |
| Tọa độ | $\lambda = \dfrac{\mathbf{b}^\top\mathbf{x}}{\mathbf{b}^\top\mathbf{b}}$ | $\boldsymbol{\lambda} = (\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top\mathbf{x}$ |
| Hình chiếu | $\pi_U(\mathbf{x}) = \dfrac{\mathbf{b}\mathbf{b}^\top\mathbf{x}}{\mathbf{b}^\top\mathbf{b}}$ | $\pi_U(\mathbf{x}) = \mathbf{B}(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top\mathbf{x}$ |
| Ma trận chiếu | $\mathbf{P}_\pi = \dfrac{\mathbf{b}\mathbf{b}^\top}{\mathbf{b}^\top\mathbf{b}}$ | $\mathbf{P}_\pi = \mathbf{B}(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top$ |

- $\lambda \in \mathbb{R}^1$ và $\boldsymbol{\lambda} \in \mathbb{R}^m$ lần lượt là ==tọa độ trong không gian được chiếu lên==.
- ==$(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top$ gọi là giả nghịch đảo (pseudo-inverse)==.

> [!TIP]
> Công thức $m$ chiều là bản tổng quát của 1 chiều: thay số $\mathbf{b}^\top\mathbf{b}$ bằng ma trận $\mathbf{B}^\top\mathbf{B}$, và "chia" thành ==nhân nghịch đảo== $(\mathbf{B}^\top\mathbf{B})^{-1}$. Với $m = 1$ thì $\mathbf{B} = \mathbf{b}$, công thức tổng quát trùng đúng công thức 1 chiều. Cách suy ra tương tự: phần dư $\mathbf{x} - \mathbf{B}\boldsymbol{\lambda}$ vuông góc với mọi $\mathbf{b}_i$, tức $\mathbf{B}^\top(\mathbf{x} - \mathbf{B}\boldsymbol{\lambda}) = \mathbf{0}$, đây chính là ==phương trình chuẩn (normal equation)== của linear regression.

**Nhắc lại: công thức nghịch đảo ma trận.** Ma trận vuông $\mathbf{A}$ khả nghịch khi và chỉ khi ==$\det(\mathbf{A}) \neq 0$==.

- **Ma trận $2 \times 2$** (hay gặp nhất, vì $\mathbf{B}^\top\mathbf{B}$ có cỡ $m \times m$): ==đổi chỗ đường chéo chính, đổi dấu đường chéo phụ, chia cho định thức==

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$$

- **Tổng quát** (ma trận phụ hợp, adjugate): $\mathbf{A}^{-1} = \dfrac{1}{\det(\mathbf{A})}\,\text{adj}(\mathbf{A})$, với $\text{adj}(\mathbf{A}) = \mathbf{C}^\top$ là chuyển vị của ma trận phần bù đại số $C_{ij} = (-1)^{i+j}M_{ij}$ ($M_{ij}$ là định thức con khi bỏ hàng $i$, cột $j$).
- **Gauss-Jordan** (xem [buổi 2](./02-06-11-buoi-2-tong-quan-machine-learning)): khử $[\mathbf{A} \mid \mathbf{I}] \to [\mathbf{I} \mid \mathbf{A}^{-1}]$, tiện cho ma trận $3 \times 3$ trở lên.

> [!TIP]
> Kiểm tra nhanh: $\mathbf{A}\mathbf{A}^{-1} = \mathbf{I}$. Ví dụ $\begin{pmatrix} 3 & 3 \\ 3 & 5 \end{pmatrix} \cdot \frac{1}{6}\begin{pmatrix} 5 & -3 \\ -3 & 3 \end{pmatrix} = \frac{1}{6}\begin{pmatrix} 6 & 0 \\ 0 & 6 \end{pmatrix} = \mathbf{I}$.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Ví dụ.** Cho $U = \text{span}\left[\begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \\ 2 \end{pmatrix}\right] \subset \mathbb{R}^3$ và $\mathbf{x} = \begin{pmatrix} 6 \\ 0 \\ 0 \end{pmatrix}$. Tìm $\boldsymbol{\lambda}$, $\pi_U(\mathbf{x})$ và $\mathbf{P}_\pi$.

<details>
<summary>Lời giải</summary>

**Bước 1: Lập $\mathbf{B}$, tính $\mathbf{B}^\top\mathbf{B}$ và $\mathbf{B}^\top\mathbf{x}$.**

$$\mathbf{B} = \begin{pmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{pmatrix}, \quad \mathbf{B}^\top\mathbf{B} = \begin{pmatrix} 3 & 3 \\ 3 & 5 \end{pmatrix}, \quad \mathbf{B}^\top\mathbf{x} = \begin{pmatrix} 6 \\ 0 \end{pmatrix}$$

**Bước 2: Nghịch đảo ma trận $2 \times 2$** ($\det = 3 \cdot 5 - 3 \cdot 3 = 6$, đổi chỗ đường chéo chính, đổi dấu đường chéo phụ):

$$(\mathbf{B}^\top\mathbf{B})^{-1} = \frac{1}{6}\begin{pmatrix} 5 & -3 \\ -3 & 3 \end{pmatrix}$$

**Bước 3: Tọa độ.**

$$\boldsymbol{\lambda} = (\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top\mathbf{x} = \frac{1}{6}\begin{pmatrix} 5 & -3 \\ -3 & 3 \end{pmatrix}\begin{pmatrix} 6 \\ 0 \end{pmatrix} = \begin{pmatrix} 5 \\ -3 \end{pmatrix}$$

**Bước 4: Hình chiếu.**

$$\pi_U(\mathbf{x}) = \mathbf{B}\boldsymbol{\lambda} = 5\begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix} - 3\begin{pmatrix} 0 \\ 1 \\ 2 \end{pmatrix} = \begin{pmatrix} 5 \\ 2 \\ -1 \end{pmatrix}$$

**Bước 5: Ma trận chiếu.** Tính giả nghịch đảo trước rồi nhân $\mathbf{B}$ bên trái:

$$(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top = \frac{1}{6}\begin{pmatrix} 5 & -3 \\ -3 & 3 \end{pmatrix}\begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix} = \frac{1}{6}\begin{pmatrix} 5 & 2 & -1 \\ -3 & 0 & 3 \end{pmatrix}$$

$$\mathbf{P}_\pi = \mathbf{B}(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top = \frac{1}{6}\begin{pmatrix} 5 & 2 & -1 \\ 2 & 2 & 2 \\ -1 & 2 & 5 \end{pmatrix}$$

Đối chiếu: $\mathbf{P}_\pi\mathbf{x} = \frac{1}{6}(30, 12, -6)^\top = (5, 2, -1)^\top$, khớp bước 4.

**Kiểm tra:** phần dư $\mathbf{x} - \pi_U(\mathbf{x}) = (1, -2, 1)$ có tích vô hướng với $(1, 1, 1)$ là $1 - 2 + 1 = 0$ và với $(0, 1, 2)$ là $0 - 2 + 2 = 0$, vuông góc với cả $U$.

</details>

### Ma trận xác định dương/âm (Positive/Negative definite matrix)

**Định nghĩa.** Cho $\mathbf{A}$ là ==ma trận thực đối xứng== cỡ $n \times n$. Với mọi $\mathbf{x} \in \mathbb{R}^n$, $\mathbf{x} \neq \mathbf{0}$:

| Loại | Điều kiện |
|---|---|
| Xác định dương (positive-definite) | $\mathbf{x}^\top\mathbf{A}\mathbf{x} > 0$ |
| Nửa xác định dương (positive-semidefinite) | $\mathbf{x}^\top\mathbf{A}\mathbf{x} \ge 0$ |
| Xác định âm (negative-definite) | $\mathbf{x}^\top\mathbf{A}\mathbf{x} < 0$ |
| Nửa xác định âm (negative-semidefinite) | $\mathbf{x}^\top\mathbf{A}\mathbf{x} \le 0$ |

> [!NOTE]
> - $\mathbf{x}^\top\mathbf{A}\mathbf{x}$ là ==một số== (dạng toàn phương, quadratic form). Định nghĩa xét ==dấu của số này với mọi $\mathbf{x} \neq \mathbf{0}$==.
> - "Nửa" (semi) cho phép bằng 0. Nếu $\mathbf{x}^\top\mathbf{A}\mathbf{x}$ lúc dương lúc âm thì $\mathbf{A}$ là ==không xác định (indefinite)==.
> - Ví dụ: $\mathbf{A} = \mathbf{I}$ có $\mathbf{x}^\top\mathbf{I}\mathbf{x} = \Vert \mathbf{x} \Vert^2 > 0$ nên xác định dương.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

Cách làm chung: ==khai triển $\mathbf{x}^\top\mathbf{A}\mathbf{x}$ thành biểu thức theo $x_1, x_2$== rồi xét dấu (thường đưa về tổng các bình phương).

**Ví dụ 1.** $\mathbf{A} = \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$

$$\mathbf{x}^\top\mathbf{A}\mathbf{x} = \begin{bmatrix} x_1 & x_2 \end{bmatrix}\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} x_1 & x_2 \end{bmatrix}\begin{bmatrix} 2x_1 \\ x_2 \end{bmatrix} = 2x_1^2 + x_2^2$$

Khi $x_1 \neq 0$ hoặc $x_2 \neq 0$ (tức $\mathbf{x} \neq \mathbf{0}$) thì $2x_1^2 + x_2^2 > 0$ → ==$\mathbf{A}$ xác định dương==.

**Ví dụ 2.** $\mathbf{A} = \begin{bmatrix} 9 & -15 \\ -15 & 25 \end{bmatrix}$

$$
\begin{aligned}
\mathbf{x}^\top\mathbf{A}\mathbf{x} &= \begin{bmatrix} x_1 & x_2 \end{bmatrix}\begin{bmatrix} 9 & -15 \\ -15 & 25 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} x_1 & x_2 \end{bmatrix}\begin{bmatrix} 9x_1 - 15x_2 \\ -15x_1 + 25x_2 \end{bmatrix} \\
&= 9x_1^2 - 15x_1x_2 - 15x_1x_2 + 25x_2^2 = (3x_1 - 5x_2)^2
\end{aligned}
$$

Do đó $\mathbf{x}^\top\mathbf{A}\mathbf{x} \ge 0$ với mọi $\mathbf{x} \neq \mathbf{0}$ → ==$\mathbf{A}$ nửa xác định dương==. Nhưng $\mathbf{A}$ ==không xác định dương== vì tồn tại vector khác 0 làm biểu thức bằng 0: chọn $3x_1 = 5x_2$, ví dụ $\mathbf{x} = (5, 3)$ cho $(15 - 15)^2 = 0$.

> [!TIP]
> Ma trận $2 \times 2$ đối xứng $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ cho $\mathbf{x}^\top\mathbf{A}\mathbf{x} = ax_1^2 + 2bx_1x_2 + cx_2^2$: ==hệ số chéo $x_1x_2$ là $2b$== (hai phần tử ngoài đường chéo cộng lại). Viết thẳng được biểu thức, không cần nhân ma trận từng bước.

### Độ tương đồng cosine (Cosine similarity)

Cosine similarity chính là ==cos của góc giữa hai vector==, dùng để đo mức độ "cùng hướng" của hai vector:

$$\text{cs}(\mathbf{x}, \mathbf{y}) = \frac{\mathbf{x} \cdot \mathbf{y}}{\Vert \mathbf{x} \Vert \, \Vert \mathbf{y} \Vert} = \frac{\sum_{i=1}^{n} x_i y_i}{\sqrt{\sum_{i=1}^{n} x_i^2} \, \sqrt{\sum_{i=1}^{n} y_i^2}}$$

Giá trị nằm trong $[-1, 1]$: bằng $1$ khi cùng hướng, $0$ khi trực giao, $-1$ khi ngược hướng.

> [!WARNING]
> **Khả năng ra thi** (bài tập cô cho trên lớp).

**Ví dụ.** Cho

$$\mathbf{x} = [4, 2, 1, 2]^\top, \quad \mathbf{y} = [1, 2, 2, 0]^\top, \quad \mathbf{u} = 2\mathbf{x} = [8, 4, 2, 4]^\top, \quad \mathbf{v} = 3\mathbf{y} = [3, 6, 6, 0]^\top$$

Tính $\text{cs}(\mathbf{x}, \mathbf{y})$, $\text{cs}(\mathbf{u}, \mathbf{v})$ và so sánh với khoảng cách Euclid $d(\mathbf{x}, \mathbf{y})$, $d(\mathbf{u}, \mathbf{v})$.

<details>
<summary>Lời giải</summary>

**$\text{cs}(\mathbf{x}, \mathbf{y})$:**

- $\mathbf{x} \cdot \mathbf{y} = 4 \cdot 1 + 2 \cdot 2 + 1 \cdot 2 + 2 \cdot 0 = 10$
- $\Vert \mathbf{x} \Vert = \sqrt{16 + 4 + 1 + 4} = \sqrt{25} = 5$
- $\Vert \mathbf{y} \Vert = \sqrt{1 + 4 + 4 + 0} = \sqrt{9} = 3$

$$\text{cs}(\mathbf{x}, \mathbf{y}) = \frac{10}{5 \cdot 3} = \frac{2}{3} \approx 0.667$$

**$\text{cs}(\mathbf{u}, \mathbf{v})$:**

- $\mathbf{u} \cdot \mathbf{v} = 8 \cdot 3 + 4 \cdot 6 + 2 \cdot 6 + 4 \cdot 0 = 60$
- $\Vert \mathbf{u} \Vert = \sqrt{64 + 16 + 4 + 16} = \sqrt{100} = 10$
- $\Vert \mathbf{v} \Vert = \sqrt{9 + 36 + 36 + 0} = \sqrt{81} = 9$

$$\text{cs}(\mathbf{u}, \mathbf{v}) = \frac{60}{10 \cdot 9} = \frac{2}{3} \approx 0.667$$

**Khoảng cách Euclid $d(\mathbf{x}, \mathbf{y})$:**

- $\mathbf{x} - \mathbf{y} = [3, 0, -1, 2]^\top$

$$d(\mathbf{x}, \mathbf{y}) = \Vert \mathbf{x} - \mathbf{y} \Vert = \sqrt{9 + 0 + 1 + 4} = \sqrt{14} \approx 3.742$$

**Khoảng cách Euclid $d(\mathbf{u}, \mathbf{v})$:**

- $\mathbf{u} - \mathbf{v} = [5, -2, -4, 4]^\top$

$$d(\mathbf{u}, \mathbf{v}) = \Vert \mathbf{u} - \mathbf{v} \Vert = \sqrt{25 + 4 + 16 + 16} = \sqrt{61} \approx 7.810$$

**So sánh:**

| Cặp vector | Cosine similarity | Khoảng cách Euclid |
|---|---|---|
| $\mathbf{x}, \mathbf{y}$ | $2/3 \approx 0.667$ | $\sqrt{14} \approx 3.742$ |
| $\mathbf{u} = 2\mathbf{x}, \mathbf{v} = 3\mathbf{y}$ | $2/3 \approx 0.667$ | $\sqrt{61} \approx 7.810$ |

</details>

> [!NOTE]
> Hai kết quả ==bằng nhau==: cosine similarity ==không phụ thuộc độ dài vector==, chỉ phụ thuộc hướng. Tổng quát, với $\alpha, \beta > 0$: $\text{cs}(\alpha\mathbf{x}, \beta\mathbf{y}) = \frac{\alpha\beta\,(\mathbf{x} \cdot \mathbf{y})}{\alpha\Vert \mathbf{x} \Vert \, \beta\Vert \mathbf{y} \Vert} = \text{cs}(\mathbf{x}, \mathbf{y})$. Ngược lại, ==khoảng cách Euclid thay đổi== khi nhân vector với hằng số: trong ví dụ, $d$ tăng từ $\sqrt{14} \approx 3.742$ lên $\sqrt{61} \approx 7.810$ dù hướng của hai vector không đổi.

> [!TIP]
> Vì không bị ảnh hưởng bởi độ lớn, cosine similarity rất hay dùng để so sánh văn bản (vector đếm từ, TF-IDF: văn bản dài gấp đôi nhưng cùng chủ đề vẫn giống nhau), so sánh embedding trong tìm kiếm ngữ nghĩa và hệ gợi ý (recommender system).

#### Khi nào dùng cosine, khi nào dùng khoảng cách?

Hỏi: ==nhân đôi vector ($\mathbf{x} \to 2\mathbf{x}$) có còn là "cùng một thứ" không?==

- **Còn** → độ lớn là nhiễu, thông tin nằm ở hướng → dùng **cosine**. Ví dụ: văn bản (TF-IDF), embedding.
- **Không** → độ lớn mang thông tin → dùng **khoảng cách Euclid**. Ví dụ: tọa độ, chiều cao, diện tích, mức chi tiêu.

Với vector đã chuẩn hóa: $\Vert \hat{\mathbf{a}} - \hat{\mathbf{b}} \Vert^2 = 2(1 - \cos\theta)$, tức ==cosine = Euclid sau khi bỏ thông tin độ lớn==. Chưa chắc thì thử cả hai trên tập validation.

### Phân cụm (Clustering)

- **Cho**: $N$ vector $n$ chiều $\mathbf{x}_1, \dots, \mathbf{x}_N$.
- **Mục tiêu**: chia (partition) tập vector thành ==$k$ nhóm (cluster)==.
- **Yêu cầu**: các vector ==cùng nhóm phải gần nhau== (theo khoảng cách hoặc cosine ở trên).

![Minh họa phân cụm: bên trái là tập điểm chưa phân nhóm màu đen, bên phải là 3 cụm điểm màu đỏ, xanh dương, xanh lá](../assets/clustering-truoc-va-sau-phan-cum.png)

*Bên trái: dữ liệu chưa phân nhóm. Bên phải: 3 cụm (đỏ, xanh dương, xanh lá), mỗi cụm là một đám điểm nằm sát nhau. Nguồn: slide bài giảng.*

**Ví dụ ứng dụng (Example settings):**

| Ứng dụng | Vector $\mathbf{x}_i$ |
|---|---|
| Khám phá chủ đề, phân loại văn bản (topic discovery, document classification) | Histogram đếm từ (word count) của văn bản $i$ |
| Phân cụm bệnh nhân (patient clustering) | Thuộc tính, kết quả xét nghiệm, triệu chứng của bệnh nhân |
| Phân khúc khách hàng (customer market segmentation) | Lịch sử mua hàng và các thuộc tính khác của khách hàng $i$ |
| Nén màu ảnh (color compression of images) | Giá trị RGB của pixel |
| Phân ngành tài chính (financial sectors) | Vector $n$ chiều các chỉ số tài chính của công ty $i$ |

> [!NOTE]
> Clustering là học không giám sát (unsupervised learning): dữ liệu không có nhãn, nhóm được tạo ra hoàn toàn dựa trên ==độ gần giữa các vector==. Vì vậy chọn thước đo (Euclid hay cosine) quyết định trực tiếp kết quả phân cụm.

#### Hàm mục tiêu phân cụm (Clustering objective)

Ký hiệu:

- $G_j \subset \{1, \dots, N\}$: tập chỉ số của ==nhóm $j$==, với $j = 1, \dots, k$.
- $c_i$: nhóm mà $\mathbf{x}_i$ thuộc về, tức $`i \in G_{c_i}`$.
- ==Đại diện nhóm (group representatives)==: các vector $n$ chiều $\mathbf{z}_1, \dots, \mathbf{z}_k$.

Hàm mục tiêu phân cụm là ==trung bình bình phương khoảng cách== từ mỗi vector tới đại diện nhóm của nó:

$$J^{\text{clust}} = \frac{1}{N} \sum_{i=1}^{N} \Vert \mathbf{x}_i - \mathbf{z}_{c_i} \Vert^2$$

- $J^{\text{clust}}$ ==càng nhỏ thì phân cụm càng tốt==.
- **Mục tiêu**: chọn cách phân nhóm $c_i$ và các đại diện $\mathbf{z}_j$ để ==cực tiểu hóa $J^{\text{clust}}$==.

#### Thuật toán k-means (k-means algorithm)

- ==Luân phiên== giữa cập nhật cách phân nhóm (partition) rồi cập nhật các đại diện (representatives).
- Đây là thuật toán nổi tiếng tên ==k-means==.
- Hàm mục tiêu ==$J^{\text{clust}}$ giảm sau mỗi bước==.

**Thuật toán:**

```math
\begin{aligned}
&\textbf{Cho } \mathbf{x}_1, \dots, \mathbf{x}_N \in \mathbb{R}^n \text{ và } \mathbf{z}_1, \dots, \mathbf{z}_k \in \mathbb{R}^n \\
&\textbf{Lặp:} \\
&\quad \text{1. Cập nhật phân nhóm: gán } i \text{ vào } G_j, \quad j = \arg\min_{j'} \Vert \mathbf{x}_i - \mathbf{z}_{j'} \Vert^2 \\
&\quad \text{2. Cập nhật tâm cụm (centroid): } \mathbf{z}_j = \frac{1}{\lvert G_j \rvert} \sum_{i \in G_j} \mathbf{x}_i \\
&\textbf{Đến khi } \mathbf{z}_1, \dots, \mathbf{z}_k \text{ không đổi nữa}
\end{aligned}
```

Hiểu đơn giản:

1. **Gán điểm**: mỗi điểm chọn ==đại diện gần nhất== và vào nhóm đó.
2. **Dời đại diện**: mỗi đại diện dời về ==trung bình (mean) các điểm trong nhóm== (vì thế mới tên k-*means*).
3. Lặp lại đến khi các đại diện đứng yên.

> [!NOTE]
> Vì sao $J^{\text{clust}}$ không bao giờ tăng: bước 1 cố định $\mathbf{z}_j$, chọn nhóm gần nhất cho từng điểm nên mỗi số hạng $\Vert \mathbf{x}_i - \mathbf{z}_{c_i} \Vert^2$ chỉ giảm hoặc giữ nguyên; bước 2 cố định nhóm, và trung bình là điểm làm ==tổng bình phương khoảng cách nhỏ nhất== trong nhóm.

#### Chọn số cụm $k$ thế nào?

==$k$ do mình chọn trước== (siêu tham số, hyperparameter), thuật toán không tự biết dữ liệu có mấy cụm.

**Không chọn $k$ bằng cách làm $J^{\text{clust}}$ nhỏ nhất**: tăng $k$ thì $J^{\text{clust}}$ luôn giảm. Đến $k = N$ (mỗi điểm một cụm, đại diện chính là nó) thì $J^{\text{clust}} = 0$, đúng công thức nhưng vô nghĩa.

> [!TIP]
> Hình dung: chia lớp 40 người thành nhóm học. Chia 40 nhóm (mỗi người một nhóm) thì "ai cũng gần nhóm mình nhất" nhưng chẳng có ích gì. Cần số nhóm vừa đủ để mỗi nhóm có nhiều người giống nhau.

Cách chọn thường dùng:

- **Khuỷu tay (Elbow method)**: vẽ $J^{\text{clust}}$ theo $k$. Lúc đầu $J$ giảm mạnh, đến một điểm thì giảm chậm hẳn (đồ thị gập như khuỷu tay) → chọn $k$ tại đó.
- **Silhouette score**: đo mỗi điểm có ==gần cụm mình hơn hẳn cụm khác== không, chọn $k$ cho điểm cao nhất.
- **Hiểu biết bài toán (domain knowledge)**: nén ảnh còn 16 màu → $k = 16$; chia khách hàng thành 4 phân khúc → $k = 4$.

> [!NOTE]
> Hình minh họa ở trên: phần tô màu có 3 cụm, phần màu đen nhìn bằng mắt có khoảng 3 đám nữa cùng vài điểm lẻ (ngoại lai, outlier). Số cụm "đúng" thường không rõ ràng như vậy, nên mới cần các cách chọn $k$ ở trên.

## Ôn tập

Phần này gom các ý **có khả năng ra thi** của buổi 5. Các mục đánh dấu 🔥 là phần cô nhấn mạnh hoặc **chắc chắn có thi**.

Câu chốt buổi học:

- ==Hình chiếu = phần dư vuông góc==: mọi công thức chiếu đều suy ra từ điều kiện $\langle \mathbf{x} - \pi_U(\mathbf{x}), \mathbf{b} \rangle = 0$.
- ==$\pi_U(\mathbf{x}) = \frac{\mathbf{b}^\top\mathbf{x}}{\mathbf{b}^\top\mathbf{b}}\mathbf{b}$, $\mathbf{P}_\pi = \frac{\mathbf{b}\mathbf{b}^\top}{\mathbf{b}^\top\mathbf{b}}$==; bản $m$ chiều thay "chia" bằng nhân $(\mathbf{B}^\top\mathbf{B})^{-1}$.
- ==Gram-Schmidt = trừ dần các hình chiếu== rồi chuẩn hóa.
- ==Ma trận trực giao cần cột trực chuẩn==, không chỉ trực giao; khi đó $\mathbf{A}^{-1} = \mathbf{A}^\top$.
- ==Xét xác định dương = xét dấu $\mathbf{x}^\top\mathbf{A}\mathbf{x}$== sau khi đưa về tổng bình phương.

### Flashcards: công thức và khái niệm cần thuộc

```flashcard
[
  {"front": "🔥 Công thức hình chiếu của $\\mathbf{x}$ lên đường thẳng sinh bởi $\\mathbf{b}$?", "back": "$\\lambda = \\dfrac{\\mathbf{b}^\\top\\mathbf{x}}{\\Vert\\mathbf{b}\\Vert^2}$, $\\pi_U(\\mathbf{x}) = \\lambda\\mathbf{b} = \\dfrac{\\mathbf{b}^\\top\\mathbf{x}}{\\Vert\\mathbf{b}\\Vert^2}\\mathbf{b}$. **Chắc chắn có thi.**"},
  {"front": "🔥 Suy ra công thức hình chiếu 1 chiều từ điều kiện nào?", "back": "Phần dư vuông góc với $\\mathbf{b}$: $\\langle \\mathbf{x} - \\lambda\\mathbf{b}, \\mathbf{b}\\rangle = 0 \\Rightarrow \\mathbf{b}^\\top\\mathbf{x} - \\lambda\\,\\mathbf{b}^\\top\\mathbf{b} = 0 \\Rightarrow \\lambda = \\dfrac{\\mathbf{b}^\\top\\mathbf{x}}{\\mathbf{b}^\\top\\mathbf{b}}$."},
  {"front": "🔥 Ma trận chiếu lên đường thẳng sinh bởi $\\mathbf{b}$?", "back": "$\\mathbf{P}_\\pi = \\dfrac{\\mathbf{b}\\mathbf{b}^\\top}{\\mathbf{b}^\\top\\mathbf{b}}$, ma trận $n \\times n$, phần tử $(i, j)$ là $\\dfrac{b_i b_j}{\\Vert\\mathbf{b}\\Vert^2}$. Khi đó $\\pi_U(\\mathbf{x}) = \\mathbf{P}_\\pi\\mathbf{x}$. **Chắc chắn có thi.**"},
  {"front": "$\\mathbf{b}\\mathbf{b}^\\top$ và $\\mathbf{b}^\\top\\mathbf{b}$ khác nhau thế nào?", "back": "$\\mathbf{b}^\\top\\mathbf{b} = \\Vert\\mathbf{b}\\Vert^2$ là **một số** (tích vô hướng). $\\mathbf{b}\\mathbf{b}^\\top$ là **ma trận $n \\times n$** (tích ngoài). Nhầm hai cái này là sai cả bài ma trận chiếu."},
  {"front": "Công thức chiếu lên không gian con $m$ chiều với ma trận cơ sở $\\mathbf{B}$?", "back": "$\\boldsymbol{\\lambda} = (\\mathbf{B}^\\top\\mathbf{B})^{-1}\\mathbf{B}^\\top\\mathbf{x}$, $\\pi_U(\\mathbf{x}) = \\mathbf{B}\\boldsymbol{\\lambda}$, $\\mathbf{P}_\\pi = \\mathbf{B}(\\mathbf{B}^\\top\\mathbf{B})^{-1}\\mathbf{B}^\\top$. $(\\mathbf{B}^\\top\\mathbf{B})^{-1}\\mathbf{B}^\\top$ là **giả nghịch đảo** (pseudo-inverse)."},
  {"front": "Nghịch đảo ma trận $2 \\times 2$ $\\begin{pmatrix} a & b \\\\ c & d \\end{pmatrix}$?", "back": "$\\dfrac{1}{ad - bc}\\begin{pmatrix} d & -b \\\\ -c & a \\end{pmatrix}$: đổi chỗ đường chéo chính, đổi dấu đường chéo phụ, chia định thức."},
  {"front": "🔥 Các bước Gram-Schmidt?", "back": "$\\mathbf{w}_1 = \\mathbf{v}_1$; $\\mathbf{w}_k = \\mathbf{v}_k - \\sum_{j<k} \\dfrac{\\langle \\mathbf{v}_k, \\mathbf{w}_j\\rangle}{\\langle \\mathbf{w}_j, \\mathbf{w}_j\\rangle}\\mathbf{w}_j$ → cơ sở **trực giao**. Chuẩn hóa $\\mathbf{u}_i = \\mathbf{w}_i / \\Vert\\mathbf{w}_i\\Vert$ → cơ sở **trực chuẩn**."},
  {"front": "Số hạng bị trừ trong Gram-Schmidt có ý nghĩa gì?", "back": "Là **hình chiếu** của $\\mathbf{v}_k$ lên đường thẳng sinh bởi $\\mathbf{w}_j$. Trừ hết các hình chiếu thì phần còn lại vuông góc với mọi $\\mathbf{w}_j$ trước đó."},
  {"front": "Trực giao và trực chuẩn khác nhau ở đâu?", "back": "Trực giao: $\\langle \\mathbf{x}, \\mathbf{y}\\rangle = 0$. Trực chuẩn: trực giao **và** $\\Vert\\mathbf{x}\\Vert = \\Vert\\mathbf{y}\\Vert = 1$. Trực giao + chuẩn hóa = trực chuẩn."},
  {"front": "Hai vector trực giao theo dot product thì có trực giao theo mọi tích vô hướng không?", "back": "**Không.** Vd $\\mathbf{x} = (1,1)$, $\\mathbf{y} = (-1,1)$: dot product $= 0$, nhưng với $\\langle \\mathbf{x}, \\mathbf{y}\\rangle = \\mathbf{x}^\\top \\text{diag}(2,1)\\,\\mathbf{y}$ thì bằng $-1$, $\\cos\\omega = -1/3$. Chuẩn cũng phải tính theo tích vô hướng đang dùng."},
  {"front": "Định nghĩa ma trận trực giao và 2 tính chất?", "back": "Cột (hàng) **trực chuẩn** ⟺ $\\mathbf{A}^\\top\\mathbf{A} = \\mathbf{I}$ ⟺ $\\mathbf{A}^{-1} = \\mathbf{A}^\\top$. Tích hai ma trận trực giao là ma trận trực giao; $\\det(\\mathbf{A}) = \\pm 1$. Bảo toàn độ dài và góc."},
  {"front": "Bẫy khi kiểm tra ma trận trực giao?", "back": "Cột trực giao **chưa đủ**, mỗi cột còn phải có chuẩn 1. Vd ma trận $\\mathbf{B}$ có cột trực giao nhưng chuẩn $\\sqrt{6}, \\sqrt{14}, \\sqrt{21}$ nên không phải ma trận trực giao."},
  {"front": "4 loại ma trận xác định (dương/âm, nửa)?", "back": "Với $\\mathbf{A}$ đối xứng, mọi $\\mathbf{x} \\neq \\mathbf{0}$: $\\mathbf{x}^\\top\\mathbf{A}\\mathbf{x} > 0$ xác định dương; $\\ge 0$ nửa xác định dương; $< 0$ xác định âm; $\\le 0$ nửa xác định âm. Lúc dương lúc âm: không xác định."},
  {"front": "Khai triển nhanh $\\mathbf{x}^\\top\\mathbf{A}\\mathbf{x}$ với $\\mathbf{A} = \\begin{pmatrix} a & b \\\\ b & c \\end{pmatrix}$?", "back": "$ax_1^2 + 2bx_1x_2 + cx_2^2$. Sau đó đưa về tổng bình phương để xét dấu."},
  {"front": "Cosine similarity và tính chất quan trọng?", "back": "$\\text{cs}(\\mathbf{x}, \\mathbf{y}) = \\dfrac{\\mathbf{x}\\cdot\\mathbf{y}}{\\Vert\\mathbf{x}\\Vert\\Vert\\mathbf{y}\\Vert} \\in [-1, 1]$. **Không đổi** khi nhân vector với hằng số dương; khoảng cách Euclid thì **thay đổi**."}
]
```

### Điền khuyết: phép chiếu và Gram-Schmidt

```cloze
Chiếu $\mathbf{x}$ lên đường thẳng sinh bởi $\mathbf{b}$: đặt $\pi_U(\mathbf{x}) = \lambda\mathbf{b}$ và dùng điều kiện phần dư {{c1::vuông góc với $\mathbf{b}$}}, suy ra $\lambda =$ {{c2::$\frac{ \mathbf{b}^\top \mathbf{x} }{ \mathbf{b}^\top \mathbf{b} }$ }}. Ma trận chiếu là $\mathbf{P}_\pi =$ {{c3::$\frac{ \mathbf{b}\mathbf{b}^\top }{ \mathbf{b}^\top \mathbf{b} }$ }}, có cỡ {{c4::$n \times n$}}. Với không gian con $m$ chiều có ma trận cơ sở $\mathbf{B}$: $\boldsymbol{\lambda} =$ {{c5::$(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top\mathbf{x}$}}, trong đó $(\mathbf{B}^\top\mathbf{B})^{-1}\mathbf{B}^\top$ gọi là {{c6::giả nghịch đảo (pseudo-inverse)}}.
```

```cloze
Gram-Schmidt biến một cơ sở bất kỳ thành cơ sở {{c1::trực giao}} bằng cách lấy $\mathbf{w}_1 = \mathbf{v}_1$ rồi với mỗi $\mathbf{v}_k$ trừ đi {{c2::hình chiếu}} của nó lên các $\mathbf{w}_j$ đã có. Sau đó chia mỗi $\mathbf{w}_i$ cho {{c3::chuẩn $\Vert\mathbf{w}_i\Vert$}} để được cơ sở {{c4::trực chuẩn}}. Ma trận vuông có các cột trực chuẩn gọi là {{c5::ma trận trực giao}}, thỏa $\mathbf{A}^{-1} =$ {{c6::$\mathbf{A}^\top$}} và $\det(\mathbf{A}) =$ {{c7::$\pm 1$}}.
```

```cloze
Ma trận đối xứng $\mathbf{A}$ xác định dương khi {{c1::$\mathbf{x}^\top\mathbf{A}\mathbf{x} > 0$}} với mọi $\mathbf{x} \neq \mathbf{0}$; nửa xác định dương khi {{c2::$\mathbf{x}^\top\mathbf{A}\mathbf{x} \ge 0$}}. Với $\mathbf{A} = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$ thì $\mathbf{x}^\top\mathbf{A}\mathbf{x} =$ {{c3::$ax_1^2 + 2bx_1x_2 + cx_2^2$}}. Cosine similarity {{c4::không đổi}} khi nhân vector với hằng số dương, còn khoảng cách Euclid thì {{c5::thay đổi}}.
```

### Mẫu giải nhanh theo dạng đề

```tabs
[
  {"label": "🔥 Chiếu lên đường thẳng", "content": "**Đề**: cho $\\mathbf{b}$, $\\mathbf{x}$ (có thể từ MSHV). Tìm $\\mathbf{P}_\\pi$, $\\pi_U(\\mathbf{x})$.\n\n1. $\\Vert\\mathbf{b}\\Vert^2 = \\mathbf{b}^\\top\\mathbf{b}$\n2. $\\mathbf{b}\\mathbf{b}^\\top$: phần tử $(i,j) = b_i b_j$\n3. $\\mathbf{P}_\\pi = \\dfrac{\\mathbf{b}\\mathbf{b}^\\top}{\\Vert\\mathbf{b}\\Vert^2}$\n4. $\\pi_U(\\mathbf{x}) = \\mathbf{P}_\\pi\\mathbf{x}$, đối chiếu $\\lambda = \\dfrac{\\mathbf{b}^\\top\\mathbf{x}}{\\Vert\\mathbf{b}\\Vert^2}$, $\\pi_U(\\mathbf{x}) = \\lambda\\mathbf{b}$\n5. Kiểm tra $(\\mathbf{x} - \\pi_U(\\mathbf{x}))\\cdot\\mathbf{b} = 0$\n\nVd: $\\mathbf{b} = (1,2,2)$, $\\mathbf{x} = (1,1,1)$ → $\\Vert\\mathbf{b}\\Vert^2 = 9$, $\\lambda = 5/9$, $\\pi_U(\\mathbf{x}) = (5/9, 10/9, 10/9)$."},
  {"label": "Chiếu lên không gian con", "content": "**Đề**: $U = \\text{span}[\\mathbf{b}_1, \\mathbf{b}_2]$, cho $\\mathbf{x}$.\n\n1. Lập $\\mathbf{B} = (\\mathbf{b}_1\\ \\mathbf{b}_2)$\n2. Tính $\\mathbf{B}^\\top\\mathbf{B}$ ($2 \\times 2$) và $\\mathbf{B}^\\top\\mathbf{x}$\n3. Nghịch đảo $(\\mathbf{B}^\\top\\mathbf{B})^{-1}$ bằng công thức $2 \\times 2$\n4. $\\boldsymbol{\\lambda} = (\\mathbf{B}^\\top\\mathbf{B})^{-1}\\mathbf{B}^\\top\\mathbf{x}$\n5. $\\pi_U(\\mathbf{x}) = \\mathbf{B}\\boldsymbol{\\lambda} = \\lambda_1\\mathbf{b}_1 + \\lambda_2\\mathbf{b}_2$\n6. Nếu hỏi $\\mathbf{P}_\\pi$: $\\mathbf{B}(\\mathbf{B}^\\top\\mathbf{B})^{-1}\\mathbf{B}^\\top$\n7. Kiểm tra phần dư vuông góc với **cả** $\\mathbf{b}_1$ và $\\mathbf{b}_2$\n\nVd: $\\mathbf{b}_1 = (1,1,1)$, $\\mathbf{b}_2 = (0,1,2)$, $\\mathbf{x} = (6,0,0)$ → $\\boldsymbol{\\lambda} = (5,-3)$, $\\pi_U(\\mathbf{x}) = (5,2,-1)$."},
  {"label": "🔥 Gram-Schmidt", "content": "**Đề**: cho $\\mathbf{v}_1, \\mathbf{v}_2, \\mathbf{v}_3$, tìm cơ sở trực chuẩn.\n\n1. $\\mathbf{w}_1 = \\mathbf{v}_1$\n2. $\\mathbf{w}_2 = \\mathbf{v}_2 - \\dfrac{\\mathbf{v}_2\\cdot\\mathbf{w}_1}{\\mathbf{w}_1\\cdot\\mathbf{w}_1}\\mathbf{w}_1$\n3. $\\mathbf{w}_3 = \\mathbf{v}_3 - \\dfrac{\\mathbf{v}_3\\cdot\\mathbf{w}_1}{\\mathbf{w}_1\\cdot\\mathbf{w}_1}\\mathbf{w}_1 - \\dfrac{\\mathbf{v}_3\\cdot\\mathbf{w}_2}{\\mathbf{w}_2\\cdot\\mathbf{w}_2}\\mathbf{w}_2$\n4. Kiểm tra các cặp $\\mathbf{w}_i\\cdot\\mathbf{w}_j = 0$\n5. Chuẩn hóa $\\mathbf{u}_i = \\mathbf{w}_i / \\Vert\\mathbf{w}_i\\Vert$\n\nMẹo: nhân $\\mathbf{w}_i$ với hằng số để bỏ phân số trước khi tính bước sau.\n\nVd: $(1,-1,1), (1,0,1), (1,1,2)$ → $\\mathbf{w}_2 = (1/3, 2/3, 1/3)$, $\\mathbf{w}_3 = (-1/2, 0, 1/2)$."},
  {"label": "Ma trận trực giao", "content": "**Đề**: ma trận nào trực giao? Tìm nghịch đảo.\n\n1. Tách các cột $\\mathbf{a}_1, \\dots, \\mathbf{a}_n$ (đưa hệ số chung ra ngoài)\n2. Kiểm tra **mọi cặp** cột: $\\mathbf{a}_i\\cdot\\mathbf{a}_j = 0$\n3. Kiểm tra **mỗi cột** có chuẩn 1 (tính cả hệ số chung)\n4. Đủ cả 2 điều kiện → trực giao, $\\mathbf{A}^{-1} = \\mathbf{A}^\\top$\n\n> [!WARNING]\n> Cột trực giao nhưng chuẩn khác 1 thì **không** phải ma trận trực giao."},
  {"label": "Trực giao theo tích vô hướng", "content": "**Đề**: $\\mathbf{x}, \\mathbf{y}$ có trực giao với $\\langle \\mathbf{x}, \\mathbf{y}\\rangle = \\mathbf{x}^\\top\\mathbf{A}\\mathbf{y}$ không? Tính góc.\n\n1. $\\langle \\mathbf{x}, \\mathbf{y}\\rangle = \\mathbf{x}^\\top\\mathbf{A}\\mathbf{y}$\n2. $\\Vert\\mathbf{x}\\Vert = \\sqrt{\\mathbf{x}^\\top\\mathbf{A}\\mathbf{x}}$, $\\Vert\\mathbf{y}\\Vert = \\sqrt{\\mathbf{y}^\\top\\mathbf{A}\\mathbf{y}}$ (theo **cùng** tích vô hướng)\n3. $\\cos\\omega = \\dfrac{\\langle \\mathbf{x}, \\mathbf{y}\\rangle}{\\Vert\\mathbf{x}\\Vert\\Vert\\mathbf{y}\\Vert}$, bằng 0 thì trực giao\n\nVd: $(1,1), (-1,1)$, $\\mathbf{A} = \\text{diag}(2,1)$ → $\\cos\\omega = -1/3$, $\\omega \\approx 109.5^\\circ$."},
  {"label": "Xác định dương", "content": "**Đề**: xét $\\mathbf{A}$ xác định dương / nửa xác định dương / ...\n\n1. Khai triển $\\mathbf{x}^\\top\\mathbf{A}\\mathbf{x} = ax_1^2 + 2bx_1x_2 + cx_2^2$\n2. Đưa về tổng bình phương (hằng đẳng thức)\n3. Kết luận:\n   - Luôn $> 0$ khi $\\mathbf{x} \\neq \\mathbf{0}$ → xác định dương\n   - $\\ge 0$ và có $\\mathbf{x} \\neq \\mathbf{0}$ làm bằng 0 → **chỉ** nửa xác định dương (chỉ ra vector đó)\n   - Có giá trị dương và âm → không xác định (chỉ ra 2 vector)\n\nVd: $\\begin{pmatrix} 9 & -15 \\\\ -15 & 25 \\end{pmatrix}$ → $(3x_1 - 5x_2)^2$, $\\mathbf{x} = (5,3)$ cho 0 → nửa xác định dương."},
  {"label": "Cosine và khoảng cách", "content": "**Đề**: tính cosine similarity và khoảng cách Euclid.\n\n1. $\\mathbf{x}\\cdot\\mathbf{y} = \\sum x_i y_i$\n2. $\\Vert\\mathbf{x}\\Vert$, $\\Vert\\mathbf{y}\\Vert$\n3. $\\text{cs} = \\dfrac{\\mathbf{x}\\cdot\\mathbf{y}}{\\Vert\\mathbf{x}\\Vert\\Vert\\mathbf{y}\\Vert}$\n4. $d = \\Vert\\mathbf{x} - \\mathbf{y}\\Vert$\n\nVd: $\\mathbf{x} = (4,2,1,2)$, $\\mathbf{y} = (1,2,2,0)$ → cs $= 2/3$, $d = \\sqrt{14}$. Nhân $2\\mathbf{x}$, $3\\mathbf{y}$: cs vẫn $2/3$, $d = \\sqrt{61}$."}
]
```

### Bài luyện tập tự làm

Làm ra giấy trước rồi mới mở đáp án. Khi thi, thay số bằng chữ số trong mã số học viên.

**Bài 1 (🔥 chiếu lên đường thẳng).** Cho $\mathbf{b} = (2, 0, 1)$, $\mathbf{x} = (3, 1, 4)$. Tìm $\mathbf{P}_\pi$ và $\pi_U(\mathbf{x})$.

<details>
<summary>Đáp án bài 1</summary>

$\Vert\mathbf{b}\Vert^2 = 4 + 0 + 1 = 5$, $\mathbf{b}^\top\mathbf{x} = 6 + 0 + 4 = 10$ nên $\lambda = 2$, $\pi_U(\mathbf{x}) = (4, 0, 2)$.

$$\mathbf{P}_\pi = \frac{1}{5}\begin{pmatrix} 4 & 0 & 2 \\ 0 & 0 & 0 \\ 2 & 0 & 1 \end{pmatrix}, \qquad \mathbf{P}_\pi\mathbf{x} = \frac{1}{5}\begin{pmatrix} 12 + 8 \\ 0 \\ 6 + 4 \end{pmatrix} = \begin{pmatrix} 4 \\ 0 \\ 2 \end{pmatrix}$$

Kiểm tra: phần dư $(-1, 1, 2)$, $(-1, 1, 2)\cdot(2, 0, 1) = -2 + 0 + 2 = 0$.

</details>

**Bài 2 (🔥 Gram-Schmidt).** Trực chuẩn hóa $\mathbf{v}_1 = (1, 1, 0)$, $\mathbf{v}_2 = (1, 0, 1)$.

<details>
<summary>Đáp án bài 2</summary>

$\mathbf{w}_1 = (1, 1, 0)$. $\mathbf{v}_2\cdot\mathbf{w}_1 = 1$, $\mathbf{w}_1\cdot\mathbf{w}_1 = 2$:

$$\mathbf{w}_2 = (1, 0, 1) - \frac{1}{2}(1, 1, 0) = \left(\frac{1}{2}, -\frac{1}{2}, 1\right) \;\propto\; (1, -1, 2)$$

Kiểm tra: $(1, 1, 0)\cdot(1, -1, 2) = 0$. Chuẩn hóa: $\mathbf{u}_1 = \frac{1}{\sqrt{2}}(1, 1, 0)$, $\mathbf{u}_2 = \frac{1}{\sqrt{6}}(1, -1, 2)$.

</details>

**Bài 3 (xác định dương).** Xét $\mathbf{A}_1 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ và $\mathbf{A}_2 = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$.

<details>
<summary>Đáp án bài 3</summary>

- $\mathbf{x}^\top\mathbf{A}_1\mathbf{x} = 2x_1^2 + 2x_1x_2 + 2x_2^2 = (x_1 + x_2)^2 + x_1^2 + x_2^2 > 0$ khi $\mathbf{x} \neq \mathbf{0}$ → **xác định dương**.
- $\mathbf{x}^\top\mathbf{A}_2\mathbf{x} = x_1^2 + 4x_1x_2 + x_2^2$: với $\mathbf{x} = (1, 0)$ được $1 > 0$, với $\mathbf{x} = (1, -1)$ được $1 - 4 + 1 = -2 < 0$ → **không xác định**.

</details>

### Checklist tự chấm trước khi thi

- [ ] 🔥 Tự suy ra được $\lambda = \frac{\mathbf{b}^\top\mathbf{x}}{\mathbf{b}^\top\mathbf{b}}$ từ điều kiện phần dư vuông góc
- [ ] 🔥 Tính được $\mathbf{P}_\pi$ và $\pi_U(\mathbf{x})$ với vector bất kỳ (thử bằng mã số học viên), giữ dạng phân số
- [ ] 🔥 Kiểm tra lại kết quả chiếu bằng tích vô hướng phần dư với $\mathbf{b}$
- [ ] Làm được bài chiếu lên không gian con 2 chiều: $\mathbf{B}^\top\mathbf{B}$, nghịch đảo $2 \times 2$, $\boldsymbol{\lambda}$, $\pi_U(\mathbf{x})$
- [ ] 🔥 Chạy Gram-Schmidt cho 3 vector trong $\mathbb{R}^3$ và chuẩn hóa ra cơ sở trực chuẩn
- [ ] Kiểm tra ma trận trực giao đủ 2 điều kiện (cột trực giao + chuẩn 1) và viết $\mathbf{A}^{-1} = \mathbf{A}^\top$
- [ ] Tính góc với tích vô hướng $\mathbf{x}^\top\mathbf{A}\mathbf{y}$ (chuẩn cũng theo tích vô hướng đó)
- [ ] Xét xác định dương/nửa xác định dương bằng cách đưa về tổng bình phương, chỉ ra vector phản ví dụ khi cần
- [ ] Tính cosine similarity, khoảng cách và giải thích vì sao cosine không đổi khi nhân hằng số
- [ ] Chứng minh được Pythagoras $\Vert\mathbf{x} - \mathbf{y}\Vert^2 = \Vert\mathbf{x}\Vert^2 + \Vert\mathbf{y}\Vert^2 \iff \mathbf{x}^\top\mathbf{y} = 0$
