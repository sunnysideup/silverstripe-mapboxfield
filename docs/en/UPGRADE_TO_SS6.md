# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Dependency constraints have changed. This module version is no longer installable on Silverstripe 5.

| Package | Before | After |
| --- | --- | --- |
| `silverstripe/framework` | `^5` | `^6.0` |
| `silverstripe/admin` | `^2` | `^3.0` |

Update your project's `composer.json` to Silverstripe CMS 6 and run `composer update` for this module. Any other module in your project that depends on an SS5-only version of the framework or admin will conflict.

**🚨 CRITICAL REVIEW REQUIRED: The diff contains no changes to the module's PHP code beyond the access token fix below, and no changes to `client/dist` (the compiled admin JavaScript). Nothing in the changes shows that the field, its client-side bundle, or the config were tested or rebuilt against `silverstripe/admin` 3. Test the field in the CMS (rendering, geocoder, saving values) before releasing to production, and rebuild the client assets if they break.**

## Security fix

### Access token is now JSON-encoded in the inline script

`Bigfork\SilverStripeMapboxField\LeftAndMainExtension` previously interpolated `access_token` directly into a single-quoted JS string, allowing JS/HTML injection via the config value. It is now output with `json_encode()` using the `JSON_HEX_*` flags:

```php
// Before
window.mapboxAccessToken = '{$config->access_token}';

// After
window.mapboxAccessToken = {$token};
```

- No action is needed if you set the token via YAML config.
- If you override or subclass `LeftAndMainExtension` and copy this script, apply the same encoding. Do not wrap the value in quotes yourself, as `json_encode()` already adds them.
- The token is cast to a string, so a `null` or missing token now yields `""` rather than an unset value.

## Metadata

- The Composer description now reads "Mapbox CMS field for Silverstripe 6".
- Reformatted `composer.json` (tabs to 2 spaces). There are no functional changes besides the requirements above.
- `.agents/` is added to `.gitignore`.
