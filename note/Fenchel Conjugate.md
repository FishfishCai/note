::: definition:Fenchel Conjugate
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The Fenchel conjugate of $f$ is $f^{*}(\mathbf{y}) := \underset{\mathbf{x} \in \mathcal{E}}{\sup}\{\langle \mathbf{y}, \mathbf{x}\rangle - f(\mathbf{x})\}$.
:::

::: remark
For a fixed slope $\mathbf{y}$ with $f^{*}(\mathbf{y}) \in \mathbb{R}$, $f^{*}(\mathbf{y})$ is the smallest signed shift $c$ s.t. $\langle \mathbf{y}, \mathbf{x}\rangle - c \leq f(\mathbf{x})$ for any $\mathbf{x}$.
:::

::: lemma
Let $f, g : \mathcal{E} \to \bar{\mathbb{R}}$. If $g \leq f$, then $g^{*} \geq f^{*}$.
::: ^conjugacy-order-reversal

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. $(\mathbf{y}, r) \in \operatorname{epi} f^{*}$ iff for any $\mathbf{x} \in \mathcal{E}$, $\langle \mathbf{y}, \mathbf{x}\rangle - r \leq f(\mathbf{x})$.
:::

::: proposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. For any $\mathbf{y} \in \mathcal{E}$, $f^{*}(\mathbf{y}) = \sigma_{\operatorname{epi} f}(\mathbf{y}, -1)$.
:::

::: lemma
Let $\mathbf{a} \in \mathcal{E}$ and $b \in \mathbb{R}$. Set $g(\mathbf{x}) := \langle \mathbf{a}, \mathbf{x}\rangle + b$. $g^{**} = g$.
::: ^affine-biconjugacy

::: theorem:Biconjugacy
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ and $\overline{\operatorname{co}}f$ are proper. $f^{**} = \overline{\operatorname{co}}f$. If $f$ is closed and convex, then $f^{**} = f$.
:::

*Proof.*
Set $F := \overline{\operatorname{co}}f$. For any $\mathbf{x} \in \mathcal{E}$,
$$
\begin{aligned}
f^{**}(\mathbf{x})
&= \underset{\mathbf{y} \in \mathcal{E}}{\sup}
\{\langle \mathbf{x}, \mathbf{y}\rangle -
\underset{\mathbf{z} \in \mathcal{E}}{\sup}\{\langle \mathbf{y}, \mathbf{z}\rangle - f(\mathbf{z})\}\}\\
&\leq \underset{\mathbf{y} \in \mathcal{E}}{\sup}
\{\langle \mathbf{x}, \mathbf{y}\rangle - (\langle \mathbf{y}, \mathbf{x}\rangle - f(\mathbf{x}))\}
= f(\mathbf{x}).
\end{aligned}
$$
Since $f^{**}$ is closed and convex, $f^{**} \leq F$.
Reversely, for any affine minorant $g \leq f$, [[#^conjugacy-order-reversal|order reversal]] applied twice and [[#^affine-biconjugacy|affine biconjugacy]] give $g = g^{**} \leq f^{**}$. By [[Closed Convex Envelope#^affine-representation-of-the-closed-convex-envelope|Theorem 4 (Affine Representation of the Closed Convex Envelope)]], taking the supremum over all such $g$ gives $F \leq f^{**}$.

::: example
Let $Q \subseteq \mathcal{E}$, $\mathbf{a} \in \mathcal{E}$, $b \in \mathbb{R}$, and $p, q \in \mathbb{R}$. Assume $Q$ is nonempty, $p, q > 1$, and $\frac{1}{p} + \frac{1}{q} = 1$.
$$
\begin{array}{c|c|c|c}
f(\mathbf{x}) & \operatorname{dom} f & f^{*}(\mathbf{y}) & \operatorname{dom} f^{*} \\
\hline
\delta_{Q}(\mathbf{x}) & Q & \sigma_{Q}(\mathbf{y}) & \operatorname{dom}\sigma_{Q} \\
\langle \mathbf{a}, \mathbf{x}\rangle + b & \mathcal{E} & -b + \delta_{\{\mathbf{a}\}}(\mathbf{y}) & \{\mathbf{a}\} \\
\lvert x\rvert & \mathbb{R} & 0 & [-1, 1] \\
\frac{1}{p}\lvert x\rvert^{p} & \mathbb{R} & \frac{1}{q}\lvert y\rvert^{q} & \mathbb{R} \\
(1 + x^{2})^{\frac{1}{2}} & \mathbb{R} & -(1 - y^{2})^{\frac{1}{2}} & [-1, 1] \\
-\log x & (0, \infty) & -1 - \log(-y) & (-\infty, 0) \\
\exp(x) & \mathbb{R} & y\log y - y & [0, \infty) \\
x\log x & (0, \infty) & \exp(y - 1) & \mathbb{R} \\
\log(1 + \exp(x)) & \mathbb{R} & y\log y + (1 - y)\log(1 - y) & [0, 1]
\end{array}
$$
:::

::: example
Let $f, g : \mathcal{E} \to \bar{\mathbb{R}}$, $\varphi : \mathcal{E} \times \mathcal{Y} \to \bar{\mathbb{R}}$, $A : \mathcal{E} \to \mathcal{Y}$, $\mathbf{b} \in \mathcal{E}$, and $\lambda \in \mathbb{R}$. Assume $f$, $g$, and $\varphi$ are proper and convex, $A$ is linear, and $\lambda > 0$.
$$
\begin{array}{c|c}
h(\mathbf{x}) & h^{*}(\mathbf{y}) \\
\hline
\lambda f(\mathbf{x}) & \lambda f^{*}(\frac{\mathbf{y}}{\lambda}) \\
f(\mathbf{x} + \mathbf{b}) & f^{*}(\mathbf{y}) - \langle \mathbf{b}, \mathbf{y}\rangle \\
\underset{\mathbf{z} \in \mathcal{Y}}{\inf}\varphi(\mathbf{x}, \mathbf{z}) & \varphi^{*}(\mathbf{y}, 0) \\
(f \square g)(\mathbf{x}) & f^{*}(\mathbf{y}) + g^{*}(\mathbf{y}) \\
\underset{\mathbf{u} : A \mathbf{u} = \mathbf{x}}{\inf} f(\mathbf{u}) & f^{*}(A^{*} \mathbf{y})
\end{array}
$$
:::
