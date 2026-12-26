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

> [!TIP]
> Phân biệt $\arg\min$ và $\min$: $\theta^* = \arg\min_\theta \mathcal{L}(\theta)$ là **điểm/tham số** đạt cực tiểu; còn $\min_\theta \mathcal{L}(\theta) = \mathcal{L}(\theta^*)$ là **giá trị** nhỏ nhất của hàm. Ví dụ ở phần dạng toàn phương: điểm cực tiểu là $\mathbf{x}^* = (-\frac16, \frac13, \frac13)$, còn giá trị cực tiểu là $-\frac34$.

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

Trong ví dụ trên, giải $\nabla f = 0$ (tức $2x_1 + 3x_2 = 0$ và $3x_1 + 4x_2 = 0$) được điểm dừng duy nhất $(0, 0)$. Hessian có $\det = 2 \cdot 4 - 3 \cdot 3 = -1 < 0$ nên có hai trị riêng trái dấu, tức ==Hessian không xác định dấu (indefinite)== $\implies$ $(0, 0)$ là **điểm yên ngựa (saddle point)**.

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

> [!WARNING]
> Điều kiện đủ chỉ kết luận chắc chắn khi $H^*$ **xác định dương** (hoặc **xác định âm** cho cực đại). Nếu $H^*$ suy biến / chỉ **bán xác định dương** (có trị riêng bằng $0$), chưa thể kết luận từ Hessian bậc hai — cần xét đạo hàm bậc cao hơn hoặc tính chất của hàm.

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
- Thay $x = 0$, $y = -z$ vào (2): $0 + 2(-z) + z = -z = 0 \implies z = 0 \implies y = 0$.

Vậy ==điểm dừng duy nhất là $(0, 0, 0)$==.

**Bước 3 — Tính ma trận Hessian.**

$$H(x,y,z) = \begin{pmatrix} \dfrac{\partial^2 f}{\partial x^2} & \dfrac{\partial^2 f}{\partial x \partial y} & \dfrac{\partial^2 f}{\partial x \partial z} \\[8pt] \dfrac{\partial^2 f}{\partial y \partial x} & \dfrac{\partial^2 f}{\partial y^2} & \dfrac{\partial^2 f}{\partial y \partial z} \\[8pt] \dfrac{\partial^2 f}{\partial z \partial x} & \dfrac{\partial^2 f}{\partial z \partial y} & \dfrac{\partial^2 f}{\partial z^2} \end{pmatrix} = \begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$$

Viết gọn bằng ký hiệu $f''$ (dễ nhìn hơn):

$$H(x,y,z) = \begin{pmatrix} f''_{xx} & f''_{xy} & f''_{xz} \\ f''_{yx} & f''_{yy} & f''_{yz} \\ f''_{zx} & f''_{zy} & f''_{zz} \end{pmatrix} = \begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & 1 \\ -1 & 1 & 2 \end{pmatrix}$$

Trong đó các phần tử đối xứng qua đường chéo chính bằng nhau (ví dụ $f''_{xy} = f''_{yx} = -1$).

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

Hàm $f(\mathbf{x})$ được gọi là ==hàm lồi (convex function)== nếu nó được xác định trên một tập lồi $\mathcal{S}$ và với mọi $\mathbf{x}, \mathbf{y} \in \mathcal{S}$ và mọi $0 \le \lambda \le 1$:

$$f\big(\lambda \mathbf{x} + (1 - \lambda)\mathbf{y}\big) \le \lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y})$$

**Ý nghĩa trên đồ thị:**

- **Hàm lồi** (đồ thị bên trái trong slide): dây cung màu đỏ nối hai điểm trên đồ thị nằm phía trên (hoặc trùng) đồ thị. Điểm chia dây cung theo tỉ lệ $\lambda$ và $1 - \lambda$ có giá trị $\lambda f(\mathbf{x}) + (1 - \lambda) f(\mathbf{y})$, luôn $\geq$ giá trị hàm $f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y})$.
- **Không lồi cũng không lõm** (đồ thị bên phải): dây cung cắt qua đồ thị — có đoạn nằm dưới đồ thị, có đoạn nằm trên.
- **Liên hệ Hessian**: xem định lý điều kiện lồi qua Hessian ở dưới.

**Các khái niệm liên quan:**

| Khái niệm                                   | Định nghĩa                                                                                                                 |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Hàm lồi chặt (strictly convex)              | Bất đẳng thức **nghiêm ngặt**: $f(\lambda \mathbf{x} + (1-\lambda)\mathbf{y}) < \lambda f(\mathbf{x}) + (1-\lambda)f(\mathbf{y})$ với mọi $\mathbf{x} \neq \mathbf{y}$ và $0 < \lambda < 1$ |
| Hàm lõm (concave)                            | $-f$ là hàm lồi; tương đương bất đẳng thức đổi chiều thành $\geq$                                                          |
| Không lồi cũng không lõm (neither convex nor concave) | Không thỏa định nghĩa hàm lồi lẫn hàm lõm trên toàn miền                                                           |

**Ví dụ hàm lồi 1 biến (1D convex functions):**

- $x^2$
- $e^{ax}$
- $-\log(x)$ (với $x > 0$)
- $x^a$ với $a > 1$, $x > 0$
- $\lvert x \rvert^a$ với $a \ge 1$
- $x \log x$ với $x > 0$

> [!NOTE]
> Kiểm tra nhanh bằng đạo hàm bậc hai: $f''(x) \ge 0$ trên miền xác định thì $f$ lồi. Ví dụ $(x^2)'' = 2 > 0$; $(-\log x)'' = 1/x^2 > 0$ với $x > 0$; $(x^a)'' = a(a-1)x^{a-2} > 0$ với $a > 1, x > 0$; $(x \log x)'' = 1/x > 0$ với $x > 0$; còn $(e^{ax})'' = a^2 e^{ax} \ge 0$ với mọi $a$.

### Điều kiện lồi qua Hessian (định lý)

**Định lý (Theorem).** Giả sử $f: \mathbb{R}^n \to \mathbb{R}$ ==khả vi hai lần (twice differentiable)== trên miền xác định của nó, ký hiệu $\operatorname{dom}(f)$. Khi đó:

- ==$f$ lồi (convex) $\iff$ Hessian $\mathbf{H} = \nabla^2 f(\mathbf{x})$ là bán xác định dương (positive semi-definite) với mọi $\mathbf{x} \in \operatorname{dom}(f)$==.
- Hơn nữa, $f$ **lồi chặt (strictly convex)** nếu $\mathbf{H}$ là **xác định dương (positive definite)**.

> [!TIP]
> Nhớ nhanh: ==Hessian bán xác định dương $\leftrightarrow$ hàm lồi; Hessian xác định dương $\Rightarrow$ hàm lồi chặt==. Slide phát biểu chiều "nếu" cho tính lồi chặt: Hessian xác định dương ở mọi điểm thì $f$ lồi chặt. Trong 1D: $f''(x) \ge 0\ \forall x \iff f$ lồi; $f''(x) > 0\ \forall x \implies f$ lồi chặt.

### Ví dụ: dạng toàn phương (quadratic form)

Xét dạng toàn phương:

$$f(\mathbf{x}) = \mathbf{x}^T A \mathbf{x}$$

với $\mathbf{x} \in \mathbb{R}^n$ và $A$ là ma trận $n \times n$.

- Gradient: $\nabla f(\mathbf{x}) = (A + A^T)\mathbf{x}$.
- Hessian: $\mathbf{H}(\mathbf{x}) = \nabla^2 f(\mathbf{x}) = A + A^T$ (ma trận hằng, không phụ thuộc $\mathbf{x}$).
- Nếu $A$ **đối xứng** ($A = A^T$) thì $\nabla f(\mathbf{x}) = 2A\mathbf{x}$ và $\mathbf{H} = 2A$. Theo định lý trên: ==$f$ lồi $\iff A$ bán xác định dương==; và ==$f$ lồi chặt nếu $A$ xác định dương==.
- Nếu $A$ không đối xứng thì chỉ **phần đối xứng** $S = \dfrac{A + A^T}{2}$ quyết định tính lồi, vì $\mathbf{x}^T A \mathbf{x} = \mathbf{x}^T S \mathbf{x}$; khi đó $\mathbf{H} = A + A^T = 2S$.

**Phân loại tính lồi của $f(\mathbf{x}) = \mathbf{x}^T A \mathbf{x}$ theo trị riêng của $A$** (với $A$ đối xứng):

| Trị riêng của $A$ | Tính chất của $f$ |
| --- | --- |
| Mọi trị riêng $\ge 0$ ($A$ bán xác định dương) | ==Lồi (convex)== |
| Mọi trị riêng $> 0$ ($A$ xác định dương) | ==Lồi chặt (strictly convex)== |
| Có cả trị riêng dương lẫn âm (mixed sign) | ==Không lồi cũng không lõm (neither convex nor concave)== |
| Mọi trị riêng $\le 0$ ($A$ bán xác định âm) | Lõm (concave) — vì $-f$ là hàm lồi |
| Mọi trị riêng $< 0$ ($A$ xác định âm) | Lõm chặt (strictly concave) |

> [!NOTE]
> Trực quan theo slide: ==hàm lồi có hình dạng cái bát (bowl)== — cong lên, có đáy thấp nhất; càng đi ra xa đáy theo mọi hướng thì giá trị càng tăng. Với $f(\mathbf{x}) = \mathbf{x}^T A \mathbf{x}$ mà $A$ có trị riêng trái dấu (mixed sign) thì theo hướng vector riêng dương hàm cong lên, theo hướng vector riêng âm hàm cong xuống — nên ==không lồi cũng không lõm== (liên hệ: Hessian indefinite tại điểm yên ngựa). Hai dòng cuối bảng (bán xác định âm / xác định âm) suy ra từ định nghĩa hàm lõm ($-f$ lồi); slide chỉ nêu ba dòng đầu.

### Dạng toàn phương tổng quát (general quadratic form)

Xét hàm:

$$f(\mathbf{x}) = \mathbf{x}^T A \mathbf{x} + \mathbf{b}\mathbf{x} + c$$

(slide viết $\mathbf{b}\mathbf{x}$ — hạng bậc nhất, chính xác hơn là $\mathbf{b}^T \mathbf{x}$ với $\mathbf{b}$ là vector), trong đó $A$ **đối xứng** ($A = A^T$) và $c$ là hằng số.

- Gradient: $\nabla f(\mathbf{x}) = 2A\mathbf{x} + \mathbf{b}$; Hessian: $\mathbf{H} = \nabla^2 f(\mathbf{x}) = 2A$.
- Hạng bậc nhất $\mathbf{b}\mathbf{x}$ và hằng số $c$ **không ảnh hưởng** đến Hessian (đạo hàm bậc hai của chúng bằng 0).
- Do đó: ==$f$ lồi $\iff A$ bán xác định dương, độc lập với $\mathbf{b}, c$==. Tương tự, $f$ lồi chặt nếu $A$ xác định dương.

**Cách nhận diện $A, \mathbf{b}, c$ từ biểu thức:**

- Hệ số của $x_i^2$ = phần tử đường chéo $A_{ii}$.
- Hệ số của hạng $x_i x_j$ ($i \neq j$) **chia đôi** thành $A_{ij} = A_{ji}$ (vì $x_i x_j$ đóng góp $A_{ij} + A_{ji} = 2A_{ij}$ khi $A$ đối xứng).
- Hệ số của $x_i$ = thành phần $b_i$; hằng số tự do = $c$.

**Bài tập (ví dụ thi).** Cho:

$$f(x_1, x_2, x_3) = 3x_1^2 + 3x_2^2 + 4x_3^2 + 4x_1x_2 + 2x_1x_3 + 2x_2x_3 - x_1 - 2x_2 - 3x_3$$

1. Xác định hàm lồi hay lõm (convex or concave).
2. Tìm giá trị nhỏ nhất / lớn nhất toàn cục (global minimum / maximum) của $f$.

<details>
<summary>Lời giải</summary>

**Bước 1 — Viết dạng ma trận.**

$$A = \begin{pmatrix} 3 & 2 & 1 \\ 2 & 3 & 1 \\ 1 & 1 & 4 \end{pmatrix}, \qquad \mathbf{b} = \begin{pmatrix} -1 \\ -2 \\ -3 \end{pmatrix}, \qquad c = 0$$

Giải thích: các hệ số bình phương $3, 3, 4$ là đường chéo; hệ số $4x_1x_2$ chia đôi thành $A_{12} = A_{21} = 2$; hệ số $2x_1x_3$ chia đôi thành $A_{13} = A_{31} = 1$; hệ số $2x_2x_3$ chia đôi thành $A_{23} = A_{32} = 1$; các hệ số $-1, -2, -3$ của $x_1, x_2, x_3$ là $\mathbf{b}$.

> [!NOTE]
> ==Để ý ma trận $A$ đi với bậc 2: $x_1 x_2$ (và $x_1x_3, x_2x_3$) cũng tính là bậc 2, nên gom vào $A$== (chia đôi hệ số cho hai ô đối xứng $A_{ij}, A_{ji}$). Còn ==$\mathbf{b}$ là vector bậc 1== — chỉ đi với các hạng bậc nhất $x_1, x_2, x_3$. Đừng nhầm hạng chéo bậc 2 vào $\mathbf{b}$.

**Bước 2 — Xét tính lồi của $A$.**

**Cách 1 — Tiêu chuẩn Sylvester:**

$$A_1 = 3 > 0$$

$$A_2 = \begin{vmatrix} 3 & 2 \\ 2 & 3 \end{vmatrix} = 3 \cdot 3 - 2 \cdot 2 = 9 - 4 = 5 > 0$$

$$\begin{aligned} A_3 = \det(A) &= 3 \begin{vmatrix} 3 & 1 \\ 1 & 4 \end{vmatrix} - 2 \begin{vmatrix} 2 & 1 \\ 1 & 4 \end{vmatrix} + 1 \begin{vmatrix} 2 & 3 \\ 1 & 1 \end{vmatrix} \\ &= 3(12 - 1) - 2(8 - 1) + 1(2 - 3) \\ &= 33 - 14 - 1 = 18 > 0 \end{aligned}$$

Mọi định thức con chính đều dương $\implies$ ==$A$ xác định dương (positive definite)== $\implies$ ==$f$ lồi chặt (strictly convex)==, không phải hàm lõm. (Điều này độc lập với $\mathbf{b}, c$.)

**Cách 2 — Xét dấu trị riêng (cách làm theo slide):**

Giải phương trình đặc trưng $|A - \lambda I| = 0$:

$$|A - \lambda I| = \begin{vmatrix} 3 - \lambda & 2 & 1 \\ 2 & 3 - \lambda & 1 \\ 1 & 1 & 4 - \lambda \end{vmatrix} = (\lambda - 1)(-\lambda^2 + 9\lambda - 18)$$

$$|A - \lambda I| = 0 \iff (\lambda - 1)(-\lambda^2 + 9\lambda - 18) = 0 \iff \lambda = 1;\ \lambda = 3;\ \lambda = 6$$

(phần $-\lambda^2 + 9\lambda - 18 = 0 \iff \lambda^2 - 9\lambda + 18 = 0 \iff (\lambda - 3)(\lambda - 6) = 0$).

Vì ==mọi trị riêng đều dương== ($\lambda = 1,\ 3,\ 6 > 0$) $\implies$ $A$ xác định dương (positive definite) $\implies$ ==$f$ là hàm lồi chặt (strictly convex) $\implies$ $f$ có duy nhất một điểm cực tiểu toàn cục (unique global minimum)==.

> [!NOTE]
> Hai cách tương đương: Sylvester nhanh khi ma trận còn nhỏ; xét trị riêng cho biết rõ bản chất (mọi trị riêng dương $\iff$ xác định dương) nhưng phải giải phương trình đặc trưng bậc $n$. Slide dùng cách xét trị riêng.

**Bước 3 — Tìm điểm dừng (điều kiện cần).**

$$\nabla f(\mathbf{x}) = 2A\mathbf{x} + \mathbf{b} = \begin{pmatrix} 6x_1 + 4x_2 + 2x_3 - 1 \\ 4x_1 + 6x_2 + 2x_3 - 2 \\ 2x_1 + 2x_2 + 8x_3 - 3 \end{pmatrix} = \mathbf{0}$$

Viết dưới dạng vector hàng như slide:

$$\nabla f(x_1, x_2, x_3) = \left(6x_1 + 4x_2 + 2x_3 - 1,\ 4x_1 + 6x_2 + 2x_3 - 2,\ 2x_1 + 2x_2 + 8x_3 - 3\right)$$

Tương đương $2A\mathbf{x} = -\mathbf{b} = (1, 2, 3)^T$. Chia hai vế cho 2 được hệ $A\mathbf{x} = \left(\frac{1}{2}, 1, \frac{3}{2}\right)^T$:

$$\begin{cases} 3x_1 + 2x_2 + x_3 = \frac{1}{2} & (1) \\ 2x_1 + 3x_2 + x_3 = 1 & (2) \\ x_1 + x_2 + 4x_3 = \frac{3}{2} & (3) \end{cases}$$

- Lấy (1) − (2): $x_1 - x_2 = -\frac{1}{2} \implies x_2 = x_1 + \frac{1}{2}$.
- Thay $x_2$ vào (1): $3x_1 + 2\left(x_1 + \frac{1}{2}\right) + x_3 = \frac{1}{2} \implies 5x_1 + 1 + x_3 = \frac{1}{2} \implies x_3 = -\frac{1}{2} - 5x_1$.
- Thay $x_2, x_3$ vào (3): $x_1 + \left(x_1 + \frac{1}{2}\right) + 4\left(-\frac{1}{2} - 5x_1\right) = \frac{3}{2}$

$$2x_1 + \frac{1}{2} - 2 - 20x_1 = \frac{3}{2} \implies -18x_1 = 3 \implies x_1 = -\frac{1}{6}$$

- Suy ra $x_2 = -\frac{1}{6} + \frac{1}{2} = \frac{1}{3}$ và $x_3 = -\frac{1}{2} - 5\left(-\frac{1}{6}\right) = -\frac{1}{2} + \frac{5}{6} = \frac{1}{3}$.

Vậy ==điểm dừng duy nhất là $\mathbf{x}^* = \left(-\frac{1}{6}, \frac{1}{3}, \frac{1}{3}\right)$==.

**Bước 4 — Kết luận cực trị toàn cục.**

Vì $f$ lồi chặt trên $\mathbb{R}^3$ nên điểm dừng duy nhất này là ==điểm cực tiểu toàn cục (global minimum)==. Hàm **không có cực đại toàn cục** vì $f \to +\infty$ khi $\lVert \mathbf{x} \rVert \to \infty$ (do phần bậc hai xác định dương).

Giá trị cực tiểu — dùng $A\mathbf{x}^* = -\frac{\mathbf{b}}{2}$:

$$f(\mathbf{x}^*) = (\mathbf{x}^*)^T A \mathbf{x}^* + \mathbf{b}^T \mathbf{x}^* = (\mathbf{x}^*)^T\left(-\frac{\mathbf{b}}{2}\right) + \mathbf{b}^T \mathbf{x}^* = \frac{1}{2}\mathbf{b}^T \mathbf{x}^*$$

$$\mathbf{b}^T \mathbf{x}^* = (-1)\left(-\frac{1}{6}\right) + (-2)\left(\frac{1}{3}\right) + (-3)\left(\frac{1}{3}\right) = \frac{1}{6} - \frac{2}{3} - 1 = -\frac{3}{2}$$

$$f(\mathbf{x}^*) = \frac{1}{2} \cdot \left(-\frac{3}{2}\right) = -\frac{3}{4}$$

==Đáp số: global minimum $= -\frac{3}{4}$ tại $\mathbf{x}^* = \left(-\frac{1}{6}, \frac{1}{3}, \frac{1}{3}\right)$; không có global maximum.==

</details>

### Bảng đạo hàm ma trận hay dùng (matrix calculus)

Với $\mathbf{x}$ là vector cột, bảng đạo hàm theo quy ước **numerator layout** (kết quả viết dạng vector hàng):

| $y$ | $\dfrac{\partial y}{\partial \mathbf{x}}$ |
| --- | --- |
| $\mathbf{A}\mathbf{x}$ | $\mathbf{A}$ |
| $\mathbf{x}^T \mathbf{A}$ | $\mathbf{A}^T$ |
| $\mathbf{x}^T \mathbf{x}$ | $2\mathbf{x}^T$ |
| $\mathbf{x}^T \mathbf{A} \mathbf{x}$ | $\mathbf{x}^T \mathbf{A} + \mathbf{x}^T \mathbf{A}^T$ |

> [!NOTE]
> Bảng viết đạo hàm dạng **vector hàng**; nếu viết gradient dạng **vector cột** (như trong các mục trên của ghi chú này) thì lấy chuyển vị:
>
> - $\nabla_{\mathbf{x}}(\mathbf{x}^T \mathbf{x}) = 2\mathbf{x}$.
> - $\nabla_{\mathbf{x}}(\mathbf{x}^T A \mathbf{x}) = (A + A^T)\mathbf{x}$; nếu $A$ đối xứng ($A = A^T$) thì $\nabla_{\mathbf{x}}(\mathbf{x}^T A \mathbf{x}) = 2A\mathbf{x}$ (khớp hệ số $2A$ ở dạng toàn phương phía trên).
> - Với $f(\mathbf{x}) = \mathbf{x}^T A \mathbf{x} + \mathbf{b}^T \mathbf{x} + c$ và $A$ đối xứng: $\nabla f(\mathbf{x}) = 2A\mathbf{x} + \mathbf{b}$.

### Tối ưu hóa lồi (convex optimization)

Trong **tối ưu hóa lồi**, ==hàm mục tiêu là hàm lồi xác định trên một tập lồi==. Ba ý quan trọng:

- ==Trong bài toán lồi, mọi điểm cực tiểu cục bộ (local minimum) cũng là điểm cực tiểu toàn cục (global minimum)== — nên tìm được một local minimum là coi như có global minimum.
- Nhiều mô hình được thiết kế sao cho **hàm mục tiêu huấn luyện (training objective) là hàm lồi**.
- Nhờ tính chất trên, các thuật toán tối ưu như gradient descent không phải lo kẹt ở một local minimum không phải global minimum.

> [!NOTE]
> Vì sao "local minimum cũng là global minimum" chỉ đúng trong bài toán lồi? Nếu hàm không lồi (như biểu đồ local vs global ở trên) thì vẫn có thể có local minimum thấp hơn mọi điểm lân cận nhưng chưa bằng global minimum. Tập lồi + hàm lồi loại bỏ khả năng đó: ==hàm lồi không có "thung lũng cục bộ" nào thấp hơn đáy toàn cục==.

> [!WARNING]
> Tính chất "local minimum cũng là global minimum" cần **đủ cả hai điều kiện**: hàm mục tiêu **lồi** và tập xác định / ràng buộc **lồi**. Nếu miền ràng buộc không lồi (hoặc hàm không lồi), vẫn có thể có cực tiểu cục bộ không phải toàn cục.

## Phương pháp bậc nhất (First-order methods)

- Ta xét các **phương pháp tối ưu lặp (iterative optimization methods)** dùng ==đạo hàm bậc nhất (first-order derivatives)== của hàm mục tiêu (tức gradient).
- Chúng xác định hướng nào là ==xuống dốc (downhill)==, nhưng **bỏ qua thông tin độ cong (curvature)** — không dùng Hessian.
- Mọi thuật toán nhóm này đều yêu cầu người dùng chỉ định một **điểm khởi đầu (starting point)** $\theta_0$.
- Ở mỗi vòng lặp (iteration) $t$, thực hiện cập nhật:

$$\theta_{t+1} = \theta_t + \rho_t d_t$$

Trong đó:

- $\rho_t$ là **kích thước bước (step size)** hay **tốc độ học (learning rate)**.
- $d_t$ là **hướng giảm (descent direction)**; ví dụ phổ biến là ==hướng ngược gradient (negative of the gradient)==:

$$g_t = \left.\nabla_\theta \mathcal{L}(\theta)\right|_{\theta_t}, \qquad d_t = -g_t$$

- Các bước cập nhật được lặp tiếp cho đến khi đạt **điểm dừng (stationary point)** — nơi gradient bằng 0.

> [!WARNING]
> Kích thước bước $\rho_t$ phải chọn cẩn thận: **quá lớn** dễ vượt qua đáy gây phân kỳ (với hàm bậc hai, learning rate an toàn cỡ $\rho_t < 2/\lambda_{\max}$ của Hessian), còn **quá nhỏ** thì hội tụ chậm. Thực tế thường dùng learning rate giảm dần theo vòng lặp hoặc chọn theo độ cong của hàm.

```mermaid
flowchart TD
    A["Chọn điểm khởi đầu θ_0"] --> B["Tính gradient g_t = ∇L(θ_t)"]
    B --> C["Chọn bước ρ_t và hướng d_t"]
    C --> D["Cập nhật θ_{t+1} = θ_t + ρ_t d_t"]
    D --> E{"g_t = 0?"}
    E -- "chưa" --> B
    E -- "rồi" --> F["Điểm dừng (stationary point)"]
```

> [!NOTE]
> Khi chọn $d_t = -g_t$, công thức cập nhật trở thành $\theta_{t+1} = \theta_t - \rho_t g_t$ — chính là **hạ gradient (gradient descent)**. Muốn **tối đa hóa**, đi theo hướng gradient ($d_t = +g_t$, gradient ascent) hoặc đổi dấu hàm mục tiêu. Tên "first-order" ý nói chỉ dùng đạo hàm bậc nhất, khác với phương pháp bậc hai (second-order) như phương pháp Newton (có dùng Hessian).

> [!TIP]
> Điều kiện dừng $g_t = 0$ chỉ đảm bảo $\theta_t$ là **điểm dừng** — có thể là cực tiểu, cực đại hay điểm yên ngựa (phân loại nhờ Hessian). Trong bài toán lồi, điểm dừng chính là cực tiểu toàn cục.

### Minh họa: hai điểm khởi đầu dẫn tới hai đáy khác nhau

Xét hàm mục tiêu không lồi:

$$\mathcal{L}(\theta) = 0.1\theta_1^2 + \sin\theta_1 + 0.3(\theta_2 - 0.3\theta_1)^2$$

![Bề mặt mất mát hai đáy: từ điểm khởi đầu θ₀ᴬ quỹ đạo gradient descent màu xanh dương trượt về cực tiểu toàn cục với L = −0,79, còn từ θ₀ᴮ quỹ đạo màu đỏ bị giữ ở cực tiểu cục bộ với L = 0,83; giữa hai đáy là điểm yên ngựa](../assets/opt_gd_two_basins_3d.webp)

*Minh họa gradient descent trên bề mặt mất mát hai đáy: cùng một thuật toán nhưng hai điểm khởi đầu dẫn tới hai đáy khác nhau — toàn cục ($L = -0.79$) hay cục bộ ($L = 0.83$). Nguồn: ảnh minh họa trong repo.*

**Đọc hình:**

- Bề mặt là đồ thị của $\mathcal{L}(\theta)$ theo hai tham số $\theta_1$ (trục ngang) và $\theta_2$ (trục chéo), trục đứng là giá trị $L(\theta)$.
- **Hai điểm khởi đầu:** $\theta_0^A$ (chấm xanh dương) và $\theta_0^B$ (chấm đỏ).
  - Từ $\theta_0^A$, quỹ đạo gradient descent **màu xanh dương** trượt về **cực tiểu toàn cục (global minimum)** — ngôi sao cam, $L \approx -0.79$.
  - Từ $\theta_0^B$, quỹ đạo gradient descent **màu đỏ** bị giữ lại ở **cực tiểu cục bộ (local minimum)** — ngôi sao tím, $L \approx 0.83$.
- Giữa hai đáy là một **điểm yên ngựa (saddle point)** (dấu × nâu cam); đường đồng mức nét đứt màu nâu đi qua điểm này.
- Các mũi tên nhỏ trên mặt phẳng đáy là **trường $-\nabla L$** (mũi tên đen, đã chuẩn hóa độ dài nên chỉ cho biết hướng downhill). Tại điểm khởi đầu: mũi tên đỏ là gradient $\nabla L(\theta_0)$ (hướng tăng nhanh nhất), còn hướng bước GD là $-\nabla L(\theta_0)$ (mũi tên xanh lá, ngược gradient).

> [!NOTE]
> Vì hàm không lồi nên ==kết quả của gradient descent phụ thuộc vào điểm khởi đầu==: chỉ cần rơi vào "lưu vực" của đáy cục bộ là kẹt ở local minimum ($L = 0.83$) dù tồn tại đáy sâu hơn ($L = -0.79$). Đây là lý do các phương pháp bậc nhất cần chọn $\theta_0$ tốt (hoặc chạy nhiều lần với nhiều điểm khởi đầu), và là động lực để thiết kế mô hình có hàm mục tiêu lồi.

## Hồi quy tuyến tính (Linear Regression)

**Bài toán.** Cho tập dữ liệu gồm $n$ điểm $(\mathbf{x}_i, y_i)$, trong đó $\mathbf{x}_i \in \mathbb{R}^d$ là vector đặc trưng (features), còn $y_i \in \mathbb{R}$ là **giá trị thực liên tục** (bài toán hồi quy — regression). Ta muốn học một hàm tuyến tính dự đoán $y$ từ $\mathbf{x}$:

- 1 đặc trưng: $\hat{y} = w x + b$.
- 2 đặc trưng (như hình minh họa dữ liệu 2D): $\hat{y} = w_1 x_1 + w_2 x_2 + b$.
- Tổng quát: $\hat{y} = \mathbf{w}^T \mathbf{x} + b$.

(Thường gộp bias $b$ vào $\mathbf{w}$ bằng cách thêm một đặc trưng $x_0 = 1$; với $n$ điểm dữ liệu, viết dạng ma trận $\hat{\mathbf{y}} = \mathbf{X}\mathbf{w}$, trong đó $\mathbf{X}$ là ma trận thiết kế (design matrix) $n \times d$.)

**Hàm mất mát (loss function).** Đo mức lỗi bằng **bình phương sai số (squared error / least squares)**:

$$L(\mathbf{w}, b) = \frac{1}{n}\sum_{i=1}^n \big(y_i - \hat{y}_i\big)^2$$

hoặc dạng ma trận (bỏ hệ số chuẩn hóa):

$$L(\mathbf{w}) = \lVert \mathbf{X}\mathbf{w} - \mathbf{y} \rVert^2$$

==Hồi quy tuyến tính chính là bài toán bình phương tối thiểu (least squares)==: tìm đường thẳng (siêu phẳng) khớp dữ liệu nhất.

**Cách giải:**

- **Nghiệm đóng (closed-form)** — giải $\nabla_{\mathbf{w}} L = \mathbf{0}$ cho **phương trình chuẩn (normal equations)**:

$$\mathbf{X}^T \mathbf{X}\mathbf{w} = \mathbf{X}^T\mathbf{y} \quad \Longrightarrow \quad \hat{\mathbf{w}} = \left(\mathbf{X}^T \mathbf{X}\right)^{-1}\mathbf{X}^T\mathbf{y}$$

(với điều kiện $\mathbf{X}^T\mathbf{X}$ khả nghịch). Xem chi tiết ở [buổi 2](./02-06-11-buoi-2-tong-quan-machine-learning) và [buổi 5](./05-11-12-buoi-5-hinh-chieu-tri-rieng-vector-rieng-ma-tran-xac-dinh-duong-giai-tich-vector).

- **Gradient descent** — lặp $\mathbf{w} \leftarrow \mathbf{w} - \rho_t \nabla L(\mathbf{w})$ khi dữ liệu lớn / không muốn nghịch đảo ma trận. Vì $L$ là hàm **lồi** (Hessian $2\mathbf{X}^T\mathbf{X}$ bán xác định dương), điểm cực tiểu cục bộ cũng là cực tiểu toàn cục.

> [!NOTE]
> Công thức nghiệm đóng cần $\mathbf{X}^T\mathbf{X}$ khả nghịch (các cột của $\mathbf{X}$ độc lập tuyến tính). Nếu không khả nghịch (đặc trưng phụ thuộc tuyến tính, hoặc số đặc trưng lớn hơn số điểm dữ liệu), có thể dùng **giả nghịch đảo (pseudo-inverse)** hoặc thêm **chính quy (ridge regression)**: $\hat{\mathbf{w}} = (\mathbf{X}^T\mathbf{X} + \lambda I)^{-1}\mathbf{X}^T\mathbf{y}$ với $\lambda > 0$.

**Liên hệ các kiến thức đã học:**

- Gradient: $\nabla_{\mathbf{w}} L = 2\mathbf{X}^T(\mathbf{X}\mathbf{w} - \mathbf{y})$.
- Nghiệm bình phương tối thiểu $\mathbf{X}\hat{\mathbf{w}}$ là ==hình chiếu vuông góc của $\mathbf{y}$ lên không gian cột của $\mathbf{X}$==.
- Với nhiễu Gauss, tối thiểu bình phương sai số tương đương **ước lượng hợp lý cực đại (Maximum Likelihood — MLE)** — liên hệ phần MLE của buổi học này.

### Hồi quy tuyến tính vs Hồi quy logistic

| Tiêu chí            | Hồi quy tuyến tính (Linear Regression)                                            | Hồi quy logistic (Logistic Regression)                                                      |
| ------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Loại bài toán       | Hồi quy (regression)                                                              | Phân loại nhị phân (binary classification)                                                   |
| Đầu ra              | Giá trị thực liên tục $\hat{y} \in \mathbb{R}$                                    | Xác suất $a \in (0,1)$ thuộc lớp 1, rồi dự đoán nhãn 0/1                                     |
| Điểm số (score)     | $z = \mathbf{w}^T\mathbf{x} + b$                                                  | $z = \mathbf{w}^T\mathbf{x} + b$ (giống nhau)                                                |
| Hàm kích hoạt       | Không (identity): $\hat{y} = z$                                                   | Sigmoid: $a = \sigma(z) = \dfrac{1}{1 + e^{-z}}$                                             |
| Hàm mất mát         | Bình phương sai số (squared error / MSE)                                          | Negative log-likelihood / cross-entropy (dẫn từ MLE) — học tiếp                              |
| Cách giải           | Nghiệm đóng (normal equations) hoặc gradient descent                             | Không có nghiệm đóng cho MLE — dùng gradient descent                                         |

> [!NOTE]
> Điểm chung mấu chốt: cả hai đều tính ==điểm số tuyến tính (score)== $z = \mathbf{w}^T\mathbf{x} + b$ từ các tham số $\mathbf{w}, b$; khác nhau ở **đầu ra** (giá trị thực hay xác suất) và **hàm mất mát**. Hồi quy tuyến tính dùng cho bài toán hồi quy; hồi quy logistic "bọc" score qua sigmoid để giải bài toán phân loại nhị phân.

## Hồi quy logistic (Logistic Regression)

**Bài toán.** Với mỗi điểm dữ liệu đầu vào $\mathbf{x} = (x_1, x_2)$, ta muốn đầu ra của mô hình **dự đoán nhãn (label)** của điểm dữ liệu là **nhãn 0 (lớp đỏ)** hay **nhãn 1 (lớp xanh)**.

**Cách dự đoán:**

**Bước 1 — Tính điểm số (score)** — tổ hợp tuyến tính của các đặc trưng:

$$z = \text{score} = w_1 x_1 + w_2 x_2 + b = \mathbf{w}^T \mathbf{x} + b$$

trong đó $\mathbf{x} = (x_1, x_2)^T$, $\mathbf{w} = (w_1, w_2)^T$; $w_1, w_2$ là trọng số (weights), $b$ là hệ số chệch (bias).

**Bước 2 — Đưa qua hàm sigmoid** để đổi điểm số thành **xác suất** điểm dữ liệu thuộc lớp xanh (label 1):

$$a = g(z) = \sigma(z) = \frac{1}{1 + e^{-z}}$$

- $a$ là ==xác suất mô hình dự đoán điểm dữ liệu $\mathbf{x}$ thuộc lớp xanh (label 1)==: $a = P(y = 1 \mid \mathbf{x})$.
- Miền giá trị: $0 < g(z) < 1$ với mọi $z \in \mathbb{R}$; tương tự $0 < g(\mathbf{x}) < 1$ với mọi $\mathbf{x} \in \mathbb{R}^2$ (ở đây viết gọn $g(\mathbf{x}) = \sigma(\mathbf{w}^T\mathbf{x} + b)$).
- Quy tắc dự đoán nhãn: nếu $a \ge 0.5$ (tức $z \ge 0$) → **nhãn 1 (lớp xanh)**; nếu $a < 0.5$ (tức $z < 0$) → **nhãn 0 (lớp đỏ)**.

> [!NOTE]
> ==Score $z$ không phải xác suất==: $z$ có thể âm hoặc lớn hơn $1$. Chỉ sau khi qua sigmoid mới được $a \in (0, 1)$ là xác suất thuộc lớp 1. Ngưỡng quyết định $0.5$ áp cho **xác suất $a$**, tương đương ngưỡng $z = 0$ cho score.

**Tính chất hàm sigmoid** (mở rộng):

$$0 < \sigma(z) < 1, \qquad \sigma(0) = \frac{1}{2}, \qquad \lim_{z \to +\infty}\sigma(z) = 1, \qquad \lim_{z \to -\infty}\sigma(z) = 0$$

- Hàm đơn điệu tăng, nhận giá trị trong $(0, 1)$ — biến score (miền $(-\infty, +\infty)$) thành xác suất (miền $(0, 1)$).
- Đạo hàm: $\sigma'(z) = \sigma(z)\big(1 - \sigma(z)\big)$ (sẽ dùng khi tính gradient của hàm mất mát).

**Minh họa dữ liệu 2D (Input 2D points):** đồ thị có hai trục $x_1, x_2$; các điểm dữ liệu gồm hai lớp: **lớp đỏ (label 0)** và **lớp xanh (label 1)**. Mô hình nhận $\mathbf{x}$ và trả về xác suất thuộc lớp xanh; **ranh giới quyết định (decision boundary)** nơi $z = 0$ (tức $a = 0.5$) là đường thẳng $w_1 x_1 + w_2 x_2 + b = 0$.

> [!NOTE]
> Liên hệ với các phần trên: $w_1, w_2, b$ là **tham số mô hình** (gộp thành $\theta$) cần học; tìm chúng là giải bài toán tối ưu hóa bằng các phương pháp bậc nhất (gradient descent) với hàm mất mát phù hợp — còn MLE/MAP là cách dẫn ra hàm mất mát đó.

## Phân loại nhiều lớp và hồi quy softmax (Softmax Regression)

### Bài toán phân loại nhiều lớp (multi-class classification)

Xét dữ liệu 2D $\mathbf{x} = (x_1, x_2)$ thuộc $K = 3$ lớp:

- **lớp đỏ — label 0**
- **lớp xanh lá — label 1**
- **lớp xanh dương — label 2**

Ta muốn mô hình dự đoán ==xác suất điểm dữ liệu thuộc về từng lớp==: nhãn đỏ (0), xanh lá (1), hay xanh dương (2).

**Biểu diễn nhãn — one-hot vector (Label → one-hot vector):** mỗi nhãn được mã hóa thành vector one-hot $K$ chiều:

$$0 \sim \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \qquad 1 \sim \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \qquad 2 \sim \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$$

==One-hot: vị trí của lớp đúng bằng 1, các vị trí còn lại bằng 0.== Nếu $\mathbf{y} = (y_1, y_2, y_3)^T$ là one-hot của nhãn thật thì $y_j \in \{0,1\}$ và $\sum_j y_j = 1$.

### Điểm số và xác suất cho từng lớp (theo slide)

Mỗi lớp $j$ có **bộ tham số riêng**: trọng số $w_{j,1}, w_{j,2}$ và bias $b_j$. Điểm số (score) cho từng lớp:

$$z_1 = w_{1,1}x_1 + w_{1,2}x_2 + b_1$$

$$z_2 = w_{2,1}x_1 + w_{2,2}x_2 + b_2$$

$$z_3 = w_{3,1}x_1 + w_{3,2}x_2 + b_3$$

Trong slide, xác suất sơ khởi cho từng lớp được tính độc lập bằng sigmoid:

$$a_1 = \sigma(z_1) = \frac{1}{1 + e^{-z_1}}, \qquad a_2 = \sigma(z_2) = \frac{1}{1 + e^{-z_2}}, \qquad a_3 = \sigma(z_3) = \frac{1}{1 + e^{-z_3}}$$

Viết gọn dạng vector:

$$\mathbf{z} = W\mathbf{x} + \mathbf{b}$$

với $W \in \mathbb{R}^{3 \times 2}$ (mỗi hàng là trọng số của một lớp) và $\mathbf{b} \in \mathbb{R}^3$.

> [!NOTE]
> **Không thể ràng buộc $a_1 + a_2 + a_3 = 1$** nếu chỉ áp dụng hàm sigmoid logistic lên từng $z_i$ một cách độc lập (như trên): mỗi lớp xét riêng nên tổng xác suất có thể khác $1$.
>
> **Giải pháp (Solution):** thay vì áp sigmoid cho từng $z_i$, dùng hàm **softmax đồng thời cho tất cả $z_i$**:
>
> $$(a_1, a_2, a_3) = \operatorname{softmax}(z_1, z_2, z_3)$$

### Hồi quy softmax (Softmax Regression)

Dùng **hàm softmax** đồng thời cho tất cả score để chuẩn hóa chúng thành phân bố xác suất trên $K$ lớp loại trừ nhau:

$$a_j = \operatorname{softmax}(\mathbf{z})_j = \frac{e^{z_j}}{\sum_{k=1}^{K} e^{z_k}}, \qquad j = 1, \dots, K$$

- $0 < a_j < 1$ và $\sum_{j=1}^{K} a_j = 1$: $\mathbf{a} = (a_1, \dots, a_K)^T$ là ==phân bố xác suất trên $K$ lớp==.
- Vì $e^{z_j} > 0$, score càng lớn thì xác suất càng lớn; score âm hay dương đều cho xác suất hợp lệ.
- Dự đoán nhãn: $\hat{y} = \arg\max_j a_j$ — lớp có xác suất lớn nhất.
- Với $K = 3$, softmax viết theo từng thành phần:

$$a_1 = \frac{e^{z_1}}{e^{z_1} + e^{z_2} + e^{z_3}}, \qquad a_2 = \frac{e^{z_2}}{e^{z_1} + e^{z_2} + e^{z_3}}, \qquad a_3 = \frac{e^{z_3}}{e^{z_1} + e^{z_2} + e^{z_3}}$$

(tương đương dạng vector $\mathbf{a} = \dfrac{1}{e^{z_1} + e^{z_2} + e^{z_3}}\left(e^{z_1}, e^{z_2}, e^{z_3}\right)^T$).

**Hàm mất mát — categorical cross-entropy (negative log-likelihood).** Với nhãn one-hot $\mathbf{y}$:

$$L = -\sum_{j=1}^{K} y_j \log a_j$$

Vì $\mathbf{y}$ là one-hot (chỉ $y_c = 1$ tại lớp đúng $c$), biểu thức rút gọn thành ==$L = -\log a_c$==: mô hình bị phạt càng nặng khi xác suất gán cho lớp đúng càng nhỏ. Hàm này dẫn ra từ MLE.

### So sánh sigmoid độc lập và softmax

| Tiêu chí        | Sigmoid từng lớp (cách trình bày trên slide)               | Softmax                                                      |
| --------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| Công thức       | $a_j = \sigma(z_j)$ tính riêng từng lớp, độc lập           | $a_j = \dfrac{e^{z_j}}{\sum_k e^{z_k}}$                      |
| Tổng xác suất   | Không đảm bảo bằng 1                                       | Luôn $\sum_j a_j = 1$                                        |
| Dùng cho        | Phân loại nhị phân / đa nhãn (multilabel)                  | Phân loại nhiều lớp loại trừ nhau (multiclass)               |

> [!NOTE]
> **Quan hệ với logistic regression:** softmax là bản tổng quát của logistic cho $K$ lớp; khi $K = 2$, softmax cho xác suất tương đương với việc dùng sigmoid trên hiệu score của hai lớp. Mẹo ổn định số học: trước khi tính $\exp$, trừ mọi $z_j$ cho $\max_k z_k$ — kết quả softmax không đổi mà tránh tràn số.

## Ghi chú nội dung thi

> [!WARNING]
> ==Nội dung thi gồm 4 dạng chính:==
>
> 1. **Gram-Schmidt** — tìm cơ sở trực chuẩn / trực giao.
> 2. **Trực giao** — kiểm tra, tìm vector trực giao, trực chuẩn hóa.
> 3. **Tìm hình chiếu** — hình chiếu vuông góc lên đường thẳng / không gian con.
> 4. **Tìm cực trị** — cực trị của hàm nhiều biến.

**Tóm tắt nhanh công thức:**

| Dạng bài | Công thức / quy trình chính |
| --- | --- |
| **Gram-Schmidt** (trực giao hóa) | $\mathbf{w}_1 = \mathbf{v}_1$; $\mathbf{w}_k = \mathbf{v}_k - \sum_{j<k} \dfrac{\langle \mathbf{v}_k, \mathbf{w}_j \rangle}{\langle \mathbf{w}_j, \mathbf{w}_j \rangle}\mathbf{w}_j$ → cơ sở **trực giao**. Chuẩn hóa $\mathbf{u}_i = \dfrac{\mathbf{w}_i}{\lVert \mathbf{w}_i \rVert}$ → cơ sở **trực chuẩn**. |
| **Trực giao / trực chuẩn** | $\mathbf{u} \perp \mathbf{v} \iff \langle \mathbf{u}, \mathbf{v} \rangle = 0$; **trực chuẩn** = trực giao + $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert = 1$. |
| **Hình chiếu vuông góc** | Lên đường thẳng sinh bởi $\mathbf{b}$: $\pi_U(\mathbf{x}) = \dfrac{\mathbf{b}^T \mathbf{x}}{\mathbf{b}^T \mathbf{b}}\mathbf{b}$, ma trận chiếu $\mathbf{P} = \dfrac{\mathbf{b}\mathbf{b}^T}{\mathbf{b}^T \mathbf{b}}$. Lên không gian con $U$ với cơ sở trực chuẩn $\{\mathbf{u}_i\}$: $\pi_U(\mathbf{x}) = \sum_i \langle \mathbf{x}, \mathbf{u}_i \rangle \mathbf{u}_i$. |
| **Tìm cực trị** | Giải $\nabla f = 0$ tìm điểm dừng → tính Hessian tại điểm dừng → Sylvester / trị riêng: xác định dương → cực tiểu; xác định âm → cực đại; không xác định → yên ngựa. |

**Ôn ở đâu:**

- **Gram-Schmidt, trực giao, hình chiếu:** [buổi 5](./05-11-12-buoi-5-hinh-chieu-tri-rieng-vector-rieng-ma-tran-xac-dinh-duong-giai-tich-vector).
- **Ma trận xác định dấu, tiêu chuẩn Sylvester, trị riêng:** [buổi 6](./06-18-12-buoi-6-giai-tich-vector-tiep-hoi-quy-tuyen-tinh-xstk).
- **Tìm cực trị:** các mục *Điều kiện tối ưu*, *Ví dụ: tìm điểm cực trị của hàm 3 biến*, *Dạng toàn phương* ở phía trên của buổi này.

**Checklist ôn thi:**

- [ ] Chạy Gram-Schmidt cho 3 vector và chuẩn hóa ra cơ sở trực chuẩn.
- [ ] Kiểm tra trực giao / trực chuẩn bằng tích vô hướng.
- [ ] Tính hình chiếu vuông góc lên đường thẳng / không gian con và ma trận chiếu.
- [ ] Giải bài tìm cực trị đủ bước: gradient = 0 → Hessian → kết luận (Sylvester hoặc trị riêng).
