For the generic $i-$th phase, the mass conservation equation is written
in the following way: $$\begin{aligned}
\frac{\partial (\alpha_i \rho_i)}{\partial t} + \nabla\cdot(\alpha_i \rho_i \mathbf{U}_i) &= S_i, \label{eq:continuity1}
\end{aligned}$$ where $\alpha_i$, $\rho_i$ and $\mathbf{U}_i$ are the
volumetric fraction, density and velocity of the phase, respectively,
while the term $S_i$ denotes a source term, which can be an external
source or a mass exchange term between the phases. In the actual version
of OpenPDAC, the source terms are null, but in the future a proper
implementation of this term for the phase change of water will be
investigated.

The solver can also handle multi-component phases, and the mass
fractions of the components are denoted with $y_i$ (the mass fractions
are relative to the mass of the phase). Thus, for the $i$-th component
of the $j$-th multi-component phase, the following additional equation
is formulated for the conservation of mass:

$$\begin{aligned}
\frac{\partial (\alpha_j \rho_j y_i)}{\partial t} + \nabla\cdot(\alpha_j \rho_j y_i \mathbf{U}_j) &= 0 \label{eq:continuity_components}
\end{aligned}$$ We observe that, being the right-hand term null, we are
not considering chemical reactions or other mass transfers between
components.
