::: definition:Moreau Envelope
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\alpha > 0$. The Moreau envelope of $f$ is $f_{\alpha}(\mathbf{x}) := \underset{\mathbf{z} \in \mathcal{E}}{\inf}\{f(\mathbf{z}) + \frac{1}{2\alpha}\lVert \mathbf{z} - \mathbf{x}\rVert^{2}\}$.
:::

::: definition:Proximal Map
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\alpha > 0$. The proximal map of $f$ is $\operatorname{prox}_{\alpha f}(\mathbf{x}) := \underset{\mathbf{z} \in \mathcal{E}}{\operatorname{argmin}}\{f(\mathbf{z}) + \frac{1}{2\alpha}\lVert \mathbf{z} - \mathbf{x}\rVert^{2}\}$.
:::

::: theorem:Nonexpansiveness of the Proximal Map
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\alpha > 0$. Assume $f$ is proper, closed, and convex. For any $\mathbf{x}, \mathbf{y} \in \mathcal{E}$, $\lVert \operatorname{prox}_{\alpha f}(\mathbf{x}) - \operatorname{prox}_{\alpha f}(\mathbf{y})\rVert \leq \lVert \mathbf{x} - \mathbf{y}\rVert$.
::: ^nonexpansiveness-of-the-proximal-map

*Proof.*
Set $\mathbf{p} := \operatorname{prox}_{\alpha f}(\mathbf{x})$ and $\mathbf{q} := \operatorname{prox}_{\alpha f}(\mathbf{y})$. Since $\frac{\mathbf{x} - \mathbf{p}}{\alpha} \in \partial f(\mathbf{p})$ and $\frac{\mathbf{y} - \mathbf{q}}{\alpha} \in \partial f(\mathbf{q})$,
$$
\begin{aligned}
f(\mathbf{q}) &\geq f(\mathbf{p}) + \langle \frac{\mathbf{x} - \mathbf{p}}{\alpha}, \mathbf{q} - \mathbf{p}\rangle,\\
f(\mathbf{p}) &\geq f(\mathbf{q}) + \langle \frac{\mathbf{y} - \mathbf{q}}{\alpha}, \mathbf{p} - \mathbf{q}\rangle.
\end{aligned}
$$
Adding the two inequalities gives
$$
\lVert \mathbf{p} - \mathbf{q}\rVert^{2} \leq \langle \mathbf{p} - \mathbf{q}, \mathbf{x} - \mathbf{y}\rangle \leq \lVert \mathbf{p} - \mathbf{q}\rVert\lVert \mathbf{x} - \mathbf{y}\rVert.
$$

::: theorem:Moreau Decomposition
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\alpha > 0$. Assume $f$ is proper, closed, and convex. For any $\mathbf{x} \in \mathcal{E}$, $\operatorname{prox}_{f}(\mathbf{x}) + \operatorname{prox}_{f^{*}}(\mathbf{x}) = \mathbf{x}$. More generally, for any $\mathbf{x} \in \mathcal{E}$, $\operatorname{prox}_{\alpha f}(\mathbf{x}) + \alpha\operatorname{prox}_{\alpha^{-1}f^{*}}(\alpha^{-1} \mathbf{x}) = \mathbf{x}$.
::: ^moreau-decomposition

*Proof.*
Set $\mathbf{p} := \operatorname{prox}_{\alpha f}(\mathbf{x})$ and $\mathbf{q} := \frac{\mathbf{x} - \mathbf{p}}{\alpha} \in \partial f(\mathbf{p})$, so $\mathbf{p} \in \partial f^{*}(\mathbf{q})$, i.e.,
$$
0 \in \alpha^{-1}\partial f^{*}(\mathbf{q}) + \mathbf{q} - \alpha^{-1} \mathbf{x},
$$
which is exactly the optimality condition of $\mathbf{q} = \operatorname{prox}_{\alpha^{-1}f^{*}}(\alpha^{-1} \mathbf{x})$.

::: theorem:Smoothness of the Moreau Envelope
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$, and $\alpha > 0$. Assume $f$ is proper, closed, and convex. $f_{\alpha} \in \mathcal{C}^{1}(\mathcal{E}, \mathbb{R})$, $\nabla f_{\alpha}$ is $\alpha^{-1}$-Lipschitz continuous on $\mathcal{E}$, and for any $\mathbf{x} \in \mathcal{E}$,
$$
\nabla f_{\alpha}(\mathbf{x}) = \alpha^{-1}(\mathbf{x} - \operatorname{prox}_{\alpha f}(\mathbf{x})) = \operatorname{prox}_{\alpha^{-1}f^{*}}(\alpha^{-1} \mathbf{x}).
$$
::: ^smoothness-of-the-moreau-envelope

*Proof.*
Fix $\mathbf{x} \in \mathcal{E}$. Since $f_{\alpha} = f \square \frac{1}{2\alpha}\lVert \cdot\rVert^{2}$, $(f_{\alpha})^{*} = f^{*} + \frac{\alpha}{2}\lVert \cdot\rVert^{2}$, and [[#^moreau-decomposition|Theorem 4 (Moreau Decomposition)]] gives
$$
\begin{aligned}
\mathbf{z} \in \partial f_{\alpha}(\mathbf{x})
&\iff \mathbf{x} \in \partial f^{*}(\mathbf{z}) + \alpha \mathbf{z}\\
&\iff 0 \in \partial(f^{*} + \frac{\alpha}{2}\lVert \cdot - \alpha^{-1} \mathbf{x}\rVert^{2})(\mathbf{z})\\
&\iff \mathbf{z} = \operatorname{prox}_{\alpha^{-1}f^{*}}(\alpha^{-1} \mathbf{x}) = \alpha^{-1}(\mathbf{x} - \operatorname{prox}_{\alpha f}(\mathbf{x})).
\end{aligned}
$$
Thus $\partial f_{\alpha}(\mathbf{x})$ is a singleton, so $f_{\alpha}$ is differentiable with the stated gradient. Expanding $\lVert \nabla f_{\alpha}(\mathbf{x}) - \nabla f_{\alpha}(\mathbf{y})\rVert^{2}$ gives the $\alpha^{-1}$-Lipschitz continuity.

::: theorem:Baillon-Haddad Duality
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is proper, closed, and convex. $f$ is strongly convex with modulus $m$ iff $f^{*}$ is $m^{-1}$-smooth.
:::

*Proof.*
If $f$ is strongly convex with modulus $m$, set $g := f - \frac{m}{2}\lVert \cdot\rVert^{2}$, which is proper, closed, and convex, so
$$
f^{*} = (g + \frac{m}{2}\lVert \cdot\rVert^{2})^{*} = g^{*} \square \frac{1}{2m}\lVert \cdot\rVert^{2} = (g^{*})_{m},
$$
which is $m^{-1}$-smooth by [[#^smoothness-of-the-moreau-envelope|Theorem 5 (Smoothness of the Moreau Envelope)]].
Conversely, assume $h := f^{*}$ is $L$-smooth with $L := m^{-1}$. Since $f = f^{**} = h^{*}$, it suffices to show that $h^{*} - \frac{1}{2L}\lVert \cdot\rVert^{2}$ is convex. Set $g := \frac{L}{2}\lVert \cdot\rVert^{2} - h$, which is finite and convex since
$$
\langle \nabla g(\mathbf{y}) - \nabla g(\mathbf{x}), \mathbf{y} - \mathbf{x}\rangle \geq L\lVert \mathbf{y} - \mathbf{x}\rVert^{2} - \lVert \nabla h(\mathbf{y}) - \nabla h(\mathbf{x})\rVert\lVert \mathbf{y} - \mathbf{x}\rVert \geq 0.
$$
With $g = g^{**}$,
$$
h(\mathbf{y}) = \frac{L}{2}\lVert \mathbf{y}\rVert^{2} - g^{**}(\mathbf{y}) = \underset{\mathbf{u} \in \mathcal{E}}{\inf}\{\frac{L}{2}\lVert \mathbf{y}\rVert^{2} - \langle \mathbf{y}, \mathbf{u}\rangle + g^{*}(\mathbf{u})\}.
$$
Hence
$$
h^{*}(\mathbf{z}) = \underset{\mathbf{u} \in \mathcal{E}}{\sup}\ \underset{\mathbf{y} \in \mathcal{E}}{\sup}\{\langle \mathbf{z} + \mathbf{u}, \mathbf{y}\rangle - \frac{L}{2}\lVert \mathbf{y}\rVert^{2} - g^{*}(\mathbf{u})\} = \underset{\mathbf{u} \in \mathcal{E}}{\sup}\{\frac{1}{2L}\lVert \mathbf{z} + \mathbf{u}\rVert^{2} - g^{*}(\mathbf{u})\},
$$
so
$$
h^{*}(\mathbf{z}) - \frac{1}{2L}\lVert \mathbf{z}\rVert^{2} = \underset{\mathbf{u} \in \mathcal{E}}{\sup}\{\frac{1}{L}\langle \mathbf{z}, \mathbf{u}\rangle + \frac{1}{2L}\lVert \mathbf{u}\rVert^{2} - g^{*}(\mathbf{u})\}
$$
is convex as a supremum of affine functions of $\mathbf{z}$.

::: theorem:Smooth Convex Functions are Moreau Envelopes
Let $h : \mathcal{E} \to \mathbb{R}$. Assume $h$ is convex and $L$-smooth. There exists $f : \mathcal{E} \to \bar{\mathbb{R}}$ s.t. $f$ is proper, closed, and convex, and $h = f_{L^{-1}}$.
:::

::: theorem:Subgradient Domination
Let $f : \mathcal{E} \to \bar{\mathbb{R}}$. Assume $f$ is proper, closed, and strongly convex with modulus $m$. For any $\mathbf{x} \in \mathcal{E}$ and $\mathbf{v} \in \partial f(\mathbf{x})$, $f(\mathbf{x}) - \underset{\mathbf{y} \in \mathcal{E}}{\min} f(\mathbf{y}) \leq \frac{1}{2m}\lVert \mathbf{v}\rVert^{2}$.
:::

*Proof.*
Set $\mathbf{x}_{*} := \nabla f^{*}(0)$, the minimizer of $f$. Strong convexity gives
$$
\begin{aligned}
f(\mathbf{x}) - f(\mathbf{x}_{*}) &\leq \langle \mathbf{v}, \mathbf{x} - \mathbf{x}_{*}\rangle - \frac{m}{2}\lVert \mathbf{x} - \mathbf{x}_{*}\rVert^{2}\\
&= \frac{1}{2m}\lVert \mathbf{v}\rVert^{2} - \frac{1}{2m}\lVert m(\mathbf{x} - \mathbf{x}_{*}) - \mathbf{v}\rVert^{2}\\
&\leq \frac{1}{2m}\lVert \mathbf{v}\rVert^{2}.
\end{aligned}
$$
