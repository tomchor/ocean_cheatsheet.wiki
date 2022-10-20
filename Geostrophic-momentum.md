Starting from geostrophic balance with some time dependence in the velocities we have the following set of equations:

```math
\frac{d \vec{u}_g}{dt} + 2 \vec\Omega \times \vec u_g = -\frac{1}{\rho_0} \vec\nabla p
```

where the operator $`{d}/{dt}`$ is a material derivative (i.e., following a parcel). Tracking an individual parcel with moving coordinates $`\vec x = [x(t),\, y(t),\, z(t)]`$ we have [^1]

```math
\frac{d \vec{u}_g}{dt} + 2 \vec\Omega \times \frac{d\vec x}{dt} = -\frac{1}{\rho_0} \vec\nabla p
```

Assuming the rotation to be constant, the equation above can be written as

```math
\frac{d \vec{m}_g}{dt} = -\frac{1}{\rho_0} \vec\nabla p
```

Where we defined the geostrophic or absolute momentum[^1] $`\vec m_g`$ as

```math
\vec m_g = \vec u_g + 2 \vec\Omega \times \vec x 
```

Assuming rotation is aligned with the vertical direction (with a frequency $`f_0`$), this becomes

```math
\vec m_g = \vec u_g + {f_0} \times \vec x 
```

Which can be written for each component as

```math
m_{g_x} = u_g - {f_0} y\\
m_{g_y} = v_g + {f_0} x
```

[^1]: Benoit and Beckers, GFD, Chapter 17.2