## 7.0.0-beta.5 (2026-12-10)

This was a version bump only for uip to align it with other projects, there were no code changes.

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

- **ui-playground:** fix consumption of esl@7 ([fd0659434](https://github.com/exadel-inc/esl/commit/fd0659434))

## 7.0.0-beta.1 (2026-08-26)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 7.0.0-beta.0 (2026-08-20)

### 💅 Refactors

- **ui-playground:** update usage of esl output to CSS consumption ([910df8583](https://github.com/exadel-inc/esl/commit/910df8583))

## 6.3.1 (2026-08-18)

### 🔧 Dependencies & tech updates

- preparation to switch to CSS only output ([#4001](https://github.com/exadel-inc/esl/pull/4001))
- maintenance and internal dependencies updates ([112bbf097](https://github.com/exadel-inc/esl/commit/112bbf097))

## 6.3.0 (2026-08-13)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))

## 6.3.0-beta.4 (2026-08-05)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.3.0-beta.3 (2026-07-29)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.3.0-beta.2 (2026-07-27)

### 🚀 Features

- **esl-sticky-box:** introduce component to track sticky state of element with sticky positioning ([46598654b](https://github.com/exadel-inc/esl/commit/46598654b))

## 6.3.0-beta.1 (2026-07-16)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.3.0-beta.0 (2026-07-07)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.2.0 (2026-06-23)

### 🚀 Features

- ootb AI skills for @exadel/esl core module ([dea17163e](https://github.com/exadel-inc/esl/commit/dea17163e))
- major TS6 compatibility ([9b505cc27](https://github.com/exadel-inc/esl/commit/9b505cc27))

## 6.2.0-beta.1 (2026-06-08)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.2.0-beta.0 (2026-06-08)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.1.0 (2026-05-13)

### 🩹 Fixes

- **ui-playground:** align function typings with strictFunctionTypes ([a014f8944](https://github.com/exadel-inc/esl/commit/a014f8944))

### 💅 Refactors

- **esl-utils:** update @attr decorator parser type to support safe and nullable overloads ([44f255856](https://github.com/exadel-inc/esl/commit/44f255856))

# 6.0.0 (2026-04-28)

### 🚀 Features

- **ui-playground:** public release 6.0.0 for `@exadel/ui-playground` ([d58239631](https://github.com/exadel-inc/esl/commit/d58239631))
- **site:** add new skills page with copy-to-clipboard functionality ([71be30cbc](https://github.com/exadel-inc/esl/commit/71be30cbc))
- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))
- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))
- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))

### 💅 Refactors

- simplify internal ESL code using ootb find api ([b25c545fc](https://github.com/exadel-inc/esl/commit/b25c545fc))
- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))

### Documentation updates

- small update in contributor table ([89fd070d4](https://github.com/exadel-inc/esl/commit/89fd070d4))
- update AGENTS.md with more direct instruction to investigate existing code ([94bc9e1e9](https://github.com/exadel-inc/esl/commit/94bc9e1e9))
- rework and optimize AGENTS.md file ([740f4834c](https://github.com/exadel-inc/esl/commit/740f4834c))
- rework basic skills ([6f660c9e3](https://github.com/exadel-inc/esl/commit/6f660c9e3))
- overall updates in AGENTS.md and skills site page ([210a73660](https://github.com/exadel-inc/esl/commit/210a73660))
- add AI skills documentation and skills for base custom tag and attribute ([00778fdbc](https://github.com/exadel-inc/esl/commit/00778fdbc))
- add AGENTS.md for ESL codebase guide ([b7348c46b](https://github.com/exadel-inc/esl/commit/b7348c46b))
- **ui-playground:** small documentation fix ([239fdadfc](https://github.com/exadel-inc/esl/commit/239fdadfc))
- **site:** update ui-playground introduction doc ([a3d49b5cc](https://github.com/exadel-inc/esl/commit/a3d49b5cc))

## 6.0.0-beta.8 (2026-04-27)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.0.0-beta.7 (2026-04-21)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.0.0-beta.6 (2026-04-16)

### 🚀 Features

- **e2e:** legacy `snapshot-tests` module removed in flavor of new `esl-website-e2e` playwright based module ([58dbb5760](https://github.com/exadel-inc/esl/commit/58dbb5760))
- **e2e:** initial reimplementation of e2e tests on playwright - new module @exadel/esl-website-e2e created ([f7f39dacc](https://github.com/exadel-inc/esl/commit/f7f39dacc))

### 💅 Refactors

- simplify internal ESL code using ootb find api ([b25c545fc](https://github.com/exadel-inc/esl/commit/b25c545fc))
- **e2e:** add basic summary reporter based on previous implementation by alesun <alesun@exadel.com> ([65fabc7cb](https://github.com/exadel-inc/esl/commit/65fabc7cb))

### Documentation updates

- **ui-playground:** small documentation fix ([239fdadfc](https://github.com/exadel-inc/esl/commit/239fdadfc))
- **site:** update ui-playground introduction doc ([a3d49b5cc](https://github.com/exadel-inc/esl/commit/a3d49b5cc))

## 6.0.0-beta.5 (2026-01-22)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.0.0-beta.4 (2026-01-20)

### 🚀 Features

- **stylelint-config:** @exadel/stylelint-config-esl migrated to stylelint@17 ([b9864f39a](https://github.com/exadel-inc/esl/commit/b9864f39a))

## 6.0.0-beta.3 (2026-01-14)

### 🚀 Features

- **esl-incremental-scroll:** add incremental scroll utility ([ccd318697](https://github.com/exadel-inc/esl/commit/ccd318697))

## 6.0.0-beta.2 (2025-11-03)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 6.0.0-beta.1 (2025-10-22)

### 🚀 Features

- **ui-playground:** `uip-preview` ability to resize each snippet individually ([57da2d358](https://github.com/exadel-inc/esl/commit/57da2d358))
- **ui-playground:** theme class attribute to ease theme override ([f506170fc](https://github.com/exadel-inc/esl/commit/f506170fc))

### 🩹 Fixes

- **ui-playground:** duplicate theme toggle icon ([2e4c48454](https://github.com/exadel-inc/esl/commit/2e4c48454))

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))

## 5.15.0 (2025-10-22)

### 🚀 Features

- **ui-playground:** `uip-preview` ability to resize each snippet individually ([57da2d358](https://github.com/exadel-inc/esl/commit/57da2d358))
- **ui-playground:** theme class attribute to ease theme override ([f506170fc](https://github.com/exadel-inc/esl/commit/f506170fc))

### 🩹 Fixes

- **ui-playground:** duplicate theme toggle icon ([2e4c48454](https://github.com/exadel-inc/esl/commit/2e4c48454))

## 6.0.0-beta.0 (2025-09-29)

### 🚀 Features

- **ui-playground:** default attribute settings ([7ee27aad1](https://github.com/exadel-inc/esl/commit/7ee27aad1))


## 5.14.0 (2025-09-30)

### 🚀 Features

- **ui-playground:** default attribute settings ([7ee27aad1](https://github.com/exadel-inc/esl/commit/7ee27aad1))

### 💅 Refactors

- **eslint-config:** has embedded support of esl/custom linting ([1417150d8](https://github.com/exadel-inc/esl/commit/1417150d8))
- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** remove unused sidebar logo ([1c676738f](https://github.com/exadel-inc/esl/commit/1c676738f))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add automated brakpoints on sidebar, adjust playground examples ([fdd2aebfc](https://github.com/exadel-inc/esl/commit/fdd2aebfc))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))


## 5.14.0-beta.0 (2025-09-19)

### 💅 Refactors

- **ui-playground:** migrate UIP project to latest (8) JSX-DOM ([5275cb787](https://github.com/exadel-inc/esl/commit/5275cb787))
- **site:** add playground description ([e83a7eb79](https://github.com/exadel-inc/esl/commit/e83a7eb79))
- **site:** playground navigation ([772859d85](https://github.com/exadel-inc/esl/commit/772859d85))
- **site:** remove unused sidebar logo ([1c676738f](https://github.com/exadel-inc/esl/commit/1c676738f))
- **site:** drop changes not related to playground readme ([c1a0a222e](https://github.com/exadel-inc/esl/commit/c1a0a222e))
- **site:** add automated brakpoints on sidebar, adjust playground examples ([fdd2aebfc](https://github.com/exadel-inc/esl/commit/fdd2aebfc))
- **site:** add playground section ([dbaf99955](https://github.com/exadel-inc/esl/commit/dbaf99955))

## 5.13.0 (2025-09-05)

This was a version bump only for uip to align it with other projects, there were no code changes.

## 5.12.0 (2025-08-29)

### 🩹 Fixes

- `esl` package should contain actual version info in global scope ([23fb7686f](https://github.com/exadel-inc/esl/commit/23fb7686f))

## 5.11.0 (2025-08-15)

### 🚀 Features

- **ui-playground:** squashed ui-playground repository version https://github.com/exadel-inc/ui-playground.git ([c5856a4f0](https://github.com/exadel-inc/esl/commit/c5856a4f0))

### Documentation updates

- fix qlty (coverage, maintainability) badges ([5700cd927](https://github.com/exadel-inc/esl/commit/5700cd927))

# [2.1.0-beta.10](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.9...v2.1.0-beta.10) (2025-03-04)


### Bug Fixes

* remove ESL peerDependencies, add to dependencies ([1b3dad4](https://github.com/exadel-inc/ui-playground/commit/1b3dad4e98ef5f556759f2a6380f231f0348e9f0))

# [2.1.0-beta.9](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.8...v2.1.0-beta.9) (2025-02-11)


### Bug Fixes

* remove comment on the issues during release ([f9f8c96](https://github.com/exadel-inc/ui-playground/commit/f9f8c96274ba6e55b068fff2e4d827084510f37d))

# [2.1.0-beta.8](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.7...v2.1.0-beta.8) (2025-01-31)


### Bug Fixes

* style tag omitted on the root level of html snippet ([34f317e](https://github.com/exadel-inc/ui-playground/commit/34f317e299d1bc73aac57c08dfdba710ec23fe04))


### Features

* **uip-editor:** store editor state ([7c8dc7e](https://github.com/exadel-inc/ui-playground/commit/7c8dc7e3756c6e4b371f74cf996d82acd603ebb3))
* **uip-snippets:** align titles ([948a9b1](https://github.com/exadel-inc/ui-playground/commit/948a9b1e9e0e7633fafbcdbdd0825bd5bb132c44))

# [2.1.0-beta.7](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.6...v2.1.0-beta.7) (2024-06-17)


### Features

* ability to use more than one option value ([3a1b6aa](https://github.com/exadel-inc/ui-playground/commit/3a1b6aa5b1424358dd77fee82cc1e8ce5b7a48b8))

# [2.1.0-beta.6](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.5...v2.1.0-beta.6) (2024-05-15)


### Bug Fixes

* **uip-settings:** fix UIPSettings does not move UIPSetting-s to proper container ([2d2d143](https://github.com/exadel-inc/ui-playground/commit/2d2d143376e5666185735880d539ef4c71a10e8b))

# [2.1.0-beta.5](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.4...v2.1.0-beta.5) (2024-05-13)


### Bug Fixes

* change grid rows template, update and add note.less to registration ([5a21892](https://github.com/exadel-inc/ui-playground/commit/5a2189264866bddb552b5f42096e3d63def8b27c))


### Features

* make `uip-settings` hideable ([1a31e8e](https://github.com/exadel-inc/ui-playground/commit/1a31e8e031803cce835661aa5e40185d1d4cd9d8))
* **uip-snippets:** add a marker of isolated snippets items ([117c295](https://github.com/exadel-inc/ui-playground/commit/117c2956be9a34a47fe24630e0c7d5410daf29a7))

# [2.1.0-beta.4](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.3...v2.1.0-beta.4) (2024-04-15)


### Bug Fixes

* **uip-editor:** fix editor is not editable in FF due to `contentEditable` partial support ([e2858f7](https://github.com/exadel-inc/ui-playground/commit/e2858f70695bb0b2c0d250e0ee1d2505a8cca795)), closes [#722](https://github.com/exadel-inc/ui-playground/issues/722)
* update horizontal editor animation ([7f17967](https://github.com/exadel-inc/ui-playground/commit/7f179676ef63d5e533f21184f321421aa048fb71))

# [2.1.0-beta.3](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.2...v2.1.0-beta.3) (2024-04-05)


### Bug Fixes

* **preview:** fix min-height animation of preview area, simplify animation control ([4d73468](https://github.com/exadel-inc/ui-playground/commit/4d734685bdd846b45effeda43afab4d295a7516e))

# [2.1.0-beta.2](https://github.com/exadel-inc/ui-playground/compare/v2.1.0-beta.1...v2.1.0-beta.2) (2024-04-04)


### Bug Fixes

* **core:** isolated content rendering fixes ([0468bfe](https://github.com/exadel-inc/ui-playground/commit/0468bfe6cfb45e7edaf9b052c5a787628a92032c))
* **core:** rework refresh animation and behaviour (embedded async flow) + remove redundant normalization for HTML ([f673588](https://github.com/exadel-inc/ui-playground/commit/f6735886e709d482ef996aaada9aaad377e2d7e5))


### Features

* add readonly mode for js editor ([161190d](https://github.com/exadel-inc/ui-playground/commit/161190d234ce5f75e72d8c7b79418e0719b73185))
* changed snippet js declaration; added snippet not declaration ([65985df](https://github.com/exadel-inc/ui-playground/commit/65985df4e8680bb1175a86367338fc0a4af7941d))

# [2.1.0-beta.1](https://github.com/exadel-inc/ui-playground/compare/v2.0.1-beta.1...v2.1.0-beta.1) (2024-03-18)


### Features

* **preview:** removed 'isolation' marker from preview plugin ([4361dfb](https://github.com/exadel-inc/ui-playground/commit/4361dfbcb7fb77187f7f95704de8ab8bb341b39b))
* **snippet:** added 'uip-isolated' marker on snippet to track if it should render in iframe; ([60991eb](https://github.com/exadel-inc/ui-playground/commit/60991ebb1ddc079ab63b783df75071bb676bcc20))

## [2.0.1-beta.1](https://github.com/exadel-inc/ui-playground/compare/v2.0.0...v2.0.1-beta.1) (2024-02-16)

# [2.0.0](https://github.com/exadel-inc/ui-playground/compare/v1.0.0...v2.0.0) (2024-02-16)


### Bug Fixes

* add empty value check when it's changing ([5256743](https://github.com/exadel-inc/ui-playground/commit/52567431b04695d26340bce738dea74b1f463c36))
* add LTR icon ([05120e0](https://github.com/exadel-inc/ui-playground/commit/05120e0da96115695fa5b1d697b561575b4be298))
* arrow animation due to re-rendering after collapsed state change ([dc08727](https://github.com/exadel-inc/ui-playground/commit/dc08727a327cf8a2097e6f931831217d5cef6072))
* **copy:** incorrect content to copy from JS editor ([f2081d5](https://github.com/exadel-inc/ui-playground/commit/f2081d55d597a4d42c62c9c04a863681cc3fd5d8))
* **core:** a11y of hidden panel ([df30bfd](https://github.com/exadel-inc/ui-playground/commit/df30bfdc4bfc89b5c2d8284f022b2fdddf1d631d))
* **core:** add embedded normalization utils for UIPModel to resolve multiple extra refreshes ([0fc8891](https://github.com/exadel-inc/ui-playground/commit/0fc8891c1f1bfd45707929a409bce36153c9ecab))
* **core:** fix `jsx-dom` dependency to be main dependency (instead of dev one) ([b0de47d](https://github.com/exadel-inc/ui-playground/commit/b0de47d34209d26526638455198a462f97816f54))
* **core:** fix css/less output of the project ([82d88d4](https://github.com/exadel-inc/ui-playground/commit/82d88d4a91e4cb3681ce0aad8146a7ddb691c86d))
* **core:** fix layout according to marker change ([ad91915](https://github.com/exadel-inc/ui-playground/commit/ad9191597c16306c9133b1437337a05fd23ab511))
* **core:** lazy update and alternative re-size control for `uip-preview` ([50fdf15](https://github.com/exadel-inc/ui-playground/commit/50fdf1597eb2f51d20b6bc7855e0abba528891d9))
* **editor:** fix extra actions of editor module, fix flow. Reduce risks of extra reinitialization without content change ([6319288](https://github.com/exadel-inc/ui-playground/commit/6319288ab1f84e2d55297148892dd43cbe909722))
* **editor:** inline dark-theme styles ([39bac5d](https://github.com/exadel-inc/ui-playground/commit/39bac5d2701cd9bffaebf4bd50c6ad24b327cdc8))
* **editor:** make editor update only if corresponding change was made ([a735e2f](https://github.com/exadel-inc/ui-playground/commit/a735e2fec465409dbb69345a9e8c32c0befffa55))
* **editor:** pr fix ([697370a](https://github.com/exadel-inc/ui-playground/commit/697370a00a4eafb0dd959ef0b68dcf8dae63562c))
* **editor:** rework editor type marker - `script` bollean marker replaced with `source` attribute ([85fc641](https://github.com/exadel-inc/ui-playground/commit/85fc641fbac3007de9dee3cd67c499c7d33065d4))
* fix build-files and peer dependency declaration ([557541a](https://github.com/exadel-inc/ui-playground/commit/557541a2b97ddf9f18ebf1bddcab48a984084e9d))
* fix dropdown control dark theme coloring ([cc35b47](https://github.com/exadel-inc/ui-playground/commit/cc35b4792bb11b9f5bc0721481f0fae392149286))
* fix esl version for consumption up to 6th ([ad18d67](https://github.com/exadel-inc/ui-playground/commit/ad18d6765e66a127e1d28c5b765cd0ee1bd48b21))
* fix multiple playground options missing ([efbb8bf](https://github.com/exadel-inc/ui-playground/commit/efbb8bfc52804455011e21ce5c8d2dbda9919097))
* fix resize feature / resize internal API ; ([792ac98](https://github.com/exadel-inc/ui-playground/commit/792ac98e830f984e859a9aee7f36b1c5f002751e))
* fix vertical resize divider line ([196231b](https://github.com/exadel-inc/ui-playground/commit/196231ba826af7781078cb1e304d4bc67d2e78f9))
* fix visual accessibility, rework copy button icon ([c4eb87d](https://github.com/exadel-inc/ui-playground/commit/c4eb87d7dc8a10ddafc8529ef328b2c624bbca1d))
* fixed collapsed settings blinking during resize ([dabe412](https://github.com/exadel-inc/ui-playground/commit/dabe412dcec01d47d50ec3942bb34b7461dbafd5))
* main module peer dependency esl restrictions actualized ([e77c6df](https://github.com/exadel-inc/ui-playground/commit/e77c6df9aeeeb9f8f7b918611ed4c8a8fef61f6d))
* **options:** specify click event target ([be10ce9](https://github.com/exadel-inc/ui-playground/commit/be10ce9ba45e67eb079f081382f2e69c05094ac3))
* **panel:** fix panel header width in vertical mode ([d7855dd](https://github.com/exadel-inc/ui-playground/commit/d7855dd854423ac520db27aed8635347c7a4472c))
* pr fixes ([aa5938d](https://github.com/exadel-inc/ui-playground/commit/aa5938d61be826083ebb58bea390f1085f0222ac))
* **preview:** fix isolated content rendering problems ([2f9b628](https://github.com/exadel-inc/ui-playground/commit/2f9b6281e7b81cc820f224ce75d456578adeaf76))
* remove ESL styles from the main output / create `registration.all` with full import ([345a32e](https://github.com/exadel-inc/ui-playground/commit/345a32e4929fef74a23d92a5eac79596e7b6bd94))
* remove extra divider lines, rename some of the global properties ([96feca0](https://github.com/exadel-inc/ui-playground/commit/96feca0111f4fccac740c061d841f37d099a2958))
* remove setting inconsistent value change from  updateFrom  of Base Setting ([3dd80d1](https://github.com/exadel-inc/ui-playground/commit/3dd80d16744b646cb2e850994cc643949156bfd0))
* remove unnecessary imports ([387d436](https://github.com/exadel-inc/ui-playground/commit/387d43685176a52dbe9081e4e2b687b6848d9e12))
* restructuring to separate site module; style fixes ([62bebc2](https://github.com/exadel-inc/ui-playground/commit/62bebc2825989c35fd204bb9a77ccea3bb0b7b10))
* **settings:** make setting update only if corresponding change was made ([2d77e97](https://github.com/exadel-inc/ui-playground/commit/2d77e970b64d0ce2c14dbf85c0a3bb88323110df))
* **snippets:** dropdown doesn't open if ESL 5.0.0 is being used ([c72371e](https://github.com/exadel-inc/ui-playground/commit/c72371e52daa45784452808422444f88bd52be60))
* **styles:** remove unused dark theme styles ([a972a53](https://github.com/exadel-inc/ui-playground/commit/a972a53f57d41c9e9380a278d876a04a3ffb4939))
* uip-root default height ([8c0e691](https://github.com/exadel-inc/ui-playground/commit/8c0e691e3aece4c4e48090e7e9c2f5f8d87ccad9))


### Code Refactoring

* **uip-option:** `uip-options` removed ([86d52f0](https://github.com/exadel-inc/ui-playground/commit/86d52f0b1b0fbc5039283236ce7aa293f5050a38))


* feat!: finalizing update `2.0.0` ([595c3f9](https://github.com/exadel-inc/ui-playground/commit/595c3f92fbb0583b2bad65e5f617e9baf2e4d603))


### Features

* ability to set active snippet by anchor ([75dad49](https://github.com/exadel-inc/ui-playground/commit/75dad4999d6aff553796300ed09044a0893ea712))
* add ability to use dummy text comments, refactor processors services ([696c4b7](https://github.com/exadel-inc/ui-playground/commit/696c4b7d648ab8882fb9b5251a2189bee50c7783))
* add copy svg to OptionIcons class, fix click events ([c0438fb](https://github.com/exadel-inc/ui-playground/commit/c0438fb9c8c17d5f13ceb7b3b55f406dc0ae9379))
* add inactive class to base setting ([e669223](https://github.com/exadel-inc/ui-playground/commit/e66922390dabe66e13a22522889ac1986216a577))
* add resize feature for plugin panels ([45d5bf9](https://github.com/exadel-inc/ui-playground/commit/45d5bf99261e55840edb6957d437ba1db83c171e))
* add script support to isolated template (including formatting, rendering, store and snippets support) ([1c0aac8](https://github.com/exadel-inc/ui-playground/commit/1c0aac8992e0c036cc567c8be69fb46c604ed8c2))
* add settings state change handler and state marker ([bfca95c](https://github.com/exadel-inc/ui-playground/commit/bfca95cce99e6f04bf9391709f2abd9e27250e7d))
* add type import ([033e362](https://github.com/exadel-inc/ui-playground/commit/033e3621d19d30c255613f2a0b29fe641a6fd8e4))
* complete UX API rework of panel-plugins ([d2b6884](https://github.com/exadel-inc/ui-playground/commit/d2b6884d8ad0e54f99264698e238bc1493991e2c))
* create OptionIcons class, update options config and styles ([f906155](https://github.com/exadel-inc/ui-playground/commit/f9061557650bf32e2337f47a6322d31589b553be))
* **editor:** add script editor mode ([d35fdc5](https://github.com/exadel-inc/ui-playground/commit/d35fdc53504024de2e9d4bba94039ca6875bfbea))
* **editor:** implement wrap attribute ([8f9f204](https://github.com/exadel-inc/ui-playground/commit/8f9f204051f211b2ebbee8fb554469d39945951f))
* **editor:** replace ace with jar editor ([3cbfd6d](https://github.com/exadel-inc/ui-playground/commit/3cbfd6d179dffc6dafb1eb3c4e321130c1596bcc))
* **editor:** update editor's docs ([15798b4](https://github.com/exadel-inc/ui-playground/commit/15798b4bc2d99d6e3eab49abb0727e3b8435a5b1))
* introduce uip-header reimplementation ([7c63ba5](https://github.com/exadel-inc/ui-playground/commit/7c63ba5ad41b680cb608229fc3da5121c553ae75))
* plugin structure and API rework (new abstraction layer and events) ([318668f](https://github.com/exadel-inc/ui-playground/commit/318668f8980419163de36cf68584add4228c7d9f))
* pr fixes ([474cf20](https://github.com/exadel-inc/ui-playground/commit/474cf201d0f87156a931609c97cff59b08c73008))
* pr fixes ([90cfbaf](https://github.com/exadel-inc/ui-playground/commit/90cfbaf842418a82b6e79662024dc9b5feca28ae))
* pr fixes ([3462491](https://github.com/exadel-inc/ui-playground/commit/3462491b848b00df30806e2eb2f2b647207b0393))
* **preview:** add isolated (iframe) mod support for preview area ([e435b3c](https://github.com/exadel-inc/ui-playground/commit/e435b3ccb4efc27c3055be0dfc8d8f0199922b6d))
* replace browser scroll with esl scrollbar ([11f2935](https://github.com/exadel-inc/ui-playground/commit/11f293505c5b1b17adfc90c785effc506335cc7b))
* simplify processors and split instances for each source type ([c6fceb0](https://github.com/exadel-inc/ui-playground/commit/c6fceb04424cbe4eab4e9b8329021632b29ddd45))
* **snippets:** add manual root detection for plugins ([ff6ddf7](https://github.com/exadel-inc/ui-playground/commit/ff6ddf7146973b61b0d6e1ce342ee9e64b371c68))
* **snippets:** add tab mode ([24ee727](https://github.com/exadel-inc/ui-playground/commit/24ee727139c484d38278a4bb0ba0df1af9b80df2))
* **theme:** add dark theme to jar editor ([f03e35f](https://github.com/exadel-inc/ui-playground/commit/f03e35ffc0c8a8fe1307d7a30b2bd7e952690e6a))
* **uip-copy:** create separate `uip-copy` plugin ([38de6ba](https://github.com/exadel-inc/ui-playground/commit/38de6baee22992c46bea0dade29b1e19fd8e8ab1))
* **uip-editor:** `uip-editor` reworked to use latest version of CodeJar and Prism without producing side-effects ([8216d2a](https://github.com/exadel-inc/ui-playground/commit/8216d2aa321b345c638ac311bdd6fbc677e47c8d))
* **uip-editor:** rework `uip-editor` plugin with self UI state management and header section support ([4330698](https://github.com/exadel-inc/ui-playground/commit/43306988cebad7528bbb353fd224defe85018493))
* **uip-preview:** add preview plugin smooth content change animation ([aaeb33d](https://github.com/exadel-inc/ui-playground/commit/aaeb33d5d7d776fb10329b29c08ea489e5cde206))
* **uip-preview:** fix resize feature, add scrollbars for preview area ([46a99de](https://github.com/exadel-inc/ui-playground/commit/46a99de5675f87dd0b69949080aaeb1c9802037e))
* **uip-settings:** new `uip-settings` tag API ([b4e5622](https://github.com/exadel-inc/ui-playground/commit/b4e5622ccfdac0a839c174b8116557ea3ded3407))
* **uip-snippets:** totally rework header and snippets modules ([ebeb66b](https://github.com/exadel-inc/ui-playground/commit/ebeb66b41e93d9c7cd27e7eed051222249181a11))
* **uip-toggle-dir:** separate uip-toggle-dir widget to control uip-preview direction ([d778ec8](https://github.com/exadel-inc/ui-playground/commit/d778ec80b2ff560183a0ffaa5587757ead8120b9))
* **uip-toggle-theme:** separate uip-toggle-theme widget to control UIP instance theme ([52a4bd2](https://github.com/exadel-inc/ui-playground/commit/52a4bd2f91421ae19d0c69a99f39fbf5111b6afc))


### BREAKING CHANGES

* `uip-header` and `uip-options` are removed. Use `uip-snippets` (`uip-snippets-list`, `uip-snippets-title`),
  or combine it with buttons (`uip-copy`, `uip-theme-toggle`, `uip-direction-toggle`)
* **uip-option:** `uip-options` plugin removed
* #512, #519 - Replace ACE editor with CodeJar + PrismJs
* #525 - rework UIP general livecycle

 
# [2.0.0-beta.12](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.11...v2.0.0-beta.12) (2024-01-29)


### Bug Fixes

* **preview:** fix isolated content rendering problems ([2f9b628](https://github.com/exadel-inc/ui-playground/commit/2f9b6281e7b81cc820f224ce75d456578adeaf76))

# [2.0.0-beta.11](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.10...v2.0.0-beta.11) (2024-01-26)


### Bug Fixes

* remove setting inconsistent value change from  updateFrom  of Base Setting ([3dd80d1](https://github.com/exadel-inc/ui-playground/commit/3dd80d16744b646cb2e850994cc643949156bfd0))


### Features

* ability to set active snippet by anchor ([75dad49](https://github.com/exadel-inc/ui-playground/commit/75dad4999d6aff553796300ed09044a0893ea712))
* add script support to isolated template (including formatting, rendering, store and snippets support) ([1c0aac8](https://github.com/exadel-inc/ui-playground/commit/1c0aac8992e0c036cc567c8be69fb46c604ed8c2))
* **editor:** add script editor mode ([d35fdc5](https://github.com/exadel-inc/ui-playground/commit/d35fdc53504024de2e9d4bba94039ca6875bfbea))
* **preview:** add isolated (iframe) mod support for preview area ([e435b3c](https://github.com/exadel-inc/ui-playground/commit/e435b3ccb4efc27c3055be0dfc8d8f0199922b6d))
* simplify processors and split instances for each source type ([c6fceb0](https://github.com/exadel-inc/ui-playground/commit/c6fceb04424cbe4eab4e9b8329021632b29ddd45))

# [2.0.0-beta.10](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.9...v2.0.0-beta.10) (2024-01-16)


### Features

* add settings state change handler and state marker ([bfca95c](https://github.com/exadel-inc/ui-playground/commit/bfca95cce99e6f04bf9391709f2abd9e27250e7d))

# [2.0.0-beta.9](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.8...v2.0.0-beta.9) (2024-01-11)


### Features

* add inactive class to base setting ([e669223](https://github.com/exadel-inc/ui-playground/commit/e66922390dabe66e13a22522889ac1986216a577))

# [2.0.0-beta.8](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.7...v2.0.0-beta.8) (2024-01-04)


### Bug Fixes

* arrow animation due to re-rendering after collapsed state change ([dc08727](https://github.com/exadel-inc/ui-playground/commit/dc08727a327cf8a2097e6f931831217d5cef6072))
* fix vertical resize divider line ([196231b](https://github.com/exadel-inc/ui-playground/commit/196231ba826af7781078cb1e304d4bc67d2e78f9))
* remove ESL styles from the main output / create `registration.all` with full import ([345a32e](https://github.com/exadel-inc/ui-playground/commit/345a32e4929fef74a23d92a5eac79596e7b6bd94))
* remove extra divider lines, rename some of the global properties ([96feca0](https://github.com/exadel-inc/ui-playground/commit/96feca0111f4fccac740c061d841f37d099a2958))
* **snippets:** dropdown doesn't open if ESL 5.0.0 is being used ([c72371e](https://github.com/exadel-inc/ui-playground/commit/c72371e52daa45784452808422444f88bd52be60))

# [2.0.0-beta.7](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.6...v2.0.0-beta.7) (2023-12-28)


### Bug Fixes

* fix build-files and peer dependency declaration ([557541a](https://github.com/exadel-inc/ui-playground/commit/557541a2b97ddf9f18ebf1bddcab48a984084e9d))

# [2.0.0-beta.6](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.5...v2.0.0-beta.6) (2023-12-28)


### Bug Fixes

* main module peer dependency esl restrictions actualized ([e77c6df](https://github.com/exadel-inc/ui-playground/commit/e77c6df9aeeeb9f8f7b918611ed4c8a8fef61f6d))
* restructuring to separate site module; style fixes ([62bebc2](https://github.com/exadel-inc/ui-playground/commit/62bebc2825989c35fd204bb9a77ccea3bb0b7b10))
* uip-root default height ([8c0e691](https://github.com/exadel-inc/ui-playground/commit/8c0e691e3aece4c4e48090e7e9c2f5f8d87ccad9))

# [2.0.0-beta.5](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.4...v2.0.0-beta.5) (2023-12-28)


### Bug Fixes

* fix esl version for consumption up to 6th ([ad18d67](https://github.com/exadel-inc/ui-playground/commit/ad18d6765e66a127e1d28c5b765cd0ee1bd48b21))

# [2.0.0-beta.4](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.3...v2.0.0-beta.4) (2023-12-27)


### Bug Fixes

* **panel:** fix panel header width in vertical mode ([d7855dd](https://github.com/exadel-inc/ui-playground/commit/d7855dd854423ac520db27aed8635347c7a4472c))

# [2.0.0-beta.3](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.2...v2.0.0-beta.3) (2023-12-27)


### Bug Fixes

* fix resize feature / resize internal API ; ([792ac98](https://github.com/exadel-inc/ui-playground/commit/792ac98e830f984e859a9aee7f36b1c5f002751e))
* fix visual accessibility, rework copy button icon ([c4eb87d](https://github.com/exadel-inc/ui-playground/commit/c4eb87d7dc8a10ddafc8529ef328b2c624bbca1d))


### Features

* add ability to use dummy text comments, refactor processors services ([696c4b7](https://github.com/exadel-inc/ui-playground/commit/696c4b7d648ab8882fb9b5251a2189bee50c7783))

# [2.0.0-beta.2](https://github.com/exadel-inc/ui-playground/compare/v2.0.0-beta.1...v2.0.0-beta.2) (2023-12-13)


### Code Refactoring

* **uip-option:** `uip-options` removed ([86d52f0](https://github.com/exadel-inc/ui-playground/commit/86d52f0b1b0fbc5039283236ce7aa293f5050a38))


### Features

* add resize feature for plugin panels ([45d5bf9](https://github.com/exadel-inc/ui-playground/commit/45d5bf99261e55840edb6957d437ba1db83c171e))
* complete UX API rework of panel-plugins ([d2b6884](https://github.com/exadel-inc/ui-playground/commit/d2b6884d8ad0e54f99264698e238bc1493991e2c))
* introduce uip-header reimplementation ([7c63ba5](https://github.com/exadel-inc/ui-playground/commit/7c63ba5ad41b680cb608229fc3da5121c553ae75))
* plugin structure and API rework (new abstraction layer and events) ([318668f](https://github.com/exadel-inc/ui-playground/commit/318668f8980419163de36cf68584add4228c7d9f))
* **snippets:** add manual root detection for plugins ([ff6ddf7](https://github.com/exadel-inc/ui-playground/commit/ff6ddf7146973b61b0d6e1ce342ee9e64b371c68))
* **snippets:** add tab mode ([24ee727](https://github.com/exadel-inc/ui-playground/commit/24ee727139c484d38278a4bb0ba0df1af9b80df2))
* **uip-copy:** create separate `uip-copy` plugin ([38de6ba](https://github.com/exadel-inc/ui-playground/commit/38de6baee22992c46bea0dade29b1e19fd8e8ab1))
* **uip-editor:** rework `uip-editor` plugin with self UI state management and header section support ([4330698](https://github.com/exadel-inc/ui-playground/commit/43306988cebad7528bbb353fd224defe85018493))
* **uip-preview:** add preview plugin smooth content change animation ([aaeb33d](https://github.com/exadel-inc/ui-playground/commit/aaeb33d5d7d776fb10329b29c08ea489e5cde206))
* **uip-preview:** fix resize feature, add scrollbars for preview area ([46a99de](https://github.com/exadel-inc/ui-playground/commit/46a99de5675f87dd0b69949080aaeb1c9802037e))
* **uip-settings:** new `uip-settings` tag API ([b4e5622](https://github.com/exadel-inc/ui-playground/commit/b4e5622ccfdac0a839c174b8116557ea3ded3407))
* **uip-snippets:** totally rework header and snippets modules ([ebeb66b](https://github.com/exadel-inc/ui-playground/commit/ebeb66b41e93d9c7cd27e7eed051222249181a11))
* **uip-toggle-dir:** separate uip-toggle-dir widget to control uip-preview direction ([d778ec8](https://github.com/exadel-inc/ui-playground/commit/d778ec80b2ff560183a0ffaa5587757ead8120b9))
* **uip-toggle-theme:** separate uip-toggle-theme widget to control UIP instance theme ([52a4bd2](https://github.com/exadel-inc/ui-playground/commit/52a4bd2f91421ae19d0c69a99f39fbf5111b6afc))


### BREAKING CHANGES

* `uip-header` and `uip-options` are removed. Use `uip-snippets` (`uip-snippets-list`, `uip-snippets-title`),
or combine it with buttons (`uip-copy`, `uip-theme-toggle`, `uip-direction-toggle`)
* **uip-option:** `uip-options` plugin removed

# [2.0.0-beta.1](https://github.com/exadel-inc/ui-playground/compare/v1.1.0-beta.4...v2.0.0-beta.1) (2023-09-26)


### Bug Fixes

* **core:** add embedded normalization utils for UIPModel to resolve multiple extra refreshes ([0fc8891](https://github.com/exadel-inc/ui-playground/commit/0fc8891c1f1bfd45707929a409bce36153c9ecab))
* **core:** fix css/less output of the project ([82d88d4](https://github.com/exadel-inc/ui-playground/commit/82d88d4a91e4cb3681ce0aad8146a7ddb691c86d))
* **editor:** fix extra actions of editor module, fix flow. Reduce risks of extra reinitialization without content change ([6319288](https://github.com/exadel-inc/ui-playground/commit/6319288ab1f84e2d55297148892dd43cbe909722))
* remove unnecessary imports ([387d436](https://github.com/exadel-inc/ui-playground/commit/387d43685176a52dbe9081e4e2b687b6848d9e12))


* feat!: finalizing update `2.0.0` ([595c3f9](https://github.com/exadel-inc/ui-playground/commit/595c3f92fbb0583b2bad65e5f617e9baf2e4d603))


### BREAKING CHANGES

* #512, #519 - Replace ACE editor with CodeJar + PrismJs
* #525 - rework UIP general livecycle

# [1.1.0-beta.4](https://github.com/exadel-inc/ui-playground/compare/v1.1.0-beta.3...v1.1.0-beta.4) (2023-09-21)


### Bug Fixes

* **core:** fix `jsx-dom` dependency to be main dependency (instead of dev one) ([b0de47d](https://github.com/exadel-inc/ui-playground/commit/b0de47d34209d26526638455198a462f97816f54))


### Features

* **uip-editor:** `uip-editor` reworked to use latest version of CodeJar and Prism without producing side-effects ([8216d2a](https://github.com/exadel-inc/ui-playground/commit/8216d2aa321b345c638ac311bdd6fbc677e47c8d))

# [1.1.0-beta.3](https://github.com/exadel-inc/ui-playground/compare/v1.1.0-beta.2...v1.1.0-beta.3) (2023-09-04)


### Features

* replace browser scroll with esl scrollbar ([11f2935](https://github.com/exadel-inc/ui-playground/commit/11f293505c5b1b17adfc90c785effc506335cc7b))

# [1.1.0-beta.2](https://github.com/exadel-inc/ui-playground/compare/v1.1.0-beta.1...v1.1.0-beta.2) (2023-08-25)


### Bug Fixes

* add LTR icon ([05120e0](https://github.com/exadel-inc/ui-playground/commit/05120e0da96115695fa5b1d697b561575b4be298))
* **editor:** inline dark-theme styles ([39bac5d](https://github.com/exadel-inc/ui-playground/commit/39bac5d2701cd9bffaebf4bd50c6ad24b327cdc8))
* **editor:** pr fix ([697370a](https://github.com/exadel-inc/ui-playground/commit/697370a00a4eafb0dd959ef0b68dcf8dae63562c))
* fix dropdown control dark theme coloring ([cc35b47](https://github.com/exadel-inc/ui-playground/commit/cc35b4792bb11b9f5bc0721481f0fae392149286))
* fix multiple playground options missing ([efbb8bf](https://github.com/exadel-inc/ui-playground/commit/efbb8bfc52804455011e21ce5c8d2dbda9919097))
* fixed collapsed settings blinking during resize ([dabe412](https://github.com/exadel-inc/ui-playground/commit/dabe412dcec01d47d50ec3942bb34b7461dbafd5))
* pr fixes ([aa5938d](https://github.com/exadel-inc/ui-playground/commit/aa5938d61be826083ebb58bea390f1085f0222ac))
* **styles:** remove unused dark theme styles ([a972a53](https://github.com/exadel-inc/ui-playground/commit/a972a53f57d41c9e9380a278d876a04a3ffb4939))


### Features

* add type import ([033e362](https://github.com/exadel-inc/ui-playground/commit/033e3621d19d30c255613f2a0b29fe641a6fd8e4))
* **editor:** implement wrap attribute ([8f9f204](https://github.com/exadel-inc/ui-playground/commit/8f9f204051f211b2ebbee8fb554469d39945951f))
* **editor:** replace ace with jar editor ([3cbfd6d](https://github.com/exadel-inc/ui-playground/commit/3cbfd6d179dffc6dafb1eb3c4e321130c1596bcc))
* **editor:** update editor's docs ([15798b4](https://github.com/exadel-inc/ui-playground/commit/15798b4bc2d99d6e3eab49abb0727e3b8435a5b1))
* pr fixes ([474cf20](https://github.com/exadel-inc/ui-playground/commit/474cf201d0f87156a931609c97cff59b08c73008))
* pr fixes ([90cfbaf](https://github.com/exadel-inc/ui-playground/commit/90cfbaf842418a82b6e79662024dc9b5feca28ae))
* pr fixes ([3462491](https://github.com/exadel-inc/ui-playground/commit/3462491b848b00df30806e2eb2f2b647207b0393))
* **theme:** add dark theme to jar editor ([f03e35f](https://github.com/exadel-inc/ui-playground/commit/f03e35ffc0c8a8fe1307d7a30b2bd7e952690e6a))

# [1.1.0-beta.1](https://github.com/exadel-inc/ui-playground/compare/v1.0.0...v1.1.0-beta.1) (2023-07-03)


### Bug Fixes

* **options:** specify click event target ([be10ce9](https://github.com/exadel-inc/ui-playground/commit/be10ce9ba45e67eb079f081382f2e69c05094ac3))


### Features

* add copy svg to OptionIcons class, fix click events ([c0438fb](https://github.com/exadel-inc/ui-playground/commit/c0438fb9c8c17d5f13ceb7b3b55f406dc0ae9379))
* create OptionIcons class, update options config and styles ([f906155](https://github.com/exadel-inc/ui-playground/commit/f9061557650bf32e2337f47a6322d31589b553be))

# 1.0.0 (2023-03-06)


### Bug Fixes

* add es5 output ([96fabbb](https://github.com/exadel-inc/ui-playground/commit/96fabbb8fe6739010589c303d8f809a53a628e44))
* add js-beautify types to dependencies, specify npm css path ([4477ad8](https://github.com/exadel-inc/ui-playground/commit/4477ad835bde001419b445e37e7c3a1bfda5df2f))
* add src (temporary) and README.md to npm package ([7eccbc4](https://github.com/exadel-inc/ui-playground/commit/7eccbc457f129e47896e852cf2d6c1dc1da7f514))
* **array-utils:** rename ArrayUtils to TokenListUtils ([404cfcd](https://github.com/exadel-inc/ui-playground/commit/404cfcddebed1b6817617b2fd7b9ec99b34f944b))
* **async-components:** fix linter issues ([14ab990](https://github.com/exadel-inc/ui-playground/commit/14ab9909a45ba53fe35d8df869dd2e45327793b9))
* **bool-setting:** remove console.log ([72f3c8d](https://github.com/exadel-inc/ui-playground/commit/72f3c8d5740c7b7b426b4da8da12fa62b7418a6c))
* collapsed editor init added ([7f5b1a1](https://github.com/exadel-inc/ui-playground/commit/7f5b1a18e8c1ea2ebaee6b50c2b9e6e1ec2a26a2))
* **copy-icon:** update icon sizes ([cc3e3a3](https://github.com/exadel-inc/ui-playground/commit/cc3e3a3a94de91d67405c5a54870f3b948f5150b))
* **demo-content:** pr fix ([e1daa8d](https://github.com/exadel-inc/ui-playground/commit/e1daa8d268c5243fef9e97dafaca3f093452184e))
* **docs:** pr fix ([9e1a22c](https://github.com/exadel-inc/ui-playground/commit/9e1a22cb4c34f1ac42acc7dc013c876c24eecbfe))
* **editor:** fix editor change callback naming ([d08874b](https://github.com/exadel-inc/ui-playground/commit/d08874ba2938ae6bc5300a9a795b2bb8c6ccfcee))
* **editor:** linting error ([4f15789](https://github.com/exadel-inc/ui-playground/commit/4f15789b41424958dc7378f54421b668ad4fdc80))
* **editor:** pr fix ([be7930f](https://github.com/exadel-inc/ui-playground/commit/be7930fba8821339cdb55cb42ad8b5e1b47025a2))
* **editor:** replace brace with ace-builds dependency ([7f9d9fd](https://github.com/exadel-inc/ui-playground/commit/7f9d9fd334a40c25483660c1c6dbd049f639a872))
* **editor:** wrap overflowing lines ([1d888aa](https://github.com/exadel-inc/ui-playground/commit/1d888aa992daaa4943eefa834c7b4165184b325c))
* **eleventy:** update urls with base path ([56c365a](https://github.com/exadel-inc/ui-playground/commit/56c365aef3f47057ff7365e42e8ca79bb1bf14ce))
* **events:** stop playground events bubbling after processing ([a6405dd](https://github.com/exadel-inc/ui-playground/commit/a6405dddfb034f604da9078b947904c7f8c954c9))
* external dropdown menu is under internal dropdown menu (possible fixes) ([ea695c2](https://github.com/exadel-inc/ui-playground/commit/ea695c2938c780b2491adbce1954f68d2cf9f64c))
* fix path to typing file in package.json ([fe9e2f7](https://github.com/exadel-inc/ui-playground/commit/fe9e2f7268ba157eef726ec3d47b362b803fc18c))
* fix paths ([e285361](https://github.com/exadel-inc/ui-playground/commit/e285361582c11cbbc91cffb40082ec0b06057fe1))
* fix typing path in package.json ([3b4e211](https://github.com/exadel-inc/ui-playground/commit/3b4e21102bdd2c6778043c1d7e9cc00928303589))
* fix webpack.config.prod ([361cfa9](https://github.com/exadel-inc/ui-playground/commit/361cfa97c9dc56849be71ff84ae406920fd6d60c))
* fixed snippet dropdown scrollbar blinking ([17bc2a5](https://github.com/exadel-inc/ui-playground/commit/17bc2a5ae4949aec75c9f7e36382f95fb9bdbe5a))
* **icons:** optimize svg icons ([0d71d2a](https://github.com/exadel-inc/ui-playground/commit/0d71d2a2bf98f3cfe5c8db3cbf0fac4a7a470dc3))
* **imports:** fix esl imports path ([913d6bf](https://github.com/exadel-inc/ui-playground/commit/913d6bf9814dcbb08e56d83399e63d6a95a546da))
* **jsdoc:** fix settings case ([2191910](https://github.com/exadel-inc/ui-playground/commit/2191910d6c4299dc165618e25b27ddfbdee4e7cd))
* **jsdoc:** pr fix ([37cc4c0](https://github.com/exadel-inc/ui-playground/commit/37cc4c0e599705bf95560f8b48c1e0d9c6305d23))
* **jsdoc:** pr fix ([21c2ba6](https://github.com/exadel-inc/ui-playground/commit/21c2ba68cce8a8fd0f96a40bef3e2cbdeb4e814e))
* **jsdoc:** pr fix ([586894a](https://github.com/exadel-inc/ui-playground/commit/586894ab08a7dd4a6a0ab8cfcbd22d08622c1c36))
* **jsdoc:** pr fix ([9d870cc](https://github.com/exadel-inc/ui-playground/commit/9d870cc171e3515b1d83b5b1b1979d674535253a))
* **jsdoc:** remove empty comments ([ca1db7f](https://github.com/exadel-inc/ui-playground/commit/ca1db7fe66eaacd5cb1103778437894ffb8c625f))
* less build ([08d78d1](https://github.com/exadel-inc/ui-playground/commit/08d78d197f1de94fac30d9ad533dc7011442e58a))
* **options:** fix displaying active options ([12abac8](https://github.com/exadel-inc/ui-playground/commit/12abac8b570538939b012230a2e0da66a2fdc4bd))
* **options:** fix options layout ([1169f4a](https://github.com/exadel-inc/ui-playground/commit/1169f4a91431ea48d2d0e4f9d8f135fbc07eca38))
* **options:** lint fix ([5d71196](https://github.com/exadel-inc/ui-playground/commit/5d71196e08f3a24829f8cb2faad12af1c3a9f10b))
* **options:** pr fix ([31cdd93](https://github.com/exadel-inc/ui-playground/commit/31cdd935565d7dddabfc79a64083c07b41b05e27))
* **options:** remove margin-left for options ([d7d240c](https://github.com/exadel-inc/ui-playground/commit/d7d240cce1aafd3cdc81cba1e6f7fbbc3441e5ad))
* **option:** style dark-theme options ([2c70b58](https://github.com/exadel-inc/ui-playground/commit/2c70b589aea9db43fded32bbcb79941b837c21a6))
* **package-lock:** update lock.json ([bdd9606](https://github.com/exadel-inc/ui-playground/commit/bdd9606a09e364ca30b69c3c02b69f29c14856ec))
* **page:** remove global .main styles from example ([a03212d](https://github.com/exadel-inc/ui-playground/commit/a03212d7b4910f89bf1db7a104841725a73d885b))
* **path:** rename sample styles file ([f049ea8](https://github.com/exadel-inc/ui-playground/commit/f049ea84ac408a854eebeee30a00c985827700d7))
* **plugins:** add UIPSettings to exports ([35b4507](https://github.com/exadel-inc/ui-playground/commit/35b45071407927462b93ef9fac089f7b7c91cf6a))
* pr fixes ([3603cb9](https://github.com/exadel-inc/ui-playground/commit/3603cb91f44824ff8a4617456fabb0eeadea053a))
* pr images ([a60fba8](https://github.com/exadel-inc/ui-playground/commit/a60fba853e1b3bd91f06ed0b12d7670cca0ec964))
* **registration:** lint fix ([05b43e4](https://github.com/exadel-inc/ui-playground/commit/05b43e4295794deea57a4bcc1f76b4f3be42ed32))
* remove webpack noParse configuration ([ce0dc38](https://github.com/exadel-inc/ui-playground/commit/ce0dc382ffc4cc28a29e62ffad24aed0eeaeaef7))
* replace double quotes with single quotes ([b52a735](https://github.com/exadel-inc/ui-playground/commit/b52a735579008a3ba7cec5964877d9eaf029f0b7))
* **replace-links:** replace 'replaceAll' with 'replace' to support 14th node ([c74ef33](https://github.com/exadel-inc/ui-playground/commit/c74ef3358124767f13d6f7656e9a0eaf8ab8fc2d))
* **root:** refactor uip-root attributes' docs ([1cf7791](https://github.com/exadel-inc/ui-playground/commit/1cf77911b6c3fba0bf8e55e3e72ef5527bf67005))
* **rtl-option:** add text-alignment to rtl option ([b97617c](https://github.com/exadel-inc/ui-playground/commit/b97617c22ea5d0523bc21f22aa8aaa87f551ca2a))
* **rtl-option:** change 'dir' target ([4c9a2d5](https://github.com/exadel-inc/ui-playground/commit/4c9a2d502cf62414623f7ef386bbb548efa0d2eb))
* **select-setting:** fix empty option processing ([d1b9760](https://github.com/exadel-inc/ui-playground/commit/d1b9760e067372df588fdc9ecdcc0ec4f9a787cd))
* **select-setting:** fix ESLSelect display ([573b546](https://github.com/exadel-inc/ui-playground/commit/573b546c7e8e0b5c5ed9b30594bfe789768aceaa))
* **select-setting:** fix options processing ([bc9c8b8](https://github.com/exadel-inc/ui-playground/commit/bc9c8b8a64d841b7491d19be5eca11badf343ed9))
* **select-setting:** fix styles path ([314370c](https://github.com/exadel-inc/ui-playground/commit/314370c1212c2c57bae1670ea3c4d0b8516b8f4e))
* **select-setting:** lint fix ([1d07ee6](https://github.com/exadel-inc/ui-playground/commit/1d07ee697ad9925a8fda804490b00a4333a9bb02))
* **select-setting:** lint fix ([c6f9b79](https://github.com/exadel-inc/ui-playground/commit/c6f9b797d2dee4613320ea79b9d47f4f5d0dca19))
* **select-setting:** listen closest root only for theme changes ([148987e](https://github.com/exadel-inc/ui-playground/commit/148987ef928f612a6f139f78b8ae4fa34f9ed06a))
* **select-setting:** pr fix ([ab525c4](https://github.com/exadel-inc/ui-playground/commit/ab525c49651d11b0e5c69b7d348ff17c7e733940))
* **select-setting:** refactor theme listener ([f840316](https://github.com/exadel-inc/ui-playground/commit/f840316dc8f5b7bbed50f565079f88ee69bafd88))
* **select-setting:** reset select class on light theme ([a1d749e](https://github.com/exadel-inc/ui-playground/commit/a1d749e2e0dc368633e37fee5de9581f3f3bc0e2))
* **select:** fix theme change event name for listener ([2b19b39](https://github.com/exadel-inc/ui-playground/commit/2b19b39843c060d183f17612c43c1c70e454bf15))
* **select:** remove memoize() from values getter ([0246fa1](https://github.com/exadel-inc/ui-playground/commit/0246fa1dac87c017a88992b39df21e3a9b5258cc))
* separated root and options attribute update ([546ca5c](https://github.com/exadel-inc/ui-playground/commit/546ca5cdcc2e27ad17ab0bb04f712c55e125c32f))
* **settings/editor:** rollback ([ab8f18b](https://github.com/exadel-inc/ui-playground/commit/ab8f18b1a1fbcdb45e5491244ce883b00dec7d41))
* **settings/editor:** rollback ([897d619](https://github.com/exadel-inc/ui-playground/commit/897d619dc83bc820341438c628181563362e57ff))
* **settings:** change settings register order ([033df78](https://github.com/exadel-inc/ui-playground/commit/033df78593259a44850a34692cde38c3d39ea226))
* **settings:** fix collapse animation on mobile ([603379b](https://github.com/exadel-inc/ui-playground/commit/603379bb3de7f42f18d31dc5290ccb4a7ed9c11b))
* **settings:** fix collapse animation on mobile ([ef17a6e](https://github.com/exadel-inc/ui-playground/commit/ef17a6edc4608b6185be8c6f7974295a77b88210))
* **settings:** remove unused class settings ([bb208c1](https://github.com/exadel-inc/ui-playground/commit/bb208c1c855e2745070c546ff6e2dccbd2dee22f))
* **slider-setting:** cosmetic fix ([383d950](https://github.com/exadel-inc/ui-playground/commit/383d9507c89eeffa3f32c26d36ab88a8866c8336))
* **slider-setting:** lint fix ([6d6110b](https://github.com/exadel-inc/ui-playground/commit/6d6110b3123ff1b54e0a4af74d57e768f918d7e4))
* **slider-setting:** lint fix ([359b8ce](https://github.com/exadel-inc/ui-playground/commit/359b8ce84dcb3b3c56b108192e742384113dd1e8))
* **slider-setting:** pr fix ([3ef3dcf](https://github.com/exadel-inc/ui-playground/commit/3ef3dcff0ba98f4e905e4281eb3e998e8c1b45db))
* **style:** apply styles for child uip elements only ([19107b4](https://github.com/exadel-inc/ui-playground/commit/19107b4c4b0971c8cd7c1355e668040a6ba5e0be))
* **uip-bool-setting:** fix bool setting inconsistent state ([3b551e9](https://github.com/exadel-inc/ui-playground/commit/3b551e9a453374c0262a478d8be32408e0f53bc7))
* **uip-bool-setting:** fix bool setting styles ([bbe3be6](https://github.com/exadel-inc/ui-playground/commit/bbe3be6277e9fdd2d977ba7e66b6ee85ed1a21d3))
* **uip-editor:** fix bug with horizontal scroll ([62efbf5](https://github.com/exadel-inc/ui-playground/commit/62efbf5603f0f7d708b5f284bf74515a1b4a035f))
* **uip-plugin:** set right 'state:change' listener ([e3755f1](https://github.com/exadel-inc/ui-playground/commit/e3755f1d0902844c4244e2d361e52e8c6bc2735c))
* **uip-preview:** fix clearing innerHTML ([d5f7159](https://github.com/exadel-inc/ui-playground/commit/d5f7159d7e459e0ce7a5799b9581c991ed208066))
* **uip-select-setting:** fix esl-select styles ([5ecc868](https://github.com/exadel-inc/ui-playground/commit/5ecc868083846981471a55c456244816bd80a0e3))
* **uip-setting:** fix adding extra whitespace when changing value ([9d47b91](https://github.com/exadel-inc/ui-playground/commit/9d47b91f68616f998322bae9422105148ba7ac13))
* **uip-setting:** fix creating multiple setting's fields ([1e2b816](https://github.com/exadel-inc/ui-playground/commit/1e2b8167ad3af204dc7de1240b4391b1513ddb42))
* **uip-setting:** fix labels styles ([c877198](https://github.com/exadel-inc/ui-playground/commit/c877198f301e8384aeb6cbad7f5b4f19f990f7bc))
* **uip-setting:** js-ling fix ([85caef2](https://github.com/exadel-inc/ui-playground/commit/85caef27ce13705c8c859e944047472e7334c001))
* **uip-setting:** lint fix ([8520c68](https://github.com/exadel-inc/ui-playground/commit/8520c68171089e1601a197c425a1f83f7f2d236e))
* **uip-setting:** pr fix ([25a3e65](https://github.com/exadel-inc/ui-playground/commit/25a3e6525d07930bf272d819c452323a758f4acd))
* **uip-setting:** pr fix ([0c578ad](https://github.com/exadel-inc/ui-playground/commit/0c578ad0154a5f411db6d902a07251b748046803))
* **uip-setting:** prioritize setting's target over settings target ([1702b7a](https://github.com/exadel-inc/ui-playground/commit/1702b7aeadf187edb3e2c610c953103d694944c0))
* **uip-setting:** rename inconsistency message ([6a5dfb7](https://github.com/exadel-inc/ui-playground/commit/6a5dfb7a243575b3b5263481fa8f7567cecf494f))
* **uip-settings:** fix settings display ([803256b](https://github.com/exadel-inc/ui-playground/commit/803256b44b663aa7114b73b48de38770c59d0ae2))


### Features

* added memoization ([cf8b948](https://github.com/exadel-inc/ui-playground/commit/cf8b948077fce56ee30f4c091f799033969282f1))
* added optional resizable attribute for preview ([de49cf0](https://github.com/exadel-inc/ui-playground/commit/de49cf0b15cc75c8e2ffd3bc80decf057c4f4244))
* added optional resizable attribute for preview ([c714aad](https://github.com/exadel-inc/ui-playground/commit/c714aade4a89a697a8bf587415bae8a52fbcbafd))
* added sub/unsub for resize observer ([84c657b](https://github.com/exadel-inc/ui-playground/commit/84c657bf9238552eddea5194862e1ccb525f6b5a))
* **alert:** style alert for copy event ([f43ce4e](https://github.com/exadel-inc/ui-playground/commit/f43ce4ed3672f9e3837b6d77a0fdf2e9f5e9c14c))
* change fired markup instance ([5c8984f](https://github.com/exadel-inc/ui-playground/commit/5c8984f2fd3e06058c0f73a476833bd81f2fdc69))
* changed layout; added editor/settings collapsing feat; added header ([cd27806](https://github.com/exadel-inc/ui-playground/commit/cd278066aa790a323d0a201e86d6a22e1ae1aafb))
* **core:** add jsdoc for core elements ([bf75dec](https://github.com/exadel-inc/ui-playground/commit/bf75deceb0293c89912ce995fb95bb6ae616fb63))
* **demo-content:** add more demo content ([88cf696](https://github.com/exadel-inc/ui-playground/commit/88cf69669a03b4caae39e479fbb417790c3ba537))
* **dependencies:** update esl version ([97eabdc](https://github.com/exadel-inc/ui-playground/commit/97eabdcfd334197217d6e809f87f319655c30544))
* **dependencies:** update esl version ([a78c9b8](https://github.com/exadel-inc/ui-playground/commit/a78c9b8c75a887e935fbd5c773a64c4110e5b2bf))
* **docs-links:** add plugin to replace links domains ([872a7b6](https://github.com/exadel-inc/ui-playground/commit/872a7b6ded1a0b07dd861cb436506c4632ed1f8b))
* **docs:** pr fix ([44d1e28](https://github.com/exadel-inc/ui-playground/commit/44d1e2824de64d8d97f2822c17f078144b6b13f9))
* **docs:** update components docs ([2106d71](https://github.com/exadel-inc/ui-playground/commit/2106d71742644700dfdd847d240234337c5b76db))
* **editor:** editor height matches content ([a5b7719](https://github.com/exadel-inc/ui-playground/commit/a5b771982d76e190830e06e4010c996c9b37ef01))
* **editor:** move ace only related logic to separate module ([13c44b3](https://github.com/exadel-inc/ui-playground/commit/13c44b36ea39fd841063e2a6822c6ed1f8a930ae))
* **editor:** move ace only related logic to separate module ([1583e5e](https://github.com/exadel-inc/ui-playground/commit/1583e5ebc445ae03b7755fb29cef0da387076dc8))
* **editor:** move editor to dynamic components ([0b31c10](https://github.com/exadel-inc/ui-playground/commit/0b31c103e707793e860344c5e8976d92f41d2555))
* **editor:** update jsdocs ([0eb1eaa](https://github.com/exadel-inc/ui-playground/commit/0eb1eaa7ffc75dfff08eda8c5590d020659a0794))
* **gh-actions:** add gh action for deploying to gh pages ([6680ef2](https://github.com/exadel-inc/ui-playground/commit/6680ef2e97920c223722fbc56c728dce2c7af70f))
* **gh-actions:** update actions version ([b94b56a](https://github.com/exadel-inc/ui-playground/commit/b94b56aa81ba88c19d8f7897f7e29163a3f08a00))
* **gh-pages:** add sitemap ([94fb6de](https://github.com/exadel-inc/ui-playground/commit/94fb6de6fb0c5d45445de3bd70984d858e474976))
* **icons:** add icons for options ([9d9154f](https://github.com/exadel-inc/ui-playground/commit/9d9154f2c15b6118331bd39f6a38eb99aa6f1828))
* ie11 support and autoprefixer config ([4da38bb](https://github.com/exadel-inc/ui-playground/commit/4da38bbef5d8e38044658214a6c75360d3413d01))
* introduce UIPOptions component and html refactoring ([a68a9d0](https://github.com/exadel-inc/ui-playground/commit/a68a9d0d70ffb670c67882f488200c5d996b5c52))
* **jsdoc:** update docs with new theme/mode change strategy ([5274605](https://github.com/exadel-inc/ui-playground/commit/5274605e7a9e46edb64a7d1212e3520d24f9d552))
* **landing-page:** add core and general sections ([81e2250](https://github.com/exadel-inc/ui-playground/commit/81e22500bb3f4e1dac3ce8678773994366b59f93))
* **landing-page:** add UIPSetting docs to landing page ([0c660f7](https://github.com/exadel-inc/ui-playground/commit/0c660f7b91ddb94624c6451c1b69b86349b89f18))
* **markdown:** update markdown links ([2a1faa9](https://github.com/exadel-inc/ui-playground/commit/2a1faa98b848d0c5c56e59b0626d8a3778e2d650))
* move UIP options to attributes, rework uip-editor themes control ([7942a5a](https://github.com/exadel-inc/ui-playground/commit/7942a5ac2a62a64632c1f9b53a6f2478fafb03b4)), closes [#122](https://github.com/exadel-inc/ui-playground/issues/122)
* **option:** implement uip-option ([f363889](https://github.com/exadel-inc/ui-playground/commit/f3638891234bc608ac8ba7d9a413372d864215d4))
* **options:** add attributes for hiding options ([3556108](https://github.com/exadel-inc/ui-playground/commit/35561081f556513a21909f890bb7bc82b9109bfb))
* **options:** add icon hiding/appearing on attribute change ([ea1f67b](https://github.com/exadel-inc/ui-playground/commit/ea1f67bc43833b4b24cd6190836b3bdbbe5a97ab))
* **options:** add SPACE key handling for options ([4c456b9](https://github.com/exadel-inc/ui-playground/commit/4c456b91b9bbefc0e5a393ab39c825222e4d1d27))
* **options:** fix map incorrect options map reinitialization ([1b3d174](https://github.com/exadel-inc/ui-playground/commit/1b3d1744db900ea52acc43ada2eb3f9a156273a8))
* **options:** fix option active state on inserting to dom ([fe24ff4](https://github.com/exadel-inc/ui-playground/commit/fe24ff4c57afe1b326c989d261dac2cc4bc0c277))
* **options:** pr fixes ([6ddf72f](https://github.com/exadel-inc/ui-playground/commit/6ddf72f17e6ce37b671bfa7b12a123f9283cfebb))
* **options:** refactor option config styles ([c32a1e6](https://github.com/exadel-inc/ui-playground/commit/c32a1e67be419d249a6bd2b563dd6b29914b9890))
* **options:** replace svg with inline background ([eb8170c](https://github.com/exadel-inc/ui-playground/commit/eb8170ca550a8520c601206cac60845fa0ff6b6e))
* **options:** update options svg styles ([e4686ba](https://github.com/exadel-inc/ui-playground/commit/e4686bad2512edbf58988cc65ff5c2eaa051b034))
* **playground:** create example with two uiproots ([0c66e7c](https://github.com/exadel-inc/ui-playground/commit/0c66e7c4765b3d3f0641c8d0e69c3a28cd43e164))
* **rtl-option:** cosmetic fixes ([4f2f86c](https://github.com/exadel-inc/ui-playground/commit/4f2f86c4d0f274b2be48d203facd1dcb552f8417))
* **rtl-option:** implement rtl switcher option ([6ca2a31](https://github.com/exadel-inc/ui-playground/commit/6ca2a3136d9baae298a6cc3d6bc390ed319cc160))
* **rtl-option:** replace dir attribute with styles ([53f915f](https://github.com/exadel-inc/ui-playground/commit/53f915fce7867ff938a9e548528919b50d318f5a))
* **select-setting:** add dark-theme styling ([6269d31](https://github.com/exadel-inc/ui-playground/commit/6269d319d6ffdca19a867c511f6350818682be72))
* **setting:** disable setting when there are no targets ([7297748](https://github.com/exadel-inc/ui-playground/commit/72977488f37393e190218f7a0c913cf29eaa67fd))
* **setting:** move disable logic to setter ([fd1b479](https://github.com/exadel-inc/ui-playground/commit/fd1b479aef5e59916ab7736edc2d58378f76ddfe))
* **settings:** create state model class ([191afe7](https://github.com/exadel-inc/ui-playground/commit/191afe7c06199ecc084eb967db76250c5cac20df))
* **setting:** style disabled settings ([f769a18](https://github.com/exadel-inc/ui-playground/commit/f769a182ca1d3a151de5577f949f90429dbf273c))
* **slider-setting:** create docs/update examples for slider setting ([10f9768](https://github.com/exadel-inc/ui-playground/commit/10f97682db92cef47203e0cb573539adcde9b859))
* **slider-setting:** implement slider setting ([96eb2b5](https://github.com/exadel-inc/ui-playground/commit/96eb2b55d330814433200342d2a85c9deb80903c))
* **snippets:** method name fix ([38a4c5e](https://github.com/exadel-inc/ui-playground/commit/38a4c5eec5b010e5aa634b38efda63d3c8a36b4c))
* state-model as observable ([48caeeb](https://github.com/exadel-inc/ui-playground/commit/48caeeb3af3e5396bacc35270d7ef7a1a992f31d))
* **state-model:** add setting/getting attributes from root ([4966f7d](https://github.com/exadel-inc/ui-playground/commit/4966f7d7732c61ccb684853e67461475fb2992e7))
* **state:** fire state changing as microtask ([1d16afe](https://github.com/exadel-inc/ui-playground/commit/1d16afea26c5f0a9590c724d70867d542ba16e07))
* **state:** rename method ([1f7917a](https://github.com/exadel-inc/ui-playground/commit/1f7917ab75a031d954f410e5e7c6c2d16bbe2392))
* **state:** rename method ([e51f653](https://github.com/exadel-inc/ui-playground/commit/e51f653c598eb46119abb7816c083bce2396003c))
* **state:** set fire state changing for several state modifications ([58c8304](https://github.com/exadel-inc/ui-playground/commit/58c8304d6823de697ea239b01ddea1d39abb732e))
* **uip elements:** add jsdoc for UIPPreview, UIPOptions and UIPSnippets ([4dfb265](https://github.com/exadel-inc/ui-playground/commit/4dfb265f62fa8ae9cc66c31cfeb563b3b9fd2446))
* **uip-bool-setting:** implement uip-setting interface ([118e2e4](https://github.com/exadel-inc/ui-playground/commit/118e2e41576a782807a291f4adc1b2ae86948f7c))
* **uip-editor:** add jsdoc for UIPEditor ([a7fe18f](https://github.com/exadel-inc/ui-playground/commit/a7fe18f0cb34bf57988327c423023e01e5114d8e))
* **uip-editor:** make wrapping on reaching editor's width by default ([95e8647](https://github.com/exadel-inc/ui-playground/commit/95e8647f46255c23da34b571e5ae7fba3d30a388))
* **uip-elements:** reduce token-list-utils methods complexity ([e60276d](https://github.com/exadel-inc/ui-playground/commit/e60276d78ef3aa8ab83cc4b5b91a95b587bbf704))
* **uip-elements:** tech review changes ([ea2f084](https://github.com/exadel-inc/ui-playground/commit/ea2f084d10d0d02188ca89f290f9d53ea913fc49))
* **uip-model:** add ability to identify last state modifier; add model shorthand to uip-plugin ([bdd846a](https://github.com/exadel-inc/ui-playground/commit/bdd846aa1a4229f01070497c61f27ddfeb0a8f51))
* **uip-model:** merge setAttribute & transformAttribute methods ([c192ae2](https://github.com/exadel-inc/ui-playground/commit/c192ae2b81fdeb85e7aefc93afc3c38995591af1))
* **uip-preview:** add an ability to center preview content ([0491d8e](https://github.com/exadel-inc/ui-playground/commit/0491d8e2e9144192034e4f6e491182cbbc1e1e78))
* **uip-root:** move StateModel from settings to root ([259ecae](https://github.com/exadel-inc/ui-playground/commit/259ecae5cf29ee7bb3e2c1ae1fecdfe9b5236c77))
* **uip-select-setting:** implement uip-setting interface ([98a311f](https://github.com/exadel-inc/ui-playground/commit/98a311fe2b1508638977885f12960500cb2a8538))
* **uip-setting:** add message to setInconsistency() ([a2be1da](https://github.com/exadel-inc/ui-playground/commit/a2be1da2d23c72a0bba1fb5bd5de0730b7cb9633))
* **uip-setting:** add rendering settings labels ([11a087e](https://github.com/exadel-inc/ui-playground/commit/11a087ed66b91b263645dd3eea4042e934bb2f23))
* **uip-setting:** create array-utils class ([5f66996](https://github.com/exadel-inc/ui-playground/commit/5f669964f7a632283c6d78ab41d2124e63e7e4e6))
* **uip-setting:** create demo settings ([d05ecac](https://github.com/exadel-inc/ui-playground/commit/d05ecac43132d0894ac02c69f7f49daaa1f12bc1))
* **uip-setting:** eslint fix ([d230de1](https://github.com/exadel-inc/ui-playground/commit/d230de13624c70bfed4e00e56d70cf94fa709f97))
* **uip-setting:** implement applyTo/updateFrom ([50badf4](https://github.com/exadel-inc/ui-playground/commit/50badf4ab83ee8be0b4e74d84d0c0a81f96d5c39))
* **uip-setting:** implement new setInconsistency() logic ([1b7a9b7](https://github.com/exadel-inc/ui-playground/commit/1b7a9b71a2f10d9d4873faeaaedcdd5ba9fd1ab8))
* **uip-setting:** implement setInconsistency for select setting ([6f3883c](https://github.com/exadel-inc/ui-playground/commit/6f3883c2c375681a4f7cab31cca8fc37ca52c057))
* **uip-setting:** move $field initiation in a separate method ([85e4498](https://github.com/exadel-inc/ui-playground/commit/85e44987dc7d2b549fa772fd8c84ad380a2b0752))
* **uip-settings:** add jsdoc for UIPSettings, UIPSetting ([01678d2](https://github.com/exadel-inc/ui-playground/commit/01678d22f1a41be34631e955ea721973510fc9f0))
* **uip-settings:** add UIPModel, apply new setting methods to handle changes ([ad46e3b](https://github.com/exadel-inc/ui-playground/commit/ad46e3b6971a40a007c31c20e801af5bccc401fb))
* **uip-setting:** setting interface ([a9eacf3](https://github.com/exadel-inc/ui-playground/commit/a9eacf39d148e2d5c1fd00d7267990a52a4e4090))
* **uip-setting:** setting interface methods ([e682aab](https://github.com/exadel-inc/ui-playground/commit/e682aab4add1987159c9cdd7a5be267bce2f58dc))
* **uip-settings:** reorganize uip-settings to the new model ([61cd265](https://github.com/exadel-inc/ui-playground/commit/61cd2655249ef50a4f3ae94758f2e2da4a77fa7c))
* **uip-snippets:** hide uip-snippets when there is only one snippet ([3556008](https://github.com/exadel-inc/ui-playground/commit/3556008ff0c6b20e8a6103b0972e6589cbb3a92c))
* **uip-text-setting:** implement uip-setting interface ([6852aa6](https://github.com/exadel-inc/ui-playground/commit/6852aa6c1348e1453e295615fa5620008e577af6))
* **uip-utils:** add jsdoc utils ([7692fc8](https://github.com/exadel-inc/ui-playground/commit/7692fc8722629a4e98cbed747ac666994e5e3c4a))
* update header ([78adb8c](https://github.com/exadel-inc/ui-playground/commit/78adb8c4761bb3103825a1639908330a2865aee8))
* update header (change selectors) ([c60ed14](https://github.com/exadel-inc/ui-playground/commit/c60ed14f731864af7d76c91a00e6ab7291b33287))
* update header (remove unnecessary comments) ([d043d73](https://github.com/exadel-inc/ui-playground/commit/d043d730dda1ca1831729ebd4f47aa9a525c2be2))

# [1.0.0-beta.12](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.11...v1.0.0-beta.12) (2022-08-19)


### Bug Fixes

* **options:** remove margin-left for options ([d7d240c](https://github.com/exadel-inc/ui-playground/commit/d7d240cce1aafd3cdc81cba1e6f7fbbc3441e5ad))
* **registration:** lint fix ([05b43e4](https://github.com/exadel-inc/ui-playground/commit/05b43e4295794deea57a4bcc1f76b4f3be42ed32))
* **rtl-option:** add text-alignment to rtl option ([b97617c](https://github.com/exadel-inc/ui-playground/commit/b97617c22ea5d0523bc21f22aa8aaa87f551ca2a))
* **select-setting:** lint fix ([1d07ee6](https://github.com/exadel-inc/ui-playground/commit/1d07ee697ad9925a8fda804490b00a4333a9bb02))
* **select-setting:** lint fix ([c6f9b79](https://github.com/exadel-inc/ui-playground/commit/c6f9b797d2dee4613320ea79b9d47f4f5d0dca19))
* **select-setting:** listen closest root only for theme changes ([148987e](https://github.com/exadel-inc/ui-playground/commit/148987ef928f612a6f139f78b8ae4fa34f9ed06a))
* **select-setting:** refactor theme listener ([f840316](https://github.com/exadel-inc/ui-playground/commit/f840316dc8f5b7bbed50f565079f88ee69bafd88))
* **select-setting:** reset select class on light theme ([a1d749e](https://github.com/exadel-inc/ui-playground/commit/a1d749e2e0dc368633e37fee5de9581f3f3bc0e2))
* **select:** fix theme change event name for listener ([2b19b39](https://github.com/exadel-inc/ui-playground/commit/2b19b39843c060d183f17612c43c1c70e454bf15))
* **settings:** change settings register order ([033df78](https://github.com/exadel-inc/ui-playground/commit/033df78593259a44850a34692cde38c3d39ea226))


### Features

* **select-setting:** add dark-theme styling ([6269d31](https://github.com/exadel-inc/ui-playground/commit/6269d319d6ffdca19a867c511f6350818682be72))

# [1.0.0-beta.11](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.10...v1.0.0-beta.11) (2022-06-27)

# [1.0.0-beta.10](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.9...v1.0.0-beta.10) (2022-06-15)


### Bug Fixes

* external dropdown menu is under internal dropdown menu (possible fixes) ([ea695c2](https://github.com/exadel-inc/ui-playground/commit/ea695c2938c780b2491adbce1954f68d2cf9f64c))
* fix paths ([e285361](https://github.com/exadel-inc/ui-playground/commit/e285361582c11cbbc91cffb40082ec0b06057fe1))
* **icons:** optimize svg icons ([0d71d2a](https://github.com/exadel-inc/ui-playground/commit/0d71d2a2bf98f3cfe5c8db3cbf0fac4a7a470dc3))
* **page:** remove global .main styles from example ([a03212d](https://github.com/exadel-inc/ui-playground/commit/a03212d7b4910f89bf1db7a104841725a73d885b))
* **path:** rename sample styles file ([f049ea8](https://github.com/exadel-inc/ui-playground/commit/f049ea84ac408a854eebeee30a00c985827700d7))
* pr fixes ([3603cb9](https://github.com/exadel-inc/ui-playground/commit/3603cb91f44824ff8a4617456fabb0eeadea053a))
* pr images ([a60fba8](https://github.com/exadel-inc/ui-playground/commit/a60fba853e1b3bd91f06ed0b12d7670cca0ec964))


### Features

* **options:** add SPACE key handling for options ([4c456b9](https://github.com/exadel-inc/ui-playground/commit/4c456b91b9bbefc0e5a393ab39c825222e4d1d27))
* **options:** replace svg with inline background ([eb8170c](https://github.com/exadel-inc/ui-playground/commit/eb8170ca550a8520c601206cac60845fa0ff6b6e))
* **playground:** create example with two uiproots ([0c66e7c](https://github.com/exadel-inc/ui-playground/commit/0c66e7c4765b3d3f0641c8d0e69c3a28cd43e164))
* update header ([78adb8c](https://github.com/exadel-inc/ui-playground/commit/78adb8c4761bb3103825a1639908330a2865aee8))
* update header (change selectors) ([c60ed14](https://github.com/exadel-inc/ui-playground/commit/c60ed14f731864af7d76c91a00e6ab7291b33287))
* update header (remove unnecessary comments) ([d043d73](https://github.com/exadel-inc/ui-playground/commit/d043d730dda1ca1831729ebd4f47aa9a525c2be2))

# [1.0.0-beta.9](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.8...v1.0.0-beta.9) (2022-04-22)


### Bug Fixes

* fixed snippet dropdown scrollbar blinking ([17bc2a5](https://github.com/exadel-inc/ui-playground/commit/17bc2a5ae4949aec75c9f7e36382f95fb9bdbe5a))
* **options:** lint fix ([5d71196](https://github.com/exadel-inc/ui-playground/commit/5d71196e08f3a24829f8cb2faad12af1c3a9f10b))
* **options:** pr fix ([31cdd93](https://github.com/exadel-inc/ui-playground/commit/31cdd935565d7dddabfc79a64083c07b41b05e27))
* **option:** style dark-theme options ([2c70b58](https://github.com/exadel-inc/ui-playground/commit/2c70b589aea9db43fded32bbcb79941b837c21a6))
* **package-lock:** update lock.json ([bdd9606](https://github.com/exadel-inc/ui-playground/commit/bdd9606a09e364ca30b69c3c02b69f29c14856ec))
* **plugins:** add UIPSettings to exports ([35b4507](https://github.com/exadel-inc/ui-playground/commit/35b45071407927462b93ef9fac089f7b7c91cf6a))
* **replace-links:** replace 'replaceAll' with 'replace' to support 14th node ([c74ef33](https://github.com/exadel-inc/ui-playground/commit/c74ef3358124767f13d6f7656e9a0eaf8ab8fc2d))
* **root:** refactor uip-root attributes' docs ([1cf7791](https://github.com/exadel-inc/ui-playground/commit/1cf77911b6c3fba0bf8e55e3e72ef5527bf67005))
* **rtl-option:** change 'dir' target ([4c9a2d5](https://github.com/exadel-inc/ui-playground/commit/4c9a2d502cf62414623f7ef386bbb548efa0d2eb))
* **select-setting:** fix empty option processing ([d1b9760](https://github.com/exadel-inc/ui-playground/commit/d1b9760e067372df588fdc9ecdcc0ec4f9a787cd))
* **select-setting:** fix options processing ([bc9c8b8](https://github.com/exadel-inc/ui-playground/commit/bc9c8b8a64d841b7491d19be5eca11badf343ed9))
* **select-setting:** fix styles path ([314370c](https://github.com/exadel-inc/ui-playground/commit/314370c1212c2c57bae1670ea3c4d0b8516b8f4e))
* **select-setting:** pr fix ([ab525c4](https://github.com/exadel-inc/ui-playground/commit/ab525c49651d11b0e5c69b7d348ff17c7e733940))
* **slider-setting:** cosmetic fix ([383d950](https://github.com/exadel-inc/ui-playground/commit/383d9507c89eeffa3f32c26d36ab88a8866c8336))
* **slider-setting:** lint fix ([6d6110b](https://github.com/exadel-inc/ui-playground/commit/6d6110b3123ff1b54e0a4af74d57e768f918d7e4))
* **slider-setting:** lint fix ([359b8ce](https://github.com/exadel-inc/ui-playground/commit/359b8ce84dcb3b3c56b108192e742384113dd1e8))
* **slider-setting:** pr fix ([3ef3dcf](https://github.com/exadel-inc/ui-playground/commit/3ef3dcff0ba98f4e905e4281eb3e998e8c1b45db))


### Features

* changed layout; added editor/settings collapsing feat; added header ([cd27806](https://github.com/exadel-inc/ui-playground/commit/cd278066aa790a323d0a201e86d6a22e1ae1aafb))
* **docs-links:** add plugin to replace links domains ([872a7b6](https://github.com/exadel-inc/ui-playground/commit/872a7b6ded1a0b07dd861cb436506c4632ed1f8b))
* **icons:** add icons for options ([9d9154f](https://github.com/exadel-inc/ui-playground/commit/9d9154f2c15b6118331bd39f6a38eb99aa6f1828))
* **option:** implement uip-option ([f363889](https://github.com/exadel-inc/ui-playground/commit/f3638891234bc608ac8ba7d9a413372d864215d4))
* **options:** add attributes for hiding options ([3556108](https://github.com/exadel-inc/ui-playground/commit/35561081f556513a21909f890bb7bc82b9109bfb))
* **options:** update options svg styles ([e4686ba](https://github.com/exadel-inc/ui-playground/commit/e4686bad2512edbf58988cc65ff5c2eaa051b034))
* **rtl-option:** cosmetic fixes ([4f2f86c](https://github.com/exadel-inc/ui-playground/commit/4f2f86c4d0f274b2be48d203facd1dcb552f8417))
* **rtl-option:** implement rtl switcher option ([6ca2a31](https://github.com/exadel-inc/ui-playground/commit/6ca2a3136d9baae298a6cc3d6bc390ed319cc160))
* **rtl-option:** replace dir attribute with styles ([53f915f](https://github.com/exadel-inc/ui-playground/commit/53f915fce7867ff938a9e548528919b50d318f5a))
* **slider-setting:** create docs/update examples for slider setting ([10f9768](https://github.com/exadel-inc/ui-playground/commit/10f97682db92cef47203e0cb573539adcde9b859))
* **slider-setting:** implement slider setting ([96eb2b5](https://github.com/exadel-inc/ui-playground/commit/96eb2b55d330814433200342d2a85c9deb80903c))
* **snippets:** method name fix ([38a4c5e](https://github.com/exadel-inc/ui-playground/commit/38a4c5eec5b010e5aa634b38efda63d3c8a36b4c))
* **state:** fire state changing as microtask ([1d16afe](https://github.com/exadel-inc/ui-playground/commit/1d16afea26c5f0a9590c724d70867d542ba16e07))
* **state:** rename method ([1f7917a](https://github.com/exadel-inc/ui-playground/commit/1f7917ab75a031d954f410e5e7c6c2d16bbe2392))
* **state:** rename method ([e51f653](https://github.com/exadel-inc/ui-playground/commit/e51f653c598eb46119abb7816c083bce2396003c))
* **state:** set fire state changing for several state modifications ([58c8304](https://github.com/exadel-inc/ui-playground/commit/58c8304d6823de697ea239b01ddea1d39abb732e))

# [1.0.0-beta.8](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.7...v1.0.0-beta.8) (2021-11-16)


### Bug Fixes

* **docs:** pr fix ([9e1a22c](https://github.com/exadel-inc/ui-playground/commit/9e1a22cb4c34f1ac42acc7dc013c876c24eecbfe))
* **eleventy:** update urls with base path ([56c365a](https://github.com/exadel-inc/ui-playground/commit/56c365aef3f47057ff7365e42e8ca79bb1bf14ce))


### Features

* **gh-actions:** add gh action for deploying to gh pages ([6680ef2](https://github.com/exadel-inc/ui-playground/commit/6680ef2e97920c223722fbc56c728dce2c7af70f))
* **gh-actions:** update actions version ([b94b56a](https://github.com/exadel-inc/ui-playground/commit/b94b56aa81ba88c19d8f7897f7e29163a3f08a00))
* **gh-pages:** add sitemap ([94fb6de](https://github.com/exadel-inc/ui-playground/commit/94fb6de6fb0c5d45445de3bd70984d858e474976))
* **landing-page:** add core and general sections ([81e2250](https://github.com/exadel-inc/ui-playground/commit/81e22500bb3f4e1dac3ce8678773994366b59f93))
* **landing-page:** add UIPSetting docs to landing page ([0c660f7](https://github.com/exadel-inc/ui-playground/commit/0c660f7b91ddb94624c6451c1b69b86349b89f18))
* **markdown:** update markdown links ([2a1faa9](https://github.com/exadel-inc/ui-playground/commit/2a1faa98b848d0c5c56e59b0626d8a3778e2d650))
* **uip-snippets:** hide uip-snippets when there is only one snippet ([3556008](https://github.com/exadel-inc/ui-playground/commit/3556008ff0c6b20e8a6103b0972e6589cbb3a92c))

# [1.0.0-beta.7](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.6...v1.0.0-beta.7) (2021-08-24)


### Bug Fixes

* separated root and options attribute update ([546ca5c](https://github.com/exadel-inc/ui-playground/commit/546ca5cdcc2e27ad17ab0bb04f712c55e125c32f))
* **jsdoc:** pr fix ([37cc4c0](https://github.com/exadel-inc/ui-playground/commit/37cc4c0e599705bf95560f8b48c1e0d9c6305d23))
* fix typing path in package.json ([3b4e211](https://github.com/exadel-inc/ui-playground/commit/3b4e21102bdd2c6778043c1d7e9cc00928303589))
* **jsdoc:** fix settings case ([2191910](https://github.com/exadel-inc/ui-playground/commit/2191910d6c4299dc165618e25b27ddfbdee4e7cd))
* **jsdoc:** pr fix ([21c2ba6](https://github.com/exadel-inc/ui-playground/commit/21c2ba68cce8a8fd0f96a40bef3e2cbdeb4e814e))
* **jsdoc:** pr fix ([586894a](https://github.com/exadel-inc/ui-playground/commit/586894ab08a7dd4a6a0ab8cfcbd22d08622c1c36))
* **jsdoc:** pr fix ([9d870cc](https://github.com/exadel-inc/ui-playground/commit/9d870cc171e3515b1d83b5b1b1979d674535253a))
* **jsdoc:** remove empty comments ([ca1db7f](https://github.com/exadel-inc/ui-playground/commit/ca1db7fe66eaacd5cb1103778437894ffb8c625f))


### Features

* **core:** add jsdoc for core elements ([bf75dec](https://github.com/exadel-inc/ui-playground/commit/bf75deceb0293c89912ce995fb95bb6ae616fb63))
* **jsdoc:** update docs with new theme/mode change strategy ([5274605](https://github.com/exadel-inc/ui-playground/commit/5274605e7a9e46edb64a7d1212e3520d24f9d552))
* **uip elements:** add jsdoc for UIPPreview, UIPOptions and UIPSnippets ([4dfb265](https://github.com/exadel-inc/ui-playground/commit/4dfb265f62fa8ae9cc66c31cfeb563b3b9fd2446))
* **uip-editor:** add jsdoc for UIPEditor ([a7fe18f](https://github.com/exadel-inc/ui-playground/commit/a7fe18f0cb34bf57988327c423023e01e5114d8e))
* **uip-settings:** add jsdoc for UIPSettings, UIPSetting ([01678d2](https://github.com/exadel-inc/ui-playground/commit/01678d22f1a41be34631e955ea721973510fc9f0))
* **uip-utils:** add jsdoc utils ([7692fc8](https://github.com/exadel-inc/ui-playground/commit/7692fc8722629a4e98cbed747ac666994e5e3c4a))

# [1.0.0-beta.6](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.5...v1.0.0-beta.6) (2021-07-30)


### Bug Fixes

* remove webpack noParse configuration ([ce0dc38](https://github.com/exadel-inc/ui-playground/commit/ce0dc382ffc4cc28a29e62ffad24aed0eeaeaef7))

# [1.0.0-beta.5](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.4...v1.0.0-beta.5) (2021-07-29)


### Bug Fixes

* add es5 output ([96fabbb](https://github.com/exadel-inc/ui-playground/commit/96fabbb8fe6739010589c303d8f809a53a628e44))
* fix webpack.config.prod ([361cfa9](https://github.com/exadel-inc/ui-playground/commit/361cfa97c9dc56849be71ff84ae406920fd6d60c))

# [1.0.0-beta.4](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.3...v1.0.0-beta.4) (2021-07-29)


### Bug Fixes

* add js-beautify types to dependencies, specify npm css path ([4477ad8](https://github.com/exadel-inc/ui-playground/commit/4477ad835bde001419b445e37e7c3a1bfda5df2f))

# [1.0.0-beta.3](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2021-07-27)


### Bug Fixes

* fix path to typing file in package.json ([fe9e2f7](https://github.com/exadel-inc/ui-playground/commit/fe9e2f7268ba157eef726ec3d47b362b803fc18c))


### Features

* move UIP options to attributes, rework uip-editor themes control ([7942a5a](https://github.com/exadel-inc/ui-playground/commit/7942a5ac2a62a64632c1f9b53a6f2478fafb03b4)), closes [#122](https://github.com/exadel-inc/ui-playground/issues/122)

# [1.0.0-beta.2](https://github.com/exadel-inc/ui-playground/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2021-07-20)


### Bug Fixes

* add src (temporary) and README.md to npm package ([7eccbc4](https://github.com/exadel-inc/ui-playground/commit/7eccbc457f129e47896e852cf2d6c1dc1da7f514))
* **demo-content:** pr fix ([e1daa8d](https://github.com/exadel-inc/ui-playground/commit/e1daa8d268c5243fef9e97dafaca3f093452184e))
* **events:** stop playground events bubbling after processing ([a6405dd](https://github.com/exadel-inc/ui-playground/commit/a6405dddfb034f604da9078b947904c7f8c954c9))
* **options:** fix displaying active options ([12abac8](https://github.com/exadel-inc/ui-playground/commit/12abac8b570538939b012230a2e0da66a2fdc4bd))
* **options:** fix options layout ([1169f4a](https://github.com/exadel-inc/ui-playground/commit/1169f4a91431ea48d2d0e4f9d8f135fbc07eca38))
* **style:** apply styles for child uip elements only ([19107b4](https://github.com/exadel-inc/ui-playground/commit/19107b4c4b0971c8cd7c1355e668040a6ba5e0be))
* **uip-bool-setting:** fix bool setting styles ([bbe3be6](https://github.com/exadel-inc/ui-playground/commit/bbe3be6277e9fdd2d977ba7e66b6ee85ed1a21d3))
* **uip-preview:** fix clearing innerHTML ([d5f7159](https://github.com/exadel-inc/ui-playground/commit/d5f7159d7e459e0ce7a5799b9581c991ed208066))
* **uip-setting:** fix creating multiple setting's fields ([1e2b816](https://github.com/exadel-inc/ui-playground/commit/1e2b8167ad3af204dc7de1240b4391b1513ddb42))


### Features

* **demo-content:** add more demo content ([88cf696](https://github.com/exadel-inc/ui-playground/commit/88cf69669a03b4caae39e479fbb417790c3ba537))
* **uip-elements:** reduce token-list-utils methods complexity ([e60276d](https://github.com/exadel-inc/ui-playground/commit/e60276d78ef3aa8ab83cc4b5b91a95b587bbf704))
* **uip-elements:** tech review changes ([ea2f084](https://github.com/exadel-inc/ui-playground/commit/ea2f084d10d0d02188ca89f290f9d53ea913fc49))
* **uip-model:** add ability to identify last state modifier; add model shorthand to uip-plugin ([bdd846a](https://github.com/exadel-inc/ui-playground/commit/bdd846aa1a4229f01070497c61f27ddfeb0a8f51))
* **uip-model:** merge setAttribute & transformAttribute methods ([c192ae2](https://github.com/exadel-inc/ui-playground/commit/c192ae2b81fdeb85e7aefc93afc3c38995591af1))
* change fired markup instance ([5c8984f](https://github.com/exadel-inc/ui-playground/commit/5c8984f2fd3e06058c0f73a476833bd81f2fdc69))
* state-model as observable ([48caeeb](https://github.com/exadel-inc/ui-playground/commit/48caeeb3af3e5396bacc35270d7ef7a1a992f31d))
* **uip-preview:** add an ability to center preview content ([0491d8e](https://github.com/exadel-inc/ui-playground/commit/0491d8e2e9144192034e4f6e491182cbbc1e1e78))

# 1.0.0-beta.1 (2021-05-20)


### Bug Fixes

* less build ([08d78d1](https://github.com/exadel-inc/ui-playground/commit/08d78d197f1de94fac30d9ad533dc7011442e58a))
* **array-utils:** rename ArrayUtils to TokenListUtils ([404cfcd](https://github.com/exadel-inc/ui-playground/commit/404cfcddebed1b6817617b2fd7b9ec99b34f944b))
* **editor:** replace brace with ace-builds dependency ([7f9d9fd](https://github.com/exadel-inc/ui-playground/commit/7f9d9fd334a40c25483660c1c6dbd049f639a872))
* **select-setting:** fix ESLSelect display ([573b546](https://github.com/exadel-inc/ui-playground/commit/573b546c7e8e0b5c5ed9b30594bfe789768aceaa))
* **settings:** remove unused class settings ([bb208c1](https://github.com/exadel-inc/ui-playground/commit/bb208c1c855e2745070c546ff6e2dccbd2dee22f))
* **uip-bool-setting:** fix bool setting inconsistent state ([3b551e9](https://github.com/exadel-inc/ui-playground/commit/3b551e9a453374c0262a478d8be32408e0f53bc7))
* **uip-editor:** fix bug with horizontal scroll ([62efbf5](https://github.com/exadel-inc/ui-playground/commit/62efbf5603f0f7d708b5f284bf74515a1b4a035f))
* **uip-plugin:** set right 'state:change' listener ([e3755f1](https://github.com/exadel-inc/ui-playground/commit/e3755f1d0902844c4244e2d361e52e8c6bc2735c))
* **uip-select-setting:** fix esl-select styles ([5ecc868](https://github.com/exadel-inc/ui-playground/commit/5ecc868083846981471a55c456244816bd80a0e3))
* **uip-setting:** fix adding extra whitespace when changing value ([9d47b91](https://github.com/exadel-inc/ui-playground/commit/9d47b91f68616f998322bae9422105148ba7ac13))
* **uip-setting:** fix labels styles ([c877198](https://github.com/exadel-inc/ui-playground/commit/c877198f301e8384aeb6cbad7f5b4f19f990f7bc))
* **uip-setting:** js-ling fix ([85caef2](https://github.com/exadel-inc/ui-playground/commit/85caef27ce13705c8c859e944047472e7334c001))
* **uip-setting:** lint fix ([8520c68](https://github.com/exadel-inc/ui-playground/commit/8520c68171089e1601a197c425a1f83f7f2d236e))
* **uip-setting:** pr fix ([25a3e65](https://github.com/exadel-inc/ui-playground/commit/25a3e6525d07930bf272d819c452323a758f4acd))
* **uip-setting:** pr fix ([0c578ad](https://github.com/exadel-inc/ui-playground/commit/0c578ad0154a5f411db6d902a07251b748046803))
* **uip-setting:** prioritize setting's target over settings target ([1702b7a](https://github.com/exadel-inc/ui-playground/commit/1702b7aeadf187edb3e2c610c953103d694944c0))
* **uip-setting:** rename inconsistency message ([6a5dfb7](https://github.com/exadel-inc/ui-playground/commit/6a5dfb7a243575b3b5263481fa8f7567cecf494f))
* **uip-settings:** fix settings display ([803256b](https://github.com/exadel-inc/ui-playground/commit/803256b44b663aa7114b73b48de38770c59d0ae2))
* replace double quotes with single quotes ([b52a735](https://github.com/exadel-inc/ui-playground/commit/b52a735579008a3ba7cec5964877d9eaf029f0b7))


### Features

* **dependencies:** update esl version ([97eabdc](https://github.com/exadel-inc/ui-playground/commit/97eabdcfd334197217d6e809f87f319655c30544))
* **dependencies:** update esl version ([a78c9b8](https://github.com/exadel-inc/ui-playground/commit/a78c9b8c75a887e935fbd5c773a64c4110e5b2bf))
* **settings:** create state model class ([191afe7](https://github.com/exadel-inc/ui-playground/commit/191afe7c06199ecc084eb967db76250c5cac20df))
* **state-model:** add setting/getting attributes from root ([4966f7d](https://github.com/exadel-inc/ui-playground/commit/4966f7d7732c61ccb684853e67461475fb2992e7))
* **uip-bool-setting:** implement uip-setting interface ([118e2e4](https://github.com/exadel-inc/ui-playground/commit/118e2e41576a782807a291f4adc1b2ae86948f7c))
* **uip-editor:** make wrapping on reaching editor's width by default ([95e8647](https://github.com/exadel-inc/ui-playground/commit/95e8647f46255c23da34b571e5ae7fba3d30a388))
* **uip-root:** move StateModel from settings to root ([259ecae](https://github.com/exadel-inc/ui-playground/commit/259ecae5cf29ee7bb3e2c1ae1fecdfe9b5236c77))
* **uip-select-setting:** implement uip-setting interface ([98a311f](https://github.com/exadel-inc/ui-playground/commit/98a311fe2b1508638977885f12960500cb2a8538))
* **uip-setting:** add message to setInconsistency() ([a2be1da](https://github.com/exadel-inc/ui-playground/commit/a2be1da2d23c72a0bba1fb5bd5de0730b7cb9633))
* **uip-setting:** add rendering settings labels ([11a087e](https://github.com/exadel-inc/ui-playground/commit/11a087ed66b91b263645dd3eea4042e934bb2f23))
* **uip-setting:** create array-utils class ([5f66996](https://github.com/exadel-inc/ui-playground/commit/5f669964f7a632283c6d78ab41d2124e63e7e4e6))
* **uip-setting:** create demo settings ([d05ecac](https://github.com/exadel-inc/ui-playground/commit/d05ecac43132d0894ac02c69f7f49daaa1f12bc1))
* **uip-setting:** eslint fix ([d230de1](https://github.com/exadel-inc/ui-playground/commit/d230de13624c70bfed4e00e56d70cf94fa709f97))
* **uip-setting:** implement applyTo/updateFrom ([50badf4](https://github.com/exadel-inc/ui-playground/commit/50badf4ab83ee8be0b4e74d84d0c0a81f96d5c39))
* **uip-setting:** implement new setInconsistency() logic ([1b7a9b7](https://github.com/exadel-inc/ui-playground/commit/1b7a9b71a2f10d9d4873faeaaedcdd5ba9fd1ab8))
* **uip-setting:** implement setInconsistency for select setting ([6f3883c](https://github.com/exadel-inc/ui-playground/commit/6f3883c2c375681a4f7cab31cca8fc37ca52c057))
* **uip-setting:** move $field initiation in a separate method ([85e4498](https://github.com/exadel-inc/ui-playground/commit/85e44987dc7d2b549fa772fd8c84ad380a2b0752))
* **uip-setting:** setting interface ([a9eacf3](https://github.com/exadel-inc/ui-playground/commit/a9eacf39d148e2d5c1fd00d7267990a52a4e4090))
* **uip-setting:** setting interface methods ([e682aab](https://github.com/exadel-inc/ui-playground/commit/e682aab4add1987159c9cdd7a5be267bce2f58dc))
* **uip-settings:** add UIPModel, apply new setting methods to handle changes ([ad46e3b](https://github.com/exadel-inc/ui-playground/commit/ad46e3b6971a40a007c31c20e801af5bccc401fb))
* **uip-settings:** reorganize uip-settings to the new model ([61cd265](https://github.com/exadel-inc/ui-playground/commit/61cd2655249ef50a4f3ae94758f2e2da4a77fa7c))
* ie11 support and autoprefixer config ([4da38bb](https://github.com/exadel-inc/ui-playground/commit/4da38bbef5d8e38044658214a6c75360d3413d01))
* introduce UIPOptions component and html refactoring ([a68a9d0](https://github.com/exadel-inc/ui-playground/commit/a68a9d0d70ffb670c67882f488200c5d996b5c52))
* **uip-text-setting:** implement uip-setting interface ([6852aa6](https://github.com/exadel-inc/ui-playground/commit/6852aa6c1348e1453e295615fa5620008e577af6))
