::: definition:Affine Set
Let $L \subseteq \mathcal{E}$. $L$ is affine if there exist $\mathbf{v} \in \mathcal{E}$ and a linear subspace $S \subseteq \mathcal{E}$ s.t. $L = \mathbf{v} + S$.
:::

::: proposition
Scalar multiples, Minkowski sums, Cartesian products, nonempty intersections, linear images, and nonempty linear preimages of affine sets are affine sets.
:::

::: definition:Affine Combination
Let $k \in \mathbb{Z}_{+}$, and $\mathbf{x}_{1}, \ldots, \mathbf{x}_{k} \in \mathcal{E}$. A point $\mathbf{x} \in \mathcal{E}$ is an affine combination of $\mathbf{x}_{1}, \ldots, \mathbf{x}_{k}$ if there exists $\boldsymbol{\lambda} \in \mathbb{R}^{k}$ s.t. $\sum_{i = 1}^{k} \lambda_{i} = 1$ and $\mathbf{x} = \sum_{i = 1}^{k} \lambda_{i} \mathbf{x}_{i}$.
:::

::: proposition
Let $L \subseteq \mathcal{E}$. Assume $L$ is nonempty. $L$ is affine iff every affine combination of points of $L$ lies in $L$.
:::

::: definition:Affine Hull
Let $Q \subseteq \mathcal{E}$. The affine hull of $Q$ is $\operatorname{aff} Q := \bigcap \{L \subseteq \mathcal{E} : L \text{ is affine and } Q \subseteq L\}$, with $\operatorname{aff} \emptyset := \emptyset$.
:::

::: lemma:Internal Description of the Affine Hull
Let $Q \subseteq \mathcal{E}$. Assume $Q$ is nonempty. For any $\mathbf{x}_{0} \in Q$, $\operatorname{aff} Q = \mathbf{x}_{0} + \operatorname{span}(Q - \mathbf{x}_{0})$.
$$
\operatorname{aff} Q = \{\sum_{i = 1}^{k} \lambda_{i} \mathbf{x}_{i} : k \in \mathbb{Z}_{+}, \mathbf{x}_{1}, \ldots, \mathbf{x}_{k} \in Q, \boldsymbol{\lambda} \in \mathbb{R}^{k}, \sum_{i = 1}^{k} \lambda_{i} = 1\}.
$$
:::

::: proposition
Let $Q, S \subseteq \mathcal{E}$. If $Q \subseteq S$, then $\operatorname{aff} Q \subseteq \operatorname{aff} S$.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$. $\operatorname{aff}(\operatorname{aff} Q) = \operatorname{aff} Q$.
:::

::: proposition
Let $A : \mathcal{E} \to \mathcal{Y}$ and $Q, S \subseteq \mathcal{E}$. Assume $A$ is linear. For any $\lambda \in \mathbb{R}$, $\operatorname{aff}(\lambda Q) = \lambda \operatorname{aff} Q$. $\operatorname{aff}(Q + S) = \operatorname{aff} Q + \operatorname{aff} S$, $\operatorname{aff}(Q \times S) = \operatorname{aff} Q \times \operatorname{aff} S$, and $\operatorname{aff}(AQ) = A(\operatorname{aff} Q)$.
:::

*Proof.*
The identities follow by expanding affine combinations, using linearity and $\sum_{i, j}\alpha_{i}\beta_{j} = (\sum_{i}\alpha_{i})(\sum_{j}\beta_{j}) = 1$ for affine weights $\alpha_{i}$ and $\beta_{j}$.

::: remark
$\operatorname{aff}(Q \cap S) \subseteq \operatorname{aff} Q \cap \operatorname{aff} S$, and $\operatorname{aff}(A^{-1}T) \subseteq A^{-1}(\operatorname{aff} T)$ for any $T \subseteq \mathcal{Y}$. If $A$ is invertible, then the last inclusion is an equality.
:::
