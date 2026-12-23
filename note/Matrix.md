## Eigenvalue and Eigenspace
::: definition:Eigenspace
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. The eigenspace corresponding to $\lambda$ is $E_{\lambda} := \{\mathbf{x} \in \mathbb{C}^{n} : \mathbf{A} \mathbf{x} = \lambda \mathbf{x}\}$.
:::

::: definition:Characteristic Polynomial
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. The characteristic polynomial of $\mathbf{A}$ is $p_{\mathbf{A}}(z) := \det(z \mathbf{I} - \mathbf{A})$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. $\lambda$ is an eigenvalue of $\mathbf{A}$ iff $p_{\mathbf{A}}(\lambda) = 0$.
:::

::: definition:Algebraic Multiplicity
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. The algebraic multiplicity of $\lambda$ is its multiplicity as a root of $p_{\mathbf{A}}(z) = \det(z \mathbf{I} - \mathbf{A})$.
:::

::: definition:Geometric Multiplicity
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. The geometric multiplicity of $\lambda$ is $\dim E_{\lambda} = \dim\operatorname{null}(\mathbf{A} - \lambda \mathbf{I})$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ has $n$ eigenvalues, counted with algebraic multiplicity. In particular, if the roots of $p_{\mathbf{A}}$ are simple, then $\mathbf{A}$ has $n$ distinct eigenvalues.
:::

::: definition:Simple Eigenvalue
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. $\lambda$ is a simple eigenvalue if its algebraic multiplicity is $1$.
:::

::: definition:Defective Eigenvalue
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. $\lambda$ is a defective eigenvalue if its algebraic multiplicity exceeds its geometric multiplicity.
:::

::: definition:Defective Matrix
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ is a defective matrix if it has at least one defective eigenvalues.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda_{1}, \ldots, \lambda_{n}$ be the eigenvalues of $\mathbf{A}$, counted with algebraic multiplicity. $\det(\mathbf{A}) = \prod_{j = 1}^{n} \lambda_{j}$ and $\operatorname{tr}(\mathbf{A}) = \sum_{j = 1}^{n} \lambda_{j}$.
:::

*Proof.*
From the characteristic polynomial $p_{\mathbf{A}}(z) = \det(z \mathbf{I} - \mathbf{A})$ and its factorization $p_{\mathbf{A}}(z) = \prod_{j = 1}^{n}(z - \lambda_{j})$, setting $z = 0$ gives $\det(-\mathbf{A}) = (-1)^{n}\det(\mathbf{A}) = (-1)^{n}\prod_{j = 1}^{n}\lambda_{j}$, so $\det(\mathbf{A}) = \prod_{j = 1}^{n}\lambda_{j}$. For the trace, the coefficient of $z^{n - 1}$ in $p_{\mathbf{A}}(z) = \det(z \mathbf{I} - \mathbf{A})$ is $-\sum_{j = 1}^{n}A_{jj} = -\operatorname{tr}(\mathbf{A})$. From the factored form, the coefficient of $z^{n - 1}$ is $-\sum_{j = 1}^{n}\lambda_{j}$. Thus $\operatorname{tr}(\mathbf{A}) = \sum_{j = 1}^{n}\lambda_{j}$.

::: definition:Orthogonal Matrix
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$. $\mathbf{Q}$ is an orthogonal matrix if the columns of $\mathbf{Q}$ are orthonormal.
:::

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$. $\mathbf{Q}$ is an orthogonal matrix iff $\mathbf{Q}^{T} \mathbf{Q} = \mathbf{I}$.
::: ^orthogonal-qtq-characterization

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$. $\mathbf{Q}$ is an orthogonal matrix iff for any $\mathbf{x} \in \mathbb{R}^{n}$, $\lVert \mathbf{Q} \mathbf{x}\rVert_{2} = \lVert \mathbf{x}\rVert_{2}$.
::: ^orthogonal-norm-preservation

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$. If $\mathbf{Q}$ is an orthogonal matrix, then for any $\mathbf{x}, \mathbf{y} \in \mathbb{R}^{n}$, $\lVert \mathbf{Q} \mathbf{x} - \mathbf{Q} \mathbf{y}\rVert_{2} = \lVert \mathbf{x} - \mathbf{y}\rVert_{2}$.
::: ^orthogonal-distance-preservation

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}^{n}$. Assume $f(0) = 0$ and $\lVert f(\mathbf{x}) - f(\mathbf{y})\rVert_{2} = \lVert \mathbf{x} - \mathbf{y}\rVert_{2}$ for any $\mathbf{x}, \mathbf{y} \in \mathbb{R}^{n}$. There exists an orthogonal matrix $\mathbf{Q}$ s.t. for any $\mathbf{x} \in \mathbb{R}^{n}$, $f(\mathbf{x}) = \mathbf{Q} \mathbf{x}$.
::: ^proposition-cba0f1

*Proof.*
Let $\mathbf{e}_{1}, \mathbf{e}_{2}, \ldots, \mathbf{e}_{n}$ be the standard basis of $\mathbb{R}^{n}$.
$$
\begin{aligned}
\lVert f(\mathbf{e}_{i}) - f(\mathbf{e}_{j})\rVert_{2} = \lVert \mathbf{e}_{i} - \mathbf{e}_{j}\rVert_{2}& \implies (f(\mathbf{e}_{i}) - f(\mathbf{e}_{j}))^{T}(f(\mathbf{e}_{i}) - f(\mathbf{e}_{j})) = (\mathbf{e}_{i} - \mathbf{e}_{j})^{T}(\mathbf{e}_{i} - \mathbf{e}_{j})\\
& \implies f(\mathbf{e}_{i})^{T}f(\mathbf{e}_{i}) + f(\mathbf{e}_{j})^{T}f(\mathbf{e}_{j}) - 2f(\mathbf{e}_{i})^{T}f(\mathbf{e}_{j}) = \mathbf{e}_{i}^{T} \mathbf{e}_{i} + \mathbf{e}_{j}^{T} \mathbf{e}_{j} - 2 \mathbf{e}_{i}^{T} \mathbf{e}_{j}\\
& \implies f(\mathbf{e}_{i})^{T}f(\mathbf{e}_{j}) = \mathbf{e}_{i}^{T} \mathbf{e}_{j}\\
\end{aligned}.
$$
This implies that $f(\mathbf{e}_{1}), f(\mathbf{e}_{2}), \ldots, f(\mathbf{e}_{n})$ form an orthonormal basis. And it is obvious that $\mathbf{Q} = \begin{pmatrix} f(\mathbf{e}_{1}) & f(\mathbf{e}_{2}) & \cdots & f(\mathbf{e}_{n}) \end{pmatrix}$.

::: remark
[[#^proposition-cba0f1|Proposition 15]] is a stronger converse to [[#^orthogonal-distance-preservation|Proposition 14]].
:::

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$. If $\mathbf{Q}$ is an orthogonal matrix, then $\det(\mathbf{Q}) = \pm 1$.
::: ^orthogonal-determinant

::: remark
For [[#^orthogonal-determinant|Proposition 16]], if $\det(\mathbf{Q}) = 1$, the columns of $\mathbf{Q}$ have positive orientation; if $\det(\mathbf{Q}) = -1$, the columns of $\mathbf{Q}$ have negative orientation.
:::

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$ and $\lambda \in \mathbb{C}$. If $\mathbf{Q}$ is an orthogonal matrix and $\lambda$ is an eigenvalue of $\mathbf{Q}$, then $\lvert \lambda\rvert = 1$.
::: ^orthogonal-eigenvalue-modulus

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$ and $\lambda \in \mathbb{C}$. If $\mathbf{Q}$ is an orthogonal matrix and $\lambda$ is an eigenvalue of $\mathbf{Q}$, then $\frac{1}{\lambda}$ is an eigenvalue of $\mathbf{Q}^{T}$.
::: ^orthogonal-transpose-reciprocal-eigenvalue

::: proposition
Let $\mathbf{Q} \in \mathbb{R}^{n, n}$, $\lambda_{i}, \lambda_{j} \in \mathbb{C}$, and $\mathbf{v}, \mathbf{w} \in \mathbb{C}^{n}$. If $\mathbf{Q}$ is an orthogonal matrix, $\lambda_{i}$ and $\lambda_{j}$ are distinct eigenvalues of $\mathbf{Q}$, and $\mathbf{v}, \mathbf{w}$ are eigenvectors corresponding to $\lambda_{i}$ and $\lambda_{j}$, then $\mathbf{v}^{H} \mathbf{w} = \mathbf{w}^{H} \mathbf{v} = 0$.
::: ^orthogonal-distinct-eigenvectors

*Proof.*
$$
\lambda_{i} \mathbf{w}^{H} \mathbf{v} = \mathbf{w}^{H} \lambda_{i} \mathbf{v} = \mathbf{w}^{H} \mathbf{Q} \mathbf{v} = (\mathbf{Q}^{T} \mathbf{w})^{H} \mathbf{v} = (\lambda_{j}^{-1} \mathbf{w})^{H} \mathbf{v} = \lambda_{j} \mathbf{w}^{H} \mathbf{v},
$$
implying that $\mathbf{v}^{H} \mathbf{w} = \mathbf{w}^{H} \mathbf{v} = 0$.

::: definition:Unitary Matrix
Let $\mathbf{Q} \in \mathbb{C}^{n, n}$. $\mathbf{Q}$ is a unitary matrix if the columns of $\mathbf{Q}$ are orthonormal.
:::

::: remark
[[#^orthogonal-qtq-characterization|Proposition 12]], [[#^orthogonal-norm-preservation|Proposition 13]], [[#^orthogonal-distance-preservation|Proposition 14]], [[#^orthogonal-eigenvalue-modulus|Proposition 17]], [[#^orthogonal-transpose-reciprocal-eigenvalue|Proposition 18]], and [[#^orthogonal-distinct-eigenvectors|Proposition 19]] follow if $^{T}$ is changed to $^{H}$.
:::

::: definition:Similarity Transformation
Let $\mathbf{A}, \mathbf{X} \in \mathbb{C}^{n, n}$. Assume $\mathbf{X}$ is nonsingular. The similarity transformation of $\mathbf{A}$ by $\mathbf{X}$ is the map $f(\mathbf{A}) := \mathbf{X}^{-1} \mathbf{A} \mathbf{X}$.
:::

::: proposition
Let $\mathbf{A}, \mathbf{X} \in \mathbb{C}^{n, n}$. Assume $\mathbf{X}$ is nonsingular. The matrices $\mathbf{A}$ and $\mathbf{X}^{-1} \mathbf{A} \mathbf{X}$ have the same characteristic polynomial, eigenvalues, algebraic multiplicities and geometric multiplicities.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\lambda \in \mathbb{C}$. Assume $\lambda$ is an eigenvalue of $\mathbf{A}$. The algebraic multiplicity of $\lambda$ is at least as great as its geometric multiplicity.
:::

*Proof.*
Let $m$ be the geometric multiplicity of $\lambda$ for $\mathbf{A}$. Form a matrix $\hat{\mathbf{V}} \in \mathbb{C}^{n, m}$ whose $m$ columns constitute an orthonormal basis of the eigenspace $\{\mathbf{x} : \mathbf{A} \mathbf{x} = \lambda \mathbf{x}\}$. Extend $\hat{\mathbf{V}}$ to a square unitary matrix $\mathbf{V} \in \mathbb{C}^{n, n}$. Then $\mathbf{B} := \mathbf{V}^{H} \mathbf{A} \mathbf{V} = \begin{pmatrix} \lambda \mathbf{I}_{m} & \mathbf{C} \\ 0 & \mathbf{D} \end{pmatrix}$, where $\mathbf{C} \in \mathbb{C}^{m, n - m}$ and $\mathbf{D} \in \mathbb{C}^{n - m, n - m}$. $\det(z \mathbf{I}_{n} - \mathbf{B}) = \det(z \mathbf{I}_{m} - \lambda \mathbf{I}_{m})\det(z \mathbf{I}_{n - m} - \mathbf{D}) = (z - \lambda)^{m} \det(z \mathbf{I}_{n - m} - \mathbf{D})$. Therefore the algebraic multiplicity of $\lambda$ as an eigenvalue of $\mathbf{B}$ is at least $m$. Since similarity transformations preserve multiplicities, the same is true for $\mathbf{A}$.

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ is nondefective iff there exist a nonsingular matrix $\mathbf{X} \in \mathbb{C}^{n, n}$ and a diagonal matrix $\boldsymbol{\Lambda} \in \mathbb{C}^{n, n}$ s.t. $\mathbf{A} = \mathbf{X} \boldsymbol{\Lambda} \mathbf{X}^{-1}$.
:::

*Proof.*
Sufficiency: Given $\mathbf{A} = \mathbf{X} \boldsymbol{\Lambda} \mathbf{X}^{-1}$, $\boldsymbol{\Lambda}$ is diagonal and therefore nondefective. Since similarity transformations preserve eigenvalues and multiplicities, $\mathbf{A}$ is nondefective. Necessity: A nondefective matrix has $n$ linearly independent eigenvectors, since each eigenvalue contributes as many independent eigenvectors as its algebraic multiplicity. Form $\mathbf{X}$ from these $n$ eigenvectors. Then $\mathbf{X}$ is nonsingular and $\mathbf{A} = \mathbf{X} \boldsymbol{\Lambda} \mathbf{X}^{-1}$.

::: theorem:Schur Factorization
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. There exist a unitary matrix $\mathbf{Q}$ and an upper-triangular matrix $\mathbf{T}$ s.t. $\mathbf{A} = \mathbf{Q} \mathbf{T} \mathbf{Q}^{H}$, and the eigenvalues of $\mathbf{A}$ appear on the diagonal of $\mathbf{T}$.
:::

*Proof.*
By induction on $n$. The case $n = 1$ is trivial. Suppose $n \geq 2$. Let $\mathbf{x}$ be an eigenvector of $\mathbf{A}$ with eigenvalue $\lambda$. Normalize $\mathbf{x}$ and let it be the first column of a unitary matrix $\mathbf{U}$. Then $\mathbf{U}^{H} \mathbf{A} \mathbf{U} = \begin{pmatrix} \lambda & \mathbf{B} \\ 0 & \mathbf{C} \end{pmatrix}$. By the inductive hypothesis, $\mathbf{C}$ has a Schur factorization $\mathbf{C} = \mathbf{V} \mathbf{T} \mathbf{V}^{H}$. Set $\mathbf{Q} := \mathbf{U} \begin{pmatrix} 1 & 0 \\ 0 & \mathbf{V} \end{pmatrix}$. Then $\mathbf{Q}^{H} \mathbf{A} \mathbf{Q} = \begin{pmatrix} \lambda & \mathbf{B} \mathbf{V} \\ 0 & \mathbf{T} \end{pmatrix}$, which is upper-triangular.

::: definition:Hermitian Matrix
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ is Hermitian if $\mathbf{A} = \mathbf{A}^{H}$.
:::

::: definition:Symmetric Matrix
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. $\mathbf{A}$ is symmetric if $\mathbf{A} = \mathbf{A}^{T}$.
:::

::: definition:Normal Matrix
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ is a normal matrix if $\mathbf{A}^{H} \mathbf{A} = \mathbf{A} \mathbf{A}^{H}$.
:::

::: remark
For real matrices, symmetry and Hermitian symmetry coincide. Every Hermitian matrix is normal since $\mathbf{A}^{H} \mathbf{A} = \mathbf{A}^{2} = \mathbf{A} \mathbf{A}^{H}$.
:::

::: theorem:Spectral Theorem
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. $\mathbf{A}$ is normal iff there exist a unitary matrix $\mathbf{Q} \in \mathbb{C}^{n, n}$ and a diagonal matrix $\boldsymbol{\Lambda} \in \mathbb{C}^{n, n}$ s.t. $\mathbf{A} = \mathbf{Q} \boldsymbol{\Lambda} \mathbf{Q}^{H}$.
:::

*Proof.*
If $\mathbf{A} = \mathbf{Q} \boldsymbol{\Lambda} \mathbf{Q}^{H}$, then
$$
\mathbf{A}^{H} \mathbf{A} = \mathbf{Q} \boldsymbol{\Lambda}^{H} \boldsymbol{\Lambda} \mathbf{Q}^{H} = \mathbf{Q} \boldsymbol{\Lambda} \boldsymbol{\Lambda}^{H} \mathbf{Q}^{H} = \mathbf{A} \mathbf{A}^{H}.
$$
Conversely, assume $\mathbf{A}$ is normal. By Schur factorization, $\mathbf{A} = \mathbf{Q} \mathbf{T} \mathbf{Q}^{H}$ with $\mathbf{Q}$ unitary and $\mathbf{T}$ upper-triangular. Since $\mathbf{T}^{H} \mathbf{T} = \mathbf{Q}^{H} \mathbf{A}^{H} \mathbf{A} \mathbf{Q} = \mathbf{Q}^{H} \mathbf{A} \mathbf{A}^{H} \mathbf{Q} = \mathbf{T} \mathbf{T}^{H}$, comparison of the $(1, 1)$ entries gives $\lvert T_{11}\rvert^{2} = \sum_{j = 1}^{n} \lvert T_{1j}\rvert^{2}$. Hence $T_{1j} = 0$ for $j > 1$, so $\mathbf{T} = \operatorname{diag}(T_{11}, \mathbf{T}_{1})$ with $\mathbf{T}_{1}$ upper-triangular and normal. Induction on $n$ shows that $\mathbf{T}$ is diagonal, giving the required factorization.

::: lemma
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. If $\mathbf{A}$ is Hermitian, then all eigenvalues of $\mathbf{A}$ are real.
::: ^symmetric-real-eigenvalues

*Proof.*
If $\mathbf{A} \mathbf{v} = \lambda \mathbf{v}$ and $\mathbf{v} \neq 0$, then $\lambda = \frac{\mathbf{v}^{H} \mathbf{A} \mathbf{v}}{\mathbf{v}^{H} \mathbf{v}}$. Since $\overline{\mathbf{v}^{H} \mathbf{A} \mathbf{v}} = \mathbf{v}^{H} \mathbf{A}^{H} \mathbf{v} = \mathbf{v}^{H} \mathbf{A} \mathbf{v}$, the numerator is real, so $\lambda \in \mathbb{R}$.

::: lemma
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\lambda, \mu \in \mathbb{R}$, and $\mathbf{u}, \mathbf{v} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is Hermitian, $\lambda \neq \mu$, and $\mathbf{u}, \mathbf{v}$ are eigenvectors corresponding to $\lambda, \mu$, respectively. $\mathbf{u}^{H} \mathbf{v} = \mathbf{v}^{H} \mathbf{u} = 0$.
::: ^symmetric-distinct-eigenvectors

*Proof.*
$\lambda \mathbf{u}^{H} \mathbf{v} = (\mathbf{A} \mathbf{u})^{H} \mathbf{v} = \mathbf{u}^{H} \mathbf{A} \mathbf{v} = \mu \mathbf{u}^{H} \mathbf{v}$. Since $\lambda \neq \mu$, $\mathbf{u}^{H} \mathbf{v} = \mathbf{v}^{H} \mathbf{u} = 0$.

::: corollary
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$. There exist a real orthogonal matrix $\mathbf{Q} \in \mathbb{R}^{n, n}$ and a real diagonal matrix $\boldsymbol{\Lambda} \in \mathbb{R}^{n, n}$ s.t. $\mathbf{A} = \mathbf{Q} \boldsymbol{\Lambda} \mathbf{Q}^{T}$.
:::

*Proof.*
Regard $\mathbf{A}$ as a complex Hermitian matrix. The spectral theorem, together with [[#^symmetric-real-eigenvalues|Lemma 30]] and [[#^symmetric-distinct-eigenvectors|Lemma 31]], gives the required real orthogonal factorization.

::: theorem:Rayleigh–Ritz Theorem
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and its eigenvalues satisfy $\lambda_{1} \geq \lambda_{2} \geq \cdots \geq \lambda_{n}$. For any $\mathbf{x} \in \mathbb{R}^{n} \setminus \{0\}$, $\lambda_{n} \leq \frac{\mathbf{x}^{T} \mathbf{A} \mathbf{x}}{\mathbf{x}^{T} \mathbf{x}} \leq \lambda_{1}$. Moreover, $\lambda_{1} = \underset{\lVert \mathbf{x}\rVert_{2} = 1}{\max} \mathbf{x}^{T} \mathbf{A} \mathbf{x}$ and $\lambda_{n} = \underset{\lVert \mathbf{x}\rVert_{2} = 1}{\min} \mathbf{x}^{T} \mathbf{A} \mathbf{x}$.
:::

*Proof.*
Set $r(\mathbf{x}) := \frac{\mathbf{x}^{T} \mathbf{A} \mathbf{x}}{\mathbf{x}^{T} \mathbf{x}}$ for $\mathbf{x} \neq 0$, the Rayleigh quotient. By the spectral theorem, choose an orthonormal eigenbasis $\mathbf{q}_{1}, \ldots, \mathbf{q}_{n}$ and write $\mathbf{x} = \sum_{j = 1}^{n} c_{j} \mathbf{q}_{j}$. Then
$$
r(\mathbf{x}) = \frac{\sum_{j = 1}^{n} \lambda_{j} c_{j}^{2}}{\sum_{j = 1}^{n} c_{j}^{2}}.
$$
This is a weighted average of the eigenvalues, so $\lambda_{n} \leq r(\mathbf{x}) \leq \lambda_{1}$. Taking $\mathbf{x} = \mathbf{q}_{1}$ and $\mathbf{x} = \mathbf{q}_{n}$ attains the upper and lower bounds, respectively. On the unit sphere, $r(\mathbf{x}) = \mathbf{x}^{T} \mathbf{A} \mathbf{x}$, proving both extremal formulas.
In particular, $r(\mathbf{q}) = \lambda$ whenever $\mathbf{A} \mathbf{q} = \lambda \mathbf{q}$ and $\mathbf{q} \neq 0$. Differentiation gives $\nabla r(\mathbf{x}) = \frac{2}{\mathbf{x}^{T} \mathbf{x}}(\mathbf{A} \mathbf{x} - r(\mathbf{x}) \mathbf{x})$, so $\nabla r(\mathbf{q}) = 0$ at every eigenvector. Since $r$ is smooth near any nonzero eigenvector $\mathbf{q}$, Taylor expansion gives $r(\mathbf{x}) - r(\mathbf{q}) = O(\lVert \mathbf{x} - \mathbf{q}\rVert_{2}^{2})$ as $\mathbf{x} \to \mathbf{q}$.

::: definition:Definiteness of Symmetric Matrices
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$. $\mathbf{A}$ is positive definite if for any $\mathbf{x} \in \mathbb{R}^{n} \setminus \{0\}$, $\mathbf{x}^{T} \mathbf{A} \mathbf{x} > 0$, and positive semidefinite if for any $\mathbf{x} \in \mathbb{R}^{n}$, $\mathbf{x}^{T} \mathbf{A} \mathbf{x} \geq 0$. $\mathbf{A}$ is negative definite or negative semidefinite if $-\mathbf{A}$ is positive definite or positive semidefinite, respectively. $\mathbf{A}$ is indefinite if there exist $\mathbf{x}, \mathbf{y} \in \mathbb{R}^{n}$ s.t. $\mathbf{x}^{T} \mathbf{A} \mathbf{x} > 0$ and $\mathbf{y}^{T} \mathbf{A} \mathbf{y} < 0$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$. $\mathbf{A}$ is positive semidefinite iff all eigenvalues of $\mathbf{A}$ are nonnegative.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. $\mathbf{A}$ is symmetric positive semidefinite iff there exists $\mathbf{B} \in \mathbb{R}^{n, n}$ s.t. $\mathbf{A} = \mathbf{B}^{T} \mathbf{B}$. In this case, $\mathbf{A}$ has a unique symmetric positive semidefinite square root $\mathbf{A}^{\frac{1}{2}}$.
:::

*Proof.*
If $\mathbf{A} = \mathbf{B}^{T} \mathbf{B}$, then $\mathbf{A} = \mathbf{A}^{T}$ and $\mathbf{x}^{T} \mathbf{A} \mathbf{x} = \lVert \mathbf{B} \mathbf{x}\rVert_{2}^{2} \geq 0$ for any $\mathbf{x} \in \mathbb{R}^{n}$. Conversely, if $\mathbf{A}$ is symmetric positive semidefinite, its spectral decomposition is $\mathbf{A} = \mathbf{U} \boldsymbol{\Lambda} \mathbf{U}^{T}$ with $\boldsymbol{\Lambda} = \operatorname{diag}(\lambda_{1}, \ldots, \lambda_{n})$ and $\lambda_{j} \geq 0$. Set $\mathbf{C} := \mathbf{U} \operatorname{diag}(\lambda_{1}^{\frac{1}{2}}, \ldots, \lambda_{n}^{\frac{1}{2}}) \mathbf{U}^{T}$. Then $\mathbf{C}$ is symmetric positive semidefinite and $\mathbf{C}^{2} = \mathbf{A}$. Taking $\mathbf{B} = \mathbf{C}$ gives $\mathbf{A} = \mathbf{B}^{T} \mathbf{B}$.
For uniqueness, let $\mathbf{D}$ be any symmetric positive semidefinite matrix with $\mathbf{D}^{2} = \mathbf{A}$. Since $\mathbf{D} \mathbf{A} = \mathbf{D}^{3} = \mathbf{A} \mathbf{D}$, each eigenspace $E_{\lambda}$ of $\mathbf{A}$ is invariant under $\mathbf{D}$. The restriction of $\mathbf{D}$ to $E_{\lambda}$ is symmetric positive semidefinite, and its eigenvalues $\mu$ satisfy $\mu^{2} = \lambda$. Hence it equals $\lambda^{\frac{1}{2}} \mathbf{I}$ on $E_{\lambda}$. This determines $\mathbf{D}$ uniquely and gives $\mathbf{D} = \mathbf{C} = \mathbf{A}^{\frac{1}{2}}$.

::: definition:Definiteness of Hermitian Matrices
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{H}$. $\mathbf{A}$ is positive definite if for any $\mathbf{x} \in \mathbb{C}^{n} \setminus \{0\}$, $\mathbf{x}^{H} \mathbf{A} \mathbf{x} > 0$, and positive semidefinite if for any $\mathbf{x} \in \mathbb{C}^{n}$, $\mathbf{x}^{H} \mathbf{A} \mathbf{x} \geq 0$. $\mathbf{A}$ is negative definite or negative semidefinite if $-\mathbf{A}$ is positive definite or positive semidefinite, respectively. $\mathbf{A}$ is indefinite if there exist $\mathbf{x}, \mathbf{y} \in \mathbb{C}^{n}$ s.t. $\mathbf{x}^{H} \mathbf{A} \mathbf{x} > 0$ and $\mathbf{y}^{H} \mathbf{A} \mathbf{y} < 0$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. If $\mathbf{A}$ is Hermitian positive definite, then the eigenvalues of $\mathbf{A}$ are positive real numbers.
:::

::: theorem:Cholesky Factorization
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. If $\mathbf{A}$ is Hermitian positive definite, then $\mathbf{A}$ has a unique Cholesky factorization $\mathbf{A} = \mathbf{R}^{H} \mathbf{R}$, where $\mathbf{R} \in \mathbb{C}^{n, n}$ is upper-triangular with positive diagonal entries $R_{jj} > 0$.
::: ^cholesky-factorization

*Proof.*
Existence: Write $\mathbf{A} = \begin{pmatrix} A_{11} & \mathbf{w}^{H} \\ \mathbf{w} & \mathbf{K} \end{pmatrix}$ with $A_{11} > 0$. Set $\alpha := A_{11}^{\frac{1}{2}}$. Then $\mathbf{A} = \mathbf{R}_{1}^{H} \mathbf{A}_{1} \mathbf{R}_{1}$ where $\mathbf{R}_{1} := \begin{pmatrix} \alpha & \frac{\mathbf{w}^{H}}{\alpha} \\ 0 & \mathbf{I} \end{pmatrix}$ and $\mathbf{A}_{1} := \begin{pmatrix} 1 & 0 \\ 0 & \mathbf{K} - \frac{\mathbf{w} \mathbf{w}^{H}}{A_{11}} \end{pmatrix}$. The submatrix $\mathbf{K} - \frac{\mathbf{w} \mathbf{w}^{H}}{A_{11}}$ is positive definite since it is an $(n - 1) \times (n - 1)$ principal submatrix of $\mathbf{R}_{1}^{-H} \mathbf{A} \mathbf{R}_{1}^{-1}$. By induction, all submatrices $\mathbf{A}_{j}$ that appear are positive definite, so the process cannot break down, giving $\mathbf{A} = \mathbf{R}^{H} \mathbf{R}$.
Uniqueness: At each step, $\alpha = A_{11}^{\frac{1}{2}}$ is uniquely determined, which determines the first row of $\mathbf{R}_{1}$. By induction, the factorization of each $\mathbf{A}_{j}$ is unique, so $\mathbf{R}$ is unique.

## Singular Value Decomposition
::: theorem:Singular Value Decomposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. There exist orthogonal matrices $\mathbf{U} \in \mathbb{R}^{n, n}$, orthogonal matrix $\mathbf{V} \in \mathbb{R}^{k, k}$ and diagonal matrix
$$
\boldsymbol{\Sigma} = \begin{pmatrix}\sigma_{1}&0&\cdots&0\\0&\sigma_{2}&\cdots&0\\\vdots&\vdots&\ddots&\vdots\\0&0&\cdots&\sigma_{p}\\0&0&\cdots&0\\\vdots&\vdots&\ddots&\vdots\\0&0&\cdots&0\end{pmatrix} \in \mathbb{R}^{n, k}
$$
s.t. $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$, where $\sigma_{1} \geq \sigma_{2} \geq \cdots \geq \sigma_{p} \geq 0$ and $p := \min\{n, k\}$. The singular values $\sigma_{j}$ are uniquely determined. For $p < j \leq k$, set $\sigma_{j} := 0$.
::: ^singular-value-decomposition

*Proof.*
Let $\sigma_{1} := \lVert \mathbf{A}\rVert_{2}$. Consider $f(\mathbf{v}) := \lVert \mathbf{A} \mathbf{v}\rVert_{2}$ on $\{\mathbf{v} \in \mathbb{R}^{k} : \lVert \mathbf{v}\rVert_{2} = 1\}$. Since $f$ is continuous and $\{\mathbf{v} \in \mathbb{R}^{k} : \lVert \mathbf{v}\rVert_{2} = 1\}$ is compact, there exists $\mathbf{v}_{1} \in \mathbb{R}^{k}$ with $\lVert \mathbf{v}_{1}\rVert_{2} = 1$ s.t. $\lVert \mathbf{A} \mathbf{v}_{1}\rVert_{2} = \sigma_{1}$. If $\sigma_{1} = 0$, then $\mathbf{A} = 0$ and the result follows by taking $\mathbf{U} = \mathbf{I}_{n}$, $\mathbf{V} = \mathbf{I}_{k}$, and $\boldsymbol{\Sigma} = 0$. Assume $\sigma_{1} > 0$. Define $\mathbf{u}_{1} := \frac{\mathbf{A} \mathbf{v}_{1}}{\sigma_{1}}$. Then $\lVert \mathbf{u}_{1}\rVert_{2} = 1$ and $\mathbf{A} \mathbf{v}_{1} = \sigma_{1} \mathbf{u}_{1}$. Extend $\mathbf{u}_{1}$ to an orthonormal basis $(\mathbf{u}_{1}, \mathbf{u}_{2}, \ldots, \mathbf{u}_{n})$ of $\mathbb{R}^{n}$ and extend $\mathbf{v}_{1}$ to an orthonormal basis $(\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k})$ of $\mathbb{R}^{k}$, and set $\mathbf{U}_{1} := \begin{pmatrix} \mathbf{u}_{1} & \mathbf{u}_{2} & \cdots & \mathbf{u}_{n} \end{pmatrix} \in \mathbb{R}^{n, n}$ and $\mathbf{V}_{1} := \begin{pmatrix} \mathbf{v}_{1} & \mathbf{v}_{2} & \cdots & \mathbf{v}_{k} \end{pmatrix} \in \mathbb{R}^{k, k}$. Define $\mathbf{S}_{1} := \mathbf{U}_{1}^{T} \mathbf{A} \mathbf{V}_{1} = \begin{pmatrix}\sigma_{1}&\mathbf{w}^{T}\\0&\mathbf{B}_{1} \end{pmatrix}$ for some $\mathbf{w} \in \mathbb{R}^{k - 1}$ and $\mathbf{B}_{1} \in \mathbb{R}^{n - 1, k - 1}$. We now claim that $\mathbf{w} = 0$. Suppose $\mathbf{w} \neq 0$. Then there exists $j \in \{2, \ldots, k\}$ with $\alpha := \mathbf{u}_{1}^{T} \mathbf{A} \mathbf{v}_{j} \neq 0$. For any $t \in \mathbb{R}$, define $\mathbf{x}_{t} := \mathbf{v}_{1} + t \mathbf{v}_{j}$. We have $\lVert \mathbf{x}_{t}\rVert_{2} = (1 + t^{2})^{\frac{1}{2}}$ and $\mathbf{u}_{1}^{T} \mathbf{A} \mathbf{x}_{t} = \mathbf{u}_{1}^{T} \mathbf{A} \mathbf{v}_{1} + t\, \mathbf{u}_{1}^{T} \mathbf{A} \mathbf{v}_{j} = \sigma_{1} + t\alpha$. Since $\lVert \mathbf{A} \mathbf{x}_{t}\rVert_{2} \geq \lvert \mathbf{u}_{1}^{T} \mathbf{A} \mathbf{x}_{t}\rvert$, it suffices to show that for some $t$ we have $\lvert \sigma_{1} + t\alpha\rvert > \sigma_{1}(1 + t^{2})^{\frac{1}{2}}$. Choose $t$ with the same sign as $\alpha$ and sufficiently small. Then $\sigma_{1} + t\alpha > 0$ and $(\sigma_{1} + t\alpha)^{2} - \sigma_{1}^{2}(1 + t^{2}) = 2\sigma_{1}\alpha t + (\alpha^{2} - \sigma_{1}^{2})t^{2} > 0$, so $\lVert \mathbf{A} \mathbf{x}_{t}\rVert_{2} \geq \sigma_{1} + t\alpha > \sigma_{1}\lVert \mathbf{x}_{t}\rVert_{2}$. This implies $\lVert \mathbf{A}\rVert_{2} > \sigma_{1}$, a contradiction. Therefore $\mathbf{u}_{1}^{T} \mathbf{A} \mathbf{v}_{j} = 0$ for all $j \geq 2$, hence $\mathbf{w} = 0$ and $\mathbf{S}_{1} = \begin{pmatrix}\sigma_{1}&0\\0&\mathbf{B}_{1} \end{pmatrix}$. Now for the $i$-th iteration, let $\sigma_{i} := \lVert \mathbf{B}_{i - 1}\rVert_{2}$. If $\sigma_{i} = 0$, then $\mathbf{B}_{i - 1} = 0$; set $\mathbf{U}_{\ell}$ and $\mathbf{V}_{\ell}$ to identity matrices and $\sigma_{\ell} := 0$ for all $\ell \geq i$, and terminate the iteration. Otherwise, we do the same steps on $\mathbf{B}_{i - 1}$ and get $\hat{\mathbf{S}}_{i} = \hat{\mathbf{U}}_{i}^{T} \mathbf{B}_{i - 1} \hat{\mathbf{V}}_{i} = \begin{pmatrix}\sigma_{i}&0\\0&\mathbf{B}_{i} \end{pmatrix}$. Let $\mathbf{U}_{i} := \begin{pmatrix}\mathbf{I} & 0 \\ 0 & \hat{\mathbf{U}}_{i} \end{pmatrix}$ and $\mathbf{V}_{i} := \begin{pmatrix}\mathbf{I} & 0 \\ 0 & \hat{\mathbf{V}}_{i} \end{pmatrix}$. Then, $\mathbf{S}_{i} = \mathbf{U}_{i}^{T} \mathbf{S}_{i - 1} \mathbf{V}_{i}$. Therefore, $\mathbf{S}_{i} = \mathbf{U}_{i}^{T} \cdots \mathbf{U}_{1}^{T} \mathbf{A} \mathbf{V}_{1} \cdots \mathbf{V}_{i}$. Finally, $\mathbf{S}_{p}$ has the same form as $\boldsymbol{\Sigma}$ and we get $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$, where $\mathbf{U} := \mathbf{U}_{1} \cdots \mathbf{U}_{p}$ and $\mathbf{V} := \mathbf{V}_{1} \cdots \mathbf{V}_{p}$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$ is a singular value decomposition. Set $p := \min\{n, k\}$ and denote the $i$-th columns of $\mathbf{U}$ and $\mathbf{V}$ by $\mathbf{u}_{i}$ and $\mathbf{v}_{i}$, respectively. For any $i \in \{1, \ldots, p\}$, $\mathbf{A} \mathbf{v}_{i} = \sigma_{i} \mathbf{u}_{i}$ and $\mathbf{A}^{T} \mathbf{u}_{i} = \sigma_{i} \mathbf{v}_{i}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$ is a singular value decomposition. Set $r := \operatorname{rank}(\mathbf{A})$, denote the columns of $\mathbf{U}, \mathbf{V}$ by $\mathbf{u}_{i}, \mathbf{v}_{i}$, and denote the singular values by $\sigma_{i}$. $\lVert \mathbf{A}\rVert_{2} = \sigma_{1}$, $\lVert \mathbf{A}\rVert_{F} = (\sigma_{1}^{2} + \sigma_{2}^{2} + \cdots + \sigma_{r}^{2})^{\frac{1}{2}}$, and $\lVert \mathbf{A}\rVert_{2} \leq \lVert \mathbf{A}\rVert_{F} \leq r^{\frac{1}{2}}\lVert \mathbf{A}\rVert_{2}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. The nonzero eigenvalues of $\mathbf{A}^{T} \mathbf{A}$ and $\mathbf{A} \mathbf{A}^{T}$ are the squares of the nonzero singular values of $\mathbf{A}$, with the same multiplicities.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. If $\mathbf{A} = \mathbf{A}^{T}$, then the singular values of $\mathbf{A}$ are the absolute values of the eigenvalues of $\mathbf{A}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. $\lvert \det(\mathbf{A})\rvert = \prod_{i = 1}^{n}\sigma_{i}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $j \in \{1, 2, \ldots, k\}$. The $j$-th singular value satisfies $\sigma_{j}(\mathbf{A}) = \underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$, where $V_{j}$ varies over all subspaces of $\mathbb{R}^{k}$ with dimension $j$.
::: ^singular-value-max-min

*Proof.*
Let $\mathbf{A} \in \mathbb{R}^{n, k}$, and let $\mathbf{v}_{1}, \ldots, \mathbf{v}_{k}$ be right singular vectors of $\mathbf{A}$ corresponding to singular values $\sigma_{1}(\mathbf{A}) \geq \cdots \geq \sigma_{k}(\mathbf{A}) \geq 0$. We prove $\sigma_{j}(\mathbf{A}) = \underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$.
First, we show that $\underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \sigma_{j}(\mathbf{A})$. Take $\hat{V}_{j} := \operatorname{span}(\{\mathbf{v}_{1}, \ldots, \mathbf{v}_{j}\})$. For any $\mathbf{x} \in \hat{V}_{j}$, $\mathbf{x} = \sum_{i = 1}^{j} \alpha_{i} \mathbf{v}_{i}$. Then $\lVert \mathbf{x}\rVert_{2}^{2} = \sum_{i = 1}^{j} \lvert \alpha_{i}\rvert^{2}$ and $\lVert \mathbf{A} \mathbf{x}\rVert_{2}^{2} = \sum_{i = 1}^{j} \sigma_{i}(\mathbf{A})^{2} \lvert \alpha_{i}\rvert^{2}$. Since $\sigma_{i}(\mathbf{A}) \geq \sigma_{j}(\mathbf{A})$ for all $1 \leq i \leq j$, we have $\lVert \mathbf{A} \mathbf{x}\rVert_{2}^{2} \geq \sigma_{j}(\mathbf{A})^{2}\sum_{i = 1}^{j} \lvert \alpha_{i}\rvert^{2} = \sigma_{j}(\mathbf{A})^{2}\lVert \mathbf{x}\rVert_{2}^{2}$. Hence for every nonzero $\mathbf{x} \in \hat{V}_{j}$, $\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \sigma_{j}(\mathbf{A})$. Therefore $\underset{\mathbf{x} \in \hat{V}_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \sigma_{j}(\mathbf{A})$, so $\underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \sigma_{j}(\mathbf{A})$. On the other hand, taking $\mathbf{x} = \mathbf{v}_{j}$, we get $\frac{\lVert \mathbf{A} \mathbf{v}_{j}\rVert_{2}}{\lVert \mathbf{v}_{j}\rVert_{2}} = \sigma_{j}(\mathbf{A})$, so $\underset{\mathbf{x} \in \hat{V}_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} = \sigma_{j}(\mathbf{A})$.
Next, we show that $\underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \sigma_{j}(\mathbf{A})$. Let $V_{j} \subseteq \mathbb{R}^{k}$ be any $j$-dimensional subspace, and set $W := \operatorname{span}(\{\mathbf{v}_{j}, \ldots, \mathbf{v}_{k}\})$. Then $\dim W = k - j + 1$. By the dimension formula, $\dim(V_{j} \cap W) \geq \dim V_{j} + \dim W - k = j + (k - j + 1) - k = 1$. Hence there exists a nonzero vector $\mathbf{x} \in V_{j} \cap W$. Since $\mathbf{x} \in W$, write $\mathbf{x} = \sum_{i = j}^{k} \alpha_{i} \mathbf{v}_{i}$. Then $\lVert \mathbf{x}\rVert_{2}^{2} = \sum_{i = j}^{k} \lvert \alpha_{i}\rvert^{2}$ and $\lVert \mathbf{A} \mathbf{x}\rVert_{2}^{2} = \sum_{i = j}^{k} \sigma_{i}(\mathbf{A})^{2} \lvert \alpha_{i}\rvert^{2}$. Since $\sigma_{i}(\mathbf{A}) \leq \sigma_{j}(\mathbf{A})$ for all $i \geq j$, we obtain $\lVert \mathbf{A} \mathbf{x}\rVert_{2}^{2} \leq \sigma_{j}(\mathbf{A})^{2}\sum_{i = j}^{k} \lvert \alpha_{i}\rvert^{2} = \sigma_{j}(\mathbf{A})^{2}\lVert \mathbf{x}\rVert_{2}^{2}$. Thus $\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \sigma_{j}(\mathbf{A})$. Because $\mathbf{x} \in V_{j}$, it follows that $\underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \sigma_{j}(\mathbf{A})$. Since $V_{j}$ was arbitrary, $\underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \sigma_{j}(\mathbf{A})$.
Combining the two inequalities gives $\sigma_{j}(\mathbf{A}) = \underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $j \in \{1, 2, \ldots, k\}$. The $j$-th singular value satisfies $\sigma_{j}(\mathbf{A}) = \underset{V_{k - j + 1}}{\min}\ \underset{\mathbf{x} \in V_{k - j + 1}, \mathbf{x} \neq 0}{\max}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$, where $V_{k - j + 1}$ varies over all subspaces of $\mathbb{R}^{k}$ with dimension $k - j + 1$.
::: ^singular-value-min-max

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $1 \leq k' \leq k$. Set $\hat{\mathbf{A}} \in \mathbb{R}^{n, k'}$ to be obtained by removing $k - k'$ columns of $\mathbf{A}$, and denote the singular values of $\mathbf{A}, \hat{\mathbf{A}}$ by $\sigma_{j}, \hat{\sigma}_{j}$, with zeros appended through indices $k, k'$, respectively. For $j = 1, \ldots, k'$, the singular values of $\mathbf{A}$ and $\hat{\mathbf{A}}$ satisfy the inequalities $\sigma_{j} \geq \hat{\sigma}_{j} \geq \sigma_{j + k - k'}$.
:::

*Proof.*
Let $H \subseteq \mathbb{R}^{k}$ be the coordinate subspace corresponding to the remaining $k'$ columns, so that $\dim H = k'$, and $\hat{\mathbf{A}}$ is exactly the restriction of $\mathbf{A}$ to $H$. Hence, for every subspace $V \subseteq \mathbb{R}^{k'}$, identifying $V$ with a subspace of $H$, the quotient $\frac{\lVert \hat{\mathbf{A}} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$ agrees with $\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}}$. By [[#^singular-value-max-min|Proposition 46]],
$$
\hat{\sigma}_{j} = \underset{V_{j} \subseteq H}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \underset{V_{j} \subseteq \mathbb{R}^{k}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} = \sigma_{j}.
$$
By [[#^singular-value-min-max|Proposition 47]],
$$
\hat{\sigma}_{j} = \underset{W_{k' - j + 1} \subseteq H}{\min}\ \underset{\mathbf{x} \in W_{k' - j + 1}, \mathbf{x} \neq 0}{\max}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \underset{W_{k' - j + 1} \subseteq \mathbb{R}^{k}}{\min}\ \underset{\mathbf{x} \in W_{k' - j + 1}, \mathbf{x} \neq 0}{\max}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} = \sigma_{j + k - k'}.
$$

::: proposition
Let $\mathbf{A}, \mathbf{E} \in \mathbb{R}^{n, k}$ and $j \in \{1, 2, \ldots, k\}$. The singular values satisfy $\sigma_{j}(\mathbf{A}) - \lVert \mathbf{E}\rVert_{2} \leq \sigma_{j}(\mathbf{A} + \mathbf{E}) \leq \sigma_{j}(\mathbf{A}) + \lVert \mathbf{E}\rVert_{2}$.
:::

*Proof.*
By [[#^singular-value-min-max|Proposition 47]],
$$
\sigma_{j}(\mathbf{A} + \mathbf{E}) = \underset{V_{k - j + 1}}{\min}\ \underset{\mathbf{x} \in V_{k - j + 1}, \mathbf{x} \neq 0}{\max}\frac{\lVert (\mathbf{A} + \mathbf{E}) \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \leq \underset{V_{k - j + 1}}{\min}\ \underset{\mathbf{x} \in V_{k - j + 1}, \mathbf{x} \neq 0}{\max}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} + \lVert \mathbf{E}\rVert_{2} = \sigma_{j}(\mathbf{A}) + \lVert \mathbf{E}\rVert_{2}.
$$
And by [[#^singular-value-max-min|Proposition 46]],
$$
\sigma_{j}(\mathbf{A} + \mathbf{E}) = \underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert (\mathbf{A} + \mathbf{E}) \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} \geq \underset{V_{j}}{\max}\ \underset{\mathbf{x} \in V_{j}, \mathbf{x} \neq 0}{\min}\frac{\lVert \mathbf{A} \mathbf{x}\rVert_{2}}{\lVert \mathbf{x}\rVert_{2}} - \lVert \mathbf{E}\rVert_{2} = \sigma_{j}(\mathbf{A}) - \lVert \mathbf{E}\rVert_{2}.
$$

::: theorem:Eckart–Young Theorem
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A} = \sum_{j = 1}^{r}\sigma_{j} \mathbf{u}_{j} \mathbf{v}_{j}^{T}$ is a singular value decomposition with $r = \operatorname{rank}(\mathbf{A})$ and $\sigma_{1} \geq \cdots \geq \sigma_{r} > 0$. Set $\mathbf{A}_{\nu} := \sum_{j = 1}^{\nu}\sigma_{j} \mathbf{u}_{j} \mathbf{v}_{j}^{T}$ for $\nu \in \{0, 1, \ldots, r\}$ and $\sigma_{r + 1} := 0$. The matrix $\mathbf{A}_{\nu}$ satisfies $\lVert \mathbf{A} - \mathbf{A}_{\nu}\rVert_{2} = \underset{\operatorname{rank}(\mathbf{B}) \leq \nu}{\inf}\lVert \mathbf{A} - \mathbf{B}\rVert_{2} = \sigma_{\nu + 1}$. It also satisfies
$$
\lVert \mathbf{A} - \mathbf{A}_{\nu}\rVert_{F} = \underset{\operatorname{rank}(\mathbf{B}) \leq \nu}{\inf}\lVert \mathbf{A} - \mathbf{B}\rVert_{F} = (\sigma_{\nu + 1}^{2} + \cdots + \sigma_{r}^{2})^{\frac{1}{2}}.
$$
:::

## Projection
::: definition:Projection Matrix of Vector
Let $\mathbf{v} \in \mathbb{R}^{n}$. Assume $\lVert \mathbf{v}\rVert_{2} = 1$. The projection matrix of vector $\mathbf{v}$ is $\mathbf{v} \mathbf{v}^{T}$, whose rank is $1$. For any $\mathbf{x} \in \mathbb{R}^{n}$, the component of $\mathbf{x}$ along $\mathbf{v}$ is $\mathbf{v} \mathbf{v}^{T} \mathbf{x}$.
:::

::: definition:Orthogonal Projection Matrix of Vector
Let $\mathbf{v} \in \mathbb{R}^{n}$. Assume $\lVert \mathbf{v}\rVert_{2} = 1$. The orthogonal projection matrix onto the subspace orthogonal to $\mathbf{v}$ is $\mathbf{I} - \mathbf{v} \mathbf{v}^{T}$, whose rank is $n - 1$.
:::

::: proposition
Let $\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k} \in \mathbb{R}^{n}$. If $\{\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k}\}$ is an orthonormal set, then the matrix $\mathbf{P} := \mathbf{v}_{1} \mathbf{v}_{1}^{T} + \cdots + \mathbf{v}_{k} \mathbf{v}_{k}^{T}$ is the projection matrix onto the subspace $\operatorname{span}(\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k})$.
::: ^orthonormal-subspace-projection

::: remark
Let $\mathbf{V} := \begin{pmatrix} \mathbf{v}_{1} & \mathbf{v}_{2} & \cdots & \mathbf{v}_{k} \end{pmatrix} \in \mathbb{R}^{n, k}$. The projection matrix $\mathbf{P}$ in [[#^orthonormal-subspace-projection|Proposition 53]] admits the factorization $\mathbf{P} = \mathbf{V} \mathbf{V}^{T}$, whose rank is $k$. For any $\mathbf{x} \in \mathbb{R}^{n}$, the vector $\mathbf{V}^{T} \mathbf{x}$ gives the coefficients of the projection of $\mathbf{x}$ onto the subspace $\operatorname{span}(\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k})$. The complementary projection matrix is $\mathbf{I} - \mathbf{V} \mathbf{V}^{T}$, whose rank is $n - k$.
:::

::: theorem:QR Factorization
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $n \geq k$ and $\mathbf{A}$ has full column rank. There exist a matrix $\mathbf{Q} \in \mathbb{R}^{n, k}$ with $\mathbf{Q}^{T} \mathbf{Q} = \mathbf{I}_{k}$ and an upper-triangular matrix $\mathbf{R} \in \mathbb{R}^{k, k}$ with positive diagonal entries s.t. $\mathbf{A} = \mathbf{Q} \mathbf{R}$. The factorization is unique under this sign convention.
::: ^qr-factorization

::: definition:Projection Matrix of Matrix
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. The projection matrix of matrix $\mathbf{A}$ is $\mathbf{P} := \mathbf{A}(\mathbf{A}^{T} \mathbf{A})^{-1} \mathbf{A}^{T}$. For any $\mathbf{x} \in \mathbb{R}^{n}$, the component of $\mathbf{x}$ in $\operatorname{range}(\mathbf{A})$ is $\mathbf{P} \mathbf{x}$.
:::

::: remark
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. $\det(\mathbf{A})$ can be interpreted as the signed volume of the parallelepiped formed by the columns of $\mathbf{A}$.
:::

*Proof.*
Following [[#^qr-factorization|Theorem 54 (QR Factorization)]], $\det(\mathbf{A}) = \det(\mathbf{Q})\det(\mathbf{R}) = \pm \prod R_{ii}$. The sign depends on the orientation of $\mathbf{Q}$.

::: definition:Pseudoinverse
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Set $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$ to be a singular value decomposition, and construct $\boldsymbol{\Sigma}^{+} \in \mathbb{R}^{k, n}$ by transposing $\boldsymbol{\Sigma}$ and replacing each nonzero diagonal entry by its reciprocal. The pseudoinverse of $\mathbf{A}$ is $\mathbf{A}^{+} := \mathbf{V} \boldsymbol{\Sigma}^{+} \mathbf{U}^{T}$. If $\mathbf{A}$ has full column rank, then $\mathbf{A}^{+} = (\mathbf{A}^{T} \mathbf{A})^{-1} \mathbf{A}^{T}$.
::: ^pseudoinverse

::: theorem:Least Square
Let $\mathbf{A} \in \mathbb{R}^{n, k}$, $\mathbf{b} \in \mathbb{R}^{n}$ and $\mathbf{x} \in \mathbb{R}^{k}$. $\mathbf{x}$ minimizes $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}\rVert_{2}$ iff $\mathbf{A}^{T} \mathbf{A} \mathbf{x} = \mathbf{A}^{T} \mathbf{b}$.
::: ^least-square

*Proof.*
Let $\mathbf{P}$ be the projection matrix onto $\operatorname{range}(\mathbf{A})$.
$$
\lVert \mathbf{b} - \mathbf{b}'\rVert_{2}^{2} = \lVert \mathbf{b} - \mathbf{P} \mathbf{b}\rVert_{2}^{2} + \lVert \mathbf{P} \mathbf{b} - \mathbf{b}'\rVert_{2}^{2} \geq \lVert \mathbf{b} - \mathbf{P} \mathbf{b}\rVert_{2}^{2},
$$
implying $\mathbf{b}'$ minimizes $\lVert \mathbf{b} - \mathbf{b}'\rVert_{2}$ iff $\mathbf{b}' = \mathbf{P} \mathbf{b}$. Since $\mathbf{A} \mathbf{x} \in \operatorname{range}(\mathbf{A})$, $\mathbf{x}$ minimizes $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}\rVert_{2}$ iff $\mathbf{A} \mathbf{x} = \mathbf{b}'$. $\mathbf{A} \mathbf{x} = \mathbf{b}'$ is equivalent to $\mathbf{A}^{T}(\mathbf{b} - \mathbf{A} \mathbf{x}) = 0$.

::: remark
For [[#^least-square|Theorem 57 (Least Square)]], if $\mathbf{A}$ is full column rank, $\mathbf{x} = \mathbf{A}^{+} \mathbf{b}$.
:::
