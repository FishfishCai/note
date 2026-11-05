::: definition:Linear Program
Let $c \in \mathbb{R}^n$, $d \in \mathbb{R}$, $G \in \mathbb{R}^{m, n}$, $h \in \mathbb{R}^m$, $A \in \mathbb{R}^{p, n}$, and $b \in \mathbb{R}^p$. A linear program is a problem of the form
$$
\begin{aligned}
\underset{x \in \mathbb{R}^n}{\min}\quad & c^Tx + d\\
\text{s.t.}\quad & Gx \leq h,\\
& Ax = b,
\end{aligned}
$$
where the vector inequality is componentwise.
:::

::: theorem:Convex Piecewise-Linear Functions are LP Representable
Let $a_1, \ldots, a_m \in \mathbb{R}^n$, $b_1, \ldots, b_m \in \mathbb{R}$, and $P \subseteq \mathbb{R}^n$. Assume $P$ is a polyhedron. Set $f(x) := \underset{1 \leq i \leq m}{\max}(a_i^Tx + b_i)$. Minimizing $f$ over $P$ is equivalent to the linear program
$$
\begin{aligned}
\underset{x \in \mathbb{R}^n,\ t \in \mathbb{R}}{\min}\quad & t\\
\text{s.t.}\quad & a_i^Tx + b_i \leq t, \quad i = 1, \ldots, m,\\
& x \in P.
\end{aligned}
$$
:::

::: definition:Convex Quadratic Program
Let $P \in \mathbb{R}^{n, n}$, $q \in \mathbb{R}^n$, $r \in \mathbb{R}$, $G \in \mathbb{R}^{m, n}$, $h \in \mathbb{R}^m$, $A \in \mathbb{R}^{p, n}$, and $b \in \mathbb{R}^p$. Assume $P \succeq 0$. A convex quadratic program is a problem of the form
$$
\begin{aligned}
\underset{x \in \mathbb{R}^n}{\min}\quad & \frac{1}{2}x^TPx + q^Tx + r\\
\text{s.t.}\quad & Gx \leq h,\\
& Ax = b.
\end{aligned}
$$
:::

::: definition:Convex Quadratically Constrained Quadratic Program
Let $P_0, \ldots, P_m \in \mathbb{R}^{n, n}$, $q_0, \ldots, q_m \in \mathbb{R}^n$, $r_0, \ldots, r_m \in \mathbb{R}$, $A \in \mathbb{R}^{p, n}$, and $b \in \mathbb{R}^p$. Assume $P_i \succeq 0$ for any $i \in \{0, \ldots, m\}$. A convex quadratically constrained quadratic program is a problem of the form
$$
\begin{aligned}
\underset{x \in \mathbb{R}^n}{\min}\quad & \frac{1}{2}x^TP_0x + q_0^Tx + r_0\\
\text{s.t.}\quad & \frac{1}{2}x^TP_ix + q_i^Tx + r_i \leq 0, \quad i = 1, \ldots, m,\\
& Ax = b.
\end{aligned}
$$
:::

::: definition:Second-Order Cone Program
Let $f \in \mathbb{R}^n$, $A_i \in \mathbb{R}^{n_i, n}$, $b_i \in \mathbb{R}^{n_i}$, $c_i \in \mathbb{R}^n$, and $d_i \in \mathbb{R}$ for $i \in \{1, \ldots, m\}$, $F \in \mathbb{R}^{p, n}$, and $g \in \mathbb{R}^p$. A second-order cone program is a problem of the form
$$
\begin{aligned}
\underset{x \in \mathbb{R}^n}{\min}\quad & f^Tx\\
\text{s.t.}\quad & \|A_ix + b_i\|_2 \leq c_i^Tx + d_i, \quad i = 1, \ldots, m,\\
& Fx = g.
\end{aligned}
$$
:::

::: proposition
Set $\mathrm{LP}$, $\mathrm{QP}$, $\mathrm{QCQP}$, and $\mathrm{SOCP}$ to be the classes of linear programs, convex quadratic programs, convex quadratically constrained quadratic programs, and second-order cone programs. $\mathrm{LP} \subseteq \mathrm{QP} \subseteq \mathrm{QCQP} \subseteq \mathrm{SOCP}$.
:::

*Proof.*
The first two inclusions are trivial. The last inclusion follows from
$$
\|u\|_2^2 \leq yz,\ y, z \geq 0
\iff
\|(2u, y - z)\|_2 \leq y + z,\ y, z \geq 0
\quad\text{for any } u \in \mathbb{R}^k \text{ and } y, z \in \mathbb{R}.
$$
