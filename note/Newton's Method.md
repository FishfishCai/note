::: definition:Newton's Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. Newton's method takes $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k})$.
::: ^newtons-method

::: theorem:Local Quadratic Convergence of Newton's Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, its Hessian is Lipschitz continuous with constant $L$, $\nabla f(\mathbf{x}_{*}) = 0$, and $\nabla^{2} f(\mathbf{x}_{*}) \succeq m \mathbf{I}$. Set $\{\mathbf{x}_{k}\}$ as the iterates of Newton's method. If $\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2} \leq \frac{m}{2L}$, then for any integer $k \geq 0$, $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2} \leq \frac{L}{m}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}$ and $\lVert \nabla f(\mathbf{x}_{k + 1})\rVert_{2} \leq \frac{2L}{m^{2}}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$.
:::

*Proof.*
Induct on $k$ with the hypothesis $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} \leq \frac{m}{2L}$, whose base case is the assumption. Weyl's inequality and Lipschitz continuity of the Hessian give
$$
\lambda_{\min}(\nabla^{2} f(\mathbf{x}_{k})) \geq \lambda_{\min}(\nabla^{2} f(\mathbf{x}_{*})) - \lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{*})\rVert_{2} \geq m - L\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} \geq \frac{m}{2},
$$
so $\nabla^{2} f(\mathbf{x}_{k}) \succ 0$ and $\lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2} = \frac{1}{\lambda_{\min}(\nabla^{2} f(\mathbf{x}_{k}))} \leq \frac{2}{m}$. Lipschitz continuity of the Hessian gives
$$
\begin{aligned}
\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2} &= \lVert \mathbf{x}_{k} - \mathbf{x}_{*} - \nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k})\rVert_{2} \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}[\nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) - \nabla f(\mathbf{x}_{k})]\rVert_{2} \\
&\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}\lVert \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) - (\nabla f(\mathbf{x}_{k}) - \nabla f(\mathbf{x}_{*}))\rVert_{2} \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}\lVert \int_{0}^{1}[\nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))](\mathbf{x}_{k} - \mathbf{x}_{*}) dt\rVert_{2} \\
&\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}\int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} dt \\
&\leq \frac{L}{m}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}\\
&\leq \frac{m}{2L},
\end{aligned}
$$
which proves the first bound and completes the induction. Lipschitz continuity of the Hessian gives
$$
\begin{aligned}
\lVert \nabla f(\mathbf{x}_{k + 1})\rVert_{2} &= \lVert \nabla f(\mathbf{x}_{k + 1}) - \nabla f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2} \\
&= \lVert \int_{0}^{1}[\nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{k + 1} - \mathbf{x}_{k})) - \nabla^{2} f(\mathbf{x}_{k})](\mathbf{x}_{k + 1} - \mathbf{x}_{k}) dt\rVert_{2} \\
&\leq \int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{k + 1} - \mathbf{x}_{k})) - \nabla^{2} f(\mathbf{x}_{k})\rVert_{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2} dt \\
&\leq L\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}^{2}\int_{0}^{1} t dt \\
&= \frac{L}{2}\lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \\
&\leq \frac{L}{2}\lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}^{2}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2} \\
&\leq \frac{2L}{m^{2}}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}.
\end{aligned}
$$

::: definition:Damped Newton Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\rho \in (0, 1)$, and $c_{1} \in (0, \frac{1}{2})$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. The damped Newton method takes $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \alpha_{k}\nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k})$ if $\nabla f(\mathbf{x}_{k}) \neq 0$ and $\nabla^{2} f(\mathbf{x}_{k}) \succ 0$, where $\alpha_{k}$ is chosen by [[Sufficient Descent#^armijo-line-search|Definition 11 (Armijo Line Search)]] along $-\nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k})$ with parameters $\bar{\alpha} = 1$, $\rho$, and $c_{1}$. Otherwise, it stops at $\mathbf{x}_{k}$.
:::

::: definition:Line-Search Newton Method with Hessian Modification
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\delta > 0$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. Set $\mathbf{A}_{k} := \nabla^{2} f(\mathbf{x}_{k})$ if $\nabla^{2} f(\mathbf{x}_{k}) \succeq \delta \mathbf{I}$, and otherwise any symmetric $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$ with $\mathbf{A}_{k} \succeq \delta \mathbf{I}$. The line-search Newton method with Hessian modification takes $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \alpha_{k} \mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$ if $\nabla f(\mathbf{x}_{k}) \neq 0$, where $\alpha_{k}$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] along $-\mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$ with constants $c_{1}, c_{2}$. Otherwise, it stops at $\mathbf{x}_{k}$.
:::

::: theorem:Dennis–Moré Condition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$ for $k \geq 0$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, $\nabla f(\mathbf{x}_{*}) = 0$, $\nabla^{2} f(\mathbf{x}_{*}) \succ 0$, every $\mathbf{A}_{k}$ is nonsingular, $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$, $\mathbf{x}_{k} \to \mathbf{x}_{*}$, and $\mathbf{x}_{k} \neq \mathbf{x}_{*}$ for any $k$. $\underset{k \to \infty}{\lim}\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}} = 0$ iff $\underset{k \to \infty}{\lim}\frac{\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}} = 0$.
:::

*Proof.*
Since $\mathbf{A}_{k}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) = -\nabla f(\mathbf{x}_{k})$ and $\nabla f(\mathbf{x}_{*}) = 0$, Taylor's theorem gives
$$
\begin{aligned}
\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2} &= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}[\nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) + \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k + 1} - \mathbf{x}_{k})]\rVert_{2} \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}[\nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) + \mathbf{A}_{k}(\mathbf{x}_{k + 1} - \mathbf{x}_{k}) - (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})]\rVert_{2} \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}[\nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) - (\nabla f(\mathbf{x}_{k}) - \nabla f(\mathbf{x}_{*})) - (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})]\rVert_{2} \\
&\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}(\lVert \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) - (\nabla f(\mathbf{x}_{k}) - \nabla f(\mathbf{x}_{*}))\rVert_{2} + \lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}) \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}(\lVert \int_{0}^{1}[\nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))](\mathbf{x}_{k} - \mathbf{x}_{*}) dt\rVert_{2} + \lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}) \\
&\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}(\int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2} dt\,\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} + \lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}).
\end{aligned}
$$
Dividing by $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}$ and using $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2} \leq \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2} + \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}$ gives
$$
\begin{aligned}
\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}} &\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}(\int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2} dt + \frac{\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}}) \\
&\leq \lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}(\int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2} dt + \frac{\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}}(\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}} + 1)).
\end{aligned}
$$
Since $\nabla^{2} f$ is continuous, $\nabla^{2} f(\mathbf{x}_{*}) \succ 0$, and $\mathbf{x}_{k} \to \mathbf{x}_{*}$, $\lVert \nabla^{2} f(\mathbf{x}_{k})^{-1}\rVert_{2}$ is bounded and the integral tends to $0$. The second limit makes $\frac{\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}}$ tend to $0$.
Conversely, Taylor's theorem gives
$$
\begin{aligned}
\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2} &= \lVert -\nabla f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2} \\
&= \lVert \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k} - \mathbf{x}_{*}) - (\nabla f(\mathbf{x}_{k}) - \nabla f(\mathbf{x}_{*})) - \nabla^{2} f(\mathbf{x}_{k})(\mathbf{x}_{k + 1} - \mathbf{x}_{*})\rVert_{2} \\
&\leq \lVert \int_{0}^{1}[\nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))](\mathbf{x}_{k} - \mathbf{x}_{*}) dt\rVert_{2} + \lVert \nabla^{2} f(\mathbf{x}_{k})\rVert_{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2} \\
&\leq \int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2} dt\,\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} + \lVert \nabla^{2} f(\mathbf{x}_{k})\rVert_{2}\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}.
\end{aligned}
$$
Using $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2} \geq \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}$ and dividing both sides by $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}$ gives
$$
\frac{\lVert (\mathbf{A}_{k} - \nabla^{2} f(\mathbf{x}_{k}))(\mathbf{x}_{k + 1} - \mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{k}\rVert_{2}} \leq \frac{\int_{0}^{1}\lVert \nabla^{2} f(\mathbf{x}_{k}) - \nabla^{2} f(\mathbf{x}_{k} + t(\mathbf{x}_{*} - \mathbf{x}_{k}))\rVert_{2} dt + \lVert \nabla^{2} f(\mathbf{x}_{k})\rVert_{2}\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}}}{1 - \frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}}}.
$$
The integral tends to $0$, $\lVert \nabla^{2} f(\mathbf{x}_{k})\rVert_{2}$ is bounded, and $\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}}$ tends to $0$.

::: definition:Quasi-Newton Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\mathbf{A}_{0} \in \mathbb{R}^{n, n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\mathbf{A}_{0}$ is symmetric and nonsingular. A quasi-Newton method takes $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \alpha_{k} \mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$ with a steplength $\alpha_{k} > 0$, sets $\mathbf{s}_{k} := \mathbf{x}_{k + 1} - \mathbf{x}_{k}$ and $\mathbf{y}_{k} := \nabla f(\mathbf{x}_{k + 1}) - \nabla f(\mathbf{x}_{k})$, and chooses a symmetric nonsingular $\mathbf{A}_{k + 1} \in \mathbb{R}^{n, n}$ satisfying the secant equation $\mathbf{A}_{k + 1} \mathbf{s}_{k} = \mathbf{y}_{k}$.
::: ^quasi-newton-method

::: definition:Davidon–Fletcher–Powell Update
Let $\mathbf{A}_{k}$, $\mathbf{s}_{k}$, and $\mathbf{y}_{k}$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $\mathbf{A}_{k} \succ 0$ and $\mathbf{s}_{k}^{T} \mathbf{y}_{k} > 0$. The DFP update sets
$$
\mathbf{A}_{k + 1}^{-1} = \mathbf{A}_{k}^{-1} - \frac{\mathbf{A}_{k}^{-1} \mathbf{y}_{k} \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1}}{\mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k}} + \frac{\mathbf{s}_{k} \mathbf{s}_{k}^{T}}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}}.
$$
::: ^dfp-update

::: proposition
Let $\mathbf{A}_{k}, \mathbf{W} \in \mathbb{R}^{n, n}$ and $\mathbf{s}_{k}, \mathbf{y}_{k} \in \mathbb{R}^{n}$. Assume $\mathbf{A}_{k}$ and $\mathbf{W}$ are symmetric, $\mathbf{A}_{k} \succ 0$, $\mathbf{W} \succ 0$, $\mathbf{W} \mathbf{y}_{k} = \mathbf{s}_{k}$, and $\mathbf{s}_{k}^{T} \mathbf{y}_{k} > 0$. Set $\rho_{k} := \frac{1}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}}$. The unique solution of
$$
\underset{\mathbf{X} \in \mathbb{R}^{n, n}}{\min}\lVert \mathbf{W}^{\frac{1}{2}}(\mathbf{X} - \mathbf{A}_{k}) \mathbf{W}^{\frac{1}{2}}\rVert_{F} \quad \text{s.t.} \quad \mathbf{X} = \mathbf{X}^{T}, \mathbf{X} \mathbf{s}_{k} = \mathbf{y}_{k}
$$
is
$$
\mathbf{A}_{k + 1} = (\mathbf{I} - \rho_{k} \mathbf{y}_{k} \mathbf{s}_{k}^{T}) \mathbf{A}_{k}(\mathbf{I} - \rho_{k} \mathbf{s}_{k} \mathbf{y}_{k}^{T}) + \rho_{k} \mathbf{y}_{k} \mathbf{y}_{k}^{T},
$$
and $\mathbf{A}_{k + 1}^{-1}$ is given by [[#^dfp-update|Definition 7 (Davidon–Fletcher–Powell Update)]].
::: ^dfp-least-change

*Proof.*
On symmetric matrices, the objective is strongly convex and the constraint is linear, so the minimizer is the unique KKT point of
$$
\mathcal{L}(\mathbf{X}, \boldsymbol{\lambda}) = \frac{1}{2}\lVert \mathbf{W}^{\frac{1}{2}}(\mathbf{X} - \mathbf{A}_{k}) \mathbf{W}^{\frac{1}{2}}\rVert_{F}^{2} - \langle \boldsymbol{\lambda} \mathbf{s}_{k}^{T}, \mathbf{X}\rangle_{F} + \boldsymbol{\lambda}^{T} \mathbf{y}_{k}.
$$
The gradient of $\mathcal{L}$ in $\mathbf{X}$ over symmetric matrices is the symmetric part of $\mathbf{W}(\mathbf{X} - \mathbf{A}_{k}) \mathbf{W} - \boldsymbol{\lambda} \mathbf{s}_{k}^{T}$, so stationarity and $\mathbf{W}^{-1} \mathbf{s}_{k} = \mathbf{y}_{k}$ give
$$
\mathbf{W}(\mathbf{X} - \mathbf{A}_{k}) \mathbf{W} = \frac{1}{2}(\boldsymbol{\lambda} \mathbf{s}_{k}^{T} + \mathbf{s}_{k} \boldsymbol{\lambda}^{T}) \implies \mathbf{X} = \mathbf{A}_{k} + \boldsymbol{\mu} \mathbf{y}_{k}^{T} + \mathbf{y}_{k} \boldsymbol{\mu}^{T} \text{ with } \boldsymbol{\mu} = \frac{1}{2} \mathbf{W}^{-1} \boldsymbol{\lambda}.
$$
Substituting into $\mathbf{X} \mathbf{s}_{k} = \mathbf{y}_{k}$ and multiplying by $\mathbf{s}_{k}^{T}$ gives
$$
\begin{aligned}
\mathbf{y}_{k} &= \mathbf{A}_{k} \mathbf{s}_{k} + (\mathbf{s}_{k}^{T} \mathbf{y}_{k}) \boldsymbol{\mu} + (\boldsymbol{\mu}^{T} \mathbf{s}_{k}) \mathbf{y}_{k}, \\
\mathbf{s}_{k}^{T} \mathbf{y}_{k} &= \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} + 2(\mathbf{s}_{k}^{T} \mathbf{y}_{k})(\boldsymbol{\mu}^{T} \mathbf{s}_{k}) \implies \boldsymbol{\mu}^{T} \mathbf{s}_{k} = \frac{1}{2}(1 - \rho_{k} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k}), \\
\boldsymbol{\mu} &= \rho_{k}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) - \rho_{k}(\boldsymbol{\mu}^{T} \mathbf{s}_{k}) \mathbf{y}_{k} = \rho_{k}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) - \frac{1}{2}\rho_{k}(1 - \rho_{k} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k}) \mathbf{y}_{k}.
\end{aligned}
$$
Hence
$$
\begin{aligned}
\mathbf{X} &= \mathbf{A}_{k} + \rho_{k}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) \mathbf{y}_{k}^{T} + \rho_{k} \mathbf{y}_{k}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T} - \rho_{k}(1 - \rho_{k} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k}) \mathbf{y}_{k} \mathbf{y}_{k}^{T} \\
&= \mathbf{A}_{k} - \rho_{k} \mathbf{A}_{k} \mathbf{s}_{k} \mathbf{y}_{k}^{T} - \rho_{k} \mathbf{y}_{k} \mathbf{s}_{k}^{T} \mathbf{A}_{k} + (\rho_{k} + \rho_{k}^{2} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k}) \mathbf{y}_{k} \mathbf{y}_{k}^{T} \\
&= (\mathbf{I} - \rho_{k} \mathbf{y}_{k} \mathbf{s}_{k}^{T}) \mathbf{A}_{k}(\mathbf{I} - \rho_{k} \mathbf{s}_{k} \mathbf{y}_{k}^{T}) + \rho_{k} \mathbf{y}_{k} \mathbf{y}_{k}^{T}.
\end{aligned}
$$
The second line is $\mathbf{A}_{k + 1} = \mathbf{A}_{k} + \mathbf{U} \mathbf{C} \mathbf{U}^{T}$ with
$$
\begin{aligned}
\mathbf{U} &= \begin{pmatrix} \mathbf{A}_{k} \mathbf{s}_{k} & \mathbf{y}_{k} \end{pmatrix},\\
\mathbf{C} &= \begin{pmatrix} 0 & -\rho_{k} \\ -\rho_{k} & \rho_{k} + \rho_{k}^{2} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} \end{pmatrix}.
\end{aligned}
$$
Since
$$
\mathbf{C}^{-1} = \begin{pmatrix} -\mathbf{s}_{k}^{T} \mathbf{y}_{k} - \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} & -\mathbf{s}_{k}^{T} \mathbf{y}_{k} \\ -\mathbf{s}_{k}^{T} \mathbf{y}_{k} & 0 \end{pmatrix}
$$
and
$$
\mathbf{U}^{T} \mathbf{A}_{k}^{-1} \mathbf{U} = \begin{pmatrix} \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} & \mathbf{s}_{k}^{T} \mathbf{y}_{k} \\ \mathbf{s}_{k}^{T} \mathbf{y}_{k} & \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k} \end{pmatrix},
$$
$$
\mathbf{C}^{-1} + \mathbf{U}^{T} \mathbf{A}_{k}^{-1} \mathbf{U} = \begin{pmatrix} -\mathbf{s}_{k}^{T} \mathbf{y}_{k} & 0 \\ 0 & \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k} \end{pmatrix},
$$
which is nonsingular since $\mathbf{s}_{k}^{T} \mathbf{y}_{k} > 0$ and $\mathbf{A}_{k}^{-1} \succ 0$. By the Sherman–Morrison–Woodbury formula,
$$
\begin{aligned}
\mathbf{A}_{k + 1}^{-1} &= \mathbf{A}_{k}^{-1} - \mathbf{A}_{k}^{-1} \mathbf{U}(\mathbf{C}^{-1} + \mathbf{U}^{T} \mathbf{A}_{k}^{-1} \mathbf{U})^{-1} \mathbf{U}^{T} \mathbf{A}_{k}^{-1} \\
&= \mathbf{A}_{k}^{-1} - \begin{pmatrix} \mathbf{s}_{k} & \mathbf{A}_{k}^{-1} \mathbf{y}_{k} \end{pmatrix}\begin{pmatrix} -\rho_{k} & 0 \\ 0 & \frac{1}{\mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k}} \end{pmatrix}\begin{pmatrix} \mathbf{s}_{k}^{T} \\ \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \end{pmatrix} \\
&= \mathbf{A}_{k}^{-1} - \frac{\mathbf{A}_{k}^{-1} \mathbf{y}_{k} \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1}}{\mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k}} + \frac{\mathbf{s}_{k} \mathbf{s}_{k}^{T}}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}}.
\end{aligned}
$$

::: definition:Broyden–Fletcher–Goldfarb–Shanno Update
Let $\mathbf{A}_{k}$, $\mathbf{s}_{k}$, and $\mathbf{y}_{k}$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $\mathbf{A}_{k} \succ 0$ and $\mathbf{s}_{k}^{T} \mathbf{y}_{k} > 0$. Set $\rho_{k} := \frac{1}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}}$. The BFGS update sets
$$
\mathbf{A}_{k + 1}^{-1} = (\mathbf{I} - \rho_{k} \mathbf{s}_{k} \mathbf{y}_{k}^{T}) \mathbf{A}_{k}^{-1}(\mathbf{I} - \rho_{k} \mathbf{y}_{k} \mathbf{s}_{k}^{T}) + \rho_{k} \mathbf{s}_{k} \mathbf{s}_{k}^{T}.
$$
::: ^bfgs-update
::: remark
Interchanging $\mathbf{A}_{k}$ with $\mathbf{A}_{k}^{-1}$ and $\mathbf{s}_{k}$ with $\mathbf{y}_{k}$ in [[#^dfp-least-change|Proposition 8]], $\mathbf{A}_{k + 1}^{-1}$ solves $\underset{\mathbf{X} \in \mathbb{R}^{n, n}}{\min}\lVert \mathbf{W}^{\frac{1}{2}}(\mathbf{X} - \mathbf{A}_{k}^{-1}) \mathbf{W}^{\frac{1}{2}}\rVert_{F}$ s.t. $\mathbf{X} = \mathbf{X}^{T}$ and $\mathbf{X} \mathbf{y}_{k} = \mathbf{s}_{k}$ with $\mathbf{W} \mathbf{s}_{k} = \mathbf{y}_{k}$, and
$$
\mathbf{A}_{k + 1} = \mathbf{A}_{k} - \frac{\mathbf{A}_{k} \mathbf{s}_{k} \mathbf{s}_{k}^{T} \mathbf{A}_{k}}{\mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k}} + \frac{\mathbf{y}_{k} \mathbf{y}_{k}^{T}}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}},
$$
which BFGS does not use.
:::

::: proposition
Let $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$ and $\mathbf{s}_{k}, \mathbf{y}_{k} \in \mathbb{R}^{n}$. Assume $\mathbf{A}_{k}$ is symmetric, $\mathbf{A}_{k} \succ 0$, and $\mathbf{s}_{k}^{T} \mathbf{y}_{k} > 0$. If $\mathbf{A}_{k + 1}^{-1}$ is given by [[#^dfp-update|Definition 7 (Davidon–Fletcher–Powell Update)]] or [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]], then $\mathbf{A}_{k + 1} \succ 0$ and $\mathbf{A}_{k + 1}^{-1} \succ 0$.
:::

*Proof.*
Set $\rho_{k} := \frac{1}{\mathbf{s}_{k}^{T} \mathbf{y}_{k}}$. For the DFP update, [[#^dfp-least-change|Proposition 8]] gives $\mathbf{A}_{k + 1} = (\mathbf{I} - \rho_{k} \mathbf{y}_{k} \mathbf{s}_{k}^{T}) \mathbf{A}_{k}(\mathbf{I} - \rho_{k} \mathbf{s}_{k} \mathbf{y}_{k}^{T}) + \rho_{k} \mathbf{y}_{k} \mathbf{y}_{k}^{T}$, so for any $\mathbf{u} \in \mathbb{R}^{n}$,
$$
\begin{aligned}
\mathbf{u}^{T} \mathbf{A}_{k + 1} \mathbf{u} &= (\mathbf{u} - \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u}) \mathbf{s}_{k})^{T} \mathbf{A}_{k}(\mathbf{u} - \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u}) \mathbf{s}_{k}) + \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u})^{2} \\
&\geq \lambda_{\min}(\mathbf{A}_{k})\lVert \mathbf{u} - \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u}) \mathbf{s}_{k}\rVert_{2}^{2} + \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u})^{2}.
\end{aligned}
$$
The right side is $0$ only if $\mathbf{y}_{k}^{T} \mathbf{u} = 0$ and $\mathbf{u} - \rho_{k}(\mathbf{y}_{k}^{T} \mathbf{u}) \mathbf{s}_{k} = 0$, i.e., $\mathbf{u} = 0$. Thus $\mathbf{A}_{k + 1} \succ 0$, so $\mathbf{A}_{k + 1}^{-1} \succ 0$. For the BFGS update, the same argument with $\mathbf{A}_{k}^{-1} \succ 0$ in place of $\mathbf{A}_{k}$ and $\mathbf{s}_{k}$, $\mathbf{y}_{k}$ interchanged gives $\mathbf{A}_{k + 1}^{-1} \succ 0$, so $\mathbf{A}_{k + 1} \succ 0$.

TODO：proof
::: theorem:Global Convergence of BFGS
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\mathbf{A}_{0} \in \mathbb{R}^{n, n}$, $0 < c_{1} < c_{2} < 1$, and $0 < m \leq L$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, the sublevel set $\{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$ is convex, $m \mathbf{I} \preceq \nabla^{2} f(\mathbf{x}) \preceq L \mathbf{I}$ for any $\mathbf{x}$ in this set, and $\mathbf{A}_{0}$ is symmetric and $\mathbf{A}_{0} \succ 0$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \alpha_{k} \mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$, where $\mathbf{A}_{k}^{-1}$ follows [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]] and $\alpha_{k}$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_{1}, c_{2}$. $\{\mathbf{x}_{k}\}$ converges to the unique minimizer $\mathbf{x}_{*}$ of $f$ in this set, and $\sum_{k = 0}^{\infty}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} < \infty$.
:::

TODO：proof
::: theorem:Local Superlinear Convergence of BFGS
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, $\mathbf{A}_{0} \in \mathbb{R}^{n, n}$, $c_{1} \in (0, \frac{1}{2})$, and $c_{2} \in (c_{1}, 1)$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, $\nabla f(\mathbf{x}_{*}) = 0$, $\nabla^{2} f(\mathbf{x}_{*}) \succ 0$, there exist $L > 0$ and a neighborhood $U$ of $\mathbf{x}_{*}$ s.t. $\lVert \nabla^{2} f(\mathbf{x}) - \nabla^{2} f(\mathbf{x}_{*})\rVert_{2} \leq L\lVert \mathbf{x} - \mathbf{x}_{*}\rVert_{2}$ for any $\mathbf{x} \in U$, and $\mathbf{A}_{0}$ is symmetric and $\mathbf{A}_{0} \succ 0$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \alpha_{k} \mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$, where $\mathbf{A}_{k}^{-1}$ follows [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]] and $\alpha_{k}$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_{1}, c_{2}$ and equals $1$ whenever $1$ satisfies them. If $\mathbf{x}_{k} \to \mathbf{x}_{*}$ and $\sum_{k = 0}^{\infty}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2} < \infty$, then $\underset{k \to \infty}{\lim}\frac{\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}}{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}} = 0$.
:::

::: definition:Symmetric Rank-One Update
Let $\mathbf{A}_{k}$, $\mathbf{s}_{k}$, and $\mathbf{y}_{k}$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) \neq 0$ and $\mathbf{y}_{k}^{T}(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k}) \neq 0$. The SR1 update sets
$$
\mathbf{A}_{k + 1}^{-1} = \mathbf{A}_{k}^{-1} + \frac{(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})^{T}}{\mathbf{y}_{k}^{T}(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})}.
$$
::: ^sr1-update

::: proposition
Let $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$ and $\mathbf{s}_{k}, \mathbf{y}_{k} \in \mathbb{R}^{n}$. Assume $\mathbf{A}_{k}$ is symmetric and nonsingular and $\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) \neq 0$. Set
$$
\mathbf{A}_{k + 1} := \mathbf{A}_{k} + \frac{(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T}}{\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})}.
$$
For any $a \in \mathbb{R}$ and $\mathbf{v} \in \mathbb{R}^{n}$, $(\mathbf{A}_{k} + a \mathbf{v} \mathbf{v}^{T}) \mathbf{s}_{k} = \mathbf{y}_{k}$ iff $\mathbf{A}_{k} + a \mathbf{v} \mathbf{v}^{T} = \mathbf{A}_{k + 1}$. If $\mathbf{y}_{k}^{T}(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k}) \neq 0$, then $\mathbf{A}_{k + 1}^{-1}$ is given by [[#^sr1-update|Definition 13 (Symmetric Rank-One Update)]].
::: ^sr1-rank-one

*Proof.*
Since $\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k} \neq 0$,
$$
\begin{aligned}
(\mathbf{A}_{k} + a \mathbf{v} \mathbf{v}^{T}) \mathbf{s}_{k} = \mathbf{y}_{k} &\iff a(\mathbf{v}^{T} \mathbf{s}_{k}) \mathbf{v} = \mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k} \\
&\iff \mathbf{v} = \delta(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) \text{ for some } \delta \in \mathbb{R} \text{ with } a\delta^{2} \mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) = 1 \\
&\iff a \mathbf{v} \mathbf{v}^{T} = \frac{(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T}}{\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})}.
\end{aligned}
$$
For the inverse,
$$
\begin{aligned}
\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) + (\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T} \mathbf{A}_{k}^{-1}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) &= \mathbf{s}_{k}^{T} \mathbf{y}_{k} - \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} + \mathbf{y}_{k}^{T} \mathbf{A}_{k}^{-1} \mathbf{y}_{k} - 2 \mathbf{s}_{k}^{T} \mathbf{y}_{k} + \mathbf{s}_{k}^{T} \mathbf{A}_{k} \mathbf{s}_{k} \\
&= -\mathbf{y}_{k}^{T}(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k}),
\end{aligned}
$$
which is nonzero, and $\mathbf{A}_{k}^{-1}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) = -(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})$. By the Sherman–Morrison formula,
$$
\begin{aligned}
\mathbf{A}_{k + 1}^{-1} &= \mathbf{A}_{k}^{-1} - \frac{\mathbf{A}_{k}^{-1}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T} \mathbf{A}_{k}^{-1}}{\mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}) + (\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})^{T} \mathbf{A}_{k}^{-1}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})} \\
&= \mathbf{A}_{k}^{-1} + \frac{(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})^{T}}{\mathbf{y}_{k}^{T}(\mathbf{s}_{k} - \mathbf{A}_{k}^{-1} \mathbf{y}_{k})}.
\end{aligned}
$$

TODO：proof
::: theorem:Convergence of SR1 Hessian Approximations
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*} \in \mathbb{R}^{n}$, $\{\mathbf{x}_{k}\}$ be a sequence in $\mathbb{R}^{n}$, $\mathbf{A}_{0} \in \mathbb{R}^{n, n}$, and $\eta \in (0, 1)$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, $\nabla^{2} f$ is bounded and Lipschitz continuous on a neighborhood of $\mathbf{x}_{*}$, $\mathbf{x}_{k} \to \mathbf{x}_{*}$, and $\mathbf{A}_{0}$ is symmetric. Set $\mathbf{s}_{k} := \mathbf{x}_{k + 1} - \mathbf{x}_{k}$, $\mathbf{y}_{k} := \nabla f(\mathbf{x}_{k + 1}) - \nabla f(\mathbf{x}_{k})$, and $\mathbf{A}_{k + 1}$ as in [[#^sr1-rank-one|Proposition 14]]. If $\lvert \mathbf{s}_{k}^{T}(\mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k})\rvert \geq \eta\lVert \mathbf{s}_{k}\rVert_{2}\lVert \mathbf{y}_{k} - \mathbf{A}_{k} \mathbf{s}_{k}\rVert_{2}$ for any $k$ and the steps $\{\mathbf{s}_{k}\}$ are uniformly linearly independent, then $\underset{k \to \infty}{\lim} \mathbf{A}_{k} = \nabla^{2} f(\mathbf{x}_{*})$.
:::

::: definition:Limited-Memory BFGS Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\ell \geq 1$ be an integer. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $j := \max\{0, k - \ell\}$, $\rho_{i} := \frac{1}{\mathbf{s}_{i}^{T} \mathbf{y}_{i}}$, and a symmetric $\mathbf{D}_{k} \in \mathbb{R}^{n, n}$ with $\mathbf{D}_{k} \succ 0$. The L-BFGS method is [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]] with
$$
\mathbf{A}_{k}^{-1} = (\mathbf{I} - \rho_{k - 1} \mathbf{s}_{k - 1} \mathbf{y}_{k - 1}^{T})[\cdots[(\mathbf{I} - \rho_{j} \mathbf{s}_{j} \mathbf{y}_{j}^{T}) \mathbf{D}_{k}(\mathbf{I} - \rho_{j} \mathbf{y}_{j} \mathbf{s}_{j}^{T}) + \rho_{j} \mathbf{s}_{j} \mathbf{s}_{j}^{T}]\cdots](\mathbf{I} - \rho_{k - 1} \mathbf{y}_{k - 1} \mathbf{s}_{k - 1}^{T}) + \rho_{k - 1} \mathbf{s}_{k - 1} \mathbf{s}_{k - 1}^{T}.
$$
::: ^l-bfgs

::: remark
Computing $\mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$ in [[#^l-bfgs|Definition 16 (Limited-Memory BFGS Method)]] uses at most $4\ell n + \operatorname{nnz}(\mathbf{D}_{k})$ multiplications.
:::

::: remark
If every $\alpha_{k}$ is chosen by exact line search, $\ell = 1$, and $\mathbf{D}_{k} = \mathbf{I}$, then [[#^l-bfgs|Definition 16 (Limited-Memory BFGS Method)]] coincides with [[Conjugate Gradient Method#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]] with $\beta_{k + 1} = \frac{\nabla f(\mathbf{x}_{k + 1})^{T} \mathbf{y}_{k}}{\mathbf{p}_{k}^{T} \mathbf{y}_{k}}$.
:::
