::: definition:Quadratic Model
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_k \in \mathbb{R}^n$, and $A_k \in \mathbb{R}^{n, n}$. Assume $f \in \mathcal{C}^1$ and $A_k$ is symmetric. The quadratic model of $f$ at $x_k$ is $m_k(p) = f(x_k) + \nabla f(x_k)^Tp + \frac{1}{2}p^TA_kp$ for $p \in \mathbb{R}^n$.
::: ^quadratic-model

::: definition:Trust-Region Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $\widehat{\Delta} > 0$, $\Delta_0 \in (0, \widehat{\Delta})$, and $\eta \in \left(0, \frac{1}{4}\right)$. Assume $f \in \mathcal{C}^1$. Set $m_k$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]] of $f$ at $x_k$ with a symmetric $A_k$, $p_k$ as an approximate solution of the trust-region subproblem $\underset{\|p\| \leq \Delta_k}{\min}m_k(p)$ with $\|p_k\| \leq \Delta_k$ and $m_k(0) - m_k(p_k) > 0$, and $\rho_k = \frac{f(x_k) - f(x_k + p_k)}{m_k(0) - m_k(p_k)}$. The trust-region method takes
$$
\Delta_{k + 1} = \begin{cases} \frac{1}{4}\Delta_k, & \rho_k < \frac{1}{4}, \\ \min\{2\Delta_k, \widehat{\Delta}\}, & \rho_k > \frac{3}{4} \text{ and } \|p_k\| \geq \frac{4}{5}\Delta_k, \\ \Delta_k, & \text{otherwise}, \end{cases} \qquad x_{k + 1} = \begin{cases} x_k + p_k, & \rho_k > \eta, \\ x_k, & \rho_k \leq \eta \end{cases}
$$
if $\nabla f(x_k) \neq 0$. Otherwise, it stops at $x_k$.
::: ^trust-region-method

::: definition:Cauchy Point
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_k \in \mathbb{R}^n$, $A_k \in \mathbb{R}^{n, n}$, and $\Delta_k > 0$. Assume $f \in \mathcal{C}^1$, $A_k$ is symmetric, and $\nabla f(x_k) \neq 0$. Set $m_k$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]]. The Cauchy point is $\bar{p}_k = -\alpha_k\frac{\nabla f(x_k)}{\|\nabla f(x_k)\|}$, where $\alpha_k \in \underset{0 \leq \alpha \leq \Delta_k}{\arg\min}\,m_k\left(-\alpha\frac{\nabla f(x_k)}{\|\nabla f(x_k)\|}\right)$ is
$$
\alpha_k = \begin{cases} \Delta_k, & \nabla f(x_k)^TA_k\nabla f(x_k) \leq 0, \\ \min\left\{\Delta_k, \frac{\|\nabla f(x_k)\|^3}{\nabla f(x_k)^TA_k\nabla f(x_k)}\right\}, & \nabla f(x_k)^TA_k\nabla f(x_k) > 0. \end{cases}
$$
::: ^cauchy-point

::: lemma
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_k, p_k \in \mathbb{R}^n$, $A_k \in \mathbb{R}^{n, n}$, $\Delta_k > 0$, and $c \in (0, 1]$. Assume $f \in \mathcal{C}^1$, $A_k$ is symmetric, and $\nabla f(x_k) \neq 0$. Set $m_k$ as the [[#^quadratic-model|Definition 1 (Quadratic Model)]] and $\bar{p}_k$ as the [[#^cauchy-point|Definition 3 (Cauchy Point)]]. If $\|p_k\| \leq \Delta_k$ and $m_k(0) - m_k(p_k) \geq c[m_k(0) - m_k(\bar{p}_k)]$, then $m_k(0) - m_k(p_k) \geq \frac{c}{2}\|\nabla f(x_k)\|\min\left\{\Delta_k, \frac{\|\nabla f(x_k)\|}{\|A_k\|}\right\}$.
::: ^cauchy-decrease

*Proof.*
Set $\alpha = \min\left\{\Delta_k, \frac{\|\nabla f(x_k)\|}{\|A_k\|}\right\}$. Since $\alpha \leq \Delta_k$, $\bar{p}_k$ minimizes $m_k$ along $-\nabla f(x_k)$ within the ball, and $\alpha\|A_k\| \leq \|\nabla f(x_k)\|$,
$$
\begin{aligned}
m_k(0) - m_k(\bar{p}_k) &\geq m_k(0) - m_k\left(-\alpha\frac{\nabla f(x_k)}{\|\nabla f(x_k)\|}\right) \\
&= \alpha\|\nabla f(x_k)\| - \frac{\alpha^2}{2}\frac{\nabla f(x_k)^TA_k\nabla f(x_k)}{\|\nabla f(x_k)\|^2} \\
&\geq \alpha\|\nabla f(x_k)\| - \frac{\alpha^2}{2}\|A_k\| \\
&\geq \frac{\alpha}{2}\|\nabla f(x_k)\|.
\end{aligned}
$$
Multiplying by $c$ and using $m_k(0) - m_k(p_k) \geq c[m_k(0) - m_k(\bar{p}_k)]$ gives the bound.

::: definition:Dogleg Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_k \in \mathbb{R}^n$, $A_k \in \mathbb{R}^{n, n}$, and $\Delta_k > 0$. Assume $f \in \mathcal{C}^1$, $A_k$ is symmetric, $A_k \succ 0$, and $\nabla f(x_k) \neq 0$. Set $u_k = -\frac{\nabla f(x_k)^T\nabla f(x_k)}{\nabla f(x_k)^TA_k\nabla f(x_k)}\nabla f(x_k)$ and $v_k = -A_k^{-1}\nabla f(x_k)$. The dogleg method chooses $p_k = v_k$ if $\|v_k\| \leq \Delta_k$, and otherwise the point where the polygonal path from $0$ through $u_k$ to $v_k$ meets $\|p\| = \Delta_k$.
:::

::: definition:Truncated Conjugate Gradient Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_k \in \mathbb{R}^n$, $A_k \in \mathbb{R}^{n, n}$, and $\Delta_k > 0$. Assume $f \in \mathcal{C}^1$ and $A_k$ is symmetric. The truncated conjugate gradient method applies [[Conjugate Gradient Method#^conjugate-gradient-method|Definition 7 (Conjugate Gradient Method)]] to $A_kp = -\nabla f(x_k)$ from $0$ until the residual is small, a search direction $d$ has $d^TA_kd \leq 0$, or the next iterate leaves $\|p\| \leq \Delta_k$. In the last two cases, it returns the point where the current search ray meets $\|p\| = \Delta_k$.
:::

::: theorem:Global Convergence of Trust-Region Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, $\widehat{\Delta} > 0$, $\Delta_0 \in (0, \widehat{\Delta})$, $\eta \in \left(0, \frac{1}{4}\right)$, $c \in (0, 1]$, and $L, \beta > 0$. Assume $f \in \mathcal{C}^1$, $f$ is bounded below on $\{x : f(x) \leq f(x_0)\}$, $\nabla f$ is Lipschitz continuous with constant $L$ on an open set containing every point within distance $\widehat{\Delta}$ of this set, and $\|A_k\| \leq \beta$ for any $k$. Set $\{x_k\}$ as the iterates of [[#^trust-region-method|Definition 2 (Trust-Region Method)]] with $m_k(0) - m_k(p_k) \geq c[m_k(0) - m_k(\bar{p}_k)]$ for any $k$, where $\bar{p}_k$ is the [[#^cauchy-point|Definition 3 (Cauchy Point)]]. Either the method stops at $x_k$ with $\nabla f(x_k) = 0$, or $\underset{k \to \infty}{\lim}\|\nabla f(x_k)\| = 0$.
:::

*Proof.*
Assume the method does not stop. Each accepted step has $\rho_k > \eta > 0$, so $f(x_{k + 1}) < f(x_k)$, and every $x_k$ lies in $\{x : f(x) \leq f(x_0)\}$. Taylor's theorem gives
$$
\begin{aligned}
|f(x_k + p_k) - m_k(p_k)| &= \left|\int_0^1[\nabla f(x_k + tp_k) - \nabla f(x_k)]^Tp_k\,dt - \frac{1}{2}p_k^TA_kp_k\right| \\
&\leq \int_0^1Lt\|p_k\|^2\,dt + \frac{\beta}{2}\|p_k\|^2 \\
&\leq \frac{L + \beta}{2}\Delta_k^2.
\end{aligned}
$$
Let $\varepsilon > 0$. If $\|\nabla f(x_k)\| \geq \varepsilon$, [[#^cauchy-decrease|Lemma 4]] and $\|A_k\| \leq \beta$ give
$$
m_k(0) - m_k(p_k) \geq \frac{c}{2}\varepsilon\min\left\{\Delta_k, \frac{\varepsilon}{\beta}\right\}.
$$
If moreover $\Delta_k \leq \frac{\varepsilon}{\beta}$, then $m_k(0) - m_k(p_k) \geq \frac{c}{2}\varepsilon\Delta_k$ and
$$
|1 - \rho_k| = \frac{|f(x_k + p_k) - m_k(p_k)|}{m_k(0) - m_k(p_k)} \leq \frac{L + \beta}{c\varepsilon}\Delta_k.
$$
First suppose $\|\nabla f(x_k)\| \geq \varepsilon$ for any $k$, and set $\delta = \min\left\{\frac{\varepsilon}{\beta}, \frac{c\varepsilon}{4(L + \beta)}\right\}$. If $\Delta_k \leq \delta$, then $\rho_k \geq \frac{3}{4}$, so $\Delta_{k + 1} \geq \Delta_k$. If $\Delta_k > \delta$, then $\Delta_{k + 1} \geq \frac{1}{4}\Delta_k > \frac{\delta}{4}$. By induction, $\Delta_k \geq \min\left\{\Delta_0, \frac{\delta}{4}\right\}$ for any $k$. The radius shrinks exactly when $\rho_k < \frac{1}{4}$, so $\rho_k \geq \frac{1}{4} > \eta$ for infinitely many $k$, and each such step is accepted with
$$
f(x_k) - f(x_{k + 1}) \geq \eta[m_k(0) - m_k(p_k)] \geq \frac{\eta c}{2}\varepsilon\min\left\{\Delta_0, \frac{\delta}{4}, \frac{\varepsilon}{\beta}\right\} > 0.
$$
This contradicts that $f$ is bounded below, so $\underset{k \to \infty}{\liminf}\|\nabla f(x_k)\| = 0$.
Now suppose $\|\nabla f(x_k)\| \geq 2\varepsilon$ for infinitely many $k$. Let $l > k$ be the first index with $\|\nabla f(x_l)\| < \varepsilon$. Then $\|\nabla f(x_i)\| \geq \varepsilon$ for $k \leq i < l$, and with $\mathcal{A}$ the set of accepted steps $i \in [k, l)$,
$$
\varepsilon \leq \|\nabla f(x_k)\| - \|\nabla f(x_l)\| \leq L\|x_k - x_l\| \leq L\sum_{i \in \mathcal{A}}\|p_i\| \leq L\sum_{i \in \mathcal{A}}\Delta_i.
$$
Summing the decrease over $\mathcal{A}$ gives
$$
f(x_k) - f(x_l) \geq \frac{\eta c}{2}\varepsilon\sum_{i \in \mathcal{A}}\min\left\{\Delta_i, \frac{\varepsilon}{\beta}\right\} \geq \frac{\eta c}{2}\varepsilon\min\left\{\frac{\varepsilon}{L}, \frac{\varepsilon}{\beta}\right\},
$$
since either some $\Delta_i > \frac{\varepsilon}{\beta}$ or $\sum_{i \in \mathcal{A}}\Delta_i \geq \frac{\varepsilon}{L}$. But $\{f(x_k)\}$ is nonincreasing and bounded below, so it converges and $f(x_k) - f(x_l) \to 0$ along these $k$, a contradiction. Since $\varepsilon$ is arbitrary, $\underset{k \to \infty}{\lim}\|\nabla f(x_k)\| = 0$.

::: definition:Trust-Region Newton Method
Let $f : \mathbb{R}^n \to \mathbb{R}$, $x_0 \in \mathbb{R}^n$, and $\bar{c} \in (0, 1]$. Assume $f \in \mathcal{C}^2$. The trust-region Newton method is [[#^trust-region-method|Definition 2 (Trust-Region Method)]] with $A_k = \nabla^2 f(x_k)$ and $m_k(0) - m_k(p_k) \geq \bar{c}\left[m_k(0) - \underset{\|p\| \leq \Delta_k}{\min}m_k(p)\right]$.
:::

::: note
Near a local minimizer $x^*$ with $\nabla^2 f(x^*) \succ 0$, $f(x_k + p_k) - m_k(p_k) = o(\|p_k\|^2)$ and $m_k(0) - m_k(p_k) \geq a\|p_k\|^2$ for some $a > 0$, so
$$
|1 - \rho_k| = \frac{|f(x_k + p_k) - m_k(p_k)|}{m_k(0) - m_k(p_k)} \leq \frac{|f(x_k + p_k) - m_k(p_k)|}{a\|p_k\|^2} \to 0.
$$
The radius then stops shrinking while the Newton step $-\nabla^2 f(x_k)^{-1}\nabla f(x_k) \to 0$, so the step eventually lies inside the ball and the method becomes [[Newton's Method#^newtons-method|Definition 1 (Newton's Method)]].
:::
