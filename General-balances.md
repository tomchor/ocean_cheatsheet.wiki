# Geostrophic balance

In a Boussinesq-type fluid we get geostrophic balance in general form as

$$
2 \vec\Omega \times \vec u_g = -\frac{1}{\rho_0} \vec\nabla p
$$

Considering only the vertical ( $z$-aligned) component of Coriolis ( $2\vec\Omega = f_0 \hat{k}$):

$$
f_0 \hat{k}\times \vec u_g = -\frac{1}{\rho_0} \vec\nabla p
$$

Or, separating the components:

$$
\begin{aligned} 
-f_0 v_g &= -\frac{1}{\rho_0} \frac{\partial p}{\partial x} \\ 
+f_0 u_g &= -\frac{1}{\rho_0} \frac{\partial p}{\partial y} 
\end{aligned}
$$


# Hytrostatic balance

Hydrostatic balance can be written as

$$
\begin{aligned}
\frac{\partial p}{\partial z} &= - \rho g \\
\frac{1}{\rho_0} \frac{\partial p}{\partial z} &= b
\end{aligned}
$$

where $b = - \rho g / \rho_0$ is the buoyancy.