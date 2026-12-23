::: definition:Lipschitz Continuity
Let $S \subseteq \mathcal{E}$, $f : S \to \mathcal{Y}$, and $L \geq 0$. $f$ is $L$-Lipschitz continuous on $S$ if for any $\mathbf{x}, \mathbf{y} \in S$, $\lVert f(\mathbf{x}) - f(\mathbf{y})\rVert \leq L\lVert \mathbf{x} - \mathbf{y}\rVert$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $U \subseteq \mathcal{E}$. Assume $f$ is proper and convex, and $U \subseteq \operatorname{dom} f$ is open.
$$
\underset{\mathbf{x}, \mathbf{y} \in U, \mathbf{x} \neq \mathbf{y}}{\sup}\frac{\lvert f(\mathbf{x}) - f(\mathbf{y})\rvert}{\lVert \mathbf{x} - \mathbf{y}\rVert} = \underset{\mathbf{x} \in U, \mathbf{v} \in \partial f(\mathbf{x})}{\sup}\lVert \mathbf{v}\rVert.
$$
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $f$ is proper, closed, and convex. $f$ is $L$-Lipschitz continuous on $\mathcal{E}$ iff $\operatorname{dom} f^{*} \subseteq \{\mathbf{v} \in \mathcal{E} : \lVert \mathbf{v}\rVert \leq L\}$.
:::

::: theorem:Lipschitz Continuity on Compact Subsets of the Relative Interior
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $K \subseteq \operatorname{ri}(\operatorname{dom} f)$. Assume $f$ is proper and convex, and $K$ is compact. There exists $L_{K} \geq 0$ s.t. $f$ is $L_{K}$-Lipschitz continuous on $K$.
:::

::: definition:L-Smoothness
Let $f : \mathcal{E} \to \mathbb{R}$, and $L > 0$. Assume $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$. $f$ is $L$-smooth if for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$, $\lVert \nabla f(\mathbf{x}) - \nabla f(\mathbf{y})\rVert \leq L\lVert \mathbf{x} - \mathbf{y}\rVert$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. Assume $f$ is convex. $f$ is $L$-smooth iff for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{y}) \leq f(\mathbf{x}) + \langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle + \frac{L}{2}\lVert \mathbf{y} - \mathbf{x}\rVert^{2}$.
::: ^l-smooth-convex-upper-bound

::: remark
If $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, [[#^l-smooth-convex-upper-bound|Proposition 7]] becomes: $f$ is $L$-smooth iff $f(\mathbf{y}) \leq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x}\rangle + \frac{L}{2}\lVert \mathbf{y} - \mathbf{x}\rVert^{2}$ for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. Assume $f \in \mathcal{C}^{2}(\mathcal{E}, \mathbb{R})$. $f$ is $L$-smooth iff for any $\mathbf{x} \in \mathcal{E}$, $-L \mathbf{I} \preceq \nabla^{2} f(\mathbf{x}) \preceq L \mathbf{I}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$, and $\mathbf{x}_{*} \in \mathcal{E}$. Assume $f$ is $L$-smooth and $\mathbf{x}_{*}$ is a global minimizer of $f$. For any $\mathbf{x} \in \mathcal{E}$, $f(\mathbf{x}) - f(\mathbf{x}_{*}) \leq \frac{L}{2}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert^{2}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$, and $\mathbf{x}_{*} \in \mathcal{E}$. Assume $f$ is $L$-smooth and $\mathbf{x}_{*}$ is a global minimizer of $f$. For any $\mathbf{x} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{x}) - f(\mathbf{x}_{*}) \geq \frac{\lVert \mathbf{v}\rVert^{2}}{2L}$.
::: ^l-smooth-subgradient-bound

::: remark
If $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, [[#^l-smooth-subgradient-bound|Proposition 10]] becomes $f(\mathbf{x}) - f(\mathbf{x}_{*}) \geq \frac{\lVert \nabla f(\mathbf{x})\rVert^{2}}{2L}$ for any $\mathbf{x} \in \mathcal{E}$.
:::

::: definition:Lipschitz Continuous Hessian
Let $f : \mathcal{E} \to \mathbb{R}$, and $M > 0$. Assume $f \in \mathcal{C}^{2}(\mathcal{E}, \mathbb{R})$. The Hessian of $f$ is Lipschitz continuous with constant $M$ if for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$, $\lVert \nabla^{2} f(\mathbf{x}) - \nabla^{2} f(\mathbf{y})\rVert \leq M\lVert \mathbf{x} - \mathbf{y}\rVert$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. Assume $f \in \mathcal{C}^{2}(\mathcal{E}, \mathbb{R})$ and the Hessian of $f$ is Lipschitz continuous with constant $M$. For any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$,
$$
f(\mathbf{y}) \leq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x}\rangle + \frac{1}{2}\langle \nabla^{2} f(\mathbf{x})(\mathbf{y} - \mathbf{x}), \mathbf{y} - \mathbf{x}\rangle + \frac{M}{6}\lVert \mathbf{y} - \mathbf{x}\rVert^{3}.
$$
::: ^lipschitz-hessian-cubic-bound
