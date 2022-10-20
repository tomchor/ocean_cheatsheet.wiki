Start from the [geostrophic balance](\General balances) and the [hydrostatic balance](\General balances).

After differentiating the geostrophic balance equation with respect to $`z`$ we can write:

```math
\frac{\partial}{\partial z}\left[ 2 \vec\Omega \times \vec u_g \right] = \frac{g}{\rho_0} \nabla \rho
```

Or, in terms of buoyancy:

```math
\frac{\partial}{\partial z}\left[ 2 \vec\Omega \times \vec u_g \right] = - \nabla b
```

Considering only the vertical component of Coriolis we have
```math
\frac{\partial}{\partial z}\left[ f_0 \times \vec u_g \right] = - \nabla b
```

or, separating the components
```math
- f_0 \frac{\partial v_g}{\partial z} = - \frac{\partial b}{\partial x}\\
+ f_0 \frac{\partial u_g}{\partial z} = - \frac{\partial b}{\partial y}
```