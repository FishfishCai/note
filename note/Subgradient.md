::: definition:Fréchet Subgradient
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\mathbf{x} \in \mathcal{E}$. A vector $\mathbf{v} \in \mathcal{E}$ is a Fréchet subgradient of $f$ at $\mathbf{x}$ if $f(\mathbf{x}) \in \mathbb{R}$ and $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle + o(\lVert \mathbf{y} - \mathbf{x}\rVert)$ as $\mathbf{y} \to \mathbf{x}$.
:::

::: definition:Subdifferential
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\mathbf{x} \in \mathcal{E}$. The subdifferential $\partial f(\mathbf{x})$ of $f$ at $\mathbf{x}$ is the set of Fréchet subgradients of $f$ at $\mathbf{x}$.
:::

::: lemma:Global Subgradient Inequality
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, $\mathbf{x} \in \mathcal{E}$, and $\mathbf{v} \in \mathcal{E}$. Assume $f$ is convex and $f(\mathbf{x}) \in \mathbb{R}$. $\mathbf{v} \in \partial f(\mathbf{x})$ iff for any $\mathbf{y} \in \mathcal{E}$, $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle$.
::: ^global-subgradient-inequality

*Proof.*
With $\mathbf{x}_{t} := \mathbf{x} + t(\mathbf{y} - \mathbf{x})$ for $t \in (0, 1)$,
$$
\begin{aligned}
f(\mathbf{x}_{t}) &\leq (1 - t)f(\mathbf{x}) + tf(\mathbf{y}),\\
f(\mathbf{x}_{t}) &\geq f(\mathbf{x}) + t\langle \mathbf{v}, \mathbf{y} - \mathbf{x}\rangle + o(t\lVert \mathbf{y} - \mathbf{x}\rVert).
\end{aligned}
$$
Combine the two inequalities, divide by $t$, and let $t \downarrow 0$.

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x} \in \mathcal{E}$. If $f$ is differentiable at $\mathbf{x}$, then $\partial f(\mathbf{x}) = \{\nabla f(\mathbf{x})\}$.
::: ^differentiable-subdifferential

::: proposition
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x} \in \mathcal{E}$. Assume $f$ is proper and convex. If $\partial f(\mathbf{x})$ is a singleton, then $f$ is differentiable at $\mathbf{x}$.
::: ^singleton-subdifferential

::: remark
[[#^singleton-subdifferential|Proposition 5]] is the converse of [[#^differentiable-subdifferential|Proposition 4]], which requires $f$ to be proper and convex.
:::

::: proposition
Let $f_{i} : \mathcal{E}_{i} \to \mathbb{R} \cup \{\infty\}$ for $i \in \{1, \ldots, k\}$. Assume each $f_{i}$ is proper. Set $F(\mathbf{x}_{1}, \ldots, \mathbf{x}_{k}) := \sum_{i = 1}^{k} f_{i}(\mathbf{x}_{i})$. For any $\mathbf{x}_{i} \in \mathcal{E}_{i}$, $\partial F(\mathbf{x}_{1}, \ldots, \mathbf{x}_{k}) = \partial f_{1}(\mathbf{x}_{1}) \times \cdots \times \partial f_{k}(\mathbf{x}_{k})$.
:::

::: proposition
Let $f_{i} : \mathcal{E} \to \mathbb{R}$ for $i \in \{1, \ldots, k\}$. Assume each $f_{i}$ is convex and differentiable. Set $f(\mathbf{x}) := \underset{1 \leq i \leq k}{\max} f_{i}(\mathbf{x})$ and $I(\mathbf{x}) := \{i \in \{1, \ldots, k\} : f_{i}(\mathbf{x}) = f(\mathbf{x})\}$. For any $\mathbf{x} \in \mathcal{E}$, $\partial f(\mathbf{x}) = \operatorname{conv} \{\nabla f_{i}(\mathbf{x}) : i \in I(\mathbf{x})\}$.
:::

::: proposition
Let $f, g : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x} \in \mathcal{E}$. Assume $f$ and $g$ are proper. If $f$ is differentiable at $\mathbf{x}$, then $\partial(f + g)(\mathbf{x}) = \{\nabla f(\mathbf{x})\} + \partial g(\mathbf{x})$.
:::

::: theorem:Epigraph-Normal Characterization
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, $\mathbf{x} \in \mathcal{E}$, and $\mathbf{v} \in \mathcal{E}$. Assume $f(\mathbf{x}) \in \mathbb{R}$. $\mathbf{v} \in \partial f(\mathbf{x})$ iff $(\mathbf{v}, -1) \in N_{\operatorname{epi} f}((\mathbf{x}, f(\mathbf{x})))$.
::: ^epigraph-normal-characterization

::: theorem:Existence of Subgradients
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $f$ is proper and convex. For any $\mathbf{x} \in \operatorname{ri}(\operatorname{dom} f)$, $\partial f(\mathbf{x}) \neq \emptyset$.
:::

*Proof.*
First assume $\operatorname{int}(\operatorname{dom} f) \neq \emptyset$, and take $\mathbf{x} \in \operatorname{int}(\operatorname{dom} f)$. Since $(\mathbf{x}, f(\mathbf{x})) \notin \operatorname{int}(\operatorname{epi} f)$, [[Normal Cone#^normal-cone-of-an-interior-point|Lemma 12 (Normal Cone of an Interior Point)]] gives $(\mathbf{v}, \alpha) \in N_{\operatorname{epi} f}((\mathbf{x}, f(\mathbf{x}))) \setminus \{0\}$, where clearly $\alpha < 0$. Thus $(-\frac{\mathbf{v}}{\alpha}, -1) \in N_{\operatorname{epi} f}((\mathbf{x}, f(\mathbf{x})))$, so $-\frac{\mathbf{v}}{\alpha} \in \partial f(\mathbf{x})$ by [[#^epigraph-normal-characterization|Theorem 8 (Epigraph-Normal Characterization)]].
Now assume $\operatorname{int}(\operatorname{dom} f) = \emptyset$ and, without loss of generality, $0 \in \operatorname{dom} f$. Set $L := \operatorname{aff}(\operatorname{dom} f)$ and write $\mathcal{E} = L \times L^{\perp}$, which regroups a basis of $\mathcal{E}$ into bases of $L$ and $L^{\perp}$. Set $\hat{f}(\hat{\mathbf{y}}) := f(\hat{\mathbf{y}}, 0)$, the restriction of $f$ to $L$. For $\mathbf{x} = (\hat{\mathbf{x}}, 0) \in \operatorname{ri}(\operatorname{dom} f)$, we have $\hat{\mathbf{x}} \in \operatorname{int}(\operatorname{dom} \hat{f})$, so the first case applied to $\hat{f}$ gives $\mathbf{u} \in \partial \hat{f}(\hat{\mathbf{x}})$, i.e.,
$$
\hat{f}(\hat{\mathbf{y}}) \geq \hat{f}(\hat{\mathbf{x}}) + \langle \mathbf{u}, \hat{\mathbf{y}} - \hat{\mathbf{x}}\rangle \quad\text{for any } \hat{\mathbf{y}} \in L.
$$
Back in $\mathcal{E}$, this reads
$$
f(\hat{\mathbf{y}}, 0) \geq f(\hat{\mathbf{x}}, 0) + \langle (\mathbf{u}, 0), (\hat{\mathbf{y}}, 0) - (\hat{\mathbf{x}}, 0)\rangle \quad\text{for any } \hat{\mathbf{y}} \in L,
$$
while $f(\mathbf{y}) = \infty$ for $\mathbf{y} \notin L$. Hence the desired inequality $f(\mathbf{y}) \geq f(\mathbf{x}) + \langle (\mathbf{u}, 0), \mathbf{y} - \mathbf{x}\rangle$ holds for any $\mathbf{y} \in \mathcal{E}$, and $(\mathbf{u}, 0) \in \partial f(\mathbf{x})$ by [[#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]].

::: lemma:Necessary Condition for Local Optimality
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\mathbf{x} \in \mathcal{E}$. Assume $f(\mathbf{x}) \in \mathbb{R}$. If $\mathbf{x}$ is a local minimizer of $f$, then $0 \in \partial f(\mathbf{x})$.
:::

::: corollary:Global Optimality of Convex Functions
Let $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$, and $\mathbf{x} \in \mathcal{E}$. Assume $f$ is proper and convex. $\mathbf{x} \in \underset{\mathbf{y} \in \mathcal{E}}{\operatorname{argmin}} f(\mathbf{y})$ iff $0 \in \partial f(\mathbf{x})$.
:::

::: theorem:Fenchel-Young Equality
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is proper. For any $\mathbf{x}, \mathbf{v} \in \mathcal{E}$, $f(\mathbf{x}) + f^{*}(\mathbf{v}) \geq \langle \mathbf{x}, \mathbf{v}\rangle$. For $\mathbf{x}, \mathbf{v} \in \mathcal{E}$, $f(\mathbf{x}) + f^{*}(\mathbf{v}) = \langle \mathbf{x}, \mathbf{v}\rangle$ iff $\mathbf{v} \in \partial f(\mathbf{x})$.
:::

::: corollary:Subdifferential Inversion
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\mathbf{x}, \mathbf{v} \in \mathcal{E}$. Assume $f$ is proper, closed, and convex. $\mathbf{v} \in \partial f(\mathbf{x})$ iff $\mathbf{x} \in \partial f^{*}(\mathbf{v})$.
:::

::: example
Let $Q \subseteq \mathcal{E}$, $\rho$ be a norm on $\mathcal{E}$ with dual norm $\rho_{*}$, $\mathbf{x} \in \mathcal{E}$, $\mathbf{z} \in \mathbb{R}^{n}$, and $t \in \mathbb{R}$. Assume $Q$ is nonempty, closed, and convex.
$$
\begin{array}{c|c}
f & \partial f \\
\hline
\delta_{Q}(\mathbf{x}) & N_{Q}(\mathbf{x}) \\
\sigma_{Q}(\mathbf{x}) & \underset{\mathbf{y} \in Q}{\operatorname{argmax}}\langle \mathbf{x}, \mathbf{y}\rangle \\
\operatorname{dist}(\mathbf{x}, Q) & \begin{cases} \{\frac{\mathbf{x} - \operatorname{proj}_{Q}(\mathbf{x})}{\operatorname{dist}(\mathbf{x}, Q)}\}, & \mathbf{x} \notin Q \\ N_{Q}(\mathbf{x}) \cap \operatorname{cl} B_{1}(0), & \mathbf{x} \in Q \end{cases} \\
\lvert t\rvert & \begin{cases} \{\operatorname{sign}(t)\}, & t \neq 0 \\ [-1, 1], & t = 0 \end{cases} \\
\max\{0, t\} & \begin{cases} \{0\}, & t < 0 \\ [0, 1], & t = 0 \\ \{1\}, & t > 0 \end{cases} \\
\underset{1 \leq i \leq n}{\max} z_{i} & \operatorname{conv} \{\mathbf{e}_{i} : z_{i} = \underset{1 \leq j \leq n}{\max} z_{j}\} \\
\rho(\mathbf{x}) & \{\mathbf{v} \in \mathcal{E} : \rho_{*}(\mathbf{v}) \leq 1, \langle \mathbf{v}, \mathbf{x}\rangle = \rho(\mathbf{x})\} \\
\lVert \mathbf{x}\rVert & \begin{cases} \{\frac{\mathbf{x}}{\lVert \mathbf{x}\rVert}\}, & \mathbf{x} \neq 0 \\ \operatorname{cl} B_{1}(0), & \mathbf{x} = 0 \end{cases} \\
\lVert \mathbf{z}\rVert_{1} & \partial\lvert z_{1}\rvert \times \cdots \times \partial\lvert z_{n}\rvert \\
\lVert \mathbf{z}\rVert_{\infty} & \begin{cases} \operatorname{conv} \{\operatorname{sign}(z_{i}) \mathbf{e}_{i} : \lvert z_{i}\rvert = \lVert \mathbf{z}\rVert_{\infty}\}, & \mathbf{z} \neq 0 \\ \operatorname{conv} \{\pm \mathbf{e}_{i} : 1 \leq i \leq n\}, & \mathbf{z} = 0 \end{cases}
\end{array}
$$
:::
