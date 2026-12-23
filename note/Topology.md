## Topological Structure
::: definition:Topology
Let $X$ be a set and $\mathcal{T} \subseteq \mathcal{P}(X)$. The family $\mathcal{T}$ is a topology on $X$ if the following hold: $\emptyset \in \mathcal{T}$ and $X \in \mathcal{T}$; for any finite family $U_{1}, \ldots, U_{n} \in \mathcal{T}$, $\bigcap_{j = 1}^{n} U_{j} \in \mathcal{T}$; and for any family $(U_{\alpha})_{\alpha \in A}$ in $\mathcal{T}$, $\bigcup_{\alpha \in A}U_{\alpha} \in \mathcal{T}$. The pair $(X, \mathcal{T})$ is a topological space.
:::

::: definition:Open Set
Let $X$ be a topological space. The open sets in $X$ are the members of the topology.
:::

::: definition:Closed Set
Let $X$ be a topological space and $E \subseteq X$. $E$ is closed if its complement is open.
:::

::: definition:Closure
Let $X$ be a topological space and $E \subseteq X$. The closure $\operatorname{cl} E$ is the smallest closed set in $X$ which contains $E$.
:::

::: definition:F-Sigma Set
Let $X$ be a topological space. A subset of $X$ is an $F_{\sigma}$ set if it is a countable union of closed sets.
:::

::: definition:G-Delta Set
Let $X$ be a topological space. A subset of $X$ is a $G_{\delta}$ set if it is a countable intersection of open sets.
:::

::: definition:Continuous Function
Let $X$ and $Y$ be topological spaces and $f : X \to Y$. $f$ is continuous if for any open $V$ in $Y$, $f^{-1}(V)$ is open in $X$.
:::

::: definition:Continuity at a Point
Let $X$ and $Y$ be topological spaces, $f : X \to Y$ and $x_{0} \in X$. $f$ is continuous at $x_{0}$ if for every open $V$ containing $f(x_{0})$ in $Y$, there is an open $W$ containing $x_{0}$ in $X$ s.t. $W \subseteq f^{-1}(V)$.
:::

::: proposition
Let $X$ and $Y$ be topological spaces and $f : X \to Y$. $f$ is continuous iff $f$ is continuous at every point of $X$.
:::

::: proposition
Let $X, Y, Z$ be topological spaces and $f : X \to Y$ and $g : Y \to Z$ be continuous. The composition $g \circ f$ is continuous.
:::

::: definition:Hausdorff Space
Let $X$ be a topological space. $X$ is a Hausdorff space if for any $p, q \in X$ with $p \neq q$, $p$ has a neighborhood $U$ and $q$ has a neighborhood $V$ s.t. $U \cap V = \emptyset$.
:::

::: definition:Compact Set
Let $X$ be a topological space and $K \subseteq X$. $K$ is compact if every open cover of $K$ contains a finite subcover.
:::

::: definition:Locally Compact Space
Let $X$ be a topological space. The space $X$ is locally compact if every point has a compact neighborhood.
:::

::: proposition
Let $X$ be a Hausdorff space. The space $X$ is locally compact iff every point has an open neighborhood with compact closure.
:::

::: definition:Sigma-Compact Set
Let $X$ be a topological space and $E \subseteq X$. The set $E$ is $\sigma$-compact if it is a countable union of compact subsets of $X$.
:::

::: proposition
Let $X$ be a topological space, $K \subseteq X$ compact and $F \subseteq X$ closed. If $F \subseteq K$, then $F$ is compact.
:::

::: proposition
Let $X$ be a topological space and $A \subseteq B \subseteq X$. If $B$ has a compact closure, then $A$ has a compact closure.
:::

::: proposition
Let $X$ be a Hausdorff space and $K \subseteq X$ be compact. The set $K$ is closed in $X$.
:::

::: proposition
Let $X$ be a Hausdorff space, $K \subseteq X$ be compact, and $F \subseteq X$ be closed. The set $F \cap K$ is compact.
:::

::: proposition
Let $X$ be a Hausdorff space, $K \subseteq X$ be compact, and $p \in X \setminus K$. There exist disjoint open sets $U, W \subseteq X$ s.t. $p \in U$ and $K \subseteq W$.
:::

::: proposition
Let $X$ be a Hausdorff space and $(K_{\alpha})_{\alpha \in A}$ be a nonempty family of compact subsets of $X$. If $\bigcap_{\alpha \in A}K_{\alpha} = \emptyset$, then there exists a finite nonempty $F \subseteq A$ s.t. $\bigcap_{\alpha \in F}K_{\alpha} = \emptyset$.
:::

::: proposition
Let $X$ be a locally compact Hausdorff space, $U \subseteq X$ open and $K \subseteq X$ compact. If $K \subseteq U$, then there is an open set $V$ s.t. $\operatorname{cl} V$ is compact and $K \subseteq V \subseteq \operatorname{cl} V \subseteq U$.
:::

::: proposition
Let $X$ and $Y$ be topological spaces and $K \subseteq X$ compact. If $f : X \to Y$ is continuous, then $f(K)$ is compact.
:::

## Semicontinuity
::: definition:Lower Semicontinuous Function
Let $X$ be a topological space and $f : X \to \bar{\mathbb{R}}$. $f$ is lower semicontinuous if for any real $\alpha$, $\{x : f(x) > \alpha\}$ is open.
:::

::: remark
The indicator of an open set is lower semicontinuous. The pointwise supremum of any family of lower semicontinuous functions is lower semicontinuous.
:::

::: definition:Upper Semicontinuous Function
Let $X$ be a topological space and $f : X \to \bar{\mathbb{R}}$. $f$ is upper semicontinuous if for any real $\alpha$, $\{x : f(x) < \alpha\}$ is open.
:::

::: remark
The indicator of a closed set is upper semicontinuous. The pointwise infimum of any family of upper semicontinuous functions is upper semicontinuous.
:::

::: proposition
Let $X$ be a topological space and $f : X \to \bar{\mathbb{R}}$. The function $f$ is continuous iff it is both lower semicontinuous and upper semicontinuous.
:::

## Metric Spaces
::: definition:Metric
Let $X$ be a set and $\rho : X \times X \to [0, \infty)$. The map $\rho$ is a metric if for any $x, y, z \in X$, the following hold: $\rho(x, y) = 0$ iff $x = y$; $\rho(x, y) = \rho(y, x)$; and $\rho(x, y) \leq \rho(x, z) + \rho(z, y)$.
:::

::: definition:Metric Space
Let $X$ be a set and $\rho$ be a metric on $X$. The pair $(X, \rho)$ is a metric space. Its topology is generated by the open balls $B_{r}(x) := \{y \in X : \rho(x, y) < r\}$ for $x \in X$ and $r > 0$.
:::

::: definition:Convergence in a Metric Space
Let $(X, \rho)$ be a metric space, $\{x_{n}\}$ be a sequence in $X$, and $x \in X$. The sequence converges to $x$, denoted by $x_{n} \to x$, if $\rho(x_{n}, x) \to 0$ as $n \to \infty$.
:::

::: definition:Cauchy Sequence
Let $(X, \rho)$ be a metric space and $\{x_{n}\}$ be a sequence in $X$. The sequence is Cauchy if for any $\varepsilon > 0$, there exists $N \geq 1$ s.t. for any $m, n \geq N$, $\rho(x_{m}, x_{n}) < \varepsilon$.
:::

::: definition:Complete Metric Space
Let $(X, \rho)$ be a metric space. The space is complete if every Cauchy sequence in $X$ converges to an element of $X$.
::: ^complete-metric-space

::: remark
Every metric space is Hausdorff under its metric topology. In particular, $\mathbb{R}^{n}$ with its Euclidean topology is a locally compact Hausdorff space.
:::

::: proposition
Let $(X, d_{X})$ and $(Y, d_{Y})$ be metric spaces, $f : X \to Y$ be continuous, and $X_{0} \subseteq X$. Assume $X$ is complete, $X_{0}$ is dense in $X$, $f(X_{0})$ is dense in $Y$, and $d_{Y}(f(x), f(x')) = d_{X}(x, x')$ for any $x, x' \in X_{0}$. The map $f$ is surjective, and for any $x, x' \in X$, $d_{Y}(f(x), f(x')) = d_{X}(x, x')$.
:::
