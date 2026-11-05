
::: definition:Proximal gradient method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x_0 \in \operatorname{dom} g$, and $\alpha_k > 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^1$ and $g$ is proper, closed, and convex. The proximal gradient method generates the iterates $x_{k + 1} = \underset{z \in \mathbb{R}^n}{\operatorname{argmin}}\left\{\nabla f(x_k)^T(z - x_k) + \frac{1}{2\alpha_k}\|z - x_k\|^2 + g(z)\right\}$, equivalently $x_{k + 1} = \operatorname{prox}_{\alpha_kg}(x_k - \alpha_k\nabla f(x_k))$.
:::

::: proposition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x_0 \in \operatorname{dom} g$, and $\alpha > 0$. Assume $f$ is $L$-smooth, $g$ is proper, closed, and convex, and $\alpha \leq \frac{1}{L}$. Set $h = f + g$, $x_{k + 1} = \operatorname{prox}_{\alpha g}(x_k - \alpha\nabla f(x_k))$, and $p_{k + 1} \in \partial g(x_{k + 1})$ s.t. $x_{k + 1} - x_k = -\alpha(\nabla f(x_k) + p_{k + 1})$. $h(x_{k + 1}) \leq h(x_k) - \frac{\alpha}{2}\|\nabla f(x_k) + p_{k + 1}\|^2$. 
::: ^proximal-gradient-decrease

*Proof.*
Optimality of $x_{k + 1}$ gives such $p_{k + 1}$. [[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] with comparison point $x_k$ gives $g(x_k) \geq g(x_{k + 1}) + p_{k + 1}^T(x_k - x_{k + 1})$. Smoothness and this bound give
$$
\begin{aligned}
h(x_{k + 1}) &\leq h(x_k) + (\nabla f(x_k) + p_{k + 1})^T(x_{k + 1} - x_k) + \frac{L}{2}\|x_{k + 1} - x_k\|^2 \\
&= h(x_k) - \alpha\left(1 - \frac{L\alpha}{2}\right)\|\nabla f(x_k) + p_{k + 1}\|^2 \\
&\leq h(x_k) - \frac{\alpha}{2}\|\nabla f(x_k) + p_{k + 1}\|^2.
\end{aligned}
$$

::: proposition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x^* \in \mathbb{R}^n$, $x_0 \in \operatorname{dom} g$, and $\alpha > 0$. Assume $f$ is convex and $L$-smooth, $g$ is proper, closed, and convex, $x^*$ is a global minimizer of $f + g$, and $\alpha \leq \frac{1}{L}$. Set $h = f + g$ and $x_{k + 1} = \operatorname{prox}_{\alpha g}(x_k - \alpha\nabla f(x_k))$. $h(x_k) - h(x^*) \leq \frac{\|x_0 - x^*\|^2}{2\alpha k}$ for any integer $k \geq 1$.
::: ^proximal-gradient-convex-rate

*Proof.*
By optimality of $x_{k + 1}$, set $p_{k + 1} \in \partial g(x_{k + 1})$ s.t. $x_{k + 1} - x_k = -\alpha(\nabla f(x_k) + p_{k + 1})$. Smoothness and convexity give
$$
\begin{aligned}
f(x_{k + 1}) &\leq f(x_k) + \nabla f(x_k)^T(x_{k + 1} - x_k) + \frac{L}{2}\|x_{k + 1} - x_k\|^2, \\
f(x^*) &\geq f(x_k) + \nabla f(x_k)^T(x^* - x_k).
\end{aligned}
$$
Combining them gives
$$
f(x_{k + 1}) - f(x^*) \leq \nabla f(x_k)^T(x_{k + 1} - x^*) + \frac{L}{2}\|x_{k + 1} - x_k\|^2.
$$
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives $g(x^*) \geq g(x_{k + 1}) + p_{k + 1}^T(x^* - x_{k + 1})$. Combining it with the bound on $f$ and using $\alpha \leq \frac{1}{L}$ give
$$
\begin{aligned}
h(x_{k + 1}) - h(x^*) &\leq (\nabla f(x_k) + p_{k + 1})^T(x_{k + 1} - x^*) + \frac{L}{2}\|x_{k + 1} - x_k\|^2 \\
&\leq \frac{1}{\alpha}(x_k - x_{k + 1})^T(x_{k + 1} - x^*) + \frac{1}{2\alpha}\|x_{k + 1} - x_k\|^2 \\
&= \frac{1}{2\alpha}\left(\|x_k - x^*\|^2 - \|x_{k + 1} - x^*\|^2\right).
\end{aligned}
$$
By [[#^proximal-gradient-decrease|Proposition 2]], $h(x_k)$ is nonincreasing, so summing over $0, \ldots, k - 1$ gives
$$
k(h(x_k) - h(x^*)) \leq \sum_{j = 0}^{k - 1}(h(x_{j + 1}) - h(x^*)) \leq \frac{1}{2\alpha}\|x_0 - x^*\|^2.
$$

::: note
With $\alpha = \frac{1}{L}$, [[#^proximal-gradient-convex-rate|Proposition 3]] gives $h(x_k) - h(x^*) \leq \frac{L}{2k}\|x_0 - x^*\|^2$.
:::

::: proposition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x^*, x_0 \in \mathbb{R}^n$, and $\alpha > 0$. Assume $f$ is $L$-smooth and strongly convex with modulus $m$, $g$ is proper, closed, and convex, $x^*$ is a global minimizer of $f + g$, and $\alpha \leq \frac{2}{m + L}$. Set $x_{k + 1} = \operatorname{prox}_{\alpha g}(x_k - \alpha\nabla f(x_k))$. $\|x_k - x^*\|^2 \leq \left(1 - \frac{2\alpha mL}{m + L}\right)^k\|x_0 - x^*\|^2$ for any integer $k \geq 0$.
::: ^proximal-gradient-strongly-convex-rate

*Proof.*
Set $\bar{x}_k = x_k - x^*$ and $\overline{\nabla f(x_k)} = \nabla f(x_k) - \nabla f(x^*)$. Smoothness and strong convexity give
$$
\overline{\nabla f(x_k)}^T\bar{x}_k \geq \frac{mL}{m + L}\|\bar{x}_k\|^2 + \frac{1}{m + L}\|\overline{\nabla f(x_k)}\|^2.
$$
Optimality of $x^*$ gives $x^* = \operatorname{prox}_{\alpha g}(x^* - \alpha\nabla f(x^*))$, so [[Proximal Map#^nonexpansiveness-of-the-proximal-map|Theorem 3 (Nonexpansiveness of the Proximal Map)]] gives
$$
\begin{aligned}
\|x_{k + 1} - x^*\|^2 &\leq \|\bar{x}_k - \alpha\overline{\nabla f(x_k)}\|^2 \\
&= \|\bar{x}_k\|^2 - 2\alpha\overline{\nabla f(x_k)}^T\bar{x}_k + \alpha^2\|\overline{\nabla f(x_k)}\|^2 \\
&\leq \left(1 - \frac{2\alpha mL}{m + L}\right)\|\bar{x}_k\|^2 + \alpha\left(\alpha - \frac{2}{m + L}\right)\|\overline{\nabla f(x_k)}\|^2 \\
&\leq \left(1 - \frac{2\alpha mL}{m + L}\right)\|\bar{x}_k\|^2.
\end{aligned}
$$

::: note
With $\alpha = \frac{2}{m + L}$, the $\|\overline{\nabla f(x_k)}\|^2$ term vanishes and [[#^proximal-gradient-strongly-convex-rate|Proposition 5]] gives $\|x_k - x^*\| \leq \left(\frac{L - m}{L + m}\right)^k\|x_0 - x^*\|$.
:::
 
::: definition:Proximal point method
Let $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x_0 \in \mathbb{R}^n$, and $\alpha_k > 0$ for $k \geq 0$. Assume $g$ is proper, closed, and convex. The proximal point method generates the iterates $x_{k + 1} = \operatorname{prox}_{\alpha_kg}(x_k)$.
:::

::: note
The proximal point method is the proximal gradient method with $f = 0$, so every $\alpha_k > 0$ is allowed.
:::

::: proposition
Let $g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, $x^*, x_0 \in \mathbb{R}^n$, and $\alpha_k > 0$ for $k \geq 0$. Assume $g$ is proper, closed, and convex, and $x^*$ is a global minimizer of $g$. Set $x_{k + 1} = \operatorname{prox}_{\alpha_kg}(x_k)$ and $A_k = \sum_{j = 0}^{k - 1}\alpha_j$. $g(x_k) - g(x^*) \leq \frac{\|x_0 - x^*\|^2}{2A_k}$ for any integer $k \geq 1$.
::: ^proximal-point-convergence

*Proof.*
Set $p_{k + 1} \in \partial g(x_{k + 1})$ s.t. $x_{k + 1} - x_k = -\alpha_kp_{k + 1}$. [[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] gives $g(x^*) \geq g(x_{k + 1}) + p_{k + 1}^T(x^* - x_{k + 1})$. Substituting $p_{k + 1} = \frac{1}{\alpha_k}(x_k - x_{k + 1})$ gives
$$
\begin{aligned}
g(x_{k + 1}) - g(x^*) &\leq p_{k + 1}^T(x_{k + 1} - x^*) \\
&= \frac{1}{\alpha_k}(x_k - x_{k + 1})^T(x_{k + 1} - x^*) \\
&\leq \frac{1}{\alpha_k}(x_k - x_{k + 1})^T(x_{k + 1} - x^*) + \frac{1}{2\alpha_k}\|x_{k + 1} - x_k\|^2 \\
&= \frac{1}{2\alpha_k}\left(\|x_k - x^*\|^2 - \|x_{k + 1} - x^*\|^2\right).
\end{aligned}
$$
[[Subgradient#^global-subgradient-inequality|Lemma 3 (Global Subgradient Inequality)]] with comparison point $x_k$ gives $g(x_k) \geq g(x_{k + 1}) + p_{k + 1}^T(x_k - x_{k + 1}) = g(x_{k + 1}) + \frac{1}{\alpha_k}\|x_{k + 1} - x_k\|^2$, so $g(x_k)$ is nonincreasing. Multiplying the bound above by $\alpha_k$ and summing over $0, \ldots, k - 1$ give
$$
A_k(g(x_k) - g(x^*)) \leq \sum_{j = 0}^{k - 1}\alpha_j(g(x_{j + 1}) - g(x^*)) \leq \frac{1}{2}\|x_0 - x^*\|^2.
$$

::: note
With $\alpha_k = \alpha$, [[#^proximal-point-convergence|Proposition 9]] gives $g(x_k) - g(x^*) \leq \frac{\|x_0 - x^*\|^2}{2\alpha k}$.
:::
