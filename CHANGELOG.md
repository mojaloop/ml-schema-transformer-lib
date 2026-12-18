# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [2.10.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.10.3...v2.10.4) (2026-12-18)


### Chore

* **deps:** update dependencies and apply security patches ([52a0a43](https://github.com/mojaloop/ml-schema-transformer-lib/commit/52a0a4392da7ff89ad3ab35775e531f24cae4a05))

### [2.10.3](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.10.2...v2.10.3) (2026-12-04)


### Bug Fixes

* **security:** drop the global minimatch override ([0830d2f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/0830d2f26dbe44b5bbcf921ad24796083f66e195))


### Chore

* **deps:** move @types/node to 26.x with the Node 26 runtime ([f4ddb3a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f4ddb3ad08ced3ed009159c1469ce4194e0235ab))
* **deps:** take patch releases and drop overrides matching nothing ([a457e22](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a457e223f260a2ee101c93177305829c6fa5de99))
* update dependencies and apply security patches ([b6da21f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b6da21ff8894f5a23ce02ac678c06d63a5bc3002))
* update dependencies and apply security patches ([e27912d](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e27912d303efed28c08f8f7eddb74da43bdcedcf))

### [2.10.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.10.1...v2.10.2) (2026-10-10)


### Bug Fixes

* bump the stale security overrides instead of allowlisting 23 advisories ([4e83adb](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4e83adbb790bb4ec99927727a3e5d88fdbbd0de2))
* raise the yaml and immutable overrides to satisfy their consumers ([a958786](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a9587862d52fce84f86de4ff8a57cddfb6a648c2))
* scope js-yaml, refresh stale overrides and take 16 dependency updates ([ff299d2](https://github.com/mojaloop/ml-schema-transformer-lib/commit/ff299d2ae7eb57d43690bb92828216b747dd0978))
* **security:** bump argparse 1 -> 2 under js-yaml 3 to remove sprintf-js ([983a3dc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/983a3dcac540ced13e49627e7c0ed838adca5004))
* **test:** make vitest actually load its config and honour the timeout ([277fa67](https://github.com/mojaloop/ml-schema-transformer-lib/commit/277fa67017f2877b5ae373a2a4c1feb06ee121d9))


### Test

* raise the in-file 10 s timeouts that were overriding the 30 s setting ([60c6d96](https://github.com/mojaloop/ml-schema-transformer-lib/commit/60c6d96ee5a120efe3d2d66e26082034882911c8))
* raise the vitest timeout to 30 s ([bfe1024](https://github.com/mojaloop/ml-schema-transformer-lib/commit/bfe1024e06c432c2db2545b8acfec84353f2a662))


### Chore

* update dependencies and apply security patches ([1d912c4](https://github.com/mojaloop/ml-schema-transformer-lib/commit/1d912c4cfbac37ebce319a7c578f1f9d9ad9f9a6))
* update dependencies and apply security patches ([4412c02](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4412c023c1ebfd3a968921430594b676b50371f6))

### [2.10.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.10.0...v2.10.1) (2026-07-09)


### Chore

* bump orb to 2.1.3, node to 24.18.0, update deps and fix vulnerabilities [mojaloop/[#4479](https://github.com/mojaloop/ml-schema-transformer-lib/issues/4479)] ([4f87bd2](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4f87bd2e6a03c2ff6c4cade20fddd4ce1d7d6d4d))

## [2.10.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.9.0...v2.10.0) (2026-06-15)


### Features

* change old replace ([4c930a5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4c930a50867c7a43abf77463eb5feb6bb755927f))
* upgrade dependencies ([00dcf69](https://github.com/mojaloop/ml-schema-transformer-lib/commit/00dcf6918d3cb375ae8ba2001c8c3376f84b661f))
* upgrade dependencies ([78d8a6c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/78d8a6c0391c5edd145ab715bab9dc13bbc3e126))
* upgrade dependencies ([9d7e0b5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/9d7e0b5fd170c96a98dd564f0d6190844b1f9d40))


### Bug Fixes

* **security:** update dependencies and overrides to resolve CI failures ([cec59b7](https://github.com/mojaloop/ml-schema-transformer-lib/commit/cec59b756d8c9e95aa4ab40e7d338f8649e44a3c))


### Chore

* remove Dockerfile from library repo ([#4384](https://github.com/mojaloop/ml-schema-transformer-lib/issues/4384)) ([4ea1d30](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4ea1d306ced10200521aa8cf19a7836bcab5ffc8))

## [2.9.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.8.1...v2.9.0) (2026-02-04)


### Features

* support display name in transform ([#71](https://github.com/mojaloop/ml-schema-transformer-lib/issues/71)) ([c6629da](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c6629da0643b9df08778c94c22c85aee50a6ca4a))

### [2.8.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.8.0...v2.8.1) (2026-02-03)


### Bug Fixes

* ensure names map to undefined when nullish/empty/undefined ([#69](https://github.com/mojaloop/ml-schema-transformer-lib/issues/69)) ([667408c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/667408c113f6cd80949174966b761efa7848220e))

## [2.8.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.13...v2.8.0) (2026-01-28)


### Features

* map complex name to iso20022 Pty.Nm ([#68](https://github.com/mojaloop/ml-schema-transformer-lib/issues/68)) ([920ad66](https://github.com/mojaloop/ml-schema-transformer-lib/commit/920ad660df38745f6c587c2aba74ee732a6b7f9b))

### [2.7.13](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.12...v2.7.13) (2026-01-07)


### Bug Fixes

* change rpt orgnid ([f237b1b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f237b1b910fe8c4a0b3cb8ca25ebd3f73720a127))

### [2.7.12](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.11...v2.7.12) (2026-01-06)


### Bug Fixes

* subid mapping ([001ab07](https://github.com/mojaloop/ml-schema-transformer-lib/commit/001ab07cafcc72fd0cd7db6720ffe08015ecca8f))

### [2.7.11](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.10...v2.7.11) (2026-01-04)


### Bug Fixes

* handle subtype mapping ([#63](https://github.com/mojaloop/ml-schema-transformer-lib/issues/63)) ([3c644aa](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3c644aad88838e46d65fa70ed2bd423c720e71fc))

### [2.7.10](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.9...v2.7.10) (2025-12-22)


### Chore

* fix vuls ([73a514c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/73a514c232be227ec800f5a393d8323f1b4c4fdb))
* fix vuls ([9307f96](https://github.com/mojaloop/ml-schema-transformer-lib/commit/9307f9689d2351ad05b957b2891e5cf350baba55))
* update dependencies and apply security patches ([d45d1e0](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d45d1e07093f3be78d7e569e062e0c5f32203e99))

### [2.7.9](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.8...v2.7.9) (2025-10-16)


### Chore

* bump deps ([#57](https://github.com/mojaloop/ml-schema-transformer-lib/issues/57)) ([c147aa4](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c147aa4a928f62e21a0faf4100704e8e5e4d91b2))

### [2.7.8](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.7...v2.7.8) (2025-09-15)


### Chore

* updated deps ([973ed2f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/973ed2fd6e4ffbbec7702f74e7d4ff2c0373532d))

### [2.7.7](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.6...v2.7.7) (2025-07-23)


### Chore

* fix vuls and update deps ([a227f2b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a227f2b5f3a7d04c1ad2d5b2531d452477fa2be8))

### [2.7.6](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.5...v2.7.6) (2025-07-23)


### Chore

* fix vul and update deps ([b8faabf](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b8faabf3adf4d1722c18a6761788d245d9936d71))

### [2.7.5](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.4...v2.7.5) (2025-07-21)


### Chore

* update CS-Shared lib ([4b65313](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4b653130691a7fe65275a26b314b9e0f28eca69c))

### [2.7.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.2...v2.7.4) (2025-07-21)


### Chore

* bump version to 2.7.3 ([0e3875e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/0e3875e412daaced7bbb5927cc8a291a3845e675))
* fix vul ([1402867](https://github.com/mojaloop/ml-schema-transformer-lib/commit/1402867431a0f7499a728f9eeab4473433615cb2))
* update deps ([9daa83e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/9daa83e4ab2e4636d5b480ceb5825ae7887f0668))
* update deps ([acb8598](https://github.com/mojaloop/ml-schema-transformer-lib/commit/acb85984cb46636e0b2030dad49dc20d607b3cea))

### [2.7.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.0...v2.7.1) (2025-04-01)


### Bug Fixes

* add missing dependencies ([7f16fed](https://github.com/mojaloop/ml-schema-transformer-lib/commit/7f16fedb9560f4daeaf2b090f966d3064e734bcd))

## [2.7.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.7.0-snapshot.5...v2.7.0) (2025-03-27)


### Features

* **csi-1248:** add api validation ([bb36a42](https://github.com/mojaloop/ml-schema-transformer-lib/commit/bb36a4210545be0732b37c57452afba020479642))


### Chore

* pr reviews changes ([28f804d](https://github.com/mojaloop/ml-schema-transformer-lib/commit/28f804d753b082225d94d8b7efd4786c55017e55))
* pr reviews changes ([32bf35a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/32bf35a10fa3284b8fcde210b2c65ca20b81da2a))

## [2.6.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.8...v2.6.0) (2025-03-24)


### Features

* add build phase script to package.json ([a19faf7](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a19faf7634d33b2f1eba40827f32b52bc1edd5d0))


### Bug Fixes

* downgrade typedoc to version 0.27.9 and update related dependencies ([4257e38](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4257e38a3df2942e7807b3094f9b71eebebb6d23))
* quote put test ([967e4a3](https://github.com/mojaloop/ml-schema-transformer-lib/commit/967e4a3f632b5376ffb00d1d8130eaceb440fd95))
* update package dependencies to latest versions ([f71d8e1](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f71d8e1d570cd7339d965d52aeb94484023e5e04))
* update package dependencies to latest versions ([298621e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/298621e9357e3431045ee13a2a99f2326ef503d2))


### Chore

* deps ([aeccf1e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/aeccf1e0e40198ca34e2de2ec3d4b02175361435))
* deps ([3da0eef](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3da0eefb501a9997ada6fbe80380730d4d5667a9))
* monorepo ([b2b6e55](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b2b6e55f0318e3e71cb89eb5ff6ef7e4be76fb87))

### [2.5.8](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.7...v2.5.8) (2025-03-12)


### Bug Fixes

* update logger ([fd0e7e9](https://github.com/mojaloop/ml-schema-transformer-lib/commit/fd0e7e984c2919e817e6859e4cc9f26644bd4b09))

### [2.5.7](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.6...v2.5.7) (2025-03-12)


### Chore

* dependencies ([5a9233e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/5a9233ef0dea411fd34735ae08d05d226c503c1c))

### [2.5.6](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.5...v2.5.6) (2025-03-03)


### Bug Fixes

* mapping ([743b98b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/743b98b5399470dc118f2b8b0ddcfca37b0d92eb))
* unit tests ([390d003](https://github.com/mojaloop/ml-schema-transformer-lib/commit/390d00307c8b725f12a0204cf2e9dad3dfabfaae))

### [2.5.5](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.4...v2.5.5) (2025-03-03)


### Bug Fixes

* determiningTransferId ([ae5b6f1](https://github.com/mojaloop/ml-schema-transformer-lib/commit/ae5b6f19000c4e273fb4ec0f8881002f65c9a83e))
* tests ([0383135](https://github.com/mojaloop/ml-schema-transformer-lib/commit/03831358b4cbc4394a1281ee9ecc8df194d4509f))


### Chore

* added code owner ([4d75f07](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4d75f07de9f8264fa7e3afad2c040ef9ce57e81d))
* deps ([8296954](https://github.com/mojaloop/ml-schema-transformer-lib/commit/82969546432172c14b10fd4f5504514675fa45b7))

### [2.5.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.3...v2.5.4) (2025-02-21)


### Chore

* maintenance updates ([3a94ba5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3a94ba53e1aaba281f984eb2d2e39f631edf4247))

### [2.5.3](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.2...v2.5.3) (2025-02-20)


### Chore

* chore: maintenance updates ([a556e28](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a556e2865f3a6da7b4648dab3dfd147d77db606f))

### [2.5.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.1...v2.5.2) (2025-01-28)


### Chore

* maintenance updates ([16c2106](https://github.com/mojaloop/ml-schema-transformer-lib/commit/16c210607ddb44a2f13d37e0ea3e82ca908c54e1))

### [2.5.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.5.0...v2.5.1) (2024-12-20)


### Bug Fixes

* **csi-1056:** handle reverse case for extensionlist custom location ([43f36f1](https://github.com/mojaloop/ml-schema-transformer-lib/commit/43f36f17a93bdf72689e3dd7986b5e1d56bfd09a))
* handle custom extensionlist property for reverse case ([93d679b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/93d679ba61a2ca260803e93f292049feec586323))


### Test

* update tests ([b7ac042](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b7ac042f61c873efac0bce37718562981d505de1))


### Chore

* update deps ([e27c08c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e27c08c8e4b41dcb8a46200836726a06f95687c5))


### Documentation

* minor ([13c7c27](https://github.com/mojaloop/ml-schema-transformer-lib/commit/13c7c274347942528d16cd9bf88df9bca8de2a5f))
* update readme ([e2bb3a7](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e2bb3a7f9ec3d8eb55b3a6e0f6cfa852958b0fd2))
* update readme ([0049ea4](https://github.com/mojaloop/ml-schema-transformer-lib/commit/0049ea42ad9286fa648929884f8508659acd8f6d))

## [2.5.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.4.2...v2.5.0) (2024-12-20)


### Features

* **csi-1056:** custom extensionList location ([6730457](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6730457af9fd222d289ee6eef71784e77b6fdf1c))
* support errrInformation transform ([ea26226](https://github.com/mojaloop/ml-schema-transformer-lib/commit/ea262268f72ef87602f3a33e9106e9f5ef52f178))


### Test

* add more tests ([5bcf977](https://github.com/mojaloop/ml-schema-transformer-lib/commit/5bcf9777781d96db33835df45cbaf1c749804b81))
* update test ([c576773](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c5767737cbbb7fa05931348af1dde959bbedcae6))


### Documentation

* typo ([74eb0e2](https://github.com/mojaloop/ml-schema-transformer-lib/commit/74eb0e255a257bc5566acd81f46061b316e60c85))


### Refactor

* minor ([1a6333a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/1a6333ab2b3ad9c2f83cdea83a1ec8f08d168161))
* minor ([02ef88f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/02ef88f7cc93926c10f4eac794b11d24faa2e029))

### [2.4.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.4.1...v2.4.2) (2024-12-19)


### Bug Fixes

* rollup typo fix ([788d94d](https://github.com/mojaloop/ml-schema-transformer-lib/commit/788d94dfeee4d47233da9b2c12e48e9c245abbb7))


### Test

* update unit tests ([69603a4](https://github.com/mojaloop/ml-schema-transformer-lib/commit/69603a443a11c9ab38456b8ad62cd33e4ab7197c))


### Chore

* fix audit ([708d11e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/708d11e09f27a27d9b3b37fd2d617c7546e87b3b))
* fix peer dependencies conflict, audit ([c051596](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c051596f14f8650bfb19bc7b7ccc1bdfe7abeea7))
* linting ([eee22ee](https://github.com/mojaloop/ml-schema-transformer-lib/commit/eee22ee7b1b5932273e5491ac0822c79bd209271))
* linting ([061d33c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/061d33c4aa9251c9c071470c767633d728f95e1c))
* update deps ([6a64cf9](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6a64cf91b396063e7d334bf51a3862b47a6415ee))

### [2.4.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.4.0-snapshot.1...v2.4.1) (2024-11-18)


### Bug Fixes

* ilpPacket import ([6d95afc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6d95afca94a6d668d9e4bcd5e36273e360d6e251))


### Chore

* version fix ([5567417](https://github.com/mojaloop/ml-schema-transformer-lib/commit/5567417376da0b9c053c02d4f388462b7f5d1518))

## [2.4.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.4...v2.4.0) (2024-11-15)

### [2.3.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.3...v2.3.4) (2024-10-31)


### Documentation

* fix markdown format ([06cb2cc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/06cb2cc1fa0e0a7e07aa4c53a7b3d33259abfc97))

## [2.4.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.4...v2.4.0) (2024-11-15)


### Features

* handle complex mapping in rollup ([81804fc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/81804fc3e442ced01da88831a3fd351807f6821b))
* roll and unroll extensions ([e18472b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e18472bb79fae7c40169d0ab2196f2fb017a16bf))


### Bug Fixes

* rollup bu fix ([ae0a3ff](https://github.com/mojaloop/ml-schema-transformer-lib/commit/ae0a3ffc712103d37b88f54def44cc946996f429))


### Refactor

* config ([626a173](https://github.com/mojaloop/ml-schema-transformer-lib/commit/626a173514a40fc441ebe387ebdaac44a9c72a08))
* minor ([a0bba26](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a0bba263b9191c52cf724f55e37614acea3787fd))
* paths ([5f4ced6](https://github.com/mojaloop/ml-schema-transformer-lib/commit/5f4ced6d67cf26cf5feb5bacf46104f0ac532d55))
* pipeline ([6076a3a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6076a3abf6080201b3edc2ef782992e83bf6516c))
* pipeline ([70d1dfa](https://github.com/mojaloop/ml-schema-transformer-lib/commit/70d1dfa48fadd446625d3f98ff8972cbcd86f327))
* pipeline ([82032ff](https://github.com/mojaloop/ml-schema-transformer-lib/commit/82032ffaa5528c869929b82706c7114e03bbfa39))


### Test

* coverage ([457ae4a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/457ae4aaccec0966fd30686088690bd8568da693))
* extensions ([9992446](https://github.com/mojaloop/ml-schema-transformer-lib/commit/999244649601053ac7a1262fdc103c12ffdbba78))
* extensions ([03dd4ad](https://github.com/mojaloop/ml-schema-transformer-lib/commit/03dd4ade086914dceb8ae2395f9ab0f65e57f481))
* extensions ([f0615aa](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f0615aad4517a80c620f5250291dec6eac0cc9c9))
* fix outstanding test coverage issues ([773a148](https://github.com/mojaloop/ml-schema-transformer-lib/commit/773a148267cbbd4adfd1f8cd3c26b92914b5f6d5))
* fix outstanding test coverage issues ([357c4bf](https://github.com/mojaloop/ml-schema-transformer-lib/commit/357c4bf583b4d68e8b9dff8a4c861569a9fee804))


### Documentation

* comment ([b216e0a](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b216e0a9589dffc92eb6f1b1578116975fb9fd45))
* examples in comments ([a117c09](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a117c09d26166dbf0dfbadfa6814b76b6e3a4e5e))
* examples in comments ([ec21047](https://github.com/mojaloop/ml-schema-transformer-lib/commit/ec21047d89f6de49fcefef4e53e3d56021ed02c8))
* readme ([3b2b714](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3b2b714f75b5212db28554d37a55e4553e3942d7))
* update copyright ([46c55d5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/46c55d579988a30213a4faaf876857049be1f019))
* update readme ([43de0f2](https://github.com/mojaloop/ml-schema-transformer-lib/commit/43de0f22c9e51eef37d4626e1f62ad47c1ff6937))
* update README ([f10e69c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f10e69cc369af169ce35d20ea6b8e3679b411635))


### Chore

* lint ([30c4457](https://github.com/mojaloop/ml-schema-transformer-lib/commit/30c44572ce53073f751db3fd78a4f5adaca39d5e))
* linting ([78530d5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/78530d59662717cc39d66955b04697134dd6727f))
* linting ([3997e44](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3997e4418194f128078cf3bcfbca98fa16d33195))
* linting ([b575e2f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b575e2fd94c2f4b342547b9744b3edf4928c75f6))
* typos ([e4d6d17](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e4d6d17e917d5b7c485e439e39b341cd2e1c41e8))
* update deps ([31e9465](https://github.com/mojaloop/ml-schema-transformer-lib/commit/31e9465e064552d07891bfdf1dbbbf9ea18f38ab))
* update deps ([4ba2bf1](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4ba2bf1889075917c2c0262b9a42af2cb2121718))
* update deps ([d6a000b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d6a000b802c4c51b2ca7a9f8b36499b5bc9cad4a))

### [2.3.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.3...v2.3.4) (2024-10-31)


### Documentation

* fix markdown format ([06cb2cc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/06cb2cc1fa0e0a7e07aa4c53a7b3d33259abfc97))

### [2.3.3](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.2...v2.3.3) (2024-10-30)


### Bug Fixes

* postQuotes - remove CdtTrfTxInf.ChrgsInf.Agt.FinInstnId.Othr.Id if payeeFspFee is not set ([d1c2396](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d1c239690faeb574cda8ad2b06a4669ecdd4d373))


### Chore

* whitespace ([65da5bc](https://github.com/mojaloop/ml-schema-transformer-lib/commit/65da5bc57c3f1a76799b97d503952a27a163b22d))


### Documentation

* add markdowns for mappings ([0d228ab](https://github.com/mojaloop/ml-schema-transformer-lib/commit/0d228ab6bfbb63e727e2eef702ba6ed746ad19a1))

### [2.3.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.1...v2.3.2) (2024-10-30)


### Chore

* fix post transfer context variable and mappings ([#25](https://github.com/mojaloop/ml-schema-transformer-lib/issues/25)) ([babfeb5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/babfeb5a835d68d247149ddadb7c26ac2b2e71c5))

### [2.3.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.3.0...v2.3.1) (2024-10-30)


### Bug Fixes

* do not transform empty supportedCurrencies ([f635417](https://github.com/mojaloop/ml-schema-transformer-lib/commit/f6354177bdf1e9bd5872a64e8d19488eab031417))

## [2.3.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.2.2...v2.3.0) (2024-10-30)


### Features

* transform supported currencies ([4c46f87](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4c46f8719d1d7a1ff0f5df00f7f125b147f39ee1))
* trasform supportedCurrencies for quotes ([e41568b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e41568becb1f563604a829ba80f7a37e36df58ec))

### [2.2.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.2.1...v2.2.2) (2024-10-30)


### Chore

* update charge agt field ([#22](https://github.com/mojaloop/ml-schema-transformer-lib/issues/22)) ([c13d017](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c13d017805aaae20f95438c5cf35db537328db3d))

### [2.2.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.2.0...v2.2.1) (2024-10-30)

## [2.2.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.1.1...v2.2.0) (2024-10-30)


### Features

* add alt ([1e7b33b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/1e7b33bfe8896602796b8b101b549ce522a4487b))


### Bug Fixes

* add required Agt fro put quotes ([2fea4b9](https://github.com/mojaloop/ml-schema-transformer-lib/commit/2fea4b99ae11128d2953ae08a660652bd813bee6))


### Chore

* remove import ([6193f22](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6193f227dbc23d29aaba5cf8bf3ca1636a56210c))
* update deps ([0834a0f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/0834a0f8c36da84afd55d5f6334767cc0c08972d))
* ypdate code owners ([6d75ca2](https://github.com/mojaloop/ml-schema-transformer-lib/commit/6d75ca244f969f9297f72924c132a32bc117769f))

### [2.1.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.1.0...v2.1.1) (2024-10-30)


### Chore

* add default to charges agt field ([4ec76df](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4ec76df464b16dabc76555d8adb824d4da0fd3be))
* dep update ([c4fe036](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c4fe036d62c85560bf2320edef05564fd2812add))
* dep update ([110c1cb](https://github.com/mojaloop/ml-schema-transformer-lib/commit/110c1cb85ffb94dd3c23eec3bcade9e3a34e327a))
* dep update ([dd830e4](https://github.com/mojaloop/ml-schema-transformer-lib/commit/dd830e472dfb44c24aaf8ba1ada349bc9367c3f9))
* lock ([4b9ce31](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4b9ce3146aba8792a135d66cd9cf9373fe255908))

## [2.1.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.0.1...v2.1.0) (2024-10-28)


### Features

* update fxQuotes amountType mapping ([9df691b](https://github.com/mojaloop/ml-schema-transformer-lib/commit/9df691b08317cb73b159877c5c5dc4c50dfbf298))
* update mapping for fxQuotes amountType ([d43d29f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d43d29f76a778af20dfb02c2dd9be17dba05a770))


### Chore

* update dependencies ([157d0ba](https://github.com/mojaloop/ml-schema-transformer-lib/commit/157d0ba7d749f6c2f728698f34b4e3b0af4ac7b2))


### Test

* update test ([969dea5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/969dea5e30236871c2ec0d94f21eae1e304beb4f))
* update tests ([a1e5f22](https://github.com/mojaloop/ml-schema-transformer-lib/commit/a1e5f22bd8cbb06c06b26ec4bc100d02e95a9498))
* update tests ([c33bc4d](https://github.com/mojaloop/ml-schema-transformer-lib/commit/c33bc4d69e60f516b54898054641228d12955b49))

### [2.0.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v2.0.0...v2.0.1) (2024-10-25)


### Chore

* fix scenario mapping ([#17](https://github.com/mojaloop/ml-schema-transformer-lib/issues/17)) ([45d221e](https://github.com/mojaloop/ml-schema-transformer-lib/commit/45d221ebce0eaf10816a74c77d734e07d9d5b960))

## [2.0.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.6...v2.0.0) (2024-10-24)


### ⚠ BREAKING CHANGES

* fix some mappings and add testing mode (#15)

### Chore

* fix some mappings and add testing mode ([#15](https://github.com/mojaloop/ml-schema-transformer-lib/issues/15)) ([754a876](https://github.com/mojaloop/ml-schema-transformer-lib/commit/754a876d9e2d30f7ef07b60528deb78002a2f8b4))

### [1.1.6](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.5...v1.1.6) (2024-10-24)


### Chore

* bump central-services-error-handling to eliminate circular dep with sdk-standard-components ([e1af864](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e1af864ec5f346e942d399b7bb2e81a23cc6a727))
* bump central-services-error-handling to eliminate circular dep with sdk-standard-components ([d65c276](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d65c2765ca906bc9268c5e1c65f7202f646773c9))

### [1.1.5](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.4...v1.1.5) (2024-10-22)


### Chore

* update license file ([7e0815f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/7e0815ff900e14da426441d7b71bc12afa6e2973))

### [1.1.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.3...v1.1.4) (2024-10-22)


### Bug Fixes

* remove dependence on sdk-standard-components to avoid circular dependency ([#13](https://github.com/mojaloop/ml-schema-transformer-lib/issues/13)) ([751d4b8](https://github.com/mojaloop/ml-schema-transformer-lib/commit/751d4b8eadd4affba5039302c8132e55fcb29667))

### [1.1.3](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.2...v1.1.3) (2024-10-21)


### Chore

* merge with upstream ([8bb8ade](https://github.com/mojaloop/ml-schema-transformer-lib/commit/8bb8ade51ef5831aa7147b1e86d582f1f9724cd5))
* merge with upstream ([7d9eeed](https://github.com/mojaloop/ml-schema-transformer-lib/commit/7d9eeed42d046904d06cea66147730773eb747d1))

## [1.2.0-snapshot.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.1...v1.2.0-snapshot.0) (2024-10-18)


### Bug Fixes

* types ([adeb04d](https://github.com/mojaloop/ml-schema-transformer-lib/commit/adeb04d8a7e8a5cda4c8535cc2c513b9b3632a90))
* types ([b10504c](https://github.com/mojaloop/ml-schema-transformer-lib/commit/b10504ccf38b6f83674c36fe8b929d246b647f3e))


### Chore

* update dependencies ([3fa2579](https://github.com/mojaloop/ml-schema-transformer-lib/commit/3fa2579bae79507dc0ee72741b9257cbd93b2ad4))

### [1.1.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.1...v1.1.2) (2024-10-21)


### Bug Fixes

* transferamount ([437b00f](https://github.com/mojaloop/ml-schema-transformer-lib/commit/437b00f54f70c92f2df22f3567a9707bfb6ec94d))

### [1.1.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v1.1.0...v1.1.1) (2024-10-17)


### Bug Fixes

* update mappings for parties id path ([99cfcd9](https://github.com/mojaloop/ml-schema-transformer-lib/commit/99cfcd9697127e161f1b641af26cb6a834aa3911))
* update transform ([bde1fa8](https://github.com/mojaloop/ml-schema-transformer-lib/commit/bde1fa893a4cb6e94570d672e0ced9ba6ac3a4f1))


### Chore

* update deps ([df36eeb](https://github.com/mojaloop/ml-schema-transformer-lib/commit/df36eeb0198baef39d802c5cc577db18595947e9))

## [1.1.0](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v0.1.4...v1.1.0) (2024-10-16)


### Features

* update mappings for fxQuotes and fxTransfers ([5ee3a56](https://github.com/mojaloop/ml-schema-transformer-lib/commit/5ee3a5619c95057572ad90c284f57696ac9d0438))


### Bug Fixes

* fix condition mapping for fxquotes and fxtransfers ([4f62ed6](https://github.com/mojaloop/ml-schema-transformer-lib/commit/4f62ed6e6fcfdc2eb2bc67d60bf5835c9b26d410))

### [0.1.4](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v0.1.4-snapshot.10...v0.1.4) (2024-10-16)


### Features

* add more specific types for targets ([2306490](https://github.com/mojaloop/ml-schema-transformer-lib/commit/230649075009f930b9cfaa595583dafc9ab23bf1))
* update types ([bc840d5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/bc840d57a9970ed5eb7cb6804cb73ab8dc4609d6))
* update types and gurads ([0868355](https://github.com/mojaloop/ml-schema-transformer-lib/commit/08683552b8f2253f804ac13a9b01703b8a41d089))


### Refactor

* rename getDescrFromErrCode ([914e251](https://github.com/mojaloop/ml-schema-transformer-lib/commit/914e2519a74bf5bdbdbd6116e0dbe4701a4e9210))


### Chore

* linting ([336d720](https://github.com/mojaloop/ml-schema-transformer-lib/commit/336d720f9c2ae1bdfbaead997a5d59a891db1de7))
* minor update ([e6848d3](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e6848d351e85a158707726c6dd2e43143ab9873c))


### Documentation

* update readme ([952d869](https://github.com/mojaloop/ml-schema-transformer-lib/commit/952d8692deb4ab6d0b54f567238d85c3ff566cda))
* update readme ([e16f1d5](https://github.com/mojaloop/ml-schema-transformer-lib/commit/e16f1d5e3d2a94dcecba8dfefafb183cf3121056))
* update readme ([d0fe774](https://github.com/mojaloop/ml-schema-transformer-lib/commit/d0fe7743263eff5202a59d50682f65e86f54915a))
* update readme ([84096f9](https://github.com/mojaloop/ml-schema-transformer-lib/commit/84096f93a1ad82a7ddb994a2b3ea612f83c8fc85))

### [0.1.3](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v0.1.2...v0.1.3) (2024-10-15)


### Bug Fixes

* add cs-logger dep ([dd32245](https://github.com/mojaloop/ml-schema-transformer-lib/commit/dd32245d55bbb0d277089b63ed58dec18957adb3))

### [0.1.2](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v0.1.1...v0.1.2) (2024-10-15)


### Chore

* update deps ([90c0b10](https://github.com/mojaloop/ml-schema-transformer-lib/commit/90c0b10d83016e32c289c4583e2833c3c844a80f))

### [0.1.1](https://github.com/mojaloop/ml-schema-transformer-lib/compare/v0.1.1-snapshot.56...v0.1.1) (2024-10-14)
