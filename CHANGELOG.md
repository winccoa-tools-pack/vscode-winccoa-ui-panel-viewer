# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.6] - 2026-12-23

### Added

- Enhance Dependabot auto-merge workflow with patch approval and labeling (#82)
- Add rebase-open-prs workflow (#59)

### Fixed

- bump typescript-eslint to a version that supports TypeScript 6 (#105)
- auto-merge major Dependabot updates (#118)
- update GitHub token secret from GH_TOKEN to GH_PAT in rebase-open-prs workflow
- update GitHub token secret in rebase-open-prs workflow

### Changed

- deps-dev(deps-dev): bump glob from 13.0.6 to 14.0.6 (#114)
- deps-dev(deps-dev): bump the typescript group across 1 directory with 2 updates (#109)
- deps-dev(deps-dev): bump qs from 6.15.2 to 6.17.2 (#117)
- bump @winccoa-tools-pack/npm-winccoa-core (#107)
- bump css-what and @vscode/vsce (#110)
- bump smol-toml and markdownlint-cli (#116)
- deps-dev(deps-dev): bump terser from 5.46.0 to 5.51.4 (#112)
- deps-dev(deps-dev): bump @vscode/test-cli (#108)
- add pull request activity labels (#119)
- align .github with the template (workflows, rulesets, settings) (#104)
- deps-dev(deps-dev): bump globals from 17.4.0 to 17.11.0 (#69)
- DEPENDABOT_COMMAND_TOKEN
- auth
- remove
- hopefully works
- perm
- again dbg
- debug
- bump actions/github-script from 8 to 9 (#65)
- deps-dev(deps-dev): bump fast-uri from 3.1.0 to 3.1.6 (#81)
- deps-dev(deps-dev): bump brace-expansion from 1.1.12 to 1.1.18 (#80)
- deps-dev(deps-dev): bump @vscode/vsce from 3.7.1 to 3.9.1 (#66)
- bump uuid and @azure/identity (#68)
- bump js-yaml and markdownlint-cli (#79)
- deps-dev(deps-dev): bump typescript from 5.9.3 to 6.0.2 (#58)
- deps-dev(deps-dev): bump webpack-cli from 6.0.1 to 7.0.2 (#57)
- deps-dev(deps-dev): bump form-data from 4.0.5 to 4.0.6 (#75)
- deps-dev(deps-dev): bump the typescript group across 1 directory with 2 updates (#60)
- deps-dev(deps-dev): bump lodash from 4.17.23 to 4.18.1 (#62)
- deps-dev(deps-dev): bump tmp from 0.2.5 to 0.2.7 (#73)
- deps-dev(deps-dev): bump qs from 6.15.0 to 6.15.2 (#71)
- bump js-yaml and markdownlint-cli (#78)
- fix spelling errors and PR target branch (#67)
- bump picomatch from 2.3.1 to 2.3.2 (#53)

## [0.2.5] - 2026-03-26

### Added

- enhance panel file support by adding XML handling and refactoring project retrieval logic (#50)

## [0.2.4] - 2026-03-25

### Added

- performance hint setting (#20) (#46)

## [0.2.3] - 2026-03-24

### Changed

- address security advisories (#43)
- upmerge main to develop (#40)

## [0.2.2] - 2026-03-23

### Changed

- use org actions to unify workflows (#37)

## [0.2.1] - 2026-03-23

### Added

- unify workflows with org reusables (#34)
- add support for language detection from CTL extension and update extension dependencies (#25)

## [0.2.0] - 2026-03-08

### Added

- update panel viewer icons and add active state SVG
- add methods to list all loaded panel models and retrieve a specific model by path
- Implement virtual CTL provider for read-only script documents and enhance details pane
- Add details pane for properties and scripts in panel viewer
- Refactor command titles for clarity and update panels directory selection logic
- Enhance panel tree structure with directory support and improved item organization
- Update integration section with preview launcher and change detection features
- Implement change detection and version picker in panel viewer
- Enhance panel preview functionality and integrate project version detection
- Update extension identifiers and add panel conversion utilities

### Fixed

- remove unused path import in panelModel unit tests
- update package-lock.json to add peer dependencies and improve integration test formatting
- add missing endOfLine setting in Prettier configuration

### Changed

- icon
- add unit tests for panelModel, panelParser, and converter
- update README to reflect project name and improve description for the WinCC OA UI Panel Viewer
- streamline code formatting and improve readability in commands and panel details view

## [0.1.5] - 2026-02-23

### Added

- merge all the changes from child repositories (#73)
- Update extension metadata and add core integration (#57)
- Enhance CI/CD workflows and Git Flow validation
- add workflows for creating release branches and pre-release process

### Fixed

- update workflow references to use the correct path for versioning-tags-changelog-reusable.yml
- update PR body text for organization sync workflow
- correct file path for integration tests in configuration
- increase line length limit for better readability

### Changed

- bump actions/github-script from 7 to 8 (#74)
- deps-dev(deps-dev): bump typescript-eslint from 8.53.1 to 8.54.0 (#60)
- deps-dev(deps-dev): bump the testing group with 2 updates (#58)
- deps-dev(deps-dev): bump typescript-eslint from 8.52.0 to 8.53.0 (#53)
- deps-dev(deps-dev): bump prettier in the dev-tools group (#52)
- deps-dev(deps-dev): bump @types/node from 22.19.5 to 25.0.9 (#54)
- bump actions/github-script from 7 to 8 (#55)
- bump actions/setup-node from 4 to 6 (#56)
- upmerge main to develop (#51)
- Upmerge (#49)
- corrected
- remove broken files
- load test
- no prompt
- format
- remove unused imports and variables in example unit test
- fix example tests
- Update GitHub workflows for pre-release and release processes
- update CI/CD workflows and improve linting, formatting, and testing steps
- sync gh org files to repository (#43)
- update package.json and remove webpack configuration
- CRLF
- Provide all the pipelines, docs configs which we need in an good temp… (#40)
- npm install
- deps-dev(deps-dev): bump eslint from 8.57.1 to 9.39.2 (#32)
- deps-dev(deps-dev): bump @types/node from 24.10.1 to 25.0.3 (#34)
- deps-dev(deps-dev): bump @typescript-eslint/parser from 6.21.0 to 8.51.0 (#39)
- Add actions to sync org and template files (#37)

## [Unreleased]
