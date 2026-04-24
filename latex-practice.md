# LaTeX 快速肌肉記憶練習

重點：**不要先想數學，先照著打。**  
每一題都先自己打一遍，再對照後面的 LaTeX。  
建議順序：**行內公式 1 次 + 獨立公式 1 次 + 不看答案重打 1 次**。

---

## 0. 熱身：最常用骨架

先反覆打這幾個：

| 看到這個 | 就打這個 |
|---|---|
| 行內公式 | `$...$` |
| 獨立公式 | `$$...$$` |
| 分數 | `\frac{a}{b}` |
| 上標 | `x^2` |
| 下標 | `a_n` |
| 根號 | `\sqrt{x}` |
| 希臘字母 | `\theta`, `\alpha`, `\lambda` |
| 左右括號自動變大 | `\left( ... \right)` |
| 向量箭頭 | `\vec{v}` |
| 矩陣環境 | `\begin{bmatrix} ... \end{bmatrix}` |

### 熱身照打

1. `$x^2 + y^2 = z^2$`
2. `$\frac{1}{2}x + \frac{3}{4}y$`
3. `$\sqrt{x^2 + 1}$`
4. `$\left( \frac{a+b}{c} \right)^2$`
5. `$\sum_{n=1}^{10} n^2$`
6. `$\int_0^1 x^2 \, dx$`

---

## 1. 三角函數練習

### A. 基本輸入

1. $\sin x + \cos x$
   - `\sin x + \cos x`
2. $\tan \theta = \frac{\sin \theta}{\cos \theta}$
   - `\tan \theta = \frac{\sin \theta}{\cos \theta}`
3. $\sin^2 x + \cos^2 x = 1$
   - `\sin^2 x + \cos^2 x = 1`
4. $\sec x = \frac{1}{\cos x}$
   - `\sec x = \frac{1}{\cos x}`
5. $\csc x = \frac{1}{\sin x}$
   - `\csc x = \frac{1}{\sin x}`

### B. 常見恆等式

1. $\sin(\alpha \pm \beta) = \sin \alpha \cos \beta \pm \cos \alpha \sin \beta$
   - `\sin(\alpha \pm \beta) = \sin \alpha \cos \beta \pm \cos \alpha \sin \beta`
2. $\cos(\alpha + \beta) = \cos \alpha \cos \beta - \sin \alpha \sin \beta$
   - `\cos(\alpha + \beta) = \cos \alpha \cos \beta - \sin \alpha \sin \beta`
3. $\cos(2x) = \cos^2 x - \sin^2 x$
   - `\cos(2x) = \cos^2 x - \sin^2 x`
4. $\sin(2x) = 2 \sin x \cos x$
   - `\sin(2x) = 2 \sin x \cos x`
5. $1 + \tan^2 x = \sec^2 x$
   - `1 + \tan^2 x = \sec^2 x`

### C. 三角方程與表示

1. $\theta \in \left[0, 2\pi\right]$
   - `\theta \in \left[0, 2\pi\right]`
2. $\sin x = \frac{\sqrt{3}}{2}$
   - `\sin x = \frac{\sqrt{3}}{2}`
3. $y = A \sin(Bx + C) + D$
   - `y = A \sin(Bx + C) + D`
4. $r(\theta) = a \cos \theta + b \sin \theta$
   - `r(\theta) = a \cos \theta + b \sin \theta`

### D. 獨立公式照打

```latex
$$
\sin^2 x + \cos^2 x = 1
$$
```

```latex
$$
\tan \theta = \frac{\sin \theta}{\cos \theta}
$$
```

```latex
$$
\sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta
$$
```

---

## 2. 微積分練習

### A. 極限

1. $\lim_{x \to 0} \frac{\sin x}{x} = 1$
   - `\lim_{x \to 0} \frac{\sin x}{x} = 1`
2. $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e$
   - `\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e`
3. $\lim_{x \to a} f(x) = L$
   - `\lim_{x \to a} f(x) = L`

### B. 微分

1. $\frac{d}{dx}(x^n) = nx^{n-1}$
   - `\frac{d}{dx}(x^n) = nx^{n-1}`
2. $\frac{d}{dx}(\sin x) = \cos x$
   - `\frac{d}{dx}(\sin x) = \cos x`
3. $\frac{d}{dx}(\cos x) = -\sin x$
   - `\frac{d}{dx}(\cos x) = -\sin x`
4. $\frac{d}{dx}\left(e^x\right) = e^x$
   - `\frac{d}{dx}\left(e^x\right) = e^x`
5. $\frac{d}{dx}\ln x = \frac{1}{x}$
   - `\frac{d}{dx}\ln x = \frac{1}{x}`
6. $\frac{d}{dx}f(g(x)) = f'(g(x))g'(x)$
   - `\frac{d}{dx}f(g(x)) = f'(g(x))g'(x)`

### C. 積分

1. $\int x^n \, dx = \frac{x^{n+1}}{n+1} + C$
   - `\int x^n \, dx = \frac{x^{n+1}}{n+1} + C`
2. $\int_0^1 x^2 \, dx = \frac{1}{3}$
   - `\int_0^1 x^2 \, dx = \frac{1}{3}`
3. $\int \sin x \, dx = -\cos x + C$
   - `\int \sin x \, dx = -\cos x + C`
4. $\int \frac{1}{x} \, dx = \ln|x| + C$
   - `\int \frac{1}{x} \, dx = \ln|x| + C`
5. $\int_a^b f'(x)\,dx = f(b) - f(a)$
   - `\int_a^b f'(x)\,dx = f(b) - f(a)`

### D. 級數與展開

1. $\sum_{n=1}^{\infty} \frac{1}{n^2}$
   - `\sum_{n=1}^{\infty} \frac{1}{n^2}`
2. $\sum_{k=0}^{n} ar^k = a\frac{1-r^{n+1}}{1-r}$
   - `\sum_{k=0}^{n} ar^k = a\frac{1-r^{n+1}}{1-r}`
3. $e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!}$
   - `e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!}`

### E. 獨立公式照打

```latex
$$
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$
```

```latex
$$
\frac{d}{dx}\left( \int_a^x f(t)\,dt \right) = f(x)
$$
```

```latex
$$
\int_0^1 x^2 \, dx = \left[\frac{x^3}{3}\right]_0^1 = \frac{1}{3}
$$
```

---

## 3. 線性代數練習

### A. 向量

1. $\vec{v} = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}$
   - `\vec{v} = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}`
2. $\mathbf{u} \cdot \mathbf{v} = u_1v_1 + u_2v_2 + u_3v_3$
   - `\mathbf{u} \cdot \mathbf{v} = u_1v_1 + u_2v_2 + u_3v_3`
3. $\|\mathbf{v}\| = \sqrt{v_1^2 + v_2^2 + v_3^2}$
   - `\|\mathbf{v}\| = \sqrt{v_1^2 + v_2^2 + v_3^2}`
4. $\mathbf{u} \times \mathbf{v}$
   - `\mathbf{u} \times \mathbf{v}`

### B. 矩陣

1. $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$
   - `A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}`
2. $I_n = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$
   - `I_n = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}`
3. $A^T$
   - `A^T`
4. $A^{-1}$
   - `A^{-1}`
5. $AB = BA$
   - `AB = BA`

### C. 行列式與方程組

1. $\det(A) = ad - bc$
   - `\det(A) = ad - bc`
2. $\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc$
   - `\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc`
3. $Ax = b$
   - `Ax = b`
4. $A\mathbf{x} = \mathbf{b}$
   - `A\mathbf{x} = \mathbf{b}`
5. $\lambda_1, \lambda_2, \dots, \lambda_n$
   - `\lambda_1, \lambda_2, \dots, \lambda_n`

### D. 特徵值與特徵向量

1. $A\mathbf{v} = \lambda \mathbf{v}$
   - `A\mathbf{v} = \lambda \mathbf{v}`
2. $\det(A - \lambda I) = 0$
   - `\det(A - \lambda I) = 0`
3. $P^{-1}AP = D$
   - `P^{-1}AP = D`
4. $\operatorname{rank}(A) = r$
   - `\operatorname{rank}(A) = r`

### E. 獨立公式照打

```latex
$$
A = \begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
$$
```

```latex
$$
\det(A-\lambda I)=0
$$
```

```latex
$$
A\mathbf{v} = \lambda \mathbf{v}
$$
```

---

## 4. 綜合抄寫題

這區只管照抄，不要停。

1. `\sin^2 \theta + \cos^2 \theta = 1`
2. `\lim_{x \to 0} \frac{1-\cos x}{x^2} = \frac{1}{2}`
3. `\frac{d}{dx}\left( \sin x \cdot e^x \right) = \cos x \cdot e^x + \sin x \cdot e^x`
4. `\int_0^{\pi} \sin x \, dx = 2`
5. `A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix}`
6. `\det \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix} = 6`
7. `A\mathbf{x} = \mathbf{b}, \quad \mathbf{x} = A^{-1}\mathbf{b}`
8. `\sum_{n=1}^{\infty} \frac{\sin n}{n^2}`
9. `\theta = \arctan\left(\frac{y}{x}\right)`
10. `\mathbf{u} \cdot \mathbf{v} = \|\mathbf{u}\| \|\mathbf{v}\| \cos \theta`

---

## 5. 每日 10 分鐘練法

1. 先打「熱身」6 題。
2. 三角函數、微積分、線性代數各選 3 題照打。
3. 最後打「綜合抄寫題」第 1 到第 5 題。
4. 第二輪開始，**先看中文/數學式，蓋住 LaTeX 自己打**。

如果你卡住，先記這幾個高頻片段：

```latex
\frac{}{}
\sqrt{}
\left( \right)
\sin
\cos
\tan
\lim_{x \to }
\frac{d}{dx}
\int_a^b
\sum_{n=1}^{\infty}
\begin{bmatrix}
  &   \\
\end{bmatrix}
```
