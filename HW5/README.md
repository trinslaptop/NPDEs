# Numerical PDEs Homework #5
Trin Wasinger | 2026-12-01

---
## Problem #1
<p align="center">
    <img src="content/problem1.png" height="250"/>
    <br>
    <b>Figure 1: Separation of Water an Oil</b>
</p>

As seen in Figure 1, at $t=50$, the initially random mixture has separated into distinct blobs of water and oil phases. Since I used an implicit stepper (BE) to find $\phi^*$, I was able to use $\Delta t = \Delta x$ without having to worry about stability. *(Note that graphs will differ from the assignment since Python/NumPy's RNG differs from MATLAB's even with the same seeds.)*



## Problem #2
<p align="center">
    <img src="content/problem2.1.png" height="250"/>
    <br>
    <b>Figure 2: Non-Conserved Mass in Problem #1</b>
</p>

As seen in Figure 2, the total mass of the system in Problem #1 incorrectly fluctuated over time. Figure 2 shows seed `0x0`, but different seeds exhibited different behaviors including some (e.g., `0x80801`) decaying more like the graph given in the assignment writeup.

### 1.
With $\frac{d}{dt} \int \phi\ dxdy = \int \phi_t\ dxdy = M_t$, where $M$ is the total mass, substitute conservative Allen-Cahn ($\phi_t = \epsilon^2\nabla^2\phi - F'(\phi)+\beta(t)\sqrt{F(\phi)}$) to get:

$$M_t = \epsilon^2\int \nabla^2\phi\ dxdy - \int F'(\phi)\ dxdy + \beta(t)\int \sqrt{F(\phi)}\ dxdy$$

Using the divergence theorem, $\int \nabla^2\phi\ dxdy = \int \nabla \phi \cdot \vec n\ ds$. With the given zero boundaries, this first integral thus becomes zero. Next, substitute in $\beta(t)$ to yield:

$$M_t = - \int F'(\phi)\ dxdy + \frac{\int F'(\phi)\ dxdy}{\int \sqrt{F(\phi)}\ dxdy} \int \sqrt{F(\phi)}\ dxdy$$

Finally, simplify to find $M_t = 0$ showing mass is conserved as expected.

### 2.

From $\phi^{n+1} - \phi^{**}=\Delta t \beta^{n+1}\sqrt{F(\phi^{* *})}$, sum over all points to get:

$$\sum_{i,j} \phi_{ij}^{n+1} - \sum_{i,j} \phi_{i,j}^{**}=\Delta t \beta^{n+1} \sum_{i,j} \sqrt{F(\phi_{ij}^{**})}$$

Assuming conserved mass, the initial quantity will equal that at the next step, and thus $\sum_{i,j} \phi_{ij}^0 = \sum_{i,j} \phi_{ij}^{n+1}$. Rearrange and substitute to get:

$$\sum_{i,j} \phi_{ij}^{0} = \sum_{i,j} \phi_{i,j}^{**} + \Delta t \beta^{n+1} \sum_{i,j} \sqrt{F(\phi_{ij}^{* *})}$$

Finally, solve to find $\beta^{n+1} = \frac{1}{\Delta t}\frac{\sum_{i,j} \phi_{ij}^0 - \phi_{ij}^{**}}{\sum_{i,j} \sqrt{F(\phi_{ij}^{* *})}}$ as expected.

### 3.

<p align="center">
    <img src="content/problem2.3.png" height="250"/>
    <br>
    <b>Figure 3: Conserved Mass <i>(note y-scale)</i></b>
</p>

With my modified code (using the same function as Problem #1, but now with `solve(..., conservative=True)`), Figure 3 shows that the total mass is conserved. The plot shows slight deviations over time; however, they are on the order of $10^{-13}$ (note the y-scale) which is in the realm of floating point rounding error and not an issue with the actual conservation.




## Problem #3
For this problem, I chose to make animated graphs of my models working. While not that complicated or math-y, I think they are *very* cool to watch. One thing of interest that I observed is that the conservative model seems to lag behind the original and evolve slightly slower. Additionally, looking at the animations distinctly shows the the rapid initial coarsening then much slower dynamics discussed in the question.

Animations: [allen-cahn.mp4](./allen-cahn.mp4), [conservative-allen-cahn.mp4](./conservative-allen-cahn.mp4)<br>
*(Links may not work if viewing outside of GitHub README, see attachments instead.)*