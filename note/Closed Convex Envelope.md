::: definition:Closed Convex Envelope
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. The closed convex envelope $\overline{\operatorname{co}}f$ is defined by $\operatorname{epi}(\overline{\operatorname{co}}f) := \operatorname{cl}(\operatorname{conv}(\operatorname{epi} f))$.
:::

::: definition:Minorant
Let $f, g : \mathcal{E} \to \bar{\mathbb{R}}$. $g$ is a minorant of $f$ if $g \leq f$. An affine minorant is of the form $g(\mathbf{x}) = \langle \mathbf{a}, \mathbf{x}\rangle + b$, with $\mathbf{a} \in \mathcal{E}$ and $b \in \mathbb{R}$.
:::

::: theorem:Existence of Affine Minorants
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is proper. $f$ admits an affine minorant iff $\overline{\operatorname{co}}f$ is proper.
::: ^affine-minorant-existence

*Proof.*
Set $F := \overline{\operatorname{co}}f$ and $Q := \operatorname{epi} F$. If $g$ is an affine minorant, then $g \leq F \leq f$, implying $F$ is proper.
Conversely, assume $F$ is proper. Choose $\mathbf{x}_{0}$ with $F(\mathbf{x}_{0}) \in \mathbb{R}$ and $r_{0} < F(\mathbf{x}_{0})$. By [[Projection and Separation#^strict-separation|Strict Separation]], there exist $\mathbf{a} \in \mathcal{E}$ and $\mu, \beta \in \mathbb{R}$ s.t.
$$
\langle \mathbf{a}, \mathbf{x}\rangle + \mu r \leq \beta < \langle \mathbf{a}, \mathbf{x}_{0}\rangle + \mu r_{0}
\quad\text{for any }(\mathbf{x}, r) \in Q.
$$
If $\mu > 0$, upward unboundedness of $Q$ contradicts the first inequality. If $\mu = 0$, the point $(\mathbf{x}_{0}, F(\mathbf{x}_{0})) \in Q$ gives $\langle \mathbf{a}, \mathbf{x}_{0}\rangle \leq \beta < \langle \mathbf{a}, \mathbf{x}_{0}\rangle$. Hence $\mu < 0$, and
$$
g(\mathbf{x}) := \langle \frac{\mathbf{a}}{-\mu}, \mathbf{x}\rangle - \frac{\beta}{-\mu}
\leq F(\mathbf{x}) \leq f(\mathbf{x}).
$$

::: theorem:Affine Representation of the Closed Convex Envelope
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ and $\overline{\operatorname{co}}f$ are proper. Set $F := \overline{\operatorname{co}}f$. For any $\mathbf{x} \in \mathcal{E}$,
$$
F(\mathbf{x}) = \underset{g \leq f, g\ \text{affine}}{\sup} g(\mathbf{x}).
$$
::: ^affine-representation-of-the-closed-convex-envelope

*Proof.*
Every affine minorant $g \leq f$ satisfies $g \leq F$, so $F(\mathbf{x}) \geq \underset{g \leq f, g\ \text{affine}}{\sup} g(\mathbf{x})$.
Set $h(\mathbf{x}) := \underset{g \leq f, g\ \text{affine}}{\sup} g(\mathbf{x})$ and $Q := \operatorname{epi} F$.
By [[#^affine-minorant-existence|Existence of Affine Minorants]], choose $g_{1}(\mathbf{x}) = \langle \mathbf{a}_{1}, \mathbf{x}\rangle + b_{1} \leq F(\mathbf{x})$. For any $(\mathbf{x}_{0}, r_{0}) \notin Q$, [[Projection and Separation#^strict-separation|Strict Separation]] gives
$$
\langle \mathbf{a}, \mathbf{x}\rangle + \mu r \leq \beta < \langle \mathbf{a}, \mathbf{x}_{0}\rangle + \mu r_{0}
\quad\text{for any }(\mathbf{x}, r) \in Q.
$$
Upward unboundedness of $Q$ rules out $\mu > 0$. If $\mu < 0$, the affine minorant
$$
g(\mathbf{x}) := \langle \frac{\mathbf{a}}{-\mu}, \mathbf{x}\rangle - \frac{\beta}{-\mu}
\leq F(\mathbf{x}) \leq f(\mathbf{x})
$$
satisfies $g(\mathbf{x}_{0}) > r_{0}$, hence $h(\mathbf{x}_{0}) > r_{0}$.
If $\mu = 0$, set $\ell(\mathbf{x}) := \langle \mathbf{a}, \mathbf{x}\rangle - \beta$. Here $\ell(\mathbf{x}) \leq 0$ for any $(\mathbf{x}, r) \in Q$, while $\ell(\mathbf{x}_{0}) > 0$. Choose
$$
\begin{aligned}
\lambda &> \max\{0, \frac{r_{0} - g_{1}(\mathbf{x}_{0})}{\ell(\mathbf{x}_{0})}\},\\
g_{\lambda}(\mathbf{x}) &:= g_{1}(\mathbf{x}) + \lambda\ell(\mathbf{x})
= \langle \mathbf{a}_{1} + \lambda \mathbf{a}, \mathbf{x}\rangle + b_{1} - \lambda\beta.
\end{aligned}
$$
For any $(\mathbf{x}, r) \in Q$, $g_{\lambda}(\mathbf{x}) \leq g_{1}(\mathbf{x}) \leq F(\mathbf{x}) \leq r$, so $g_{\lambda} \leq F \leq f$, whereas $g_{\lambda}(\mathbf{x}_{0}) > r_{0}$. Thus $h(\mathbf{x}_{0}) > r_{0}$ in both cases, giving $\operatorname{epi} h \subseteq Q$.
