::: definition:Gradient Descent Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The gradient descent method generates the iterates $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \alpha_{k}\nabla f(\mathbf{x}_{k})$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha > 0$. Assume $f$ is $L$-smooth and $\alpha \leq \frac{1}{L}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \alpha\nabla f(\mathbf{x}_{k})$.
$$
f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \alpha(1 - \frac{L\alpha}{2})\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) - \frac{\alpha}{2}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}.
$$
The sequence has the sufficient decrease property with constant $\beta = \alpha$.
::: ^lemma-0fb324

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ is its global minimizer. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k})$. For any integer $k \geq 1$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq \frac{L}{2k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
::: ^gradient-descent-convex-rate

*Proof.*
Smoothness and convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) &\leq f(\mathbf{x}_{*}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}).
\end{aligned}
$$
Adding them, with $\nabla f(\mathbf{x}_{k}) = L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})$, gives
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) &\leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= \frac{L}{2}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}).
\end{aligned}
$$
By [[#^lemma-0fb324|Proposition 2]], $f(\mathbf{x}_{k})$ is nonincreasing, so summing over $0, \ldots, k - 1$ gives
$$
k(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) \leq \sum_{j = 0}^{k - 1}(f(\mathbf{x}_{j + 1}) - f(\mathbf{x}_{*})) \leq \frac{L}{2}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}.
$$

::: remark
With $\beta = \frac{1}{L}$ and the same radius, [[#^gradient-descent-convex-rate|Proposition 3]] has $\frac{1}{4}$ of the constant in [[Sufficient Descent#^sufficient-decrease-convex-rate|Proposition 5]], which uses the Cauchy-Schwarz inequality.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is its global minimizer. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k})$. For any integer $k \geq 0$, $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \leq (1 - \frac{m}{L})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$.
:::

*Proof.*
Smoothness and strong convexity give
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) &\leq f(\mathbf{x}_{*}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}.
\end{aligned}
$$
Adding them, with $\nabla f(\mathbf{x}_{k}) = L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})$, gives
$$
\begin{aligned}
0 \leq f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) &\leq L(\mathbf{x}_{k} - \mathbf{x}_{k + 1})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{*}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} - \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \\
&= \frac{L - m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2},
\end{aligned}
$$
so $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} \leq (1 - \frac{m}{L})\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}$.

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is its global minimizer. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k})$. For any integer $k \geq 0$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq (1 - \frac{m}{L})^{k}(f(\mathbf{x}_{0}) - f(\mathbf{x}_{*}))$.
:::

*Proof.*
Smoothness gives
$$
f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) + \frac{L}{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2} = f(\mathbf{x}_{k}) - \frac{1}{2L}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}.
$$
Strong convexity and completing the square give
$$
\begin{aligned}
f(\mathbf{x}_{*}) &\geq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}) + \frac{m}{2}\lVert \mathbf{x}_{*} - \mathbf{x}_{k}\rVert_{2}^{2} \\
&= f(\mathbf{x}_{k}) + \frac{m}{2}\lVert \mathbf{x}_{*} - \mathbf{x}_{k} + \frac{1}{m}\nabla f(\mathbf{x}_{k})\rVert_{2}^{2} - \frac{1}{2m}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \\
&\geq f(\mathbf{x}_{k}) - \frac{1}{2m}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}.
\end{aligned}
$$
Substituting $\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \geq 2m(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}))$ into the first inequality gives $f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq (1 - \frac{m}{L})(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}))$.

::: definition:Approximate Second-Order Necessary Point
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x} \in \mathbb{R}^{n}$, and $\varepsilon_{g}, \varepsilon_{H} > 0$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. $\mathbf{x}$ is an approximate second-order necessary point if $\lVert \nabla f(\mathbf{x})\rVert_{2} \leq \varepsilon_{g}$ and $\lambda_{\min}(\nabla^{2} f(\mathbf{x})) \geq -\varepsilon_{H}$.
:::

::: definition:Gradient and Negative-Curvature Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\varepsilon_{g}, \varepsilon_{H} > 0$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$ is $L$-smooth and its Hessian is Lipschitz continuous with constant $M$. The gradient and negative-curvature method takes $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \frac{1}{L}\nabla f(\mathbf{x}_{k})$ if $\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} > \varepsilon_{g}$. Otherwise, compute $\lambda_{k} = \lambda_{\min}(\nabla^{2} f(\mathbf{x}_{k}))$. If $\lambda_{k} < -\varepsilon_{H}$, choose $\mathbf{p}_{k}$ s.t. $\lVert \mathbf{p}_{k}\rVert_{2} = 1$, $\nabla^{2} f(\mathbf{x}_{k}) \mathbf{p}_{k} = \lambda_{k} \mathbf{p}_{k}$, and $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} \leq 0$, and take $\mathbf{x}_{k + 1} = \mathbf{x}_{k} + \frac{2\lvert \lambda_{k}\rvert}{M} \mathbf{p}_{k}$. Otherwise, it stops at $\mathbf{x}_{k}$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\bar{f} \in \mathbb{R}$, and $\varepsilon_{g}, \varepsilon_{H} > 0$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$ is $L$-smooth, its Hessian is Lipschitz continuous with constant $M$, and $f(\mathbf{x}) \geq \bar{f}$ for any $\mathbf{x} \in \mathbb{R}^{n}$. Set $\{\mathbf{x}_{k}\}$ as the gradient and negative-curvature method iterates with tolerances $\varepsilon_{g}, \varepsilon_{H}$. There exists an integer $k \leq \frac{f(\mathbf{x}_{0}) - \bar{f}}{\min\{\frac{\varepsilon_{g}^{2}}{2L}, \frac{2\varepsilon_{H}^{3}}{3M^{2}}\}}$ s.t. $\mathbf{x}_{k}$ is an approximate second-order necessary point.
::: ^negative-curvature-decrease

*Proof.*
If iteration $k$ takes a gradient step, [[#^lemma-0fb324|Proposition 2]] with $\alpha = \frac{1}{L}$ gives
$$
f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \frac{1}{2L}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) - \frac{\varepsilon_{g}^{2}}{2L}.
$$
If it takes a negative-curvature step, set $\alpha_{k} := \frac{2\lvert \lambda_{k}\rvert}{M}$. [[Lipschitz Continuity#^lipschitz-hessian-cubic-bound|Proposition 12]] with $\lVert \mathbf{p}_{k}\rVert_{2} = 1$, $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} \leq 0$, and $\nabla^{2} f(\mathbf{x}_{k}) \mathbf{p}_{k} = \lambda_{k} \mathbf{p}_{k}$ gives
$$
\begin{aligned}
f(\mathbf{x}_{k + 1}) &\leq f(\mathbf{x}_{k}) + \alpha_{k}\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} + \frac{\alpha_{k}^{2}}{2}\lambda_{k} + \frac{M}{6}\alpha_{k}^{3} \\
&\leq f(\mathbf{x}_{k}) - \frac{\alpha_{k}^{2}}{2}\lvert \lambda_{k}\rvert + \frac{M}{6}\alpha_{k}^{3} = f(\mathbf{x}_{k}) - \frac{2\lvert \lambda_{k}\rvert^{3}}{3M^{2}} \leq f(\mathbf{x}_{k}) - \frac{2\varepsilon_{H}^{3}}{3M^{2}}.
\end{aligned}
$$
Each step before stopping decreases $f$ by at least $\min\{\frac{\varepsilon_{g}^{2}}{2L}, \frac{2\varepsilon_{H}^{3}}{3M^{2}}\}$. Since $f(\mathbf{x}) \geq \bar{f}$, the method stops within the stated number of steps, and it stops only at an approximate second-order necessary point.

::: definition:Accelerated Gradient Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\alpha_{k} > 0$, and $\beta_{k} \geq 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $\mathbf{x}_{-1} := \mathbf{x}_{0}$. The accelerated gradient method generates the iterates $\mathbf{y}_{k} = \mathbf{x}_{k} + \beta_{k}(\mathbf{x}_{k} - \mathbf{x}_{k - 1})$ and $\mathbf{x}_{k + 1} = \mathbf{y}_{k} - \alpha_{k}\nabla f(\mathbf{y}_{k})$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is its global minimizer. Set $\kappa := \frac{L}{m}$ and $\{\mathbf{x}_{k}\}$ as the accelerated gradient method iterates with $\alpha_{k} := \frac{1}{L}$ and $\beta_{k} := \frac{\kappa^{\frac{1}{2}} - 1}{\kappa^{\frac{1}{2}} + 1}$. For any integer $K \geq 1$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \frac{L + m}{2}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}(1 - \kappa^{-\frac{1}{2}})^{K}$. In particular, for any $\varepsilon > 0$ and integer $K \geq \kappa^{\frac{1}{2}}\log\frac{(L + m)\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{2\varepsilon}$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \varepsilon$.
:::

::: remark
At $\mathbf{y}_{k}$, for $\mathbf{t} \in \mathbb{R}^{n}$,
$$
\begin{aligned}
U_{k}(\mathbf{t}) &= f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{t} - \mathbf{y}_{k}) + \frac{L}{2}\lVert \mathbf{t} - \mathbf{y}_{k}\rVert_{2}^{2} \\
&= \frac{L}{2}\lVert \mathbf{t} - (\mathbf{y}_{k} - \frac{1}{L}\nabla f(\mathbf{y}_{k}))\rVert_{2}^{2} + f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L}.
\end{aligned}
$$
$U_{k}(\mathbf{t})$ reaches its minimum at $\mathbf{u}_{k} = \mathbf{y}_{k} - \frac{1}{L}\nabla f(\mathbf{y}_{k})$.
$$
\begin{aligned}
L_{k}(\mathbf{t}) &= f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{t} - \mathbf{y}_{k}) + \frac{m}{2}\lVert \mathbf{t} - \mathbf{y}_{k}\rVert_{2}^{2} \\
&= \frac{m}{2}\lVert \mathbf{t} - (\mathbf{y}_{k} - \frac{1}{m}\nabla f(\mathbf{y}_{k}))\rVert_{2}^{2} + f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2m}.
\end{aligned}
$$
$L_{k}(\mathbf{t})$ reaches its minimum at $\mathbf{l}_{k} = \mathbf{y}_{k} - \frac{1}{m}\nabla f(\mathbf{y}_{k})$.
$f(\mathbf{x}_{*})$ is between $L_{k}(\mathbf{l}_{k})$ and $f(\mathbf{u}_{k})$. To obtain $f(\mathbf{x}_{*})$, we can accumulate $L_{k}$ using $V_{k} = (1 - q)V_{k - 1} + qL_{k}$.
Suppose $V_{k - 1}(\mathbf{t}) = \frac{m}{2}\lVert \mathbf{t} - \mathbf{v}_{k - 1}\rVert_{2}^{2} + c_{k - 1}$.
$$
\begin{aligned}
V_{k}(\mathbf{t}) &= (1 - q)[\frac{m}{2}\lVert \mathbf{t} - \mathbf{v}_{k - 1}\rVert_{2}^{2} + c_{k - 1}] + q[\frac{m}{2}\lVert \mathbf{t} - \mathbf{l}_{k}\rVert_{2}^{2} + f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2m}] \\
&= \frac{m}{2}\lVert \mathbf{t} - ((1 - q) \mathbf{v}_{k - 1} + q \mathbf{l}_{k})\rVert_{2}^{2} \\
&+ (1 - q)c_{k - 1} + q[f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2m}] + \frac{m}{2}q(1 - q)\lVert \mathbf{v}_{k - 1} - \mathbf{l}_{k}\rVert_{2}^{2}.
\end{aligned}
$$
Set
$$
\begin{aligned}
\mathbf{v}_{k} &:= (1 - q) \mathbf{v}_{k - 1} + q \mathbf{l}_{k}, \\
c_{k} &:= (1 - q)c_{k - 1} + q[f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2m}] + \frac{m}{2}q(1 - q)\lVert \mathbf{v}_{k - 1} - \mathbf{l}_{k}\rVert_{2}^{2},
\end{aligned}
$$
so $V_{k}(\mathbf{t}) = \frac{m}{2}\lVert \mathbf{t} - \mathbf{v}_{k}\rVert_{2}^{2} + c_{k}$. We combine $\mathbf{u}_{k}$ and $\mathbf{v}_{k}$ into the new query point $\mathbf{y}_{k + 1} = (1 - \tau) \mathbf{u}_{k} + \tau \mathbf{v}_{k}$.
The target is $f(\mathbf{u}_{k}) - c_{k} \leq p[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$. If $\mathbf{u}_{k - 1} = \mathbf{v}_{k - 1} = \mathbf{x}_{*}$ and $c_{k - 1} < f(\mathbf{x}_{*})$, then $\mathbf{y}_{k} = \mathbf{x}_{*}$, $c_{k} = (1 - q)c_{k - 1} + qf(\mathbf{x}_{*})$, and $f(\mathbf{u}_{k}) - c_{k} = (1 - q)[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$, implying $p \geq 1 - q$.
With $p = 1 - q$, the target $f(\mathbf{u}_{k}) - c_{k} \leq (1 - q)[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$ is equivalent to
$$
f(\mathbf{u}_{k}) - q[f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2m}] - \frac{m}{2}q(1 - q)\lVert \mathbf{v}_{k - 1} - \mathbf{l}_{k}\rVert_{2}^{2} - (1 - q)f(\mathbf{u}_{k - 1}) \leq 0.
$$
Substituting the bounds from $L$-smoothness and strong convexity
$$
\begin{aligned}
f(\mathbf{u}_{k}) &\leq U_{k}(\mathbf{u}_{k}) = f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L}, \\
f(\mathbf{u}_{k - 1}) &\geq L_{k}(\mathbf{u}_{k - 1}),
\end{aligned}
$$
it suffices that
$$
\begin{aligned}
&-\frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L} - (1 - q)\nabla f(\mathbf{y}_{k})^{T}(\mathbf{u}_{k - 1} - \mathbf{y}_{k}) - \frac{m}{2}(1 - q)\lVert \mathbf{u}_{k - 1} - \mathbf{y}_{k}\rVert_{2}^{2} \\
&+ \frac{q}{2m}\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2} - \frac{m}{2}q(1 - q)\lVert \mathbf{v}_{k - 1} - \mathbf{l}_{k}\rVert_{2}^{2} \leq 0.
\end{aligned}
$$
Expanding $\mathbf{y}_{k} = (1 - \tau) \mathbf{u}_{k - 1} + \tau \mathbf{v}_{k - 1}$ and $\mathbf{l}_{k} = \mathbf{y}_{k} - \frac{1}{m}\nabla f(\mathbf{y}_{k})$, and expressing everything only with $\mathbf{u}_{k - 1}$, $\mathbf{v}_{k - 1}$ and $\nabla f(\mathbf{y}_{k})$,
$$
\begin{aligned}
&(\frac{q^{2}}{2m} - \frac{1}{2L})\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2} - (1 - q)[\tau - q(1 - \tau)]\nabla f(\mathbf{y}_{k})^{T}(\mathbf{u}_{k - 1} - \mathbf{v}_{k - 1}) \\
&- \frac{m}{2}(1 - q)[\tau^{2} + q(1 - \tau)^{2}]\lVert \mathbf{u}_{k - 1} - \mathbf{v}_{k - 1}\rVert_{2}^{2} \leq 0.
\end{aligned}
$$
We have
$$
\begin{aligned}
q &= \kappa^{-\frac{1}{2}},\\
\tau &= \frac{q}{1 + q} = \frac{1}{1 + \kappa^{\frac{1}{2}}},
\end{aligned}
$$
where $\kappa := \frac{L}{m}$, $q$ is the largest value making the coefficient of $\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}$ nonpositive, and $\tau$ makes the coefficient of $\nabla f(\mathbf{y}_{k})$ vanish. 
For the rate, take $\mathbf{v}_{-1} := \mathbf{u}_{-1}$ and $c_{-1} := f(\mathbf{u}_{-1})$, so the contraction gives $f(\mathbf{u}_{k}) \leq c_{k}$.
Evaluating $V_{k} = (1 - q)V_{k - 1} + qL_{k}$ at $\mathbf{x}_{*}$ with $L_{k}(\mathbf{x}_{*}) \leq f(\mathbf{x}_{*})$ shows that $V_{k}(\mathbf{x}_{*}) - f(\mathbf{x}_{*})$ shrinks by $1 - q$ per step. With $f(\mathbf{u}_{-1}) - f(\mathbf{x}_{*}) \leq \frac{L}{2}\lVert \mathbf{u}_{-1} - \mathbf{x}_{*}\rVert_{2}^{2}$,
$$
\begin{aligned}
f(\mathbf{u}_{k}) - f(\mathbf{x}_{*}) &\leq V_{k}(\mathbf{x}_{*}) - f(\mathbf{x}_{*}) \leq (1 - q)^{k + 1}[f(\mathbf{u}_{-1}) - f(\mathbf{x}_{*}) + \frac{m}{2}\lVert \mathbf{u}_{-1} - \mathbf{x}_{*}\rVert_{2}^{2}] \\
&\leq \frac{L + m}{2}\lVert \mathbf{u}_{-1} - \mathbf{x}_{*}\rVert_{2}^{2}(1 - \kappa^{-\frac{1}{2}})^{k + 1}.
\end{aligned}
$$
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ is its global minimizer. Set $\lambda_{0} := 0$, $\lambda_{k + 1} := \frac{1 + (1 + 4\lambda_{k}^{2})^{\frac{1}{2}}}{2}$ for $k \geq 0$, and $\{\mathbf{x}_{k}\}$ as the accelerated gradient method iterates with $\alpha_{k} := \frac{1}{L}$, $\beta_{0} := 0$, and $\beta_{k} := \frac{\lambda_{k} - 1}{\lambda_{k + 1}}$ for $k \geq 1$. For any integer $K \geq 1$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \frac{2L\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{(K + 1)^{2}}$. In particular, for any $\varepsilon > 0$ and integer $K \geq \lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}(\frac{2L}{\varepsilon})^{\frac{1}{2}}$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \varepsilon$.
:::

::: remark
At $\mathbf{y}_{k}$, for $\mathbf{t} \in \mathbb{R}^{n}$,
$$
\begin{aligned}
U_{k}(\mathbf{t}) &= f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{t} - \mathbf{y}_{k}) + \frac{L}{2}\lVert \mathbf{t} - \mathbf{y}_{k}\rVert_{2}^{2} \\
&= \frac{L}{2}\lVert \mathbf{t} - (\mathbf{y}_{k} - \frac{1}{L}\nabla f(\mathbf{y}_{k}))\rVert_{2}^{2} + f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L}.
\end{aligned}
$$
$U_{k}(\mathbf{t})$ reaches its minimum at $\mathbf{u}_{k} = \mathbf{y}_{k} - \frac{1}{L}\nabla f(\mathbf{y}_{k})$.
$$
L_{k}(\mathbf{t}) = f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{t} - \mathbf{y}_{k}).
$$
$f(\mathbf{x}_{*})$ is between $L_{k}(\mathbf{x}_{*})$ and $f(\mathbf{u}_{k})$. To obtain $f(\mathbf{x}_{*})$, we can accumulate $L_{k}$ using $V_{k} = (1 - q_{k})V_{k - 1} + q_{k}L_{k}$ with decreasing $q_{k} \in (0, 1]$. Suppose $V_{-1}(\mathbf{t}) = \frac{\gamma_{-1}}{2}\lVert \mathbf{t} - \mathbf{x}_{0}\rVert_{2}^{2} + f(\mathbf{x}_{0})$ and $V_{k - 1}(\mathbf{t}) = \frac{\gamma_{k - 1}}{2}\lVert \mathbf{t} - \mathbf{v}_{k - 1}\rVert_{2}^{2} + c_{k - 1}$ and let $\gamma_{k} := (1 - q_{k})\gamma_{k - 1}$.
$$
\begin{aligned}
V_{k}(\mathbf{t}) &= (1 - q_{k})[\frac{\gamma_{k - 1}}{2}\lVert \mathbf{t} - \mathbf{v}_{k - 1}\rVert_{2}^{2} + c_{k - 1}] + q_{k}[f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{t} - \mathbf{y}_{k})] \\
&= \frac{\gamma_{k}}{2}\lVert \mathbf{t} - (\mathbf{v}_{k - 1} - \frac{q_{k}}{\gamma_{k}}\nabla f(\mathbf{y}_{k}))\rVert_{2}^{2} \\
&+ (1 - q_{k})c_{k - 1} + q_{k}[f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{v}_{k - 1} - \mathbf{y}_{k})] - \frac{q_{k}^{2}}{2\gamma_{k}}\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}.
\end{aligned}
$$
Set
$$
\begin{aligned}
\mathbf{v}_{k} &:= \mathbf{v}_{k - 1} - \frac{q_{k}}{\gamma_{k}}\nabla f(\mathbf{y}_{k}), \\
c_{k} &:= (1 - q_{k})c_{k - 1} + q_{k}[f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{v}_{k - 1} - \mathbf{y}_{k})] - \frac{q_{k}^{2}}{2\gamma_{k}}\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2},
\end{aligned}
$$
so $V_{k}(\mathbf{t}) = \frac{\gamma_{k}}{2}\lVert \mathbf{t} - \mathbf{v}_{k}\rVert_{2}^{2} + c_{k}$. We combine $\mathbf{u}_{k}$ and $\mathbf{v}_{k}$ into the new query point $\mathbf{y}_{k + 1} = (1 - \tau_{k + 1}) \mathbf{u}_{k} + \tau_{k + 1} \mathbf{v}_{k}$.
The target is $f(\mathbf{u}_{k}) - c_{k} \leq p_{k}[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$. If $\mathbf{u}_{k - 1} = \mathbf{v}_{k - 1} = \mathbf{x}_{*}$ and $c_{k - 1} < f(\mathbf{x}_{*})$, then $\mathbf{y}_{k} = \mathbf{x}_{*}$, $c_{k} = (1 - q_{k})c_{k - 1} + q_{k}f(\mathbf{x}_{*})$, and $f(\mathbf{u}_{k}) - c_{k} = (1 - q_{k})[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$, implying $p_{k} \geq 1 - q_{k}$.
With $p_{k} = 1 - q_{k}$, the target $f(\mathbf{u}_{k}) - c_{k} \leq (1 - q_{k})[f(\mathbf{u}_{k - 1}) - c_{k - 1}]$ is equivalent to
$$
f(\mathbf{u}_{k}) - q_{k}[f(\mathbf{y}_{k}) + \nabla f(\mathbf{y}_{k})^{T}(\mathbf{v}_{k - 1} - \mathbf{y}_{k})] + \frac{q_{k}^{2}}{2\gamma_{k}}\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2} - (1 - q_{k})f(\mathbf{u}_{k - 1}) \leq 0.
$$
Substituting the bounds from $L$-smoothness and convexity
$$
\begin{aligned}
f(\mathbf{u}_{k}) &\leq U_{k}(\mathbf{u}_{k}) = f(\mathbf{y}_{k}) - \frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L}, \\
f(\mathbf{u}_{k - 1}) &\geq L_{k}(\mathbf{u}_{k - 1}),
\end{aligned}
$$
it suffices that
$$
\begin{aligned}
&-\frac{\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}}{2L} - (1 - q_{k})\nabla f(\mathbf{y}_{k})^{T}(\mathbf{u}_{k - 1} - \mathbf{y}_{k}) \\
&- q_{k}\nabla f(\mathbf{y}_{k})^{T}(\mathbf{v}_{k - 1} - \mathbf{y}_{k}) + \frac{q_{k}^{2}}{2\gamma_{k}}\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2} \leq 0.
\end{aligned}
$$
Expanding $\mathbf{y}_{k} = (1 - \tau_{k}) \mathbf{u}_{k - 1} + \tau_{k} \mathbf{v}_{k - 1}$, and expressing everything only with $\mathbf{u}_{k - 1}$, $\mathbf{v}_{k - 1}$ and $\nabla f(\mathbf{y}_{k})$,
$$
(\frac{q_{k}^{2}}{2\gamma_{k}} - \frac{1}{2L})\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2} - (\tau_{k} - q_{k})\nabla f(\mathbf{y}_{k})^{T}(\mathbf{u}_{k - 1} - \mathbf{v}_{k - 1}) \leq 0.
$$
We have
$$
\begin{aligned}
q_{k}^{2} &= \frac{\gamma_{k}}{L} = (1 - q_{k})\frac{\gamma_{k - 1}}{L},\\
\tau_{k} &= q_{k},
\end{aligned}
$$
where $q_{k}$ is the largest value making the coefficient of $\lVert \nabla f(\mathbf{y}_{k})\rVert_{2}^{2}$ nonpositive, which decreases in $k$ since $\gamma_{k}$ decreases, and $\tau_{k}$ makes the coefficient of $\nabla f(\mathbf{y}_{k})$ vanish.
Writing $q_{k} = \frac{1}{\lambda_{k + 1}}$ with $\lambda_{0}^{2} = \frac{L}{\gamma_{-1}}$, the rule for $q_{k}$ becomes
$$
\lambda_{k + 1}^{2} - \lambda_{k + 1} = \lambda_{k}^{2},
$$
letting $\gamma_{-1} \to \infty$ gives $\lambda_{0} = 0$, and eliminating $\mathbf{v}_{k}$ gives $\alpha_{k} = \frac{1}{L}$ and $\beta_{k} = \frac{\lambda_{k} - 1}{\lambda_{k + 1}}$ with $\mathbf{x}_{k + 1} = \mathbf{u}_{k}$.
For the rate, with $\mathbf{v}_{-1} := \mathbf{u}_{-1}$ and $c_{-1} := f(\mathbf{u}_{-1})$, the contraction gives $f(\mathbf{u}_{k}) \leq c_{k}$.
Evaluating $V_{k} = (1 - q_{k})V_{k - 1} + q_{k}L_{k}$ at $\mathbf{x}_{*}$ with $L_{k}(\mathbf{x}_{*}) \leq f(\mathbf{x}_{*})$ shows that $V_{k}(\mathbf{x}_{*}) - f(\mathbf{x}_{*})$ shrinks by $1 - q_{k}$ per step, and $\prod_{i = 0}^{k}(1 - q_{i}) = \frac{\gamma_{k}}{\gamma_{-1}}$, so
$$
f(\mathbf{u}_{k}) - f(\mathbf{x}_{*}) \leq V_{k}(\mathbf{x}_{*}) - f(\mathbf{x}_{*}) \leq \frac{\gamma_{k}}{\gamma_{-1}}[f(\mathbf{u}_{-1}) - f(\mathbf{x}_{*})] + \frac{\gamma_{k}}{2}\lVert \mathbf{u}_{-1} - \mathbf{x}_{*}\rVert_{2}^{2}.
$$
Letting $\gamma_{-1} \to \infty$ and using $\gamma_{k} = \frac{L}{\lambda_{k + 1}^{2}}$ and $\lambda_{k + 1} \geq \frac{k + 2}{2}$ gives $f(\mathbf{u}_{k}) - f(\mathbf{x}_{*}) \leq \frac{2L\lVert \mathbf{u}_{-1} - \mathbf{x}_{*}\rVert_{2}^{2}}{(k + 2)^{2}}$.
:::

::: proposition:Regularization
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, and $R, \varepsilon > 0$. Assume $f$ is convex and $L$-smooth, $\mathbf{x}_{*}$ is its global minimizer, and $\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2} \leq R$. Set $\mu := \frac{\varepsilon}{R^{2}}$, $F_{\mu}(\mathbf{x}) := f(\mathbf{x}) + \frac{\mu}{2}\lVert \mathbf{x} - \mathbf{x}_{0}\rVert_{2}^{2}$, $\kappa_{\mu} := \frac{L + \mu}{\mu}$, and $\{\mathbf{x}_{k}\}$ as the accelerated gradient method iterates for $F_{\mu}$ with $\alpha_{k} := \frac{1}{L + \mu}$ and $\beta_{k} := \frac{\kappa_{\mu}^{\frac{1}{2}} - 1}{\kappa_{\mu}^{\frac{1}{2}} + 1}$. For any integer $k \geq 1$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq \frac{L + 2\mu}{2}R^{2}(1 - \kappa_{\mu}^{-\frac{1}{2}})^{k} + \frac{\varepsilon}{2}$. For any integer $k \geq (1 + \frac{LR^{2}}{\varepsilon})^{\frac{1}{2}}\log(2 + \frac{LR^{2}}{\varepsilon})$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq \varepsilon$.
:::

::: proposition:Restarting
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is its global minimizer. Set $N := \lceil(\frac{8L}{m})^{\frac{1}{2}}\rceil$, $\mathbf{z}_{0} := \mathbf{x}_{0}$, and $\mathbf{z}_{t + 1}$ as the $N$th accelerated gradient method iterate started from $\mathbf{z}_{t}$ with $\alpha_{k} := \frac{1}{L}$, $\beta_{0} := 0$, and $\beta_{k} := \frac{\lambda_{k} - 1}{\lambda_{k + 1}}$, where $\lambda_{0} := 0$ and $\lambda_{k + 1} := \frac{1 + (1 + 4\lambda_{k}^{2})^{\frac{1}{2}}}{2}$. For any integer $t \geq 0$, $f(\mathbf{z}_{t}) - f(\mathbf{x}_{*}) \leq 2^{-t}(f(\mathbf{x}_{0}) - f(\mathbf{x}_{*}))$. For any $\varepsilon > 0$ and integer $T \geq \log_{2}\frac{f(\mathbf{x}_{0}) - f(\mathbf{x}_{*})}{\varepsilon}$, $f(\mathbf{z}_{T}) - f(\mathbf{x}_{*}) \leq \varepsilon$ after $NT$ gradient evaluations.
:::

::: theorem:Nesterov Lower Bound for Convex Functions
Let $L > 0$ and integers $K \geq 1$ and $n \geq 2K + 1$. There exist $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*} \in \mathbb{R}^{n}$ s.t. $f$ is convex and $L$-smooth, $\mathbf{x}_{*}$ is its global minimizer, and for any sequence $\{\mathbf{x}_{k}\}$ with $\mathbf{x}_{0} = 0$ and $\mathbf{x}_{k + 1} \in \operatorname{span}(\{\nabla f(\mathbf{x}_{0}), \ldots, \nabla f(\mathbf{x}_{k})\})$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \geq \frac{3L\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{32(K + 1)^{2}}$. In particular, for any $\varepsilon > 0$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \varepsilon$ requires $K + 1 \geq \lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}(\frac{3L}{32\varepsilon})^{\frac{1}{2}}$.
:::

::: remark
With $d = 2K + 1$ and $\mathbf{A}_{d} \in \mathbb{R}^{d, d}$ tridiagonal with diagonal entries $2$ and off-diagonal entries $-1$, the bound holds for $f(\mathbf{x}) = \frac{L}{8} \mathbf{x}^{T} \mathbf{A}_{d} \mathbf{x} - \frac{L}{4} \mathbf{e}_{1}^{T} \mathbf{x}$ on the first $d$ coordinates, whose minimizer is $(\mathbf{x}_{*})_{i} = 1 - \frac{i}{d + 1}$ for $1 \leq i \leq d$.
:::

::: theorem:Nesterov Lower Bound for Strongly Convex Functions
Let $0 < m < L$, $\eta \in (0, 1)$, and an integer $K \geq 0$. Set $\kappa := \frac{L}{m}$ and $r := \frac{\kappa^{\frac{1}{2}} - 1}{\kappa^{\frac{1}{2}} + 1}$. There exist an integer $n$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*} \in \mathbb{R}^{n}$ s.t. $f$ is $L$-smooth and strongly convex with modulus $m$, $\mathbf{x}_{*}$ is its global minimizer, and for any sequence $\{\mathbf{x}_{k}\}$ with $\mathbf{x}_{0} = 0$ and $\mathbf{x}_{k + 1} \in \operatorname{span}(\{\nabla f(\mathbf{x}_{0}), \ldots, \nabla f(\mathbf{x}_{k})\})$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \geq (1 - \eta)\frac{m}{2}r^{2K}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$. In particular, for any $\varepsilon > 0$, $f(\mathbf{x}_{K}) - f(\mathbf{x}_{*}) \leq \varepsilon$ requires $K \geq \frac{\kappa^{\frac{1}{2}} - 1}{4}\log\frac{(1 - \eta)m\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{2\varepsilon}$.
:::

::: remark
With the same $\mathbf{A}_{d}$ and $d$ large enough, the bound holds for $f(\mathbf{x}) = \frac{L - m}{8}(\mathbf{x}^{T} \mathbf{A}_{d} \mathbf{x} - 2 \mathbf{e}_{1}^{T} \mathbf{x}) + \frac{m}{2}\lVert \mathbf{x}\rVert_{2}^{2}$, whose minimizer is $(\mathbf{x}_{*})_{i} = \frac{r^{i} - r^{2d + 2 - i}}{1 - r^{2d + 2}}$ for $1 \leq i \leq d$.
:::
