::: definition:Frank-Wolfe Method
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, and $\gamma_{k} \in [0, 1]$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, compact, and convex, and $f \in \mathcal{C}^{1}(\mathbb{R}^{n}, \mathbb{R})$. The Frank-Wolfe method generates the iterates $\mathbf{v}_{k} \in \underset{\mathbf{v} \in \mathcal{X}}{\operatorname{argmin}}\nabla f(\mathbf{x}_{k})^{T} \mathbf{v}$ and $\mathbf{x}_{k + 1} = \mathbf{x}_{k} + \gamma_{k}(\mathbf{v}_{k} - \mathbf{x}_{k})$.
:::

::: lemma
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$, and $\gamma_{k} \in [0, 1]$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, compact, and convex, $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $D := \underset{\mathbf{x}, \mathbf{y} \in \mathcal{X}}{\max}\lVert \mathbf{x} - \mathbf{y}\rVert_{2}$ and $\{\mathbf{x}_{k}\}$ as the Frank-Wolfe iterates with steplengths $\gamma_{k}$. For any integer $k \geq 0$, $f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq (1 - \gamma_{k})(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) + \frac{LD^{2}}{2}\gamma_{k}^{2}$.
::: ^frank-wolfe-recurrence

*Proof.*
Smoothness and $\lVert \mathbf{v}_{k} - \mathbf{x}_{k}\rVert_{2} \leq D$ give
$$
f(\mathbf{x}_{k + 1}) \leq f(\mathbf{x}_{k}) + \gamma_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k}) + \frac{L\gamma_{k}^{2}}{2}\lVert \mathbf{v}_{k} - \mathbf{x}_{k}\rVert_{2}^{2} \leq f(\mathbf{x}_{k}) + \gamma_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k}) + \frac{LD^{2}}{2}\gamma_{k}^{2}.
$$
Since $\mathbf{v}_{k}$ minimizes $\nabla f(\mathbf{x}_{k})^{T} \mathbf{v}$ over $\mathcal{X}$, convexity gives
$$
\nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k}) \leq \nabla f(\mathbf{x}_{k})^{T}(\mathbf{x}_{*} - \mathbf{x}_{k}) \leq f(\mathbf{x}_{*}) - f(\mathbf{x}_{k}).
$$
Substituting this bound and subtracting $f(\mathbf{x}_{*})$ gives
$$
f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) - \gamma_{k}(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) + \frac{LD^{2}}{2}\gamma_{k}^{2} = (1 - \gamma_{k})(f(\mathbf{x}_{k}) - f(\mathbf{x}_{*})) + \frac{LD^{2}}{2}\gamma_{k}^{2}.
$$

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, compact, and convex, $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $D := \underset{\mathbf{x}, \mathbf{y} \in \mathcal{X}}{\max}\lVert \mathbf{x} - \mathbf{y}\rVert_{2}$ and $\{\mathbf{x}_{k}\}$ as the Frank-Wolfe iterates with $\gamma_{k} := \frac{2}{k + 2}$. For any integer $k \geq 1$, $f(\mathbf{x}_{k}) - f(\mathbf{x}_{*}) \leq \frac{2LD^{2}}{k + 2}$.
:::

*Proof.*
This follows by induction on $k$ from [[#^frank-wolfe-recurrence|Lemma 2]], since $\gamma_{0} = 1$ gives $f(\mathbf{x}_{1}) - f(\mathbf{x}_{*}) \leq \frac{LD^{2}}{2}$.

::: lemma
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, $\mathbf{x}_{0} \in \mathcal{X}$, and $a_{k} > 0$ for $k \geq 0$. Assume $\mathcal{X}$ is nonempty, compact, and convex, and $f$ is $L$-smooth. Set $D := \underset{\mathbf{x}, \mathbf{y} \in \mathcal{X}}{\max}\lVert \mathbf{x} - \mathbf{y}\rVert_{2}$, $A_{k} := \sum_{i = 0}^{k} a_{i}$, $\{\mathbf{x}_{k}\}$ and $\{\mathbf{v}_{k}\}$ as the Frank-Wolfe iterates with $\gamma_{k} := \frac{a_{k}}{A_{k}}$, $\ell_{k} := f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k})$, $B_{k} := \frac{1}{A_{k}}\sum_{i = 0}^{k} a_{i}\ell_{i}$, and $H_{k} := f(\mathbf{x}_{k + 1}) - B_{k}$. For any integer $k \geq 0$, $H_{k} \leq \frac{LD^{2}}{2A_{k}}\sum_{i = 0}^{k}\frac{a_{i}^{2}}{A_{i}}$.
::: ^weighted-gap-bound

*Proof.*
For $k \geq 1$, $A_{k} = A_{k - 1} + a_{k}$ gives
$$
A_{k}H_{k} - A_{k - 1}H_{k - 1} = A_{k}(f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{k})) - a_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k}).
$$
Smoothness, $\mathbf{x}_{k + 1} - \mathbf{x}_{k} = \frac{a_{k}}{A_{k}}(\mathbf{v}_{k} - \mathbf{x}_{k})$, and $\lVert \mathbf{v}_{k} - \mathbf{x}_{k}\rVert_{2} \leq D$ give
$$
A_{k}(f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{k})) \leq a_{k}\nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k}) + \frac{La_{k}^{2}}{2A_{k}}D^{2},
$$
so $A_{k}H_{k} - A_{k - 1}H_{k - 1} \leq \frac{La_{k}^{2}}{2A_{k}}D^{2}$. For $k = 0$, $\mathbf{x}_{1} = \mathbf{v}_{0}$ and the same argument give $A_{0}H_{0} \leq \frac{La_{0}^{2}}{2A_{0}}D^{2}$. Summing these inequalities gives the claim.

::: proposition
Let $\mathcal{X} \subseteq \mathbb{R}^{n}$, $f : \mathbb{R}^{n} \to \mathbb{R}$, and $\mathbf{x}_{*}, \mathbf{x}_{0} \in \mathcal{X}$. Assume $\mathcal{X}$ is nonempty, compact, and convex, $f$ is convex and $L$-smooth, and $\mathbf{x}_{*}$ solves $\underset{\mathbf{x} \in \mathcal{X}}{\min} f(\mathbf{x})$. Set $D := \underset{\mathbf{x}, \mathbf{y} \in \mathcal{X}}{\max}\lVert \mathbf{x} - \mathbf{y}\rVert_{2}$, $a_{k} := k + 1$, $A_{k} := \sum_{i = 0}^{k} a_{i}$, $\{\mathbf{x}_{k}\}$ and $\{\mathbf{v}_{k}\}$ as the Frank-Wolfe iterates with $\gamma_{k} := \frac{2}{k + 2}$, $\ell_{k} := f(\mathbf{x}_{k}) + \nabla f(\mathbf{x}_{k})^{T}(\mathbf{v}_{k} - \mathbf{x}_{k})$, $B_{k} := \frac{1}{A_{k}}\sum_{i = 0}^{k} a_{i}\ell_{i}$, and $H_{k} := f(\mathbf{x}_{k + 1}) - B_{k}$. For any integer $k \geq 0$, $0 \leq f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq H_{k} \leq \frac{2LD^{2}}{k + 2}$.
:::

*Proof.*
Since $\mathbf{v}_{i}$ minimizes $\nabla f(\mathbf{x}_{i})^{T} \mathbf{v}$ over $\mathcal{X}$, convexity gives
$$
\ell_{i} \leq f(\mathbf{x}_{i}) + \nabla f(\mathbf{x}_{i})^{T}(\mathbf{x}_{*} - \mathbf{x}_{i}) \leq f(\mathbf{x}_{*})
$$
for any $0 \leq i \leq k$. Averaging these lower bounds with weights $\frac{a_{i}}{A_{k}}$ gives $B_{k} \leq f(\mathbf{x}_{*})$, so $0 \leq f(\mathbf{x}_{k + 1}) - f(\mathbf{x}_{*}) \leq H_{k}$ since $\mathbf{x}_{k + 1} \in \mathcal{X}$. Since $A_{i} = \frac{(i + 1)(i + 2)}{2}$, $\gamma_{i} = \frac{a_{i}}{A_{i}}$ and $\frac{a_{i}^{2}}{A_{i}} = \frac{2(i + 1)}{i + 2} \leq 2$, so [[#^weighted-gap-bound|Lemma 4]] gives
$$
H_{k} \leq \frac{LD^{2}(k + 1)}{A_{k}} = \frac{2LD^{2}}{k + 2}.
$$

::: remark
The Frank-Wolfe iterates are sparse: $\mathbf{x}_{k} \in \operatorname{conv} \{\mathbf{x}_{0}, \mathbf{v}_{0}, \ldots, \mathbf{v}_{k - 1}\}$, so when each $\mathbf{v}_{i}$ is an extreme point of $\mathcal{X}$, $\mathbf{x}_{k}$ combines at most $k + 1$ extreme points. On the probability simplex with $\mathbf{x}_{0}$ a vertex, $\mathbf{x}_{k}$ has at most $k + 1$ nonzero entries.
:::
