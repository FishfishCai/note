::: definition:Straight-through estimator
Let $f : \mathbb{R}^N \to \mathbb{R}$, $g : \mathbb{R}^N \times \Xi \to \mathbb{R}^N$, $\Delta_j > 0$ for $j \in \{1, \ldots, N\}$, $\eta > 0$, and $w_0 \in \mathbb{R}^N$. Assume $f$ is differentiable and $\mathbb{E}_\xi[g(z, \xi)] = \nabla f(z)$ for any $z \in \mathbb{R}^N$. Set the grid $\Lambda = \Delta_1\mathbb{Z} \times \cdots \times \Delta_N\mathbb{Z}$ and $\operatorname{rd}(x) = \lfloor x + \frac{1}{2}\rfloor$. The straight-through estimator generates the iterates $q_{t,j} = \Delta_j\operatorname{rd}\left(\frac{w_{t,j}}{\Delta_j}\right)$ and $w_{t + 1} = w_t - \eta g(q_t, \xi_t)$ with independent samples $\xi_t \in \Xi$.
::: ^ste

::: note
$\mathbb{P}$, $\mathbb{E}$, and a.s. below refer to the samples $\xi_0, \xi_1, \ldots$.
:::

::: definition:Coordinate slice
Let $\{w_t\}$ be the iterates of [[#^ste|Definition 1 (Straight-through estimator)]], $i \in \{1, \ldots, N\}$, and $0 < m \leq L$. Assume there exists $\tau : \Lambda \to \mathbb{R}$ s.t. $\tau(z)$ depends only on $z_j$ for $j \neq i$ and
$$
(\partial_i f(z) - m(z_i - \tau(z)))(\partial_i f(z) - L(z_i - \tau(z))) \leq 0
$$
for any $z \in \Lambda$. The coordinate slice is $f_t(v) = f(q_t + (v - q_{t,i})e_i)$, with $\Delta = \Delta_i$, $\tau_t = \tau(q_t)$, $g_t = g_i(q_t, \xi_t)$, $\varepsilon_t = g_t - \partial_i f(q_t)$, $\mathcal{G}_t = \sigma(\xi_0, \ldots, \xi_{t - 1})$, a random variable $\rho \in \{0, 1, \ldots\} \cup \{\infty\}$ with $\{\rho \leq t\} \in \mathcal{G}_t$ for any integer $t \geq 0$, $\mathcal{G}_\rho = \{A : A \cap \{\rho \leq t\} \in \mathcal{G}_t \text{ for any integer } t \geq 0\}$, a $\mathcal{G}_\rho$-measurable random variable $p \in \frac{\Delta}{2}\mathbb{Z}$, $y_t = w_{t,i} - p$, and $s_t = \operatorname{sgn}(q_{t,i} - p)$.
::: ^ste-slice

::: theorem:Threshold Confinement
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$ be as in [[#^ste-slice|Definition 2 (Coordinate slice)]], $d > 0$, and $D \geq 0$. Assume $\eta L \leq 1$, $p \in \Delta\mathbb{Z} + \frac{\Delta}{2}$, and a.s. $|\tau_t - p| \leq \frac{\Delta}{2} - d$ and $|\varepsilon_t| \leq D < md$ for any integer $t \geq \rho$. Set $T = \min\{t > \rho : s_t \neq s_\rho\}$. $|y_t| \leq \eta(L(\Delta - d) + D)$ for any integer $t \geq T$, and
$$
n \leq
\begin{cases}
\frac{|y_t|}{\eta(md - D)} + 1, & \rho \leq t < T, \\
\frac{L(\Delta - d) + D}{md - D} + 1, & t \geq T,
\end{cases}
$$
for any integers $t \geq \rho$ and $n \geq 1$ with $s_t = \cdots = s_{t + n - 1}$, a.s.
::: ^ste-threshold-confinement

*Proof.*
For $s_t = 1$, $y_t \geq 0$ and $q_{t,i} \geq p + \frac{\Delta}{2} > \tau_t$, so [[#^ste-slice|Definition 2 (Coordinate slice)]] gives
$$
\begin{aligned}
f_t'(q_{t,i}) &\leq L(q_{t,i} - \tau_t) \\
&= L\left(p + \frac{\Delta}{2} - \tau_t\right) + L\left(q_{t,i} - p - \frac{\Delta}{2}\right) \\
&\leq L(\Delta - d) + Ly_t, \\
f_t'(q_{t,i}) &\geq m(q_{t,i} - \tau_t) \\
&\geq m\left(p + \frac{\Delta}{2} - \tau_t\right) \\
&\geq md.
\end{aligned}
$$
With $|\varepsilon_t| \leq D$ and $\eta L \leq 1$, due to $y_{t + 1} = y_t - \eta f_t'(q_{t,i}) - \eta\varepsilon_t$,
$$
\begin{aligned}
y_{t + 1} &\leq y_t - \eta md + \eta D = y_t - \eta(md - D), \\
y_{t + 1} &\geq y_t - \eta Ly_t - \eta L(\Delta - d) - \eta D \geq -\eta(L(\Delta - d) + D).
\end{aligned}
$$
Similarly, for $s_t = -1$,
$$
\begin{aligned}
y_{t + 1} &\geq y_t + \eta(md - D), \\
y_{t + 1} &\leq \eta(L(\Delta - d) + D).
\end{aligned}
$$
Thus
$$
|y_{t + 1}| \leq
\begin{cases}
|y_t| - \eta(md - D), & s_t = s_{t + 1}, \\
\eta(L(\Delta - d) + D), & s_t \neq s_{t + 1}.
\end{cases}
$$

::: theorem:Threshold Excursions
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$ be as in [[#^ste-slice|Definition 2 (Coordinate slice)]], $d > 0$, $D > 0$, and $\delta > 0$. Assume $\eta L \leq 1$, $p \in \Delta\mathbb{Z} + \frac{\Delta}{2}$, and a.s. $|\tau_t - p| \leq \frac{\Delta}{2} - d$ and $|\varepsilon_t| \leq D$ for any integer $t \geq \rho$. Set $T = \min\{t > \rho : s_t \neq s_\rho\}$, $T_\delta = \min\{t \geq \rho : |y_t| \geq \delta\}$, and $N_\delta = \#\{t : \rho \leq t < T,\ |y_t| \geq \delta\}$. $\mathbb{E}[T - \rho \mid \mathcal{G}_\rho] \leq \frac{|y_\rho| + \eta(L(\Delta - d) + D)}{\eta md}$ on $\{\rho < \infty\}$, and
$$
\begin{aligned}
\mathbb{P}(T_\delta < T \mid \mathcal{G}_\rho) &\leq \exp\left(-\frac{2md(\delta - |y_\rho|)}{\eta D^2}\right), \\
\mathbb{E}[N_\delta \mid \mathcal{G}_\rho] &\leq \exp\left(-\frac{2md(\delta - |y_\rho|)}{\eta D^2}\right)\frac{\delta + \eta(L(\Delta - d) + 2D)}{\eta md}
\end{aligned}
$$
on $\{\rho < \infty,\ |y_\rho| < \delta\}$.
::: ^ste-threshold-excursions

*Proof.*
Without loss of generality, assume $s_\rho = 1$ on $\{\rho < \infty\}$, so $T = \min\{t > \rho : y_t < 0\}$. For $y_t \geq 0$, the steps in the proof of [[#^ste-threshold-confinement|Theorem 3 (Threshold Confinement)]] give
$$
-\eta(L(\Delta - d) + D) \leq y_{t + 1} \leq y_t - \eta md - \eta\varepsilon_t.
$$
Set $T_n = \min\{T, \rho + n\}$.
$$
\begin{aligned}
\mathbb{E}[y_{T_n} - y_\rho \mid \mathcal{G}_\rho] &\leq -\eta md\mathbb{E}[T_n - \rho \mid \mathcal{G}_\rho], \\
y_{T_n} - y_\rho &\geq -y_\rho - \eta(L(\Delta - d) + D).
\end{aligned}
$$
Combining them and letting $n \to \infty$ gives
$$
\mathbb{E}[T - \rho \mid \mathcal{G}_\rho] \leq \frac{y_\rho + \eta(L(\Delta - d) + D)}{\eta md}.
$$
We use the Chernoff method. For $y_t \geq 0$ and any $\lambda > 0$,
$$
\begin{aligned}
\mathbb{E}[\exp(\lambda(y_{t + 1} - y_t)) \mid \mathcal{G}_t] &\leq \exp(-\lambda\eta md)\mathbb{E}[\exp(-\lambda\eta\varepsilon_t) \mid \mathcal{G}_t] \\
&\leq \exp\left(-\lambda\eta md + \frac{\lambda^2\eta^2D^2}{2}\right).
\end{aligned}
$$
For $\lambda = \frac{2md}{\eta D^2}$ and $T_{\delta,n} = \min\{T_\delta, T, \rho + n\}$, iterating it up to $T_{\delta,n}$ gives $\mathbb{E}[\exp(\lambda y_{T_{\delta,n}}) \mid \mathcal{G}_\rho] \leq \exp(\lambda y_\rho)$, and Markov's inequality gives
$$
\begin{aligned}
\mathbb{P}(T_\delta < T,\ T_\delta \leq \rho + n \mid \mathcal{G}_\rho) &= \mathbb{P}(y_{T_{\delta,n}} \geq \delta \mid \mathcal{G}_\rho) \\
&\leq \exp(-\lambda\delta)\mathbb{E}[\exp(\lambda y_{T_{\delta,n}}) \mid \mathcal{G}_\rho] \\
&\leq \exp\left(-\frac{2md(\delta - y_\rho)}{\eta D^2}\right).
\end{aligned}
$$
Letting $n \to \infty$ gives
$$
\mathbb{P}(T_\delta < T \mid \mathcal{G}_\rho) \leq \exp\left(-\frac{2md(\delta - y_\rho)}{\eta D^2}\right).
$$
On $\{T_\delta < T\}$, $y_{T_\delta} < \delta + \eta D$, so the bound on $\mathbb{E}[T - \rho \mid \mathcal{G}_\rho]$ with $\rho$ replaced by $T_\delta$ gives
$$
\mathbb{E}[N_\delta \mid \mathcal{G}_\rho] \leq \frac{\delta + \eta(L(\Delta - d) + 2D)}{\eta md}\mathbb{P}(T_\delta < T \mid \mathcal{G}_\rho).
$$

::: corollary
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$, $d$, $D$ be as in [[#^ste-threshold-excursions|Theorem 4 (Threshold Excursions)]], an integer $k \geq 1$, and a random variable $\nu \in \{0, 1, \ldots\} \cup \{\infty\}$ with $\nu \geq \rho$. Assume $\{\nu \leq t\} \in \mathcal{G}_t$ for any integer $t \geq 0$, and the assumptions of [[#^ste-threshold-excursions|Theorem 4 (Threshold Excursions)]] only for $\rho \leq t < \nu$.
$$
\begin{aligned}
\mathbb{P}\left(\underset{\rho \leq t < \nu}{\max}|y_t| \geq k\Delta \mid \mathcal{G}_\rho\right) &\leq \exp\left(-\frac{2md(k\Delta - |y_\rho|)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2md(k\Delta - \eta(L(\Delta - d) + D))}{\eta D^2}\right), \\
\mathbb{E}[\#\{t : \rho \leq t < \nu,\ |y_t| \geq k\Delta\} \mid \mathcal{G}_\rho] &\leq \left(\exp\left(-\frac{2md(k\Delta - |y_\rho|)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2md(k\Delta - \eta(L(\Delta - d) + D))}{\eta D^2}\right)\right)\frac{k\Delta + \eta(L(\Delta - d) + 2D)}{\eta md}
\end{aligned}
$$
on $\{\rho < \infty\}$.
:::

*Proof.*
Set $S_0 = \rho$ and $S_{j + 1} = \min\{t > S_j : s_t \neq s_{S_j}\}$, which satisfy $\{S_j \leq t\} \in \mathcal{G}_t$ for any integer $t \geq 0$. The bounds on $y_{t + 1}$ in the proof of [[#^ste-threshold-excursions|Theorem 4 (Threshold Excursions)]] hold for $t < \nu$, so that proof with $\rho$ replaced by $S_j$, $T$ by $\min\{S_{j + 1}, \nu\}$, and $\delta$ by $k\Delta$, where the equality before Markov's inequality becomes $\leq$, gives on $\{S_j < \nu\}$ that, conditioned on $\mathcal{G}_{S_j}$, the probability of $|y_t| \geq k\Delta$ for some $S_j \leq t < \min\{S_{j + 1}, \nu\}$ is at most $\exp\left(-\frac{2md(k\Delta - |y_{S_j}|)}{\eta D^2}\right)$, and the expected number of such $t$ is at most $\exp\left(-\frac{2md(k\Delta - |y_{S_j}|)}{\eta D^2}\right)\frac{k\Delta + \eta(L(\Delta - d) + 2D)}{\eta md}$. For $j \geq 1$, $s_{S_j} \neq s_{S_j - 1}$, so the steps in the proof of [[#^ste-threshold-confinement|Theorem 3 (Threshold Confinement)]] give $|y_{S_j}| \leq \eta(L(\Delta - d) + D)$, and $S_j \geq \rho + j$ gives $\#\{j \geq 1 : S_j < \nu\} \leq \nu - \rho$. Thus
$$
\begin{aligned}
\sum_{j \geq 0}\mathbb{E}\left[\mathbb{1}_{\{S_j < \nu\}}\exp\left(-\frac{2md(k\Delta - |y_{S_j}|)}{\eta D^2}\right) \mid \mathcal{G}_\rho\right] &\leq \exp\left(-\frac{2md(k\Delta - |y_\rho|)}{\eta D^2}\right) + \exp\left(-\frac{2md(k\Delta - \eta(L(\Delta - d) + D))}{\eta D^2}\right)\mathbb{E}[\#\{j \geq 1 : S_j < \nu\} \mid \mathcal{G}_\rho] \\
&\leq \exp\left(-\frac{2md(k\Delta - |y_\rho|)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2md(k\Delta - \eta(L(\Delta - d) + D))}{\eta D^2}\right),
\end{aligned}
$$
and summing the two bounds over $j$ gives the conclusions.

::: theorem:Cell Confinement
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$ be as in [[#^ste-slice|Definition 2 (Coordinate slice)]], $d \geq 0$, and $D \geq 0$. Assume $\eta L \leq 1$, $p \in \Delta\mathbb{Z}$, and a.s. $|\tau_t - p| \leq d$ and $|\varepsilon_t| \leq D < m(\Delta - d)$ for any integer $t \geq \rho$. Set $T = \min\{t > \rho : s_t \neq s_\rho\}$. $|y_t| \leq \frac{\Delta}{2} + \eta(Ld + D)$ for any integer $t \geq T$, and
$$
n \leq
\begin{cases}
\frac{|y_t| - \frac{\Delta}{2}}{\eta(m(\Delta - d) - D)} + 1, & \rho \leq t < T, \\
\frac{Ld + D}{m(\Delta - d) - D} + 1, & t \geq T,
\end{cases}
$$
for any integers $t \geq \rho$ and $n \geq 1$ with $s_t = \cdots = s_{t + n - 1} \neq 0$, a.s.
::: ^ste-cell-confinement

*Proof.*
For $s_t = 1$, $y_t \geq \frac{\Delta}{2}$ and $q_{t,i} \geq p + \Delta > \tau_t$, so [[#^ste-slice|Definition 2 (Coordinate slice)]] gives
$$
\begin{aligned}
f_t'(q_{t,i}) &\leq L(q_{t,i} - \tau_t) \\
&= L(p + \Delta - \tau_t) + L(q_{t,i} - p - \Delta) \\
&\leq L(\Delta + d) + L\left(y_t - \frac{\Delta}{2}\right), \\
f_t'(q_{t,i}) &\geq m(q_{t,i} - \tau_t) \\
&\geq m(p + \Delta - \tau_t) \\
&\geq m(\Delta - d).
\end{aligned}
$$
With $|\varepsilon_t| \leq D$ and $\eta L \leq 1$, due to $y_{t + 1} = y_t - \eta f_t'(q_{t,i}) - \eta\varepsilon_t$,
$$
\begin{aligned}
y_{t + 1} &\leq y_t - \eta(m(\Delta - d) - D), \\
y_{t + 1} &\geq y_t - \eta L\left(y_t - \frac{\Delta}{2}\right) - \eta L(\Delta + d) - \eta D \geq \frac{\Delta}{2} - \eta(L(\Delta + d) + D) \geq -\frac{\Delta}{2} - \eta(Ld + D).
\end{aligned}
$$
For $s_t = 0$, $q_{t,i} = p$, so [[#^ste-slice|Definition 2 (Coordinate slice)]] gives $|f_t'(p)| \leq L|p - \tau_t| \leq Ld$, and
$$
|y_{t + 1} - y_t| \leq \eta(Ld + D).
$$
Similarly for $s_t = -1$. Thus
$$
|y_{t + 1}| \leq
\begin{cases}
|y_t| - \eta(m(\Delta - d) - D), & s_t = s_{t + 1} \neq 0, \\
\frac{\Delta}{2} + \eta(Ld + D), & \text{otherwise}.
\end{cases}
$$

::: theorem:Cell Residence
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$ be as in [[#^ste-slice|Definition 2 (Coordinate slice)]], $d \geq 0$, and $D > 0$. Assume $p \in \Delta\mathbb{Z}$, and a.s. $|\tau_t - p| \leq d$ and $|\varepsilon_t| \leq D$ for any integer $t \geq \rho$. Set $T = \min\{t > \rho : s_t \neq s_\rho\}$.
$$
\frac{\Delta}{2} - |y_\rho| \leq \eta Ld\,\mathbb{E}[T - \rho \mid \mathcal{G}_\rho] + \eta D\sqrt{\mathbb{E}[T - \rho \mid \mathcal{G}_\rho]}
$$
on $\{\rho < \infty,\ s_\rho = 0\}$.
::: ^ste-cell-residence

*Proof.*
On $\{\rho < \infty,\ s_\rho = 0\}$, $q_{t,i} = p$ for $\rho \leq t < T$, so [[#^ste-slice|Definition 2 (Coordinate slice)]] gives $|f_t'(p)| \leq L|p - \tau_t| \leq Ld$. Set $T_n = \min\{T, \rho + n\}$ and $E_n = \sum_{t = \rho}^{T_n - 1}\varepsilon_t$. Due to $y_{t + 1} = y_t - \eta f_t'(p) - \eta\varepsilon_t$ for $\rho \leq t < T$,
$$
|y_{T_n} - y_\rho| \leq \eta Ld(T_n - \rho) + \eta|E_n|.
$$
Jensen's inequality, orthogonality of the increments $\varepsilon_t$, and $|\varepsilon_t| \leq D$ give
$$
\begin{aligned}
\mathbb{E}[|E_n| \mid \mathcal{G}_\rho] &\leq \sqrt{\mathbb{E}[E_n^2 \mid \mathcal{G}_\rho]} \\
&= \sqrt{\mathbb{E}\left[\sum_{t = \rho}^{T_n - 1}\varepsilon_t^2 \mid \mathcal{G}_\rho\right]} \\
&\leq D\sqrt{\mathbb{E}[T_n - \rho \mid \mathcal{G}_\rho]}.
\end{aligned}
$$
On $\{T \leq \rho + n\}$, $s_T \neq 0$, so $|y_T| \geq \frac{\Delta}{2}$ and $|y_{T_n} - y_\rho| \geq \frac{\Delta}{2} - |y_\rho|$. Thus
$$
\begin{aligned}
\left(\frac{\Delta}{2} - |y_\rho|\right)\mathbb{P}(T \leq \rho + n \mid \mathcal{G}_\rho) &\leq \mathbb{E}[|y_{T_n} - y_\rho| \mid \mathcal{G}_\rho] \\
&\leq \eta Ld\,\mathbb{E}[T_n - \rho \mid \mathcal{G}_\rho] + \eta\mathbb{E}[|E_n| \mid \mathcal{G}_\rho] \\
&\leq \eta Ld\,\mathbb{E}[T_n - \rho \mid \mathcal{G}_\rho] + \eta D\sqrt{\mathbb{E}[T_n - \rho \mid \mathcal{G}_\rho]}.
\end{aligned}
$$
Letting $n \to \infty$, with $\mathbb{E}[T - \rho \mid \mathcal{G}_\rho] = \infty$ on $\{\mathbb{P}(T < \infty \mid \mathcal{G}_\rho) < 1\}$, gives the bound.

::: theorem:Cell Excursions
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$ be as in [[#^ste-slice|Definition 2 (Coordinate slice)]], $d \in [0, \Delta)$, $D > 0$, and $\delta > \frac{\Delta}{2}$. Assume $\eta L \leq 1$, $p \in \Delta\mathbb{Z}$, and a.s. $|\tau_t - p| \leq d$ and $|\varepsilon_t| \leq D$ for any integer $t \geq \rho$. Set $T = \min\{t > \rho : s_t \neq s_\rho\}$, $T_\delta = \min\{t \geq \rho : |y_t| \geq \delta\}$, and $N_\delta = \#\{t : \rho \leq t < T,\ |y_t| \geq \delta\}$. $\mathbb{E}[T - \rho \mid \mathcal{G}_\rho] \leq \frac{|y_\rho| - \frac{\Delta}{2} + \eta(L(\Delta + d) + D)}{\eta m(\Delta - d)}$ on $\{\rho < \infty,\ s_\rho \neq 0\}$, and
$$
\begin{aligned}
\mathbb{P}(T_\delta < T \mid \mathcal{G}_\rho) &\leq \exp\left(-\frac{2m(\Delta - d)(\delta - |y_\rho|)}{\eta D^2}\right), \\
\mathbb{E}[N_\delta \mid \mathcal{G}_\rho] &\leq \exp\left(-\frac{2m(\Delta - d)(\delta - |y_\rho|)}{\eta D^2}\right)\frac{\delta - \frac{\Delta}{2} + \eta(L(\Delta + d) + 2D)}{\eta m(\Delta - d)}
\end{aligned}
$$
on $\{\rho < \infty,\ s_\rho \neq 0,\ |y_\rho| < \delta\}$.
::: ^ste-cell-excursions

*Proof.*
Without loss of generality, assume $s_\rho = 1$ on $\{\rho < \infty,\ s_\rho \neq 0\}$, so $T = \min\{t > \rho : y_t < \frac{\Delta}{2}\}$. For $y_t \geq \frac{\Delta}{2}$, the steps in the proof of [[#^ste-cell-confinement|Theorem 6 (Cell Confinement)]] give
$$
\frac{\Delta}{2} - \eta(L(\Delta + d) + D) \leq y_{t + 1} \leq y_t - \eta m(\Delta - d) - \eta\varepsilon_t.
$$
So the proof of [[#^ste-threshold-excursions|Theorem 4 (Threshold Excursions)]] with $p$ replaced by $p + \frac{\Delta}{2}$, $\delta$ by $\delta - \frac{\Delta}{2}$, $md$ by $m(\Delta - d)$, and $L(\Delta - d)$ by $L(\Delta + d)$ gives the bounds.

::: corollary
Let $\{w_t\}$, $i$, $m$, $L$, $\rho$, $p$, $d$, $D$ be as in [[#^ste-cell-excursions|Theorem 8 (Cell Excursions)]], an integer $k \geq 1$, and a random variable $\nu \in \{0, 1, \ldots\} \cup \{\infty\}$ with $\nu \geq \rho$. Assume $\{\nu \leq t\} \in \mathcal{G}_t$ for any integer $t \geq 0$, and the assumptions of [[#^ste-cell-excursions|Theorem 8 (Cell Excursions)]] only for $\rho \leq t < \nu$.
$$
\begin{aligned}
\mathbb{P}\left(\underset{\rho \leq t < \nu}{\max}|y_t| \geq \left(k + \frac{1}{2}\right)\Delta \mid \mathcal{G}_\rho\right) &\leq \mathbb{1}_{\{s_\rho \neq 0\}}\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_\rho|\right)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2m(\Delta - d)(k\Delta - \eta(Ld + D))}{\eta D^2}\right), \\
\mathbb{E}\left[\#\left\{t : \rho \leq t < \nu,\ |y_t| \geq \left(k + \frac{1}{2}\right)\Delta\right\} \mid \mathcal{G}_\rho\right] &\leq \left(\mathbb{1}_{\{s_\rho \neq 0\}}\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_\rho|\right)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2m(\Delta - d)(k\Delta - \eta(Ld + D))}{\eta D^2}\right)\right)\frac{k\Delta + \eta(L(\Delta + d) + 2D)}{\eta m(\Delta - d)}
\end{aligned}
$$
on $\{\rho < \infty\}$.
:::

*Proof.*
Set $S_0 = \rho$ and $S_{j + 1} = \min\{t > S_j : s_t \neq s_{S_j}\}$, which satisfy $\{S_j \leq t\} \in \mathcal{G}_t$ for any integer $t \geq 0$. On $\{s_{S_j} = 0\}$, $|y_t| \leq \frac{\Delta}{2}$ for $S_j \leq t < S_{j + 1}$. The bounds on $y_{t + 1}$ in the proof of [[#^ste-cell-excursions|Theorem 8 (Cell Excursions)]] hold for $t < \nu$, so that proof with $\rho$ replaced by $S_j$, $T$ by $\min\{S_{j + 1}, \nu\}$, and $\delta$ by $\left(k + \frac{1}{2}\right)\Delta$, where the equality before Markov's inequality becomes $\leq$, gives on $\{S_j < \nu,\ s_{S_j} \neq 0\}$ that, conditioned on $\mathcal{G}_{S_j}$, the probability of $|y_t| \geq \left(k + \frac{1}{2}\right)\Delta$ for some $S_j \leq t < \min\{S_{j + 1}, \nu\}$ is at most $\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_{S_j}|\right)}{\eta D^2}\right)$, and the expected number of such $t$ is at most $\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_{S_j}|\right)}{\eta D^2}\right)\frac{k\Delta + \eta(L(\Delta + d) + 2D)}{\eta m(\Delta - d)}$. For $j \geq 1$, $s_{S_j} \neq s_{S_j - 1}$, so the steps in the proof of [[#^ste-cell-confinement|Theorem 6 (Cell Confinement)]] give $|y_{S_j}| \leq \frac{\Delta}{2} + \eta(Ld + D)$, and $S_j \geq \rho + j$ gives $\#\{j \geq 1 : S_j < \nu\} \leq \nu - \rho$. Thus
$$
\begin{aligned}
\sum_{j \geq 0}\mathbb{E}\left[\mathbb{1}_{\{S_j < \nu,\ s_{S_j} \neq 0\}}\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_{S_j}|\right)}{\eta D^2}\right) \mid \mathcal{G}_\rho\right] &\leq \mathbb{1}_{\{s_\rho \neq 0\}}\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_\rho|\right)}{\eta D^2}\right) + \exp\left(-\frac{2m(\Delta - d)(k\Delta - \eta(Ld + D))}{\eta D^2}\right)\mathbb{E}[\#\{j \geq 1 : S_j < \nu\} \mid \mathcal{G}_\rho] \\
&\leq \mathbb{1}_{\{s_\rho \neq 0\}}\exp\left(-\frac{2m(\Delta - d)\left(\left(k + \frac{1}{2}\right)\Delta - |y_\rho|\right)}{\eta D^2}\right) + \mathbb{E}[\nu - \rho \mid \mathcal{G}_\rho]\exp\left(-\frac{2m(\Delta - d)(k\Delta - \eta(Ld + D))}{\eta D^2}\right),
\end{aligned}
$$
and summing the two bounds over $j$ gives the conclusions.

::: note
$|f_t'(v) - f_s'(v)| \leq \sum_{j \neq i}\kappa_{ij}\frac{|q_{t,j} - q_{s,j}|}{\Delta_j}$ for any integers $s, t \geq 0$ and $v \in \Delta\mathbb{Z}$, where $\kappa_{ij} = \underset{z \in \Lambda}{\sup}|\partial_i f(z + \Delta_je_j) - \partial_i f(z)|$. If some $v \in \Delta\mathbb{Z}$ lies between $\tau_s$ and $\tau_t$, [[#^ste-slice|Definition 2 (Coordinate slice)]] at $v$ gives $|\tau_t - \tau_s| \leq \frac{1}{m}\sum_{j \neq i}\kappa_{ij}\frac{|q_{t,j} - q_{s,j}|}{\Delta_j}$.
:::
