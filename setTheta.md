Defines an initial `theta` field using Brunt–Väisälä frequencies specified in [[constant/environmentalProperties|EnvironmentalProperties]] and reference temperature, T₀=T(z=0) specified in [[constant/thermodynamicProperties|ThermodynamicProperties]].

To specify N=0.01 everywhere except 2km <= z < 3km in which N=0.02, we could use

    BruntVaisallaFreq (0.01 0.02 0.01);
    zN (0 2e3 3e3 25e3);

where the domain height is 25km.

Theta is calculated as θ=T₀exp(zN²/g) in the lowest layer, and similarly for layers above, with T₀ being adjusted appropriately for each.

Boundary types are set by `constant/theta_init`, but the boundary values themselves are set by the application.