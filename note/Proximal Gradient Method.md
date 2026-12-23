::: definition:Proximal Gradient Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{0} \in \operatorname{dom} g$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $g$ is proper, closed, and convex. The proximal gradient method generates the iterates
$$
\mathbf{x}_{k + 1} = \underset{\mathbf{z} \in \mathbb{R}^{n}}{\operatorname{argmin}}\{\nabla f(\mathbf{x}_{k})^{T}(\mathbf{z} - \mathbf{x}_{k}) + \frac{1}{2\alpha_{k}}\lVert \mathbf{z} - \mathbf{x}_{k}\rVert_{2}^{2} + g(\mathbf{z})\},
$$
equivalently $\mathbf{x}_{k + 1} = \operatorname{prox}_{\alpha_{k}g}(\mathbf{x}_{k} - \alpha_{k}\nabla f(\mathbf{x}_{k}))$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{0} \in \operatorname{dom} g$, and $\alpha > 0$. Assume $f$ is $L$-smooth, $g$ is proper, closed, and convex, and $\alpha \leq \frac{1}{L}$. Set $h := f + g$, $\mathbf{x}_{k + 1} := \operatorname{prox}_{\alpha g}(\mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k}))$, and $\mathbf{p}_{k + 1} \in \partial g(\mathbf{x}_{k + 1})$ s.t. $\mathbf{x}_{k + 1} - \mathbf{x}_{k} = -\alpha(\nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1})$. $h(\mathbf{x}_{k + 1}) \leq h(\mathbf{x}_{k}) - \frac{\alpha}{2}\lVert \nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1}\rVert_{2}^{2}$. 
::: ^proximal-gradient-decrease

*Proof.*
Optimality of $\mathbf{x}_{k + 1}$ gives such $\mathbf{p}_{k + 1}$. [[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] with comparison point $\mathbf{x}_{k}$ gives $g(\mathbf{x}_{k}) \geq g(\mathbf{x}_{k + 1}) + \mathbf{p}_{k + 1}^{T}(\mathbf{x}_{k} - \mathbf{x}_{k + 1})$. Smoothness and this bound give
$$
\begin{aligned}
h(\mathbf{x}_{k + 1}) &\leq h(\mathbf{x}_{k}) + (\nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= h(\mathbf{x}_{k}) - \alpha(1 - \frac{L\alpha}{2})\lVert \nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1}\rVert_{2}^{2} \\
&\leq h(\mathbf{x}_{k}) - \frac{\alpha}{2}\lVert \nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1}\rVert_{2}^{2}.
\end{aligned}
$$

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{*} \in \mathbb{R}^{n}$, $\mathbf{x}_{0} \in \operatorname{dom} g$, and $\alpha > 0$. Assume $f$ is convex and $L$-smooth, $g$ is proper, closed, and convex, $\mathbf{x}_{*}$ is a global minimizer of $f + g$, and $\alpha \leq \frac{1}{L}$. Set $h := f + g$ and $\mathbf{x}_{k + 1} := \operatorname{prox}_{\alpha g}(\mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k}))$. For any integer $k \geq 1$, $h(\mathbf{x}_{k}) - h(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{2\alpha k}$.
::: ^proximal-gradient-convex-rate

*Proof.*
By optimality of $\mathbf{x}_{k + 1}$, set $\mathbf{p}_{k + 1} \in \partial g(\mathbf{x}_{k + 1})$ s.t. $\mathbf{x}_{k + 1} - \mathbf{x}_{k} = -\alpha(\nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1})$. Smoothness and convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}, \\
f(\mathbf{x}_{*}) &\geq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}).
\end{aligned}
$$
Combining them gives
$$
f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}.
$$
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives $g(\mathbf{x}_{*}) \geq g(\mathbf{x}_{k + 1}) + \mathbf{p}_{k + 1}^{T}(\mathbf{x}_{*} - \mathbf{x}_{k + 1})$. Combining it with the bound on $f$ and using $\alpha \leq \frac{1}{L}$ give
$$
\begin{aligned}
h(\mathbf{x}_{k + 1}) - h(\mathbf{x}_{*}) &\leq (\nabla f(\mathbf{x}_{k}) + \mathbf{p}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&\leq \frac{1}{\alpha}(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{1}{2\alpha}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= \frac{1}{2\alpha}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}).
\end{aligned}
$$
By [[#^proximal-gradient-decrease|Proposition 2]], $h(\mathbf{x}_{k})$ is nonincreasing, so summing over $0, \ldots, k - 1$ gives
$$
k(h(\mathbf{x}_{k}) - h(\mathbf{x}_{*})) \leq \sum_{j = 0}^{k - 1}(h(\mathbf{x}_{j + 1}) - h(\mathbf{x}_{*})) \leq \frac{1}{2\alpha}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}.
$$

::: remark
With $\alpha = \frac{1}{L}$, [[#^proximal-gradient-convex-rate|Proposition 3]] gives $h(\mathbf{x}_{k}) - h(\mathbf{x}_{*}) \leq \frac{L}{2k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha > 0$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, $g$ is proper, closed, and convex, $\mathbf{x}_{*}$ is a global minimizer of $f + g$, and $\alpha \leq \frac{2}{m + L}$. Set $\mathbf{x}_{k + 1} := \operatorname{prox}_{\alpha g}(\mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k}))$. For any integer $k \geq 0$, $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \leq (1 - \frac{2\alpha mL}{m + L})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
::: ^proximal-gradient-strongly-convex-rate

*Proof.*
Set $\bar{\mathbf{x}}_{k} := \mathbf{x}_{k} - \mathbf{x}_{*}$ and $\overline{\nabla f(\mathbf{x}_{k})} := \nabla f(\mathbf{x}_{k}) - \nabla f(\mathbf{x}_{*})$. Smoothness and strong convexity give
$$
\overline{\nabla f(\mathbf{x}_{k})}^{T} \bar{\mathbf{x}}_{k} \geq \frac{mL}{m + L}\lVert \bar{\mathbf{x}}_{k}\rVert_{2}^{2} + \frac{1}{m + L}\lVert \overline{\nabla f(\mathbf{x}_{k})}\rVert_{2}^{2}.
$$
Optimality of $\mathbf{x}_{*}$ gives $\mathbf{x}_{*} = \operatorname{prox}_{\alpha g}(\mathbf{x}_{*} - \alpha\nabla f(\mathbf{x}_{*}))$, so [[Proximal Map#^nonexpansiveness-of-the-proximal-map|Theorem 3 (Nonexpansiveness of the Proximal Map)]] gives
$$
\begin{aligned}
\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} &\leq \lVert \bar{\mathbf{x}}_{k} - \alpha \overline{\nabla f(\mathbf{x}_{k})}\rVert_{2}^{2} \\
&= \lVert \bar{\mathbf{x}}_{k}\rVert_{2}^{2} - 2\alpha \overline{\nabla f(\mathbf{x}_{k})}^{T} \bar{\mathbf{x}}_{k} + \alpha^{2}\lVert \overline{\nabla f(\mathbf{x}_{k})}\rVert_{2}^{2} \\
&\leq (1 - \frac{2\alpha mL}{m + L})\lVert \bar{\mathbf{x}}_{k}\rVert_{2}^{2} + \alpha(\alpha - \frac{2}{m + L})\lVert \overline{\nabla f(\mathbf{x}_{k})}\rVert_{2}^{2} \\
&\leq (1 - \frac{2\alpha mL}{m + L})\lVert \bar{\mathbf{x}}_{k}\rVert_{2}^{2}.
\end{aligned}
$$

::: remark
With $\alpha = \frac{2}{m + L}$, the $\lVert \overline{\nabla f(\mathbf{x}_{k})}\rVert_{2}^{2}$ term vanishes and [[#^proximal-gradient-strongly-convex-rate|Proposition 5]] gives $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} \leq (\frac{L - m}{L + m})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}$.
:::
 
::: definition:Proximal Point Method
Let $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $g$ is proper, closed, and convex. The proximal point method generates the iterates $\mathbf{x}_{k + 1} = \operatorname{prox}_{\alpha_{k}g}(\mathbf{x}_{k})$.
:::

::: remark
The proximal point method is the proximal gradient method with $f = 0$, so every $\alpha_{k} > 0$ is allowed.
:::

::: proposition
Let $g : \mathbb{R}^{n} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $g$ is proper, closed, and convex, and $\mathbf{x}_{*}$ is a global minimizer of $g$. Set $\mathbf{x}_{k + 1} := \operatorname{prox}_{\alpha_{k}g}(\mathbf{x}_{k})$ and $A_{k} := \sum_{j = 0}^{k - 1}\alpha_{j}$. For any integer $k \geq 1$, $g(\mathbf{x}_{k}) - g(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{2A_{k}}$.
::: ^proximal-point-convergence

*Proof.*
Set $\mathbf{p}_{k + 1} \in \partial g(\mathbf{x}_{k + 1})$ s.t. $\mathbf{x}_{k + 1} - \mathbf{x}_{k} = -\alpha_{k} \mathbf{p}_{k + 1}$. [[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives $g(\mathbf{x}_{*}) \geq g(\mathbf{x}_{k + 1}) + \mathbf{p}_{k + 1}^{T}(\mathbf{x}_{*} - \mathbf{x}_{k + 1})$. Substituting $\mathbf{p}_{k + 1} = \frac{1}{\alpha_{k}}(\mathbf{x}_{k} - \mathbf{x}_{k + 1})$ gives
$$
\begin{aligned}
g(\mathbf{x}_{k + 1}) - g(\mathbf{x}_{*}) &\leq \mathbf{p}_{k + 1}^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) \\
&= \frac{1}{\alpha_{k}}(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) \\
&\leq \frac{1}{\alpha_{k}}(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{1}{2\alpha_{k}}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= \frac{1}{2\alpha_{k}}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}).
\end{aligned}
$$
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] with comparison point $\mathbf{x}_{k}$ gives
$$
g(\mathbf{x}_{k}) \geq g(\mathbf{x}_{k + 1}) + \mathbf{p}_{k + 1}^{T}(\mathbf{x}_{k} - \mathbf{x}_{k + 1}) = g(\mathbf{x}_{k + 1}) + \frac{1}{\alpha_{k}}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2},
$$
so $g(\mathbf{x}_{k})$ is nonincreasing. Multiplying the bound above by $\alpha_{k}$ and summing over $0, \ldots, k - 1$ give
$$
A_{k}(g(\mathbf{x}_{k}) - g(\mathbf{x}_{*})) \leq \sum_{j = 0}^{k - 1}\alpha_{j}(g(\mathbf{x}_{j + 1}) - g(\mathbf{x}_{*})) \leq \frac{1}{2}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}.
$$

::: remark
With $\alpha_{k} = \alpha$, [[#^proximal-point-convergence|Proposition 9]] gives $g(\mathbf{x}_{k}) - g(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{2\alpha k}$.
:::
