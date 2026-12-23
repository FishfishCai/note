::: definition:Convex Set
Let $Q \subseteq \mathcal{E}$. $Q$ is convex if for any $\mathbf{x}, \mathbf{y} \in Q$ and $t \in [0, 1]$, $t \mathbf{x} + (1 - t) \mathbf{y} \in Q$.
:::

::: proposition
Nonnegative scaling, Minkowski sums, intersections, Cartesian products, linear images and linear preimages of convex sets are convex sets.
::: ^convex-set-operations

::: proposition:Scaling Identity for a Convex Set
Let $Q \subseteq \mathcal{E}$, and $\lambda_{1}, \lambda_{2} \in \mathbb{R}$. Assume $Q$ is convex and $\lambda_{1}, \lambda_{2} \geq 0$. $\lambda_{1} Q + \lambda_{2} Q = (\lambda_{1} + \lambda_{2})Q$.
:::

::: definition:Unit Simplex
Let $k \in \mathbb{Z}_{+}$. The $k$-dimensional unit simplex is $\Delta_{k} := \{\boldsymbol{\lambda} \in \mathbb{R}^{k} : \lambda_{i} \geq 0 \text{ for every } i, \sum_{i = 1}^{k} \lambda_{i} = 1\}$.
:::

::: definition:Convex Combination
Let $k \in \mathbb{Z}_{+}$, and $\mathbf{x}_{1}, \ldots, \mathbf{x}_{k} \in \mathcal{E}$. A point $\mathbf{x} \in \mathcal{E}$ is a convex combination of $\mathbf{x}_{1}, \ldots, \mathbf{x}_{k}$ if there exists $\boldsymbol{\lambda} \in \Delta_{k}$ s.t. $\mathbf{x} = \sum_{i = 1}^{k} \lambda_{i} \mathbf{x}_{i}$.
:::

::: lemma:Finite Convex Combinations
Let $Q \subseteq \mathcal{E}$. $Q$ is convex iff every convex combination of points of $Q$ lies in $Q$.
:::

::: definition:Convex Hull
Let $Q \subseteq \mathcal{E}$. The convex hull of $Q$ is $\operatorname{conv} Q := \bigcap \{C \subseteq \mathcal{E} : C \text{ is convex and } Q \subseteq C\}$.
:::

::: theorem:Internal Description of the Convex Hull
Let $Q \subseteq \mathcal{E}$. $\operatorname{conv} Q = \{\sum_{i = 1}^{k} \lambda_{i} \mathbf{x}_{i} : k \in \mathbb{Z}_{+}, \mathbf{x}_{1}, \ldots, \mathbf{x}_{k} \in Q, \boldsymbol{\lambda} \in \Delta_{k}\}$.
:::

::: proposition
Let $Q, S \subseteq \mathcal{E}$. If $Q \subseteq S$, then $\operatorname{conv} Q \subseteq \operatorname{conv} S$.
:::

::: proposition
Let $Q \subseteq \mathcal{E}$. $\operatorname{conv}(\operatorname{conv} Q) = \operatorname{conv} Q$.
:::

::: proposition
Let $A : \mathcal{E} \to \mathcal{Y}$ and $Q, S \subseteq \mathcal{E}$. Assume $A$ is linear. For any $\lambda \geq 0$, $\operatorname{conv}(\lambda Q) = \lambda \operatorname{conv} Q$. $\operatorname{conv}(Q + S) = \operatorname{conv} Q + \operatorname{conv} S$, $\operatorname{conv}(Q \times S) = \operatorname{conv} Q \times \operatorname{conv} S$, and $\operatorname{conv}(AQ) = A(\operatorname{conv} Q)$.
:::

*Proof.*
The identities follow by expanding convex combinations, using linearity and $\sum_{i, j}\alpha_{i}\beta_{j} = (\sum_{i}\alpha_{i})(\sum_{j}\beta_{j}) = 1$ for convex weights $\alpha_{i}$ and $\beta_{j}$.

::: remark
$\operatorname{conv}(Q \cap S) \subseteq \operatorname{conv} Q \cap \operatorname{conv} S$, and $\operatorname{conv}(A^{-1}T) \subseteq A^{-1}(\operatorname{conv} T)$ for any $T \subseteq \mathcal{Y}$. If $A$ is invertible, then the last inclusion is an equality.
:::

::: theorem:Carathéodory
Let $Q \subseteq \mathcal{E}$. Every $\mathbf{x} \in \operatorname{conv} Q$ is a convex combination of at most $\dim \mathcal{E} + 1$ points of $Q$.
:::

*Proof.*
For $\dim\mathcal{E} + 2$, consider a convex combination $\mathbf{x} = \sum_{i = 1}^{\dim\mathcal{E} + 2}\alpha_{i} \mathbf{x}_{i}$ with $\boldsymbol{\alpha} \in \Delta_{\dim\mathcal{E} + 2}$. The $\dim\mathcal{E} + 1$ vectors $\mathbf{x}_{i} - \mathbf{x}_{\dim\mathcal{E} + 2}$ are linearly dependent, so there are scalars $\beta_{i}$, not all zero, with $\sum_{i = 1}^{\dim\mathcal{E} + 1}\beta_{i}(\mathbf{x}_{i} - \mathbf{x}_{\dim\mathcal{E} + 2}) = 0$. Hence $\mathbf{x}_{\dim\mathcal{E} + 2} = \frac{\sum_{i = 1}^{\dim\mathcal{E} + 1}\beta_{i} \mathbf{x}_{i}}{\sum_{i = 1}^{\dim\mathcal{E} + 1}\beta_{i}}$, and substituting gives $\mathbf{x} = \sum_{i = 1}^{\dim\mathcal{E} + 1}(\alpha_{i} + \frac{\alpha_{\dim\mathcal{E} + 2}\beta_{i}}{\sum_{j = 1}^{\dim\mathcal{E} + 1}\beta_{j}}) \mathbf{x}_{i}$. The new coefficients are nonnegative and sum to $1$, so $\dim\mathcal{E} + 1$ points suffice. Then we use induction.
