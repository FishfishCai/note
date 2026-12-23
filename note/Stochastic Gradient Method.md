::: definition:Stochastic Gradient Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \times \Xi \to \mathbb{R}^{n}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $\alpha_{k} > 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ and $\mathbb{E}_{\xi}[g(\mathbf{x}, \xi)] = \nabla f(\mathbf{x})$ for any $\mathbf{x} \in \mathbb{R}^{n}$. The stochastic gradient method generates the iterates $\mathbf{x}_{k + 1} = \mathbf{x}_{k} - \alpha_{k}g(\mathbf{x}_{k}, \xi_{k})$ with independent samples $\xi_{k} \in \Xi$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \times \Xi \to \mathbb{R}^{n}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, $\alpha_{k} > 0$ for $k \geq 0$, and $B \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ is convex, $\mathbf{x}_{*}$ is its global minimizer, $\mathbb{E}_{\xi}[g(\mathbf{x}, \xi)] = \nabla f(\mathbf{x})$, and $\mathbb{E}_{\xi}[\lVert g(\mathbf{x}, \xi)\rVert_{2}^{2}] \leq B^{2}$ for any $\mathbf{x} \in \mathbb{R}^{n}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \alpha_{k}g(\mathbf{x}_{k}, \xi_{k})$ with independent samples $\xi_{k} \in \Xi$, $A_{T} := \sum_{k = 0}^{T - 1}\alpha_{k}$, and $\bar{\mathbf{x}}_{T} := \frac{1}{A_{T}}\sum_{k = 0}^{T - 1}\alpha_{k} \mathbf{x}_{k}$. For any integer $T \geq 1$, $\mathbb{E}[f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*})] \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + B^{2}\sum_{k = 0}^{T - 1}\alpha_{k}^{2}}{2A_{T}}$.
::: ^stochastic-gradient-convergence

*Proof.*
With $\mathbf{g}_{k} := g(\mathbf{x}_{k}, \xi_{k})$ and $\mathcal{F}_{k} := \sigma(\xi_{0}, \ldots, \xi_{k - 1})$,
$$
\begin{aligned}
\mathbb{E}[\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} \mid \mathcal{F}_{k}] &= \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - 2\alpha_{k}\mathbb{E}[\mathbf{g}_{k} \mid \mathcal{F}_{k}]^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) + \alpha_{k}^{2}\mathbb{E}[\lVert \mathbf{g}_{k}\rVert_{2}^{2} \mid \mathcal{F}_{k}] \\
&\leq \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - 2\alpha_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) + \alpha_{k}^{2}B^{2}.
\end{aligned}
$$
Convexity gives
$$
f(\mathbf{x}_{*}) \geq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}).
$$
Rearranging the latter, taking total expectations, and substituting the former give
$$
\begin{aligned}
\mathbb{E}[f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})] &\leq \mathbb{E}[\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*})] \\
&\leq \frac{1}{2\alpha_{k}}(\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] - \mathbb{E}[\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}]) + \frac{\alpha_{k}B^{2}}{2}.
\end{aligned}
$$
Averaging it over $k = 0, \ldots, T - 1$ with weights $\frac{\alpha_{k}}{A_{T}}$ and using convexity give
$$
\mathbb{E}[f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*})] \leq \frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + B^{2}\sum_{k = 0}^{T - 1}\alpha_{k}^{2}}{2A_{T}}.
$$

::: remark
If $\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2} \leq D$ and $\alpha_{k} = \alpha$ for $0 \leq k \leq T - 1$, then [[#^stochastic-gradient-convergence|Proposition 2]] gives $\mathbb{E}[f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*})] \leq \frac{D^{2}}{2T\alpha} + \frac{\alpha B^{2}}{2}$, minimized at $\alpha = \frac{D}{BT^{\frac{1}{2}}}$ with value $\frac{BD}{T^{\frac{1}{2}}}$. In particular, $\mathbb{E}[f(\bar{\mathbf{x}}_{T}) - f(\mathbf{x}_{*})] \leq \varepsilon$ if $T \geq \frac{B^{2}D^{2}}{\varepsilon^{2}}$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $g : \mathbb{R}^{n} \times \Xi \to \mathbb{R}^{n}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, $\alpha_{k} > 0$ for $k \geq 0$, and $L_{g}, B \geq 0$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$ is strongly convex with modulus $m$, $\mathbf{x}_{*}$ is its global minimizer, $\mathbb{E}_{\xi}[g(\mathbf{x}, \xi)] = \nabla f(\mathbf{x})$, and $\mathbb{E}_{\xi}[\lVert g(\mathbf{x}, \xi)\rVert_{2}^{2}] \leq L_{g}^{2}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert_{2}^{2} + B^{2}$ for any $\mathbf{x} \in \mathbb{R}^{n}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} - \alpha_{k}g(\mathbf{x}_{k}, \xi_{k})$ with independent samples $\xi_{k} \in \Xi$. For any integer $k \geq 0$,
$$
\mathbb{E}[\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq (1 - 2m\alpha_{k} + L_{g}^{2}\alpha_{k}^{2})\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] + \alpha_{k}^{2}B^{2}.
$$
::: ^stochastic-gradient-strongly-convex-recursion

*Proof.*
With $\mathbf{g}_{k} := g(\mathbf{x}_{k}, \xi_{k})$ and $\mathcal{F}_{k} := \sigma(\xi_{0}, \ldots, \xi_{k - 1})$,
$$
\begin{aligned}
\mathbb{E}[\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2} \mid \mathcal{F}_{k}] &= \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - 2\alpha_{k}\mathbb{E}[\mathbf{g}_{k} \mid \mathcal{F}_{k}]^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) + \alpha_{k}^{2}\mathbb{E}[\lVert \mathbf{g}_{k}\rVert_{2}^{2} \mid \mathcal{F}_{k}] \\
&\leq (1 + L_{g}^{2}\alpha_{k}^{2})\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2} - 2\alpha_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) + \alpha_{k}^{2}B^{2}.
\end{aligned}
$$
Strong convexity gives
$$
\begin{aligned}
f(\mathbf{x}_{*}) &\geq f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}) + \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}, \\
f(\mathbf{x}_{k}) &\geq f(\mathbf{x}_{*}) + \frac{m}{2}\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}.
\end{aligned}
$$
Adding them gives $\nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{k} - \mathbf{x}_{*}) \geq m\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}$. Substituting it into the first inequality and taking total expectations give
$$
\mathbb{E}[\lVert \mathbf{x}_{k + 1} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq (1 - 2m\alpha_{k} + L_{g}^{2}\alpha_{k}^{2})\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] + \alpha_{k}^{2}B^{2}.
$$

::: remark
If $B = 0$ and $\alpha_{k} = \alpha \in (0, \frac{2m}{L_{g}^{2}})$, then [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq (1 - 2m\alpha + L_{g}^{2}\alpha^{2})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$, minimized at $\alpha = \frac{m}{L_{g}^{2}}$ with value $(1 - \frac{m^{2}}{L_{g}^{2}})^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}$. In particular, $\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq \varepsilon$ if $k \geq \frac{L_{g}^{2}}{m^{2}}\log\frac{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}}{\varepsilon}$.
:::

::: remark
If $B > 0$ and $\alpha_{k} = \alpha \in (0, \frac{2m}{L_{g}^{2}})$, then [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq q^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2} + \frac{\alpha B^{2}}{2m - \alpha L_{g}^{2}}$ with $q := 1 - 2m\alpha + L_{g}^{2}\alpha^{2} \in [0, 1)$, whose second term does not vanish as $k \to \infty$.
:::

::: remark
If $\alpha_{k} = \frac{1}{m(k + k_{0})}$ with $k_{0} \geq \max\{2, \frac{2L_{g}^{2}}{m^{2}}\}$, then induction with [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{2}^{2}] \leq \frac{Q}{k + k_{0}}$ with $Q := \max\{k_{0}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{2}^{2}, \frac{2B^{2}}{m^{2}}\}$. If $f$ is also $L$-smooth, then $\mathbb{E}[f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})] \leq \frac{LQ}{2(k + k_{0})}$.
:::
