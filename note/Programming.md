::: definition:Linear Program
Let $\mathbf{c} \in \mathbb{R}^{n}$, $d \in \mathbb{R}$, $\mathbf{G} \in \mathbb{R}^{m, n}$, $\mathbf{h} \in \mathbb{R}^{m}$, $\mathbf{A} \in \mathbb{R}^{p, n}$, and $\mathbf{b} \in \mathbb{R}^{p}$. A linear program is a problem of the form
$$
\begin{aligned}
\underset{\mathbf{x} \in \mathbb{R}^{n}}{\min}\quad & \mathbf{c}^{T} \mathbf{x} + d\\
\text{s.t.}\quad & \mathbf{G} \mathbf{x} \leq \mathbf{h},\\
& \mathbf{A} \mathbf{x} = \mathbf{b},
\end{aligned}
$$
where the vector inequality is componentwise.
:::

::: theorem:Convex Piecewise-Linear Functions are LP Representable
Let $\mathbf{a}_{1}, \ldots, \mathbf{a}_{m} \in \mathbb{R}^{n}$, $b_{1}, \ldots, b_{m} \in \mathbb{R}$, and $P \subseteq \mathbb{R}^{n}$. Assume $P$ is a polyhedron. Set $f(\mathbf{x}) := \underset{1 \leq i \leq m}{\max}(\mathbf{a}_{i}^{T} \mathbf{x} + b_{i})$. Minimizing $f$ over $P$ is equivalent to the linear program
$$
\begin{aligned}
\underset{\mathbf{x} \in \mathbb{R}^{n}, t \in \mathbb{R}}{\min}\quad & t\\
\text{s.t.}\quad & \mathbf{a}_{i}^{T} \mathbf{x} + b_{i} \leq t, \quad i = 1, \ldots, m,\\
& \mathbf{x} \in P.
\end{aligned}
$$
:::

::: definition:Convex Quadratic Program
Let $\mathbf{P} \in \mathbb{R}^{n, n}$, $\mathbf{q} \in \mathbb{R}^{n}$, $r \in \mathbb{R}$, $\mathbf{G} \in \mathbb{R}^{m, n}$, $\mathbf{h} \in \mathbb{R}^{m}$, $\mathbf{A} \in \mathbb{R}^{p, n}$, and $\mathbf{b} \in \mathbb{R}^{p}$. Assume $\mathbf{P} \succeq 0$. A convex quadratic program is a problem of the form
$$
\begin{aligned}
\underset{\mathbf{x} \in \mathbb{R}^{n}}{\min}\quad & \frac{1}{2} \mathbf{x}^{T} \mathbf{P} \mathbf{x} + \mathbf{q}^{T} \mathbf{x} + r\\
\text{s.t.}\quad & \mathbf{G} \mathbf{x} \leq \mathbf{h},\\
& \mathbf{A} \mathbf{x} = \mathbf{b}.
\end{aligned}
$$
:::

::: definition:Convex Quadratically Constrained Quadratic Program
Let $\mathbf{P}_{0}, \ldots, \mathbf{P}_{m} \in \mathbb{R}^{n, n}$, $\mathbf{q}_{0}, \ldots, \mathbf{q}_{m} \in \mathbb{R}^{n}$, $r_{0}, \ldots, r_{m} \in \mathbb{R}$, $\mathbf{A} \in \mathbb{R}^{p, n}$, and $\mathbf{b} \in \mathbb{R}^{p}$. Assume $\mathbf{P}_{i} \succeq 0$ for any $i \in \{0, \ldots, m\}$. A convex quadratically constrained quadratic program is a problem of the form
$$
\begin{aligned}
\underset{\mathbf{x} \in \mathbb{R}^{n}}{\min}\quad & \frac{1}{2} \mathbf{x}^{T} \mathbf{P}_{0} \mathbf{x} + \mathbf{q}_{0}^{T} \mathbf{x} + r_{0}\\
\text{s.t.}\quad & \frac{1}{2} \mathbf{x}^{T} \mathbf{P}_{i} \mathbf{x} + \mathbf{q}_{i}^{T} \mathbf{x} + r_{i} \leq 0, \quad i = 1, \ldots, m,\\
& \mathbf{A} \mathbf{x} = \mathbf{b}.
\end{aligned}
$$
:::

::: definition:Second-Order Cone Program
Let $\mathbf{f} \in \mathbb{R}^{n}$, $\mathbf{A}_{i} \in \mathbb{R}^{n_{i}, n}$, $\mathbf{b}_{i} \in \mathbb{R}^{n_{i}}$, $\mathbf{c}_{i} \in \mathbb{R}^{n}$, and $d_{i} \in \mathbb{R}$ for $i \in \{1, \ldots, m\}$, $\mathbf{F} \in \mathbb{R}^{p, n}$, and $\mathbf{g} \in \mathbb{R}^{p}$. A second-order cone program is a problem of the form
$$
\begin{aligned}
\underset{\mathbf{x} \in \mathbb{R}^{n}}{\min}\quad & \mathbf{f}^{T} \mathbf{x}\\
\text{s.t.}\quad & \lVert \mathbf{A}_{i} \mathbf{x} + \mathbf{b}_{i}\rVert_{2} \leq \mathbf{c}_{i}^{T} \mathbf{x} + d_{i}, \quad i = 1, \ldots, m,\\
& \mathbf{F} \mathbf{x} = \mathbf{g}.
\end{aligned}
$$
:::

::: proposition
Set $\text{LP}$, $\text{QP}$, $\text{QCQP}$, and $\text{SOCP}$ to be the classes of linear programs, convex quadratic programs, convex quadratically constrained quadratic programs, and second-order cone programs. $\text{LP} \subseteq \text{QP} \subseteq \text{QCQP} \subseteq \text{SOCP}$.
:::

*Proof.*
The first two inclusions are trivial. The last inclusion follows from
$$
\lVert \mathbf{u}\rVert_{2}^{2} \leq yz, y, z \geq 0
\iff
\lVert (2 \mathbf{u}, y - z)\rVert_{2} \leq y + z, y, z \geq 0
\quad\text{for any } \mathbf{u} \in \mathbb{R}^{k} \text{ and } y, z \in \mathbb{R}.
$$
