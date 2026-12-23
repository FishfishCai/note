::: definition:Descent Direction
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x} \in \mathbb{R}^{n}$ and $\mathbf{p} \in \mathbb{R}^{n}$. $\mathbf{p}$ is a descent direction for $f$ at $\mathbf{x}$ if for any $t > 0$ sufficiently small, $f(\mathbf{x} + t \mathbf{p}) < f(\mathbf{x})$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x} \in \mathbb{R}^{n}$ and $\mathbf{p} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. If $\mathbf{p}^{T} \nabla f(\mathbf{x}) < 0$, then $\mathbf{p}$ is a descent direction for $f$ at $\mathbf{x}$.
:::

::: definition:Sufficient Decrease Property
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\{\mathbf{x}_{k}\}$ be a sequence in $\mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The sequence has the sufficient decrease property with constant $\beta > 0$ if $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \frac{\beta}{2}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\bar{f} \in \mathbb{R}$, and $\{\mathbf{x}_{k}\}$ be a sequence in $\mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $f(\mathbf{x}) \geq \bar{f}$ for any $\mathbf{x} \in \mathbb{R}^{n}$, and $\{\mathbf{x}_{k}\}$ has the sufficient decrease property with constant $\beta$. $\underset{0 \leq k \leq T - 1}{\min}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} \leq (\frac{2(f(\mathbf{x}_{0}) - \bar{f})}{\beta T})^{\frac{1}{2}}$ and $\underset{k \to \infty}{\lim}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} = 0$. In particular, for any $\varepsilon > 0$ and integer $T \geq \max\{1, \frac{2(f(\mathbf{x}_{0}) - \bar{f})}{\beta\varepsilon^{2}}\}$, $\underset{0 \leq k \leq T - 1}{\min}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} \leq \varepsilon$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*} \in \mathbb{R}^{n}$, and $\{\mathbf{x}_{k}\}$ be a sequence in $\mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ is convex, $\mathbf{x}_{*}$ is its global minimizer, $\{\mathbf{x}_{k}\}$ has the sufficient decrease property with constant $\beta$, and $R_{0} := \underset{f(\mathbf{x}) \leq f(\mathbf{x}_{0})}{\sup}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert_{2} > 0$. For any $T \geq 1$, $f(\mathbf{x}_{T}) - f(\mathbf{x}_{*}) \leq \frac{2R_{0}^{2}}{\beta T}$. In particular, for any $\varepsilon > 0$ and integer $T \geq \frac{2R_{0}^{2}}{\beta\varepsilon}$, $f(\mathbf{x}_{T}) - f(\mathbf{x}_{*}) \leq \varepsilon$.
::: ^sufficient-decrease-convex-rate

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*} \in \mathbb{R}^{n}$, and $\{\mathbf{x}_{k}\}$ be a sequence in $\mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ is strongly convex with modulus $m$, $\mathbf{x}_{*}$ is its global minimizer, $\{\mathbf{x}_{k}\}$ has the sufficient decrease property with constant $\beta$, and $m\beta \leq 1$. $f(\mathbf{x}_{T}) - f(\mathbf{x}_{*}) \leq (1 - m\beta)^{T}(f(\mathbf{x}_{0}) - f(\mathbf{x}_{*}))$. In particular, for any $\varepsilon > 0$ and integer $T \geq \frac{1}{m\beta}\log\frac{f(\mathbf{x}_{0}) - f(\mathbf{x}_{*})}{\varepsilon}$, $f(\mathbf{x}_{T}) - f(\mathbf{x}_{*}) \leq \varepsilon$.
::: ^sufficient-decrease-strongly-convex-rate

::: remark
The same bound of [[#^sufficient-decrease-strongly-convex-rate|Proposition 6]] holds under the Polyak-Łojasiewicz condition.
:::

::: definition:Line-Search Direction Conditions
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, and $\varepsilon, \gamma_{1}, \gamma_{2} > 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. $\mathbf{p}_{k}$ satisfies the line-search direction conditions if $\nabla f(\mathbf{x}_{k}) \neq 0$, $\mathbf{p}_{k} \neq 0$, $\varepsilon \leq \frac{-\mathbf{p}_{k}^{T} \nabla f(\mathbf{x}_{k})}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}\lVert \mathbf{p}_{k}\rVert_{2}}$, and $\gamma_{1} \leq \frac{\lVert \mathbf{p}_{k}\rVert_{2}}{\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}} \leq \gamma_{2}$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, and $\alpha > 0$. Assume $f$ is $L$-smooth and $\mathbf{p}_{k}$ satisfies the line-search direction conditions with constants $\varepsilon, \gamma_{1}, \gamma_{2}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} + \alpha \mathbf{p}_{k}$. $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \alpha(\varepsilon - \frac{L\alpha\gamma_{2}}{2})\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}\lVert \mathbf{p}_{k}\rVert_{2}$. If $0 < \alpha < \frac{2\varepsilon}{L\gamma_{2}}$, then $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \alpha\gamma_{1}(\varepsilon - \frac{L\alpha\gamma_{2}}{2})\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$. The sequence has the sufficient decrease property with constant $\beta = 2\alpha\gamma_{1}(\varepsilon - \frac{L\alpha\gamma_{2}}{2})$.
:::

::: definition:Fixed Steplength
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth and $\mathbf{p}_{k}$ satisfies the line-search direction conditions with constants $\varepsilon, \gamma_{1}, \gamma_{2}$. Fixed-steplength line search chooses $\alpha_{k} = \frac{\varepsilon}{L\gamma_{2}}$.
:::

::: definition:Exact Line Search
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$. Assume the minimum along the ray is attained at a positive steplength. Exact line search chooses $\alpha_{k} \in \underset{\alpha > 0}{\operatorname{argmin}}f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k})$.
:::

::: definition:Armijo Line Search
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, $\bar{\alpha} > 0$, $\rho \in (0, 1)$, and $c_{1} \in (0, 1)$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} < 0$. Armijo line search chooses $\alpha_{k}$ as the first value in $\bar{\alpha}, \rho\bar{\alpha}, \rho^{2}\bar{\alpha}, \ldots$ satisfying $f(\mathbf{x}_{k} + \alpha_{k} \mathbf{p}_{k}) \leq f(\mathbf{x}_{k}) + c_{1}\alpha_{k}\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}$.
::: ^armijo-line-search

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$. Assume $f$ is $L$-smooth, $\mathbf{p}_{k}$ satisfies the line-search direction conditions with constants $\varepsilon, \gamma_{1}, \gamma_{2}$, and $\alpha_{k}$ is chosen by Armijo line search with parameters $\bar{\alpha}, \rho, c_{1}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} + \alpha_{k} \mathbf{p}_{k}$. If $\alpha_{k} = \bar{\alpha}$, then $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - c_{1}\bar{\alpha}\varepsilon\gamma_{1}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$. Otherwise $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \frac{2\rho c_{1}(1 - c_{1})\varepsilon^{2}}{L}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$. The sequence has the sufficient decrease property with constant $\beta = 2\min\{c_{1}\bar{\alpha}\varepsilon\gamma_{1}, \frac{2\rho c_{1}(1 - c_{1})\varepsilon^{2}}{L}\}$.
:::

::: definition:Weak Wolfe Conditions
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, $\alpha > 0$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} < 0$. $\alpha$ satisfies the weak Wolfe conditions if $f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k}) \leq f(\mathbf{x}_{k}) + c_{1}\alpha\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}$ and $\nabla f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k})^{T} \mathbf{p}_{k} \geq c_{2}\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}$.
::: ^weak-wolfe-conditions

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, and $\alpha_{k} > 0$. Assume $f$ is $L$-smooth, $\mathbf{p}_{k}$ satisfies the line-search direction conditions with constants $\varepsilon, \gamma_{1}, \gamma_{2}$, and $\alpha_{k}$ satisfies the weak Wolfe conditions with constants $c_{1}, c_{2}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} + \alpha_{k} \mathbf{p}_{k}$. $f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) - \frac{c_{1}(1 - c_{2})\varepsilon^{2}}{L}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2}^{2}$. The sequence has the sufficient decrease property with constant $\beta = \frac{2c_{1}(1 - c_{2})\varepsilon^{2}}{L}$.
::: ^weak-wolfe-decrease

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} < 0$, and $f$ is bounded below along the ray $\mathbf{x}_{k} + \alpha \mathbf{p}_{k}$ for $\alpha > 0$. There exists an open interval in $(0, \infty)$ s.t. every $\alpha$ in it satisfies the weak Wolfe conditions.
:::

*Proof.*
Since $f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k}) = f(\mathbf{x}_{k}) + \alpha\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} + o(\alpha)$, $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} < 0$, and $c_{1} < 1$, the first condition holds strictly for small $\alpha > 0$, and since $f$ is bounded below along the ray, it fails for large $\alpha$. Let $\alpha_{1} > 0$ be the smallest $\alpha$ with equality in the first condition, so the first condition holds strictly on $(0, \alpha_{1})$. The mean value theorem gives $\alpha_{2} \in (0, \alpha_{1})$ s.t.
$$
\nabla f(\mathbf{x}_{k} + \alpha_{2} \mathbf{p}_{k})^{T} \mathbf{p}_{k} = \frac{f(\mathbf{x}_{k} + \alpha_{1} \mathbf{p}_{k}) - f(\mathbf{x}_{k})}{\alpha_{1}} = c_{1}\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} > c_{2}\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}.
$$
By continuity of $\nabla f$, both conditions hold on an open interval around $\alpha_{2}$.

::: definition:Strong Wolfe Conditions
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{k}, \mathbf{p}_{k} \in \mathbb{R}^{n}$, $\alpha > 0$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k} < 0$. $\alpha$ satisfies the strong Wolfe conditions if $f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k}) \leq f(\mathbf{x}_{k}) + c_{1}\alpha\nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}$ and $\lvert \nabla f(\mathbf{x}_{k} + \alpha \mathbf{p}_{k})^{T} \mathbf{p}_{k}\rvert \leq c_{2}\lvert \nabla f(\mathbf{x}_{k})^{T} \mathbf{p}_{k}\rvert$.
::: ^strong-wolfe-conditions

::: remark
A steplength satisfying the strong Wolfe conditions also satisfies the weak Wolfe conditions with the same constants, so [[#^weak-wolfe-decrease|Proposition 14]] gives the same sufficient decrease property with constant $\beta = \frac{2c_{1}(1 - c_{2})\varepsilon^{2}}{L}$.
:::
