::: definition:Newton's Method
Let $f : \mathbb{R}^n \to \mathbb{R}$ and $x_0 \in \mathbb{R}^n$. Assume $f \in \mathcal{C}^2$. Newton's method takes $x_{k + 1} = x_k - \nabla^2 f(x_k)^{-1}\nabla f(x_k)$.
::: ^newtons-method

::: theorem:Local Quadratic Convergence of Newton's Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x^*, x_0 \in \mathbb{R}^n$. Assume $f \in \mathcal{C}^2$, its Hessian is Lipschitz continuous with constant $L$, $\nabla f(x^*) = 0$, and $\nabla^2 f(x^*) \succeq mI$. Set $\{x_k\}$ as the iterates of Newton's method. If $\|x_0 - x^*\| \leq \frac{m}{2L}$, then $\|x_{k + 1} - x^*\| \leq \frac{L}{m}\|x_k - x^*\|^2$ and $\|\nabla f(x_{k + 1})\| \leq \frac{2L}{m^2}\|\nabla f(x_k)\|^2$ for any integer $k \geq 0$.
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
&\leq \frac{L}{m}\|x_k - x^*\|^2\\
&\leq \frac{m}{2L},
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
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $\delta > 0$, and $0 < c_1 < c_2 < 1$. Assume $f \in \mathcal{C}^2$. Set $A_k = \nabla^2 f(x_k)$ if $\nabla^2 f(x_k) \succeq \delta I$, and otherwise any symmetric $A_k \in \mathbb{R}^{n, n}$ with $A_k \succeq \delta I$. The line-search Newton method with Hessian modification takes $x_{k + 1} = x_k - \alpha_kA_k^{-1}\nabla f(x_k)$ if $\nabla f(x_k) \neq 0$, where $\alpha_k$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] along $-A_k^{-1}\nabla f(x_k)$ with constants $c_1, c_2$. Otherwise, it stops at $x_k$.
:::

::: theorem:Dennis–Moré Condition
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x^*, x_0 \in \mathbb{R}^n$, and $A_k \in \mathbb{R}^{n, n}$ for $k \geq 0$. Assume $f \in \mathcal{C}^2$, $\nabla f(x^*) = 0$, $\nabla^2 f(x^*) \succ 0$, every $A_k$ is nonsingular, $x_{k + 1} = x_k - A_k^{-1}\nabla f(x_k)$, $x_k \to x^*$, and $x_k \neq x^*$ for any $k$. $\underset{k \to \infty}{\lim}\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|} = 0$ iff $\underset{k \to \infty}{\lim}\frac{\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|}{\|x_{k + 1} - x_k\|} = 0$.
:::

*Proof.*
Since $A_k(x_{k + 1} - x_k) = -\nabla f(x_k)$ and $\nabla f(x^*) = 0$, Taylor's theorem gives
$$
\begin{aligned}
\|x_{k + 1} - x^*\| &= \|\nabla^2 f(x_k)^{-1}[\nabla^2 f(x_k)(x_k - x^*) + \nabla^2 f(x_k)(x_{k + 1} - x_k)]\| \\
&= \|\nabla^2 f(x_k)^{-1}[\nabla^2 f(x_k)(x_k - x^*) + A_k(x_{k + 1} - x_k) - (A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)]\| \\
&= \|\nabla^2 f(x_k)^{-1}[\nabla^2 f(x_k)(x_k - x^*) - (\nabla f(x_k) - \nabla f(x^*)) - (A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)]\| \\
&\leq \|\nabla^2 f(x_k)^{-1}\|\left(\|\nabla^2 f(x_k)(x_k - x^*) - (\nabla f(x_k) - \nabla f(x^*))\| + \|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|\right) \\
&= \|\nabla^2 f(x_k)^{-1}\|\left(\left\|\int_0^1[\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))](x_k - x^*)\,dt\right\| + \|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|\right) \\
&\leq \|\nabla^2 f(x_k)^{-1}\|\left(\int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\,dt\,\|x_k - x^*\| + \|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|\right).
\end{aligned}
$$
Dividing by $\|x_k - x^*\|$ and using $\|x_{k + 1} - x_k\| \leq \|x_{k + 1} - x^*\| + \|x_k - x^*\|$ gives
$$
\begin{aligned}
\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|} &\leq \|\nabla^2 f(x_k)^{-1}\|\left(\int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\,dt + \frac{\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|}{\|x_k - x^*\|}\right) \\
&\leq \|\nabla^2 f(x_k)^{-1}\|\left(\int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\,dt + \frac{\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|}{\|x_{k + 1} - x_k\|}\left(\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|} + 1\right)\right).
\end{aligned}
$$
Since $\nabla^2 f$ is continuous, $\nabla^2 f(x^*) \succ 0$, and $x_k \to x^*$, $\|\nabla^2 f(x_k)^{-1}\|$ is bounded and the integral tends to $0$. The second limit makes $\frac{\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|}{\|x_{k + 1} - x_k\|}$ tend to $0$.
Conversely, Taylor's theorem gives
$$
\begin{aligned}
\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\| &= \|-\nabla f(x_k) - \nabla^2 f(x_k)(x_{k + 1} - x_k)\| \\
&= \|\nabla^2 f(x_k)(x_k - x^*) - (\nabla f(x_k) - \nabla f(x^*)) - \nabla^2 f(x_k)(x_{k + 1} - x^*)\| \\
&\leq \left\|\int_0^1[\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))](x_k - x^*)\,dt\right\| + \|\nabla^2 f(x_k)\|\|x_{k + 1} - x^*\| \\
&\leq \int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\,dt\,\|x_k - x^*\| + \|\nabla^2 f(x_k)\|\|x_{k + 1} - x^*\|.
\end{aligned}
$$
Using $\|x_{k + 1} - x_k\| \geq \|x_k - x^*\| - \|x_{k + 1} - x^*\|$ and dividing both sides by $\|x_{k + 1} - x_k\|$ gives
$$
\frac{\|(A_k - \nabla^2 f(x_k))(x_{k + 1} - x_k)\|}{\|x_{k + 1} - x_k\|} \leq \frac{\int_0^1\|\nabla^2 f(x_k) - \nabla^2 f(x_k + t(x^* - x_k))\|\,dt + \|\nabla^2 f(x_k)\|\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|}}{1 - \frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|}}.
$$
The integral tends to $0$, $\|\nabla^2 f(x_k)\|$ is bounded, and $\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|}$ tends to $0$.

::: definition:Quasi-Newton Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, and $A_0 \in \mathbb{R}^{n, n}$. Assume $f \in \mathcal{C}^1$ and $A_0$ is symmetric and nonsingular. A quasi-Newton method takes $x_{k + 1} = x_k - \alpha_kA_k^{-1}\nabla f(x_k)$ with a steplength $\alpha_k > 0$, sets $s_k = x_{k + 1} - x_k$ and $y_k = \nabla f(x_{k + 1}) - \nabla f(x_k)$, and chooses a symmetric nonsingular $A_{k + 1} \in \mathbb{R}^{n, n}$ satisfying the secant equation $A_{k + 1}s_k = y_k$.
::: ^quasi-newton-method

::: definition:Davidon–Fletcher–Powell Update
Let $A_k$, $s_k$, and $y_k$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $A_k \succ 0$ and $s_k^Ty_k > 0$. The DFP update sets
$$
A_{k + 1}^{-1} = A_k^{-1} - \frac{A_k^{-1}y_ky_k^TA_k^{-1}}{y_k^TA_k^{-1}y_k} + \frac{s_ks_k^T}{s_k^Ty_k}.
$$
::: ^dfp-update

::: proposition
Let $A_k, W \in \mathbb{R}^{n, n}$ and $s_k, y_k \in \mathbb{R}^n$. Assume $A_k$ and $W$ are symmetric, $A_k \succ 0$, $W \succ 0$, $Wy_k = s_k$, and $s_k^Ty_k > 0$. Set $\rho_k = \frac{1}{s_k^Ty_k}$. The unique solution of
$$
\underset{X \in \mathbb{R}^{n, n}}{\min}\|W^{1/2}(X - A_k)W^{1/2}\|_F \quad \text{s.t.} \quad X = X^T,\ Xs_k = y_k
$$
is
$$
A_{k + 1} = (I - \rho_ky_ks_k^T)A_k(I - \rho_ks_ky_k^T) + \rho_ky_ky_k^T,
$$
and $A_{k + 1}^{-1}$ is given by [[#^dfp-update|Definition 7 (Davidon–Fletcher–Powell Update)]].
::: ^dfp-least-change

*Proof.*
On symmetric matrices, the objective is strongly convex and the constraint is linear, so the minimizer is the unique KKT point of
$$
\mathcal{L}(X, \lambda) = \frac{1}{2}\|W^{1/2}(X - A_k)W^{1/2}\|_F^2 - \langle\lambda s_k^T, X\rangle_F + \lambda^Ty_k.
$$
The gradient of $\mathcal{L}$ in $X$ over symmetric matrices is the symmetric part of $W(X - A_k)W - \lambda s_k^T$, so stationarity and $W^{-1}s_k = y_k$ give
$$
W(X - A_k)W = \frac{1}{2}(\lambda s_k^T + s_k\lambda^T) \implies X = A_k + \mu y_k^T + y_k\mu^T \text{ with } \mu = \frac{1}{2}W^{-1}\lambda.
$$
Substituting into $Xs_k = y_k$ and multiplying by $s_k^T$ gives
$$
\begin{aligned}
y_k &= A_ks_k + (s_k^Ty_k)\mu + (\mu^Ts_k)y_k, \\
s_k^Ty_k &= s_k^TA_ks_k + 2(s_k^Ty_k)(\mu^Ts_k) \implies \mu^Ts_k = \frac{1}{2}(1 - \rho_ks_k^TA_ks_k), \\
\mu &= \rho_k(y_k - A_ks_k) - \rho_k(\mu^Ts_k)y_k = \rho_k(y_k - A_ks_k) - \frac{1}{2}\rho_k(1 - \rho_ks_k^TA_ks_k)y_k.
\end{aligned}
$$
Hence
$$
\begin{aligned}
X &= A_k + \rho_k(y_k - A_ks_k)y_k^T + \rho_ky_k(y_k - A_ks_k)^T - \rho_k(1 - \rho_ks_k^TA_ks_k)y_ky_k^T \\
&= A_k - \rho_kA_ks_ky_k^T - \rho_ky_ks_k^TA_k + (\rho_k + \rho_k^2s_k^TA_ks_k)y_ky_k^T \\
&= (I - \rho_ky_ks_k^T)A_k(I - \rho_ks_ky_k^T) + \rho_ky_ky_k^T.
\end{aligned}
$$
The second line is $A_{k + 1} = A_k + UCU^T$ with
$$
U = \begin{bmatrix} A_ks_k & y_k \end{bmatrix}, \qquad C = \begin{bmatrix} 0 & -\rho_k \\ -\rho_k & \rho_k + \rho_k^2s_k^TA_ks_k \end{bmatrix}.
$$
Since $C^{-1} = \begin{bmatrix} -s_k^Ty_k - s_k^TA_ks_k & -s_k^Ty_k \\ -s_k^Ty_k & 0 \end{bmatrix}$ and $U^TA_k^{-1}U = \begin{bmatrix} s_k^TA_ks_k & s_k^Ty_k \\ s_k^Ty_k & y_k^TA_k^{-1}y_k \end{bmatrix}$,
$$
C^{-1} + U^TA_k^{-1}U = \begin{bmatrix} -s_k^Ty_k & 0 \\ 0 & y_k^TA_k^{-1}y_k \end{bmatrix},
$$
which is nonsingular since $s_k^Ty_k > 0$ and $A_k^{-1} \succ 0$. By the Sherman–Morrison–Woodbury formula,
$$
\begin{aligned}
A_{k + 1}^{-1} &= A_k^{-1} - A_k^{-1}U(C^{-1} + U^TA_k^{-1}U)^{-1}U^TA_k^{-1} \\
&= A_k^{-1} - \begin{bmatrix} s_k & A_k^{-1}y_k \end{bmatrix}\begin{bmatrix} -\rho_k & 0 \\ 0 & \frac{1}{y_k^TA_k^{-1}y_k} \end{bmatrix}\begin{bmatrix} s_k^T \\ y_k^TA_k^{-1} \end{bmatrix} \\
&= A_k^{-1} - \frac{A_k^{-1}y_ky_k^TA_k^{-1}}{y_k^TA_k^{-1}y_k} + \frac{s_ks_k^T}{s_k^Ty_k}.
\end{aligned}
$$

::: definition:Broyden–Fletcher–Goldfarb–Shanno Update
Let $A_k$, $s_k$, and $y_k$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $A_k \succ 0$ and $s_k^Ty_k > 0$. Set $\rho_k = \frac{1}{s_k^Ty_k}$. The BFGS update sets
$$
A_{k + 1}^{-1} = (I - \rho_ks_ky_k^T)A_k^{-1}(I - \rho_ky_ks_k^T) + \rho_ks_ks_k^T.
$$
::: ^bfgs-update
::: note
Interchanging $A_k$ with $A_k^{-1}$ and $s_k$ with $y_k$ in [[#^dfp-least-change|Proposition 8]], $A_{k + 1}^{-1}$ solves $\underset{X \in \mathbb{R}^{n, n}}{\min}\|W^{1/2}(X - A_k^{-1})W^{1/2}\|_F$ s.t. $X = X^T$ and $Xy_k = s_k$ with $Ws_k = y_k$, and $A_{k + 1} = A_k - \frac{A_ks_ks_k^TA_k}{s_k^TA_ks_k} + \frac{y_ky_k^T}{s_k^Ty_k}$, which BFGS does not use.
:::

::: proposition
Let $A_k \in \mathbb{R}^{n, n}$ and $s_k, y_k \in \mathbb{R}^n$. Assume $A_k$ is symmetric, $A_k \succ 0$, and $s_k^Ty_k > 0$. If $A_{k + 1}^{-1}$ is given by [[#^dfp-update|Definition 7 (Davidon–Fletcher–Powell Update)]] or [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]], then $A_{k + 1} \succ 0$ and $A_{k + 1}^{-1} \succ 0$.
:::

*Proof.*
Set $\rho_k = \frac{1}{s_k^Ty_k}$. For the DFP update, [[#^dfp-least-change|Proposition 8]] gives $A_{k + 1} = (I - \rho_ky_ks_k^T)A_k(I - \rho_ks_ky_k^T) + \rho_ky_ky_k^T$, so for any $u \in \mathbb{R}^n$,
$$
\begin{aligned}
u^TA_{k + 1}u &= (u - \rho_k(y_k^Tu)s_k)^TA_k(u - \rho_k(y_k^Tu)s_k) + \rho_k(y_k^Tu)^2 \\
&\geq \lambda_{\min}(A_k)\|u - \rho_k(y_k^Tu)s_k\|^2 + \rho_k(y_k^Tu)^2.
\end{aligned}
$$
The right side is $0$ only if $y_k^Tu = 0$ and $u - \rho_k(y_k^Tu)s_k = 0$, i.e., $u = 0$. Thus $A_{k + 1} \succ 0$, so $A_{k + 1}^{-1} \succ 0$. For the BFGS update, the same argument with $A_k^{-1} \succ 0$ in place of $A_k$ and $s_k$, $y_k$ interchanged gives $A_{k + 1}^{-1} \succ 0$, so $A_{k + 1} \succ 0$.

TODO：proof
::: theorem:Global Convergence of BFGS
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $A_0 \in \mathbb{R}^{n, n}$, $0 < c_1 < c_2 < 1$, and $0 < m \leq L$. Assume $f \in \mathcal{C}^2$, the sublevel set $\{x : f(x) \leq f(x_0)\}$ is convex, $mI \preceq \nabla^2 f(x) \preceq LI$ for any $x$ in this set, and $A_0$ is symmetric and $A_0 \succ 0$. Set $x_{k + 1} = x_k - \alpha_kA_k^{-1}\nabla f(x_k)$, where $A_k^{-1}$ follows [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]] and $\alpha_k$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_1, c_2$. $\{x_k\}$ converges to the unique minimizer $x^*$ of $f$ in this set, and $\sum_{k = 0}^{\infty}\|x_k - x^*\| < \infty$.
:::

TODO：proof
::: theorem:Local Superlinear Convergence of BFGS
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x^*, x_0 \in \mathbb{R}^n$, $A_0 \in \mathbb{R}^{n, n}$, $c_1 \in \left(0, \frac{1}{2}\right)$, and $c_2 \in (c_1, 1)$. Assume $f \in \mathcal{C}^2$, $\nabla f(x^*) = 0$, $\nabla^2 f(x^*) \succ 0$, there exist $L > 0$ and a neighborhood $U$ of $x^*$ s.t. $\|\nabla^2 f(x) - \nabla^2 f(x^*)\| \leq L\|x - x^*\|$ for any $x \in U$, and $A_0$ is symmetric and $A_0 \succ 0$. Set $x_{k + 1} = x_k - \alpha_kA_k^{-1}\nabla f(x_k)$, where $A_k^{-1}$ follows [[#^bfgs-update|Definition 9 (Broyden–Fletcher–Goldfarb–Shanno Update)]] and $\alpha_k$ satisfies [[Sufficient Descent#^weak-wolfe-conditions|Definition 13 (Weak Wolfe Conditions)]] with constants $c_1, c_2$ and equals $1$ whenever $1$ satisfies them. If $x_k \to x^*$ and $\sum_{k = 0}^{\infty}\|x_k - x^*\| < \infty$, then $\underset{k \to \infty}{\lim}\frac{\|x_{k + 1} - x^*\|}{\|x_k - x^*\|} = 0$.
:::

::: definition:Symmetric Rank-One Update
Let $A_k$, $s_k$, and $y_k$ be as in [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]]. Assume $s_k^T(y_k - A_ks_k) \neq 0$ and $y_k^T(s_k - A_k^{-1}y_k) \neq 0$. The SR1 update sets
$$
A_{k + 1}^{-1} = A_k^{-1} + \frac{(s_k - A_k^{-1}y_k)(s_k - A_k^{-1}y_k)^T}{y_k^T(s_k - A_k^{-1}y_k)}.
$$
::: ^sr1-update

::: proposition
Let $A_k \in \mathbb{R}^{n, n}$ and $s_k, y_k \in \mathbb{R}^n$. Assume $A_k$ is symmetric and nonsingular and $s_k^T(y_k - A_ks_k) \neq 0$. Set
$$
A_{k + 1} = A_k + \frac{(y_k - A_ks_k)(y_k - A_ks_k)^T}{s_k^T(y_k - A_ks_k)}.
$$
For any $a \in \mathbb{R}$ and $v \in \mathbb{R}^n$, $(A_k + avv^T)s_k = y_k$ iff $A_k + avv^T = A_{k + 1}$. If $y_k^T(s_k - A_k^{-1}y_k) \neq 0$, then $A_{k + 1}^{-1}$ is given by [[#^sr1-update|Definition 13 (Symmetric Rank-One Update)]].
::: ^sr1-rank-one

*Proof.*
Since $y_k - A_ks_k \neq 0$,
$$
\begin{aligned}
(A_k + avv^T)s_k = y_k &\iff a(v^Ts_k)v = y_k - A_ks_k \\
&\iff v = \delta(y_k - A_ks_k) \text{ for some } \delta \in \mathbb{R} \text{ with } a\delta^2s_k^T(y_k - A_ks_k) = 1 \\
&\iff avv^T = \frac{(y_k - A_ks_k)(y_k - A_ks_k)^T}{s_k^T(y_k - A_ks_k)}.
\end{aligned}
$$
For the inverse,
$$
\begin{aligned}
s_k^T(y_k - A_ks_k) + (y_k - A_ks_k)^TA_k^{-1}(y_k - A_ks_k) &= s_k^Ty_k - s_k^TA_ks_k + y_k^TA_k^{-1}y_k - 2s_k^Ty_k + s_k^TA_ks_k \\
&= -y_k^T(s_k - A_k^{-1}y_k),
\end{aligned}
$$
which is nonzero, and $A_k^{-1}(y_k - A_ks_k) = -(s_k - A_k^{-1}y_k)$. By the Sherman–Morrison formula,
$$
\begin{aligned}
A_{k + 1}^{-1} &= A_k^{-1} - \frac{A_k^{-1}(y_k - A_ks_k)(y_k - A_ks_k)^TA_k^{-1}}{s_k^T(y_k - A_ks_k) + (y_k - A_ks_k)^TA_k^{-1}(y_k - A_ks_k)} \\
&= A_k^{-1} + \frac{(s_k - A_k^{-1}y_k)(s_k - A_k^{-1}y_k)^T}{y_k^T(s_k - A_k^{-1}y_k)}.
\end{aligned}
$$

TODO：proof
::: theorem:Convergence of SR1 Hessian Approximations
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x^* \in \mathbb{R}^n$, $\{x_k\}$ be a sequence in $\mathbb{R}^n$, $A_0 \in \mathbb{R}^{n, n}$, and $\eta \in (0, 1)$. Assume $f \in \mathcal{C}^2$, $\nabla^2 f$ is bounded and Lipschitz continuous on a neighborhood of $x^*$, $x_k \to x^*$, and $A_0$ is symmetric. Set $s_k = x_{k + 1} - x_k$, $y_k = \nabla f(x_{k + 1}) - \nabla f(x_k)$, and $A_{k + 1}$ as in [[#^sr1-rank-one|Proposition 14]]. If $|s_k^T(y_k - A_ks_k)| \geq \eta\|s_k\|\|y_k - A_ks_k\|$ for any $k$ and the steps $\{s_k\}$ are uniformly linearly independent, then $\underset{k \to \infty}{\lim}A_k = \nabla^2 f(x^*)$.
:::

::: definition:Limited-Memory BFGS Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, and $\ell \geq 1$ be an integer. Assume $f \in \mathcal{C}^1$. Set $j = \max\{0, k - \ell\}$, $\rho_i = \frac{1}{s_i^Ty_i}$, and a symmetric $D_k \in \mathbb{R}^{n, n}$ with $D_k \succ 0$. The L-BFGS method is [[#^quasi-newton-method|Definition 6 (Quasi-Newton Method)]] with
$$
A_k^{-1} = (I - \rho_{k - 1}s_{k - 1}y_{k - 1}^T)\Big[\cdots\big[(I - \rho_js_jy_j^T)D_k(I - \rho_jy_js_j^T) + \rho_js_js_j^T\big]\cdots\Big](I - \rho_{k - 1}y_{k - 1}s_{k - 1}^T) + \rho_{k - 1}s_{k - 1}s_{k - 1}^T.
$$
::: ^l-bfgs

::: note
Computing $A_k^{-1}\nabla f(x_k)$ in [[#^l-bfgs|Definition 16 (Limited-Memory BFGS Method)]] uses at most $4\ell n + \operatorname{nnz}(D_k)$ multiplications.
:::

::: note
If every $\alpha_k$ is chosen by exact line search, $\ell = 1$, and $D_k = I$, then [[#^l-bfgs|Definition 16 (Limited-Memory BFGS Method)]] coincides with [[Conjugate Gradient Method#^nonlinear-cg|Definition 12 (Nonlinear Conjugate Gradient Method)]] with $\beta_{k + 1} = \frac{\nabla f(x_{k + 1})^Ty_k}{p_k^Ty_k}$.
:::
