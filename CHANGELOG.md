# Changelog

All notable changes to `masilia/ibexa-ai-editor` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/) (before 1.0, a minor version may contain breaking changes).

## [Unreleased]

## [1.1.0] - 2026-12-20

### Added
- The AI help works on the SEO metas field under its new identifier `masilia_seo_metas` (`masilia:seo:migrate-field-type` of masilia/ibexa-seo moves a project to it), as it does on `novaseometas`: the suggestion buttons per meta, the whole-block suggestion and the preview. The identifier resolves to the same field (`SupportedField::SeoMetas`), the endpoint `/api/ai/field-types` lists the CSS class of both, and the scripts find the field of either class (`fieldTypes.js`, and the list the endpoint gives to the detection of the sibling-field buttons).

### Changed
- The `Admin scripts` job of the CI ignores the eight advisories of `api-platform/core` 4.1 (the line that `ibexa/rest` pins) on its runner, as the shared workflow does; it failed to resolve `masilia/ibexa-ai` since they were published.
- The shared CI and release workflows are pinned to `ibexa-dev-tools` 1.0.7 (the check of backward compatibility runs on PHP 8.4).

## [1.0.0] - 2026-12-06

First stable version. What a project can rely on, and what the next 1.x keep: the contracts, the configuration, the routes (imported into the admin) and the actions of the suggestion. The classes of `src/lib` and `src/bundle` are `@internal`. See [UPGRADE.md](UPGRADE.md) to move from 0.3.

### Changed
- Requires `masilia/ibexa-admin-kit` `^1.0` (it was `^0.2`), `masilia/ibexa-ai` `^3.1` (it was `^2.0 || ^3.0`: 3.1 is the first version that works with the kit 1.0, and the lower bound is proved by a `--prefer-lowest` run in the CI) and PHP `^8.3` (it was `>=8.3`, which also allowed PHP 9). Update them together: `composer update masilia/ibexa-ai-editor masilia/ibexa-ai masilia/ibexa-admin-kit`, then rebuild the admin (`php bin/console ibexa:encore:compile`) and hard-reload the editing form. The admin scripts import the kit from its entry points; nothing changes on the page.
- The classes of the library (`src/lib`) and of the bundle (`src/bundle`) are marked `@internal`, with the exception of the bundle class: what a project can rely on is the contracts, the configuration, the console commands, the routes and the Twig functions, as it always was. Nothing changes at run time.
- The code is formatted by PHP CS Fixer and refactored by Rector with the presets of `masilia/ibexa-dev-tools` 1.0 (`@Symfony`, PHP 8.3, typed constants, attributes of Symfony), PHPStan runs at level 8 with the strict rules, with no baseline, and refuses an import of a class of another Masilia package (a package uses another through its contracts). The tools come from Packagist (no `repositories` entry is left), the shared workflows are pinned to a tag, the imports of the kit are checked, and the comparison with the previous version (`roave/backward-compatibility-check`) now stops a release that breaks the API without saying so.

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

[Unreleased]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/1.1.0...HEAD
[1.1.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.3.0...1.0.0
[0.3.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.6...0.3.0
[0.2.6]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.5...0.2.6
[0.2.5]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.4...0.2.5
[0.2.4]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.3...0.2.4
[0.2.3]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/MasiliaLabs/ibexa-ai-editor/releases/tag/0.1.0
