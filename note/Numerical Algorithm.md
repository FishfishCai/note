## Matrix Factorizations
### LU Factorization
::: theorem:Gaussian Elimination
Let
$$
\mathbf{A} = \begin{pmatrix} A_{11} & A_{12} & \cdots & A_{1k} \\ A_{21} & A_{22} & \cdots & A_{2k} \\ \vdots & \vdots & \ddots & \vdots \\ A_{n1} & A_{n2} & \cdots & A_{nk} \end{pmatrix} \in \mathbb{R}^{n, k}.
$$
Assume $n \geq k$ and every pivot encountered during elimination is nonzero. Set $\mathbf{A}_{0} := \mathbf{A}$ and, at the $i$-th iteration, compute in order
$$
\begin{aligned}
\ell_{ji} &\leftarrow \frac{(\mathbf{A}_{i - 1})_{ji}}{(\mathbf{A}_{i - 1})_{ii}} \quad \text{for } i < j \leq n\\
\mathbf{L}_{i} &\leftarrow \begin{pmatrix} 1 & 0 & \cdots & 0 & 0 & \cdots & 0 \\ 0 & 1 & \cdots & 0 & 0 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots & & \vdots \\ 0 & 0 & \cdots & 1 & 0 & \cdots & 0 \\ 0 & 0 & \cdots & -\ell_{i + 1, i} & 1 & \cdots & 0 \\ \vdots & \vdots & & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & -\ell_{ni} & 0 & \cdots & 1 \end{pmatrix}\\
\mathbf{A}_{i} &\leftarrow \mathbf{L}_{i} \mathbf{A}_{i - 1}.
\end{aligned}
$$
Set $\mathbf{L} := \mathbf{L}_{1}^{-1} \mathbf{L}_{2}^{-1} \cdots \mathbf{L}_{k}^{-1}$ and $\mathbf{U} := \mathbf{A}_{k}$. $\mathbf{L}$ is unit lower triangular, $\mathbf{U}$ is upper trapezoidal, and $\mathbf{A} = \mathbf{L} \mathbf{U}$.
::: ^gaussian-elimination

::: remark
For [[#^gaussian-elimination|Gaussian Elimination]],
$$
\mathbf{L}_{i}^{-1} = \begin{pmatrix} 1 & 0 & \cdots & 0 & 0 & \cdots & 0 \\ 0 & 1 & \cdots & 0 & 0 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots & & \vdots \\ 0 & 0 & \cdots & 1 & 0 & \cdots & 0 \\ 0 & 0 & \cdots & \ell_{i + 1, i} & 1 & \cdots & 0 \\ \vdots & \vdots & & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \ell_{ni} & 0 & \cdots & 1 \end{pmatrix}
$$
and $\mathbf{L} \in \mathbb{R}^{n, n}$ has entries $L_{ij} = 1$ if $i = j$, $L_{ij} = \ell_{ij}$ if $1 \leq j \leq k$ and $i > j$, and $L_{ij} = 0$ otherwise.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume the indicated elimination completes without breakdown. The operation count of [[#^gaussian-elimination|Gaussian Elimination]] is $\approx \frac{2}{3}n^{3}$.
:::

::: definition:Permutation Matrix
Let $\mathbf{P} \in \mathbb{R}^{n, n}$. The matrix $\mathbf{P}$ is a permutation matrix if it is obtained from the identity by permuting rows or columns.
:::

::: theorem:LU Factorization with Partial Pivoting
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. There exist a permutation matrix $\mathbf{P} \in \mathbb{R}^{n, n}$, a unit lower-triangular matrix $\mathbf{L} \in \mathbb{C}^{n, n}$ with $\lvert L_{ij}\rvert \leq 1$, and an upper-triangular matrix $\mathbf{U} \in \mathbb{C}^{n, n}$ s.t. $\mathbf{P} \mathbf{A} = \mathbf{L} \mathbf{U}$.
::: ^lu-partial-pivoting

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume the indicated elimination completes without breakdown. The operation count of [[#^lu-partial-pivoting|LU Factorization with Partial Pivoting]] is $\approx \frac{2}{3}n^{3}$.
:::

### Cholesky Factorizations
::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A}$ is symmetric positive definite. The operation count of [[Matrix#^cholesky-factorization|Cholesky Factorization]] is $\approx \frac{1}{3}n^{3}$.
:::

### QR Factorization
::: theorem:Classical Gram–Schmidt Process
Let $\mathbf{a}_{1}, \mathbf{a}_{2}, \ldots, \mathbf{a}_{k} \in \mathbb{R}^{n}$. If $\mathbf{a}_{1}, \mathbf{a}_{2}, \ldots, \mathbf{a}_{k}$ are linearly independent, then there exists an orthonormal set $\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k}$ given by
$$
\begin{aligned}
\mathbf{v}_{1} &:= \frac{\mathbf{a}_{1}}{\lVert \mathbf{a}_{1}\rVert_{2}}, \\
\mathbf{v}_{i} &:= \frac{(\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}}
{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}}, \quad i = 2, \ldots, k.
\end{aligned}
$$
::: ^classical-gram-schmidt-process

::: theorem:Gram–Schmidt QR Factorization
Let $\mathbf{A} = \begin{pmatrix} \mathbf{a}_{1} & \mathbf{a}_{2} & \cdots & \mathbf{a}_{k} \end{pmatrix} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. Set $\mathbf{v}_{1}, \mathbf{v}_{2}, \ldots, \mathbf{v}_{k}$ to be the orthonormal set constructed from $\mathbf{a}_{1}, \mathbf{a}_{2}, \ldots, \mathbf{a}_{k}$ via the classical Gram–Schmidt process. $\mathbf{a}_{1} = \lVert \mathbf{a}_{1}\rVert_{2} \mathbf{v}_{1}$ and
$$
\mathbf{a}_{i} = \sum_{j = 1}^{i - 1}\langle \mathbf{a}_{i}, \mathbf{v}_{j}\rangle \mathbf{v}_{j} + \lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2} \mathbf{v}_{i}
$$
for $i = 2, \ldots, k$. That is,
$$
\mathbf{A} = \mathbf{Q} \mathbf{R} := \begin{pmatrix} \mathbf{v}_{1} & \mathbf{v}_{2} & \cdots & \mathbf{v}_{k} \end{pmatrix} \begin{pmatrix} \lVert \mathbf{a}_{1}\rVert_{2} & \langle \mathbf{a}_{2}, \mathbf{v}_{1}\rangle & \cdots & \langle \mathbf{a}_{k}, \mathbf{v}_{1}\rangle \\ 0 & \lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T}) \mathbf{a}_{2}\rVert_{2} & \cdots & \langle \mathbf{a}_{k}, \mathbf{v}_{2}\rangle \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{k - 1} \mathbf{v}_{k - 1}^{T}) \mathbf{a}_{k}\rVert_{2} \end{pmatrix}.
$$
::: ^gram-schmidt-qr

::: remark
For [[#^gram-schmidt-qr|Gram–Schmidt QR Factorization]], it can also be formed as $\mathbf{A} \mathbf{R}_{1} \mathbf{R}_{2} \cdots \mathbf{R}_{k} = \mathbf{Q}$, where
$$
\mathbf{R}_{i} := \begin{pmatrix} 1 & 0 & \cdots & 0 & 0 & \cdots & 0\\ 0 & 1 & \cdots & 0 & 0 & \cdots & 0\\ \vdots & \vdots & \ddots & \vdots & \vdots &  & \vdots\\ 0 & 0 & \cdots & 1 & 0 & \cdots & 0\\ 0 & 0 & \cdots & 0 & \frac{1}{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}} & -\frac{\langle (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}, \mathbf{a}_{i + 1}\rangle}{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}^{2}} & \cdots & -\frac{\langle (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}, \mathbf{a}_{k}\rangle}{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}^{2}} \\ 0 & 0 & \cdots & 0 & 0 & 1 & \cdots\\ \vdots & \vdots &  & \vdots & \vdots &  & \ddots \end{pmatrix}.
$$
The vector $\mathbf{v}_{j}$ is the $j$-th column of $\mathbf{A} \mathbf{R}_{1} \mathbf{R}_{2} \cdots \mathbf{R}_{i - 1}$ for $j < i$. Its inverse is
$$
\mathbf{R}_{i}^{-1} = \begin{pmatrix} 1 & 0 & \cdots & 0 & 0 & \cdots & 0\\ 0 & 1 & \cdots & 0 & 0 & \cdots & 0\\ \vdots & \vdots & \ddots & \vdots & \vdots &  & \vdots\\ 0 & 0 & \cdots & 1 & 0 & \cdots & 0\\ 0 & 0 & \cdots & 0 & \lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2} & \frac{\langle (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}, \mathbf{a}_{i + 1}\rangle}{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}} & \cdots & \frac{\langle (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}, \mathbf{a}_{k}\rangle}{\lVert (\mathbf{I} - \mathbf{v}_{1} \mathbf{v}_{1}^{T} - \cdots - \mathbf{v}_{i - 1} \mathbf{v}_{i - 1}^{T}) \mathbf{a}_{i}\rVert_{2}} \\ 0 & 0 & \cdots & 0 & 0 & 1 & \cdots\\ \vdots & \vdots &  & \vdots & \vdots &  & \ddots \end{pmatrix}.
$$
Thus $\mathbf{R} = \mathbf{R}_{k}^{-1} \mathbf{R}_{k - 1}^{-1} \cdots \mathbf{R}_{1}^{-1}$ is an upper triangular matrix.
:::

::: theorem:Modified Gram–Schmidt Process
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. Set $\mathbf{z}_{j} := \mathbf{A}_{:, j}$ for $1 \leq j \leq k$ and $\mathbf{R} := 0 \in \mathbb{R}^{k, k}$. For $i = 1, \ldots, k$, compute
$$
\begin{aligned}
R_{ii} &\leftarrow \lVert \mathbf{z}_{i}\rVert_{2},\\
\mathbf{q}_{i} &\leftarrow \frac{\mathbf{z}_{i}}{R_{ii}},\\
R_{ij} &\leftarrow \mathbf{q}_{i}^{T} \mathbf{z}_{j}, \mathbf{z}_{j} \leftarrow \mathbf{z}_{j} - R_{ij} \mathbf{q}_{i}\quad (j = i + 1, \ldots, k).
\end{aligned}
$$
The output $\mathbf{Q} := \begin{pmatrix} \mathbf{q}_{1} & \cdots & \mathbf{q}_{k} \end{pmatrix}$ satisfies $\mathbf{A} = \mathbf{Q} \mathbf{R}$ and $\mathbf{Q}^{T} \mathbf{Q} = \mathbf{I}$ in exact arithmetic.
::: ^modified-gram-schmidt

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. The operation count of [[#^modified-gram-schmidt|Modified Gram–Schmidt Process]] is $\approx 2nk^{2}$.
:::

::: definition:Householder Reflection Matrix
Let $\mathbf{v} \in \mathbb{R}^{n}$. Assume $\lVert \mathbf{v}\rVert_{2} = 1$. The Householder reflection matrix associated with $\mathbf{v}$ is $\mathbf{H} := \mathbf{I} - 2 \mathbf{v} \mathbf{v}^{T}$.
::: ^householder-reflection

::: remark
Let $\mathbf{a}, \mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{a} \neq \mathbf{b}$ and $\lVert \mathbf{a}\rVert_{2} = \lVert \mathbf{b}\rVert_{2}$. Set $\mathbf{v} := \frac{\mathbf{a} - \mathbf{b}}{\lVert \mathbf{a} - \mathbf{b}\rVert_{2}}$ and $\mathbf{H} := \mathbf{I} - 2 \mathbf{v} \mathbf{v}^{T}$. $\mathbf{H} \mathbf{a} = \mathbf{b}$ and $\mathbf{H} \mathbf{b} = \mathbf{a}$.
:::

::: remark
For [[#^householder-reflection|Householder Reflection Matrix]], the Householder reflection matrix is an orthogonal matrix.
:::

::: theorem:Householder QR Factorization
Let $\mathbf{A} = \begin{pmatrix} \mathbf{a}_{1} & \mathbf{a}_{2} & \cdots & \mathbf{a}_{k} \end{pmatrix} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. Set $\mathbf{A}_{0} := \mathbf{A}$ and, at the $i$-th step, use $\operatorname{sign}(0) = 1$ and compute in order
$$
\begin{aligned}
\hat{\mathbf{a}}_{i} &\leftarrow (\mathbf{A}_{i - 1})_{i:n, i} \in \mathbb{R}^{n - i + 1}\\
\mathbf{e}_{i} &:= (1, 0, \ldots, 0)^{T} \in \mathbb{R}^{n - i + 1}\\
\mathbf{b}_{i} &\leftarrow -\operatorname{sign}((\hat{\mathbf{a}}_{i})_{1})\lVert \hat{\mathbf{a}}_{i}\rVert_{2} \mathbf{e}_{i} \in \mathbb{R}^{n - i + 1}\\
\mathbf{v}_{i} &\leftarrow \frac{\hat{\mathbf{a}}_{i} - \mathbf{b}_{i}}{\lVert \hat{\mathbf{a}}_{i} - \mathbf{b}_{i}\rVert_{2}} \in \mathbb{R}^{n - i + 1}\\
\hat{\mathbf{H}}_{i} &\leftarrow \mathbf{I} - 2 \mathbf{v}_{i} \mathbf{v}_{i}^{T} \in \mathbb{R}^{n - i + 1, n - i + 1}\\
\mathbf{H}_{i} &\leftarrow \begin{pmatrix} \mathbf{I}_{i - 1} & 0 \\ 0 & \hat{\mathbf{H}}_{i} \end{pmatrix} \in \mathbb{R}^{n, n}\\
\mathbf{A}_{i} &\leftarrow \mathbf{H}_{i} \mathbf{A}_{i - 1}.
\end{aligned}
$$
Set $\mathbf{R} := \mathbf{A}_{k}$ and $\mathbf{Q} := \mathbf{H}_{1} \mathbf{H}_{2} \cdots \mathbf{H}_{k}$. $\mathbf{R}$ is upper trapezoidal, $\mathbf{Q}$ is orthogonal, and $\mathbf{A} = \mathbf{Q} \mathbf{R}$.
::: ^householder-qr

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $\mathbf{A}$ has full column rank. The operation count of [[#^householder-qr|Householder QR Factorization]] is approximately $\sum_{j = 1}^{k}4(n - j + 1)(k - j + 1) \approx 2nk^{2} - \frac{2}{3}k^{3}$.
:::

### Least Squares
::: definition:Least Square via Normal Equations
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank. Form $\mathbf{A}^{T} \mathbf{A}$ and $\mathbf{A}^{T} \mathbf{b}$, compute the Cholesky factorization $\mathbf{A}^{T} \mathbf{A} = \mathbf{R}^{T} \mathbf{R}$, solve $\mathbf{R}^{T} \mathbf{w} = \mathbf{A}^{T} \mathbf{b}$ for $\mathbf{w}$, and solve $\mathbf{R} \mathbf{x} = \mathbf{w}$ for $\mathbf{x}$. The resulting $\mathbf{x}$ is the unique minimizer of $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}\rVert_{2}$.
::: ^least-square-normal-equations

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank and real arithmetic is used. The computation of $\mathbf{A}^{T} \mathbf{A}$ is $n k^{2}$ and the computation of the Cholesky factorization is $\frac{1}{3} k^{3}$. The computation of [[#^least-square-normal-equations|Least Square via Normal Equations]] is approximately $n k^{2} + \frac{1}{3} k^{3}$.
:::

::: definition:Least Square via QR Factorization
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank. Compute the reduced QR factorization $\mathbf{A} = \hat{\mathbf{Q}} \hat{\mathbf{R}}$, compute the vector $\hat{\mathbf{Q}}^{T} \mathbf{b}$, and solve the upper-triangular system $\hat{\mathbf{R}} \mathbf{x} = \hat{\mathbf{Q}}^{T} \mathbf{b}$ for $\mathbf{x}$. The resulting $\mathbf{x}$ is the unique minimizer of $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}\rVert_{2}$.
::: ^least-square-qr

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank and real arithmetic is used. The computation of [[#^least-square-qr|Least Square via QR Factorization]] is approximately $2 n k^{2} - \frac{2}{3} k^{3}$.
:::

::: definition:Least Square via SVD
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank. Compute the reduced SVD $\mathbf{A} = \hat{\mathbf{U}} \hat{\boldsymbol{\Sigma}} \mathbf{V}^{T}$, compute the vector $\hat{\mathbf{U}}^{T} \mathbf{b}$, solve the diagonal system $\hat{\boldsymbol{\Sigma}} \mathbf{w} = \hat{\mathbf{U}}^{T} \mathbf{b}$ for $\mathbf{w}$, and set $\mathbf{x} := \mathbf{V} \mathbf{w}$. The resulting $\mathbf{x}$ is the unique minimizer of $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}\rVert_{2}$.
::: ^least-square-svd

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$ and $\mathbf{b} \in \mathbb{R}^{n}$. Assume $\mathbf{A}$ has full column rank and real arithmetic is used. The computation of [[#^least-square-svd|Least Square via SVD]] is approximately $2 n k^{2} + 11 k^{3}$.
:::

## Eigenvalue and SVD Algorithms
### Eigenvalue Algorithms
::: definition:Upper-Hessenberg Matrix
Let $\mathbf{H} \in \mathbb{C}^{n, n}$. The matrix $\mathbf{H}$ is an upper-Hessenberg matrix if for any $i > j + 1$, $H_{ij} = 0$.
:::

::: definition:Tridiagonal Matrix
Let $\mathbf{T} \in \mathbb{C}^{n, n}$. The matrix $\mathbf{T}$ is a tridiagonal matrix if for any $\lvert i - j\rvert > 1$, $T_{ij} = 0$.
:::

::: theorem:Hessenberg Reduction
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. Set $\mathbf{H} := \mathbf{A}$ and $\operatorname{phase}(z) := \frac{z}{\lvert z\rvert}$ for $z \neq 0$, with $\operatorname{phase}(0) = 1$. For $i = 1, \ldots, n - 2$, set $\mathbf{x} := \mathbf{H}_{i + 1:n, i}$. If $\mathbf{x} = 0$, set $\mathbf{Q}_{i} := \mathbf{I}$ and skip the updates. Otherwise, compute
$$
\begin{aligned}
\mathbf{v} &\leftarrow \mathbf{x} + \operatorname{phase}(x_{1})\lVert \mathbf{x}\rVert_{2} \mathbf{e}_{1},\\
\mathbf{v} &\leftarrow \frac{\mathbf{v}}{\lVert \mathbf{v}\rVert_{2}},\\
\mathbf{H}_{i + 1:n, i:n} &\leftarrow \mathbf{H}_{i + 1:n, i:n} - 2 \mathbf{v}(\mathbf{v}^{H} \mathbf{H}_{i + 1:n, i:n}),\\
\mathbf{H}_{:, i + 1:n} &\leftarrow \mathbf{H}_{:, i + 1:n} - 2(\mathbf{H}_{:, i + 1:n} \mathbf{v}) \mathbf{v}^{H},\\
\mathbf{Q}_{i} &\leftarrow \operatorname{diag}(\mathbf{I}_{i}, \mathbf{I} - 2 \mathbf{v} \mathbf{v}^{H}).
\end{aligned}
$$
Store the reflection vectors. In exact arithmetic, $\mathbf{Q} := \mathbf{Q}_{1} \cdots \mathbf{Q}_{n - 2}$ satisfies $\mathbf{Q}^{H} \mathbf{A} \mathbf{Q} = \mathbf{H}$, and $\mathbf{H}$ is upper-Hessenberg. If $\mathbf{A} = \mathbf{A}^{H}$, then $\mathbf{H}$ is tridiagonal. For $n \leq 2$, take $\mathbf{Q} := \mathbf{I}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. Householder Hessenberg reduction costs $\approx \frac{10}{3}n^{3}$ operations. If $\mathbf{A}$ is Hermitian, then tridiagonal reduction exploiting Hermitian symmetry costs $\approx \frac{4}{3}n^{3}$ operations.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{v}_{0} \in \mathbb{R}^{n}$. Assume $n \geq 2$, $\mathbf{A}$ is symmetric with orthonormal eigenpairs $(\lambda_{j}, \mathbf{q}_{j})$ ordered by $\lvert \lambda_{1}\rvert > \lvert \lambda_{2}\rvert \geq \cdots \geq \lvert \lambda_{n}\rvert$, $\lVert \mathbf{v}_{0}\rVert_{2} = 1$, and $\mathbf{q}_{1}^{T} \mathbf{v}_{0} \neq 0$. Set $c := \lvert \frac{\lambda_{2}}{\lambda_{1}}\rvert$, $\mathbf{v}_{k} := \frac{\mathbf{A} \mathbf{v}_{k - 1}}{\lVert \mathbf{A} \mathbf{v}_{k - 1}\rVert_{2}}$, and $\rho_{k} := r(\mathbf{v}_{k})$. Power iteration satisfies $\lVert \mathbf{v}_{k} - (\pm \mathbf{q}_{1})\rVert_{2} = O(c^{k})$ and $\lvert \rho_{k} - \lambda_{1}\rvert = O(c^{2k})$ as $k \to \infty$, with signs chosen at each step.
:::

*Proof.*
$\mathbf{v}_{0} = a_{1} \mathbf{q}_{1} + a_{2} \mathbf{q}_{2} + \cdots + a_{n} \mathbf{q}_{n}$. Since $\mathbf{v}_{k}$ is a multiple of $\mathbf{A}^{k} \mathbf{v}_{0}$, $\mathbf{v}_{k} = c_{k}\lambda_{1}^{k}(a_{1} \mathbf{q}_{1} + a_{2}(\frac{\lambda_{2}}{\lambda_{1}})^{k} \mathbf{q}_{2} + \cdots + a_{n}(\frac{\lambda_{n}}{\lambda_{1}})^{k} \mathbf{q}_{n})$. Since $a_{1} = \mathbf{q}_{1}^{T} \mathbf{v}_{0} \neq 0$, the first equation follows. The second follows from this and $r(\mathbf{q}_{1}) - r(\mathbf{x}) = O(\lVert \mathbf{x} - \mathbf{q}_{1}\rVert_{2}^{2})$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$, $\mu \in \mathbb{R}$, and $\mathbf{v}_{0} \in \mathbb{R}^{n}$. Assume $n \geq 2$, $\mathbf{A}$ is symmetric with orthonormal eigenpairs $(\lambda_{j}, \mathbf{q}_{j})$, $\mu$ is not an eigenvalue, $\lVert \mathbf{v}_{0}\rVert_{2} = 1$, and $\mathbf{q}_{J}^{T} \mathbf{v}_{0} \neq 0$, where $\lambda_{J}$ is simple and uniquely closest to $\mu$ and $\lambda_{K}$ is second closest. Set $c := \lvert \frac{\mu - \lambda_{J}}{\mu - \lambda_{K}}\rvert$, $(\mathbf{A} - \mu \mathbf{I}) \mathbf{w}_{k} = \mathbf{v}_{k - 1}$, $\mathbf{v}_{k} := \frac{\mathbf{w}_{k}}{\lVert \mathbf{w}_{k}\rVert_{2}}$, and $\rho_{k} := r(\mathbf{v}_{k})$. Inverse iteration satisfies $\lVert \mathbf{v}_{k} - (\pm \mathbf{q}_{J})\rVert_{2} = O(c^{k})$ and $\lvert \rho_{k} - \lambda_{J}\rvert = O(c^{2k})$ as $k \to \infty$, with signs chosen at each step.
::: ^inverse-iteration-convergence

::: definition:Rayleigh Quotient Iteration
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{v}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\lVert \mathbf{v}_{0}\rVert_{2} = 1$. Set $\rho_{0} := r(\mathbf{v}_{0})$. For $k \geq 0$, Rayleigh quotient iteration uses
$$
\begin{aligned}
(\mathbf{A} - \rho_{k} \mathbf{I}) \mathbf{w}_{k + 1} &= \mathbf{v}_{k},\\
\mathbf{v}_{k + 1} &\leftarrow \frac{\mathbf{w}_{k + 1}}{\lVert \mathbf{w}_{k + 1}\rVert_{2}},\\
\rho_{k + 1} &\leftarrow r(\mathbf{v}_{k + 1}).
\end{aligned}
$$
The iteration stops if $\mathbf{A} \mathbf{v}_{k} = \rho_{k} \mathbf{v}_{k}$. Otherwise, the next step requires $\mathbf{A} - \rho_{k} \mathbf{I}$ to be nonsingular.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{v}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\lVert \mathbf{v}_{0}\rVert_{2} = 1$. Set $\mathbf{v}_{k}$ and $\rho_{k}$ to be the Rayleigh quotient iterates. The iteration converges to an eigenpair for almost every starting unit vector. If $\lambda_{J}$ is a simple eigenvalue with unit eigenvector $\mathbf{q}_{J}$ and $\mathbf{v}_{0}$ is sufficiently close to $\mathbf{q}_{J}$, then convergence is ultimately cubic: $\lVert \mathbf{v}_{k + 1} - (\pm \mathbf{q}_{J})\rVert_{2} = O(\lVert \mathbf{v}_{k} - (\pm \mathbf{q}_{J})\rVert_{2}^{3})$ and $\lvert \rho_{k + 1} - \lambda_{J}\rvert = O(\lvert \rho_{k} - \lambda_{J}\rvert^{3})$ as $k \to \infty$, with signs chosen at each step. Finite termination is included.
:::

*Proof.*
For a simple $\lambda_{J}$, if $\lVert \mathbf{v}_{k} - \mathbf{q}_{J}\rVert_{2} \leq \varepsilon$ for sufficiently small $\varepsilon$, the Rayleigh quotient satisfies $\lvert \rho_{k} - \lambda_{J}\rvert = O(\varepsilon^{2})$ by the quadratic accuracy of the Rayleigh quotient. By the inverse-iteration estimate in [[#^inverse-iteration-convergence|inverse iteration]], one step of inverse iteration with shift $\mu = \rho_{k}$ gives $\lVert \mathbf{v}_{k + 1} - (\pm \mathbf{q}_{J})\rVert_{2} = O(\lvert \rho_{k} - \lambda_{J}\rvert \cdot \lVert \mathbf{v}_{k} - (\pm \mathbf{q}_{J})\rVert_{2}) = O(\varepsilon^{3})$. The constants are uniform near $\lambda_{J}$ and $\mathbf{q}_{J}$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{V}_{0} \in \mathbb{R}^{n, m}$. Assume $1 \leq m < n$, $\mathbf{A}$ is symmetric with orthonormal eigenpairs $(\lambda_{j}, \mathbf{q}_{j})$ ordered by $\lvert \lambda_{1}\rvert > \cdots > \lvert \lambda_{m}\rvert > \lvert \lambda_{m + 1}\rvert \geq \cdots \geq \lvert \lambda_{n}\rvert$, and all leading principal minors of $\begin{pmatrix} \mathbf{q}_{1} & \cdots & \mathbf{q}_{m} \end{pmatrix}^{T} \mathbf{V}_{0}$ are nonzero. Set $\mathbf{V}_{0} = \hat{\mathbf{Q}}_{0} \mathbf{R}_{0}$, $\mathbf{A} \hat{\mathbf{Q}}_{k - 1} = \hat{\mathbf{Q}}_{k} \mathbf{R}_{k}$ by reduced QR factorization, $\mathbf{q}_{j, k} := (\hat{\mathbf{Q}}_{k})_{:, j}$, and $c := \underset{1 \leq j \leq m}{\max}\lvert \frac{\lambda_{j + 1}}{\lambda_{j}}\rvert$. For any $1 \leq j \leq m$, simultaneous iteration satisfies $\lVert \mathbf{q}_{j, k} - \mathbf{q}_{j}\rVert_{2} = O(c^{k})$ as $k \to \infty$, after adjusting column signs.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Set $\mathbf{A}_{0} := \mathbf{A}$, $\mathbf{A}_{k - 1} = \mathbf{U}_{k} \mathbf{R}_{k}$ by QR factorization, $\mathbf{A}_{k} := \mathbf{R}_{k} \mathbf{U}_{k}$, $\bar{\mathbf{Q}}_{k} := \mathbf{U}_{1} \cdots \mathbf{U}_{k}$, and $\bar{\mathbf{R}}_{k} := \mathbf{R}_{k} \cdots \mathbf{R}_{1}$, with $\bar{\mathbf{Q}}_{0} := \bar{\mathbf{R}}_{0} := \mathbf{I}$. Pure QR iteration is equivalent to simultaneous iteration starting from $\mathbf{I}$, with $\mathbf{A}^{k} = \bar{\mathbf{Q}}_{k} \bar{\mathbf{R}}_{k}$ and $\mathbf{A}_{k} = \bar{\mathbf{Q}}_{k}^{T} \mathbf{A} \bar{\mathbf{Q}}_{k}$.
:::

*Proof.*
By induction on $k$. For $k = 0$, $\mathbf{A}^{0} = \mathbf{I} = \bar{\mathbf{Q}}_{0} \bar{\mathbf{R}}_{0}$ and $\mathbf{A}_{0} = \mathbf{A}$. For $k \geq 1$, $\mathbf{A} \bar{\mathbf{Q}}_{k - 1} = \bar{\mathbf{Q}}_{k - 1} \mathbf{A}_{k - 1} = \bar{\mathbf{Q}}_{k - 1} \mathbf{U}_{k} \mathbf{R}_{k} = \bar{\mathbf{Q}}_{k} \mathbf{R}_{k}$. Thus $\mathbf{A}^{k} = \mathbf{A} \bar{\mathbf{Q}}_{k - 1} \bar{\mathbf{R}}_{k - 1} = \bar{\mathbf{Q}}_{k} \mathbf{R}_{k} \bar{\mathbf{R}}_{k - 1} = \bar{\mathbf{Q}}_{k} \bar{\mathbf{R}}_{k}$, which is also the factorization generated by simultaneous iteration. Finally, $\mathbf{A}_{k} = \mathbf{U}_{k}^{T} \mathbf{A}_{k - 1} \mathbf{U}_{k} = \bar{\mathbf{Q}}_{k}^{T} \mathbf{A} \bar{\mathbf{Q}}_{k}$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$, the eigenvalues satisfy $\lvert \lambda_{1}\rvert > \lvert \lambda_{2}\rvert > \cdots > \lvert \lambda_{n}\rvert$, and the eigenvector matrix $\mathbf{Q}$ of $\mathbf{A}$ has all nonzero leading principal minors. Set $\mathbf{A}_{k}$ and $\bar{\mathbf{Q}}_{k}$ to be the pure QR iterates and accumulated orthogonal factors starting from $\mathbf{A}_{0} := \mathbf{A}$. $\mathbf{A}_{k}$ converges linearly with constant $\underset{1 \leq j < n}{\max} \frac{\lvert \lambda_{j + 1}\rvert}{\lvert \lambda_{j}\rvert}$ to $\operatorname{diag}(\lambda_{1}, \ldots, \lambda_{n})$, and $\bar{\mathbf{Q}}_{k}$ (with the signs of its columns adjusted as necessary) converges at the same rate to $\mathbf{Q}$.
:::

::: definition:Shifted QR Algorithm
Let $\mathbf{T} \in \mathbb{R}^{n, n}$ and $\tau > 0$. Assume $\mathbf{T} = \mathbf{T}^{T}$ and $\mathbf{T}$ is tridiagonal. Set $\mathbf{A}_{0} := \mathbf{T}$ and $\mathbf{Q}_{0} := \mathbf{I}$. On each active block, choose a real shift $\mu_{k}$ and compute
$$
\begin{aligned}
\mathbf{A}_{k - 1} - \mu_{k} \mathbf{I} &= \mathbf{U}_{k} \mathbf{R}_{k},\\
\mathbf{A}_{k} &\leftarrow \mathbf{R}_{k} \mathbf{U}_{k} + \mu_{k} \mathbf{I},\\
\mathbf{Q}_{k} &\leftarrow \mathbf{Q}_{k - 1} \mathbf{U}_{k}.
\end{aligned}
$$
Here $\mathbf{U}_{k} \mathbf{R}_{k}$ is a QR factorization, and each block transformation is embedded in the identity when updating $\mathbf{Q}_{k}$. Set $(\mathbf{A}_{k})_{j + 1, j}, (\mathbf{A}_{k})_{j, j + 1} \leftarrow 0$ if $\lvert (\mathbf{A}_{k})_{j + 1, j}\rvert \leq \tau(\lvert (\mathbf{A}_{k})_{jj}\rvert + \lvert (\mathbf{A}_{k})_{j + 1, j + 1}\rvert)$, and split at these entries. Stop when all blocks have size one. The diagonal entries and columns of $\mathbf{Q}_{k}$ approximate the eigenvalues and eigenvectors of $\mathbf{T}$. If $\mathbf{T} = \mathbf{Q}_{H}^{T} \mathbf{A} \mathbf{Q}_{H}$, the eigenvectors of $\mathbf{A}$ are approximated by the columns of $\mathbf{Q}_{H} \mathbf{Q}_{k}$.
:::

::: definition:Wilkinson Shift
Let $\mathbf{A}_{k} \in \mathbb{R}^{n, n}$. Assume $n \geq 2$ and $\mathbf{A}_{k} = \mathbf{A}_{k}^{T}$. Set $\mathbf{B} := \begin{pmatrix} a & b \\ b & d \end{pmatrix}$ to be the trailing principal submatrix of order two and $\delta := \frac{a - d}{2}$. The Wilkinson shift is the eigenvalue of $\mathbf{B}$ nearest to $d$, choosing either eigenvalue in a tie. If $b \neq 0$, then it is given by $\mu = d - \frac{\operatorname{sign}(\delta)b^{2}}{\lvert \delta\rvert + (\delta^{2} + b^{2})^{\frac{1}{2}}}$, with $\operatorname{sign}(0) = 1$. If $b = 0$, then $\mu = d$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\mathbf{A}$ is tridiagonal. In exact arithmetic, shifted QR iteration with the Wilkinson shift and deflation converges. For each unreduced active block, convergence of its trailing subdiagonal entry to zero is at least quadratic and is generically cubic.
:::

::: definition:Jacobi Algorithm
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\tau > 0$. Assume $\mathbf{A} = \mathbf{A}^{T}$. Set $\mathbf{B} := \mathbf{A}$ and $\mathbf{Q} := \mathbf{I}$. Sweep cyclically through $(p, q) = (1, 2), (1, 3), \ldots, (n - 1, n)$. For each pair, set $a := B_{pp}$, $b := B_{qq}$, $d := B_{pq}$, and choose $\theta \in [-\frac{\pi}{4}, \frac{\pi}{4}]$ satisfying $(b - a)\sin(2\theta) = 2d\cos(2\theta)$, with $\theta = 0$ if $d = 0$. The Jacobi rotation $\mathbf{J}$ equals the identity except for $\mathbf{J}_{\{p, q\}, \{p, q\}} = \begin{pmatrix}\cos\theta & \sin\theta\\-\sin\theta & \cos\theta\end{pmatrix}$. Update
$$
\begin{aligned}
\mathbf{B} &\leftarrow \mathbf{J}^{T} \mathbf{B} \mathbf{J},\\
\mathbf{Q} &\leftarrow \mathbf{Q} \mathbf{J}.
\end{aligned}
$$
Stop when $(\sum_{p \neq q}\lvert B_{pq}\rvert^{2})^{\frac{1}{2}} \leq \tau\lVert \mathbf{A}\rVert_{F}$. The diagonal entries of $\mathbf{B}$ and columns of $\mathbf{Q}$ approximate the eigenvalues and eigenvectors of $\mathbf{A}$.
:::

::: definition:Irreducible Tridiagonal Matrix
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\mathbf{A}$ is tridiagonal. The matrix $\mathbf{A}$ is an irreducible tridiagonal matrix if for any $i \in \{1, \ldots, n - 1\}$, $A_{i + 1, i} \neq 0$.
:::

::: theorem:Eigenvalue Interlacing
Let $\mathbf{A} \in \mathbb{R}^{n, n}$. Assume $\mathbf{A}$ is symmetric, tridiagonal, and irreducible. Set $\lambda_{1, k} < \cdots < \lambda_{k, k}$ to be the eigenvalues of its leading principal submatrix of order $k$. For any $1 \leq j \leq k < n$, the eigenvalues satisfy $\lambda_{j, k + 1} < \lambda_{j, k} < \lambda_{j + 1, k + 1}$.
:::

::: definition:Sturm Sequence
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $t \in \mathbb{R}$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\mathbf{A}$ is tridiagonal. Set $a_{i} := A_{ii}$, $b_{i} := A_{i, i + 1}$, and $\mathbf{A}_{i}$ to be the leading principal submatrix of order $i$. The Sturm sequence at $t$ is $p_{0}(t), p_{1}(t), \ldots, p_{n}(t)$, where $p_{0}(t) := 1$ and $p_{i}(t) := \det(\mathbf{A}_{i} - t \mathbf{I})$. It is computed by
$$
\begin{aligned}
p_{1}(t) &= a_{1} - t,\\
p_{i}(t) &= (a_{i} - t)p_{i - 1}(t) - b_{i - 1}^{2}p_{i - 2}(t), \quad i = 2, \ldots, n.
\end{aligned}
$$
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $t \in \mathbb{R}$. Assume $\mathbf{A}$ is symmetric tridiagonal. Split $\mathbf{A}$ at zero subdiagonal entries. The number of eigenvalues below $t$ is the sum of the Sturm sign-change counts of the resulting blocks, deleting zero terms before counting.
:::

::: definition:Sturm Bisection
Let $\mathbf{A} \in \mathbb{R}^{n, n}$, $j \in \{1, \ldots, n\}$, $\ell, u \in \mathbb{R}$, and $\tau > 0$. Assume $\mathbf{A} = \mathbf{A}^{T}$ and $\mathbf{A}$ is tridiagonal. Set $N(t)$ to be the number of eigenvalues strictly less than $t$, computed by Sturm sign counts, and choose $\ell < u$ s.t. $N(\ell) < j \leq N(u)$. Sturm bisection for the $j$th smallest eigenvalue repeatedly sets $m \leftarrow \frac{\ell + u}{2}$ and replaces $\ell$ by $m$ if $N(m) < j$, or $u$ by $m$ otherwise. It stops when $u - \ell \leq \tau$ and returns $\frac{\ell + u}{2}$.
:::

### Singular Value Algorithms
::: definition:Upper Bidiagonal Matrix
Let $\mathbf{B} \in \mathbb{R}^{n, k}$. The matrix $\mathbf{B}$ is an upper bidiagonal matrix if for any $(i, j)$ with $j \neq i$ and $j \neq i + 1$, $B_{ij} = 0$.
:::

::: theorem:Golub-Kahan Bidiagonalization
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Set $\mathbf{B} := \mathbf{A}$ and $F(\mathbf{x}) := \mathbf{I} - 2 \mathbf{v} \mathbf{v}^{T}$, where
$$
\mathbf{v} := \frac{\mathbf{x} + \operatorname{sign}(x_{1})\lVert \mathbf{x}\rVert_{2} \mathbf{e}_{1}}{\lVert \mathbf{x} + \operatorname{sign}(x_{1})\lVert \mathbf{x}\rVert_{2} \mathbf{e}_{1}\rVert_{2}}
$$
for $\mathbf{x} \neq 0$, with $\operatorname{sign}(0) = 1$ and $F(0) = \mathbf{I}$. For $i = 1, \ldots, \min\{n, k\}$, compute
$$
\begin{aligned}
\mathbf{L}_{i} &\leftarrow \operatorname{diag}(\mathbf{I}_{i - 1}, F(\mathbf{B}_{i:n, i})),\\
\mathbf{B} &\leftarrow \mathbf{L}_{i} \mathbf{B},\\
\mathbf{R}_{i} &\leftarrow \operatorname{diag}(\mathbf{I}_{i}, F(\mathbf{B}_{i, i + 1:k}^{T}))\quad (i < k),\\
\mathbf{B} &\leftarrow \mathbf{B} \mathbf{R}_{i}\quad (i < k).
\end{aligned}
$$
Apply the reflectors to the active submatrices by rank-one updates and store their vectors. In exact arithmetic, $\mathbf{U} := \mathbf{L}_{1} \cdots \mathbf{L}_{\min\{n, k\}}$ and $\mathbf{V} := \mathbf{R}_{1} \cdots \mathbf{R}_{\min\{n, k - 1\}}$ satisfy $\mathbf{U}^{T} \mathbf{A} \mathbf{V} = \mathbf{B}$, with $\mathbf{B}$ upper bidiagonal and $\mathbf{U}, \mathbf{V}$ orthogonal.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $n \geq k$. The operation count of Golub-Kahan bidiagonalization is $\approx 4nk^{2} - \frac{4}{3}k^{3}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, k}$. Assume $n \geq k$. Compute its SVD in two stages:
$$
\begin{aligned}
\mathbf{U}_{0}^{T} \mathbf{A} \mathbf{V}_{0} &= \mathbf{B}\quad\text{by Golub--Kahan bidiagonalization},\\
\mathbf{B} &= \mathbf{P} \boldsymbol{\Sigma} \mathbf{Q}^{T}\quad\text{by bidiagonal SVD QR iteration},\\
\mathbf{U} &\leftarrow \mathbf{U}_{0} \mathbf{P},\\
\mathbf{V} &\leftarrow \mathbf{V}_{0} \mathbf{Q}.
\end{aligned}
$$
The output is $\mathbf{A} = \mathbf{U} \boldsymbol{\Sigma} \mathbf{V}^{T}$, with the nonnegative diagonal entries of $\boldsymbol{\Sigma}$ and corresponding columns of $\mathbf{U}, \mathbf{V}$ ordered by decreasing singular value. For a wide matrix, apply the procedure to $\mathbf{A}^{T}$ and interchange the left and right factors.
:::

## Iterative Methods
### Arnoldi and Lanczos
::: definition:Krylov Sequence
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. The Krylov sequence generated by $\mathbf{A}$ and $\mathbf{b}$ is $\mathbf{b}, \mathbf{A} \mathbf{b}, \mathbf{A}^{2} \mathbf{b}, \ldots$.
:::

::: definition:Krylov Subspace
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\mathbf{b} \in \mathbb{C}^{n}$, and $k \geq 1$ be an integer. The $k$th Krylov subspace is $\mathcal{K}_{k}(\mathbf{A}, \mathbf{b}) := \operatorname{span}(\{\mathbf{b}, \mathbf{A} \mathbf{b}, \ldots, \mathbf{A}^{k - 1} \mathbf{b}\})$.
:::

::: definition:Krylov Matrix
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\mathbf{b} \in \mathbb{C}^{n}$, and $k \geq 1$ be an integer. The Krylov matrix is $\mathbf{K}_{k} := \begin{pmatrix} \mathbf{b} & \mathbf{A} \mathbf{b} & \cdots & \mathbf{A}^{k - 1} \mathbf{b} \end{pmatrix} \in \mathbb{C}^{n, k}$.
:::

::: definition:Arnoldi Iteration
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{b} \neq 0$. Set $\mathbf{q}_{1} := \frac{\mathbf{b}}{\lVert \mathbf{b}\rVert_{2}}$. For $k = 1, 2, \ldots$, Arnoldi performs the following operations:
$$
\begin{aligned}
\mathbf{v} &\leftarrow \mathbf{A} \mathbf{q}_{k},\\
H_{jk} &\leftarrow \mathbf{q}_{j}^{H} \mathbf{v}, \mathbf{v} \leftarrow \mathbf{v} - H_{jk} \mathbf{q}_{j}\quad (j = 1, \ldots, k),\\
H_{k + 1, k} &\leftarrow \lVert \mathbf{v}\rVert_{2},\\
\mathbf{q}_{k + 1} &\leftarrow \frac{\mathbf{v}}{H_{k + 1, k}}\quad\text{if }H_{k + 1, k} > 0.
\end{aligned}
$$
The iteration stops if $H_{k + 1, k} = 0$. For any $i > j + 1$, the Hessenberg matrix $\mathbf{H}_{k} := (H_{ij})_{i, j = 1}^{k}$ has $H_{ij} = 0$.
:::

::: definition:Ritz Value
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{Q}_{k} \in \mathbb{C}^{n, k}$. Assume $\mathbf{Q}_{k}^{H} \mathbf{Q}_{k} = \mathbf{I}$. The Ritz values of $\mathbf{A}$ on $\operatorname{range}(\mathbf{Q}_{k})$ are the eigenvalues of $\mathbf{Q}_{k}^{H} \mathbf{A} \mathbf{Q}_{k}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume Arnoldi reaches step $k$ in exact arithmetic. Set $\mathbf{Q}_{k} := \begin{pmatrix} \mathbf{q}_{1} & \cdots & \mathbf{q}_{k} \end{pmatrix}$ and $\mathbf{v}_{k} := \mathbf{A} \mathbf{q}_{k} - \mathbf{Q}_{k}(H_{1k}, \ldots, H_{kk})^{T}$. $\mathbf{K}_{k} = \mathbf{Q}_{k} \mathbf{R}_{k}$ is a reduced QR factorization, $\mathbf{H}_{k} = \mathbf{Q}_{k}^{H} \mathbf{A} \mathbf{Q}_{k}$, and $\mathbf{A} \mathbf{Q}_{k} = \mathbf{Q}_{k} \mathbf{H}_{k} + \mathbf{v}_{k} \mathbf{e}_{k}^{T}$. If $\mathbf{v}_{k} \neq 0$, then $\mathbf{A} \mathbf{Q}_{k} = \mathbf{Q}_{k + 1} \tilde{\mathbf{H}}_{k}$, where $\tilde{\mathbf{H}}_{k} := \begin{pmatrix}\mathbf{H}_{k}\\H_{k + 1, k} \mathbf{e}_{k}^{T} \end{pmatrix}$. If $\mathbf{v}_{k} = 0$, then $\mathcal{K}_{k}(\mathbf{A}, \mathbf{b})$ is $\mathbf{A}$-invariant.
:::

::: definition:Arnoldi Approximation Problem
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\mathbf{b} \in \mathbb{C}^{n}$, and $k \geq 1$ be an integer. Set $\mathcal{M}_{k} := \{p \in \mathbb{C}[z] : \deg p = k, p\text{ is monic}\}$. The Arnoldi approximation problem is to minimize $\lVert p(\mathbf{A}) \mathbf{b}\rVert_{2}$ over $p \in \mathcal{M}_{k}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{K}_{k}$ has full column rank and Arnoldi is performed in exact arithmetic. The unique solution of the Arnoldi approximation problem is $\pi_{k}(z) = \det(z \mathbf{I} - \mathbf{H}_{k})$.
::: ^arnoldi-polynomial-characterization

*Proof.*
The minimization is a least squares problem with residual $\mathbf{A}^{k} \mathbf{b} + \mathbf{z}$, $\mathbf{z} \in \mathcal{K}_{k}(\mathbf{A}, \mathbf{b})$, so optimality is equivalent to $\mathbf{Q}_{k}^{H} p(\mathbf{A}) \mathbf{b} = 0$. The Arnoldi relation gives $\mathbf{Q}_{k}^{H} \mathbf{A}^{j} \mathbf{b} = \lVert \mathbf{b}\rVert_{2} \mathbf{H}_{k}^{j} \mathbf{e}_{1}$ for $0 \leq j \leq k$. Cayley–Hamilton therefore gives $\mathbf{Q}_{k}^{H} \pi_{k}(\mathbf{A}) \mathbf{b} = 0$. Two minimizing monic polynomials would differ by a polynomial $d$ of degree at most $k - 1$ with $d(\mathbf{A}) \mathbf{b} = 0$. Full column rank of $\mathbf{K}_{k}$ implies $d = 0$.

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\mathbf{b} \in \mathbb{C}^{n}$, $\sigma \in \mathbb{C}$, and $\mathbf{U} \in \mathbb{C}^{n, n}$. Assume $\mathbf{U}$ is unitary and Arnoldi reaches step $k$ in exact arithmetic. Set $\{\theta_{j}\}$ to be its Ritz values. Replacing $(\mathbf{A}, \mathbf{b})$ by $(\mathbf{A} + \sigma \mathbf{I}, \mathbf{b})$ gives Ritz values $\{\theta_{j} + \sigma\}$. Replacing it by $(\sigma \mathbf{A}, \mathbf{b})$ with $\sigma \neq 0$ gives $\{\sigma\theta_{j}\}$. Replacing it by $(\mathbf{U} \mathbf{A} \mathbf{U}^{H}, \mathbf{U} \mathbf{b})$ leaves the Ritz values unchanged.
:::

::: definition:Lanczos Iteration
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A} = \mathbf{A}^{H}$ and $\mathbf{b} \neq 0$. Set $\mathbf{q}_{0} := 0$, $\beta_{0} := 0$, and $\mathbf{q}_{1} := \frac{\mathbf{b}}{\lVert \mathbf{b}\rVert_{2}}$. For $k = 1, 2, \ldots$, Lanczos performs the following operations:
$$
\begin{aligned}
\mathbf{v} &\leftarrow \mathbf{A} \mathbf{q}_{k} - \beta_{k - 1} \mathbf{q}_{k - 1},\\
\alpha_{k} &\leftarrow \mathbf{q}_{k}^{H} \mathbf{v},\\
\mathbf{v} &\leftarrow \mathbf{v} - \alpha_{k} \mathbf{q}_{k},\\
\beta_{k} &\leftarrow \lVert \mathbf{v}\rVert_{2},\\
\mathbf{q}_{k + 1} &\leftarrow \frac{\mathbf{v}}{\beta_{k}}\quad\text{if }\beta_{k} > 0.
\end{aligned}
$$
The iteration stops if $\beta_{k} = 0$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A} = \mathbf{A}^{H}$ and Lanczos reaches step $k$ in exact arithmetic. Set $\mathbf{Q}_{k} := \begin{pmatrix} \mathbf{q}_{1} & \cdots & \mathbf{q}_{k} \end{pmatrix}$ and $\mathbf{v}_{k} := \mathbf{A} \mathbf{q}_{k} - \beta_{k - 1} \mathbf{q}_{k - 1} - \alpha_{k} \mathbf{q}_{k}$. $\mathbf{T}_{k} = \mathbf{Q}_{k}^{H} \mathbf{A} \mathbf{Q}_{k}$ is real symmetric tridiagonal with diagonal $\alpha_{1}, \ldots, \alpha_{k}$ and off-diagonal $\beta_{1}, \ldots, \beta_{k - 1}$. The relation $\mathbf{A} \mathbf{Q}_{k} = \mathbf{Q}_{k} \mathbf{T}_{k} + \mathbf{v}_{k} \mathbf{e}_{k}^{T}$ holds.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. Assume $\mathbf{A} = \mathbf{A}^{H}$. Each Lanczos step without reorthogonalization requires one matrix-vector product and $O(n)$ additional operations.
:::

::: definition:Jacobi Matrix
Let $\mathbf{T} \in \mathbb{R}^{k, k}$. A Jacobi matrix is a symmetric tridiagonal matrix $\mathbf{T}$ with positive subdiagonal entries.
:::

::: proposition
Let $w \in L^{1}([-1, 1])$. Assume $w > 0$ almost everywhere. Set $\langle f, g\rangle_{w} := \int_{-1}^{1} f(x)g(x)w(x) dx$, $\lVert f\rVert_{w} := \langle f, f\rangle_{w}^{\frac{1}{2}}$, $q_{0} := 0$, $\beta_{0} := 0$, and $q_{1} := (\int_{-1}^{1}w(x) dx)^{-\frac{1}{2}}$. For $j = 1, 2, \ldots$, compute
$$
\begin{aligned}
v &\leftarrow xq_{j} - \beta_{j - 1}q_{j - 1},\\
\alpha_{j} &\leftarrow \langle q_{j}, v\rangle_{w},\\
v &\leftarrow v - \alpha_{j}q_{j},\\
\beta_{j} &\leftarrow \lVert v\rVert_{w},\\
q_{j + 1} &\leftarrow \frac{v}{\beta_{j}}.
\end{aligned}
$$
The polynomials are orthonormal with $\deg q_{j} = j - 1$. The Jacobi matrix $\mathbf{T}_{k}$ with diagonal $\alpha_{1}, \ldots, \alpha_{k}$ and off-diagonal $\beta_{1}, \ldots, \beta_{k - 1}$ satisfies $\det(x \mathbf{I} - \mathbf{T}_{k}) = C_{k}q_{k + 1}(x)$, where $C_{k}$ is the reciprocal leading coefficient of $q_{k + 1}$. Its zeros are distinct and lie in $(-1, 1)$.
:::

*Proof.*
For $i \leq j - 2$, $\langle xq_{j}, q_{i}\rangle_{w} = \langle q_{j}, xq_{i}\rangle_{w} = 0$, which gives the three-term recurrence. The monic polynomials $C_{k}q_{k + 1}$ and determinants $\det(x \mathbf{I} - \mathbf{T}_{k})$ satisfy the same recurrence $d_{k} = (x - \alpha_{k})d_{k - 1} - \beta_{k - 1}^{2}d_{k - 2}$, with $d_{0} = 1$ and $d_{1} = x - \alpha_{1}$. If $q_{k + 1}$ had fewer than $k$ sign changes in $(-1, 1)$, multiplying by the product of its sign-change factors would give a nonzero integral against $w$, contradicting orthogonality to polynomials of degree below $k$.

::: proposition
Let $x_{1}, \ldots, x_{k} \in [-1, 1]$ be distinct. There exist unique weights $w_{1}, \ldots, w_{k}$ s.t. for any polynomial $f$ of degree at most $k - 1$, $\int_{-1}^{1} f(x) dx = \sum_{j = 1}^{k} w_{j}f(x_{j})$.
::: ^quadrature-interpolation

::: proposition
Let $k \geq 1$ be an integer. The quadrature rule with nodes at the zeros of the degree-$k$ Legendre polynomial and weights from [[#^quadrature-interpolation|quadrature interpolation]] is the Gauss–Legendre rule. Its degree of exactness is $2k - 1$, the largest possible for a $k$-node rule on $[-1, 1]$.
:::

*Proof.*
Write $I(f) := \int_{-1}^{1} f(x) dx$ and $I_{k}(f) := \sum_{j = 1}^{k} w_{j}f(x_{j})$. For any nodes, $f(x) = \prod_{j = 1}^{k}(x - x_{j})^{2}$ satisfies $I(f) > 0 = I_{k}(f)$, so exactness cannot reach degree $2k$. Let $L_{k}$ be the degree-$k$ Legendre polynomial. For $\deg f \leq 2k - 1$, polynomial division gives $f = gL_{k} + r$ with $\deg g, \deg r \leq k - 1$. Legendre orthogonality with weight $1$ gives $I(gL_{k}) = 0$, and its zeros give $I_{k}(gL_{k}) = 0$. Thus $I(f) = I(r) = I_{k}(r) = I_{k}(f)$.

::: proposition
Let $k \geq 1$ be an integer. Set $\mathbf{T}_{k} \in \mathbb{R}^{k, k}$ to be tridiagonal with $(\mathbf{T}_{k})_{jj} := 0$ for $1 \leq j \leq k$ and $(\mathbf{T}_{k})_{j, j + 1} := (\mathbf{T}_{k})_{j + 1, j} := \frac{j}{(4j^{2} - 1)^{\frac{1}{2}}}$ for $1 \leq j < k$. Compute $\mathbf{T}_{k} = \mathbf{V} \operatorname{diag}(\lambda_{1}, \ldots, \lambda_{k}) \mathbf{V}^{T}$ with $\mathbf{V} = \begin{pmatrix} \mathbf{v}_{1} & \cdots & \mathbf{v}_{k} \end{pmatrix}$ orthogonal. For any $1 \leq j \leq k$, the Gauss–Legendre nodes and weights are $x_{j} = \lambda_{j}$ and $w_{j} = 2(\mathbf{v}_{j})_{1}^{2}$.
:::

### Krylov Solvers
::: definition:GMRES
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular and $\mathbf{b} \neq 0$. Set $\mathbf{x}_{0} := 0$ and $\beta := \lVert \mathbf{b}\rVert_{2}$. GMRES chooses $\mathbf{x}_{k} \in \mathcal{K}_{k}(\mathbf{A}, \mathbf{b})$ minimizing $\lVert \mathbf{b} - \mathbf{A} \mathbf{x}_{k}\rVert_{2}$. At step $k$, it extends Arnoldi and solves
$$
\begin{aligned}
\tilde{\mathbf{H}}_{k} &\leftarrow \begin{pmatrix}\mathbf{H}_{k}\\H_{k + 1, k} \mathbf{e}_{k}^{T} \end{pmatrix},\\
\mathbf{y}_{k} &\leftarrow \underset{\mathbf{y} \in \mathbb{C}^{k}}{\operatorname{argmin}}\lVert \beta \mathbf{e}_{1} - \tilde{\mathbf{H}}_{k} \mathbf{y}\rVert_{2},\\
\mathbf{x}_{k} &\leftarrow \mathbf{Q}_{k} \mathbf{y}_{k}.
\end{aligned}
$$
It stops when the residual is zero and keeps subsequent iterates fixed. The least squares problem remains valid at Arnoldi termination, with $H_{k + 1, k} = 0$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular. In exact arithmetic, GMRES from $\mathbf{x}_{0} = 0$ reaches $\mathbf{A}^{-1} \mathbf{b}$ in at most $n$ steps. Step $k$ of unrestarted GMRES uses one matrix-vector product, $O(nk)$ additional operations, and $O(nk)$ storage.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular, $\mathbf{b} \neq 0$, and GMRES is performed in exact arithmetic from $\mathbf{x}_{0} = 0$. Set $\mathbf{r}_{k} := \mathbf{b} - \mathbf{A} \mathbf{x}_{k}$ and $\mathcal{P}_{k} := \{p \in \mathbb{C}[z] : \deg p \leq k, p(0) = 1\}$. $\lVert \mathbf{r}_{k}\rVert_{2} = \underset{p \in \mathcal{P}_{k}}{\min}\lVert p(\mathbf{A}) \mathbf{b}\rVert_{2}$ and $\frac{\lVert \mathbf{r}_{k}\rVert_{2}}{\lVert \mathbf{b}\rVert_{2}} \leq \underset{p \in \mathcal{P}_{k}}{\inf}\lVert p(\mathbf{A})\rVert_{2}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$, $\mathbf{b} \in \mathbb{C}^{n}$, $\sigma \in \mathbb{C} \setminus \{0\}$, and $\mathbf{U} \in \mathbb{C}^{n, n}$. Assume $\mathbf{A}$ is nonsingular and $\mathbf{U}$ is unitary. Set $\mathbf{r}_{k}$ to be the exact-arithmetic GMRES residual from $\mathbf{x}_{0} = 0$. Replacing $(\mathbf{A}, \mathbf{b})$ by $(\sigma \mathbf{A}, \sigma \mathbf{b})$ gives residual $\sigma \mathbf{r}_{k}$. Replacing it by $(\mathbf{U} \mathbf{A} \mathbf{U}^{H}, \mathbf{U} \mathbf{b})$ gives $\mathbf{U} \mathbf{r}_{k}$. GMRES is not generally invariant under shifts $\mathbf{A} \leftarrow \mathbf{A} + \tau \mathbf{I}$ with $\tau \in \mathbb{C}$.
:::

::: definition:Matrix Condition Number
Let $\mathbf{A} \in \mathbb{C}^{n, n}$. Assume $\mathbf{A}$ is nonsingular. Its spectral condition number is $\kappa_{2}(\mathbf{A}) := \lVert \mathbf{A}\rVert_{2}\lVert \mathbf{A}^{-1}\rVert_{2} = \frac{\sigma_{\max}(\mathbf{A})}{\sigma_{\min}(\mathbf{A})}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular and diagonalizable, $\mathbf{b} \neq 0$, and GMRES is performed in exact arithmetic from $\mathbf{x}_{0} = 0$. Set $\mathbf{A} = \mathbf{X} \boldsymbol{\Lambda} \mathbf{X}^{-1}$, $\mathbf{r}_{k} := \mathbf{b} - \mathbf{A} \mathbf{x}_{k}$, and $\mathcal{P}_{k} := \{p \in \mathbb{C}[z] : \deg p \leq k, p(0) = 1\}$.
$$
\frac{\lVert \mathbf{r}_{k}\rVert_{2}}{\lVert \mathbf{b}\rVert_{2}} \leq \kappa_{2}(\mathbf{X})\underset{p \in \mathcal{P}_{k}}{\inf}\underset{\lambda \in \sigma(\mathbf{A})}{\max}\lvert p(\lambda)\rvert.
$$
:::

*Proof.*
For $p \in \mathcal{P}_{k}$, $\lVert p(\mathbf{A})\rVert_{2} = \lVert \mathbf{X} p(\boldsymbol{\Lambda}) \mathbf{X}^{-1}\rVert_{2} \leq \kappa_{2}(\mathbf{X})\underset{\lambda \in \sigma(\mathbf{A})}{\max}\lvert p(\lambda)\rvert$. Apply the GMRES polynomial bound.

::: remark
The CG recurrence, orthogonality, subspace minimization, polynomial error bound, finite termination, and Chebyshev bound are collected in [[Conjugate Gradient Method]]. For complex Hermitian $\mathbf{A} \succ 0$, the same recurrence uses the Hermitian inner product $\langle \mathbf{u}, \mathbf{v}\rangle := \mathbf{u}^{H} \mathbf{v}$.
:::

::: remark
For [[Conjugate Gradient Method#^cg-subspace-optimality|CG subspace optimality]], nested search spaces give $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{\mathbf{A}} \leq \lVert \mathbf{x}_{k - 1} - \mathbf{x}_{*}\rVert_{\mathbf{A}}$. The corresponding polynomial characterization is $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{\mathbf{A}} = \underset{q \in \mathcal{P}_{k}}{\min}\lVert q(\mathbf{A})(\mathbf{x}_{0} - \mathbf{x}_{*})\rVert_{\mathbf{A}}$, with $\mathcal{P}_{k}$ as in the [[Conjugate Gradient Method#^cg-polynomial-bound|polynomial error bound]].
:::

::: definition:Biorthogonal Vectors
Let $\mathbf{V}, \mathbf{W} \in \mathbb{C}^{n, k}$. Their columns are biorthogonal if $\mathbf{W}^{H} \mathbf{V} = \mathbf{I}$.
:::

::: definition:Tridiagonal Biorthogonalization
Let $\mathbf{A}, \mathbf{V} \in \mathbb{C}^{n, n}$. Assume $\mathbf{V}$ is nonsingular. A tridiagonal biorthogonalization is a factorization $\mathbf{A} = \mathbf{V} \mathbf{T} \mathbf{V}^{-1}$ with $\mathbf{T}$ tridiagonal. The associated dual basis is $\mathbf{W} := \mathbf{V}^{-H}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{v}_{1}, \mathbf{w}_{1} \in \mathbb{C}^{n}$. Assume $\mathbf{w}_{1}^{H} \mathbf{v}_{1} = 1$. Set $\mathbf{v}_{0} := \mathbf{w}_{0} := 0$ and $\beta_{0} := \gamma_{0} := 0$. Two-sided Lanczos performs
$$
\begin{aligned}
\alpha_{j} &\leftarrow \mathbf{w}_{j}^{H} \mathbf{A} \mathbf{v}_{j},\\
\mathbf{u} &\leftarrow \mathbf{A} \mathbf{v}_{j} - \alpha_{j} \mathbf{v}_{j} - \gamma_{j - 1} \mathbf{v}_{j - 1},\\
\mathbf{z} &\leftarrow \mathbf{A}^{H} \mathbf{w}_{j} - \bar{\alpha}_{j} \mathbf{w}_{j} - \bar{\beta}_{j - 1} \mathbf{w}_{j - 1},\\
\beta_{j} &\leftarrow \lVert \mathbf{u}\rVert_{2},\\
\gamma_{j} &\leftarrow \frac{\mathbf{z}^{H} \mathbf{u}}{\beta_{j}},\\
\mathbf{v}_{j + 1} &\leftarrow \frac{\mathbf{u}}{\beta_{j}},\\
\mathbf{w}_{j + 1} &\leftarrow \frac{\mathbf{z}}{\bar{\gamma}_{j}}
\end{aligned}
$$
for $j = 1, 2, \ldots$, stopping before division if $\mathbf{u} = 0$, $\mathbf{z} = 0$, or $\mathbf{z}^{H} \mathbf{u} = 0$. In exact arithmetic before breakdown, $\mathbf{V}_{k} := \begin{pmatrix} \mathbf{v}_{1} & \cdots & \mathbf{v}_{k} \end{pmatrix}$ and $\mathbf{W}_{k} := \begin{pmatrix} \mathbf{w}_{1} & \cdots & \mathbf{w}_{k} \end{pmatrix}$ satisfy $\mathbf{W}_{k}^{H} \mathbf{V}_{k} = \mathbf{I}$ and $\mathbf{W}_{k}^{H} \mathbf{A} \mathbf{V}_{k} = \mathbf{T}_{k}$, where $\mathbf{T}_{k}$ has diagonal $\alpha_{j}$, subdiagonal $\beta_{j}$, and superdiagonal $\gamma_{j}$. Moreover, $\mathbf{A} \mathbf{V}_{k} = \mathbf{V}_{k} \mathbf{T}_{k} + \beta_{k} \mathbf{v}_{k + 1} \mathbf{e}_{k}^{T}$, $\mathbf{A}^{H} \mathbf{W}_{k} = \mathbf{W}_{k} \mathbf{T}_{k}^{H} + \bar{\gamma}_{k} \mathbf{w}_{k + 1} \mathbf{e}_{k}^{T}$, $\mathbf{v}_{j} \in \mathcal{K}_{j}(\mathbf{A}, \mathbf{v}_{1})$, and $\mathbf{w}_{j} \in \mathcal{K}_{j}(\mathbf{A}^{H}, \mathbf{w}_{1})$.
:::

::: definition:CGN
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular. CGN applies [[Conjugate Gradient Method#^conjugate-gradient-method|CG]] to $\mathbf{A}^{H} \mathbf{A} \mathbf{x} = \mathbf{A}^{H} \mathbf{b}$, evaluating products as $\mathbf{A}^{H}(\mathbf{A} \mathbf{v})$ without forming $\mathbf{A}^{H} \mathbf{A}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular, $\mathbf{b} \neq 0$, and CGN is performed in exact arithmetic from $\mathbf{x}_{0} = 0$. Set $\kappa := \kappa_{2}(\mathbf{A})$ and $\mathbf{r}_{k} := \mathbf{b} - \mathbf{A} \mathbf{x}_{k}$. For any $k \geq 1$, $\frac{\lVert \mathbf{r}_{k}\rVert_{2}}{\lVert \mathbf{r}_{0}\rVert_{2}} \leq 2(\frac{\kappa - 1}{\kappa + 1})^{k}$.
:::

::: definition:BCG
Let $\mathbf{A} \in \mathbb{C}^{n, n}$ and $\mathbf{b}, \mathbf{s}_{0} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ is nonsingular and $\mathbf{s}_{0}^{H} \mathbf{b} \neq 0$. Set $\mathbf{x}_{0} := 0$, $\mathbf{r}_{0} := \mathbf{p}_{0} := \mathbf{b}$, $\mathbf{q}_{0} := \mathbf{s}_{0}$, and $\rho_{0} := \mathbf{s}_{0}^{H} \mathbf{r}_{0}$. For $k = 1, 2, \ldots$, BCG performs
$$
\begin{aligned}
\mathbf{v}_{k} &\leftarrow \mathbf{A} \mathbf{p}_{k - 1},\\
\mathbf{u}_{k} &\leftarrow \mathbf{A}^{H} \mathbf{q}_{k - 1},\\
\alpha_{k} &\leftarrow \frac{\rho_{k - 1}}{\mathbf{q}_{k - 1}^{H} \mathbf{v}_{k}},\\
\mathbf{x}_{k} &\leftarrow \mathbf{x}_{k - 1} + \alpha_{k} \mathbf{p}_{k - 1},\\
\mathbf{r}_{k} &\leftarrow \mathbf{r}_{k - 1} - \alpha_{k} \mathbf{v}_{k},\\
\mathbf{s}_{k} &\leftarrow \mathbf{s}_{k - 1} - \bar{\alpha}_{k} \mathbf{u}_{k},\\
\rho_{k} &\leftarrow \mathbf{s}_{k}^{H} \mathbf{r}_{k},\\
\beta_{k} &\leftarrow \frac{\rho_{k}}{\rho_{k - 1}},\\
\mathbf{p}_{k} &\leftarrow \mathbf{r}_{k} + \beta_{k} \mathbf{p}_{k - 1},\\
\mathbf{q}_{k} &\leftarrow \mathbf{s}_{k} + \bar{\beta}_{k} \mathbf{q}_{k - 1},
\end{aligned}
$$
stopping if $\mathbf{r}_{k} = 0$. A zero $\rho_{k - 1}$ or $\mathbf{q}_{k - 1}^{H} \mathbf{v}_{k}$ causes breakdown before division. In exact arithmetic without breakdown, $\mathbf{r}_{k} = \mathbf{b} - \mathbf{A} \mathbf{x}_{k}$, $\mathbf{x}_{k} \in \mathcal{K}_{k}(\mathbf{A}, \mathbf{b})$, and $\mathbf{r}_{k} \perp \mathcal{K}_{k}(\mathbf{A}^{H}, \mathbf{s}_{0})$.
:::

::: definition:Preconditioner
Let $\mathbf{A}, \mathbf{M} \in \mathbb{C}^{n, n}$ and $\mathbf{b} \in \mathbb{C}^{n}$. Assume $\mathbf{A}$ and $\mathbf{M}$ are nonsingular. Left preconditioning by $\mathbf{M}$ gives $\mathbf{M}^{-1} \mathbf{A} \mathbf{x} = \mathbf{M}^{-1} \mathbf{b}$. Right preconditioning gives $\mathbf{A} \mathbf{M}^{-1} \mathbf{y} = \mathbf{b}$ with $\mathbf{x} = \mathbf{M}^{-1} \mathbf{y}$.
:::

::: remark
The preconditioned CG recurrence and error bound are given in [[Conjugate Gradient Method]]. For $\mathbf{M} = \mathbf{C}^{T} \mathbf{C} \succ 0$ and $\mathbf{A} \succ 0$, $\mathbf{M}^{-1} \mathbf{A} = \mathbf{C}^{-1}(\mathbf{C}^{-T} \mathbf{A} \mathbf{C}^{-1}) \mathbf{C}$, so $\kappa_{2}(\mathbf{C}^{-T} \mathbf{A} \mathbf{C}^{-1}) = \frac{\lambda_{\max}(\mathbf{M}^{-1} \mathbf{A})}{\lambda_{\min}(\mathbf{M}^{-1} \mathbf{A})}$. This eigenvalue ratio need not equal $\kappa_{2}(\mathbf{M}^{-1} \mathbf{A})$, since $\mathbf{M}^{-1} \mathbf{A}$ need not be symmetric.
:::
