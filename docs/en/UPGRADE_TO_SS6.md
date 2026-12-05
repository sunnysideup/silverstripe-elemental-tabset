# Upgrading to Silverstripe CMS 6

This release changes dependency constraints only. No PHP, template, config or database changes are included in this upgrade.

## Dependencies

### ⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported

The version constraints in `composer.json` are now strict:

| Package | Before | After |
|---|---|---|
| `dnadesign/silverstripe-elemental` | `^4.0 \|\| ^5.0 \|\| ^6.0` | `^6.2` |
| `dnadesign/silverstripe-elemental-list` | `^1.1 \|\| ^2.0 \|\| ^3.0.0` | `^3.0` |

- Upgrade your project to `dnadesign/silverstripe-elemental` `^6.2` before installing this release.
- Projects on Silverstripe CMS 4 or 5 must stay on the previous release of this module.
- Elemental 6.0 and 6.1 are no longer allowed. Update to 6.2 or later.

### Development dependencies

- `phpunit/phpunit` (`^5.7`) is removed from `require-dev`.

**🚨 CRITICAL REVIEW REQUIRED: The module still autoloads `Dynamic\Elements\Tabset\Test\` from `tests/`, but no PHPUnit constraint is declared any more. Confirm that PHPUnit is provided by your Silverstripe 6 project (via `silverstripe/framework` dev requirements) and that the existing tests run and are compatible with the PHPUnit version used by Silverstripe 6.**

## Versioning

**🚨 CRITICAL REVIEW REQUIRED: `extra.branch-alias.dev-master` is still `2.0.x-dev`. Dropping SS4/5 support is a major-version change, so the alias was not updated. Decide on the release version and update the alias before tagging.**

## Verification status

**🚨 CRITICAL REVIEW REQUIRED: `docs/en/FINAL_REVIEW.md` states that no SS6 incompatibilities were found, but no source, template, config or test files were changed in this upgrade. This claim is unverified. Manually test the module on Silverstripe CMS 6, including `src/`, templates, YAML config and the `Tabset` element in the CMS and on the frontend, before releasing.**
