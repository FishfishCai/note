::: definition:Affine Map
Let $T : \mathcal{E} \to \mathcal{Y}$. $T$ is affine if for any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$ and $t \in [0, 1]$, $T(t \mathbf{x} + (1 - t) \mathbf{y}) = t T(\mathbf{x}) + (1 - t)T(\mathbf{y})$.
:::

::: proposition
Let $f : \mathcal{Y} \to \bar{\mathbb{R}}$ and $T : \mathcal{E} \to \mathcal{Y}$. Assume $f$ is convex and $T$ is affine. $f \circ T$ is convex.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$ and $\lambda \in \mathbb{R}$. Assume $f$ is convex and $\lambda > 0$. Set $h(\mathbf{x}) := \lambda f(\frac{\mathbf{x}}{\lambda})$. $h$ is convex and $\operatorname{epi} h = \lambda \operatorname{epi} f$.
:::

::: proposition
Let $I$ be an index set and $f_{i} : \mathcal{E} \to \bar{\mathbb{R}}$ for $i \in I$. Assume each $f_{i}$ is convex. Set $h(\mathbf{x}) := \underset{i \in I}{\sup} f_{i}(\mathbf{x})$. $h$ is convex and $\operatorname{epi} h = \bigcap_{i \in I}\operatorname{epi} f_{i}$.
:::

::: proposition
Let $A : \mathcal{E} \to \mathcal{Y}$ and $f : \mathcal{Y} \to \bar{\mathbb{R}}$. Assume $A$ is linear and $f$ is convex. Set $h(\mathbf{x}) := f(A \mathbf{x})$. $h$ is convex and $\operatorname{epi} h = (A \times I)^{-1}(\operatorname{epi} f)$.
:::

::: definition:Lower Envelope
Let $Q \subseteq \mathcal{E} \times \mathbb{R}$. The lower envelope of $Q$ is $E_{Q}(\mathbf{x}) := \underset{r : (\mathbf{x}, r) \in Q}{\inf} r$.
:::

::: proposition
Let $Q \subseteq \mathcal{E} \times \mathbb{R}$. If the infimum defining $E_{Q}(\mathbf{x})$ is attained whenever $E_{Q}(\mathbf{x}) \in \mathbb{R}$, then $\operatorname{epi} E_{Q} = Q + (\{0\} \times \mathbb{R}_{+})$.
::: ^lower-envelope-epigraph

::: proposition
Let $Q \subseteq \mathcal{E} \times \mathbb{R}$. If $Q$ is convex, then $E_{Q}$ is convex.
::: ^lower-envelope-convexity

::: definition:Infimum Projection
Let $g : \mathcal{E} \times \mathcal{Y} \to \bar{\mathbb{R}}$. The infimum projection of $g$ is $h(\mathbf{x}) := \underset{\mathbf{y} \in \mathcal{Y}}{\inf} g(\mathbf{x}, \mathbf{y})$.
:::

::: proposition
Let $g : \mathcal{E} \times \mathcal{Y} \to \bar{\mathbb{R}}$. Assume $g$ is convex. Set $h(\mathbf{x}) := \underset{\mathbf{y} \in \mathcal{Y}}{\inf} g(\mathbf{x}, \mathbf{y})$ and $Q := \pi_{\mathbf{x}, r}(\operatorname{epi} g)$. $h$ is convex. If the infimum is attained whenever $h(\mathbf{x}) \in \mathbb{R}$, then $\operatorname{epi} h = Q$.
::: ^infimum-projection-convexity

*Proof.*
By [[Convex Set#^convex-set-operations|convexity-preserving set operations]],
$$
Q = \pi_{\mathbf{x}, r}(\operatorname{epi} g) = \{(\mathbf{x}, r) \in \mathcal{E} \times \mathbb{R} : \text{there exists } \mathbf{y} \in \mathcal{Y} \text{ s.t. } g(\mathbf{x}, \mathbf{y}) \leq r\}
$$
is convex. Since
$$
E_{Q}(\mathbf{x}) = \underset{\mathbf{y} \in \mathcal{Y}}{\inf} g(\mathbf{x}, \mathbf{y}) = h(\mathbf{x}),
$$
$h$ is convex by [[#^lower-envelope-convexity|convexity of lower envelopes]]. Under attainment, $\operatorname{epi} h = Q + (\{0\} \times \mathbb{R}_{+}) = Q$ by [[#^lower-envelope-epigraph|the lower-envelope epigraph identity]].

::: definition:Value Function under a Linear Constraint
Let $A : \mathcal{E} \to \mathcal{Y}$ and $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $A$ is linear. The value function is $v(\mathbf{b}) := \underset{\mathbf{y} : A \mathbf{y} = \mathbf{b}}{\inf} f(\mathbf{y})$.
:::

::: proposition
Let $A : \mathcal{E} \to \mathcal{Y}$ and $f : \mathcal{E} \to \mathbb{R} \cup \{\infty\}$. Assume $A$ is linear and $f$ is convex. Set $v(\mathbf{b}) := \underset{\mathbf{y} : A \mathbf{y} = \mathbf{b}}{\inf} f(\mathbf{y})$. $v$ is convex. If the infimum is attained whenever $v(\mathbf{b}) \in \mathbb{R}$, then $\operatorname{epi} v = (A \times I)(\operatorname{epi} f)$.
::: ^value-function-convexity

*Proof.*
Write
$$
v(\mathbf{b}) = \underset{\mathbf{y} \in \mathcal{E}}{\inf}\{f(\mathbf{y}) + \delta_{\{0\}}(\mathbf{b} - A \mathbf{y})\}.
$$
The objective is convex in $(\mathbf{b}, \mathbf{y})$, so $v$ is convex by [[#^infimum-projection-convexity|partial minimization]]. Set
$$
Q := \{(\mathbf{b}, r) \in \mathcal{Y} \times \mathbb{R} : \text{there exists } \mathbf{y} \in \mathcal{E} \text{ s.t. } \mathbf{b} = A \mathbf{y}, f(\mathbf{y}) \leq r\} = (A \times I)(\operatorname{epi} f).
$$
Since $E_{Q} = v$, under attainment $\operatorname{epi} v = Q + (\{0\} \times \mathbb{R}_{+}) = Q$ by [[#^lower-envelope-epigraph|the lower-envelope epigraph identity]].

::: definition:Infimal Convolution
Let $f, g : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ and $g$ are proper. Their infimal convolution is
$$
(f \square g)(\mathbf{x}) := \underset{\mathbf{y} \in \mathcal{E}}{\inf}\{f(\mathbf{y}) + g(\mathbf{x} - \mathbf{y})\}.
$$
:::

::: proposition
Let $f, g : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ and $g$ are proper and convex. Set $h := f \square g$. $h$ is convex. If the infimum defining $h(\mathbf{x})$ is attained whenever $h(\mathbf{x}) \in \mathbb{R}$, then $\operatorname{epi} h = \operatorname{epi} f + \operatorname{epi} g$.
::: ^infimal-convolution-convexity

*Proof.*
Write
$$
h(\mathbf{x}) = \underset{\mathbf{y} \in \mathcal{E}}{\inf}\{f(\mathbf{y}) + g(\mathbf{x} - \mathbf{y})\}.
$$
The objective is convex in $(\mathbf{x}, \mathbf{y})$, so $h$ is convex by [[#^infimum-projection-convexity|partial minimization]]. Set
$$
Q := \{(\mathbf{x}, r) \in \mathcal{E} \times \mathbb{R} : \text{there exists } \mathbf{y} \in \mathcal{E} \text{ s.t. } f(\mathbf{y}) + g(\mathbf{x} - \mathbf{y}) \leq r\} = \operatorname{epi} f + \operatorname{epi} g.
$$
Since $E_{Q} = h$, under attainment $\operatorname{epi} h = Q + (\{0\} \times \mathbb{R}_{+}) = Q$ by [[#^lower-envelope-epigraph|the lower-envelope epigraph identity]].

::: remark
[[#^infimum-projection-convexity|Proposition 10]], [[#^value-function-convexity|Proposition 12]], and [[#^infimal-convolution-convexity|Proposition 14]] correspond to the projection, linear image, and Minkowski sum of convex sets, respectively. Convexity is always preserved, but each epigraph identity requires attainment.
:::

::: definition:Perspective
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The perspective of $f$ is
$$
f_{\pi}(\lambda, \mathbf{x}) :=
\begin{cases}
\lambda f(\frac{\mathbf{x}}{\lambda}), & \lambda > 0, \\
\infty, & \lambda \leq 0.
\end{cases}
$$
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$.
$$
\operatorname{epi} f_{\pi} = \{\alpha(1, \mathbf{x}, r) : \alpha > 0, (\mathbf{x}, r) \in \operatorname{epi} f\}.
$$
If $f$ is convex, then $f_{\pi}$ is convex.
:::
