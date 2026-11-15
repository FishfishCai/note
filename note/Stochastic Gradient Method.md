::: definition:Stochastic gradient method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \times \Xi \to \mathbb{R}^n$, $x_0 \in \mathbb{R}^n$, and $\alpha_k > 0$ for $k \geq 0$. Assume $f \in \mathcal{C}^1$ and $\mathbb{E}_\xi[g(x, \xi)] = \nabla f(x)$ for any $x \in \mathbb{R}^n$. The stochastic gradient method generates the iterates $x_{k + 1} = x_k - \alpha_kg(x_k, \xi_k)$ with independent samples $\xi_k \in \Xi$.
:::

::: proposition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \times \Xi \to \mathbb{R}^n$, $x^*, x_0 \in \mathbb{R}^n$, $\alpha_k > 0$ for $k \geq 0$, and $B \geq 0$. Assume $f \in \mathcal{C}^1$ is convex, $x^*$ is its global minimizer, $\mathbb{E}_\xi[g(x, \xi)] = \nabla f(x)$, and $\mathbb{E}_\xi[\|g(x, \xi)\|^2] \leq B^2$ for any $x \in \mathbb{R}^n$. Set $x_{k + 1} = x_k - \alpha_kg(x_k, \xi_k)$ with independent samples $\xi_k \in \Xi$, $A_T = \sum_{k = 0}^{T - 1}\alpha_k$, and $\bar{x}_T = \frac{1}{A_T}\sum_{k = 0}^{T - 1}\alpha_kx_k$. $\mathbb{E}[f(\bar{x}_T) - f(x^*)] \leq \frac{\|x_0 - x^*\|^2 + B^2\sum_{k = 0}^{T - 1}\alpha_k^2}{2A_T}$ for any integer $T \geq 1$.
::: ^stochastic-gradient-convergence

*Proof.*
With $g_k = g(x_k, \xi_k)$ and $\mathcal{F}_k = \sigma(\xi_0, \ldots, \xi_{k - 1})$,
$$
\begin{aligned}
\mathbb{E}[\|x_{k + 1} - x^*\|^2 \mid \mathcal{F}_k] &= \|x_k - x^*\|^2 - 2\alpha_k\mathbb{E}[g_k \mid \mathcal{F}_k]^T(x_k - x^*) + \alpha_k^2\mathbb{E}[\|g_k\|^2 \mid \mathcal{F}_k] \\
&\leq \|x_k - x^*\|^2 - 2\alpha_k\nabla f(x_k)^T(x_k - x^*) + \alpha_k^2B^2.
\end{aligned}
$$
Convexity gives
$$
f(x^*) \geq f(x_k) + \nabla f(x_k)^T(x^* - x_k).
$$
Rearranging the latter, taking total expectations, and substituting the former give
$$
\begin{aligned}
\mathbb{E}[f(x_k) - f(x^*)] &\leq \mathbb{E}[\nabla f(x_k)^T(x_k - x^*)] \\
&\leq \frac{1}{2\alpha_k}\left(\mathbb{E}[\|x_k - x^*\|^2] - \mathbb{E}[\|x_{k + 1} - x^*\|^2]\right) + \frac{\alpha_kB^2}{2}.
\end{aligned}
$$
Averaging it over $k = 0, \ldots, T - 1$ with weights $\frac{\alpha_k}{A_T}$ and using convexity give
$$
\mathbb{E}[f(\bar{x}_T) - f(x^*)] \leq \frac{\|x_0 - x^*\|^2 + B^2\sum_{k = 0}^{T - 1}\alpha_k^2}{2A_T}.
$$

::: note
If $\|x_0 - x^*\| \leq D$ and $\alpha_k = \alpha$ for $0 \leq k \leq T - 1$, then [[#^stochastic-gradient-convergence|Proposition 2]] gives $\mathbb{E}[f(\bar{x}_T) - f(x^*)] \leq \frac{D^2}{2T\alpha} + \frac{\alpha B^2}{2}$, minimized at $\alpha = \frac{D}{B\sqrt{T}}$ with value $\frac{BD}{\sqrt{T}}$. In particular, $\mathbb{E}[f(\bar{x}_T) - f(x^*)] \leq \varepsilon$ if $T \geq \frac{B^2D^2}{\varepsilon^2}$.
:::

::: proposition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $g : \mathbb{R}^n \times \Xi \to \mathbb{R}^n$, $x^*, x_0 \in \mathbb{R}^n$, $\alpha_k > 0$ for $k \geq 0$, and $L_g, B \geq 0$. Assume $f \in \mathcal{C}^1$ is strongly convex with modulus $m$, $x^*$ is its global minimizer, $\mathbb{E}_\xi[g(x, \xi)] = \nabla f(x)$, and $\mathbb{E}_\xi[\|g(x, \xi)\|^2] \leq L_g^2\|x - x^*\|^2 + B^2$ for any $x \in \mathbb{R}^n$. Set $x_{k + 1} = x_k - \alpha_kg(x_k, \xi_k)$ with independent samples $\xi_k \in \Xi$. $\mathbb{E}[\|x_{k + 1} - x^*\|^2] \leq (1 - 2m\alpha_k + L_g^2\alpha_k^2)\mathbb{E}[\|x_k - x^*\|^2] + \alpha_k^2B^2$ for any integer $k \geq 0$.
::: ^stochastic-gradient-strongly-convex-recursion

*Proof.*
With $g_k = g(x_k, \xi_k)$ and $\mathcal{F}_k = \sigma(\xi_0, \ldots, \xi_{k - 1})$,
$$
\begin{aligned}
\mathbb{E}[\|x_{k + 1} - x^*\|^2 \mid \mathcal{F}_k] &= \|x_k - x^*\|^2 - 2\alpha_k\mathbb{E}[g_k \mid \mathcal{F}_k]^T(x_k - x^*) + \alpha_k^2\mathbb{E}[\|g_k\|^2 \mid \mathcal{F}_k] \\
&\leq (1 + L_g^2\alpha_k^2)\|x_k - x^*\|^2 - 2\alpha_k\nabla f(x_k)^T(x_k - x^*) + \alpha_k^2B^2.
\end{aligned}
$$
Strong convexity gives
$$
\begin{aligned}
f(x^*) &\geq f(x_k) + \nabla f(x_k)^T(x^* - x_k) + \frac{m}{2}\|x_k - x^*\|^2, \\
f(x_k) &\geq f(x^*) + \frac{m}{2}\|x_k - x^*\|^2.
\end{aligned}
$$
Adding them gives $\nabla f(x_k)^T(x_k - x^*) \geq m\|x_k - x^*\|^2$. Substituting it into the first inequality and taking total expectations give
$$
\mathbb{E}[\|x_{k + 1} - x^*\|^2] \leq (1 - 2m\alpha_k + L_g^2\alpha_k^2)\mathbb{E}[\|x_k - x^*\|^2] + \alpha_k^2B^2.
$$

::: note
If $B = 0$ and $\alpha_k = \alpha \in \left(0, \frac{2m}{L_g^2}\right)$, then [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\|x_k - x^*\|^2] \leq (1 - 2m\alpha + L_g^2\alpha^2)^k\|x_0 - x^*\|^2$, minimized at $\alpha = \frac{m}{L_g^2}$ with value $\left(1 - \frac{m^2}{L_g^2}\right)^k\|x_0 - x^*\|^2$. In particular, $\mathbb{E}[\|x_k - x^*\|^2] \leq \varepsilon$ if $k \geq \frac{L_g^2}{m^2}\ln\frac{\|x_0 - x^*\|^2}{\varepsilon}$.
:::

::: note
If $B > 0$ and $\alpha_k = \alpha \in \left(0, \frac{2m}{L_g^2}\right)$, then [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\|x_k - x^*\|^2] \leq q^k\|x_0 - x^*\|^2 + \frac{\alpha B^2}{2m - \alpha L_g^2}$ with $q = 1 - 2m\alpha + L_g^2\alpha^2 \in [0, 1)$, whose second term does not vanish as $k \to \infty$.
:::

::: note
If $\alpha_k = \frac{1}{m(k + k_0)}$ with $k_0 \geq \max\left\{2, \frac{2L_g^2}{m^2}\right\}$, then induction with [[#^stochastic-gradient-strongly-convex-recursion|Proposition 3]] gives $\mathbb{E}[\|x_k - x^*\|^2] \leq \frac{Q}{k + k_0}$ with $Q = \max\left\{k_0\|x_0 - x^*\|^2, \frac{2B^2}{m^2}\right\}$. If $f$ is also $L$-smooth, then $\mathbb{E}[f(x_k) - f(x^*)] \leq \frac{LQ}{2(k + k_0)}$.
:::
