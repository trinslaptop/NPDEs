<script>MathJax = {tex: {inlineMath: {'[+]': [['$', '$']]}}};</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js"></script>
<!-- <style>h1,h2,h3,h4,h5,h6,p {font-size: 80%;} blockquote {font-size: 70%;}</style> -->
<!--Render at 90%-->

# Numerical PDEs Homework #2
Trin Wasinger | 2026-11-03

---
## Problem #1
<div style="display:flex;flex-direction:row;">
  <p align="center">
    <img src="content/problem1.1.png" height="250"/>
    <br>
    <b>Figure 1.1: Comparison of exact and numeric<br/>Poisson equation solutions</b>
  </p>
  &nbsp;
  <p align="center">
    <img src="content/problem1.2.png" height="250"/>
    <br>
    <b>Figure 1.2: Error of approximation</b>
  </p>
</div>

As seen in Figure 1.1, the numeric approximation for the Poisson Equation matches the manufactured solution. As expected, Figure 2.2 shows second order convergence for both average and maximum error.


## Problem #2
<div style="display:flex;flex-direction:row;">
  <p align="center">
    <img src="content/problem2.1.png" height="250"/>
    <br>
    <b>Figure 2.1: Comparison of exact and numeric IB <br/>Poisson equation solutions</b>
  </p>
  <p align="center">
    <img src="content/problem2.2.png" height="250"/>
    <br>
    <b>Figure 2.2: Error of approximation</b>
  </p>
</div>

Figure 2.1 shows Problem #1 adapted to work with a test Immersed Boundary that does not change the results from before. As seen in Figure 2.2, the solution is still converging; however, including the boundary reduces the convergence to order 1.5 for the average error and order 1.2 for the maximum error. Note that Figure 2.2 starts at $N=20$ instead of $N=5$ like Figure 1.2 since I was getting anomalously high errors for such small N.

As the number of immersed boundary points increases and they get closer together, the time to solve increases proportionally; however, I see no change in the accuracy when varying $N_{ib}$ aside from when making it incredibly small which increases error slightly.

## Problem #3
<div style="display:flex;flex-direction:row;">
  <p align="center">
    <img src="content/problem3.1.png" height="250"/>
    <br>
    <b>Figure 3.1: Contour Plot of an Almost<br/>Minimal Surface</b>
  </p>
  <p align="center">
    <img src="content/problem3.2.png" height="250"/>
    <br>
    <b>Figure 3.2: Equivalent 3D Plot of an Almost<br/>Minimal Surface</b>
  </p>
</div>

Figure 3.1 shows a contour plot of the solution to the Almost Minimal Surface in Problem #3 since I think contour plots help visualize the occluded geometry. Figure 3.2 shows an equivalent 3D plot that matches the homework's Figure 1.




## Problem #4
To extend upon my work in Problem #3, I decided to optimize out calculations with $\mathcal S^{ib}$ and $\mathcal J^{ib}$ when $\delta_a$ is less than or equal to a small, configurable $\epsilon$.

To only do calculations when $\delta_a = \frac{1}{2 \pi a} e^{-\frac{x^2 + y^2}{2a}} > \epsilon$, rearrange to get $x^2+y^2<-2a\ln{(2 \pi a \epsilon)}$. Thus we only need to evaluate within a circle of radius $r_\epsilon = \sqrt{-2a\ln{(2\pi a \epsilon)}}$. Implementing this using using numpy masks, I achieved a 1.93x speedup on a $80\times80$ grid with $\epsilon=10^{-6}$. The error incurred from this clamping compared to the original code was only $8.8\times 10^{-6}$.