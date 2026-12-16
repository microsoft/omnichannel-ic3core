# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed

- Replace the `release.yml` publish workflow with `npm-release.yml`. The workflow uses npm trusted publishing (OIDC) with provenance instead of `NPM_TOKEN`.
- Pushes to `main` publish `X.Y.Z-main.N.gSHA` prereleases to `next`. Each published build keeps a GitHub prerelease and tag so users can find its commit after `next` moves.
- Only a matching `vX.Y.Z` tag on a commit in the history of `main` or `hotfix/**` publishes to `latest`. Stable GitHub releases use the matching changelog section, not generated notes.
- Stable releases run one at a time. The workflow stops before publication if the candidate is older than npm `latest` or if it cannot read the current version.
- Pushes to `hotfix/**` publish `X.Y.Z-hotfix.N.gSHA` to the `hotfix` dist-tag. This keeps `X.Y.Z` available for the stable release.
- Add a `release-package` check to the pull request workflow and pin Node.js with `.nvmrc`.

## [0.1.6] - 2026-12-11

### Security

- Uptake axios `^1.22.0` (the first range whose `follow-redirects` floor is 1.16.2) and refresh the lockfile for cross-spawn, js-yaml, brace-expansion, browserslist, ws, @babel/core, minimatch and other transitive dependencies

### Changed

- Limit TypeScript ambient types to `node` and `jest` so the build does not parse newer `@babel/types` declarations that TypeScript 4.4 cannot read

### Fixed

- Parse chat service redirect origins using URL host validation and retain the current endpoint when a redirect location is rejected.

## [0.1.5] - 2025-03-11

### Security

- Uptake [axios@1.8.2](https://www.npmjs.com/package/axios/v/1.8.2)

## [0.1.4]

### Security

- Uptake [axios@1.7.4](https://www.npmjs.com/package/axios/v/1.7.4)

## [0.1.3] - 2023-11-10

### Security

- Uptake [axios@1.6.0](https://www.npmjs.com/package/axios/v/1.6.0)

## [0.1.2] - 2021-09-28

### Security

- Uptake [axios@0.21.4](https://www.npmjs.com/package/axios/v/0.21.4)
- Uptake [buffer@6.0.3](https://www.npmjs.com/package/buffer/v/6.0.3)
- Uptake [jest@27.2.2](https://www.npmjs.com/package/jest/v/27.2.2)
- Uptake [@types/jest@27.0.2](https://www.npmjs.com/package/@types/jest/v/27.0.2)
- Uptake [ts-jest@27.0.5](https://www.npmjs.com/package/ts-jest/v/27.0.5)
- Uptake [typescript@4.4.3](https://www.npmjs.com/package/typescript/v/4.4.3)
- Uptake [eslint@7.32.0](https://www.npmjs.com/package/eslint/v/7.32.0)
- Uptake [@typescript-eslint/eslint-plugin@4.32.0](https://www.npmjs.com/package/@typescript-eslint/eslint-plugin/v/4.32.0)
- Uptake [@typescript-eslint/parser@4.32.0](https://www.npmjs.com/package/@typescript-eslint/parser/v/4.32.0)

## [0.1.1] - 2021-02-16

### Security

- Fix eslint errors
- Uptake [axios@0.21.1](https://www.npmjs.com/package/axios/v/0.21.1)

### Changed

- Uptake [jest@26.6.3](https://www.npmjs.com/package/jest/v/26.6.3)

## [0.1.0] - 2020-09-21

### Added

- Initial release of Omnichannel IC3Core v0.1.0
