::: definition:Tangent Cone
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. The tangent cone to $Q$ at $\bar{\mathbf{x}}$ is
$$
T_{Q}(\bar{\mathbf{x}}) := \{\mathbf{w} \in \mathcal{E} : \text{there exist } \mathbf{x}_{i} \to \bar{\mathbf{x}} \text{ in } Q \text{ and } \tau_{i} \downarrow 0 \text{ s.t. } \frac{\mathbf{x}_{i} - \bar{\mathbf{x}}}{\tau_{i}} \to \mathbf{w}\}.
$$
:::

::: proposition
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. $T_{Q}(\bar{\mathbf{x}})$ is a closed cone.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. If $Q$ is convex, then $T_{Q}(\bar{\mathbf{x}}) = \operatorname{cl}(\mathbb{R}_{+}(Q - \bar{\mathbf{x}}))$, which is a convex cone.
::: ^tangent-cone-of-a-convex-set

::: definition:Normal Cone
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. The normal cone to $Q$ at $\bar{\mathbf{x}}$ is
$$
N_{Q}(\bar{\mathbf{x}}) := \{\mathbf{v} \in \mathcal{E} : \underset{\substack{\mathbf{x} \to \bar{\mathbf{x}} \\ \mathbf{x} \in Q, \mathbf{x} \neq \bar{\mathbf{x}}}}{\limsup}\langle \mathbf{v}, \frac{\mathbf{x} - \bar{\mathbf{x}}}{\lVert \mathbf{x} - \bar{\mathbf{x}}\rVert}\rangle \leq 0\}.
$$
:::

::: lemma:Tangent-Normal Polarity
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. $N_{Q}(\bar{\mathbf{x}}) = T_{Q}(\bar{\mathbf{x}})^{\circ}$.
:::

::: corollary
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. $N_{Q}(\bar{\mathbf{x}})$ is a closed convex cone.
:::

::: corollary
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. $N_{Q}(\bar{\mathbf{x}})^{\circ} = \operatorname{cl}(\operatorname{conv}(T_{Q}(\bar{\mathbf{x}})))$.
:::

::: corollary
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. $T_{Q}(\bar{\mathbf{x}}) = N_{Q}(\bar{\mathbf{x}})^{\circ}$ iff $T_{Q}(\bar{\mathbf{x}})$ is convex.
:::

::: lemma:Normal Cone to a Convex Set
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. Assume $Q$ is convex. $N_{Q}(\bar{\mathbf{x}}) = \{\mathbf{v} \in \mathcal{E} : \langle \mathbf{v}, \mathbf{x} - \bar{\mathbf{x}}\rangle \leq 0 \text{ for any } \mathbf{x} \in Q\}$.
:::

*Proof.*
Take the polar of [[#^tangent-cone-of-a-convex-set|Proposition 3]].

::: lemma:Normals and Projections
Let $Q \subseteq \mathcal{E}$, $\bar{\mathbf{x}} \in Q$, and $\mathbf{v} \in \mathcal{E}$. Assume $Q$ is nonempty, closed, and convex. The following are equivalent: $\mathbf{v} \in N_{Q}(\bar{\mathbf{x}})$; $\bar{\mathbf{x}} \in \underset{\mathbf{x} \in Q}{\operatorname{argmax}}\langle \mathbf{v}, \mathbf{x}\rangle$; for any $\lambda \geq 0$, $\operatorname{proj}_{Q}(\bar{\mathbf{x}} + \lambda \mathbf{v}) = \bar{\mathbf{x}}$; and there exists $\lambda > 0$ s.t. $\operatorname{proj}_{Q}(\bar{\mathbf{x}} + \lambda \mathbf{v}) = \bar{\mathbf{x}}$.
:::

::: lemma:Normal Cone to a Convex Cone
Let $K \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in K$. Assume $K$ is a convex cone. $N_{K}(\bar{\mathbf{x}}) = K^{\circ} \cap \{\bar{\mathbf{x}}\}^{\perp}$.
:::

::: lemma:Normal Cone of an Interior Point
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. Assume $Q$ is convex. $\bar{\mathbf{x}} \in \operatorname{int} Q$ iff $N_{Q}(\bar{\mathbf{x}}) = \{0\}$.
::: ^normal-cone-of-an-interior-point

::: corollary
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. Assume $Q$ is convex. Set $S := \operatorname{aff} Q - \bar{\mathbf{x}}$. $\bar{\mathbf{x}} \in \operatorname{ri} Q$ iff $N_{Q}(\bar{\mathbf{x}}) = S^{\perp}$.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$, and $\bar{\mathbf{x}} \in Q$. Assume $Q$ is convex. A halfspace $H$ supports $Q$ at $\bar{\mathbf{x}}$ iff there exists $\mathbf{v} \in N_{Q}(\bar{\mathbf{x}}) \setminus \{0\}$ s.t. $H = \{\mathbf{y} \in \mathcal{E} : \langle \mathbf{v}, \mathbf{y}\rangle \leq \langle \mathbf{v}, \bar{\mathbf{x}}\rangle\}$.
:::
