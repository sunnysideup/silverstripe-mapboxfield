# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Dependency constraints have changed. This module version is no longer installable on Silverstripe 5.

| Package | Before | After |
| --- | --- | --- |
| `silverstripe/framework` | `^5` | `^6.0` |
| `silverstripe/admin` | `^2` | `^3.0` |

Update your project's `composer.json` to Silverstripe CMS 6 and run `composer update` for this module. Any other module in your project that depends on an SS5-only version of the framework or admin will conflict.

**🚨 CRITICAL REVIEW REQUIRED: The diff contains no changes to the module's PHP code beyond the access token fix below, and no changes to `client/dist` (the compiled admin JavaScript). Nothing in the changes shows that the field, its client-side bundle, or the config were tested or rebuilt against `silverstripe/admin` 3. Test the field in the CMS (rendering, geocoder, saving values) before releasing to production, and rebuild the client assets if they break.**

## Metadata

- The Composer description now reads "Mapbox CMS field for Silverstripe 6".
- Reformatted `composer.json` (tabs to 2 spaces). There are no functional changes besides the requirements above.
- `.agents/` is added to `.gitignore`.
