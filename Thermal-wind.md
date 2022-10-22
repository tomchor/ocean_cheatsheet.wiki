Start from [hydrostatic balance](https://github.com/tomchor/ocean_cheatsheet/wiki/General-balances#hytrostatic-balance).

After differentiating the geostrophic balance equation with respect to $z$ we can write:

$$
\frac{\partial}{\partial z}\left[ 2 \vec\Omega \times \vec u_g \right] = \frac{g}{\rho_0} \nabla \rho
$$

Or, in terms of buoyancy:

$$
\frac{\partial}{\partial z}\left[ 2 \vec\Omega \times \vec u_g \right] = - \nabla b
$$

Considering only the vertical component of Coriolis we have

$$
\frac{\partial}{\partial z}\left[ f_0 \times \vec u_g \right] = - \nabla b
$$

or, separating the components

$$
\begin{aligned}
-f_0 \frac{\partial v_g}{\partial z} = - \frac{\partial b}{\partial x}\\
+f_0 \frac{\partial u_g}{\partial z} = - \frac{\partial b}{\partial y}
\end{aligned}
$$

