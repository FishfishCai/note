::: definition:Krylov Sequence
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{p}_{0}, \mathbf{p}_{1}, \ldots$ be a finite sequence of vectors in $\mathbb{R}^{n}$. The sequence is a Krylov sequence for $\mathbf{A}$ if $\mathbf{A} \mathbf{p}_{i} \in \operatorname{span}(\{\mathbf{p}_{0}, \ldots, \mathbf{p}_{i}, \mathbf{p}_{i + 1}\})$ whenever $\mathbf{p}_{i + 1}$ is present.
:::

::: definition:$\mathbf{A}$-Orthogonal Krylov Sequence
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{p}_{0}, \mathbf{p}_{1}, \ldots$ be a finite sequence of vectors in $\mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ and the sequence is a Krylov sequence for $\mathbf{A}$. The sequence is an $\mathbf{A}$-orthogonal Krylov sequence if for any $i \neq j$, $\langle \mathbf{p}_{i}, \mathbf{p}_{j}\rangle_{\mathbf{A}} = 0$.
:::

::: lemma
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{p}_{0}, \mathbf{p}_{1}, \ldots$ be a finite sequence of vectors in $\mathbb{R}^{n}$. Assume the sequence is an $\mathbf{A}$-orthogonal Krylov sequence. Whenever $\mathbf{p}_{i + 1}$ is present, $\mathbf{A} \mathbf{p}_{0} \in \operatorname{span}(\{\mathbf{p}_{0}, \mathbf{p}_{1}\})$ for $i = 0$, and $\mathbf{A} \mathbf{p}_{i} \in \operatorname{span}(\{\mathbf{p}_{i - 1}, \mathbf{p}_{i}, \mathbf{p}_{i + 1}\})$ for $i \geq 1$.
::: ^krylov-three-term

::: theorem:Krylov Recursion
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{p}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ and $\mathbf{p}_{0} \neq 0$. Set $\tilde{\mathbf{p}}_{0} := \mathbf{p}_{0}$. At step $k$, assume $\mathbf{p}_{0}, \ldots, \mathbf{p}_{k}$ is an $\mathbf{A}$-orthogonal Krylov sequence and $\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{i}\rangle = 0$ for $i = 0, \ldots, k - 1$. Set
$$
\begin{aligned}
a_{k} &:= -\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}},\\
\tilde{\mathbf{p}}_{k + 1} &:= \tilde{\mathbf{p}}_{k} + a_{k} \mathbf{A} \mathbf{p}_{k}.
\end{aligned}
$$
For $i = 0, \ldots, k$, $\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{i}\rangle = 0$.
::: ^krylov-recursion

*Proof.*
The initial hypotheses hold at $k = 0$. For $i < k$, $\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{i}\rangle = \langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{i}\rangle + a_{k}\langle \mathbf{p}_{k}, \mathbf{p}_{i}\rangle_{\mathbf{A}} = 0$. For $i = k$, $\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{k}\rangle = \langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle + a_{k}\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}} = 0$ by the choice of $a_{k}$.

::: remark
Any nonzero $\mathbf{p}_{k + 1}$ extending $\mathbf{p}_{0}, \ldots, \mathbf{p}_{k}$ to an $\mathbf{A}$-orthogonal Krylov sequence preserves both induction hypotheses. It need not be constructed from $\tilde{\mathbf{p}}_{k + 1}$.
:::

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$, and let $\mathbf{p}_{0}, \ldots, \mathbf{p}_{k}$ and $\tilde{\mathbf{p}}_{0}, \ldots, \tilde{\mathbf{p}}_{k + 1}$ be two finite sequences of vectors in $\mathbb{R}^{n}$. Assume the sequences are generated through step $k$ of [[#^krylov-recursion|Krylov Recursion]] and $\tilde{\mathbf{p}}_{k + 1} \neq 0$. Set
$$
\mathbf{p}_{k + 1}
:= \tilde{\mathbf{p}}_{k + 1}
- \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{k}\rangle_{\mathbf{A}}}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}} \mathbf{p}_{k}.
$$
The sequence $\mathbf{p}_{0}, \ldots, \mathbf{p}_{k + 1}$ is an $\mathbf{A}$-orthogonal Krylov sequence.
::: ^krylov-direction-construction

*Proof.*
Combining [[#^krylov-three-term|Lemma 3]] with the second induction condition at step $k + 1$ gives $\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{A} \mathbf{p}_{i}\rangle = 0$ for $i < k$, so $\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{i}\rangle_{\mathbf{A}} = 0$. To obtain $\mathbf{p}_{k + 1}$, subtract the components of $\tilde{\mathbf{p}}_{k + 1}$ along $\mathbf{p}_{0}, \ldots, \mathbf{p}_{k}$ with respect to the $\mathbf{A}$-inner product:
$$
\begin{aligned}
\mathbf{p}_{k + 1}
&= \tilde{\mathbf{p}}_{k + 1} - \sum_{i = 0}^{k}\frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{i}\rangle_{\mathbf{A}}}{\langle \mathbf{p}_{i}, \mathbf{p}_{i}\rangle_{\mathbf{A}}} \mathbf{p}_{i}\\
&= \tilde{\mathbf{p}}_{k + 1} - \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{k}\rangle_{\mathbf{A}}}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}} \mathbf{p}_{k}.
\end{aligned}
$$
Finally, $\mathbf{A} \mathbf{p}_{k} = \frac{\tilde{\mathbf{p}}_{k + 1} - \tilde{\mathbf{p}}_{k}}{a_{k}} \in \operatorname{span}(\{\mathbf{p}_{0}, \ldots, \mathbf{p}_{k + 1}\})$, so the extended sequence retains the Krylov property. 

::: remark
[[#^krylov-direction-construction|Proposition 5]] maintains two bases: $\langle \mathbf{p}_{i}, \mathbf{p}_{j}\rangle_{\mathbf{A}} = 0$ and $\langle \tilde{\mathbf{p}}_{i}, \tilde{\mathbf{p}}_{j}\rangle = 0$ for $i \neq j$. Since $\tilde{\mathbf{p}}_{0} = \mathbf{p}_{0}$ and
$$
\tilde{\mathbf{p}}_{k} = \mathbf{p}_{k} + \frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k - 1}\rangle_{\mathbf{A}}}{\langle \mathbf{p}_{k - 1}, \mathbf{p}_{k - 1}\rangle_{\mathbf{A}}} \mathbf{p}_{k - 1}
$$
for $k \geq 1$, the two bases satisfy $\operatorname{span}(\{\mathbf{p}_{0}, \ldots, \mathbf{p}_{k}\}) = \operatorname{span}(\{\tilde{\mathbf{p}}_{0}, \ldots, \tilde{\mathbf{p}}_{k}\})$. In particular, $\tilde{\mathbf{p}}_{k} \in \operatorname{span}(\{\mathbf{p}_{k - 1}, \mathbf{p}_{k}\})$ for $k \geq 1$, and $\mathbf{p}_{k} \in \operatorname{span}(\{\tilde{\mathbf{p}}_{0}, \ldots, \tilde{\mathbf{p}}_{k}\})$ for $k \geq 0$.
:::

::: definition:Fletcher–Reeves Form of Krylov Recursion
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{p}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ and $\mathbf{p}_{0} \neq 0$. Set $\tilde{\mathbf{p}}_{0} := \mathbf{p}_{0}$. The Fletcher–Reeves form of the recursion computes
$$
\begin{aligned}
a_{k} &= -\frac{\langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k}\rangle}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}},\\
\tilde{\mathbf{p}}_{k + 1} &= \tilde{\mathbf{p}}_{k} + a_{k} \mathbf{A} \mathbf{p}_{k},\\
\beta_{k + 1} &= \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \tilde{\mathbf{p}}_{k + 1}\rangle}{\langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k}\rangle},\\
\mathbf{p}_{k + 1} &= \tilde{\mathbf{p}}_{k + 1} + \beta_{k + 1} \mathbf{p}_{k}.
\end{aligned}
$$
Stop when $\tilde{\mathbf{p}}_{k + 1} = 0$.
::: ^krylov-fr-construction

::: remark
Each iteration of the [[#^krylov-fr-construction|Fletcher–Reeves construction]] requires one matrix-vector product $\mathbf{A} \mathbf{p}_{k}$ and $O(n)$ additional operations.
:::

::: remark
The [[#^krylov-fr-construction|Fletcher–Reeves form]] generates the same sequences as [[#^krylov-recursion|Krylov Recursion]] with every subsequent direction chosen by [[#^krylov-direction-construction|Proposition 5]]. The formula for $a_{k}$ is obvious. Substituting $\mathbf{A} \mathbf{p}_{k} = \frac{\tilde{\mathbf{p}}_{k + 1} - \tilde{\mathbf{p}}_{k}}{a_{k}}$ gives
$$
-\frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{k}\rangle_{\mathbf{A}}}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}} = -\frac{\langle \tilde{\mathbf{p}}_{k + 1}, \tilde{\mathbf{p}}_{k + 1}\rangle}{a_{k}\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}} = \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \tilde{\mathbf{p}}_{k + 1}\rangle}{\langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k}\rangle}.
$$
:::

::: definition:Conjugate Gradient Method
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{b}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$. Set $\tilde{\mathbf{p}}_{0} := \mathbf{p}_{0} := \mathbf{b} - \mathbf{A} \mathbf{x}_{0}$. The conjugate gradient method for $\mathbf{A} \mathbf{x} = \mathbf{b}$ uses the [[#^krylov-fr-construction|Fletcher–Reeves construction]] to compute
$$
\begin{aligned}
a_{k} &= -\frac{\langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k}\rangle}{\langle \mathbf{p}_{k}, \mathbf{p}_{k}\rangle_{\mathbf{A}}},\\
\mathbf{x}_{k + 1} &= \mathbf{x}_{k} - a_{k} \mathbf{p}_{k},\\
\tilde{\mathbf{p}}_{k + 1} &= \tilde{\mathbf{p}}_{k} + a_{k} \mathbf{A} \mathbf{p}_{k} = \mathbf{b} - \mathbf{A} \mathbf{x}_{k + 1}, \\
\beta_{k + 1} &= \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \tilde{\mathbf{p}}_{k + 1}\rangle}{\langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k}\rangle},\\
\mathbf{p}_{k + 1} &= \tilde{\mathbf{p}}_{k + 1} + \beta_{k + 1} \mathbf{p}_{k}.
\end{aligned}
$$
Stop as soon as $\tilde{\mathbf{p}}_{j} = 0$ and return $\mathbf{x}_{j}$, since $\mathbf{A} \mathbf{x}_{j} = \mathbf{b}$. Keep subsequent iterates equal to $\mathbf{x}_{j}$.
::: ^conjugate-gradient-method

::: remark
For $i = 0, \ldots, k$,
$$
\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{i}\rangle = 0 \implies \langle \mathbf{b} - \mathbf{A} \mathbf{x}_{k + 1}, \mathbf{p}_{i}\rangle = 0 \implies \langle \mathbf{x}_{k + 1} - \mathbf{x}_{*}, \mathbf{p}_{i}\rangle_{\mathbf{A}} = 0.
$$
Thus
$$
\mathbf{x}_{k} = \underset{\mathbf{x} \in \mathbf{x}_{0} + \operatorname{span}(\{\mathbf{b} - \mathbf{A} \mathbf{x}_{0}, \mathbf{A}(\mathbf{b} - \mathbf{A} \mathbf{x}_{0}), \ldots, \mathbf{A}^{k - 1}(\mathbf{b} - \mathbf{A} \mathbf{x}_{0})\})}{\operatorname{argmin}}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert_{\mathbf{A}}.
$$
::: ^cg-subspace-optimality

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{b}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ and $\mathbf{x}_{0} \neq \mathbf{A}^{-1} \mathbf{b}$. Set $\{\mathbf{x}_{k}\}$ to be the iterates of [[#^conjugate-gradient-method|Conjugate Gradient Method]], $\mathbf{x}_{*} := \mathbf{A}^{-1} \mathbf{b}$, and $\mathcal{P}_{k} := \{q \in \mathbb{R}[t] : \deg q \leq k, q(0) = 1\}$.
$$
\frac{\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{\mathbf{A}}}{\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{\mathbf{A}}} \leq \underset{q \in \mathcal{P}_{k}}{\min}\underset{\lambda \in \sigma(\mathbf{A})}{\max}\lvert q(\lambda)\rvert.
$$
::: ^cg-polynomial-bound

*Proof.*
The candidate errors are $\mathbf{x} - \mathbf{x}_{*} = [\mathbf{I} - \mathbf{A} P(\mathbf{A})](\mathbf{x}_{0} - \mathbf{x}_{*}) = q(\mathbf{A})(\mathbf{x}_{0} - \mathbf{x}_{*})$, where $q(t) := 1 - tP(t)$ ranges over $\mathcal{P}_{k}$. Write $\mathbf{x}_{0} - \mathbf{x}_{*} = \sum_{i} c_{i} \mathbf{v}_{i}$ in an orthonormal eigenbasis of $\mathbf{A}$. Then
$$
\lVert q(\mathbf{A})(\mathbf{x}_{0} - \mathbf{x}_{*})\rVert_{\mathbf{A}}^{2} = \sum_{i}\lambda_{i} c_{i}^{2}q(\lambda_{i})^{2} \leq (\underset{i}{\max}\lvert q(\lambda_{i})\rvert^{2})\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{\mathbf{A}}^{2}.
$$
Apply [[#^cg-subspace-optimality|subspace optimality]] and minimize the bound over $q \in \mathcal{P}_{k}$.

::: proposition
Let $\mathbf{A} \in \mathbb{R}^{n, n}$ and $\mathbf{b}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ has $s$ distinct eigenvalues. [[#^conjugate-gradient-method|Conjugate Gradient Method]] terminates in at most $s \leq n$ steps.
:::

*Proof.*
For the distinct eigenvalues $\mu_{1}, \ldots, \mu_{s}$, choose $q(t) := \prod_{j = 1}^{s}(1 - \frac{t}{\mu_{j}})$. This admissible polynomial vanishes on the spectrum, so the [[#^cg-polynomial-bound|polynomial error bound]] gives termination by step $s$.

::: theorem:Chebyshev Convergence Bound
Let $\mathbf{A} \in \mathbb{R}^{n, n}$, $\mathbf{b}, \mathbf{x}_{0} \in \mathbb{R}^{n}$, and $m, L \in \mathbb{R}$. Assume $\mathbf{A} \succ 0$, $0 < m < L$, and $m \mathbf{I} \preceq \mathbf{A} \preceq L \mathbf{I}$. Set $\{\mathbf{x}_{k}\}$ to be the iterates of [[#^conjugate-gradient-method|Conjugate Gradient Method]], $\mathbf{x}_{*} := \mathbf{A}^{-1} \mathbf{b}$, $\kappa := \frac{L}{m}$, and $\rho := \frac{\kappa^{\frac{1}{2}} - 1}{\kappa^{\frac{1}{2}} + 1}$. The error satisfies $\lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{\mathbf{A}} \leq 2\rho^{k}\lVert \mathbf{x}_{0} - \mathbf{x}_{*}\rVert_{\mathbf{A}}$.
::: ^cg-chebyshev-bound

*Proof.*
Set $z(t) := \frac{L + m - 2t}{L - m}$ and choose $q_{k}(t) := \frac{T_{k}(z(t))}{T_{k}(z(0))}$, so $\deg q_{k} \leq k$ and $q_{k}(0) = 1$. Since $z([m, L]) = [-1, 1]$, $\lvert T_{k}(z(t))\rvert \leq 1$ on $[m, L]$. Using $T_{k}(z(0)) = \frac{\rho^{-k} + \rho^{k}}{2}$ gives $\underset{t \in [m, L]}{\max}\lvert q_{k}(t)\rvert \leq \frac{2\rho^{k}}{1 + \rho^{2k}} \leq 2\rho^{k}$. Apply the [[#^cg-polynomial-bound|polynomial error bound]].

::: definition:Preconditioned Conjugate Gradient Method
Let $\mathbf{A}, \mathbf{M} \in \mathbb{R}^{n, n}$ and $\mathbf{b}, \mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $\mathbf{A} \succ 0$ and $\mathbf{M} \succ 0$. Set $\tilde{\mathbf{p}}_{0} := \mathbf{b} - \mathbf{A} \mathbf{x}_{0}$ and $\mathbf{p}_{0} := \mathbf{M}^{-1} \tilde{\mathbf{p}}_{0}$. The preconditioned conjugate gradient method for $\mathbf{A} \mathbf{x} = \mathbf{b}$ computes
$$
\begin{aligned}
a_{k} &= -\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k}\rangle}{\langle \mathbf{p}_{k}, \mathbf{A} \mathbf{p}_{k}\rangle},\\
\mathbf{x}_{k + 1} &= \mathbf{x}_{k} - a_{k} \mathbf{p}_{k},\\
\tilde{\mathbf{p}}_{k + 1} &= \tilde{\mathbf{p}}_{k} + a_{k} \mathbf{A} \mathbf{p}_{k} = \mathbf{b} - \mathbf{A} \mathbf{x}_{k + 1},\\
\beta_{k + 1} &= \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k + 1}\rangle}{\langle \tilde{\mathbf{p}}_{k}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k}\rangle},\\
\mathbf{p}_{k + 1} &= \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k + 1} + \beta_{k + 1} \mathbf{p}_{k}.
\end{aligned}
$$
Stop whenever $\tilde{\mathbf{p}}_{j} = 0$ and return $\mathbf{x}_{j}$.
:::

::: remark
Choose an invertible $\mathbf{C}$ with $\mathbf{M} = \mathbf{C}^{T} \mathbf{C}$, and set $\hat{\mathbf{A}} := \mathbf{C}^{-T} \mathbf{A} \mathbf{C}^{-1}$, $\hat{\mathbf{b}} := \mathbf{C}^{-T} \mathbf{b}$, and $\hat{\mathbf{x}}_{0} := \mathbf{C} \mathbf{x}_{0}$. [[#^conjugate-gradient-method|Conjugate Gradient Method]] applied to $\hat{\mathbf{A}} \hat{\mathbf{x}} = \hat{\mathbf{b}}$ initializes $\hat{\mathbf{p}}_{0} = \hat{\mathbf{r}}_{0} = \hat{\mathbf{b}} - \hat{\mathbf{A}} \hat{\mathbf{x}}_{0}$. Make the substitutions $\hat{a}_{k} = a_{k}$, $\hat{\mathbf{x}}_{k} = \mathbf{C} \mathbf{x}_{k}$, $\hat{\mathbf{r}}_{k} = \mathbf{C}^{-T} \tilde{\mathbf{p}}_{k}$, $\hat{\beta}_{k} = \beta_{k}$, and $\hat{\mathbf{p}}_{k} = \mathbf{C} \mathbf{p}_{k}$. Thus $\tilde{\mathbf{p}}_{0} = \mathbf{b} - \mathbf{A} \mathbf{x}_{0}$, $\mathbf{p}_{0} = \mathbf{M}^{-1} \tilde{\mathbf{p}}_{0}$, and
$$
\begin{aligned}
\hat{a}_{k}
= -\frac{\langle \hat{\mathbf{r}}_{k}, \hat{\mathbf{r}}_{k}\rangle}
{\langle \hat{\mathbf{p}}_{k}, \hat{\mathbf{A}} \hat{\mathbf{p}}_{k}\rangle}
&\implies
a_{k} = -\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k}\rangle}{\langle \mathbf{p}_{k}, \mathbf{A} \mathbf{p}_{k}\rangle},\\
\hat{\mathbf{x}}_{k + 1}
= \hat{\mathbf{x}}_{k} - \hat{a}_{k} \hat{\mathbf{p}}_{k}
&\implies
\mathbf{x}_{k + 1} = \mathbf{x}_{k} - a_{k} \mathbf{p}_{k},\\
\hat{\mathbf{r}}_{k + 1}
= \hat{\mathbf{r}}_{k} + \hat{a}_{k} \hat{\mathbf{A}} \hat{\mathbf{p}}_{k}
&\implies
\tilde{\mathbf{p}}_{k + 1} = \tilde{\mathbf{p}}_{k} + a_{k} \mathbf{A} \mathbf{p}_{k},\\
\hat{\beta}_{k + 1}
= \frac{\langle \hat{\mathbf{r}}_{k + 1}, \hat{\mathbf{r}}_{k + 1}\rangle}
{\langle \hat{\mathbf{r}}_{k}, \hat{\mathbf{r}}_{k}\rangle}
&\implies
\beta_{k + 1} = \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k + 1}\rangle}{\langle \tilde{\mathbf{p}}_{k}, \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k}\rangle},\\
\hat{\mathbf{p}}_{k + 1}
= \hat{\mathbf{r}}_{k + 1} + \hat{\beta}_{k + 1} \hat{\mathbf{p}}_{k}
&\implies
\mathbf{p}_{k + 1} = \mathbf{M}^{-1} \tilde{\mathbf{p}}_{k + 1} + \beta_{k + 1} \mathbf{p}_{k}.
\end{aligned}
$$
Since $\lVert \hat{\mathbf{x}}_{k} - \hat{\mathbf{x}}_{*}\rVert_{\hat{\mathbf{A}}} = \lVert \mathbf{x}_{k} - \mathbf{x}_{*}\rVert_{\mathbf{A}}$ for $\hat{\mathbf{x}}_{*} := \mathbf{C} \mathbf{x}_{*}$, the [[#^cg-chebyshev-bound|Chebyshev convergence bound]] applies with $\kappa = \frac{\lambda_{\max}(\hat{\mathbf{A}})}{\lambda_{\min}(\hat{\mathbf{A}})}$.
:::

::: definition:Nonlinear Conjugate Gradient Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $\tilde{\mathbf{p}}_{k} := -\nabla f(\mathbf{x}_{k})$ and $\mathbf{p}_{0} := \tilde{\mathbf{p}}_{0}$. The nonlinear conjugate gradient method generates $\mathbf{x}_{k + 1} = \mathbf{x}_{k} + \alpha_{k} \mathbf{p}_{k}$ and $\mathbf{p}_{k + 1} = \tilde{\mathbf{p}}_{k + 1} + \beta_{k + 1} \mathbf{p}_{k}$, where $\alpha_{k} > 0$ is chosen by a line search and $\beta_{k + 1}$ by an update rule, and stops when $\tilde{\mathbf{p}}_{k} = 0$.
::: ^nonlinear-cg

::: definition:Fletcher–Reeves Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The Fletcher–Reeves method is [[#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]] with $\beta_{k + 1} = \frac{\lVert \tilde{\mathbf{p}}_{k + 1}\rVert_{2}^{2}}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$.
::: ^nonlinear-fr

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $0 < c_{1} < c_{2} < \frac{1}{2}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. Set $\{\mathbf{x}_{k}\}$ and $\{\mathbf{p}_{k}\}$ as the iterates of [[#^nonlinear-fr|Definition 13 (Fletcher–Reeves Method)]] with steps satisfying [[Sufficient Descent#^strong-wolfe-conditions|Definition 16 (Strong Wolfe Conditions)]]. For any $k$ before termination, $\frac{1 - 2c_{2}}{1 - c_{2}} \leq \frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}} \leq \frac{1}{1 - c_{2}}$.
::: ^fr-sufficient-descent

*Proof.*
Set $s_{k} := \frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$, so $s_{0} = 1$. The update gives $s_{k + 1} = 1 + \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \mathbf{p}_{k}\rangle}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$, and strong Wolfe gives $\lvert s_{k + 1} - 1\rvert \leq c_{2}s_{k}$. Induct on $k$.

::: definition:Polak–Ribière Method
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{0} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The Polak–Ribière method is [[#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]] with $\beta_{k + 1} = \frac{\langle \tilde{\mathbf{p}}_{k + 1}, \tilde{\mathbf{p}}_{k + 1} - \tilde{\mathbf{p}}_{k}\rangle}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$, and the PR+ method uses $\max\{\beta_{k + 1}, 0\}$ instead.
::: ^nonlinear-pr

::: remark
For $f(\mathbf{x}) = \frac{1}{2} \mathbf{x}^{T} \mathbf{A} \mathbf{x} - \mathbf{b}^{T} \mathbf{x}$ with $\mathbf{A} \succ 0$ and exact line searches, Fletcher–Reeves, Polak–Ribière, and PR+ coincide with [[#^conjugate-gradient-method|Definition 7 (Conjugate Gradient Method)]]. For general $f$, if $\tilde{\mathbf{p}}_{k + 1} \approx \tilde{\mathbf{p}}_{k}$, then Fletcher–Reeves gives $\beta_{k + 1} \approx 1$ and keeps a poor direction, while Polak–Ribière gives $\beta_{k + 1} \approx 0$ and restarts automatically.
:::

::: definition:Restart and Descent Safeguard
Let $(\mathbf{x}_{k}, \mathbf{p}_{k})$ be iterates of [[#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]], $\eta > 0$, and $\delta \in (0, 1)$. A restart sets $\mathbf{p}_{k} = \tilde{\mathbf{p}}_{k}$, i.e., $\beta_{k} = 0$. It is triggered after a fixed number of iterations, by the gradient test $\lvert \langle \tilde{\mathbf{p}}_{k}, \tilde{\mathbf{p}}_{k - 1}\rangle\rvert \geq \eta\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}$, or by the descent safeguard $\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle < \delta\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}$.
:::

::: lemma:Zoutendijk Condition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $S := \{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$ is bounded, $\nabla f$ is $L$-Lipschitz on a neighborhood of $S$, every $\mathbf{p}_{k}$ satisfies $\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle > 0$, and every $\alpha_{k}$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_{1}, c_{2}$. Set $\mathbf{x}_{k + 1} := \mathbf{x}_{k} + \alpha_{k} \mathbf{p}_{k}$. $\sum_{k = 0}^{\infty}\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle^{2}}{\lVert \mathbf{p}_{k}\rVert_{2}^{2}} < \infty$.
::: ^nonlinear-zoutendijk

*Proof.*
Curvature and Lipschitz continuity give $(1 - c_{2})\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle \leq L\alpha_{k}\lVert \mathbf{p}_{k}\rVert_{2}^{2}$, so sufficient decrease gives $f(\mathbf{x}_{k}) - f(\mathbf{x}_{k + 1}) \geq \frac{c_{1}(1 - c_{2})}{L}\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle^{2}}{\lVert \mathbf{p}_{k}\rVert_{2}^{2}}$. Sum over $k$ and use that $f$ is bounded below on the compact set $S$.

::: theorem:Global Convergence of Fletcher–Reeves
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $0 < c_{1} < c_{2} < \frac{1}{2}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $S := \{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$ is bounded, and $\nabla f$ is Lipschitz continuous on a neighborhood of $S$. Set $\{\mathbf{x}_{k}\}$ as the iterates of [[#^nonlinear-fr|Definition 13 (Fletcher–Reeves Method)]] with steps satisfying [[Sufficient Descent#^strong-wolfe-conditions|Definition 16 (Strong Wolfe Conditions)]]. If the method does not terminate, then $\underset{k \to \infty}{\liminf}\lVert \nabla f(\mathbf{x}_{k})\rVert_{2} = 0$.
::: ^nonlinear-fr-convergence

*Proof.*
Suppose $\lVert \tilde{\mathbf{p}}_{k}\rVert_{2} \geq \varepsilon > 0$ for any $k$. Set $s_{k} := \frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$ and $u_{k} := \frac{\lVert \mathbf{p}_{k}\rVert_{2}^{2}}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{4}}$. Expanding the update gives $u_{k} = u_{k - 1} + \frac{2s_{k} - 1}{\lVert \tilde{\mathbf{p}}_{k}\rVert_{2}^{2}}$, so [[#^fr-sufficient-descent|Proposition 14]] gives $u_{k} \leq u_{k - 1} + \frac{1 + c_{2}}{(1 - c_{2})\varepsilon^{2}}$, hence $u_{k} \leq C(k + 1)$. Then $\frac{\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle^{2}}{\lVert \mathbf{p}_{k}\rVert_{2}^{2}} = \frac{s_{k}^{2}}{u_{k}} \geq (\frac{1 - 2c_{2}}{1 - c_{2}})^{2}\frac{1}{C(k + 1)}$, whose sum diverges, contradicting [[#^nonlinear-zoutendijk|Lemma 17 (Zoutendijk Condition)]].

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathbb{R}^{n}$, and $0 < c_{1} < c_{2} < 1$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$, $S := \{\mathbf{x} : f(\mathbf{x}) \leq f(\mathbf{x}_{0})\}$ is bounded, and $\nabla f$ is Lipschitz continuous on a neighborhood of $S$. Set $\{\mathbf{x}_{k}\}$ and $\{\mathbf{p}_{k}\}$ as the iterates of [[#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]] s.t. every $\mathbf{p}_{k}$ satisfies $\langle \tilde{\mathbf{p}}_{k}, \mathbf{p}_{k}\rangle > 0$, every $\alpha_{k}$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_{1}, c_{2}$, and restarts occur at infinitely many indices $k_{j}$. $\underset{j \to \infty}{\lim}\lVert \nabla f(\mathbf{x}_{k_{j}})\rVert_{2} = 0$.
:::

*Proof.*
At a restart, $\mathbf{p}_{k_{j}} = \tilde{\mathbf{p}}_{k_{j}}$, so [[#^nonlinear-zoutendijk|Lemma 17 (Zoutendijk Condition)]] gives $\sum_{j}\lVert \tilde{\mathbf{p}}_{k_{j}}\rVert_{2}^{2} < \infty$.
