::: theorem:Taylor
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}, \mathbf{p} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$.
$$
f(\mathbf{x} + \mathbf{p}) = f(\mathbf{x}) + \int_{0}^{1} \nabla f(\mathbf{x} + t \mathbf{p})^{T} \mathbf{p} dt
$$
and there exists $t \in (0, 1)$ s.t.
$$
f(\mathbf{x} + \mathbf{p}) = f(\mathbf{x}) + \nabla f(\mathbf{x} + t \mathbf{p})^{T} \mathbf{p}.
$$
Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$.
$$
\nabla f(\mathbf{x} + \mathbf{p}) = \nabla f(\mathbf{x}) + \int_{0}^{1} \nabla^{2} f(\mathbf{x} + t \mathbf{p}) \mathbf{p} dt,
$$
$$
f(\mathbf{x} + \mathbf{p}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^{T} \mathbf{p} + \int_{0}^{1} (1 - t) \mathbf{p}^{T} \nabla^{2} f(\mathbf{x} + t \mathbf{p}) \mathbf{p} dt
$$
and thus there exists $t \in (0, 1)$ s.t.
$$
f(\mathbf{x} + \mathbf{p}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^{T} \mathbf{p} + \frac{1}{2} \mathbf{p}^{T} \nabla^{2} f(\mathbf{x} + t \mathbf{p}) \mathbf{p}.
$$
:::

::: corollary
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}, \mathbf{p} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$.  
$$
f(\mathbf{x} + \mathbf{p}) = f(\mathbf{x}) + \nabla f(\mathbf{x})^{T} \mathbf{p} + o(\lVert \mathbf{p} \rVert_{2}).
$$
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. If $\mathbf{x}_{*}$ is a local minimizer of $f$, then $\nabla f(\mathbf{x}_{*}) = 0$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$, then $\nabla^{2} f(\mathbf{x}_{*}) \succeq 0$.
:::

::: proposition
Let $f : \mathbb{R}^{n} \to \mathbb{R}$ and $\mathbf{x}_{*} \in \mathbb{R}^{n}$. Assume $f \in \mathcal{C}^{2}(\mathbb{R}^{n}, \mathbb{R})$. If $\nabla f(\mathbf{x}_{*}) = 0$ and $\nabla^{2} f(\mathbf{x}_{*}) \succ 0$, then $\mathbf{x}_{*}$ is a strict local minimizer of $f$.
:::
