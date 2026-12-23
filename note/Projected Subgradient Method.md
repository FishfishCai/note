::: definition:Projected Subgradient Method
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, closed, and convex, and $f$ is convex. The projected subgradient method generates the iterates $\mathbf{x}_{k + 1} = \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha_{k} \mathbf{g}_{k})$ with $\mathbf{g}_{k} \in \partial f(\mathbf{x}_{k})$, and outputs $\bar{\mathbf{x}}_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k} \mathbf{x}_{k}$ with $A_{T} := \sum_{k = 0}^{T - 1}\alpha_{k}$, computed online by $\bar{\mathbf{x}}_{1} = \mathbf{x}_{0}$ and $\bar{\mathbf{x}}_{T + 1} = \frac{A_{T}}{A_{T + 1}} \bar{\mathbf{x}}_{T} + \frac{\alpha_{T}}{A_{T + 1}} \mathbf{x}_{T}$.
:::

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is convex and $L$-Lipschitz continuous, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha_{k} \mathbf{g}_{k})$ with $\alpha_{k} > 0$ and $\mathbf{g}_{k} \in \partial f(\mathbf{x}_{k})$, $A_{T} := \sum_{k = 0}^{T - 1}\alpha_{k}$, and $\bar{\mathbf{x}}_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k} \mathbf{x}_{k}$. For any integer $T \geq 1$, $f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*}) \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + L^{2}\sum_{k = 0}^{T - 1}\alpha_{k}^{2}}{2A_{T}}$.
::: ^subgradient-convergence

*Proof.*
[[Projection and Separation#^projection-onto-a-closed-convex-set|Theorem 4 (Projection onto a Closed Convex Set)]] with comparison point $\mathbf{x}_{*}$ gives
$$
\begin{aligned}
\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} &\leq \lVert \mathbf{x}_{k} - \alpha_{k} \mathbf{g}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} \\
&= \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - 2\alpha_{k} \mathbf{g}_{k}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) + \alpha_{k}^{2}\lVert \mathbf{g}_{k}\rVert_{2}^{2}.
\end{aligned}
$$
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives
$$
f(\mathbf{x}_{*}) \geq f(\mathbf{x}_{k}) + \mathbf{g}_{k}^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}).
$$
Multiplying it by $\alpha_{k}$ and combining it with the inequality above and $\lVert \mathbf{g}_{k}\rVert_{2} \leq L$ from Lipschitz continuity give
$$
\begin{aligned}
\alpha_{k}(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) &\leq \alpha_{k} \mathbf{g}_{k}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) \\
&\leq \frac{1}{2}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}) + \frac{\alpha_{k}^{2}}{2}\lVert \mathbf{g}_{k}\rVert_{2}^{2} \\
&\leq \frac{1}{2}(\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - \lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}) + \frac{L^{2}}{2}\alpha_{k}^{2}.
\end{aligned}
$$
By convexity, summing over $0, \ldots, T - 1$ gives
$$
A_{T}(f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*})) \leq \sum_{k = 0}^{T - 1}\alpha_{k}(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) \leq \frac{1}{2}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + \frac{L^{2}}{2}\sum_{k = 0}^{T - 1}\alpha_{k}^{2}.
$$

::: remark
Assume the hypotheses of [[#^subgradient-convergence|Proposition 2]] and $\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2} \leq R$. If $\alpha_{k} = \frac{R}{LT^{\frac{1}{2}}}$ for $0 \leq k \leq T - 1$, then $f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*}) \leq \frac{LR}{T^{\frac{1}{2}}}$. In particular, for any $\varepsilon > 0$, $f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*}) \leq \varepsilon$ if $T \geq \frac{L^{2}R^{2}}{\varepsilon^{2}}$.
:::

::: remark
Assume the hypotheses of [[#^subgradient-convergence|Proposition 2]] and $\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2} \leq R$. If $\alpha_{k} = \frac{R}{L(k + 1)^{\frac{1}{2}}}$ for $k \geq 0$, then $A_{T} \geq \frac{RT^{\frac{1}{2}}}{L}$ and $\sum_{k = 0}^{T - 1}\alpha_{k}^{2} \leq \frac{R^{2}}{L^{2}}(1 + \log T)$ for any integer $T \geq 1$. Substituting them into [[#^subgradient-convergence|Proposition 2]] gives $f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*}) \leq \frac{LR(2 + \log T)}{2T^{\frac{1}{2}}}$.
:::

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, closed, and convex, $f$ is convex and $L$-Lipschitz continuous, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $\mathbf{x}_{k + 1} := \operatorname{proj}_{\mathcal{X}}(\mathbf{x}_{k} - \alpha_{k} \mathbf{g}_{k})$ with $\alpha_{k} > 0$ and $\mathbf{g}_{k} \in \partial f(\mathbf{x}_{k})$, $A_{T} := \sum_{k = 0}^{T - 1}\alpha_{k}$, $\bar{\mathbf{x}}_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k} \mathbf{x}_{k}$, $U_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k}f(\mathbf{x}_{k})$, and $B_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k}(f(\mathbf{x}_{k}) + \mathbf{g}_{k}^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}))$. For any integer $T \geq 1$, $B_{T} \leq f(\mathbf{x}_{*}) \leq f(\bar{\mathbf{x}}_{T}) \leq U_{T}$ and $U_{T} - B_{T} \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + L^{2}\sum_{k = 0}^{T - 1}\alpha_{k}^{2}}{2A_{T}}$.
:::

*Proof.*
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives $B_{T} \leq f(\mathbf{x}_{*})$, $\bar{\mathbf{x}}_{T} \in \mathcal{X}$ gives $f(\mathbf{x}_{*}) \leq f(\bar{\mathbf{x}}_{T})$, and convexity gives $f(\bar{\mathbf{x}}_{T}) \leq U_{T}$. Summing the bound on $\alpha_{k} \mathbf{g}_{k}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*})$ in the proof of [[#^subgradient-convergence|Proposition 2]] bounds $A_{T}(U_{T} - B_{T}) = \sum_{k = 0}^{T - 1}\alpha_{k} \mathbf{g}_{k}^{T}(\mathbf{x}_{k} - \mathbf{x}_{*})$.
