::: definition:Quadratic Model
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathbb{R}^{n}$, and $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\mathbf{A}_{k}$ is symmetric. For any $\mathbf{p} \in \mathbb{R}^{n}$, the quadratic model of $f$ at $\mathbf{x}_{k}$ is $m_{k}(\mathbf{p}) := f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T} \mathbf{p} + \frac{1}{2} \mathbf{p}^{T} \mathbf{A}_{k} \mathbf{p}$.
::: ^quadratic-model

::: definition:Trust-Region Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\hat{\Delta} > 0$, $\Delta_{0} \in (0, \hat{\Delta})$, and $\eta \in (0, \frac{1}{4})$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $m_{k}$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]] of $f$ at $\mathbf{x}_{k}$ with a symmetric $\mathbf{A}_{k}$, $\mathbf{p}_{k}$ as an approximate solution of the trust-region subproblem $\underset{\lVert \mathbf{p}\rVert_{2} \leq \Delta_{k}}{\min}m_{k}(\mathbf{p})$ with $\lVert \mathbf{p}_{k}\rVert_{2} \leq \Delta_{k}$ and $m_{k}(0) - m_{k}(\mathbf{p}_{k}) > 0$, and $\rho_{k} := \frac{f(\mathbf{x}_{k}) - f(\mathbf{x}_{k} + \mathbf{p}_{k})}{m_{k}(0) - m_{k}(\mathbf{p}_{k})}$. The trust-region method takes
$$
\begin{aligned}
\Delta_{k + 1} &= \begin{cases} \frac{1}{4}\Delta_{k}, & \rho_{k} < \frac{1}{4}, \\ \min\{2\Delta_{k}, \hat{\Delta}\}, & \rho_{k} > \frac{3}{4} \text{ and } \lVert \mathbf{p}_{k}\rVert_{2} \geq \frac{4}{5}\Delta_{k}, \\ \Delta_{k}, & \text{otherwise}, \end{cases}\\
\mathbf{x}_{k + 1} &= \begin{cases} \mathbf{x}_{k} + \mathbf{p}_{k}, & \rho_{k} > \eta, \\ \mathbf{x}_{k}, & \rho_{k} \leq \eta \end{cases}
\end{aligned}
$$
if $\nabla f(\mathbf{x}_{k}) \neq 0$. Otherwise, it stops at $\mathbf{x}_{k}$.
::: ^trust-region-method

::: definition:Cauchy Point
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathbb{R}^{n}$, $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$, and $\Delta_{k} > 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $\mathbf{A}_{k}$ is symmetric, and $\nabla f(\mathbf{x}_{k}) \neq 0$. Set $m_{k}$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]]. The Cauchy point is $\bar{\mathbf{p}}_{k} := -\alpha_{k}\frac{\nabla f(\mathbf{x}_{k})}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}}$, where $\alpha_{k} \in \underset{0 \leq \alpha \leq \Delta_{k}}{\operatorname{argmin}} m_{k}(-\alpha\frac{\nabla f(\mathbf{x}_{k})}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}})$ is
$$
\alpha_{k} = \begin{cases} \Delta_{k}, & \nabla f(\mathbf{x}_{k})^{T} \mathbf{A}_{k} \nabla f(\mathbf{x}_{k}) \leq 0, \\ \min\{\Delta_{k}, \frac{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{3}}{\nabla f(\mathbf{x}_{k})^{T} \mathbf{A}_{k} \nabla f(\mathbf{x}_{k})}\}, & \nabla f(\mathbf{x}_{k})^{T} \mathbf{A}_{k} \nabla f(\mathbf{x}_{k}) > 0. \end{cases}
$$
::: ^cauchy-point

::: lemma
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$, $\Delta_{k} > 0$, and $c \in (0, 1]$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $\mathbf{A}_{k}$ is symmetric, and $\nabla f(\mathbf{x}_{k}) \neq 0$. Set $m_{k}$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]] and $\bar{\mathbf{p}}_{k}$ as the [[#^cauchy-point|Definition 3 (Cauchy Point)]]. If $\lVert \mathbf{p}_{k}\rVert_{2} \leq \Delta_{k}$ and $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq c[m_{k}(0) - m_{k}(\bar{\mathbf{p}}_{k})]$, then $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq \frac{c}{2}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}\min\{\Delta_{k}, \frac{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{A}_{k}\rVert_{2}}\}$.
::: ^cauchy-decrease

*Proof.*
Set $\alpha := \min\{\Delta_{k}, \frac{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}}{\lVert \mathbf{A}_{k}\rVert_{2}}\}$. Since $\alpha \leq \Delta_{k}$, $\bar{\mathbf{p}}_{k}$ minimizes $m_{k}$ along $-\nabla f(\mathbf{x}_{k})$ within the ball, and $\alpha\lVert \mathbf{A}_{k}\rVert_{2} \leq \lVert \nabla f(\mathbf{x}_{k})\rVert_{2}$,
$$
\begin{aligned}
m_{k}(0) - m_{k}(\bar{\mathbf{p}}_{k}) &\geq m_{k}(0) - m_{k}(-\alpha\frac{\nabla f(\mathbf{x}_{k})}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}}) \\
&= \alpha\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} - \frac{\alpha^{2}}{2}\frac{\nabla f(\mathbf{x}_{k})^{T} \mathbf{A}_{k} \nabla f(\mathbf{x}_{k})}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}} \\
&\geq \alpha\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} - \frac{\alpha^{2}}{2}\lVert \mathbf{A}_{k}\rVert_{2} \\
&\geq \frac{\alpha}{2}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}.
\end{aligned}
$$
Multiplying by $c$ and using $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq c[m_{k}(0) - m_{k}(\bar{\mathbf{p}}_{k})]$ gives the bound.

::: definition:Dogleg Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathbb{R}^{n}$, $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$, and $\Delta_{k} > 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $\mathbf{A}_{k}$ is symmetric, $\mathbf{A}_{k} \succ 0$, and $\nabla f(\mathbf{x}_{k}) \neq 0$. Set $\mathbf{u}_{k} := -\frac{\nabla f(\mathbf{x}_{k})^{T}\nabla f(\mathbf{x}_{k})}{\nabla f(\mathbf{x}_{k})^{T} \mathbf{A}_{k} \nabla f(\mathbf{x}_{k})}\nabla f(\mathbf{x}_{k})$ and $\mathbf{v}_{k} := -\mathbf{A}_{k}^{-1} \nabla f(\mathbf{x}_{k})$. The dogleg method chooses $\mathbf{p}_{k} = \mathbf{v}_{k}$ if $\lVert \mathbf{v}_{k}\rVert_{2} \leq \Delta_{k}$, and otherwise the point where the polygonal path from $0$ through $\mathbf{u}_{k}$ to $\mathbf{v}_{k}$ meets $\lVert \mathbf{p}\rVert_{2} = \Delta_{k}$.
:::

::: definition:Truncated Conjugate Gradient Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k} \in \mathbb{R}^{n}$, $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$, and $\Delta_{k} > 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\mathbf{A}_{k}$ is symmetric. The truncated conjugate gradient method applies [[Conjugate Gradient Method#^conjugate-gradient-method|Definition 7 (Conjugate Gradient Method)]] to $\mathbf{A}_{k} \mathbf{p} = -\nabla f(\mathbf{x}_{k})$ from $0$ until the residual is small, a search direction $\mathbf{d}$ has $\mathbf{d}^{T} \mathbf{A}_{k} \mathbf{d} \leq 0$, or the next iterate leaves $\lVert \mathbf{p}\rVert_{2} \leq \Delta_{k}$. In the last two cases, it returns the point where the current search ray meets $\lVert \mathbf{p}\rVert_{2} = \Delta_{k}$.
:::

::: theorem:Global Convergence of Trust-Region Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, $\hat{\Delta} > 0$, $\Delta_{0} \in (0, \hat{\Delta})$, $\eta \in (0, \frac{1}{4})$, $c \in (0, 1]$, and $L, \beta > 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $f$ is bounded below on $\{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$, $\nabla f$ is Lipschitz continuous with constant $L$ on an open set containing every point within distance $\hat{\Delta}$ of this set, and $\lVert \mathbf{A}_{k}\rVert_{2} \leq \beta$ for any $k$. Set $\{\mathbf{x}_{k}\}$ as the iterates of [[#^trust-region-method|Definition 2 (Trust-Region Method)]] with $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq c[m_{k}(0) - m_{k}(\bar{\mathbf{p}}_{k})]$ for any $k$, where $\bar{\mathbf{p}}_{k}$ is the [[#^cauchy-point|Definition 3 (Cauchy Point)]]. Either the method stops at $\mathbf{x}_{k}$ with $\nabla f(\mathbf{x}_{k}) = 0$, or $\underset{k \to \infty}{\lim}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} = 0$.
:::

*Proof.*
Assume the method does not stop. Each accepted step has $\rho_{k} > \eta > 0$, so $f(\mathbf{x}_{k + 1}) < f(\mathbf{x}_{k})$, and every $\mathbf{x}_{k}$ lies in $\{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$. Taylor's theorem gives
$$
\begin{aligned}
\lvert f(\mathbf{x}_{k} + \mathbf{p}_{k}) - m_{k}(\mathbf{p}_{k})\rvert &= \lvert \int_{0}^{1}[\nabla f(\mathbf{x}_{k} + t \mathbf{p}_{k}) - \nabla f(\mathbf{x}_{k})]^{T} \mathbf{p}_{k} dt - \frac{1}{2} \mathbf{p}_{k}^{T} \mathbf{A}_{k} \mathbf{p}_{k}\rvert \\
&\leq \int_{0}^{1}Lt\lVert \mathbf{p}_{k}\rVert_{2}^{2} dt + \frac{\beta}{2}\lVert \mathbf{p}_{k}\rVert_{2}^{2} \\
&\leq \frac{L + \beta}{2}\Delta_{k}^{2}.
\end{aligned}
$$
Let $\varepsilon > 0$. If $\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} \geq \varepsilon$, [[#^cauchy-decrease|Lemma 4]] and $\lVert \mathbf{A}_{k}\rVert_{2} \leq \beta$ give
$$
m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq \frac{c}{2}\varepsilon\min\{\Delta_{k}, \frac{\varepsilon}{\beta}\}.
$$
If moreover $\Delta_{k} \leq \frac{\varepsilon}{\beta}$, then $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq \frac{c}{2}\varepsilon\Delta_{k}$ and
$$
\lvert 1 - \rho_{k}\rvert = \frac{\lvert f(\mathbf{x}_{k} + \mathbf{p}_{k}) - m_{k}(\mathbf{p}_{k})\rvert}{m_{k}(0) - m_{k}(\mathbf{p}_{k})} \leq \frac{L + \beta}{c\varepsilon}\Delta_{k}.
$$
First suppose $\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} \geq \varepsilon$ for any $k$, and set $\delta := \min\{\frac{\varepsilon}{\beta}, \frac{c\varepsilon}{4(L + \beta)}\}$. If $\Delta_{k} \leq \delta$, then $\rho_{k} \geq \frac{3}{4}$, so $\Delta_{k + 1} \geq \Delta_{k}$. If $\Delta_{k} > \delta$, then $\Delta_{k + 1} \geq \frac{1}{4}\Delta_{k} > \frac{\delta}{4}$. By induction, $\Delta_{k} \geq \min\{\Delta_{0}, \frac{\delta}{4}\}$ for any $k$. The radius shrinks exactly when $\rho_{k} < \frac{1}{4}$, so $\rho_{k} \geq \frac{1}{4} > \eta$ for infinitely many $k$, and each such step is accepted with
$$
f(\mathbf{x}_{k}) - f(\mathbf{x}_{k + 1}) \geq \eta[m_{k}(0) - m_{k}(\mathbf{p}_{k})] \geq \frac{\eta c}{2}\varepsilon\min\{\Delta_{0}, \frac{\delta}{4}, \frac{\varepsilon}{\beta}\} > 0.
$$
This contradicts that $f$ is bounded below, so $\underset{k \to \infty}{\liminf}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} = 0$.
Now suppose $\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} \geq 2\varepsilon$ for infinitely many $k$. Let $l > k$ be the first index with $\lVert \nabla f(\mathbf{x}_{l})\rVert_{2} < \varepsilon$. Then $\lVert \nabla f(\mathbf{x}_{i})\rVert_{2} \geq \varepsilon$ for $k \leq i < l$, and with $\mathcal{A}$ the set of accepted steps $i \in [k, l)$,
$$
\varepsilon \leq \lVert \nabla f(\mathbf{x}_{k})\rVert_{2} - \lVert \nabla f(\mathbf{x}_{l})\rVert_{2} \leq L\lVert \mathbf{x}_{k} - \mathbf{x}_{l}\rVert_{2} \leq L\sum_{i \in \mathcal{A}}\lVert \mathbf{p}_{i}\rVert_{2} \leq L\sum_{i \in \mathcal{A}}\Delta_{i}.
$$
Summing the decrease over $\mathcal{A}$ gives
$$
f(\mathbf{x}_{k}) - f(\mathbf{x}_{l}) \geq \frac{\eta c}{2}\varepsilon\sum_{i \in \mathcal{A}}\min\{\Delta_{i}, \frac{\varepsilon}{\beta}\} \geq \frac{\eta c}{2}\varepsilon\min\{\frac{\varepsilon}{L}, \frac{\varepsilon}{\beta}\},
$$
since either some $\Delta_{i} > \frac{\varepsilon}{\beta}$ or $\sum_{i \in \mathcal{A}}\Delta_{i} \geq \frac{\varepsilon}{L}$. But $\{f(\mathbf{x}_{k})\}$ is nonincreasing and bounded below, so it converges and $f(\mathbf{x}_{k}) - f(\mathbf{x}_{l}) \to 0$ along these $k$, a contradiction. Since $\varepsilon$ is arbitrary, $\underset{k \to \infty}{\lim}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} = 0$.

::: definition:Trust-Region Newton Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\bar{c} \in (0, 1]$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. The trust-region Newton method is [[#^trust-region-method|Definition 2 (Trust-Region Method)]] with $\mathbf{A}_{k} = \nabla^{2} f(\mathbf{x}_{k})$ and $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq \bar{c}[m_{k}(0) - \underset{\lVert \mathbf{p}\rVert_{2} \leq \Delta_{k}}{\min}m_{k}(\mathbf{p})]$.
:::

::: remark
Near a local minimizer $\mathbf{x}_{*}$ with $\nabla^{2} f(\mathbf{x}_{*}) \succ 0$, $f(\mathbf{x}_{k} + \mathbf{p}_{k}) - m_{k}(\mathbf{p}_{k}) = o(\lVert \mathbf{p}_{k}\rVert_{2}^{2})$ and $m_{k}(0) - m_{k}(\mathbf{p}_{k}) \geq a\lVert \mathbf{p}_{k}\rVert_{2}^{2}$ for some $a > 0$, so
$$
\lvert 1 - \rho_{k}\rvert = \frac{\lvert f(\mathbf{x}_{k} + \mathbf{p}_{k}) - m_{k}(\mathbf{p}_{k})\rvert}{m_{k}(0) - m_{k}(\mathbf{p}_{k})} \leq \frac{\lvert f(\mathbf{x}_{k} + \mathbf{p}_{k}) - m_{k}(\mathbf{p}_{k})\rvert}{a\lVert \mathbf{p}_{k}\rVert_{2}^{2}} \to 0.
$$
The radius then stops shrinking while the Newton step $-\nabla^{2} f(\mathbf{x}_{k})^{-1}\nabla f(\mathbf{x}_{k}) \to 0$, so the step eventually lies inside the ball and the method becomes [[Newton's Method#^newtons-method|Definition 1 (Newton's Method)]].
:::
