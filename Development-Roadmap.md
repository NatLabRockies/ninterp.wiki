### Planned Features
- New interpolation strategies:
  - Cubic
  - Splines
  - Consider others listed here: https://en.wikipedia.org/wiki/Multivariate_interpolation#Regular_grid

### Breaking changes (requiring semver change)
- Plan for downstream custom strategies, may require extensive restructuring
  - This probably necessitates automating (perhaps via compile-time checks) validation of strategy/extrapolate, which is a benefit
- `ValidationError::StrategySelection(String)` -> `ValidationError::StrategySelection(Strategy)`
- `ValidationError::ExtrapolationSelection(String)` -> `ValidationError::ExtrapolateSelection(Extrapolate)`
- Rename `ValidationError` to `ValidateError`?
