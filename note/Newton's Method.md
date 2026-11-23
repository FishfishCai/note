::: definition:Newton's Method
Let $f : \mathbb{R}^n \to \mathbb{R}$ and $x_0 \in \mathbb{R}^n$. Assume $f \in \mathcal{C}^2$. Newton's method takes $x_{k + 1} = x_k - \nabla^2 f(x_k)^{-1}\nabla f(x_k)$.
:::

::: theorem:Local Quadratic Convergence of Newton's Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x^*, x_0 \in \mathbb{R}^n$, and $m > 0$. Assume $f \in \mathcal{C}^2$, its Hessian is Lipschitz continuous with constant $L$, $\nabla f(x^*) = 0$, and $\nabla^2 f(x^*) \succeq mI$. Set $\{x_k\}$ as the iterates of Newton's method. If $\|x_0 - x^*\| \leq \frac{m}{2L}$, then $\|x_{k + 1} - x^*\| \leq \frac{L}{m}\|x_k - x^*\|^2$ and $\|\nabla f(x_{k + 1})\| \leq \frac{2L}{m^2}\|\nabla f(x_k)\|^2$ for any integer $k \geq 0$.
:::

*Proof.*
Induct on $k$ with the hypothesis $\|x_k - x^*\| \leq \frac{m}{2L}$, whose base case is the assumption. Weyl's inequality and Lipschitz continuity of the Hessian give
$$
\lambda_{\min}(\nabla^2 f(x_k)) \geq \lambda_{\min}(\nabla^2 f(x^*)) - \|\nabla^2 f(x_k) - \nabla^2 f(x^*)\| \geq m - L\|x_k - x^*\| \geq \frac{m}{2},
$$
so $\nabla^2 f(x_k) \succ 0$ and $\|\nabla^2 f(x_k)^{-1}\| = \frac{1}{\lambda_{\min}(\nabla^2 f(x_k))} \leq \frac{2}{m}$. Lipschitz continuity of the Hessian gives
$$
\begin{aligned}
\|x_{k + 1} - x^*\| &= \|x_k - x^* - \nabla^2 f(x_k)^{-1}\nabla f(x_k)\| \\
&= \|\nabla^2 f(x_k)^{-1}[\nabla^2 f(x_k)(x_k - x^*) - \nabla f(x_k)]\| \\
&\leq \|\nabla^2 f(x_k)^{-1}\|\|\nabla^2 f(x_k)(x_k - x^*) - (\nabla f(x_k) - \nabla f(x^*))\| \\
&= \|\nabla^2 f(x_k)^{-1}\|\left\|\int_0^1[\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))](x_k - x^*)\,dt\right\| \\
&\leq \|\nabla^2 f(x_k)^{-1}\|\int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\|x_k - x^*\|\,dt \\
&\leq L\|\nabla^2 f(x_k)^{-1}\|\|x_k - x^*\|^2\int_0^1 t\,dt \\
&= \frac{L}{2}\|\nabla^2 f(x_k)^{-1}\|\|x_k - x^*\|^2 \\
&\leq \frac{L}{m}\|x_k - x^*\|^2 \\
&\leq \frac{1}{2}\|x_k - x^*\| \leq \frac{m}{2L},
\end{aligned}
$$
which proves the first bound and completes the induction. Lipschitz continuity of the Hessian gives
$$
\begin{aligned}
\|\nabla f(x_{k + 1})\| &= \|\nabla f(x_{k + 1}) - \nabla f(x_k) - \nabla^2 f(x_k)(x_{k + 1} - x_k)\| \\
&= \left\|\int_0^1[\nabla^2 f(x_k + t(x_{k + 1} - x_k)) - \nabla^2 f(x_k)](x_{k + 1} - x_k)\,dt\right\| \\
&\leq \int_0^1\|\nabla^2 f(x_k + t(x_{k + 1} - x_k)) - \nabla^2 f(x_k)\|\|x_{k + 1} - x_k\|\,dt \\
&\leq L\|x_{k + 1} - x_k\|^2\int_0^1 t\,dt \\
&= \frac{L}{2}\|\nabla^2 f(x_k)^{-1}\nabla f(x_k)\|^2 \\
&\leq \frac{L}{2}\|\nabla^2 f(x_k)^{-1}\|^2\|\nabla f(x_k)\|^2 \\
&\leq \frac{2L}{m^2}\|\nabla f(x_k)\|^2.
\end{aligned}
$$

::: definition:Damped Newton Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $\rho \in (0, 1)$, and $c_1 \in \left(0, \frac{1}{2}\right)$. Assume $f \in \mathcal{C}^2$. The damped Newton method takes $x_{k + 1} = x_k - \alpha_k\nabla^2 f(x_k)^{-1}\nabla f(x_k)$ if $\nabla f(x_k) \neq 0$ and $\nabla^2 f(x_k) \succ 0$, where $\alpha_k$ is chosen by [[Sufficient Descent#^armijo-line-search|Definition 11 (Armijo Line Search)]] along $-\nabla^2 f(x_k)^{-1}\nabla f(x_k)$ with parameters $\bar{\alpha} = 1$, $\rho$, and $c_1$. Otherwise, it stops at $x_k$.
:::

::: definition:Line-Search Newton Method with Hessian Modification
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $\delta > 0$, and $0 < c_1 < c_2 < 1$. Assume $f \in \mathcal{C}^2$. Set $B_k = \nabla^2 f(x_k)$ if $\nabla^2 f(x_k) \succeq \delta I$, and otherwise any symmetric $B_k \in \mathbb{R}^{n, n}$ with $B_k \succeq \delta I$. The line-search Newton method with Hessian modification takes $x_{k + 1} = x_k - \alpha_kB_k^{-1}\nabla f(x_k)$ if $\nabla f(x_k) \neq 0$, where $\alpha_k$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] along $-B_k^{-1}\nabla f(x_k)$ with constants $c_1, c_2$. Otherwise, it stops at $x_k$.
:::
