# Changelog

All notable changes to `masilia/ibexa-ai-editor` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/) (before 1.0, a minor version may contain breaking changes).

## [Unreleased]

### Changed
- The classes of the library (`src/lib`) and of the bundle (`src/bundle`) are marked `@internal`, with the exception of the bundle class: what a project can rely on is the contracts, the configuration, the console commands, the routes and the Twig functions, as it always was. Nothing changes at run time.
- The release workflow compares the version with the previous one (`roave/backward-compatibility-check`) and reports what it finds; it never stops a release.

### Changed
- PHPStan refuses an import of a class of another Masilia package (the rule of the layers of `masilia/ibexa-dev-tools` 0.2): a package uses another through its contracts. `masilia/ibexa-dev-tools` is `^0.2`.

### Changed
- The code is formatted by PHP CS Fixer and refactored by Rector with the presets of `masilia/ibexa-dev-tools` (`@Symfony`, PHP 8.3, typed constants, attributes of Symfony), and the CI checks both. No behaviour changes.

### Changed
- PHPStan runs at level 8 with the strict rules (the shared configuration of `masilia/ibexa-dev-tools`, a development dependency), with no baseline.
- **Breaking:** requires `masilia/ibexa-ai` `^3.0` (it was `^2.0 || ^3.0`): the lower bound was not tested, and a `--prefer-lowest` run is now part of the CI.

### Fixed
- The finish reason of a request is read only from an assistant message (`stopReason()` is a method of `AssistantMessage`, not of the base `Message` that the provider response declares): for any other message it is null, where it used to be an error.
- The suggestion routes say clearly that no siteaccess matched, instead of failing on a null.
- `SuggestionRequest` no longer checks at run time that `siblingFields` holds `SiblingField` objects: its type says so, and nothing in the package builds it any other way.

## [0.3.0] - 2026-11-26

### Changed
- **Breaking:** requires `masilia/ibexa-admin-kit` `^0.2` (it was `^0.1.6`); update the two together, see [UPGRADE.md](UPGRADE.md). It also works with `masilia/ibexa-ai` 3.
- `masilia/ibexa-admin-kit` is a direct requirement (it was installed through `masilia/ibexa-ai`), and the copies of its helpers in `shared/` (`ids`, `icons`, `notify`, `admin`) are gone: the suggestion window imports the kit's, with `csrfHeaders` for the requests that carried only the token. It needs `masilia/ibexa-admin-kit` `^0.2`.

## [0.2.6] - 2026-11-20

### Added
- Docs: a *Stay informed* section in the README: how to be told of new releases (GitHub Watch, the releases feed, `composer outdated`, Dependabot) and where to read what changes.

## [0.2.5] - 2026-11-19

### Added
- Docs: a *With Symfony Flex* section in the README and in the skill: the Masilia recipes (`MasiliaLabs/recipes`) enable the bundle and write its route and config files on `composer require`.

## [0.2.4] - 2026-11-19

### Fixed
- Install docs: the admin is built with `php bin/console ibexa:encore:compile` (`yarn encore dev --config-name ibexa` does not exist on a blank project); README and skill corrected.

## [0.2.3] - 2026-11-19

### Added
- An agent skill, `skills/masilia-ibexa-ai-editor`, for AI coding agents that work with the package; the README says how to install it.

### Changed
- The Masilia dependencies come from Packagist: the `repositories` entries of `composer.json` are gone.

## [0.2.2] - 2026-11-17

### Changed
- Declares the dependencies the code uses directly; examples and test fixtures are neutral.

## [0.2.1] - 2026-11-15

### Fixed
- The image model gets a brief (subject, what the item is about, no text, screenshot or interface) instead of a list of form fields.

## [0.2.0] - 2026-11-14

### Changed
- **Breaking:** the admin controllers are Ibexa's (access checks, admin routes in the siteaccess group, the admin's CSRF token); the implementation moves to `src/lib`; requires `masilia/ibexa-ai` `^2.0`.

## [0.1.0] - 2026-11-14

First release: split from `masilia/ibexa-ai`. AI help in the content editing form: a suggestion for each field and image generation. It uses only the contracts of the OS.

[Unreleased]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.3.0...HEAD
[0.3.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.6...0.3.0
[0.2.6]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.5...0.2.6
[0.2.5]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.4...0.2.5
[0.2.4]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.3...0.2.4
[0.2.3]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/releases/tag/0.1.0
