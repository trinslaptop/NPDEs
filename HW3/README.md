# Numerical PDEs Homework #3
Trin Wasinger | 2026-11-12

---
## Problem #1
<div style="display:flex;flex-direction:row;">
  <p align="center">
    <img src="content/problem1.1.png" height="250"/>
    <br>
    <b>Figure 1.1: Accuracy Comparison of Implicit Timesteppers</b>
  </p>
  &nbsp;
  <p align="center">
    <img src="content/problem1.2.png" height="250"/>
    <br>
    <b>Figure 1.2: Accuracy Comparison of Explicit Timesteppers</b>
  </p>
</div>


Figure 1.1 shows the first order convergence of Backwards Euler and the (nearly) second order convergence of BDF2 and Crank-Nicolson as expected. Since the $\Delta t$ needed for stable explicit methods is much lower, they are shows separately in Figure 1.2. As expected, Forward Euler is first order; however, I could not get RK2 to exhibit second order convergence despite checking my code repeatedly. The best I could get was order $1.166$ when using $N=32$ with $\Delta t$ just below the stability threshold. Any larger $N$ or smaller $\Delta t$ only made the convergence worse. I don't think this is a stability issue since the error is below that of Forward Euler (thus not exploding) and just isn't converging as fast as it should.







## Problem #2
<div style="display:flex;flex-direction:column;align-items:center;">

| Error Threshold    | $N$ | Optimal Method |
| :----------------: | --: | -------------- |
| $5 \times 10^{-2}$ | 64  | Crank-Nicolson |
| ~                  | 128 | Crank-Nicolson |
| $1 \times 10^{-3}$ | 64  | RK2            |
| ~                  | 128 | Crank-Nicolson |
| $5 \times 10^{-6}$ | 64  | RK2            |
| ~                  | 128 | RK2            |
  <p align="center">
    <b>Table 1: Listing of Optimal Methods for Various Error Thresholds and N</b>
  </p>
</div>



For an error tolerance of $5 \times 10^{-2}$, Crank-Nicolson won for both values of $N$ followed by Backward Euler. Despite the generous error threshold, the explicit methods still needed a smaller $\Delta t$ in order to be stable (while going well beyond the error threshold). At this scale, the cost of factoring and solving for the implicit methods was better than the cost of meeting the stability threshold.

For $1 \times 10^{-3}$, Crank-Nicolson still won for $N=128$ for the above reasons while RK2 won for $N=64$ since the lesser stability restriction allowed for a larger $\Delta t$ and thus less iterations (without needing to solve).

For $5 \times 10^{-6}$, it was taking to long to solve, but approaching that threshold, it was clear that RK2 would win noticeably. Since $\Delta t$ must be small to reach the error threshold, the stability requirement is not an issue as $\Delta t$ will be much smaller already. Since RK2 is a second order explicit method, the cost per iteration is lower than implicit methods (while still needing comparable $\Delta t$ and number of steps), and it beats Forward Euler due to the higher convergence for minimally more work.

*Note: I adapted the cost formula to omit factorization costs for the explicit methods since I don't see a reason to include it.*