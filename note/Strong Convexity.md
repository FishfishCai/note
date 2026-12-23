::: definition:Strong Convexity
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $m > 0$. $f$ is strongly convex with modulus $m$ if for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$ and $t \in [0, 1]$, $f((1 - t) \mathbf{x} + t \mathbf{y}) \leq (1 - t)f(\mathbf{x}) + t f(\mathbf{y}) - \frac{m}{2}t(1 - t)\lVert \mathbf{x} - \mathbf{y}\rVert^{2}$, with $0 \cdot \infty = 0$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. $f$ is strongly convex with modulus $m$ iff $f(\mathbf{x}) - \frac{m}{2}\lVert \mathbf{x}\rVert^{2}$ is convex.
:::

::: theorem:Strengthened Subgradient Inequality
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $f$ is proper, closed, and convex. $f$ is strongly convex with modulus $m$ iff for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle + \frac{m}{2}\lVert \mathbf{y} - \mathbf{x}\rVert^{2}$.
::: ^strengthened-subgradient-inequality

::: remark
If $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, [[#^strengthened-subgradient-inequality|Theorem 3 (Strengthened Subgradient Inequality)]] becomes: $f$ is strongly convex with modulus $m$ iff $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \nabla f(\mathbf{x}), \mathbf{y} - \mathbf{x}\rangle + \frac{m}{2}\lVert \mathbf{y} - \mathbf{x}\rVert^{2}$ for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R}$. Assume $f \in \mathcal{C}^{2}(\mathcal{E}, \mathbb{R})$. $f$ is strongly convex with modulus $m$ iff for any $\mathbf{x} \in \mathcal{E}$, $\nabla^{2} f(\mathbf{x}) \succeq m \mathbf{I}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $f$ is proper, closed, and strongly convex with modulus $m$. $f$ has a unique global minimizer.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x}_{*} \in \mathcal{E}$. Assume $f$ is proper and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is a global minimizer of $f$. For any $\mathbf{x} \in \mathcal{E}$, $f(\mathbf{x}) - f(\mathbf{x}_{*}) \geq \frac{m}{2}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert^{2}$.
:::

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x}_{*} \in \mathcal{E}$. Assume $f$ is proper and strongly convex with modulus $m$, and $\mathbf{x}_{*}$ is a global minimizer of $f$. For any $\mathbf{x} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{x}) - f(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{v}\rVert^{2}}{2m}$.
::: ^strong-convexity-subgradient-bound

::: remark
If $f \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, [[#^strong-convexity-subgradient-bound|Proposition 7]] becomes $f(\mathbf{x}) - f(\mathbf{x}_{*}) \leq \frac{\lVert \nabla f(\mathbf{x})\rVert^{2}}{2m}$ for any $\mathbf{x} \in \mathcal{E}$.
:::

::: definition:Polyak-Łojasiewicz Condition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x}_{*} \in \mathcal{E}$, and $m > 0$. Assume $\mathbf{x}_{*}$ is a global minimizer of $f$. $f$ satisfies the Polyak-Łojasiewicz condition with constant $m$ if for any $\mathbf{x} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{x}) - f(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{v}\rVert^{2}}{2m}$.
:::

::: remark
The Polyak-Łojasiewicz condition keeps only [[#^strong-convexity-subgradient-bound|Proposition 7]], so strong convexity implies it, but the converse fails.
:::
