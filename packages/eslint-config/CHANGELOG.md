## 7.0.0-beta.5 (2026-12-10)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 7.0.0-beta.4 (2026-12-07)

### 💅 Refactors

- ⚠️  **eslint-config:** min version of eslint bumped to v10 ([4ea63fc43](https://github.com/exadel-inc/esl/commit/4ea63fc43))

### 🔧 Dependencies & tech updates

- ⚠️  **deps-dev:** update stylelint to 18 ([bb1eb6955](https://github.com/exadel-inc/esl/commit/bb1eb6955))
- **deps-dev:** update @stylistic/eslint-plugin to 6.1.0 ([4b3dec50e](https://github.com/exadel-inc/esl/commit/4b3dec50e))
- **deps:** update codejar to 5.0.0 ([f71b06315](https://github.com/exadel-inc/esl/commit/f71b06315))
- **deps:** update patch and minor dependencies ([e8f40fd76](https://github.com/exadel-inc/esl/commit/e8f40fd76))
- **deps:** bump cross-spawn from 7.0.6 to 7.1.2 ([fb3abb2f4](https://github.com/exadel-inc/esl/commit/fb3abb2f4))
- **deps:** bump terser from 5.46.2 to 5.51.4 ([0fd803a50](https://github.com/exadel-inc/esl/commit/0fd803a50))
- **deps:** bump glob from 14.0.4 to 14.0.7 ([639fea37f](https://github.com/exadel-inc/esl/commit/639fea37f))
- **deps:** bump eslint-plugin-sonarjs from 4.2.2 to 4.2.3 ([4d1ba8a03](https://github.com/exadel-inc/esl/commit/4d1ba8a03))
- **deps:** bump typescript-eslint from 8.72.1 to 8.74.0 ([c2c2957de](https://github.com/exadel-inc/esl/commit/c2c2957de))
- **deps:** bump image-meta from 0.2.2 to 0.3.1 ([dcd9b576d](https://github.com/exadel-inc/esl/commit/dcd9b576d))
- **deps:** bump eslint-plugin-tsdoc from 0.5.3 to 0.5.4 ([f896f300e](https://github.com/exadel-inc/esl/commit/f896f300e))
- **deps:** bump jsdom from 30.1.0 to 30.1.2 ([df630705a](https://github.com/exadel-inc/esl/commit/df630705a))
- **deps:** bump typescript-eslint from 8.70.0 to 8.71.0 ([ff39193ca](https://github.com/exadel-inc/esl/commit/ff39193ca))
- **deps:** bump eslint-plugin-sonarjs from 4.2.0 to 4.2.1 ([aec9ffd0f](https://github.com/exadel-inc/esl/commit/aec9ffd0f))
- **deps:** bump out-url from 1.2.2 to 1.5.0 ([4626e6843](https://github.com/exadel-inc/esl/commit/4626e6843))
- **deps:** bump eslint-plugin-tsdoc from 0.5.2 to 0.5.3 ([54ae71dbc](https://github.com/exadel-inc/esl/commit/54ae71dbc))
- **deps:** bump jsdom from 30.0.1 to 30.1.0 ([5de4f03d7](https://github.com/exadel-inc/esl/commit/5de4f03d7))
- **deps:** bump typescript-eslint from 8.69.0 to 8.70.0 ([dd303c085](https://github.com/exadel-inc/esl/commit/dd303c085))
- **deps:** bump the nx group with 5 updates ([c24284fbb](https://github.com/exadel-inc/esl/commit/c24284fbb))
- **deps:** bump colord from 2.9.3 to 2.10.0 ([513832252](https://github.com/exadel-inc/esl/commit/513832252))
- **deps:** bump @playwright/test from 1.62.1 to 1.63.0 ([eb44c2b6b](https://github.com/exadel-inc/esl/commit/eb44c2b6b))
- **deps:** bump globals from 17.11.0 to 17.12.0 ([1d7616de4](https://github.com/exadel-inc/esl/commit/1d7616de4))
- **deps:** bump the nx group with 5 updates ([afd843e86](https://github.com/exadel-inc/esl/commit/afd843e86))
- **deps:** bump typescript-eslint from 8.68.0 to 8.69.0 ([5dba39c24](https://github.com/exadel-inc/esl/commit/5dba39c24))
- **deps:** bump the nx group with 5 updates ([731f01096](https://github.com/exadel-inc/esl/commit/731f01096))

### ⚠️  Breaking Changes

- **deps-dev:** update stylelint to 18  ([bb1eb6955](https://github.com/exadel-inc/esl/commit/bb1eb6955))
  @exadel/stylelint-config-esl now requires stylelint >=18.0.0
  (Node ^22.22.2 || ^24.15.0 || >=26) and no longer ships the custom/import
  plugin (@esl/import-type rule).
- **eslint-config:** min version of eslint bumped to v10  ([4ea63fc43](https://github.com/exadel-inc/esl/commit/4ea63fc43))
  min supported version of eslint is 10

## 7.0.0-beta.3 (2026-09-01)

### 🚀 Features

- **eslint-config:** add `consistent-type-imports` to codestyle rules ([3387cdefa](https://github.com/exadel-inc/esl/commit/3387cdefa))
- ⚠️  **esl-image:** remove deprecated esl-image component and module ([2abd97e2d](https://github.com/exadel-inc/esl/commit/2abd97e2d))

### 💅 Refactors

- complete migration to CSS export and remove Less build pipeline ([b8a06e7a2](https://github.com/exadel-inc/esl/commit/b8a06e7a2))

### 🔧 Dependencies & tech updates

- **deps:** bump the nx group with 5 updates ([e5f8bc71f](https://github.com/exadel-inc/esl/commit/e5f8bc71f))
- **deps:** bump typescript-eslint from 8.67.0 to 8.68.0 ([9d6ad5e81](https://github.com/exadel-inc/esl/commit/9d6ad5e81))

### ⚠️  Breaking Changes

- **esl-image:** remove deprecated esl-image component and module  ([2abd97e2d](https://github.com/exadel-inc/esl/commit/2abd97e2d))
  `<esl-image>` component and `@exadel/esl/modules/esl-image` module have been removed. Use native `<img>` / `<picture>` elements, `@exadel/esl/modules/esl-image-utils`, and `esl-lazy-template` instead.

## 7.0.0-beta.2 (2026-08-31)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 7.0.0-beta.1 (2026-08-26)

### 📄 Documentation updates

- **eslint-config:** update information about used plugins ([ea01bd95f](https://github.com/exadel-inc/esl/commit/ea01bd95f))

## 7.0.0-beta.0 (2026-08-20)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.3.1 (2026-08-18)

### 🔧 Dependencies & tech updates

- preparation to switch to CSS only output ([#4001](https://github.com/exadel-inc/esl/pull/4001))
- maintenance and internal dependencies updates ([112bbf097](https://github.com/exadel-inc/esl/commit/112bbf097))

## 6.3.0 (2026-08-13)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))

## 6.3.0-beta.4 (2026-08-05)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.3.0-beta.3 (2026-07-29)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.3.0-beta.2 (2026-07-27)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))

## 6.3.0-beta.1 (2026-07-16)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.3.0-beta.0 (2026-07-07)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.2.0 (2026-06-23)

### 🚀 Features

- ootb AI skills for @exadel/esl core module ([dea17163e](https://github.com/exadel-inc/esl/commit/dea17163e))
- major TS6 compatibility ([9b505cc27](https://github.com/exadel-inc/esl/commit/9b505cc27))

## 6.2.0-beta.1 (2026-06-08)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.2.0-beta.0 (2026-06-08)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.1.0 (2026-05-13)

### 🚀 Features

- **eslint-config:** introduce `no-implicit-this` rule for a strict set of eslint-config-esl ([a9570137f](https://github.com/exadel-inc/esl/commit/a9570137f))

# 6.0.0 (2026-04-28)

### 🚀 Features

- **ui-playground:** public release 6.0.0 for `@exadel/ui-playground` ([d58239631](https://github.com/exadel-inc/esl/commit/d58239631))
- **site:** add new skills page with copy-to-clipboard functionality ([71be30cbc](https://github.com/exadel-inc/esl/commit/71be30cbc))
- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))
- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))
- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))
- ⚠️  **eslint-config:** has embedded support of esl/custom linting ([452669ada](https://github.com/exadel-inc/esl/commit/452669ada))

### 💅 Refactors

- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))
- ⚠️  remove deprecated properties and methods across ESL ([e36e19f56](https://github.com/exadel-inc/esl/commit/e36e19f56))

### Documentation updates

- small update in contributor table ([89fd070d4](https://github.com/exadel-inc/esl/commit/89fd070d4))
- update AGENTS.md with more direct instruction to investigate existing code ([94bc9e1e9](https://github.com/exadel-inc/esl/commit/94bc9e1e9))
- rework and optimize AGENTS.md file ([740f4834c](https://github.com/exadel-inc/esl/commit/740f4834c))
- rework basic skills ([6f660c9e3](https://github.com/exadel-inc/esl/commit/6f660c9e3))
- overall updates in AGENTS.md and skills site page ([210a73660](https://github.com/exadel-inc/esl/commit/210a73660))
- add AI skills documentation and skills for base custom tag and attribute ([00778fdbc](https://github.com/exadel-inc/esl/commit/00778fdbc))
- add AGENTS.md for ESL codebase guide ([b7348c46b](https://github.com/exadel-inc/esl/commit/b7348c46b))

### ⚠️  Breaking Changes

- **eslint-config:** has embedded support of esl/custom linting  ([452669ada](https://github.com/exadel-inc/esl/commit/452669ada))
  the `@exadel/eslint-plugin-esl` no longer required and out of support, use `@exadel/eslint-config-esl` capabilities instead
  Fixmsg commit for cfdb9d699b84ff546f494c252b826f761a178103
- remove deprecated properties and methods across ESL  ([e36e19f56](https://github.com/exadel-inc/esl/commit/e36e19f56))
  `ESLAlert.defaultConfig` removed (use `ESLAlert.DEFAULT_PARAMS` instead)
  BREAKING CHANGE: `ESLIntersectionEvent.type`, `ESLElementResizeEvent.type`, `ESLSwipeGestureEvent.type` and `ESLWheelEvent.type` removed
  BREAKING CHANGE: `ESLEventUtils.getAutoDescriptors` removed (use `ESLEventUtils.descriptors(host, {auto: true})` instead)
  BREAKING CHANGE: `ESLEnvShortcuts` alias for `ESLMediaShortcuts` removed
  BREAKING CHANGE: `ESLMediaShortcuts.add` and `ESLMediaShortcuts.set` removed (use `ESLMediaShortcuts.set` instead)
  BREAKING CHANGE: `PromiseUtils` removed, use individual methods instead
  BREAKING CHANGE: `RTLScroll`, `ScrollType`, `testRTLScrollType` removed (IE, Edge < 14 are no longer in support list)
  BREAKING CHANGE: `isBot` check removed (no longer works)
  BREAKING CHANGE: `DeviceDetector` removed, use individual checks instead
  BREAKING CHANGE: `flat` removed, use ootb `Array.prototype.flat`
  BREAKING CHANGE: `UID`, `ArrayUtils`, `ObjectUtils`, `FormatUtils`, `FunctionUtils` removed, use individual methods of the modules

## 6.0.0-beta.8 (2026-04-27)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.0.0-beta.7 (2026-04-21)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.0.0-beta.6 (2026-04-16)

### 🚀 Features

- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))

### 💅 Refactors

- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))

## 6.0.0-beta.5 (2026-01-22)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.0.0-beta.4 (2026-01-20)

### 🚀 Features

- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))

## 6.0.0-beta.3 (2026-01-14)

### 🚀 Features

- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))

## 6.0.0-beta.2 (2025-11-03)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.0.0-beta.1 (2025-10-22)

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))

## 5.15.0 (2025-10-22)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 6.0.0-beta.0 (2025-09-29)

### 🚀 Features

- ⚠️  **eslint-config:** has embedded support of esl/custom linting ([452669ada](https://github.com/exadel-inc/esl/commit/452669ada))

### 💅 Refactors

- ⚠️  remove deprecated properties and methods across ESL ([e36e19f56](https://github.com/exadel-inc/esl/commit/e36e19f56))

### ⚠️  Breaking Changes

- **eslint-config:** the `@exadel/eslint-plugin-esl` no longer required and out of support, use `@exadel/eslint-config-esl` capabilities instead


## 5.14.0 (2025-09-30)

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))
- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))


## 5.14.0-beta.0 (2025-09-19)

### 💅 Refactors

- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))

## 5.13.0 (2025-09-05)

This was a version bump only for eslint-config to align it with other projects, there were no code changes.

## 5.12.0 (2025-08-29)

### 🩹 Fixes

- `esl` package should contain actual version info in global scope ([23fb7686f](https://github.com/exadel-inc/esl/commit/23fb7686f))

## 5.11.0 (2025-08-15)

### 🚀 Features

- **eslint-config:** extend test rules to `*.test-d.ts` files (type tests) ([10922c9ec](https://github.com/exadel-inc/esl/commit/10922c9ec))
- **ui-playground:** squashed ui-playground repository version https://github.com/exadel-inc/ui-playground.git ([c5856a4f0](https://github.com/exadel-inc/esl/commit/c5856a4f0))

### Documentation updates

- fix qlty (coverage, maintainability) badges ([5700cd927](https://github.com/exadel-inc/esl/commit/5700cd927))

## 5.10.0 (2025-07-28)

### 🚀 Features

- **esl-line-clamp:** introduce esl-line-clamp mixin to limit text content in the block ([fef05f07b](https://github.com/exadel-inc/esl/commit/fef05f07b))
- **deps:** bump @stylistic/stylelint-plugin from 3.1.3 to 4.0.0; the plugin now requires stylelint version 16.22.0 or higher. ([#3261](https://github.com/exadel-inc/esl/pull/3261))

# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [5.9.1](https://github.com/exadel-inc/esl/compare/v5.9.0...v5.9.1) (2025-07-22)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.9.0](https://github.com/exadel-inc/esl/compare/v5.8.1...v5.9.0) (2025-07-10)

**Note:** Version bump only for package @exadel/eslint-config-esl





## [5.8.1](https://github.com/exadel-inc/esl/compare/v5.8.0...v5.8.1) (2025-06-26)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.8.0](https://github.com/exadel-inc/esl/compare/v5.7.1...v5.8.0) (2025-06-16)


### Bug Fixes

* **eslint-config:** replace @stylistic/eslint-plugin-jsx rules with @stylistic/eslint-plugin embedded jsx support ([152d284](https://github.com/exadel-inc/esl/commit/152d28405f4341d164a004f5f117b63edebb2126))





## [5.7.1](https://github.com/exadel-inc/esl/compare/v5.7.0...v5.7.1) (2025-06-10)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.7.0](https://github.com/exadel-inc/esl/compare/v5.6.0...v5.7.0) (2025-06-09)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.6.0](https://github.com/exadel-inc/esl/compare/v5.5.0...v5.6.0) (2025-06-03)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.5.0](https://github.com/exadel-inc/esl/compare/v5.4.0...v5.5.0) (2025-06-02)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.4.0](https://github.com/exadel-inc/esl/compare/v5.3.2...v5.4.0) (2025-04-28)


### Features

* **eslint-config:** replace `eslint-import-plugin-x` with `eslint-import-plugin` ([431d078](https://github.com/exadel-inc/esl/commit/431d0788c9302b09569420e00f22cf693a9236fc))





## [5.3.2](https://github.com/exadel-inc/esl/compare/v5.3.1...v5.3.2) (2025-04-09)

**Note:** Version bump only for package @exadel/eslint-config-esl





## [5.3.1](https://github.com/exadel-inc/esl/compare/v5.3.0...v5.3.1) (2025-03-26)

**Note:** Version bump only for package @exadel/eslint-config-esl





# [5.3.0](https://github.com/exadel-inc/esl/compare/v5.2.0...v5.3.0) (2025-03-26)


### Bug Fixes

* **eslint-config:** fix import plugin configuration ([705dfd1](https://github.com/exadel-inc/esl/commit/705dfd15453252f866a064a2c3b00f81d3138a89))


### Features

* ESL repository migrated to classic monorepo structure; all processes now managed trough lerna ([f242051](https://github.com/exadel-inc/esl/commit/f242051df0dcc5a3562007cadf98c85344ed7eeb))
