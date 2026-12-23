## Vector Space
::: definition:Vector Space
Let $\mathbb{F}$ be a field and $V$ be a set. $V$ is a vector space over $\mathbb{F}$ if there are operations $+ : V \times V \to V$ and $\cdot : \mathbb{F} \times V \to V$ s.t. the following hold: for any $\mathbf{a}, \mathbf{b} \in V$, $\mathbf{a} + \mathbf{b} = \mathbf{b} + \mathbf{a}$; for any $\mathbf{a}, \mathbf{b}, \mathbf{c} \in V$, $(\mathbf{a} + \mathbf{b}) + \mathbf{c} = \mathbf{a} + (\mathbf{b} + \mathbf{c})$; there exists $0 \in V$ s.t. for any $\mathbf{a} \in V$, $\mathbf{a} + 0 = \mathbf{a}$; for any $\mathbf{a} \in V$, there exists $-\mathbf{a} \in V$ s.t. $\mathbf{a} + (-\mathbf{a}) = 0$; for any $\mathbf{a}, \mathbf{b} \in V$ and $\lambda \in \mathbb{F}$, $\lambda(\mathbf{a} + \mathbf{b}) = \lambda \mathbf{a} + \lambda \mathbf{b}$; for any $\mathbf{a} \in V$ and $\lambda, \mu \in \mathbb{F}$, $(\lambda + \mu) \mathbf{a} = \lambda \mathbf{a} + \mu \mathbf{a}$; for any $\mathbf{a} \in V$ and $\lambda, \mu \in \mathbb{F}$, $(\lambda\mu) \mathbf{a} = \lambda(\mu \mathbf{a})$; and for any $\mathbf{a} \in V$, $1 \mathbf{a} = \mathbf{a}$.
:::

::: definition:Subspace
Let $V$ be a vector space over $\mathbb{F}$ and $M \subseteq V$. The set $M$ is a linear subspace if $M$ is nonempty, and for any $\mathbf{x}, \mathbf{y} \in M$ and $\alpha, \beta \in \mathbb{F}$, $\alpha \mathbf{x} + \beta \mathbf{y} \in M$.
:::

::: definition:Finite-Dimensional Vector Space
Let $V$ be a vector space over a field $\mathbb{F}$. $V$ is finite-dimensional if it has a finite basis. If a basis has $n$ vectors, the dimension of $V$ is $\dim V := n$, with $\dim\{0\} := 0$.
:::

::: definition:Linear Map
Let $V$ and $W$ be vector spaces over the same field $\mathbb{F}$. A map $A : V \to W$ is linear if for any $\mathbf{x}, \mathbf{y} \in V$ and $\lambda \in \mathbb{F}$, $A(\lambda \mathbf{x} + \mathbf{y}) = \lambda A \mathbf{x} + A \mathbf{y}$.
:::

::: definition:Vector Space of Linear Maps
Let $V$ and $W$ be vector spaces over the same field $\mathbb{F}$. The vector space of linear maps from $V$ to $W$ is $\mathcal{L}(V, W) := \{A : V \to W : A \text{ is linear}\}$, where for any $A, B \in \mathcal{L}(V, W)$, $\mathbf{x} \in V$, and $\lambda \in \mathbb{F}$, $(A + B)(\mathbf{x}) := A \mathbf{x} + B \mathbf{x}$ and $(\lambda A)(\mathbf{x}) := \lambda A \mathbf{x}$.
:::

::: definition:Linear Functional
Let $V$ be a vector space over $\mathbb{F}$. A linear functional on $V$ is a linear map $f : V \to \mathbb{F}$.
:::

::: definition:Algebraic Dual Space
Let $V$ be a vector space over $\mathbb{F}$. The algebraic dual space of $V$ is $V^{\#} := \mathcal{L}(V, \mathbb{F})$, where for any $f, g \in V^{\#}$, $\mathbf{x} \in V$, and $\lambda \in \mathbb{F}$, $(f + g)(\mathbf{x}) := f(\mathbf{x}) + g(\mathbf{x})$ and $(\lambda f)(\mathbf{x}) := \lambda f(\mathbf{x})$.
:::

## Normed Vector Space
::: definition:Real Norm
Let $V$ be a vector space over $\mathbb{R}$. A map $\lVert \cdot\rVert : V \to [0, \infty)$ is a real norm if for any $\mathbf{a}, \mathbf{b} \in V$ and $\lambda \in \mathbb{R}$, the following hold: $\lVert \mathbf{a}\rVert \geq 0$, and the equality holds iff $\mathbf{a} = 0$; $\lVert \lambda \mathbf{a}\rVert = \lvert \lambda\rvert \lVert \mathbf{a}\rVert$; and $\lVert \mathbf{a} + \mathbf{b}\rVert \leq \lVert \mathbf{a}\rVert + \lVert \mathbf{b}\rVert$.
:::

::: definition:Complex Norm
Let $V$ be a vector space over $\mathbb{C}$. A map $\lVert \cdot\rVert : V \to [0, \infty)$ is a complex norm if for any $\mathbf{a}, \mathbf{b} \in V$ and $\lambda \in \mathbb{C}$, the following hold: $\lVert \mathbf{a}\rVert \geq 0$, and the equality holds iff $\mathbf{a} = 0$; $\lVert \lambda \mathbf{a}\rVert = \lvert \lambda\rvert \lVert \mathbf{a}\rVert$; and $\lVert \mathbf{a} + \mathbf{b}\rVert \leq \lVert \mathbf{a}\rVert + \lVert \mathbf{b}\rVert$.
:::

::: definition:Normed Vector Space
Let $V$ be a vector space over $\mathbb{F} \in \{\mathbb{R}, \mathbb{C}\}$ and $\lVert \cdot\rVert$ be a norm on $V$. The pair $(V, \lVert \cdot\rVert)$ is a normed vector space.
:::

::: theorem:Norm Equivalence in Finite Dimensions
Let $V$ be a finite-dimensional real or complex vector space and $\lVert \cdot\rVert_{a}$, $\lVert \cdot\rVert_{b}$ be two norms on $V$. There exist constants $c, C > 0$ s.t. for any $\mathbf{x} \in V$, $c\lVert \mathbf{x}\rVert_{a} \leq \lVert \mathbf{x}\rVert_{b} \leq C\lVert \mathbf{x}\rVert_{a}$. Thus, any two norms on $V$ are equivalent.
:::

::: definition:Banach Space
Let $(V, \lVert \cdot\rVert)$ be a normed vector space. The space is a Banach space if it is [[Topology#^complete-metric-space|complete]] under its norm.
:::

::: definition:Bounded Linear Operator
Let $V$ and $W$ be normed vector spaces over the same field and $A : V \to W$ be a linear map. The operator $A$ is bounded if there exists $C \geq 0$ s.t. for any $\mathbf{x} \in V$, $\lVert A \mathbf{x}\rVert_{W} \leq C\lVert \mathbf{x}\rVert_{V}$. The vector space of bounded linear operators from $V$ to $W$ is denoted by $\mathcal{B}(V, W)$.
:::

::: definition:Operator Norm
Let $V$ and $W$ be normed vector spaces over the same field and $A \in \mathcal{B}(V, W)$. The operator norm of $A$ is $\lVert A\rVert := \underset{\lVert \mathbf{x}\rVert_{V} \leq 1}{\sup}\lVert A \mathbf{x}\rVert_{W}$.
:::

::: proposition
Let $V$ and $W$ be normed vector spaces over the same field and $A : V \to W$ be linear. The map $A$ is continuous iff it is bounded.
:::

::: definition:Continuous Dual Space
Let $V$ be a normed vector space over $\mathbb{F}$. The continuous dual space of $V$ is $V^{*} := \mathcal{B}(V, \mathbb{F})$.
:::

::: definition:Dual Norm
Let $V$ be a normed vector space and $f \in V^{*}$. The dual norm of $f$ is $\lVert f\rVert_{V^{*}} := \underset{\lVert \mathbf{x}\rVert_{V} \leq 1}{\sup}\lvert f(\mathbf{x})\rvert$.
:::

::: proposition
Let $V$ be a normed vector space. For any $f \in V^{*}$ and $\mathbf{x} \in V$, $\lvert f(\mathbf{x})\rvert \leq \lVert f\rVert_{V^{*}}\lVert \mathbf{x}\rVert_{V}$.
:::

::: proposition
Let $V$ be a normed vector space. The space $V^{*}$ is a Banach space under the dual norm, even if $V$ is not complete.
:::

::: remark
The algebraic dual $V^{\#}$ contains all linear functionals, whereas $V^{*}$ contains only continuous linear functionals. They coincide in finite dimensions, but may differ in infinite dimensions. The supremum in the dual norm need not be attained.
:::

::: definition:Dual Operator
Let $V$ and $W$ be normed vector spaces over the same field and $A \in \mathcal{B}(V, W)$. The dual operator of $A$ is $A' : W^{*} \to V^{*}$, where for any $f \in W^{*}$, $A'f := f \circ A$.
:::

::: proposition
Let $V$ and $W$ be normed vector spaces over the same field and $A \in \mathcal{B}(V, W)$. The dual operator $A'$ is bounded and linear, and $\lVert A'\rVert = \lVert A\rVert$.
:::

## Inner Product Space
::: definition:Real Inner Product
Let $V$ be a vector space over $\mathbb{R}$. A map $\langle \cdot, \cdot\rangle : V \times V \to \mathbb{R}$ is a real inner product if for any $\mathbf{a}, \mathbf{b}, \mathbf{c} \in V$ and $\lambda \in \mathbb{R}$, the following hold: $\langle \mathbf{a}, \mathbf{b}\rangle = \langle \mathbf{b}, \mathbf{a}\rangle$; $\langle \mathbf{a}, \mathbf{a}\rangle \geq 0$, and the equality holds iff $\mathbf{a} = 0$; and $\langle \mathbf{a}, \lambda \mathbf{b} + \mathbf{c}\rangle = \lambda \langle \mathbf{a}, \mathbf{b}\rangle + \langle \mathbf{a}, \mathbf{c}\rangle$.
:::

::: definition:Complex Inner Product
Let $V$ be a vector space over $\mathbb{C}$. A map $\langle \cdot, \cdot\rangle : V \times V \to \mathbb{C}$ is a complex inner product if for any $\mathbf{a}, \mathbf{b}, \mathbf{c} \in V$ and $\lambda \in \mathbb{C}$, the following hold: $\langle \mathbf{a}, \mathbf{b}\rangle = \overline{\langle \mathbf{b}, \mathbf{a}\rangle}$; $\langle \mathbf{a}, \mathbf{a}\rangle \geq 0$, and the equality holds iff $\mathbf{a} = 0$; and $\langle \mathbf{a}, \lambda \mathbf{b} + \mathbf{c}\rangle = \lambda \langle \mathbf{a}, \mathbf{b}\rangle + \langle \mathbf{a}, \mathbf{c}\rangle$.
:::

::: definition:Inner Product Space
Let $V$ be a vector space over $\mathbb{F} \in \{\mathbb{R}, \mathbb{C}\}$ and $\langle \cdot, \cdot\rangle$ be an inner product on $V$. The pair $(V, \langle \cdot, \cdot\rangle)$ is an inner product space.
:::

::: definition:Orthogonality
Let $V$ be an inner product space and $\mathbf{x}, \mathbf{y} \in V$. The vectors $\mathbf{x}$ and $\mathbf{y}$ are orthogonal, denoted by $\mathbf{x} \perp \mathbf{y}$, if $\langle \mathbf{x}, \mathbf{y}\rangle = 0$.
:::

::: definition:Orthogonal Complement of a Vector
Let $V$ be an inner product space and $\mathbf{x} \in V$. The orthogonal complement of $\mathbf{x}$ is $\mathbf{x}^{\perp} := \{\mathbf{y} \in V : \langle \mathbf{x}, \mathbf{y}\rangle = 0\}$.
:::

::: definition:Orthogonal Complement
Let $V$ be an inner product space and $M \subseteq V$. The orthogonal complement of $M$ is $M^{\perp} := \{\mathbf{y} \in V : \langle \mathbf{x}, \mathbf{y}\rangle = 0\text{ for any } \mathbf{x} \in M\}$.
:::

::: definition:Induced Norm
Let $V$ be an inner product space. For any $\mathbf{x} \in V$, the norm induced by the inner product is $\lVert \mathbf{x}\rVert := \langle \mathbf{x}, \mathbf{x}\rangle^{\frac{1}{2}}$.
:::

::: theorem:Cauchy-Schwarz Inequality
Let $V$ be a real or complex inner product space and $\mathbf{a}, \mathbf{b} \in V$. With the induced norm, $\lvert \langle \mathbf{a}, \mathbf{b}\rangle\rvert \leq \lVert \mathbf{a}\rVert\lVert \mathbf{b}\rVert$. Equality holds iff $\mathbf{a}$ and $\mathbf{b}$ are linearly dependent.
:::

*Proof.*
If $\mathbf{a} = 0$ or $\mathbf{b} = 0$, the equality holds. Assume $\mathbf{a} \neq 0$ and write $\mathbf{b} = \beta \mathbf{a} + \boldsymbol{\delta}$, where $\beta := \frac{\langle \mathbf{a}, \mathbf{b}\rangle}{\langle \mathbf{a}, \mathbf{a}\rangle}$ and $\boldsymbol{\delta} := \mathbf{b} - \beta \mathbf{a}$. Then $\langle \mathbf{a}, \boldsymbol{\delta}\rangle = 0$ and $\lVert \mathbf{b}\rVert^{2} = \lvert \beta\rvert^{2}\lVert \mathbf{a}\rVert^{2} + \lVert \boldsymbol{\delta}\rVert^{2}$. Thus, $\lvert \langle \mathbf{a}, \mathbf{b}\rangle\rvert^{2} = \lvert \beta\rvert^{2}\lVert \mathbf{a}\rVert^{4} \leq \lVert \mathbf{a}\rVert^{2}\lVert \mathbf{b}\rVert^{2}$. Equality holds iff $\boldsymbol{\delta} = 0$, i.e., $\mathbf{b} = \beta \mathbf{a}$.

::: proposition
Let $V$ be a real or complex inner product space. The induced norm satisfies the norm axioms, and for any $\mathbf{a}, \mathbf{b} \in V$, $\lVert \mathbf{a} + \mathbf{b}\rVert \leq \lVert \mathbf{a}\rVert + \lVert \mathbf{b}\rVert$.
:::

::: theorem:Parallelogram Identity
Let $V$ be a real or complex inner product space and $\mathbf{a}, \mathbf{b} \in V$. With the induced norm, $\lVert \mathbf{a} + \mathbf{b}\rVert^{2} + \lVert \mathbf{a} - \mathbf{b}\rVert^{2} = 2\lVert \mathbf{a}\rVert^{2} + 2\lVert \mathbf{b}\rVert^{2}$.
:::

::: definition:Hilbert Space
Let $H$ be a real or complex inner product space. The space is a Hilbert space if it is complete under its induced norm $\lVert \mathbf{x}\rVert := \langle \mathbf{x}, \mathbf{x}\rangle^{\frac{1}{2}}$.
:::

::: proposition
Let $V$ be a finite-dimensional real or complex inner product space. $V$ is a Hilbert space under its induced norm.
:::

::: proposition
Let $H$ be a Hilbert space. The maps $\langle \cdot, \cdot\rangle$ and $\lVert \cdot\rVert$ are continuous in the norm topology.
:::

::: proposition
Let $V$ be an inner product space and $M \subseteq V$. The set $M^{\perp}$ is a closed linear subspace of $V$ under the induced norm.
:::

::: definition:Convex Set
Let $V$ be a real or complex vector space and $E \subseteq V$. The set $E$ is convex if for any $\mathbf{x}, \mathbf{y} \in E$ and $t \in [0, 1]$, $(1 - t) \mathbf{x} + t \mathbf{y} \in E$.
:::

::: proposition
Let $H$ be a Hilbert space and $E \subseteq H$ be a nonempty closed convex set. There exists a unique $\mathbf{z} \in E$ s.t. $\lVert \mathbf{z}\rVert = \underset{\mathbf{x} \in E}{\min}\lVert \mathbf{x}\rVert$.
:::

::: theorem:Orthogonal Projection Theorem
Let $H$ be a Hilbert space and $M \subseteq H$ be a closed linear subspace. For any $\mathbf{x} \in H$, there exist unique $P \mathbf{x} \in M$ and $Q \mathbf{x} \in M^{\perp}$ s.t. $\mathbf{x} = P \mathbf{x} + Q \mathbf{x}$. The vectors $P \mathbf{x}$ and $Q \mathbf{x}$ are the unique nearest points to $\mathbf{x}$ in $M$ and $M^{\perp}$, respectively. The maps $P, Q : H \to H$ are linear, and for any $\mathbf{x} \in H$, $\lVert \mathbf{x}\rVert^{2} = \lVert P \mathbf{x}\rVert^{2} + \lVert Q \mathbf{x}\rVert^{2}$.
:::

::: corollary
Let $H$ be a Hilbert space and $M \subseteq H$ be a closed linear subspace. If $M \neq H$, then $M^{\perp}$ contains a nonzero vector.
:::

::: theorem:Riesz Representation Theorem
Let $H$ be a real or complex Hilbert space and $f \in H^{*}$. There exists a unique $\mathbf{y} \in H$ s.t. $\lVert f\rVert_{H^{*}} = \lVert \mathbf{y}\rVert_{H}$, and for any $\mathbf{x} \in H$, $f(\mathbf{x}) = \langle \mathbf{y}, \mathbf{x}\rangle$.
:::

::: definition:Riesz Map
Let $H$ be a real or complex Hilbert space. For any $\mathbf{x}, \mathbf{y} \in H$, the Riesz map $R_{H} : H \to H^{*}$ is defined by $(R_{H} \mathbf{y})(\mathbf{x}) := \langle \mathbf{y}, \mathbf{x}\rangle$.
:::

::: proposition
Let $H$ be a real or complex Hilbert space. The Riesz map $R_{H}$ is bijective, and for any $\mathbf{y} \in H$, $\lVert R_{H} \mathbf{y}\rVert_{H^{*}} = \lVert \mathbf{y}\rVert_{H}$. It is linear over $\mathbb{R}$ and conjugate-linear over $\mathbb{C}$, with $R_{H}(\lambda \mathbf{y} + \mathbf{z}) = \bar{\lambda}R_{H} \mathbf{y} + R_{H} \mathbf{z}$ in the complex case.
:::

::: definition:Adjoint Operator
Let $H$ and $K$ be Hilbert spaces over the same field and $A \in \mathcal{B}(H, K)$. The adjoint operator of $A$ is the unique bounded linear map $A^{*} : K \to H$ s.t. for any $\mathbf{x} \in H$ and $\mathbf{y} \in K$, $\langle A \mathbf{x}, \mathbf{y}\rangle_{K} = \langle \mathbf{x}, A^{*} \mathbf{y}\rangle_{H}$.
:::

::: proposition
Let $H$ and $K$ be Hilbert spaces over the same field and $A \in \mathcal{B}(H, K)$. The adjoint exists by the Riesz representation theorem and satisfies $R_{H} A^{*} = A' R_{K}$, or equivalently $A^{*} = R_{H}^{-1} A' R_{K}$.
:::

::: proposition
Let $H$, $K$, and $L$ be Hilbert spaces over the same field $\mathbb{F}$, $A, B \in \mathcal{B}(H, K)$, $C \in \mathcal{B}(K, L)$, and $\alpha \in \mathbb{F}$. $(A + B)^{*} = A^{*} + B^{*}$, $(\alpha A)^{*} = \bar{\alpha}A^{*}$, $(CA)^{*} = A^{*}C^{*}$, $(A^{*})^{*} = A$, and $\lVert A^{*}\rVert = \lVert A\rVert$. For $\mathbb{F} = \mathbb{R}$, $\bar{\alpha} = \alpha$.
:::

::: definition:Self-Adjoint Operator
Let $H$ be a real or complex Hilbert space and $A \in \mathcal{B}(H, H)$. The operator $A$ is self-adjoint if $A = A^{*}$.
:::

::: definition:Positive Semidefinite Operator
Let $H$ be a real or complex Hilbert space and $A \in \mathcal{B}(H, H)$ be self-adjoint. The operator $A$ is positive semidefinite, denoted by $A \succeq 0$, if for any $\mathbf{x} \in H$, $\langle A \mathbf{x}, \mathbf{x}\rangle \geq 0$.
:::

::: remark
For a self-adjoint operator $A$ on a complex Hilbert space, $\langle A \mathbf{x}, \mathbf{x}\rangle$ is real for every $\mathbf{x}$, so the inequality in the definition of positive semidefiniteness is well-defined.
:::

::: definition:Loewner Order
Let $H$ be a real or complex Hilbert space and $A, B \in \mathcal{B}(H, H)$ be self-adjoint. The Loewner order is $A \succeq B$ if $A - B \succeq 0$.
:::

::: remark
The Loewner order is a partial order on bounded self-adjoint operators. It is not a total order in general.
:::

## Example
### Real Vector Space
::: definition:$\ell^{p}$-Norm in $\mathbb{R}^{n}$
Let $\mathbf{a} \in \mathbb{R}^{n}$. The $\ell^{p}$-norm in $\mathbb{R}^{n}$ is $\lVert \mathbf{a}\rVert_{p} := (\sum_{i = 1}^{n}\lvert a_{i}\rvert^{p})^{\frac{1}{p}}$ for $1 \leq p < \infty$, and $\lVert \mathbf{a}\rVert_{\infty} := \underset{1 \leq i \leq n}{\max}\lvert a_{i}\rvert$.
:::

::: definition:Standard Inner Product in $\mathbb{R}^{n}$
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. The standard inner product in $\mathbb{R}^{n}$ is $\langle \mathbf{a}, \mathbf{b}\rangle := \mathbf{a}^{T} \mathbf{b} = \sum_{i = 1}^{n} a_{i} b_{i}$.
:::

::: remark
The standard inner product makes $\mathbb{R}^{n}$ a Hilbert space, with induced norm $\lVert \cdot\rVert_{2}$.
:::

::: definition:Outer Product in $\mathbb{R}^{n}$
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. The outer product in $\mathbb{R}^{n}$ is $\mathbf{a} \mathbf{b}^{T}$.
:::

::: proposition
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. $\lVert \mathbf{a} + \mathbf{b}\rVert_{2}^{2} = \lVert \mathbf{a}\rVert_{2}^{2} + \lVert \mathbf{b}\rVert_{2}^{2}$ iff $\langle \mathbf{a}, \mathbf{b}\rangle = 0$.
:::

::: proposition
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. If $\lVert \mathbf{a}\rVert_{2} = \lVert \mathbf{b}\rVert_{2}$, then $\langle \mathbf{a} + \mathbf{b}, \mathbf{a} - \mathbf{b}\rangle = 0$.
::: ^equal-norm-orthogonality

::: proposition
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. If $\mathbf{a} \neq 0$, then there exist $\beta \in \mathbb{R}$ and $\boldsymbol{\delta} \in \mathbb{R}^{n}$ s.t. $\mathbf{b} = \beta \mathbf{a} + \boldsymbol{\delta}$ and $\mathbf{a}^{T} \boldsymbol{\delta} = 0$, where $\beta = \frac{\mathbf{a}^{T} \mathbf{b}}{\mathbf{a}^{T} \mathbf{a}}$ and $\boldsymbol{\delta} = \mathbf{b} - \beta \mathbf{a}$.
:::

::: definition:$\cos \theta$
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n} \setminus \{0\}$. $\cos \theta := \frac{\mathbf{a}^{T} \mathbf{b}}{\lVert \mathbf{a}\rVert_{2}\lVert \mathbf{b}\rVert_{2}}$.
:::

::: remark
Cauchy-Schwarz inequality ensures that $\lvert \cos \theta\rvert \leq 1$.
:::

::: definition:Dual Norm in $\mathbb{R}^{n}$
Let $\mathbb{R}^{n}$ be equipped with a norm $\lVert \cdot\rVert$. Every continuous linear functional has the form $f_{\mathbf{v}}(\mathbf{x}) = \mathbf{v}^{T} \mathbf{x}$ for a unique $\mathbf{v} \in \mathbb{R}^{n}$. Under this identification, the dual norm is expressed as
$$
\lVert \mathbf{v}\rVert_{*} := \lVert f_{\mathbf{v}}\rVert_{(\mathbb{R}^{n})^{*}} = \underset{\lVert \mathbf{x}\rVert \leq 1}{\sup}\lvert \mathbf{v}^{T} \mathbf{x}\rvert = \underset{\lVert \mathbf{x}\rVert \leq 1}{\max}\lvert \mathbf{v}^{T} \mathbf{x}\rvert.
$$
:::

::: proposition
Let $p, q \in [1, \infty]$ and $\mathbf{z} \in \mathbb{R}^{n}$. Assume $\frac{1}{p} + \frac{1}{q} = 1$, with $\frac{1}{\infty} := 0$. $\lVert \mathbf{z}\rVert_{p, *} = \lVert \mathbf{z}\rVert_{q}$.
:::

::: proposition
Let $\lVert \cdot\rVert$ be a norm on $\mathbb{R}^{n}$ and $\lVert \cdot\rVert_{*}$ be its dual norm. For any $\mathbf{v}, \mathbf{x} \in \mathbb{R}^{n}$, $\lvert \mathbf{v}^{T} \mathbf{x}\rvert \leq \lVert \mathbf{v}\rVert_{*}\lVert \mathbf{x}\rVert$.
:::

::: proposition
Let $\lVert \cdot\rVert$ be a norm on $\mathbb{R}^{n}$, $\lVert \cdot\rVert_{*}$ be its dual norm, and $\lVert \cdot\rVert_{**}$ be the dual norm of $\lVert \cdot\rVert_{*}$. For any $\mathbf{x} \in \mathbb{R}^{n}$, $\lVert \mathbf{x}\rVert_{**} = \lVert \mathbf{x}\rVert$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. With the standard inner products, the adjoint operator of $\mathbf{A}$ is represented by $\mathbf{A}^{T}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. With the standard inner product, $\mathbf{A}$ is self-adjoint iff $\mathbf{A} = \mathbf{A}^{T}$.
:::

### Complex Vector Space
::: definition:$\ell^{p}$-Norm in $\mathbb{C}^{n}$
Let $\mathbf{a} \in \mathbb{C}^{n}$. The $\ell^{p}$-norm in $\mathbb{C}^{n}$ is $\lVert \mathbf{a}\rVert_{p} := (\sum_{i = 1}^{n}\lvert a_{i}\rvert^{p})^{\frac{1}{p}}$ for $1 \leq p < \infty$, and $\lVert \mathbf{a}\rVert_{\infty} := \underset{1 \leq i \leq n}{\max}\lvert a_{i}\rvert$.
:::

::: definition:Standard Inner Product in $\mathbb{C}^{n}$
Let $\mathbf{a}, \mathbf{b} \in \mathbb{C}^{n}$. The standard inner product in $\mathbb{C}^{n}$ is $\langle \mathbf{a}, \mathbf{b}\rangle := \mathbf{a}^{H} \mathbf{b} = \sum_{i = 1}^{n} \bar{a}_{i}b_{i}$.
:::

::: remark
The standard inner product makes $\mathbb{C}^{n}$ a Hilbert space, with induced norm $\lVert \cdot\rVert_{2}$.
:::

::: definition:Outer Product in $\mathbb{C}^{n}$
Let $\mathbf{a}, \mathbf{b} \in \mathbb{C}^{n}$. The outer product in $\mathbb{C}^{n}$ is $\mathbf{a} \mathbf{b}^{H}$.
:::

::: proposition
Let $\mathbf{a}, \mathbf{b} \in \mathbb{C}^{n}$. If $\langle \mathbf{a}, \mathbf{b}\rangle = 0$, then $\lVert \mathbf{a} + \mathbf{b}\rVert_{2}^{2} = \lVert \mathbf{a}\rVert_{2}^{2} + \lVert \mathbf{b}\rVert_{2}^{2}$.
::: ^complex-orthogonal-pythagorean

::: remark
The reverse of [[#^complex-orthogonal-pythagorean|the orthogonal Pythagorean identity]] is incorrect. If $\lVert \mathbf{a} + \mathbf{b}\rVert_{2}^{2} = \lVert \mathbf{a}\rVert_{2}^{2} + \lVert \mathbf{b}\rVert_{2}^{2}$, then $\operatorname{Re}(\mathbf{a}^{H} \mathbf{b}) = \operatorname{Re}(\mathbf{b}^{H} \mathbf{a}) = 0$.
:::

::: remark
[[#^equal-norm-orthogonality|The equal-norm orthogonality statement]] is incorrect in $\mathbb{C}^{n}$. If $\lVert \mathbf{a}\rVert_{2} = \lVert \mathbf{b}\rVert_{2}$, then $\langle \mathbf{a} + \mathbf{b}, \mathbf{a} - \mathbf{b}\rangle = 0$ does not always hold.
:::

::: definition:Dual Norm in $\mathbb{C}^{n}$
Let $\mathbb{C}^{n}$ be equipped with a norm $\lVert \cdot\rVert$. Every continuous complex-linear functional has the form $f_{\mathbf{v}}(\mathbf{x}) = \mathbf{v}^{H} \mathbf{x}$ for a unique $\mathbf{v} \in \mathbb{C}^{n}$. Under this identification, the dual norm is expressed as
$$
\lVert \mathbf{v}\rVert_{*} := \lVert f_{\mathbf{v}}\rVert_{(\mathbb{C}^{n})^{*}} = \underset{\lVert \mathbf{x}\rVert \leq 1}{\sup}\lvert \mathbf{v}^{H} \mathbf{x}\rvert = \underset{\lVert \mathbf{x}\rVert \leq 1}{\max}\lvert \mathbf{v}^{H} \mathbf{x}\rvert.
$$
:::

::: proposition
Let $p, q \in [1, \infty]$ and $\mathbf{z} \in \mathbb{C}^{n}$. Assume $\frac{1}{p} + \frac{1}{q} = 1$, with $\frac{1}{\infty} := 0$. $\lVert \mathbf{z}\rVert_{p, *} = \lVert \mathbf{z}\rVert_{q}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, k}$. With the standard inner products, the adjoint operator of $\mathbf{A}$ is represented by its conjugate transpose $\mathbf{A}^{H} = \bar{\mathbf{A}}^{T}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. With the standard inner product, $\mathbf{A}$ is self-adjoint iff $\mathbf{A} = \mathbf{A}^{H}$, i.e., $\mathbf{A}$ is Hermitian.
:::

### Matrix Space
::: definition:Trace Inner Product
Let $\mathbf{X}, \mathbf{Y} \in \mathbb{R}^{n, k}$. The trace inner product on $\mathbb{R}^{n, k}$ is $\langle \mathbf{X}, \mathbf{Y}\rangle := \operatorname{tr}(\mathbf{X}^{T} \mathbf{Y}) = \sum_{i = 1}^{n}\sum_{j = 1}^{k}X_{ij}Y_{ij}$. For $\mathbb{S}^{n} := \{\mathbf{X} \in \mathbb{R}^{n, n} : \mathbf{X} = \mathbf{X}^{T}\}$ and any $\mathbf{A}, \mathbf{B} \in \mathbb{S}^{n}$, the trace inner product is $\langle \mathbf{A}, \mathbf{B}\rangle = \operatorname{tr}(\mathbf{A} \mathbf{B})$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$, $\mathbf{B} \in \mathbb{R}^{k, n}$, and $\mathbf{C}, \mathbf{D} \in \mathbb{R}^{n, n}$. $\operatorname{tr}(\mathbf{A} \mathbf{B}) = \operatorname{tr}(\mathbf{B} \mathbf{A})$, $\operatorname{tr}(\mathbf{A} \mathbf{B} \mathbf{C}) = \operatorname{tr}(\mathbf{B} \mathbf{C} \mathbf{A}) = \operatorname{tr}(\mathbf{C} \mathbf{A} \mathbf{B})$, and $\operatorname{tr}(\mathbf{D}) = \operatorname{tr}(\mathbf{D}^{T})$.
:::

::: definition:Complex Trace Inner Product
Let $\mathbf{X}, \mathbf{Y} \in \mathbb{C}^{n, k}$. The trace inner product on $\mathbb{C}^{n, k}$ is $\langle \mathbf{X}, \mathbf{Y}\rangle := \operatorname{tr}(\mathbf{X}^{H} \mathbf{Y}) = \sum_{i = 1}^{n}\sum_{j = 1}^{k} \bar{X}_{ij}Y_{ij}$.
:::

::: proposition
Let $\mathbb{F} \in \{\mathbb{R}, \mathbb{C}\}$. The matrix space $\mathbb{F}^{n, k}$ with its trace inner product is a Hilbert space. Its induced norm is the Frobenius norm $\lVert \mathbf{X}\rVert_{F} := (\sum_{i = 1}^{n}\sum_{j = 1}^{k} \lvert X_{ij}\rvert^{2})^{\frac{1}{2}}$.
:::
