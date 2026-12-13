# Changelog

All notable changes to `ms_faq` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-12-13

### Added

- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("FAQ - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages`, replacing the deprecated `ext_emconf.php` data.
- GitHub Actions CI aligned with `typo3-mcp-server`: PHPStan matrix over PHP 8.3/8.4 × TYPO3 13.4/14.3, Composer dependency audit, PHPCS, PHPUnit matrix and a coverage summary.
- `.gitattributes` excluding development files from distribution archives.

### Changed

- Development dependencies (PHPStan and its extensions, PHPUnit, ShipMonk rules, Slevomat coding standard) updated to their newest versions installable on PHP 8.3.

### Fixed

- `ext_emconf.php` and `composer.json` (`extra.typo3/cms.version`) declare version 1.1.0, matching the latest release; they still said 1.0.0.

### Security

- Minimum TYPO3 version raised from 13.4.24 / 14.1.0 to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories (latest batch 2026-11-17, e.g. CVE-2026-125161).

## [1.1.0] - 2026-03-23

### Added

- **Ordering** FlexForm option for the FAQ content element: top questions first then manual sorting (default), manual sorting only, by UID, or alphabetically. The ordering also applies when *Show only top* is enabled. Labels in English, Czech and German.
- Database indexes on `sorting` and `top` for questions and on `sorting` for answers.
- Unit tests for the `Question` and `Answer` domain models, with `phpunit.xml` and a `Tests` autoload namespace.

### Fixed

- Answers can now be translated: the answer table gets the language fields (`sys_language_uid`, `l10n_parent`, `l10n_diffsource`) and a Language tab in the backend form.
- The "No questions found." frontend message moved to a new `locallang.xlf` (EN, CS, DE) so it is translated correctly in the frontend.
- The TypoScript Set now declares the `plugin.tx_msfaq_faq.view.templateRootPath`, `partialRootPath` and `layoutRootPath` constants used by its setup.

## [1.0.0] - 2026-03-21

Initial release of the FAQ extension for TYPO3.

### Added

- **FAQ** content element plugin (`FaqController::list`) rendering questions as a pure-CSS accordion using `<details>`/`<summary>`, without JavaScript.
- Domain models `Question` (title, optional perex, system categories, *top* and *always open* flags) and `Answer` (inline RTE content records), with TCA, icons and a `QuestionRepository`.
- Manual drag & drop sorting of questions and answers in the backend; questions marked as *top* are listed first.
- FlexForm options: **Show only top** to list only pinned questions, and **Template layout** to switch between layouts registered via Page TSconfig (`tx_msfaq.templateLayouts`) or `$GLOBALS['TYPO3_CONF_VARS']['EXT']['ms_faq']['templateLayouts']`.
- Automatic `FAQPage` schema.org JSON-LD output for the displayed questions and answers.
- TypoScript Site Set **FAQ** with overridable template, partial and layout paths and a minimal stylesheet.
- Language labels in English, Czech and German.

### Requirements

- PHP 8.3 or newer.
- TYPO3 13.4 or 14.x.

[1.1.1]: https://github.com/marekskopal/typo3-faq/releases/tag/v1.1.1
[1.1.0]: https://github.com/marekskopal/typo3-faq/releases/tag/v1.1.0
[1.0.0]: https://github.com/marekskopal/typo3-faq/releases/tag/v1.0.0
