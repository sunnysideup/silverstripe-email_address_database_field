# Breaking changes: 5 -> main

Compared: `5` (56fba6c) -> `main` (b389342), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6.3.10 or newer, and the `EmailAddress` field type has stricter method signatures and slightly different output escaping.

## Breaking changes

### PHP

- `Sunnysideup\EmailAddressDatabaseField\Model\Fieldtypes\EmailAddress::prepValueForDB()` now has the signature `prepValueForDB(mixed $value): array|string|null`. Subclasses that override it with the old untyped signature will cause a fatal error. Update the overriding method to match. The value is now cast to a string before it is lowercased and trimmed, so `null` and non-string values become `''`.
- `EmailAddress::scaffoldFormField()` now has the signature `scaffoldFormField(?string $title = null, array $params = []): ?FormField`. Subclasses that override it with the old signature will cause a fatal error. Update them to match. Callers that pass `null` for `$params` will now get a TypeError.
- `EmailAddress::getBreakAtSymbol()`: when called without obfuscation, the value is now HTML-escaped with `htmlspecialchars(..., ENT_QUOTES)`. Output that contains `&`, `<`, `>` or quotes will differ from before. Templates or code that escaped it themselves may now double-escape it.
- `EmailAddress::encodeValue()`, which is used by the obfuscated output methods, now escapes characters with `htmlspecialchars` when it uses the "normal" encoding mode. The raw output can differ for special characters. Review any code or tests that compare this output.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 sites can no longer install this version. Upgrade to Silverstripe 6 first, or stay on branch `5`.
