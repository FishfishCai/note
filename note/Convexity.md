::: definition:Effective Domain
Let $f : \mathcal{E} \to \mathbb{R} \cup \{-\infty, \infty\}$. Set $\bar{\mathbb{R}} := \mathbb{R} \cup \{-\infty, \infty\}$. The effective domain of $f$ is $\operatorname{dom} f := \{\mathbf{x} \in \mathcal{E} : f(\mathbf{x}) < \infty\}$.
:::

::: definition:Epigraph
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The epigraph of $f$ is $\operatorname{epi} f := \{(\mathbf{x}, r) \in \mathcal{E} \times \mathbb{R} : f(\mathbf{x}) \leq r\}$.
:::

::: definition:Proper Function
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The function $f$ is proper if $\operatorname{dom} f \neq \emptyset$, and for any $\mathbf{x} \in \mathcal{E}$, $f(\mathbf{x}) > -\infty$.
:::

::: definition:Convex Function
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The function $f$ is convex if $\operatorname{epi} f$ is convex.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is proper. The function $f$ is convex iff for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$ and $t \in [0, 1]$, $f(t \mathbf{x} + (1 - t) \mathbf{y}) \leq t f(\mathbf{x}) + (1 - t)f(\mathbf{y})$, with $0 \cdot \infty = 0$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. $f$ is convex iff for any $\mathbf{x} \in \mathcal{E}$, there exists $\mathbf{v} \in \partial f(\mathbf{x})$ s.t. for any $\mathbf{y} \in \mathcal{E}$, $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle$.
::: ^convex-first-order

::: remark
If $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, [[#^convex-first-order|Proposition 6]] becomes: $f$ is convex iff $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x}\rangle$ for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. Assume $f \in \mathcal{C}^{2}(\mathcal{E}, \mathbb{R})$. $f$ is convex iff for any $\mathbf{x} \in \mathcal{E}$, $\nabla^{2} f(\mathbf{x}) \succeq 0$.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is convex. $\operatorname{dom} f$ is convex.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is convex. For any $\alpha \in \mathbb{R}$, the sublevel set $\{\mathbf{x} \in \mathcal{E} : f(\mathbf{x}) \leq \alpha\}$ is convex.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is convex. The set of global minimizers of $f$ is convex.
:::

::: definition:Quasiconvex Function
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The function $f$ is quasiconvex if for any $\alpha \in \mathbb{R}$, $\{\mathbf{x} \in \mathcal{E} : f(\mathbf{x}) \leq \alpha\}$ is convex.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. If $f$ is convex, then $f$ is quasiconvex. The converse does not hold in general.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is convex. If there exists $\bar{\mathbf{x}} \in \operatorname{ri}(\operatorname{dom} f)$ s.t. $f(\bar{\mathbf{x}}) > -\infty$, then $f$ is proper.
:::
