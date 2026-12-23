::: definition:Smooth Map on Open Sets
Let $U \subseteq \mathbb{R}^{k}$ and $V \subseteq \mathbb{R}^{l}$ be open sets. A map $f : U \to V$ is smooth if all partial derivatives of all orders of $f$ exist and are continuous.
:::

::: definition:Smooth Map on Subsets
Let $M \subseteq \mathbb{R}^{k}$ and $N \subseteq \mathbb{R}^{l}$. A map $f : M \to N$ is smooth if for each $\mathbf{x} \in M$ there exist an open set $U \subseteq \mathbb{R}^{k}$ containing $\mathbf{x}$ and a smooth map $F : U \to \mathbb{R}^{l}$ s.t. $F = f$ on $U \cap M$. Such a map $F$ is a local smooth extension of $f$ near $\mathbf{x}$.
:::

::: proposition
Let $M$, $N$, and $P$ be subsets of Euclidean spaces and $f : M \to N$ and $g : N \to P$ be smooth maps. The composition $g \circ f$ is smooth.
:::

::: definition:Diffeomorphism
Let $M \subseteq \mathbb{R}^{k}$ and $N \subseteq \mathbb{R}^{l}$. A map $f : M \to N$ is a diffeomorphism if $f$ is a homeomorphism and both $f$ and $f^{-1}$ are smooth.
:::

::: definition:Smooth Manifold
Let $M \subseteq \mathbb{R}^{k}$ and $m \geq 0$. $M$ is a smooth manifold of dimension $m$ if for each $\mathbf{x} \in M$ there exists an open neighborhood $W \subseteq \mathbb{R}^{k}$ of $\mathbf{x}$ s.t. $W \cap M$ is diffeomorphic to an open set $U \subseteq \mathbb{R}^{m}$. Here smooth manifolds are embedded in Euclidean spaces and have no boundary.
:::

::: definition:Parametrization
Let $M \subseteq \mathbb{R}^{k}$ be a smooth manifold of dimension $m$, $\mathbf{x} \in M$, $W \subseteq \mathbb{R}^{k}$ be an open neighborhood of $\mathbf{x}$, and $U \subseteq \mathbb{R}^{m}$ be open. A parametrization of $M$ near $\mathbf{x}$ is a diffeomorphism $g : U \to W \cap M$.
:::

::: definition:Coordinate
Let $M \subseteq \mathbb{R}^{k}$ be a smooth manifold and $g : U \to W \cap M$ be a parametrization. The associated coordinate system is the inverse diffeomorphism $g^{-1} : W \cap M \to U$.
:::

::: definition:Derivative in Euclidean Space
Let $U \subseteq \mathbb{R}^{k}$ and $V \subseteq \mathbb{R}^{l}$ be open sets, $f : U \to V$ be smooth, and $\mathbf{x} \in U$. The derivative of $f$ at $\mathbf{x}$ is the map $df_{\mathbf{x}} : \mathbb{R}^{k} \to \mathbb{R}^{l}$, where for any $\mathbf{h} \in \mathbb{R}^{k}$, $df_{\mathbf{x}}(\mathbf{h}) := \underset{t \to 0}{\lim} \frac{f(\mathbf{x} + t \mathbf{h}) - f(\mathbf{x})}{t}$.
:::

::: proposition
Let $U \subseteq \mathbb{R}^{k}$ and $V \subseteq \mathbb{R}^{l}$ be open sets, $f : U \to V$ be smooth, and $\mathbf{x} \in U$. The derivative $df_{\mathbf{x}} : \mathbb{R}^{k} \to \mathbb{R}^{l}$ is linear.
:::

::: proposition
Let $U$, $V$, and $W$ be open sets in Euclidean spaces, $f : U \to V$ and $g : V \to W$ be smooth maps, and $\mathbf{x} \in U$. Set $\mathbf{y} := f(\mathbf{x})$. The identity $d(g \circ f)_{\mathbf{x}} = dg_{\mathbf{y}} \circ df_{\mathbf{x}}$ holds.
:::

::: proposition
Let $U \subseteq \mathbb{R}^{k}$ and $V \subseteq \mathbb{R}^{l}$ be open sets and $\mathbf{x} \in U$. If there exists a diffeomorphism $f : U \to V$, then $k = l$ and $df_{\mathbf{x}}$ is nonsingular.
:::

::: proposition
Let $M$ be a nonempty smooth manifold. The dimension of $M$ is uniquely determined.
:::

::: definition:Tangent Space
Let $M \subseteq \mathbb{R}^{k}$ be a smooth manifold of dimension $m$, $\mathbf{x} \in M$, $U \subseteq \mathbb{R}^{m}$ be open, $g : U \to \mathbb{R}^{k}$ be smooth, and $\mathbf{u} \in U$. Assume $g$ parametrizes a neighborhood of $\mathbf{x}$ in $M$ and $g(\mathbf{u}) = \mathbf{x}$. The tangent space of $M$ at $\mathbf{x}$ is $TM_{\mathbf{x}} := dg_{\mathbf{u}}(\mathbb{R}^{m})$.
:::

::: proposition
Let $M \subseteq \mathbb{R}^{k}$ be a smooth manifold of dimension $m$ and $\mathbf{x} \in M$. The tangent space $TM_{\mathbf{x}}$ has dimension $m$.
:::

::: proposition
Let $M \subseteq \mathbb{R}^{k}$ be a smooth manifold and $\mathbf{x} \in M$. The tangent space $TM_{\mathbf{x}}$ does not depend on the choice of parametrization.
:::

::: definition:Derivative on Manifolds
Let $M \subseteq \mathbb{R}^{k}$ and $N \subseteq \mathbb{R}^{l}$ be smooth manifolds, $f : M \to N$ be smooth, $\mathbf{x} \in M$, and $F$ be a local smooth extension of $f$ near $\mathbf{x}$. Set $\mathbf{y} := f(\mathbf{x})$. The derivative of $f$ at $\mathbf{x}$ is the map $df_{\mathbf{x}} : TM_{\mathbf{x}} \to TN_{\mathbf{y}}$ given by $df_{\mathbf{x}} := dF_{\mathbf{x}}\vert_{TM_{\mathbf{x}}}$.
:::

::: proposition
Let $M \subseteq \mathbb{R}^{k}$ and $N \subseteq \mathbb{R}^{l}$ be smooth manifolds, $f : M \to N$ be smooth, $\mathbf{x} \in M$, and $F$ be a local smooth extension of $f$ near $\mathbf{x}$. The image $dF_{\mathbf{x}}(TM_{\mathbf{x}})$ is contained in $TN_{f(\mathbf{x})}$, and the restriction $dF_{\mathbf{x}}\vert_{TM_{\mathbf{x}}}$ does not depend on the choice of $F$.
:::

::: proposition
Let $M$, $N$, and $P$ be smooth manifolds, $f : M \to N$ and $g : N \to P$ be smooth, and $\mathbf{x} \in M$. Set $\mathbf{y} := f(\mathbf{x})$. The identity $d(g \circ f)_{\mathbf{x}} = dg_{\mathbf{y}} \circ df_{\mathbf{x}}$ holds.
:::

::: proposition
Let $M \subseteq \mathbb{R}^{k}$ and $N \subseteq \mathbb{R}^{l}$ be smooth manifolds and $\mathbf{x} \in M$. If $f : M \to N$ is a diffeomorphism, then $\dim M = \dim N$ and $df_{\mathbf{x}} : TM_{\mathbf{x}} \to TN_{f(\mathbf{x})}$ is an isomorphism.
:::

::: definition:Regular Point
Let $M$ and $N$ be smooth manifolds, $f : M \to N$ be smooth, and $\mathbf{x} \in M$. The point $\mathbf{x}$ is a regular point of $f$ if $df_{\mathbf{x}}$ is surjective.
:::

::: definition:Critical Point
Let $M$ and $N$ be smooth manifolds, $f : M \to N$ be smooth, and $\mathbf{x} \in M$. The point $\mathbf{x}$ is a critical point of $f$ if $df_{\mathbf{x}}$ is not surjective.
:::

::: definition:Regular Value
Let $M$ and $N$ be smooth manifolds, $f : M \to N$ be smooth, and $\mathbf{y} \in N$. The point $\mathbf{y}$ is a regular value of $f$ if $f^{-1}(\mathbf{y})$ contains only regular points. This includes the case $\mathbf{y} \notin f(M)$, where $f^{-1}(\mathbf{y})$ is empty.
:::

::: definition:Critical Value
Let $M$ and $N$ be smooth manifolds, $f : M \to N$ be smooth, and $\mathbf{y} \in N$. The point $\mathbf{y}$ is a critical value of $f$ if $f^{-1}(\mathbf{y})$ contains at least one critical point.
:::

::: proposition
Let $M$ and $N$ be smooth manifolds of the same dimension and $f : M \to N$ be smooth. Assume $M$ is compact. If $\mathbf{y} \in N$ is a regular value of $f$, then $f^{-1}(\mathbf{y})$ is finite.
:::

::: proposition
Let $M$ and $N$ be smooth manifolds of the same dimension, $f : M \to N$ be smooth, and $\mathbf{y} \in N$. Assume $M$ is compact and $\mathbf{y}$ is a regular value of $f$. Set $\lvert S\rvert$ to denote the cardinality of a set $S$. There exists an open neighborhood $V \subseteq N$ of $\mathbf{y}$ s.t. for any $\mathbf{y}' \in V$, $\lvert f^{-1}(\mathbf{y}')\rvert = \lvert f^{-1}(\mathbf{y})\rvert$.
:::
