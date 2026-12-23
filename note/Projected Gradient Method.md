::: definition:Projected Gradient Method
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, closed, and convex, and $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The projected gradient method generates the iterates $\mathbf{x}_{k + 1} = \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha_{k}\nabla f(\mathbf{x}_{k}))$.
:::

::: lemma
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathcal{X}$, and $\alpha > 0$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is $L$-smooth, and $\alpha \leq \frac{1}{L}$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k}))$. $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \frac{1}{2\alpha}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}$.
::: ^projected-gradient-decrease

*Proof.*
Set $\mathbf{d} := \mathbf{x}_{k + 1} - \mathbf{x}_{k}$. [[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] with comparison point $\mathbf{x}_{k}$ gives $\nabla f(\mathbf{x}_{k})^{T} \mathbf{d} \leq -\frac{1}{\alpha}\lVert \mathbf{d}\rVert_{2}^{2}$. Smoothness then yields
$$
f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T} \mathbf{d} + \frac{L}{2}\lVert \mathbf{d}\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) - (\frac{1}{\alpha} - \frac{L}{2})\lVert \mathbf{d}\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) - \frac{1}{2\alpha}\lVert \mathbf{d}\rVert_{2}^{2}.
$$

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, and $\bar{f} \in \mathbb{R}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is $L$-smooth, and $f(\mathbf{x}) \geq \bar{f}$ for any $\mathbf{x} \in \mathcal{X}$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k}))$. For any integer $T \geq 1$, $\underset{0 \leq k \leq T - 1}{\min}L\lVert \mathbf{x}_{k} - \mathbf{x}_{k + 1}\rVert_{2} \leq (\frac{2L(f(\mathbf{x}_{0}) - \bar{f})}{T})^{\frac{1}{2}}$.
:::

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k}))$. For any integer $k \geq 1$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq \frac{L}{2k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
:::

*Proof.*
Smoothness and convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) &\leq f(\mathbf{x}_{*}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}).
\end{aligned}
$$
[[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] with comparison point $\mathbf{x}_{*}$ gives $\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) \leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*})$. Adding the two inequalities and using this bound gives
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) &\leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= \frac{L}{2}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}).
\end{aligned}
$$
By [[#^projected-gradient-decrease|Lemma 2]], $f(\mathbf{x}_{k})$ is nonincreasing, so summing over $0, \ldots, k - 1$ gives
$$
k(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) \leq \sum_{j = 0}^{k - 1}(f(\mathbf{x}_{j + 1}) - f(\mathbf{x}_{*})) \leq \frac{L}{2}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}.
$$

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k}))$. For any integer $k \geq 0$, $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \leq (1 - \frac{m}{L})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
:::

*Proof.*
Smoothness and strong convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) &\leq f(\mathbf{x}_{*}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}.
\end{aligned}
$$
[[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] with comparison point $\mathbf{x}_{*}$ gives $\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) \leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*})$. Adding the two inequalities and using this bound, with $f(\mathbf{x}_{k + 1}) \geq f(\mathbf{x}_{*})$ since $\mathbf{x}_{k + 1} \in \mathcal{X}$, gives
$$
\begin{aligned}
0 \leq f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) &\leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \\
&= \frac{L - m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2},
\end{aligned}
$$
so $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} \leq (1 - \frac{m}{L})\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}$.

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k}))$. For any integer $k \geq 0$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq (1 - \frac{m}{L})^{k}(f(\mathbf{x}_{0}) - f(\mathbf{x}_{*}))$.
:::

*Proof.*
Set $\mathbf{g} := \nabla f(\mathbf{x}_{k})$ and $\mathbf{s} := \mathbf{x}_{k} - \mathbf{x}_{k + 1}$. Smoothness and strong convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k}) - f(\mathbf{x}_{k + 1}) &\geq \mathbf{g}^{T} \mathbf{s} - \frac{L}{2}\lVert \mathbf{s}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) &\leq \mathbf{g}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}.
\end{aligned}
$$
[[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] with comparison points $\mathbf{x}_{*}$ and $\mathbf{x}_{k}$ gives
$$
\begin{aligned}
\mathbf{g}^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) &\leq L \mathbf{s}^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}),\\
\mathbf{g}^{T} \mathbf{s} &\geq L\lVert \mathbf{s}\rVert_{2}^{2}.
\end{aligned}
$$
Using the first bound in the second inequality, with $\mathbf{x}_{k} - \mathbf{x}_{*} = \mathbf{s} + (\mathbf{x}_{k + 1} - \mathbf{x}_{*})$, and completing the square give
$$
\begin{aligned}
f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) &\leq \mathbf{g}^{T} \mathbf{s} - L\lVert \mathbf{s}\rVert_{2}^{2} + L \mathbf{s}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \\
&\leq \mathbf{g}^{T} \mathbf{s} + (\frac{L^{2}}{2m} - L)\lVert \mathbf{s}\rVert_{2}^{2}.
\end{aligned}
$$
Since $(1 - \frac{m}{L})(\mathbf{g}^{T} \mathbf{s} - L\lVert \mathbf{s}\rVert_{2}^{2}) \geq 0$, the first inequality gives
$$
\frac{m}{L}(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) \leq \frac{m}{L} \mathbf{g}^{T} \mathbf{s} + (\frac{L}{2} - m)\lVert \mathbf{s}\rVert_{2}^{2} \leq \mathbf{g}^{T} \mathbf{s} - \frac{L}{2}\lVert \mathbf{s}\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) - f(\mathbf{x}_{k + 1}),
$$
so $f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq (1 - \frac{m}{L})(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}))$.

::: definition:Projected Backtracking Line Search
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathcal{X}$, $\bar{\alpha} > 0$, $\rho \in (0, 1)$, and $c \in (0, 1)$. Assume $\mathcal{X}$ is nonempty, closed, and convex, and $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $z(\alpha) := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k}))$. Projected backtracking line search chooses $\alpha_{k}$ as the first value in $\bar{\alpha}, \rho\bar{\alpha}, \rho^{2}\bar{\alpha}, \ldots$ satisfying $f(z(\alpha_{k})) \leq f(\mathbf{x}_{k}) + c\nabla f(\mathbf{x}_{k})^{T}(z(\alpha_{k}) - \mathbf{x}_{k})$.
:::

::: remark
Projected backtracking line search terminates. Since [[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] gives $\nabla f(\mathbf{x}_{k})^{T}(z(\alpha) - \mathbf{x}_{k}) \leq -\frac{1}{\alpha}\lVert z(\alpha) - \mathbf{x}_{k}\rVert_{2}^{2}$, the $L$-smoothness of $f$ makes the test hold whenever $\alpha \leq \frac{2(1 - c)}{L}$, so $\alpha_{k} \geq \min\{\bar{\alpha}, \frac{2\rho(1 - c)}{L}\}$.
:::

::: definition:Accelerated Projected Gradient Method
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, $\alpha_{k} > 0$, and $\beta_{k} \geq 0$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, closed, and convex, and $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $\mathbf{x}_{-1} := \mathbf{x}_{0}$. The accelerated projected gradient method generates the iterates $\mathbf{y}_{k} = \mathbf{x}_{k} + \beta_{k}(\mathbf{x}_{k} - \mathbf{x}_{k - 1})$ and $\mathbf{x}_{k + 1} = \operatorname{proj}_{\mathcal{X}}(\mathbf{y}_{k} - \alpha_{k}\nabla f(\mathbf{y}_{k}))$.
:::

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\lambda_{0} := 0$, $\lambda_{k + 1} := \frac{1 + (1 + 4\lambda_{k}^{2})^{\frac{1}{2}}}{2}$ for $k \geq 0$, and $\{\mathbf{x}_{k}\}$ as the accelerated projected gradient iterates with $\alpha_{k} := \frac{1}{L}$, $\beta_{0} := 0$, and $\beta_{k} := \frac{\lambda_{k} - 1}{\lambda_{k + 1}}$ for $k \geq 1$. For any integer $K \geq 1$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \frac{2L\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{(K + 1)^{2}}$.
:::
