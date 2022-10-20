Assuming that any variable can be separated into a mean and a turbulent fluctuation such as $`A = \langle A\rangle + A'`$ we can define the turbulent kinetic energy (TKE) of a flow as [^1]
```math
k = \frac{1}{2}(u'^2 + v'^2 + w'^2) = \frac{1}{2} u'^2_i,
```
where in the rightmost side of the equation, [Einstein notation](https://en.wikipedia.org/wiki/Einstein_notation) was used.

To derive an evolution equation for the TKE we start from the Navier-Stokes equation for a Boussinesq fluid:

```math
\partial_t u_i + u_j \partial_j u_i = -\frac{1}{\rho_0} \partial_i p + b_i + \nu\partial_j\partial_j u_i,
```
where the buoyancy $`b_i = g_i \theta/\theta_0`$ is generalized to allow for components in any direction (allowing for tilted coordinate systems). Note that Coriolis acceleration wasn't include because it cannot generate turbulent kinetic energy and therefore does not appear in the final equation (see Equation 4.3.1f of Stull[^1]).

Starting from the previous equations the steps are
1. Decompose every variable into a mean and a fluctuation to obtain equation E1.
2. Apply the average operator on equation E1 to obtain equation E2
3. Subtract E2 from E1, which should give us an equation for $`u_i'`$ as (assuming continuity for an incompressible fluid $`\partial_i u_i = 0`$):

```math
\partial_t u'_i 
+ u'_j \partial_j u'_i 
+ u'_j \partial_j \langle u_i \rangle
+ \langle u_j \rangle \partial_j u'_i
- \partial_j \langle u_j u'_i \rangle 
= -\frac{1}{\rho_0} \partial_i p' + b'_i + \nu\partial_j\partial_j u'_i,
```

4. Multiply E2 by $`u'_i`$ to produce equation E3, which can be rearranged as (with $`k = u_i'^2/2`$):

```math
\partial_t k 
+ u'_j \partial_j k
+ u'_i u'_j \partial_j \langle u_i \rangle
+ \langle u_j \rangle \partial_j k
- u'_i \partial_j \langle u_j u'_i \rangle 
= -\frac{1}{\rho_0} \partial_i (u'_i p') + u'_i b'_i 
+ \nu\partial_j\partial_j k
- \nu (\partial_j u'_i) (\partial_j u'_i),
```

5. Finally, average equation E3

```math
\partial_t \langle k \rangle 
+ \partial_j \langle u'_j k \rangle 
+ \langle u'_i u'_j \rangle \partial_j \langle u_i \rangle
+ \langle u_j \rangle \partial_j \langle k \rangle 
= -\frac{1}{\rho_0} \partial_i \langle u'_i p' \rangle 
+ \langle u'_i b'_i \rangle 
+ \nu\partial_j\partial_j \langle k \rangle 
- \epsilon,
```
where $`\epsilon = \nu (\partial_j u'_i) (\partial_j u'_i)`$ is the pseudo viscous dissipation at the smallest scales of the flow. Rearranging the previous equation we have

```math
\partial_t \langle k \rangle 
+ \langle u_j \rangle \partial_j \langle k \rangle 
= 
+ \langle u'_i b'_i \rangle 
- \langle u'_i u'_j \rangle \partial_j \langle u_i \rangle
- \partial_j \langle u'_j k \rangle 
-\frac{1}{\rho_0} \partial_i \langle u'_i p' \rangle 
+ \nu\partial_j\partial_j \langle k \rangle 
- \epsilon,
```

The terms are, in order[^1]:

1. Local storage of TKE
2. Advection of TKE by the mean flow
3. Production/consumption of TKE by buoyant forces
4. Shear production of TKE
5. Turbulent transport of TKE
6. Pressure correlation; distribution of TKE by pressure perturbations (associated with internal waves)
7. Molecular diffusion of TKE
8. Pseudo viscous dissipation


## Rearranging to arrive at actual dissipation

A more proper way to write things is (assuming incompressibility) rearranging the last two (viscous) terms to arrive at [^2]:

```math
\partial_t \langle k \rangle 
+ \langle u_j \rangle \partial_j \langle k \rangle 
= 
+ \langle u'_i b'_i \rangle 
- \langle u'_i u'_j \rangle \partial_j \langle u_i \rangle
- \partial_j \langle u'_j k \rangle 
-\frac{1}{\rho_0} \partial_i \langle u'_i p' \rangle 
+ 2\nu \partial_j \left( u'_i S'_{ij} \right)
- \varepsilon,
```

Where $`\varepsilon = 2 \nu S'_{ij} S'_{ij}`$ is the energy dissipation rate and $`S_{ij} = 1/2\left(\partial_i u_j + \partial_j u_i\right)`$ is the strain rate tensor .


### References

[^1]: Stull (1997), An introduction to boundary layer meteorology, Sections 4.3 and 5.1
[^2]: Pope (2013), Turbulent flows, Section 13.3.3