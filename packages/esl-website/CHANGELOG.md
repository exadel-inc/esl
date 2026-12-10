## 7.0.0-beta.5 (2026-12-10)

### 🚀 Features

- **esl-tab:** update page examples with correct a11y roles ([3ccbe26bb](https://github.com/exadel-inc/esl/commit/3ccbe26bb))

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

### 💅 Refactors

- **site:** update to new esl-scrollbar API ([eb1c398c4](https://github.com/exadel-inc/esl/commit/eb1c398c4))

## 7.0.0-beta.1 (2026-08-26)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 7.0.0-beta.0 (2026-08-20)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.3.1 (2026-08-18)

### 🔧 Dependencies & tech updates

- preparation to switch to CSS only output ([#4001](https://github.com/exadel-inc/esl/pull/4001))
- maintenance and internal dependencies updates ([112bbf097](https://github.com/exadel-inc/esl/commit/112bbf097))

## 6.3.0 (2026-08-13)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))
- **esl-animate:** add media query based condition to disable animation ([bac74ba71](https://github.com/exadel-inc/esl/commit/bac74ba71))

### Documentation updates

- **esl-sticky-box:** create examples page ([686659360](https://github.com/exadel-inc/esl/commit/686659360))

## 6.3.0-beta.4 (2026-08-05)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.3.0-beta.3 (2026-07-29)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.3.0-beta.2 (2026-07-27)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))

### Documentation updates

- **esl-sticky-box:** create examples page ([686659360](https://github.com/exadel-inc/esl/commit/686659360))

## 6.3.0-beta.1 (2026-07-16)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.3.0-beta.0 (2026-07-07)

### 🚀 Features

- **esl-animate:** add media query based condition to disable animation ([bac74ba71](https://github.com/exadel-inc/esl/commit/bac74ba71))

## 6.2.0 (2026-06-23)

### 🚀 Features

- ootb AI skills for @exadel/esl core module ([dea17163e](https://github.com/exadel-inc/esl/commit/dea17163e))
- major TS6 compatibility ([9b505cc27](https://github.com/exadel-inc/esl/commit/9b505cc27))
- **esl-carousel:** rework and simplify autoplay plugin API - separate contol mixin + (optional) lightweight state mixin ([53337c6ac](https://github.com/exadel-inc/esl/commit/53337c6ac))

### 💅 Refactors

- **esl-carousel:** deduplicate autoplay events, update subscriptions strategy ([9fbadc614](https://github.com/exadel-inc/esl/commit/9fbadc614))

### Documentation updates

- **esl-match-height:** update sample to relevant one ([6af4cf7da](https://github.com/exadel-inc/esl/commit/6af4cf7da))
- **esl-match-height:** `ESLMatchHeightMixin` documentation and example ([9df5acef5](https://github.com/exadel-inc/esl/commit/9df5acef5))

## 6.2.0-beta.1 (2026-06-08)

### Documentation updates

- **esl-match-height:** update sample to relevant one ([6af4cf7da](https://github.com/exadel-inc/esl/commit/6af4cf7da))
- **esl-match-height:** `ESLMatchHeightMixin` documentation and example ([9df5acef5](https://github.com/exadel-inc/esl/commit/9df5acef5))

## 6.2.0-beta.0 (2026-06-08)

### 🚀 Features

- **esl-carousel:** rework and simplify autoplay plugin API - separate contol mixin + (optional) lightweight state mixin ([53337c6ac](https://github.com/exadel-inc/esl/commit/53337c6ac))

### 💅 Refactors

- **esl-carousel:** deduplicate autoplay events, update subscriptions strategy ([9fbadc614](https://github.com/exadel-inc/esl/commit/9fbadc614))

## 6.1.0 (2026-05-13)

### 🩹 Fixes

- **site:** align function typings with strictFunctionTypes ([35dfbc389](https://github.com/exadel-inc/esl/commit/35dfbc389))

### 💅 Refactors

- **esl-utils:** update @attr decorator parser type to support safe and nullable overloads ([44f255856](https://github.com/exadel-inc/esl/commit/44f255856))

# 6.0.0 (2026-04-28)

### 🚀 Features

- **ui-playground:** public release 6.0.0 for `@exadel/ui-playground` ([d58239631](https://github.com/exadel-inc/esl/commit/d58239631))
- **site:** add new skills page with copy-to-clipboard functionality ([71be30cbc](https://github.com/exadel-inc/esl/commit/71be30cbc))
- **esl-anchornav:** add abstract data support for anchor info ([e1ddf7518](https://github.com/exadel-inc/esl/commit/e1ddf7518))
- **esl-anchornav:** add out of the box support for nested navfix default styles ([a287ad803](https://github.com/exadel-inc/esl/commit/a287ad803))
- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))
- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))
- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))

### 💅 Refactors

- **site:** fix page rendering and copilot notes ([567f2d382](https://github.com/exadel-inc/esl/commit/567f2d382))
- **esl-image:** officially deprecate `ESLImage` ([4555b6d71](https://github.com/exadel-inc/esl/commit/4555b6d71))
- simplify internal ESL code using ootb find api ([b25c545fc](https://github.com/exadel-inc/esl/commit/b25c545fc))
- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))

### Documentation updates

- small update in contributor table ([89fd070d4](https://github.com/exadel-inc/esl/commit/89fd070d4))
- update AGENTS.md with more direct instruction to investigate existing code ([94bc9e1e9](https://github.com/exadel-inc/esl/commit/94bc9e1e9))
- **site:** undraft release 6.0.0 notes ([17e0de259](https://github.com/exadel-inc/esl/commit/17e0de259))
- mark skills page draft for now ([aa9f8b2df](https://github.com/exadel-inc/esl/commit/aa9f8b2df))
- rework and optimize AGENTS.md file ([740f4834c](https://github.com/exadel-inc/esl/commit/740f4834c))
- rework basic skills ([6f660c9e3](https://github.com/exadel-inc/esl/commit/6f660c9e3))
- overall updates in AGENTS.md and skills site page ([210a73660](https://github.com/exadel-inc/esl/commit/210a73660))
- add AI skills documentation and skills for base custom tag and attribute ([00778fdbc](https://github.com/exadel-inc/esl/commit/00778fdbc))
- add AGENTS.md for ESL codebase guide ([b7348c46b](https://github.com/exadel-inc/esl/commit/b7348c46b))
- **esl-line-clamp:** provide examples for `ESLLineClampAlt` and `ESLLineClampToggler` ([09b1aa5f7](https://github.com/exadel-inc/esl/commit/09b1aa5f7))
- **site:** update ui-playground introduction doc ([a3d49b5cc](https://github.com/exadel-inc/esl/commit/a3d49b5cc))

## 6.0.0-beta.8 (2026-04-27)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.0.0-beta.7 (2026-04-21)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.0.0-beta.6 (2026-04-16)

### 🚀 Features

- **esl-anchornav:** add abstract data support for anchor info ([e1ddf7518](https://github.com/exadel-inc/esl/commit/e1ddf7518))
- **esl-anchornav:** add out of the box support for nested navfix default styles ([a287ad803](https://github.com/exadel-inc/esl/commit/a287ad803))
- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))

### 💅 Refactors

- **esl-image:** officially deprecate `ESLImage` ([4555b6d71](https://github.com/exadel-inc/esl/commit/4555b6d71))
- simplify internal ESL code using ootb find api ([b25c545fc](https://github.com/exadel-inc/esl/commit/b25c545fc))
- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))

### Documentation updates

- **site:** update ui-playground introduction doc ([a3d49b5cc](https://github.com/exadel-inc/esl/commit/a3d49b5cc))

## 6.0.0-beta.5 (2026-01-22)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.0.0-beta.4 (2026-01-20)

### 🚀 Features

- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))

## 6.0.0-beta.3 (2026-01-14)

### 🚀 Features

- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))

### Documentation updates

- **esl-line-clamp:** provide examples for `ESLLineClampAlt` and `ESLLineClampToggler` ([09b1aa5f7](https://github.com/exadel-inc/esl/commit/09b1aa5f7))

## 6.0.0-beta.2 (2025-11-03)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 6.0.0-beta.1 (2025-10-22)

### 🚀 Features

- **esl-carousel:** add esl carousel info element helper ([f162d2a5a](https://github.com/exadel-inc/esl/commit/f162d2a5a))

### 🩹 Fixes

- **site:** homepage newsline truncation fixed with esl-line-clamp ([f64e18110](https://github.com/exadel-inc/esl/commit/f64e18110))
- **site:** added table gaps in md pages; added table container for scrolling on mobile devices ([79df341f2](https://github.com/exadel-inc/esl/commit/79df341f2))

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))

## 5.15.0 (2025-10-22)

### 🚀 Features

- **esl-carousel:** add esl carousel info element helper ([f162d2a5a](https://github.com/exadel-inc/esl/commit/f162d2a5a))

### 🩹 Fixes

- **site:** homepage newsline truncation fixed with esl-line-clamp ([f64e18110](https://github.com/exadel-inc/esl/commit/f64e18110))
- **site:** added table gaps in md pages; added table container for scrolling on mobile devices ([79df341f2](https://github.com/exadel-inc/esl/commit/79df341f2))

## 6.0.0-beta.0 (2025-09-29)

### 🚀 Features

- **ui-playground:** default attribute settings ([7ee27aad1](https://github.com/exadel-inc/esl/commit/7ee27aad1))

### 💅 Refactors

- **site:** playground demo logo update ([62d1d8b34](https://github.com/exadel-inc/esl/commit/62d1d8b34))
- **site:** playground home page ([7b71b9f15](https://github.com/exadel-inc/esl/commit/7b71b9f15))

### Documentation updates

- **site:** add detailed site ESL TS Decorators documentation ([e792a2e57](https://github.com/exadel-inc/esl/commit/e792a2e57))


## 5.14.0 (2025-09-30)

### 🚀 Features

- **ui-playground:** default attribute settings ([7ee27aad1](https://github.com/exadel-inc/esl/commit/7ee27aad1))

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))
- **site:** move header titles to the actual collection ([f780c38db](https://github.com/exadel-inc/esl/commit/f780c38db))
- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** remove unused sidebar logo ([1c676738f](https://github.com/exadel-inc/esl/commit/1c676738f))
- **site:** add empty line ([1c77e2f7f](https://github.com/exadel-inc/esl/commit/1c77e2f7f))
- **site:** remove unused images ([6d62abf25](https://github.com/exadel-inc/esl/commit/6d62abf25))
- **site:** remove unused tags ([05c77d33f](https://github.com/exadel-inc/esl/commit/05c77d33f))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add automated brakpoints on sidebar, adjust playground examples ([fdd2aebfc](https://github.com/exadel-inc/esl/commit/fdd2aebfc))
- **site:** add rulers in sidebar ([54454cc1a](https://github.com/exadel-inc/esl/commit/54454cc1a))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))
- **site:** playground demo logo update ([62d1d8b34](https://github.com/exadel-inc/esl/commit/62d1d8b34))
- **site:** playground home page ([7b71b9f15](https://github.com/exadel-inc/esl/commit/7b71b9f15))

### Documentation updates

- **site:** add detailed site ESL TS Decorators documentation ([e792a2e57](https://github.com/exadel-inc/esl/commit/e792a2e57))
- add detailed TSX support guide ([dee009e76](https://github.com/exadel-inc/esl/commit/dee009e76))


## 5.14.0-beta.0 (2025-09-19)

### 💅 Refactors

- **site:** move header titles to the actual collection ([f780c38db](https://github.com/exadel-inc/esl/commit/f780c38db))
- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** remove unused sidebar logo ([1c676738f](https://github.com/exadel-inc/esl/commit/1c676738f))
- **site:** add empty line ([1c77e2f7f](https://github.com/exadel-inc/esl/commit/1c77e2f7f))
- **site:** remove unused tags ([05c77d33f](https://github.com/exadel-inc/esl/commit/05c77d33f))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add automated brakpoints on sidebar, adjust playground examples ([fdd2aebfc](https://github.com/exadel-inc/esl/commit/fdd2aebfc))
- **site:** add rulers in sidebar ([54454cc1a](https://github.com/exadel-inc/esl/commit/54454cc1a))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))

### Documentation updates

- add detailed TSX support guide ([dee009e76](https://github.com/exadel-inc/esl/commit/dee009e76))

## 5.13.0 (2025-09-05)

This was a version bump only for esl-website to align it with other projects, there were no code changes.

## 5.12.0 (2025-08-29)

### 🚀 Features

- **esl-line-clamp:** add an attribute to specify mask to use tuple string of values ([995b25cf4](https://github.com/exadel-inc/esl/commit/995b25cf4))

### 🩹 Fixes

- `esl` package should contain actual version info in global scope ([23fb7686f](https://github.com/exadel-inc/esl/commit/23fb7686f))

### Documentation updates

- **esl-line-clamp:** fix typo and inconsistencies ([6a4743e40](https://github.com/exadel-inc/esl/commit/6a4743e40))

## 5.11.0 (2025-08-15)

### 🚀 Features

- **ui-playground:** squashed ui-playground repository version https://github.com/exadel-inc/ui-playground.git ([c5856a4f0](https://github.com/exadel-inc/esl/commit/c5856a4f0))

### 💅 Refactors

- **site:** add empty space at news title end ([1d6bee779](https://github.com/exadel-inc/esl/commit/1d6bee779))
- **site:** refactor new label with mixin approach ([51a27fff2](https://github.com/exadel-inc/esl/commit/51a27fff2))
- **site:** news section labels refresh ([01912dfec](https://github.com/exadel-inc/esl/commit/01912dfec))
- **site:** update site example for esl-carousel-autoplay plugin ([f5b0aaead](https://github.com/exadel-inc/esl/commit/f5b0aaead))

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

**Note:** Version bump only for package @exadel/esl-website





# [5.9.0](https://github.com/exadel-inc/esl/compare/v5.8.1...v5.9.0) (2025-07-10)

**Note:** Version bump only for package @exadel/esl-website





## [5.8.1](https://github.com/exadel-inc/esl/compare/v5.8.0...v5.8.1) (2025-06-26)

**Note:** Version bump only for package @exadel/esl-website





# [5.8.0](https://github.com/exadel-inc/esl/compare/v5.7.1...v5.8.0) (2025-06-16)


### Features

* **esl-carousel:** support for proactive `container-class` handling using 'esl-carousel-class-behavior' plugin ([152a9fe](https://github.com/exadel-inc/esl/commit/152a9fe909a398f268dc5de8c6bd136ae7733d30))
* **esl-tab:** default `no-target` attribute styles to hide inactive tab ([1198795](https://github.com/exadel-inc/esl/commit/1198795c6697e3c3303bf17dd483c725d0b3e6e9))





## [5.7.1](https://github.com/exadel-inc/esl/compare/v5.7.0...v5.7.1) (2025-06-10)

**Note:** Version bump only for package @exadel/esl-website





# [5.7.0](https://github.com/exadel-inc/esl/compare/v5.6.0...v5.7.0) (2025-06-09)

**Note:** Version bump only for package @exadel/esl-website





# [5.6.0](https://github.com/exadel-inc/esl/compare/v5.5.0...v5.6.0) (2025-06-03)

**Note:** Version bump only for package @exadel/esl-website





# [5.5.0](https://github.com/exadel-inc/esl/compare/v5.4.0...v5.5.0) (2025-06-02)


### Bug Fixes

* **esl-animate:** fix esl-animate does not work with repeat + ratio 1 ([3ff2221](https://github.com/exadel-inc/esl/commit/3ff222138ed3baaecf54ffe191920c416c3e8f9b))


### Features

* **esl-carousel:** introduce separate CSS based renderers (slide and fade one) ([6f9eb35](https://github.com/exadel-inc/esl/commit/6f9eb35ee73e6ca4eb30e67f0ad571ad9305e132))





# [5.4.0](https://github.com/exadel-inc/esl/compare/v5.3.2...v5.4.0) (2025-04-28)

**Note:** Version bump only for package @exadel/esl-website





## [5.3.2](https://github.com/exadel-inc/esl/compare/v5.3.1...v5.3.2) (2025-04-09)

**Note:** Version bump only for package @exadel/esl-website





## [5.3.1](https://github.com/exadel-inc/esl/compare/v5.3.0...v5.3.1) (2025-03-26)

**Note:** Version bump only for package @exadel/esl-website





# [5.3.0](https://github.com/exadel-inc/esl/compare/v5.2.0...v5.3.0) (2025-03-26)

**Note:** Version bump only for package @exadel/esl-website
