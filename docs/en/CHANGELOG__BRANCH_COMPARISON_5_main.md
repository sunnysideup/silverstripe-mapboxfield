# Breaking changes: 5 -> main

Compared: `5` (88f6362) -> `main` (95500a6), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe 6 and no longer installs on Silverstripe 5 sites.

## Breaking changes

### PHP

- `LeftAndMainExtension`: the Mapbox access token is now output as a JSON-encoded JavaScript value (`window.mapboxAccessToken = "..."`) instead of being placed inside single quotes. The value is the same string, but it is now escaped. Custom JavaScript that depends on the exact generated script text is unlikely to work unchanged. Normal use of `window.mapboxAccessToken` is not affected.

### Composer

- `silverstripe/framework` constraint raised from `^5` to `^6.0`. Upgrade the site to Silverstripe framework 6, or stay on branch `5`.
- `silverstripe/admin` constraint raised from `^2` to `^3.0`. This comes with the framework 6 upgrade.
