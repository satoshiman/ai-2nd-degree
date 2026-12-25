---
title: "Phương pháp MLE, MAP, Mạng ANN"
description: "Ghi chú buổi học về phương pháp MLE, MAP và mạng ANN."
date: 2026-12-25
---

# Phương pháp MLE, MAP, Mạng ANN

## Bài toán tối ưu hóa (Optimization problem)

==Vấn đề cốt lõi trong học máy (Machine Learning, ML) là ước lượng tham số (parameter estimation)==, tức khớp mô hình (model fitting).

Để làm việc đó, ta cần giải một ==bài toán tối ưu hóa (optimization problem)==: tìm các giá trị cho tập biến $\theta \in \Theta$ sao cho tối thiểu hóa một **hàm mất mát (loss function)** hay **hàm chi phí (cost function)** có giá trị vô hướng (scalar-valued):

$$\mathcal{L}: \Theta \to \mathbb{R}$$

$$\theta^* = \underset{\theta \in \Theta}{\operatorname{argmin}}\ \mathcal{L}(\theta) \tag{1}$$

Trong đó:

- $\theta^*$ là tham số tối ưu cần tìm.
- ==Không gian tham số (parameter space)== là $\Theta \in \mathbb{R}^D$, với $D$ là số biến (variables) được tối ưu.
- Ta tập trung vào **tối ưu hóa liên tục (continuous optimization)** — tham số nhận giá trị thực liên tục thay vì rời rạc.

> [!NOTE]
> Muốn **tối đa hóa (maximize)** một **hàm điểm (score function)** hoặc **hàm phần thưởng (reward function)** $R(\theta)$, ta có thể đổi dấu để biến thành bài toán tối thiểu hóa:
>
> $$\mathcal{L}(\theta) = -R(\theta)$$
>
> vì $\max_\theta R(\theta)$ đạt tại cùng $\theta^*$ với $\min_\theta \big(-R(\theta)\big)$. Cách đổi dấu này giúp quy mọi bài toán về một dạng chung là ==tìm cực tiểu==.

### Các thuật ngữ cần nhớ

| Thuật ngữ                                  | Ý nghĩa                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------ |
| **Hàm mục tiêu (objective function)**      | Hàm mà ta muốn **tối đa hóa hoặc tối thiểu hóa**                         |
| **Hàm mất mát / chi phí (loss / cost)**    | Hàm vô hướng cần **tối thiểu hóa** — dạng hay gặp của objective function |
| **Hàm điểm / phần thưởng (score / reward)** | Hàm cần **tối đa hóa**; đổi dấu thành $\mathcal{L}(\theta) = -R(\theta)$ |
| **Bộ giải (solver)**                       | Thuật toán tìm điểm tối ưu (optimum) của một hàm mục tiêu                |

> [!TIP]
> Tóm tắt mạch logic: ==ước lượng tham số = giải bài toán tối ưu== → tìm $\theta^* = \arg\min_\theta \mathcal{L}(\theta)$ → nếu cần tối đa hóa $R(\theta)$ thì tối thiểu hóa $-R(\theta)$ → thuật toán dùng để tối ưu gọi là solver.

## Cực tiểu cục bộ và cực tiểu toàn cục (Local versus global optimization)

- Điểm thỏa mãn phương trình (1) được gọi là ==điểm tối ưu toàn cục (global optimum)==. Việc tìm một điểm như vậy gọi là **tối ưu hóa toàn cục (global optimization)**.
- Nói chung, tìm global optimum có độ phức tạp ==không giải được trong thời gian hợp lý (computationally intractable)==. Thực tế ta sẽ cố gắng tìm một **điểm tối ưu cục bộ (local optimum)**.
- Với bài toán liên tục, local optimum là điểm $\theta^*$ có **chi phí thấp hơn hoặc bằng (lower or equal cost)** so với các điểm ở "lân cận" (nearby points):

$$\exists \delta > 0,\ \forall \theta \in \Theta,\ \text{s.t.}\ \lVert \theta - \theta^* \rVert < \delta,\ \mathcal{L}(\theta^*) \le \mathcal{L}(\theta) \tag{2}$$

**Đọc công thức (2):**

- Tồn tại bán kính $\delta > 0$ bao quanh $\theta^*$ sao cho với mọi $\theta \in \Theta$ nằm trong lân cận đó (khoảng cách $\lVert \theta - \theta^* \rVert < \delta$), ta đều có $\mathcal{L}(\theta^*) \le \mathcal{L}(\theta)$.
- Nói cách khác: ==$\theta^*$ là điểm tốt nhất **trong một lân cận nhỏ** quanh nó== — không cần tốt nhất trên toàn bộ không gian tham số.

### Phân biệt local và global optimum

| Tiêu chí     | Cực tiểu cục bộ (local optimum)                           | Cực tiểu toàn cục (global optimum)                     |
| ------------ | ---------------------------------------------------------- | ------------------------------------------------------- |
| Định nghĩa   | Tốt nhất trong một lân cận nhỏ quanh điểm đó               | Tốt nhất trên toàn bộ không gian tham số $\Theta$      |
| Điều kiện    | Công thức (2)                                              | Phương trình (1): $\mathcal{L}(\theta^*) \le \mathcal{L}(\theta),\ \forall \theta \in \Theta$ |
| Khả thi tính | Có thể tìm được                                            | Nói chung computationally intractable                   |

> [!NOTE]
> Mọi global optimum đều là local optimum (vì ràng buộc "lân cận" yếu hơn ràng buộc "toàn cục"), nhưng ==local optimum không nhất thiết là global optimum==. Trong học máy, vì tìm global optimum khó nên các solver thường dừng ở local optimum — chấp nhận một nghiệm "đủ tốt".

**Liên hệ biểu đồ minh họa.** Hàm mục tiêu một biến có:

![Biểu đồ local minimum và global minimum: đường cong có hai đáy, đáy nông hơn ở θ ≈ 0,7 là local minimum còn đáy sâu nhất ở θ ≈ 2,5 là global minimum](../assets/local-vs-global-minimum.png)

*Biểu đồ minh họa local minimum và global minimum của hàm mục tiêu một biến. Nguồn: slide bài giảng.*

- Một **local minimum** tại $\theta \approx 0.7$ với $\mathcal{L}(\theta) \approx -0.55$: thấp hơn mọi điểm lân cận nên thỏa công thức (2), nhưng chưa phải thấp nhất.
- Một **global minimum** tại $\theta \approx 2.5$ với $\mathcal{L}(\theta) \approx -2.5$: điểm có chi phí thấp nhất trên toàn miền.
- Ở giữa còn có một local maximum ở $\theta \approx 1.5$ — nhắc rằng điểm tới hạn chưa chắc là cực tiểu.

## Đạo hàm và đạo hàm xấp xỉ (Derivatives)

Đạo hàm $f'(x)$ là ==giới hạn (limit)== của tỉ số thay đổi khi bước $h$ tiến dần về 0:

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

Cùng một giới hạn có thể viết dưới ba dạng tùy theo cách lấy hai điểm mẫu quanh $x$:

```math
\begin{aligned}
f'(x)
&= \lim_{h \to 0} \underbrace{\frac{f(x+h) - f(x)}{h}}_{\text{forward difference}} \\
&= \lim_{h \to 0} \underbrace{\frac{f(x+h/2) - f(x-h/2)}{h}}_{\text{central difference}} \\
&= \lim_{h \to 0} \underbrace{\frac{f(x) - f(x-h)}{h}}_{\text{backward difference}}
\end{aligned}
```

Mỗi hiệu số gọi là **hiệu hữu hạn (finite difference)**: ==forward difference== (tiến), ==central difference== (trung tâm), ==backward difference== (lùi). Ta có thể tính **xấp xỉ đạo hàm bằng hiệu hữu hạn (finite difference approximation)** khi dùng một **bước hữu hạn (finite step size)** $h > 0$ cụ thể thay vì lấy giới hạn $h \to 0$:

$$f'(x) \approx \frac{f(x+h) - f(x)}{h} \qquad \text{(forward)}$$

$$f'(x) \approx \frac{f(x+h/2) - f(x-h/2)}{h} \qquad \text{(central)}$$

$$f'(x) \approx \frac{f(x) - f(x-h)}{h} \qquad \text{(backward)}$$

> [!NOTE]
> Slide nhấn mạnh: ==bước $h$ càng nhỏ thì ước lượng càng tốt== ("The smaller the step size $h$, the better the estimate"). Về lý thuyết, $h$ càng nhỏ thì xấp xỉ càng tiến gần giới hạn $h \to 0$, tức càng gần đạo hàm chính xác.

### Phân biệt đạo hàm và đạo hàm xấp xỉ

| Tiêu chí       | Đạo hàm (derivative)                                                                  | Đạo hàm xấp xỉ (finite difference approximation)                                         |
| -------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Bản chất       | Giá trị **chính xác** theo định nghĩa giới hạn                                        | Giá trị **gần đúng (estimate)**                                                         |
| Bước $h$       | $h \to 0$ (vô cùng nhỏ)                                                               | $h$ hữu hạn, chọn trước                                                                 |
| Công thức      | $f'(x) = \lim_{h\to 0} \frac{f(x+h)-f(x)}{h}$                                         | $f'(x) \approx \frac{f(x+h)-f(x)}{h}$ (và các biến thể central, backward)               |
| Khi nào dùng   | Khi có công thức giải tích, cần giá trị chính xác                                     | Khi hàm phức tạp/không có công thức, hoặc trong thuật toán số (gradient descent, ...)   |
| Sai số         | Không có (giới hạn lý thuyết)                                                         | Phụ thuộc vào $h$ và dạng hiệu (forward / central / backward)                           |

<details>
<summary>Mở rộng ngoài slide: sai số của đạo hàm xấp xỉ (bậc $O(h)$ vs $O(h^2)$)</summary>

> [!TIP]
> Mở rộng ngoài slide: sai số của forward/backward difference là $O(h)$, còn central difference là $O(h^2)$ — chính xác hơn một bậc.
>
> **Ví dụ.** Với $f(x) = x^2$ tại $x = 3$, đạo hàm chính xác là $f'(3) = 2 \cdot 3 = 6$. Chọn $h = 0.1$:
>
> - forward: $\frac{3.1^2 - 3^2}{0.1} = \frac{0.61}{0.1} = 6.1$
> - backward: $\frac{3^2 - 2.9^2}{0.1} = \frac{0.59}{0.1} = 5.9$
> - central: $\frac{3.05^2 - 2.95^2}{0.1} = \frac{0.6}{0.1} = 6$ — trùng đúng đạo hàm chính xác vì central difference không có sai số với hàm bậc hai.
>
> Trên máy tính, $h$ không thể nhỏ tùy ý: $h$ quá nhỏ dễ gây ==sai số làm tròn (round-off error)== khi trừ hai số gần nhau, nên thực tế cần chọn $h$ cân bằng giữa sai số xấp xỉ và sai số làm tròn.

</details>

## Ma trận Hessian (Hessian matrix)

Với hàm $f: \mathbb{R}^n \to \mathbb{R}$ **khả vi hai lần (twice differentiable)**, ==ma trận Hessian (Hessian matrix)== là ma trận (đối xứng) $n \times n$ gồm các **đạo hàm riêng bậc hai (second partial derivatives)**:

$$\mathbf{H}_f = \frac{\partial^2 f}{\partial \mathbf{x}^2} = \nabla^2 f = \begin{pmatrix} \dfrac{\partial^2 f}{\partial x_1^2} & \cdots & \dfrac{\partial^2 f}{\partial x_1 \partial x_n} \\ \vdots & \ddots & \vdots \\ \dfrac{\partial^2 f}{\partial x_n \partial x_1} & \cdots & \dfrac{\partial^2 f}{\partial x_n^2} \end{pmatrix}$$

Trong đó phần tử ở hàng $i$, cột $j$ là $\dfrac{\partial^2 f}{\partial x_i \partial x_j}$: lấy đạo hàm riêng theo $x_j$ rồi lấy đạo hàm riêng theo $x_i$.

- **Đối xứng (symmetric):** nếu $f$ khả vi hai lần liên tục thì đạo hàm riêng hỗn hợp không phụ thuộc thứ tự, tức $\dfrac{\partial^2 f}{\partial x_i \partial x_j} = \dfrac{\partial^2 f}{\partial x_j \partial x_i}$, nên $\mathbf{H}_f = \mathbf{H}_f^T$. ==Hessian là ma trận đối xứng cấp $n \times n$.==
- **Hessian là Jacobian của gradient (the Hessian is the Jacobian of the gradient):** gradient $\nabla f: \mathbb{R}^n \to \mathbb{R}^n$ là vector cột các đạo hàm riêng bậc nhất; lấy Jacobian của ánh xạ gradient này (đạo hàm các thành phần của $\nabla f$ theo tất cả các biến) thu được đúng ma trận Hessian. Nói ngắn gọn: $\mathbf{H}_f = J(\nabla f)$ — đạo hàm bậc hai là đạo hàm của đạo hàm bậc nhất.

> [!TIP]
> Nhớ nhanh phân cấp đạo hàm của hàm nhiều biến:
>
> - **Đạo hàm bậc 1:** gradient $\nabla f$ — vector $n$ chiều, ánh xạ $\mathbb{R}^n \to \mathbb{R}^n$.
> - **Đạo hàm bậc 2:** Hessian $\mathbf{H}_f$ — ma trận $n \times n$ đối xứng; mỗi hàng là gradient của một đạo hàm riêng bậc nhất.

### Cách lấy ma trận Hessian và ký hiệu gọn đạo hàm bậc hai

Để viết cho nhanh, dùng ký hiệu đạo hàm kiểu prime (một nét cho bậc một, hai nét cho bậc hai). Cụ thể:

$$f'_x = \frac{\partial f}{\partial x}, \qquad f'_y = \frac{\partial f}{\partial y}, \qquad f'_z = \frac{\partial f}{\partial z}, \qquad \dots$$

$$f''_{xx} = \frac{\partial^2 f}{\partial x^2}, \qquad f''_{xy} = \frac{\partial^2 f}{\partial x \partial y}, \qquad f''_{yy} = \frac{\partial^2 f}{\partial y^2}, \qquad \dots$$

Hessian viết gọn cho hàm 2 biến $f(x, y)$ và 3 biến $f(x, y, z)$:

$$\mathbf{H}_f = \begin{pmatrix} f''_{xx} & f''_{xy} \\ f''_{yx} & f''_{yy} \end{pmatrix} = \begin{pmatrix} f''_{xx} & f''_{xy} \\ f''_{xy} & f''_{yy} \end{pmatrix}$$

$$\mathbf{H}_f = \begin{pmatrix} f''_{xx} & f''_{xy} & f''_{xz} \\ f''_{yx} & f''_{yy} & f''_{yz} \\ f''_{zx} & f''_{zy} & f''_{zz} \end{pmatrix} = \begin{pmatrix} f''_{xx} & f''_{xy} & f''_{xz} \\ f''_{xy} & f''_{yy} & f''_{yz} \\ f''_{xz} & f''_{yz} & f''_{zz} \end{pmatrix}$$

(Dấu bằng thứ hai dùng tính đối xứng của đạo hàm riêng hỗn hợp: đổi thứ tự lấy đạo hàm không làm kết quả thay đổi.)

**Quy tắc lấy ma trận Hessian (3 bước):**

1. **Đạo hàm bậc 1** — tính gradient theo từng biến (các đạo hàm riêng bậc nhất).
2. **Đạo hàm từng thành phần** — mỗi hàng của Hessian là gradient của một đạo hàm riêng bậc nhất: hàng 1 lấy đạo hàm của thành phần theo $x$ lần lượt theo $x, y, z$; hàng 2 lấy đạo hàm của thành phần theo $y$; hàng 3 lấy đạo hàm của thành phần theo $z$.
3. **Điền ma trận** — xếp các đạo hàm bậc hai vào đúng hàng, cột; kiểm tra đối xứng giữa các phần tử đối xứng qua đường chéo chính.

> [!NOTE]
> Nhớ vị trí: ==hàng $i$ là gradient của đạo hàm riêng thứ $i$; phần tử ở hàng $i$, cột $j$ là đạo hàm của $f$ theo biến thứ $j$ rồi theo biến thứ $i$== (nói ngắn: hàng là "lấy đạo hàm cái gì", cột là "theo biến nào"). Cách nhớ nhanh: ==Hessian là Jacobian của gradient $\nabla f$==.

**Áp dụng cho ví dụ đề thi** $f(x, y, z) = x^2 + y^2 + z^2 - xy + yz - xz$:

- Hàng 1 — gradient của $f'_x = 2x - y - z$ theo $x, y, z$: $(2, -1, -1)$.
- Hàng 2 — gradient của $f'_y = -x + 2y + z$ theo $x, y, z$: $(-1, 2, 1)$.
- Hàng 3 — gradient của $f'_z = -x + y + 2z$ theo $x, y, z$: $(-1, 1, 2)$.

$$\mathbf{H}_f = \begin{pmatrix} f''_{xx} & f''_{xy} & f''_{xz} \\ f''_{yx} & f''_{yy} & f''_{yz} \\ f''_{zx} & f''_{zy} & f''_{zz} \end{pmatrix} = \begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$$

<details>
<summary>Ví dụ tính Hessian của hàm 2 biến</summary>

**Ví dụ.** Với $f(x_1, x_2) = x_1^2 + 3x_1x_2 + 2x_2^2$:

- Đạo hàm riêng bậc nhất: $f'_{x_1} = 2x_1 + 3x_2$, $f'_{x_2} = 3x_1 + 4x_2$.
- Đạo hàm riêng bậc hai: $f''_{x_1 x_1} = 2$, $f''_{x_1 x_2} = f''_{x_2 x_1} = 3$, $f''_{x_2 x_2} = 4$.

$$\mathbf{H}_f = \begin{pmatrix} f''_{x_1 x_1} & f''_{x_1 x_2} \\ f''_{x_2 x_1} & f''_{x_2 x_2} \end{pmatrix} = \begin{pmatrix} 2 & 3 \\ 3 & 4 \end{pmatrix}$$

</details>

### Liên hệ với cực trị (đã học ở buổi 6)

<details>
<summary>Xem bảng phân loại Hessian tại điểm tới hạn và ví dụ điểm yên ngựa</summary>

Hessian mô tả ==độ cong (curvature)== của hàm quanh một điểm, nên tại **điểm tới hạn** (critical point, $\nabla f = 0$) dấu của Hessian quyết định loại cực trị:

| Hessian tại điểm tới hạn          | Ý nghĩa                                          |
| --------------------------------- | ------------------------------------------------ |
| Xác định dương (mọi trị riêng $> 0$)  | Điểm cực tiểu cục bộ (local minimum)         |
| Xác định âm (mọi trị riêng $< 0$)     | Điểm cực đại cục bộ (local maximum)          |
| Không xác định (có cả trị riêng dương và âm) | Điểm yên ngựa (saddle point)           |

Trong ví dụ trên, $\nabla f = 0$ tại $(0, 0)$. Hessian có $\det = 2 \cdot 4 - 3 \cdot 3 = -1 < 0$ nên có hai trị riêng trái dấu, tức ==Hessian không xác định dấu (indefinite)== $\implies$ $(0, 0)$ là **điểm yên ngựa (saddle point)**.

</details>

<details>
<summary>Ghi chú: ký hiệu $\nabla^2 f$ — Hessian hay Laplacian?</summary>

> [!NOTE]
> Slide dùng ký hiệu $\nabla^2 f$ cho Hessian. Một số tài liệu cũng gọi $\nabla^2 f$ là toán tử Laplace (Laplacian) — ở dạng vô hướng đó là **vết (trace)** của Hessian: $\nabla^2 f = \operatorname{tr}(\mathbf{H}_f) = \sum_i \dfrac{\partial^2 f}{\partial x_i^2}$. Bám theo ký hiệu của slide, ở đây $\nabla^2 f = \mathbf{H}_f$.
>
> Xem thêm cách phân loại ma trận xác định dấu và tiêu chuẩn Sylvester ở [buổi 6](./06-18-12-buoi-6-giai-tich-vector-tiep-hoi-quy-tuyen-tinh-xstk).

</details>

## Điều kiện tối ưu (Optimality conditions)

Với hàm **liên tục (continuous)**, **khả vi hai lần (twice differentiable)**, ta có thể mô tả các điểm ứng với **cực trị cục bộ (local optima)** qua các điều kiện sau.

**Đặt ký hiệu.** Cho hàm mục tiêu $\mathcal{L}(\theta)$:

- $g(\theta) = \nabla \mathcal{L}(\theta)$ là **vector gradient (gradient vector)** — vector các đạo hàm riêng bậc nhất.
- $H(\theta) = \nabla^2 \mathcal{L}(\theta)$ là **ma trận Hessian (Hessian matrix)** — ma trận các đạo hàm riêng bậc hai.

Xét một điểm $\theta^* \in \mathbb{R}^D$, đặt $g^* = \left.g(\theta)\right|_{\theta^*}$ là gradient tại $\theta^*$ và $H^* = \left.H(\theta)\right|_{\theta^*}$ là Hessian tương ứng tại $\theta^*$.

### 1. Điều kiện cần (Necessary conditions)

==Nếu $\theta^*$ là cực tiểu cục bộ (local minimum) thì bắt buộc phải có:==

$$g^* = 0 \quad \text{(tức } \theta^* \text{ là điểm dừng — stationary point)}$$

và $H^*$ phải **bán xác định dương (positive semi-definite)**.

**Vì sao gradient phải bằng 0?** Giả sử ta đang ở một điểm $\theta^*$ mà gradient khác 0 ($g^* \neq 0$). Khi đó, nếu đi theo hướng **ngược gradient (negative gradient)** một đoạn nhỏ, giá trị hàm sẽ **giảm** — nên điểm đó chưa phải tối ưu. Vậy muốn là local minimum thì bắt buộc $g^* = 0$.

### 2. Điều kiện đủ (Sufficient conditions)

==Nếu $g^* = 0$ và $H^*$ **xác định dương (positive definite)** thì $\theta^*$ là một cực tiểu cục bộ (local minimum).==

**Vì sao gradient bằng 0 là chưa đủ?** Vì điểm dừng ($g^* = 0$) có thể là một trong ba loại:

- **cực tiểu cục bộ (local minimum)** — nếu $H^*$ xác định dương,
- **cực đại cục bộ (local maximum)** — nếu $H^*$ xác định âm,
- **điểm yên ngựa (saddle point)** — nếu $H^*$ không xác định (indefinite).

Chính dấu của Hessian tại điểm dừng phân biệt ba trường hợp này (bảng ở mục Hessian phía trên).

### Tổng hợp điều kiện cần và đủ

| Loại điều kiện               | Phát biểu                                                                 | Vai trò                                                                 |
| ---------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Cần** (necessary)          | $\theta^*$ là local minimum $\implies g^* = 0$ và $H^*$ bán xác định dương | Điều kiện **bắt buộc**: thỏa mãn mới có thể là local minimum; nhưng một mình nó **chưa đủ** để kết luận |
| **Đủ** (sufficient)          | $g^* = 0$ và $H^*$ xác định dương $\implies \theta^*$ là local minimum    | Điều kiện **đủ** để kết luận $\theta^*$ là local minimum               |

> [!NOTE]
> Nhớ chênh lệch giữa hai cột "bán xác định dương" và "xác định dương":
>
> - Điều kiện **cần** dùng **bán xác định dương** ($H^* \succeq 0$): mọi trị riêng $\geq 0$.
> - Điều kiện **đủ** dùng **xác định dương** ($H^* \succ 0$): mọi trị riêng $> 0$.
>
> Trên slide, điều kiện đủ phát biểu là "$\theta^*$ is a local optimum"; vì $g^* = 0$ và $H^*$ xác định dương nên cụ thể đó là **local minimum**.

> [!TIP]
> Mẹo nhớ: ==gradient bằng 0 là điều kiện **cần** (tìm ứng viên); Hessian xác định dương là điều kiện **đủ** (xác nhận cực tiểu)==. Quy trình giải: giải $g(\theta) = 0$ để tìm điểm dừng → kiểm tra dấu Hessian tại điểm dừng → kết luận loại cực trị.

## Ví dụ: tìm điểm cực trị của hàm 3 biến

> [!WARNING]
> Dạng bài này ==chắc chắn có trong đề thi==: tìm điểm cực trị (extreme point) của hàm nhiều biến bậc hai bằng điều kiện cần và đủ.

**Đề bài.** Cho hàm

$$f(x, y, z) = x^2 + y^2 + z^2 - xy + yz - xz$$

Tìm điểm cực trị (extreme point) của $f$.

<details>
<summary>Lời giải chi tiết (5 bước)</summary>

**Bước 1 — Tính gradient.**

$$\nabla f(x,y,z) = \begin{pmatrix} \dfrac{\partial f}{\partial x} \\[6pt] \dfrac{\partial f}{\partial y} \\[6pt] \dfrac{\partial f}{\partial z} \end{pmatrix} = \begin{pmatrix} 2x - y - z \\ -x + 2y + z \\ -x + y + 2z \end{pmatrix}$$

(Kiểm tra: $\partial f/\partial x = 2x - y - z$; $\partial f/\partial y = 2y - x + z$; $\partial f/\partial z = 2z + y - x$.)

**Bước 2 — Điều kiện cần: giải $\nabla f = 0$ (tìm điểm dừng).**

$$\begin{cases} 2x - y - z = 0 & (1) \\ -x + 2y + z = 0 & (2) \\ -x + y + 2z = 0 & (3) \end{cases}$$

Cộng ba phương trình (1) + (2) + (3) vế theo vế:

$$(2x - x - x) + (-y + 2y + y) + (-z + z + 2z) = 0 \implies 2y + 2z = 0 \implies y = -z$$

- Thay $y = -z$ vào (1): $2x - (-z) - z = 2x = 0 \implies x = 0$.
- Thay $x = 0$, $y = -z$ vào (2): $-0 + 2(-z) + z = -z = 0 \implies z = 0 \implies y = 0$.

Vậy ==điểm dừng duy nhất là $(0, 0, 0)$==.

**Bước 3 — Tính ma trận Hessian.**

$$H(x,y,z) = \begin{pmatrix} \dfrac{\partial^2 f}{\partial x^2} & \dfrac{\partial^2 f}{\partial x \partial y} & \dfrac{\partial^2 f}{\partial x \partial z} \\[8pt] \dfrac{\partial^2 f}{\partial y \partial x} & \dfrac{\partial^2 f}{\partial y^2} & \dfrac{\partial^2 f}{\partial y \partial z} \\[8pt] \dfrac{\partial^2 f}{\partial z \partial x} & \dfrac{\partial^2 f}{\partial z \partial y} & \dfrac{\partial^2 f}{\partial z^2} \end{pmatrix} = \begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$$

Hessian là ma trận hằng (không phụ thuộc $x, y, z$), đối xứng: $H = H^T$.

**Bước 4 — Điều kiện đủ: kiểm tra dấu Hessian bằng tiêu chuẩn Sylvester.**

Các định thức con chính góc trên-trái:

$$H_1 = 2 > 0$$

$$H_2 = \begin{vmatrix} 2 & -1 \\ -1 & 2 \end{vmatrix} = 2 \cdot 2 - (-1)(-1) = 4 - 1 = 3 > 0$$

$$\begin{aligned} H_3 = \det(H) &= 2 \begin{vmatrix} 2 & 1 \\ 1 & 2 \end{vmatrix} - (-1) \begin{vmatrix} -1 & 1 \\ -1 & 2 \end{vmatrix} + (-1) \begin{vmatrix} -1 & 2 \\ -1 & 1 \end{vmatrix} \\ &= 2(4 - 1) + 1(-2 + 1) - 1(-1 + 2) \\ &= 6 - 1 - 1 = 4 > 0 \end{aligned}$$

Vì $H_1 > 0$, $H_2 > 0$, $H_3 > 0$ nên ==$H$ xác định dương (positive definite)==.

**Bước 5 — Kết luận.**

Tại điểm dừng $(0,0,0)$ có $\nabla f = 0$ và Hessian xác định dương $\implies$ ==$(0, 0, 0)$ là điểm cực tiểu cục bộ (local minimum)==. Giá trị cực tiểu:

$$f(0, 0, 0) = 0$$

> [!NOTE]
> **Chứng minh đây là cực tiểu toàn cục (global minimum).** Biến đổi đại số:
>
> $$f(x,y,z) = \frac{1}{2}\left[(x - y)^2 + (y + z)^2 + (x - z)^2\right]$$
>
> (khai triển vế phải ra đúng $x^2 + y^2 + z^2 - xy + yz - xz$). Vì tổng các bình phương luôn $\geq 0$, ta có $f(x,y,z) \geq 0 = f(0,0,0)$ với mọi $(x,y,z)$, và dấu bằng chỉ xảy ra khi $x = y$, $y = -z$, $x = z$ $\implies$ $x = y = z = 0$. Vậy $(0,0,0)$ là ==điểm cực tiểu toàn cục== của $f$.

</details>

> [!WARNING]
> Lỗi hay gặp khi thi: chỉ giải $\nabla f = 0$ rồi kết luận ngay điểm cực trị. Điểm dừng mới chỉ là **ứng viên** — phải kiểm tra Hessian (điều kiện đủ) để biết đó là cực tiểu, cực đại hay điểm yên ngựa. Nhớ đủ ==5 bước==: gradient → giải hệ $\nabla f = 0$ → Hessian → Sylvester/xác định dấu → kết luận.

## Tập lồi, hàm lồi và tối ưu hóa lồi (Convex sets & convex optimization)

### Tập lồi (convex set)

Tập $\mathcal{S}$ được gọi là ==tập lồi (convex set)== nếu với mọi $x, x' \in \mathcal{S}$ và mọi $\lambda \in [0, 1]$:

$$\lambda x + (1 - \lambda)x' \in \mathcal{S}, \qquad \forall \lambda \in [0, 1]$$

- Vế trái là **tổ hợp lồi (convex combination)** của $x$ và $x'$: khi $\lambda$ chạy từ $0$ đến $1$, điểm $\lambda x + (1-\lambda)x'$ vạch ra toàn bộ ==đoạn thẳng nối $x$ và $x'$== ($\lambda = 1$ cho $x$, $\lambda = 0$ cho $x'$).
- Ý nghĩa hình học: ==vẽ đoạn thẳng từ $x$ đến $x'$, mọi điểm trên đoạn thẳng đều nằm trong tập==.

**Minh họa trên slide:**

| Loại | Hình | Vì sao |
| --- | --- | --- |
| Lồi (convex) | Hình chữ nhật bo góc, tam giác, nửa hình tròn | Mọi đoạn thẳng nối hai điểm bất kỳ trong hình đều nằm trọn trong hình |
| Không lồi (not convex) | Đa giác lõm, vành khuyên, hình lượn sóng có chỗ lõm | Chọn được hai điểm mà đoạn nối chúng đi ra ngoài phần tô (vd vành khuyên: hai điểm hai phía đối nhau, đoạn nối qua lỗ rỗng ở giữa) |

### Hàm lồi (convex function)

Hàm $f$ là ==hàm lồi== trên tập lồi $\mathcal{S}$ nếu với mọi $x, x' \in \mathcal{S}$ và mọi $\lambda \in [0, 1]$:

$$f\big(\lambda x + (1 - \lambda)x'\big) \le \lambda f(x) + (1 - \lambda) f(x')$$

- Ý nghĩa hình học: đồ thị hàm lồi cong lên; ==dây cung nối hai điểm trên đồ thị nằm phía trên (hoặc trùng) đồ thị==. Hàm lõm thì ngược lại (dây cung nằm dưới đồ thị).
- Liên hệ Hessian: nếu $f$ khả vi hai lần thì ==$f$ lồi khi và chỉ khi Hessian bán xác định dương (positive semi-definite) trên toàn miền== — tức mọi trị riêng $\geq 0$ tại mọi điểm.

### Tối ưu hóa lồi (convex optimization)

Trong **tối ưu hóa lồi**, ==hàm mục tiêu là hàm lồi xác định trên một tập lồi==. Ba ý quan trọng:

- ==Trong bài toán lồi, mọi điểm cực tiểu cục bộ (local minimum) cũng là điểm cực tiểu toàn cục (global minimum)== — nên tìm được một local minimum là coi như có global minimum.
- Nhiều mô hình được thiết kế sao cho **hàm mục tiêu huấn luyện (training objective) là hàm lồi**.
- Nhờ tính chất trên, các thuật toán tối ưu như gradient descent không phải lo kẹt ở một local minimum không phải global minimum.

> [!NOTE]
> Vì sao "local minimum cũng là global minimum" chỉ đúng trong bài toán lồi? Nếu hàm không lồi (như biểu đồ local vs global ở trên) thì vẫn có thể có local minimum thấp hơn mọi điểm lân cận nhưng chưa bằng global minimum. Tập lồi + hàm lồi loại bỏ khả năng đó: ==hàm lồi không có "thung lũng cục bộ" nào thấp hơn đáy toàn cục==.
