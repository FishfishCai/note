::: definition:Distance and Projection
Let $Q \subseteq \mathcal{E}$, and $\mathbf{y} \in \mathcal{E}$. Assume $Q$ is nonempty. Set $\operatorname{dist}(\mathbf{y}, Q) := \underset{\mathbf{x} \in Q}{\inf}\lVert \mathbf{x} - \mathbf{y}\rVert$. The projection set is $\operatorname{proj}_{Q}(\mathbf{y}) := \{\mathbf{z} \in Q : \lVert \mathbf{z} - \mathbf{y}\rVert = \operatorname{dist}(\mathbf{y}, Q)\}$.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$. Assume $Q$ is nonempty. For any $\mathbf{y}, \mathbf{w} \in \mathcal{E}$, $\lvert \operatorname{dist}(\mathbf{y}, Q) - \operatorname{dist}(\mathbf{w}, Q)\rvert \leq \lVert \mathbf{y} - \mathbf{w}\rVert$.
::: ^distance-lipschitz

::: proposition
Let $Q \subseteq \mathcal{E}$. If $Q$ is nonempty and closed, then for any $\mathbf{y} \in \mathcal{E}$, $\operatorname{proj}_{Q}(\mathbf{y}) \neq \emptyset$.
::: ^projection-existence

*Proof.*
Both [[#^distance-lipschitz|Proposition 2]] and [[#^projection-existence|Proposition 3]] use $\mathbf{x}_{\varepsilon} \in Q$ s.t. $\lVert \mathbf{x}_{\varepsilon} - \mathbf{y}\rVert < \operatorname{dist}(\mathbf{y}, Q) + \varepsilon$.

::: theorem:Projection onto a Closed Convex Set
Let $Q \subseteq \mathcal{E}$. Assume $Q$ is nonempty, closed, and convex. For any $\mathbf{y} \in \mathcal{E}$, the set $\operatorname{proj}_{Q}(\mathbf{y})$ consists of exactly one point. For $\mathbf{y} \in \mathcal{E}$ and $\mathbf{z} \in Q$, $\mathbf{z} = \operatorname{proj}_{Q}(\mathbf{y})$ iff for any $\mathbf{x} \in Q$, $\langle \mathbf{y} - \mathbf{z}, \mathbf{x} - \mathbf{z}\rangle \leq 0$.
::: ^projection-onto-a-closed-convex-set

*Proof.*
Consider $\phi(t) := \frac{1}{2}\lVert \mathbf{y} - \mathbf{x}_{t}\rVert^{2}$ with $\mathbf{x}_{t} := \mathbf{z} + t(\mathbf{x} - \mathbf{z})$, whose right derivative satisfies $0 \leq \phi'(0) = -\langle \mathbf{y} - \mathbf{z}, \mathbf{x} - \mathbf{z}\rangle$. Conversely, use
$$
\begin{aligned}
\lVert \mathbf{y} - \mathbf{x}\rVert^{2} &= \lVert (\mathbf{y} - \mathbf{z}) - (\mathbf{x} - \mathbf{z})\rVert^{2}\\
&= \lVert \mathbf{y} - \mathbf{z}\rVert^{2} + \lVert \mathbf{x} - \mathbf{z}\rVert^{2} - 2\langle \mathbf{y} - \mathbf{z}, \mathbf{x} - \mathbf{z}\rangle\\
&\geq \lVert \mathbf{y} - \mathbf{z}\rVert^{2}.
\end{aligned}
$$

::: corollary
Let $Q \subseteq \mathcal{E}$. Assume $Q$ is nonempty, closed, and convex. For any $\mathbf{y}, \mathbf{w} \in \mathcal{E}$,
$$
\lVert \operatorname{proj}_{Q}(\mathbf{y}) - \operatorname{proj}_{Q}(\mathbf{w})\rVert^{2} \leq \langle \operatorname{proj}_{Q}(\mathbf{y}) - \operatorname{proj}_{Q}(\mathbf{w}), \mathbf{y} - \mathbf{w}\rangle,
$$
implying $\lVert \operatorname{proj}_{Q}(\mathbf{y}) - \operatorname{proj}_{Q}(\mathbf{w})\rVert \leq \lVert \mathbf{y} - \mathbf{w}\rVert$.
:::

::: definition:Strict Separation of a Point and a Set
Let $Q \subseteq \mathcal{E}$, and $\mathbf{y} \in \mathcal{E}$. A hyperplane $\{\mathbf{x} \in \mathcal{E} : \langle \mathbf{a}, \mathbf{x}\rangle = b\}$ strictly separates $\mathbf{y}$ from $Q$ if $\mathbf{a} \in \mathcal{E} \setminus \{0\}$, $b \in \mathbb{R}$, and for any $\mathbf{x} \in Q$, $\langle \mathbf{a}, \mathbf{x}\rangle \leq b < \langle \mathbf{a}, \mathbf{y}\rangle$.
:::

::: remark
If $\mathbf{p} \in \mathcal{E}$ lies on the hyperplane $\{\mathbf{x} \in \mathcal{E} : \langle \mathbf{a}, \mathbf{x}\rangle = b\}$, then the hyperplane equals $\{\mathbf{x} \in \mathcal{E} : \langle \mathbf{a}, \mathbf{x} - \mathbf{p}\rangle = 0\}$. Thus, to construct a hyperplane through $\mathbf{p}$, it suffices to construct $\mathbf{a}$.
:::

::: theorem:Strict Separation
Let $Q \subseteq \mathcal{E}$, and $\mathbf{y} \in \mathcal{E} \setminus Q$. Assume $Q$ is nonempty, closed, and convex. There exist $\mathbf{a} \in \mathcal{E} \setminus \{0\}$ and $b \in \mathbb{R}$ s.t. for any $\mathbf{x} \in Q$, $\langle \mathbf{a}, \mathbf{x}\rangle \leq b < \langle \mathbf{a}, \mathbf{y}\rangle$.
::: ^strict-separation

*Proof.*
Use the projection $\mathbf{z}$ of $\mathbf{y}$ onto $Q$ to construct the hyperplane through $\mathbf{z}$ perpendicular to $\mathbf{y} - \mathbf{z}$.

::: definition:Supporting Halfspace
Let $Q \subseteq \mathcal{E}$, and $\mathbf{x} \in \operatorname{cl} Q$. A halfspace $H = \{\mathbf{z} \in \mathcal{E} : \langle \mathbf{a}, \mathbf{z}\rangle \leq b\}$ supports $Q$ at $\mathbf{x}$ if $\mathbf{a} \in \mathcal{E} \setminus \{0\}$, $b \in \mathbb{R}$, $Q \subseteq H$, and $\langle \mathbf{a}, \mathbf{x}\rangle = b$.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$, and $\mathbf{x} \in \operatorname{cl} Q$. Assume $Q$ is convex. A supporting halfspace to $Q$ at $\mathbf{x}$ exists iff $\mathbf{x} \in \operatorname{bd} Q$.
:::

*Proof.*
For $\mathbf{x} \in \operatorname{int} Q$, $\mathbf{x} + t \mathbf{a}$ violates the hyperplane for sufficiently small $t > 0$. Conversely, consider $\mathbf{p}_{k} \to \mathbf{x}$ and use the projections $\mathbf{z}_{k}$ to take the limit of $\frac{\mathbf{p}_{k} - \mathbf{z}_{k}}{\lVert \mathbf{p}_{k} - \mathbf{z}_{k}\rVert}$ as $\mathbf{a}$.

::: theorem:Dual Description of the Closed Convex Hull
Let $Q \subseteq \mathcal{E}$. Assume $Q$ is nonempty. Set $F_{Q} := \{(\mathbf{a}, b) \in \mathcal{E} \times \mathbb{R} : \langle \mathbf{a}, \mathbf{x}\rangle \leq b \text{ for any } \mathbf{x} \in Q\}$. $\operatorname{cl}(\operatorname{conv} Q) = \bigcap_{(\mathbf{a}, b) \in F_{Q}}\{\mathbf{x} \in \mathcal{E} : \langle \mathbf{a}, \mathbf{x}\rangle \leq b\}$.
::: ^dual-description-of-the-closed-convex-hull
