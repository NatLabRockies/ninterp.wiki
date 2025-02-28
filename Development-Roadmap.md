### Planned Features
- New interpolation strategies:
  - Cubic
  - Splines
  - Consider others listed here: https://en.wikipedia.org/wiki/Multivariate_interpolation#Regular_grid

### Breaking changes (requiring semver change)

- Plan for downstream custom strategies, may require extensive restructuring
  - This probably necessitates automating (perhaps via compile-time checks) validation of strategy/extrapolate, which is a benefit

- `ValidationError::StrategySelection(String)` ->

  ```rust
  #[error("selected `Strategy` variant is unimplemented for Interpolator variant")]
  StrategySelection(Strategy),
  ```

- `ValidationError::ExtrapolationSelection(String)` ->

  ```rust
  #[error("selected `Extrapolate` variant is unimplemented for Interpolator variant")]
  ExtrapolationSelection(Extrapolate),
  ```

- Rename `ValidationError` to `ValidateError`?

