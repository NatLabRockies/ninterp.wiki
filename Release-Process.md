# Release Process

1. Increment version number as appropriate in `Cargo.toml`
2. Draft a new release https://github.com/NREL/ninterp/releases/new
3. Tag release with new version number
4. Manually describe changes and click 'Generate release notes'
6. Publish release
7. Verify [`release`](https://github.com/NREL/ninterp/actions/workflows/release.yaml) workflow was successful and the new version is live at https://crates.io/crates/ninterp