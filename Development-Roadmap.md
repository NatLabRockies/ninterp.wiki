### Planned Features

- New interpolation strategies:

  - Cubic (+ extrapolation)

  - Splines (+ extrapolation?)

  - Consider others listed here: https://en.wikipedia.org/wiki/Multivariate_interpolation#Regular_grid

- Expand beyond `f64`

  - `T: num_traits::Float`? broader generics?

### Breaking changes (requiring semver change)

- Plan for downstream custom strategies, may require extensive restructuring
  - This probably necessitates automating (perhaps via compile-time checks) validation of strategy/extrapolate, which is a benefit

