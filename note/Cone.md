::: definition:Cone
Let $K \subseteq \mathcal{E}$. $K$ is a cone if for any $\lambda \geq 0$, $\lambda K \subseteq K$.
:::

::: proposition
Let $K \subseteq \mathcal{E}$. $K$ is a convex cone iff for any $\mathbf{x}, \mathbf{y} \in K$ and $\lambda, \mu \geq 0$, $\lambda \mathbf{x} + \mu \mathbf{y} \in K$.
:::

::: proposition
Let $K \subseteq \mathcal{E}$. If $K$ is a convex cone, then $\operatorname{aff} K = K - K$.
:::

::: proposition
Minkowski sums, intersections, Cartesian products, linear images and linear preimages of convex cones are convex cones.
:::

::: definition:Polar Cone
Let $K \subseteq \mathcal{E}$. Assume $K$ is a cone. The polar cone of $K$ is $K^{\circ} := \{\mathbf{v} \in \mathcal{E} : \langle \mathbf{v}, \mathbf{x}\rangle \leq 0 \text{ for any } \mathbf{x} \in K\}$.
:::

::: proposition
Let $K \subseteq \mathcal{E}$. Assume $K$ is a cone. $K^{\circ}$ is a closed convex cone.
:::

::: proposition
Let $L \subseteq \mathcal{E}$. Assume $L$ is a linear subspace. $L^{\circ} = L^{\perp}$.
:::

::: proposition
Let $K_{1}, K_{2} \subseteq \mathcal{E}$. Assume $K_{1}$ and $K_{2}$ are cones. If $K_{1} \subseteq K_{2}$, then $K_{2}^{\circ} \subseteq K_{1}^{\circ}$.
:::

::: theorem:Double Polar Theorem for Cones
Let $K \subseteq \mathcal{E}$. Assume $K$ is a nonempty cone. $(K^{\circ})^{\circ} = \operatorname{cl}(\operatorname{conv} K)$.
:::

*Proof.*
$$
\begin{aligned}
(K^{\circ})^{\circ} &= \{\mathbf{y} \in \mathcal{E} : \langle \mathbf{y}, \mathbf{a}\rangle \leq 0 \text{ for any } \mathbf{a} \in K^{\circ}\}\\
&= \bigcap_{\mathbf{a} \in K^{\circ}}\{\mathbf{y} \in \mathcal{E} : \langle \mathbf{y}, \mathbf{a}\rangle \leq 0\}\\
&= \bigcap_{\mathbf{a} : \langle \mathbf{a}, \mathbf{x}\rangle \leq 0 \text{ for any } \mathbf{x} \in K}\{\mathbf{y} \in \mathcal{E} : \langle \mathbf{y}, \mathbf{a}\rangle \leq 0\}\\
&= \bigcap_{(\mathbf{a}, b) : \langle \mathbf{a}, \mathbf{x}\rangle \leq b \text{ for any } \mathbf{x} \in K}\{\mathbf{y} \in \mathcal{E} : \langle \mathbf{y}, \mathbf{a}\rangle \leq b\}\\
&= \operatorname{cl}(\operatorname{conv} K),
\end{aligned}
$$
where the last equality follows from [[Projection and Separation#^dual-description-of-the-closed-convex-hull|Theorem 10 (Dual Description of the Closed Convex Hull)]].

::: lemma:Polar of a Product
Let $K_{i} \subseteq \mathcal{E}_{i}$ for $i \in \{1, 2\}$. Assume $K_{1}$ and $K_{2}$ are nonempty cones. $(K_{1} \times K_{2})^{\circ} = K_{1}^{\circ} \times K_{2}^{\circ}$.
:::

::: theorem:Polarity under a Linear Map
Let $A : \mathcal{E} \to \mathcal{Y}$, and $K \subseteq \mathcal{E}$. Assume $A$ is linear and $K$ is a nonempty cone. Set $A^{*}$ to be the adjoint of $A$. $(AK)^{\circ} = (A^{*})^{-1}(K^{\circ})$.
:::

::: corollary
Let $K_{1}, K_{2} \subseteq \mathcal{E}$. Assume $K_{1}$ and $K_{2}$ are nonempty cones. $(K_{1} + K_{2})^{\circ} = K_{1}^{\circ} \cap K_{2}^{\circ}$.
:::

::: corollary
Let $K_{1}, K_{2} \subseteq \mathcal{E}$. Assume $K_{1}$ and $K_{2}$ are nonempty closed convex cones. $(K_{1} \cap K_{2})^{\circ} = \operatorname{cl}(K_{1}^{\circ} + K_{2}^{\circ})$.
:::
