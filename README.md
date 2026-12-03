# EV Valley filling

Optimal scheduling of the charging of employees' electric vehicles (EVs) on a logistics site, using valley filling: the EV charging power is placed in the "valleys" of the site's base load so that the total power drawn from the grid is as flat as possible over the day.


## Assumptions

### Site and base load

- 10,000 m² non-refrigerated logistics warehouse with integrated offices, open on weekdays from 8 a.m. to 6 p.m.
- Subscribed power: $P_s = 200$ kVA.
- The base load $B$ (all site consumption except EV charging) is known in advance. It is simulated over one weekday, from 00:00 to 23:50 in 10-minute steps, so $K = 144$ time slots of length $\Delta t = 1/6$ h.
It is modelled as a 12 kW floor (servers, security, emergency lighting, ventilation) plus two Gaussian activity bumps of 130 kW at 9 a.m. and 120 kW at 3 p.m.:

$`\text{base\_load}(t) = a_1 \frac{\text{pdf}_1(t)}{\max(\text{pdf}_1)} + a_2 \frac{\text{pdf}_2(t)}{\max(\text{pdf}_2)} + \text{talon}`$

where $\mathrm{pdf}_1$ and $\mathrm{pdf}_2$ are normal probability density functions centred on the peak times.

### Electric vehicles

- $N = 10$ cars and $N = 10$ chargers of $P_c = 7.4$ kW each.
- All cars are on site and plugged in from 8 a.m. to 6 p.m.
- Battery capacity: 50 kWh. The state of charge on arrival is drawn uniformly at random.
- Every car must be fully charged by 6 p.m. The energy needed by car $i$, $e_i$, is known at 8 a.m. The total energy to deliver is:

$E_{tot} = \sum_{i=1}^{n} e_i = 254.4 \text{ kWh}$


## Optimization problem

### Notations

- $K$ : Number of time slots in the day
- $\Delta t$ : Length of a time slot in hour
- $B = (B_1, \dots, B_K)$ : Base load of the site in kW (known)
- $X = (X_1, \dots, X_K)$ : Power made available to the vehicl in kW (unknown)
- $Y_k = B_k + X_k$ : Total power drawn from the grid at slot $k$	in kW
- $P_s$ : Subscribed power in kW
- $P_c$, $N$ : Power of one charger in kW, number of chargers
- $E_{tot}$ : Total energy needed by the cars in kWh

### Problem 

To make the grid draw as flat as possible, we minimize the variance of $Y$:
$$
\mathrm{Var}(Y) = \mathbb{E}[Y^2] - \mu^2,
\qquad
\mu = \frac{1}{K}\sum_{k=1}^{K} Y_k ={\frac{1}{K}\sum_{k=1}^{K} B_k} + \frac{E_{tot}}{K \Delta t}
$$

All the energy must be delivered, $\sum_k X_k \Delta t = E_{tot}$. So the mean $\mu$ is a constant that does not depend on how the charging is scheduled. Minimizing the variance is therefore equivalent to minimizing the second moment:
$$
\underset{X}{\arg\min}\ \mathrm{Var}(Y) = \underset{X}{\arg\min}\ F(X),
\qquad
F(X) = \frac{1}{K}\sum_{k=1}^{K} (B_k + X_k)^2 = \frac{1}{K}\lVert B + X \rVert^2
$$

$$
\begin{aligned}
\min_{X \in \mathbb{R}^K} \quad & \frac{1}{K}\lVert B + X \rVert^2 \\
\text{s.t.} \quad & \sum_{k=1}^{K} X_k = \frac{E_{tot}}{\Delta t} & & \text{(all cars fully charged)} \\
& X_k = 0 & & \text{for } k \text{ outside 8 a.m. to 6 p.m. (cars not on site)} \\
& 0 \le X_k \le P_s - B_k & & \text{(never exceed the subscribed power)} \\
& X_k \le N \cdot P_c & & \text{(charger capacity)}
\end{aligned}
$$

## Results
![EV Valley Filling](src/ev_valley_filling/docs/ev-vf-graph-result-v1.png)


