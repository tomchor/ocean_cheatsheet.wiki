# General form

The most general form is the Ertel potential vorticity $`q`$:

```math
q = \vec \omega \cdot \vec\nabla b
```
where $`\vec\omega`$ is the absolute (planetary + relative) vorticity vector.


# For flows in thermal wind equilibrium

For thermal wind we can assume $`w=0`$. Separating the components of the previous equation we have

```math
q = (f_0+\zeta) N^2 + \left[ -\frac{\partial v}{\partial z} \frac{\partial b}{\partial x} \right]
+ \left[ \frac{\partial u}{\partial z} \frac{\partial b}{\partial y}
\right]
```

We substitute the horizontal derivatives of buoyancy from [thermal wind](Thermal wind) and we have
```math
q = (f_0 + \zeta) N^2 - f_0 \left[  \left( \frac{\partial u}{\partial z} \right)^2 + 
\left( \frac{\partial v}{\partial z} \right)^2 \right]
```

Rearranging the terms we can write
```math
q = N^2 f_0 \left[1 + Ro - \frac{1}{Ri} \right]
```
where $`Ro = \zeta/f_0`$ and $`Ri = N^2 / \left[  \left( \frac{\partial u}{\partial z} \right)^2 + \left( \frac{\partial v}{\partial z} \right)^2 \right] = f_0^2 N^2/M^4`$