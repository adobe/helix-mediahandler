# [5.0.0](https://github.com/adobe/helix-mediahandler/compare/v4.1.7...v5.0.0) (2026-12-11)


* feat!: block fetches to internal hosts (SSRF protection) ([#474](https://github.com/adobe/helix-mediahandler/issues/474)) ([77241f4](https://github.com/adobe/helix-mediahandler/commit/77241f4db345b83d8b3fb94ef49aecac4bd2c821))


### BREAKING CHANGES

* requests to private, loopback, link-local, unique-local
or unresolvable hosts are now rejected by default. Use
`allowInternalHosts: true` to restore the previous behaviour.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## [4.1.7](https://github.com/adobe/helix-mediahandler/compare/v4.1.6...v4.1.7) (2026-11-24)


### Bug Fixes

* **deps:** update dependency image-size to v2.1.0 ([#469](https://github.com/adobe/helix-mediahandler/issues/469)) ([9dd5bda](https://github.com/adobe/helix-mediahandler/commit/9dd5bda98bc2cfe2ec560f0ddc6c483211e27eff))

## [4.1.6](https://github.com/adobe/helix-mediahandler/compare/v4.1.5...v4.1.6) (2026-11-17)


### Bug Fixes

* **deps:** update dependency mime to v4.1.2 ([#465](https://github.com/adobe/helix-mediahandler/issues/465)) ([074eb32](https://github.com/adobe/helix-mediahandler/commit/074eb32510c247ada6a05bb6dacc37666decbfdf))

## [4.1.5](https://github.com/adobe/helix-mediahandler/compare/v4.1.4...v4.1.5) (2026-10-27)


### Bug Fixes

* **deps:** update dependency mime to v4.1.1 ([#461](https://github.com/adobe/helix-mediahandler/issues/461)) ([71505bc](https://github.com/adobe/helix-mediahandler/commit/71505bce934270f27329f5b5b247ab3fda0ea575))

## [4.1.4](https://github.com/adobe/helix-mediahandler/compare/v4.1.3...v4.1.4) (2026-10-20)


### Bug Fixes

* keep detected content type for avif/webp instead of application/octet-stream ([#459](https://github.com/adobe/helix-mediahandler/issues/459)) ([4b0a4a6](https://github.com/adobe/helix-mediahandler/commit/4b0a4a693f1fee9b6dd32cf5cd2fa159023457d5))

## [4.1.3](https://github.com/adobe/helix-mediahandler/compare/v4.1.2...v4.1.3) (2026-10-05)


### Bug Fixes

* **deps:** update dependency image-size to v2.0.4 ([#455](https://github.com/adobe/helix-mediahandler/issues/455)) ([0c1ffdf](https://github.com/adobe/helix-mediahandler/commit/0c1ffdf2651f9abe9644003c6a4a1c8ceff29248))

## [4.1.2](https://github.com/adobe/helix-mediahandler/compare/v4.1.1...v4.1.2) (2026-09-17)


### Bug Fixes

* upgrade storage ([#451](https://github.com/adobe/helix-mediahandler/issues/451)) ([a3d36e7](https://github.com/adobe/helix-mediahandler/commit/a3d36e78badaadf9f60d0bb8efc85573bf714b20))

## [4.1.1](https://github.com/adobe/helix-mediahandler/compare/v4.1.0...v4.1.1) (2026-09-15)


### Bug Fixes

* **deps:** update dependency image-size to v2.0.3 [security] ([#449](https://github.com/adobe/helix-mediahandler/issues/449)) ([51edf74](https://github.com/adobe/helix-mediahandler/commit/51edf743034da1fde018b63bb4ecfce885beea2d))

# [4.1.0](https://github.com/adobe/helix-mediahandler/compare/v4.0.0...v4.1.0) (2026-09-08)


### Features

* support relative blob.uri via relativeMediaUri option ([#447](https://github.com/adobe/helix-mediahandler/issues/447)) ([7d0ea14](https://github.com/adobe/helix-mediahandler/commit/7d0ea1401fb6db00f9125393853f8b4b56eb19af))

# [4.0.0](https://github.com/adobe/helix-mediahandler/compare/v3.1.3...v4.0.0) (2026-09-07)


* feat!: use pluggable storage abstraction instead of talking to S3/R2 directly ([#445](https://github.com/adobe/helix-mediahandler/issues/445)) ([6d61b94](https://github.com/adobe/helix-mediahandler/commit/6d61b94cbc48031a93a8d26dda80941507c6d635))


### BREAKING CHANGES

* `MediaHandlerOptions` no longer accepts `awsRegion`,
`awsAccessKeyId`, `awsSecretAccessKey`, `r2AccountId`, `r2AccessKeyId`,
`r2SecretAccessKey`, `bucketId`, `disableR2`, or `disableExpectContinueHeader`.
Callers must pass a `storageBucket` instead, constructed via
`@adobe/helix-shared-storage` (e.g. `@adobe/helix-shared-storage-s3`'s
`StorageS3`). The `HELIX_MEDIA_HANDLER_DISABLE_R2`/`HELIX_STORAGE_DISABLE_R2`
env vars are no longer read by MediaHandler; R2 mirroring is now configured
when the caller builds the storage bucket.

Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>

## [3.1.3](https://github.com/adobe/helix-mediahandler/compare/v3.1.2...v3.1.3) (2026-06-26)


### Bug Fixes

* recalculate content type in fetchHeader when server returns application/octet-stream ([#430](https://github.com/adobe/helix-mediahandler/issues/430)) ([83e10cf](https://github.com/adobe/helix-mediahandler/commit/83e10cf341927b6b063ae8bb852d61b92cbe4058))

## [3.1.2](https://github.com/adobe/helix-mediahandler/compare/v3.1.1...v3.1.2) (2026-04-29)


### Bug Fixes

* trigger release ([f734f7f](https://github.com/adobe/helix-mediahandler/commit/f734f7f9c68efba8b3747f4ed970b8f61fb43737))

## [3.1.1](https://github.com/adobe/helix-mediahandler/compare/v3.1.0...v3.1.1) (2026-04-29)


### Bug Fixes

* silence S3/R2 client creation ([#419](https://github.com/adobe/helix-mediahandler/issues/419)) ([84385f4](https://github.com/adobe/helix-mediahandler/commit/84385f48c1b5d63ae297ac54b85b5784087f432a))

# [3.1.0](https://github.com/adobe/helix-mediahandler/compare/v3.0.1...v3.1.0) (2026-03-14)


### Features

* support disabling `expectContinueHeader` in S3 Client ([#404](https://github.com/adobe/helix-mediahandler/issues/404)) ([dae1ca4](https://github.com/adobe/helix-mediahandler/commit/dae1ca48326816b8ad12189c69faa4b094020af7))

## [3.0.1](https://github.com/adobe/helix-mediahandler/compare/v3.0.0...v3.0.1) (2026-02-19)


### Bug Fixes

* include originalUri in the response to use in media log ([197d172](https://github.com/adobe/helix-mediahandler/commit/197d172e1baed772788d1e178e697d0aa3eaf4bf))

# [3.0.0](https://github.com/adobe/helix-mediahandler/compare/v2.11.0...v3.0.0) (2026-02-19)


### Features

* replace maxSize check with filter ([1770e7b](https://github.com/adobe/helix-mediahandler/commit/1770e7bb4b7b0a8a7759f5f3b3d47b82803701f1))


### BREAKING CHANGES

* options.maxSize no longer suppoted

- the options.maxSize is no longer supported. use the maxSizeMediaFilter instead.
- methods that are internal are now private.
- the filters are checked before upload. i.e. the maxSize check is no longer done when creating the media resource

# [2.11.0](https://github.com/adobe/helix-mediahandler/compare/v2.10.1...v2.11.0) (2026-02-16)


### Features

* add content filter ([#393](https://github.com/adobe/helix-mediahandler/issues/393)) ([bacd538](https://github.com/adobe/helix-mediahandler/commit/bacd5382bede3811d0f6f57bb3b2723549d32bb9))

## [2.10.1](https://github.com/adobe/helix-mediahandler/compare/v2.10.0...v2.10.1) (2026-02-05)


### Bug Fixes

* create function to track embedded binaries in *2md services ([37e5886](https://github.com/adobe/helix-mediahandler/commit/37e5886f7c5a43d10023ca652c939e5717b30d61))
* handle all tracking in mediahandler itself ([2e4ba73](https://github.com/adobe/helix-mediahandler/commit/2e4ba734ac537bfefd8876d42d734ec461bf55bd))

# [2.10.0](https://github.com/adobe/helix-mediahandler/compare/v2.9.5...v2.10.0) (2026-02-04)


### Bug Fixes

* lint error ([d8ab170](https://github.com/adobe/helix-mediahandler/commit/d8ab1701ccc6109563d9b0a672736cbe60083de4))
* reduce complexity ([78652fd](https://github.com/adobe/helix-mediahandler/commit/78652fd6d118938c4c5985ee244efcef7df3f519))
* switch to Map for dedupe and also capture cached images to get the full picture ([e80b6f9](https://github.com/adobe/helix-mediahandler/commit/e80b6f9851664233d186c37ba434b1d2b85d14da))


### Features

* return if blob was uploaded or not and common function to use in *2md services ([71ce766](https://github.com/adobe/helix-mediahandler/commit/71ce76639b5f50a887865795926976ce4de43d6e))

## [2.9.5](https://github.com/adobe/helix-mediahandler/compare/v2.9.4...v2.9.5) (2025-10-20)


### Bug Fixes

* update semantic-release to v25 and node to 24.x for OIDC ([feb05b2](https://github.com/adobe/helix-mediahandler/commit/feb05b2560ac511e78a0e6e1948194051ce56635))

## [2.9.4](https://github.com/adobe/helix-mediahandler/compare/v2.9.3...v2.9.4) (2025-10-20)


### Bug Fixes

* trigger release ([5177aa2](https://github.com/adobe/helix-mediahandler/commit/5177aa252910be90969e17828cff3f8a1ec76c78))

## [2.9.3](https://github.com/adobe/helix-mediahandler/compare/v2.9.2...v2.9.3) (2025-10-20)


### Bug Fixes

* use default region ([#361](https://github.com/adobe/helix-mediahandler/issues/361)) ([dc063d5](https://github.com/adobe/helix-mediahandler/commit/dc063d52e0db09a4a0cf461b8a952b1172089337))

## [2.9.2](https://github.com/adobe/helix-mediahandler/compare/v2.9.1...v2.9.2) (2025-09-15)


### Bug Fixes

* **deps:** update external fixes ([#353](https://github.com/adobe/helix-mediahandler/issues/353)) ([ba827a5](https://github.com/adobe/helix-mediahandler/commit/ba827a5a5383289838867ba408376abb2bd70c1f))

## [2.9.1](https://github.com/adobe/helix-mediahandler/compare/v2.9.0...v2.9.1) (2025-09-08)


### Bug Fixes

* **deps:** update external fixes ([#351](https://github.com/adobe/helix-mediahandler/issues/351)) ([6108a45](https://github.com/adobe/helix-mediahandler/commit/6108a4571b3ea40a6da5367013cf8d133e3176dc))

# [2.9.0](https://github.com/adobe/helix-mediahandler/compare/v2.8.2...v2.9.0) (2025-09-04)


### Features

* measure upload time (similar to helix-shared-storage) ([#350](https://github.com/adobe/helix-mediahandler/issues/350)) ([391f001](https://github.com/adobe/helix-mediahandler/commit/391f0017b722923dec025948b7c91f06abe68a0c))

## [2.8.2](https://github.com/adobe/helix-mediahandler/compare/v2.8.1...v2.8.2) (2025-09-01)


### Bug Fixes

* **deps:** update external fixes ([#349](https://github.com/adobe/helix-mediahandler/issues/349)) ([cb51169](https://github.com/adobe/helix-mediahandler/commit/cb511695cbddc932c5d95d2f8001047091d5626e))

## [2.8.1](https://github.com/adobe/helix-mediahandler/compare/v2.8.0...v2.8.1) (2025-08-25)


### Bug Fixes

* **deps:** update external fixes ([#348](https://github.com/adobe/helix-mediahandler/issues/348)) ([94a0b97](https://github.com/adobe/helix-mediahandler/commit/94a0b97aa93be386157e2f698e6d28bc3c3a3bac))

# [2.8.0](https://github.com/adobe/helix-mediahandler/compare/v2.7.24...v2.8.0) (2025-08-25)


### Features

* throw specific exception when size exceed limit ([#347](https://github.com/adobe/helix-mediahandler/issues/347)) ([fdfe7b5](https://github.com/adobe/helix-mediahandler/commit/fdfe7b5d7dda3ae43ebc42f76672304929909528))

## [2.7.24](https://github.com/adobe/helix-mediahandler/compare/v2.7.23...v2.7.24) (2025-08-19)


### Bug Fixes

* include content type when updating metadata ([#346](https://github.com/adobe/helix-mediahandler/issues/346)) ([c0fe221](https://github.com/adobe/helix-mediahandler/commit/c0fe221d193f7dd4f6a498a90792a4ff42e91579))

## [2.7.23](https://github.com/adobe/helix-mediahandler/compare/v2.7.22...v2.7.23) (2025-08-11)


### Bug Fixes

* **deps:** update external fixes ([#341](https://github.com/adobe/helix-mediahandler/issues/341)) ([fbac8f2](https://github.com/adobe/helix-mediahandler/commit/fbac8f2ff7597aaba4e0ebfc7af7de7993e4aa14))

## [2.7.22](https://github.com/adobe/helix-mediahandler/compare/v2.7.21...v2.7.22) (2025-08-04)


### Bug Fixes

* **deps:** update external fixes ([#340](https://github.com/adobe/helix-mediahandler/issues/340)) ([3f0fc03](https://github.com/adobe/helix-mediahandler/commit/3f0fc0388584ddc9a6dac212eb81ec6814da95b7))

## [2.7.21](https://github.com/adobe/helix-mediahandler/compare/v2.7.20...v2.7.21) (2025-07-29)


### Bug Fixes

* **deps:** update external fixes ([#338](https://github.com/adobe/helix-mediahandler/issues/338)) ([c98b985](https://github.com/adobe/helix-mediahandler/commit/c98b98575701d1de6e3a6c5ae018daef23095497))

## [2.7.20](https://github.com/adobe/helix-mediahandler/compare/v2.7.19...v2.7.20) (2025-07-25)


### Bug Fixes

* avoid npe ([#337](https://github.com/adobe/helix-mediahandler/issues/337)) ([9452606](https://github.com/adobe/helix-mediahandler/commit/94526069857c3055485a1e75a2a7ba03014ff2ed))

## [2.7.19](https://github.com/adobe/helix-mediahandler/compare/v2.7.18...v2.7.19) (2025-07-23)


### Bug Fixes

* mvhd parsing issue for version 1 ([#336](https://github.com/adobe/helix-mediahandler/issues/336)) ([8f2d9c7](https://github.com/adobe/helix-mediahandler/commit/8f2d9c7cc162c27df07b835020500ca962567f75))

## [2.7.18](https://github.com/adobe/helix-mediahandler/compare/v2.7.17...v2.7.18) (2025-07-22)


### Bug Fixes

* **deps:** update external fixes ([#335](https://github.com/adobe/helix-mediahandler/issues/335)) ([4ada84b](https://github.com/adobe/helix-mediahandler/commit/4ada84bb764369e834a5719bc0c2622b7c349052))

## [2.7.17](https://github.com/adobe/helix-mediahandler/compare/v2.7.16...v2.7.17) (2025-07-15)


### Bug Fixes

* **deps:** update external fixes ([#334](https://github.com/adobe/helix-mediahandler/issues/334)) ([d0ac062](https://github.com/adobe/helix-mediahandler/commit/d0ac06282162a09a755e29d721fbfb51536ec048))

## [2.7.16](https://github.com/adobe/helix-mediahandler/compare/v2.7.15...v2.7.16) (2025-07-10)


### Bug Fixes

* looking at something else than a MP4 should not log.info ([#333](https://github.com/adobe/helix-mediahandler/issues/333)) ([da7a530](https://github.com/adobe/helix-mediahandler/commit/da7a53063502067aae0a7f7a6e032f20fb4e1ab9))

## [2.7.15](https://github.com/adobe/helix-mediahandler/compare/v2.7.14...v2.7.15) (2025-07-07)


### Bug Fixes

* **deps:** update external fixes ([#330](https://github.com/adobe/helix-mediahandler/issues/330)) ([d90b101](https://github.com/adobe/helix-mediahandler/commit/d90b101721a7b46ddc6e78fecdbe23b5d5a42e8c))

## [2.7.14](https://github.com/adobe/helix-mediahandler/compare/v2.7.13...v2.7.14) (2025-07-01)


### Bug Fixes

* **deps:** update external fixes ([#327](https://github.com/adobe/helix-mediahandler/issues/327)) ([b8ac7a7](https://github.com/adobe/helix-mediahandler/commit/b8ac7a7188fad14affce81d630aa471c81ffe2b0))

## [2.7.13](https://github.com/adobe/helix-mediahandler/compare/v2.7.12...v2.7.13) (2025-06-24)


### Bug Fixes

* use aem.page for media links ([#326](https://github.com/adobe/helix-mediahandler/issues/326)) ([f3527fb](https://github.com/adobe/helix-mediahandler/commit/f3527fbc4a531226b38664802078cb2140251129))

## [2.7.12](https://github.com/adobe/helix-mediahandler/compare/v2.7.11...v2.7.12) (2025-06-24)


### Bug Fixes

* **deps:** update external fixes ([#324](https://github.com/adobe/helix-mediahandler/issues/324)) ([4187714](https://github.com/adobe/helix-mediahandler/commit/41877147ae41b6c9dc4669fb0354d9a0396554fe))

## [2.7.11](https://github.com/adobe/helix-mediahandler/compare/v2.7.10...v2.7.11) (2025-06-17)


### Bug Fixes

* **deps:** update external fixes ([#321](https://github.com/adobe/helix-mediahandler/issues/321)) ([b860025](https://github.com/adobe/helix-mediahandler/commit/b860025ddf32f4cf6cd493b6e4089a9166e2fcf8))

## [2.7.10](https://github.com/adobe/helix-mediahandler/compare/v2.7.9...v2.7.10) (2025-06-09)


### Bug Fixes

* **deps:** update external fixes ([#320](https://github.com/adobe/helix-mediahandler/issues/320)) ([7368b5d](https://github.com/adobe/helix-mediahandler/commit/7368b5dc2991a852798bfd1f83ab0756a2c7b569))

## [2.7.9](https://github.com/adobe/helix-mediahandler/compare/v2.7.8...v2.7.9) (2025-06-02)


### Bug Fixes

* **deps:** update external fixes ([#317](https://github.com/adobe/helix-mediahandler/issues/317)) ([7818436](https://github.com/adobe/helix-mediahandler/commit/781843615e07caf071c0b5a5f0c0e0d133eb2e5c))

## [2.7.8](https://github.com/adobe/helix-mediahandler/compare/v2.7.7...v2.7.8) (2025-05-26)


### Bug Fixes

* **deps:** update external fixes ([#315](https://github.com/adobe/helix-mediahandler/issues/315)) ([37fd246](https://github.com/adobe/helix-mediahandler/commit/37fd246fab4d6546bccd13999f938ee86fa84c04))

## [2.7.7](https://github.com/adobe/helix-mediahandler/compare/v2.7.6...v2.7.7) (2025-05-26)


### Bug Fixes

* **deps:** update external fixes ([#314](https://github.com/adobe/helix-mediahandler/issues/314)) ([6c61606](https://github.com/adobe/helix-mediahandler/commit/6c616065ef2bbaef3f53c07c495876e76b55ac65))

## [2.7.6](https://github.com/adobe/helix-mediahandler/compare/v2.7.5...v2.7.6) (2025-05-13)


### Bug Fixes

* **deps:** update external fixes to v3.808.0 ([#313](https://github.com/adobe/helix-mediahandler/issues/313)) ([06b68d6](https://github.com/adobe/helix-mediahandler/commit/06b68d6fda2bd2471d4a0e749b526bbfb7545398))

## [2.7.5](https://github.com/adobe/helix-mediahandler/compare/v2.7.4...v2.7.5) (2025-05-12)


### Bug Fixes

* **deps:** update external fixes ([#311](https://github.com/adobe/helix-mediahandler/issues/311)) ([23f45b0](https://github.com/adobe/helix-mediahandler/commit/23f45b0b3eea1b93e61bb7eb5b7c5b9d499ecde1))

## [2.7.4](https://github.com/adobe/helix-mediahandler/compare/v2.7.3...v2.7.4) (2025-05-07)


### Bug Fixes

* **deps:** update external fixes ([#310](https://github.com/adobe/helix-mediahandler/issues/310)) ([c0e7263](https://github.com/adobe/helix-mediahandler/commit/c0e72631c221b650e8c34bbbb41ab06147f70c30))

## [2.7.3](https://github.com/adobe/helix-mediahandler/compare/v2.7.2...v2.7.3) (2025-05-05)


### Bug Fixes

* **deps:** update external fixes ([#309](https://github.com/adobe/helix-mediahandler/issues/309)) ([fcb30bc](https://github.com/adobe/helix-mediahandler/commit/fcb30bc0aaf1c25be0ee9faad2608bfd7171f26f))

## [2.7.2](https://github.com/adobe/helix-mediahandler/compare/v2.7.1...v2.7.2) (2025-04-29)


### Bug Fixes

* **deps:** update external fixes to v3.798.0 ([#308](https://github.com/adobe/helix-mediahandler/issues/308)) ([9e3003f](https://github.com/adobe/helix-mediahandler/commit/9e3003f67353024f11047c7053f467ad0b77a097))

## [2.7.1](https://github.com/adobe/helix-mediahandler/compare/v2.7.0...v2.7.1) (2025-04-28)


### Bug Fixes

* **deps:** update external fixes ([#307](https://github.com/adobe/helix-mediahandler/issues/307)) ([ad5ebf7](https://github.com/adobe/helix-mediahandler/commit/ad5ebf721c250f31cf7d37f5004d50ccca89746c))

# [2.7.0](https://github.com/adobe/helix-mediahandler/compare/v2.6.12...v2.7.0) (2025-04-22)


### Features

* add resource size limiter ([#306](https://github.com/adobe/helix-mediahandler/issues/306)) ([8d59661](https://github.com/adobe/helix-mediahandler/commit/8d5966156d9ee9ba979ee4edc408f3f08b92552e)), closes [#305](https://github.com/adobe/helix-mediahandler/issues/305)

## [2.6.12](https://github.com/adobe/helix-mediahandler/compare/v2.6.11...v2.6.12) (2025-04-14)


### Bug Fixes

* **deps:** update external fixes ([#303](https://github.com/adobe/helix-mediahandler/issues/303)) ([edb157f](https://github.com/adobe/helix-mediahandler/commit/edb157fa5bce6389a65c704e7f67abad74cd3f15))

## [2.6.11](https://github.com/adobe/helix-mediahandler/compare/v2.6.10...v2.6.11) (2025-04-08)


### Bug Fixes

* **deps:** update external fixes ([#302](https://github.com/adobe/helix-mediahandler/issues/302)) ([9893f4b](https://github.com/adobe/helix-mediahandler/commit/9893f4b346db12ab22579bae6daf5972a5f421fd))

## [2.6.10](https://github.com/adobe/helix-mediahandler/compare/v2.6.9...v2.6.10) (2025-04-01)


### Bug Fixes

* **deps:** update external fixes to v3.779.0 ([#301](https://github.com/adobe/helix-mediahandler/issues/301)) ([f7514a6](https://github.com/adobe/helix-mediahandler/commit/f7514a6d8222433e6169aecb0365ea651c8e69f3))

## [2.6.9](https://github.com/adobe/helix-mediahandler/compare/v2.6.8...v2.6.9) (2025-03-31)


### Bug Fixes

* **deps:** update external fixes ([#300](https://github.com/adobe/helix-mediahandler/issues/300)) ([29f767c](https://github.com/adobe/helix-mediahandler/commit/29f767c939b16ba6bec9ea7484454a64fc464ec0))

## [2.6.8](https://github.com/adobe/helix-mediahandler/compare/v2.6.7...v2.6.8) (2025-03-25)


### Bug Fixes

* **deps:** update external fixes to v3.774.0 ([#299](https://github.com/adobe/helix-mediahandler/issues/299)) ([f038280](https://github.com/adobe/helix-mediahandler/commit/f038280f8d8988c822c29d2086c438ec56d4cdf9))

## [2.6.7](https://github.com/adobe/helix-mediahandler/compare/v2.6.6...v2.6.7) (2025-03-24)


### Bug Fixes

* **deps:** update external fixes ([#298](https://github.com/adobe/helix-mediahandler/issues/298)) ([4663aec](https://github.com/adobe/helix-mediahandler/commit/4663aecdbabc14396f5932b8097a37bb86a3b234))

## [2.6.6](https://github.com/adobe/helix-mediahandler/compare/v2.6.5...v2.6.6) (2025-03-17)


### Bug Fixes

* **deps:** update external fixes ([#296](https://github.com/adobe/helix-mediahandler/issues/296)) ([c38bb82](https://github.com/adobe/helix-mediahandler/commit/c38bb827a6d8ff8651f9aadd8a5c69cf8cd5b6c5))

## [2.6.5](https://github.com/adobe/helix-mediahandler/compare/v2.6.4...v2.6.5) (2025-03-06)


### Bug Fixes

* **deps:** update dependency image-size to v2 ([#294](https://github.com/adobe/helix-mediahandler/issues/294)) ([195a4e0](https://github.com/adobe/helix-mediahandler/commit/195a4e02eeae1152ab9a0a4ae008376f3a68ebe0))

## [2.6.4](https://github.com/adobe/helix-mediahandler/compare/v2.6.3...v2.6.4) (2025-03-03)


### Bug Fixes

* **deps:** update external fixes ([#293](https://github.com/adobe/helix-mediahandler/issues/293)) ([0bf722e](https://github.com/adobe/helix-mediahandler/commit/0bf722ebd377bfcdf5cfe27499c68e88f3b242d6))

## [2.6.3](https://github.com/adobe/helix-mediahandler/compare/v2.6.2...v2.6.3) (2025-02-18)


### Bug Fixes

* **deps:** update external fixes to v3.750.0 ([#291](https://github.com/adobe/helix-mediahandler/issues/291)) ([2fd2aad](https://github.com/adobe/helix-mediahandler/commit/2fd2aadb0be8a8d49d9251d8b8e3db48d130cd3b))

## [2.6.2](https://github.com/adobe/helix-mediahandler/compare/v2.6.1...v2.6.2) (2025-02-17)


### Bug Fixes

* **deps:** update external fixes ([#290](https://github.com/adobe/helix-mediahandler/issues/290)) ([ca06672](https://github.com/adobe/helix-mediahandler/commit/ca0667256eaca43ad12ad2750c0348ad28c6b005))

## [2.6.1](https://github.com/adobe/helix-mediahandler/compare/v2.6.0...v2.6.1) (2025-02-10)


### Bug Fixes

* **deps:** update external fixes ([#288](https://github.com/adobe/helix-mediahandler/issues/288)) ([2ec892b](https://github.com/adobe/helix-mediahandler/commit/2ec892b978df2b73f7e7514bed730d3d1e04f090))

# [2.6.0](https://github.com/adobe/helix-mediahandler/compare/v2.5.49...v2.6.0) (2025-02-06)


### Features

* accept HELIX_STORAGE_DISABLE_R2 as variable ([#286](https://github.com/adobe/helix-mediahandler/issues/286)) ([decc36c](https://github.com/adobe/helix-mediahandler/commit/decc36c88b92e6a9393fa476b73ee63f63c026b6))

## [2.5.49](https://github.com/adobe/helix-mediahandler/compare/v2.5.48...v2.5.49) (2025-02-03)


### Bug Fixes

* **deps:** update external fixes ([#285](https://github.com/adobe/helix-mediahandler/issues/285)) ([fbd156d](https://github.com/adobe/helix-mediahandler/commit/fbd156da88ebbf6041aaaf327a5372952c49e935))

## [2.5.48](https://github.com/adobe/helix-mediahandler/compare/v2.5.47...v2.5.48) (2025-01-27)


### Bug Fixes

* **deps:** update external fixes ([#283](https://github.com/adobe/helix-mediahandler/issues/283)) ([e3ece18](https://github.com/adobe/helix-mediahandler/commit/e3ece188f4014573f81281d69ab078fe216f0ee8))

## [2.5.47](https://github.com/adobe/helix-mediahandler/compare/v2.5.46...v2.5.47) (2025-01-20)


### Bug Fixes

* **deps:** update external fixes ([#282](https://github.com/adobe/helix-mediahandler/issues/282)) ([cdf401d](https://github.com/adobe/helix-mediahandler/commit/cdf401d855405e3ccbceaa4928bb37c235e24a26))

## [2.5.46](https://github.com/adobe/helix-mediahandler/compare/v2.5.45...v2.5.46) (2025-01-13)


### Bug Fixes

* **deps:** update external fixes to v3.726.1 ([#280](https://github.com/adobe/helix-mediahandler/issues/280)) ([469872c](https://github.com/adobe/helix-mediahandler/commit/469872c60ef27d3f1b732a9b837015e49ca07801))

## [2.5.45](https://github.com/adobe/helix-mediahandler/compare/v2.5.44...v2.5.45) (2025-01-07)


### Bug Fixes

* **deps:** update external fixes to v3.723.0 ([#279](https://github.com/adobe/helix-mediahandler/issues/279)) ([cb3a5ec](https://github.com/adobe/helix-mediahandler/commit/cb3a5ec541c4bc14346bcdc11daefaf3dafbbee9))

## [2.5.44](https://github.com/adobe/helix-mediahandler/compare/v2.5.43...v2.5.44) (2025-01-04)


### Bug Fixes

* **deps:** update external fixes ([#278](https://github.com/adobe/helix-mediahandler/issues/278)) ([0896149](https://github.com/adobe/helix-mediahandler/commit/0896149323c57b2e05fcc2af4aa78c3187d91902))

## [2.5.43](https://github.com/adobe/helix-mediahandler/compare/v2.5.42...v2.5.43) (2024-12-28)


### Bug Fixes

* **deps:** update external fixes ([#277](https://github.com/adobe/helix-mediahandler/issues/277)) ([a35150d](https://github.com/adobe/helix-mediahandler/commit/a35150d1969ab6328cd0931f3cccbd9f6f3b7731))

## [2.5.42](https://github.com/adobe/helix-mediahandler/compare/v2.5.41...v2.5.42) (2024-12-21)


### Bug Fixes

* **deps:** update external fixes ([#276](https://github.com/adobe/helix-mediahandler/issues/276)) ([87619ba](https://github.com/adobe/helix-mediahandler/commit/87619bad4a6c605e590b6fca4503075c4c362a3b))

## [2.5.41](https://github.com/adobe/helix-mediahandler/compare/v2.5.40...v2.5.41) (2024-12-14)


### Bug Fixes

* **deps:** update external fixes ([#275](https://github.com/adobe/helix-mediahandler/issues/275)) ([75f053d](https://github.com/adobe/helix-mediahandler/commit/75f053d7b2f640c8e6df035229d3c41381c7166f))

## [2.5.40](https://github.com/adobe/helix-mediahandler/compare/v2.5.39...v2.5.40) (2024-12-07)


### Bug Fixes

* **deps:** update external fixes ([#274](https://github.com/adobe/helix-mediahandler/issues/274)) ([5359ca2](https://github.com/adobe/helix-mediahandler/commit/5359ca20637ec96088e11af347437109e1df8567))

## [2.5.39](https://github.com/adobe/helix-mediahandler/compare/v2.5.38...v2.5.39) (2024-12-07)


### Bug Fixes

* unpin @aws-sdk/* and @adobe/fetch ([8390a36](https://github.com/adobe/helix-mediahandler/commit/8390a36b5d4b2a4c674b0170f450f54217175d35))

## [2.5.38](https://github.com/adobe/helix-mediahandler/compare/v2.5.37...v2.5.38) (2024-12-05)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.10 ([#273](https://github.com/adobe/helix-mediahandler/issues/273)) ([3b8a8a9](https://github.com/adobe/helix-mediahandler/commit/3b8a8a9be876a917a9d4d98cea59417c9ae88bae))

## [2.5.37](https://github.com/adobe/helix-mediahandler/compare/v2.5.36...v2.5.37) (2024-12-04)


### Bug Fixes

* send 'accept' header on spool as well ([#272](https://github.com/adobe/helix-mediahandler/issues/272)) ([3cca909](https://github.com/adobe/helix-mediahandler/commit/3cca909ddc7c5d6288754159e764281cede365b3))

## [2.5.36](https://github.com/adobe/helix-mediahandler/compare/v2.5.35...v2.5.36) (2024-12-03)


### Bug Fixes

* **deps:** update external fixes ([#268](https://github.com/adobe/helix-mediahandler/issues/268)) ([9832275](https://github.com/adobe/helix-mediahandler/commit/98322759958d0ef4824ab13fe25ff26a8974456f))

## [2.5.35](https://github.com/adobe/helix-mediahandler/compare/v2.5.34...v2.5.35) (2024-12-03)


### Bug Fixes

* add image/avif to Accept request header ([#271](https://github.com/adobe/helix-mediahandler/issues/271)) ([c810784](https://github.com/adobe/helix-mediahandler/commit/c8107840b0d50b30ec90c98800f025a4743cd2b4))

## [2.5.34](https://github.com/adobe/helix-mediahandler/compare/v2.5.33...v2.5.34) (2024-11-23)


### Bug Fixes

* **deps:** update external fixes ([#267](https://github.com/adobe/helix-mediahandler/issues/267)) ([129dbbf](https://github.com/adobe/helix-mediahandler/commit/129dbbf30483271c3bd9e3ceec6e607361efc168))

## [2.5.33](https://github.com/adobe/helix-mediahandler/compare/v2.5.32...v2.5.33) (2024-11-22)


### Bug Fixes

* include webp in accept header ([9c1e189](https://github.com/adobe/helix-mediahandler/commit/9c1e189104f1180ad57bf6fa1ed927736d409d29))

## [2.5.32](https://github.com/adobe/helix-mediahandler/compare/v2.5.31...v2.5.32) (2024-11-21)


### Bug Fixes

* include accept header in fetchHeader ([a82e555](https://github.com/adobe/helix-mediahandler/commit/a82e555965c3c33b58bb5a2906216648c7eafbc0))
* make accept header more backwards compatible ([0a47fc3](https://github.com/adobe/helix-mediahandler/commit/0a47fc3615ca7bad6e5d79422158e5d40461b319))

## [2.5.31](https://github.com/adobe/helix-mediahandler/compare/v2.5.30...v2.5.31) (2024-11-16)


### Bug Fixes

* **deps:** update external fixes to v3.693.0 ([#262](https://github.com/adobe/helix-mediahandler/issues/262)) ([b30c98d](https://github.com/adobe/helix-mediahandler/commit/b30c98d64a91d493e89c9d991ac98a465bcc7f25))

## [2.5.30](https://github.com/adobe/helix-mediahandler/compare/v2.5.29...v2.5.30) (2024-11-09)


### Bug Fixes

* **deps:** update external fixes ([#260](https://github.com/adobe/helix-mediahandler/issues/260)) ([444c996](https://github.com/adobe/helix-mediahandler/commit/444c996d10f5f6c4488e25793a61a05c8a25335f))

## [2.5.29](https://github.com/adobe/helix-mediahandler/compare/v2.5.28...v2.5.29) (2024-11-02)


### Bug Fixes

* **deps:** update external fixes ([5208639](https://github.com/adobe/helix-mediahandler/commit/520863957f7244dbaa45a078fac47200d2385e25))

## [2.5.28](https://github.com/adobe/helix-mediahandler/compare/v2.5.27...v2.5.28) (2024-10-26)


### Bug Fixes

* **deps:** update external fixes ([abd8b94](https://github.com/adobe/helix-mediahandler/commit/abd8b94d2ffdcb216824dbd13f53e8a14a115278))

## [2.5.27](https://github.com/adobe/helix-mediahandler/compare/v2.5.26...v2.5.27) (2024-10-19)


### Bug Fixes

* **deps:** update external fixes ([7d361ec](https://github.com/adobe/helix-mediahandler/commit/7d361ec8ad75f5b0b4746c1c95a9c85ea6cbd903))

## [2.5.26](https://github.com/adobe/helix-mediahandler/compare/v2.5.25...v2.5.26) (2024-10-12)


### Bug Fixes

* **deps:** update external fixes ([cec975a](https://github.com/adobe/helix-mediahandler/commit/cec975ae2a42225cfc30a5a205f8ee112c305887))

## [2.5.25](https://github.com/adobe/helix-mediahandler/compare/v2.5.24...v2.5.25) (2024-10-05)


### Bug Fixes

* **deps:** update external fixes ([c040403](https://github.com/adobe/helix-mediahandler/commit/c040403c533fd7da392b352c7b550255a5060471))

## [2.5.24](https://github.com/adobe/helix-mediahandler/compare/v2.5.23...v2.5.24) (2024-09-30)


### Bug Fixes

* **deps:** update external fixes ([#252](https://github.com/adobe/helix-mediahandler/issues/252)) ([20e237a](https://github.com/adobe/helix-mediahandler/commit/20e237a7bdeaf49e3cda1677d9c9a4ea4df19253))

## [2.5.23](https://github.com/adobe/helix-mediahandler/compare/v2.5.22...v2.5.23) (2024-09-21)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.9 ([0de58f1](https://github.com/adobe/helix-mediahandler/commit/0de58f1bd2962773595cb202f30b0a61cd50a039))

## [2.5.22](https://github.com/adobe/helix-mediahandler/compare/v2.5.21...v2.5.22) (2024-09-21)


### Bug Fixes

* **deps:** update external fixes ([0b67776](https://github.com/adobe/helix-mediahandler/commit/0b677769072fb7da99be6a6eb28be021cda44974))

## [2.5.21](https://github.com/adobe/helix-mediahandler/compare/v2.5.20...v2.5.21) (2024-09-14)


### Bug Fixes

* **deps:** update external fixes ([0c10ae3](https://github.com/adobe/helix-mediahandler/commit/0c10ae34fec53d1bf77533f61bbedb74e94690c0))

## [2.5.20](https://github.com/adobe/helix-mediahandler/compare/v2.5.19...v2.5.20) (2024-09-07)


### Bug Fixes

* **deps:** update external fixes ([e726e52](https://github.com/adobe/helix-mediahandler/commit/e726e52ce8bbe4e6c1b97aed00f716a108980072))

## [2.5.19](https://github.com/adobe/helix-mediahandler/compare/v2.5.18...v2.5.19) (2024-08-24)


### Bug Fixes

* **deps:** update external fixes ([e5c0ee3](https://github.com/adobe/helix-mediahandler/commit/e5c0ee39f6d45fd845cbe8d99c49bf8e69a846da))

## [2.5.18](https://github.com/adobe/helix-mediahandler/compare/v2.5.17...v2.5.18) (2024-08-17)


### Bug Fixes

* **deps:** update external fixes ([c568943](https://github.com/adobe/helix-mediahandler/commit/c5689432da940628b38d401b86533b4ee9f75ace))

## [2.5.17](https://github.com/adobe/helix-mediahandler/compare/v2.5.16...v2.5.17) (2024-08-10)


### Bug Fixes

* **deps:** update external fixes ([4576840](https://github.com/adobe/helix-mediahandler/commit/4576840dc5d69384c31214aee5d962b842f77ca0))

## [2.5.16](https://github.com/adobe/helix-mediahandler/compare/v2.5.15...v2.5.16) (2024-08-03)


### Bug Fixes

* **deps:** update external fixes ([f253f5a](https://github.com/adobe/helix-mediahandler/commit/f253f5aecb9d68671400fce1f5d31dcdcc839a08))

## [2.5.15](https://github.com/adobe/helix-mediahandler/compare/v2.5.14...v2.5.15) (2024-07-27)


### Bug Fixes

* **deps:** update external fixes ([0a30ab0](https://github.com/adobe/helix-mediahandler/commit/0a30ab0ec2d43a9dcf67973327e9da18c385d197))
* **deps:** update external fixes ([ead73fd](https://github.com/adobe/helix-mediahandler/commit/ead73fd4b31714c722932743b28ec17771790323))

## [2.5.14](https://github.com/adobe/helix-mediahandler/compare/v2.5.13...v2.5.14) (2024-07-13)


### Bug Fixes

* **deps:** update external fixes ([efcec87](https://github.com/adobe/helix-mediahandler/commit/efcec87305a9e095db90702178ace1b317d3ab70))

## [2.5.13](https://github.com/adobe/helix-mediahandler/compare/v2.5.12...v2.5.13) (2024-07-06)


### Bug Fixes

* **deps:** update external fixes ([ccb2a55](https://github.com/adobe/helix-mediahandler/commit/ccb2a5533f8cda5043790751fe8d88766fd637d5))

## [2.5.12](https://github.com/adobe/helix-mediahandler/compare/v2.5.11...v2.5.12) (2024-06-29)


### Bug Fixes

* **deps:** update external fixes ([f00e0ac](https://github.com/adobe/helix-mediahandler/commit/f00e0ac163419172df9800e11c494383ce6ee621))

## [2.5.11](https://github.com/adobe/helix-mediahandler/compare/v2.5.10...v2.5.11) (2024-06-22)


### Bug Fixes

* **deps:** update external fixes ([d8d1650](https://github.com/adobe/helix-mediahandler/commit/d8d1650b46b659bbb2b35a42e7d78ec9a49163a4))

## [2.5.10](https://github.com/adobe/helix-mediahandler/compare/v2.5.9...v2.5.10) (2024-06-15)


### Bug Fixes

* **deps:** update external fixes ([944fb93](https://github.com/adobe/helix-mediahandler/commit/944fb9376ca5cf6e123e0cd886f4e76fc99a84fd))

## [2.5.9](https://github.com/adobe/helix-mediahandler/compare/v2.5.8...v2.5.9) (2024-06-08)


### Bug Fixes

* **deps:** update external fixes ([e92bf1e](https://github.com/adobe/helix-mediahandler/commit/e92bf1e87601f6d7a1ddacd0b8a091925d00b443))

## [2.5.8](https://github.com/adobe/helix-mediahandler/compare/v2.5.7...v2.5.8) (2024-06-07)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.8 ([#229](https://github.com/adobe/helix-mediahandler/issues/229)) ([91cf1b4](https://github.com/adobe/helix-mediahandler/commit/91cf1b4ca224aaa025adf3266a110646215a3fdd))

## [2.5.7](https://github.com/adobe/helix-mediahandler/compare/v2.5.6...v2.5.7) (2024-06-06)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.4 ([d9ef873](https://github.com/adobe/helix-mediahandler/commit/d9ef87304d6a3058498513dadf067f7c8d83619f))

## [2.5.6](https://github.com/adobe/helix-mediahandler/compare/v2.5.5...v2.5.6) (2024-06-02)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.3 ([8d35f76](https://github.com/adobe/helix-mediahandler/commit/8d35f761667edfa90246093a50ada31f090f98aa))

## [2.5.5](https://github.com/adobe/helix-mediahandler/compare/v2.5.4...v2.5.5) (2024-05-25)


### Bug Fixes

* **deps:** update external fixes ([65c7bd5](https://github.com/adobe/helix-mediahandler/commit/65c7bd5f5aa7258e518f8139aa84293409c968f6))

## [2.5.4](https://github.com/adobe/helix-mediahandler/compare/v2.5.3...v2.5.4) (2024-05-18)


### Bug Fixes

* **deps:** update external fixes ([e48a018](https://github.com/adobe/helix-mediahandler/commit/e48a01855d4203d0d8769b6541b63227cd58fccb))

## [2.5.3](https://github.com/adobe/helix-mediahandler/compare/v2.5.2...v2.5.3) (2024-05-11)


### Bug Fixes

* **deps:** update external fixes ([c2ca982](https://github.com/adobe/helix-mediahandler/commit/c2ca982fd481e2bb2e812eca0fd376ff0afbf247))

## [2.5.2](https://github.com/adobe/helix-mediahandler/compare/v2.5.1...v2.5.2) (2024-05-04)


### Bug Fixes

* **deps:** update external fixes ([062f52b](https://github.com/adobe/helix-mediahandler/commit/062f52b7f1cc1fb3298d557be2a5b6a0021aeafc))

## [2.5.1](https://github.com/adobe/helix-mediahandler/compare/v2.5.0...v2.5.1) (2024-04-27)


### Bug Fixes

* **deps:** update external fixes ([6c5ece3](https://github.com/adobe/helix-mediahandler/commit/6c5ece335f49638f143d01601c3e491ccdcf15c5))

# [2.5.0](https://github.com/adobe/helix-mediahandler/compare/v2.4.21...v2.5.0) (2024-04-23)


### Features

* reject empty blobs ([#219](https://github.com/adobe/helix-mediahandler/issues/219)) ([a3900ef](https://github.com/adobe/helix-mediahandler/commit/a3900ef28b5517ebdad70491a2656b0cbf6ce3d7))

## [2.4.21](https://github.com/adobe/helix-mediahandler/compare/v2.4.20...v2.4.21) (2024-04-17)


### Bug Fixes

* **deps:** update external fixes to v3.556.0 ([#218](https://github.com/adobe/helix-mediahandler/issues/218)) ([48e6ce9](https://github.com/adobe/helix-mediahandler/commit/48e6ce9562cc906d128ef8457c687d7e5200061c))

## [2.4.20](https://github.com/adobe/helix-mediahandler/compare/v2.4.19...v2.4.20) (2024-04-13)


### Bug Fixes

* **deps:** remove abort controller ([#217](https://github.com/adobe/helix-mediahandler/issues/217)) ([aea01ed](https://github.com/adobe/helix-mediahandler/commit/aea01eddf72287d74a8da5916852337167c38610))

## [2.4.19](https://github.com/adobe/helix-mediahandler/compare/v2.4.18...v2.4.19) (2024-04-11)


### Bug Fixes

* **deps:** update external fixes ([#216](https://github.com/adobe/helix-mediahandler/issues/216)) ([c9222c5](https://github.com/adobe/helix-mediahandler/commit/c9222c5a5ed1619b3ff7927c0c3cb5762953a1e3))

## [2.4.18](https://github.com/adobe/helix-mediahandler/compare/v2.4.17...v2.4.18) (2024-04-06)


### Bug Fixes

* **deps:** update external fixes ([9bc2976](https://github.com/adobe/helix-mediahandler/commit/9bc297663d702d9408653dc7683e40d31743be2b))

## [2.4.17](https://github.com/adobe/helix-mediahandler/compare/v2.4.16...v2.4.17) (2024-03-23)


### Bug Fixes

* **deps:** update external fixes ([b57c36b](https://github.com/adobe/helix-mediahandler/commit/b57c36b28ad1eb5ddca5831e2cefbb7f33683de3))

## [2.4.16](https://github.com/adobe/helix-mediahandler/compare/v2.4.15...v2.4.16) (2024-03-19)


### Bug Fixes

* **deps:** update dependency fetch-retry to v6 ([#210](https://github.com/adobe/helix-mediahandler/issues/210)) ([b651bba](https://github.com/adobe/helix-mediahandler/commit/b651bba06776595b3a56293ec8d9c6efc6b73102))

## [2.4.15](https://github.com/adobe/helix-mediahandler/compare/v2.4.14...v2.4.15) (2024-03-16)


### Bug Fixes

* **deps:** update external fixes ([c75f283](https://github.com/adobe/helix-mediahandler/commit/c75f283e70bcaa7ad81d68c13c45fa55e10fa08e))

## [2.4.14](https://github.com/adobe/helix-mediahandler/compare/v2.4.13...v2.4.14) (2024-03-09)


### Bug Fixes

* **deps:** update external fixes ([44d6cba](https://github.com/adobe/helix-mediahandler/commit/44d6cba37e9ef0f8b0094fe197b38e5b3ef7a23d))

## [2.4.13](https://github.com/adobe/helix-mediahandler/compare/v2.4.12...v2.4.13) (2024-03-02)


### Bug Fixes

* **deps:** update external fixes ([c3fff6e](https://github.com/adobe/helix-mediahandler/commit/c3fff6eec1ece03ac88078bde3f15f36ce9f30ea))

## [2.4.12](https://github.com/adobe/helix-mediahandler/compare/v2.4.11...v2.4.12) (2024-02-27)


### Bug Fixes

* always clear timeout ([#206](https://github.com/adobe/helix-mediahandler/issues/206)) ([7c1553f](https://github.com/adobe/helix-mediahandler/commit/7c1553f99eadc271f4d6c2bbd8d98a064003e53b))

## [2.4.11](https://github.com/adobe/helix-mediahandler/compare/v2.4.10...v2.4.11) (2024-02-24)


### Bug Fixes

* **deps:** update external fixes ([f7ec52f](https://github.com/adobe/helix-mediahandler/commit/f7ec52f5ec81d2927b942e4eeb39f148ec50eb70))

## [2.4.10](https://github.com/adobe/helix-mediahandler/compare/v2.4.9...v2.4.10) (2024-02-17)


### Bug Fixes

* **deps:** update external fixes ([b9e983e](https://github.com/adobe/helix-mediahandler/commit/b9e983e10d78774e918444225ddfbf891ded8bf5))

## [2.4.9](https://github.com/adobe/helix-mediahandler/compare/v2.4.8...v2.4.9) (2024-02-10)


### Bug Fixes

* **deps:** update external fixes ([390b360](https://github.com/adobe/helix-mediahandler/commit/390b360285a064894684b9a5381b872837ffe82b))

## [2.4.8](https://github.com/adobe/helix-mediahandler/compare/v2.4.7...v2.4.8) (2024-02-03)


### Bug Fixes

* **deps:** update external fixes ([e9f7cb9](https://github.com/adobe/helix-mediahandler/commit/e9f7cb97a06ff529659b4349bfc8ec00ed44728b))

## [2.4.7](https://github.com/adobe/helix-mediahandler/compare/v2.4.6...v2.4.7) (2024-01-27)


### Bug Fixes

* **deps:** update external fixes ([484390c](https://github.com/adobe/helix-mediahandler/commit/484390cdf11febf14c80072cf46faa35375bd060))

## [2.4.6](https://github.com/adobe/helix-mediahandler/compare/v2.4.5...v2.4.6) (2024-01-20)


### Bug Fixes

* **deps:** update external fixes ([2dc856b](https://github.com/adobe/helix-mediahandler/commit/2dc856b15cb5624eafa82577bf107f110b4ccb86))

## [2.4.5](https://github.com/adobe/helix-mediahandler/compare/v2.4.4...v2.4.5) (2024-01-13)


### Bug Fixes

* **deps:** update external fixes ([c2a5b9d](https://github.com/adobe/helix-mediahandler/commit/c2a5b9df6a75cf8274734c4d226d7c5c1e493e72))

## [2.4.4](https://github.com/adobe/helix-mediahandler/compare/v2.4.3...v2.4.4) (2024-01-06)


### Bug Fixes

* **deps:** update external fixes ([a9d8284](https://github.com/adobe/helix-mediahandler/commit/a9d8284e92c349f9dce6cb5f44c39cc5fedcb986))

## [2.4.3](https://github.com/adobe/helix-mediahandler/compare/v2.4.2...v2.4.3) (2023-12-30)


### Bug Fixes

* **deps:** update external fixes ([ab5f127](https://github.com/adobe/helix-mediahandler/commit/ab5f127cc49fe77f034fa5de082dbdb68d03896b))

## [2.4.2](https://github.com/adobe/helix-mediahandler/compare/v2.4.1...v2.4.2) (2023-12-23)


### Bug Fixes

* **deps:** update external fixes ([207f5ba](https://github.com/adobe/helix-mediahandler/commit/207f5ba02b00e067e1d6e23aa44f2d8399d3c102))

## [2.4.1](https://github.com/adobe/helix-mediahandler/compare/v2.4.0...v2.4.1) (2023-12-16)


### Bug Fixes

* **deps:** update external fixes ([8fb7dcb](https://github.com/adobe/helix-mediahandler/commit/8fb7dcb4fa7a3b538f91dd0a585f22c92f69347d))

# [2.4.0](https://github.com/adobe/helix-mediahandler/compare/v2.3.9...v2.4.0) (2023-12-12)


### Features

* export MP4 parser ([#189](https://github.com/adobe/helix-mediahandler/issues/189)) ([6106013](https://github.com/adobe/helix-mediahandler/commit/6106013546e3a48452cb18da84a77d90321a67c8))

## [2.3.9](https://github.com/adobe/helix-mediahandler/compare/v2.3.8...v2.3.9) (2023-12-09)


### Bug Fixes

* **deps:** update external fixes ([c160ad6](https://github.com/adobe/helix-mediahandler/commit/c160ad600db66575af69d40326f4bb10512516fb))

## [2.3.8](https://github.com/adobe/helix-mediahandler/compare/v2.3.7...v2.3.8) (2023-12-07)


### Bug Fixes

* use keepAlive for http 1.1 ([#187](https://github.com/adobe/helix-mediahandler/issues/187)) ([a30053f](https://github.com/adobe/helix-mediahandler/commit/a30053f9fb6424b24cbfccde609115868aeedde3))

## [2.3.7](https://github.com/adobe/helix-mediahandler/compare/v2.3.6...v2.3.7) (2023-12-04)


### Bug Fixes

* **deps:** update dependency mime to v4 ([#186](https://github.com/adobe/helix-mediahandler/issues/186)) ([490fbc2](https://github.com/adobe/helix-mediahandler/commit/490fbc29fec3b4940a1b06e1251621b7254d0a7a))

## [2.3.6](https://github.com/adobe/helix-mediahandler/compare/v2.3.5...v2.3.6) (2023-12-02)


### Bug Fixes

* **deps:** update external fixes ([c2f7c91](https://github.com/adobe/helix-mediahandler/commit/c2f7c9191fa16bc6e7fd1c0a19b28b52c6f713b3))

## [2.3.5](https://github.com/adobe/helix-mediahandler/compare/v2.3.4...v2.3.5) (2023-11-25)


### Bug Fixes

* **deps:** update external fixes ([a8c8e84](https://github.com/adobe/helix-mediahandler/commit/a8c8e84928fc7a6c62448ba66d63a5658ba6e5da))

## [2.3.4](https://github.com/adobe/helix-mediahandler/compare/v2.3.3...v2.3.4) (2023-11-18)


### Bug Fixes

* **deps:** update external fixes ([5ca7326](https://github.com/adobe/helix-mediahandler/commit/5ca73265a071523904cd24d945f03f0d165da001))

## [2.3.3](https://github.com/adobe/helix-mediahandler/compare/v2.3.2...v2.3.3) (2023-11-13)


### Bug Fixes

* **deps:** update external fixes ([3ced408](https://github.com/adobe/helix-mediahandler/commit/3ced408edce10edfb37574dd52c54eafb5beb54b))

## [2.3.2](https://github.com/adobe/helix-mediahandler/compare/v2.3.1...v2.3.2) (2023-11-07)


### Bug Fixes

* make blob uri cache contentBusId dependent ([#179](https://github.com/adobe/helix-mediahandler/issues/179)) ([f7823d2](https://github.com/adobe/helix-mediahandler/commit/f7823d2b302adc1b3a9b80dd4c3127a441f6b8f8))

## [2.3.1](https://github.com/adobe/helix-mediahandler/compare/v2.3.0...v2.3.1) (2023-11-04)


### Bug Fixes

* **deps:** update external fixes ([2d467c9](https://github.com/adobe/helix-mediahandler/commit/2d467c9a42d83ac66e14301915d9682f7fc96736))

# [2.3.0](https://github.com/adobe/helix-mediahandler/compare/v2.2.22...v2.3.0) (2023-10-30)


### Features

* support function auth option ([#177](https://github.com/adobe/helix-mediahandler/issues/177)) ([b6c02a3](https://github.com/adobe/helix-mediahandler/commit/b6c02a350e3cbe0a2409776483dbbd8aa4bea1c1))

## [2.2.22](https://github.com/adobe/helix-mediahandler/compare/v2.2.21...v2.2.22) (2023-10-30)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.1 ([#176](https://github.com/adobe/helix-mediahandler/issues/176)) ([f3f1fcd](https://github.com/adobe/helix-mediahandler/commit/f3f1fcdb841e549779d33eb5c3108ec2db056447))

## [2.2.21](https://github.com/adobe/helix-mediahandler/compare/v2.2.20...v2.2.21) (2023-10-28)


### Bug Fixes

* **deps:** update external fixes ([#174](https://github.com/adobe/helix-mediahandler/issues/174)) ([e17b38a](https://github.com/adobe/helix-mediahandler/commit/e17b38aa0b8aee19c8d01bff90130f67bb28ca23))

## [2.2.20](https://github.com/adobe/helix-mediahandler/compare/v2.2.19...v2.2.20) (2023-10-21)


### Bug Fixes

* **deps:** update external fixes ([905f790](https://github.com/adobe/helix-mediahandler/commit/905f7902439c0d1e3478c50673e6ce8ecacfe32e))

## [2.2.19](https://github.com/adobe/helix-mediahandler/compare/v2.2.18...v2.2.19) (2023-10-14)


### Bug Fixes

* **deps:** update external fixes ([727381c](https://github.com/adobe/helix-mediahandler/commit/727381caaa8aed458d643e7397aea0d7345f3401))

## [2.2.18](https://github.com/adobe/helix-mediahandler/compare/v2.2.17...v2.2.18) (2023-10-07)


### Bug Fixes

* **deps:** update external fixes ([7897cf8](https://github.com/adobe/helix-mediahandler/commit/7897cf8c48f0406b7228d3c9049fd8a61321c5bf))

## [2.2.17](https://github.com/adobe/helix-mediahandler/compare/v2.2.16...v2.2.17) (2023-09-30)


### Bug Fixes

* **deps:** update external fixes ([c6be829](https://github.com/adobe/helix-mediahandler/commit/c6be829fbece45dbfd5e04aefe5556c56fdfa46e))

## [2.2.16](https://github.com/adobe/helix-mediahandler/compare/v2.2.15...v2.2.16) (2023-09-23)


### Bug Fixes

* **deps:** update external fixes ([eb5bddc](https://github.com/adobe/helix-mediahandler/commit/eb5bddca080fc8dc624d586481f7463e6203e3c5))

## [2.2.15](https://github.com/adobe/helix-mediahandler/compare/v2.2.14...v2.2.15) (2023-09-16)


### Bug Fixes

* **deps:** update external fixes ([29ddaf3](https://github.com/adobe/helix-mediahandler/commit/29ddaf3852dceae403bfb44893cffc9aab7e9e72))

## [2.2.14](https://github.com/adobe/helix-mediahandler/compare/v2.2.13...v2.2.14) (2023-09-13)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.1.0 ([c89ed2f](https://github.com/adobe/helix-mediahandler/commit/c89ed2f00a384906ad2226a7e5975ecac091883f))

## [2.2.13](https://github.com/adobe/helix-mediahandler/compare/v2.2.12...v2.2.13) (2023-09-09)


### Bug Fixes

* **deps:** update external fixes ([6b0c799](https://github.com/adobe/helix-mediahandler/commit/6b0c7998a77f6a434263ea0a4c42288e9dd4a04f))

## [2.2.12](https://github.com/adobe/helix-mediahandler/compare/v2.2.11...v2.2.12) (2023-09-02)


### Bug Fixes

* **deps:** update external fixes ([10761c1](https://github.com/adobe/helix-mediahandler/commit/10761c181ebaf779254601d3a9e21beaa0788113))

## [2.2.11](https://github.com/adobe/helix-mediahandler/compare/v2.2.10...v2.2.11) (2023-08-26)


### Bug Fixes

* **deps:** update external fixes ([3900fbc](https://github.com/adobe/helix-mediahandler/commit/3900fbc10d2213ae4be4aa75476804a94872e150))

## [2.2.10](https://github.com/adobe/helix-mediahandler/compare/v2.2.9...v2.2.10) (2023-08-19)


### Bug Fixes

* **deps:** update external fixes ([7266659](https://github.com/adobe/helix-mediahandler/commit/7266659b4020a24658001b6483bd8bb011bf6f12))

## [2.2.9](https://github.com/adobe/helix-mediahandler/compare/v2.2.8...v2.2.9) (2023-08-12)


### Bug Fixes

* **deps:** update external fixes ([943292b](https://github.com/adobe/helix-mediahandler/commit/943292b239b9a7642321899664e33dc62363c81e))

## [2.2.8](https://github.com/adobe/helix-mediahandler/compare/v2.2.7...v2.2.8) (2023-08-05)


### Bug Fixes

* **deps:** update external fixes ([8c99748](https://github.com/adobe/helix-mediahandler/commit/8c99748c0bb18e819a3769158ea488a4f52139c8))

## [2.2.7](https://github.com/adobe/helix-mediahandler/compare/v2.2.6...v2.2.7) (2023-07-29)


### Bug Fixes

* **deps:** update external fixes ([ce7efe7](https://github.com/adobe/helix-mediahandler/commit/ce7efe7ab8abd9475f1acfd69f036673ec5932c1))

## [2.2.6](https://github.com/adobe/helix-mediahandler/compare/v2.2.5...v2.2.6) (2023-07-22)


### Bug Fixes

* **deps:** update external fixes ([9a4ef2d](https://github.com/adobe/helix-mediahandler/commit/9a4ef2d9a5e8a58f4411581f1609e88570d0fe02))

## [2.2.5](https://github.com/adobe/helix-mediahandler/compare/v2.2.4...v2.2.5) (2023-07-15)


### Bug Fixes

* **deps:** update external fixes ([a49eec0](https://github.com/adobe/helix-mediahandler/commit/a49eec00e7e9d5bb31af75287c7a206e14179427))

## [2.2.4](https://github.com/adobe/helix-mediahandler/compare/v2.2.3...v2.2.4) (2023-07-08)


### Bug Fixes

* **deps:** update external fixes ([5d598e2](https://github.com/adobe/helix-mediahandler/commit/5d598e2b6e36c8c2c729c968c2dd8a922f387009))

## [2.2.3](https://github.com/adobe/helix-mediahandler/compare/v2.2.2...v2.2.3) (2023-07-01)


### Bug Fixes

* **deps:** update external fixes ([8bc7a27](https://github.com/adobe/helix-mediahandler/commit/8bc7a27456f114efcc2ad808b3557972c25db108))

## [2.2.2](https://github.com/adobe/helix-mediahandler/compare/v2.2.1...v2.2.2) (2023-06-24)


### Bug Fixes

* **deps:** update external fixes ([5e0671b](https://github.com/adobe/helix-mediahandler/commit/5e0671b7f461f9737af1b76d7edf1b09af8d5494))

## [2.2.1](https://github.com/adobe/helix-mediahandler/compare/v2.2.0...v2.2.1) (2023-06-18)


### Bug Fixes

* **deps:** update external fixes ([aa1dd20](https://github.com/adobe/helix-mediahandler/commit/aa1dd208ae6e2dc3f30e26512e8279e93c967aa1))

# [2.2.0](https://github.com/adobe/helix-mediahandler/compare/v2.1.15...v2.2.0) (2023-06-16)


### Features

* provide dimensions for MP4 ([#145](https://github.com/adobe/helix-mediahandler/issues/145)) ([dea5031](https://github.com/adobe/helix-mediahandler/commit/dea5031e544db313ccea28e25ee33cb82a58dd9c))

## [2.1.15](https://github.com/adobe/helix-mediahandler/compare/v2.1.14...v2.1.15) (2023-06-10)


### Bug Fixes

* **deps:** update external fixes ([a5cfe5a](https://github.com/adobe/helix-mediahandler/commit/a5cfe5af3baa1eb99eeb1938d7231d82d1ccbc4b))

## [2.1.14](https://github.com/adobe/helix-mediahandler/compare/v2.1.13...v2.1.14) (2023-06-03)


### Bug Fixes

* **deps:** update external fixes ([3503bc9](https://github.com/adobe/helix-mediahandler/commit/3503bc91960a4ce1152f5738cb7adb21d56931ba))

## [2.1.13](https://github.com/adobe/helix-mediahandler/compare/v2.1.12...v2.1.13) (2023-05-27)


### Bug Fixes

* **deps:** update external fixes ([eae5542](https://github.com/adobe/helix-mediahandler/commit/eae55427febdd1901c6ad443c34023970bbade72))

## [2.1.12](https://github.com/adobe/helix-mediahandler/compare/v2.1.11...v2.1.12) (2023-05-20)


### Bug Fixes

* **deps:** update external fixes ([2fd3a5e](https://github.com/adobe/helix-mediahandler/commit/2fd3a5eaa5a67659b059ea0dd2b49c9d05793b0b))

## [2.1.11](https://github.com/adobe/helix-mediahandler/compare/v2.1.10...v2.1.11) (2023-05-18)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.13 ([ec161a1](https://github.com/adobe/helix-mediahandler/commit/ec161a104dac203f052b13afb11ddbbfbfd774f6))

## [2.1.10](https://github.com/adobe/helix-mediahandler/compare/v2.1.9...v2.1.10) (2023-05-13)


### Bug Fixes

* **deps:** update external fixes ([9849115](https://github.com/adobe/helix-mediahandler/commit/98491158542943b3da8324a920228e1b3f622cef))

## [2.1.9](https://github.com/adobe/helix-mediahandler/compare/v2.1.8...v2.1.9) (2023-05-09)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.12 ([#137](https://github.com/adobe/helix-mediahandler/issues/137)) ([47350b4](https://github.com/adobe/helix-mediahandler/commit/47350b4b2d209f0e1a7082dce2d057fa336f4e63))

## [2.1.8](https://github.com/adobe/helix-mediahandler/compare/v2.1.7...v2.1.8) (2023-05-06)


### Bug Fixes

* **deps:** update external fixes ([063fa8a](https://github.com/adobe/helix-mediahandler/commit/063fa8a6b29b7306328463c0d1df28a9e06db463))

## [2.1.7](https://github.com/adobe/helix-mediahandler/compare/v2.1.6...v2.1.7) (2023-04-29)


### Bug Fixes

* **deps:** update external fixes ([267c78a](https://github.com/adobe/helix-mediahandler/commit/267c78a936dfcc962412ca70be2f6405f2e04025))

## [2.1.6](https://github.com/adobe/helix-mediahandler/compare/v2.1.5...v2.1.6) (2023-04-22)


### Bug Fixes

* **deps:** update external fixes ([6d3a7c0](https://github.com/adobe/helix-mediahandler/commit/6d3a7c03d9164bc5a476d0bf212be8f0c2f46a0d))

## [2.1.5](https://github.com/adobe/helix-mediahandler/compare/v2.1.4...v2.1.5) (2023-04-15)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.10 ([0cbc3bf](https://github.com/adobe/helix-mediahandler/commit/0cbc3bf9ab8bc786d0b022b089c57b179134195d))

## [2.1.4](https://github.com/adobe/helix-mediahandler/compare/v2.1.3...v2.1.4) (2023-04-15)


### Bug Fixes

* **deps:** update external fixes ([b39d596](https://github.com/adobe/helix-mediahandler/commit/b39d5964a41bb4d0ea09b2d88cfa66ba7e63c6bd))

## [2.1.3](https://github.com/adobe/helix-mediahandler/compare/v2.1.2...v2.1.3) (2023-04-13)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.8 ([c101c60](https://github.com/adobe/helix-mediahandler/commit/c101c60c1a35942c0baf2a5ac48efd0163bbbf41))

## [2.1.2](https://github.com/adobe/helix-mediahandler/compare/v2.1.1...v2.1.2) (2023-04-12)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.7 ([#128](https://github.com/adobe/helix-mediahandler/issues/128)) ([1d1e138](https://github.com/adobe/helix-mediahandler/commit/1d1e13857594a777c4ddabb6e23e5de9111acba8))

## [2.1.1](https://github.com/adobe/helix-mediahandler/compare/v2.1.0...v2.1.1) (2023-04-08)


### Bug Fixes

* **deps:** update external fixes ([b9f030a](https://github.com/adobe/helix-mediahandler/commit/b9f030af5f4e217e7fb1f39e83c5f4c4663a46e1))

# [2.1.0](https://github.com/adobe/helix-mediahandler/compare/v2.0.18...v2.1.0) (2023-04-04)


### Features

* retry fetch header in case of 5xx or network problem ([#125](https://github.com/adobe/helix-mediahandler/issues/125)) ([da53ca8](https://github.com/adobe/helix-mediahandler/commit/da53ca896e5bc3f17fcf904105efcdcd11bf3963))

## [2.0.18](https://github.com/adobe/helix-mediahandler/compare/v2.0.17...v2.0.18) (2023-04-01)


### Bug Fixes

* **deps:** update external fixes ([e0a5b1a](https://github.com/adobe/helix-mediahandler/commit/e0a5b1aeda2ec974d85415207d65046521325855))

## [2.0.17](https://github.com/adobe/helix-mediahandler/compare/v2.0.16...v2.0.17) (2023-03-25)


### Bug Fixes

* **deps:** update external fixes ([4bc23fe](https://github.com/adobe/helix-mediahandler/commit/4bc23fe4f280209837bbfc7f83cc6950616022dc))

## [2.0.16](https://github.com/adobe/helix-mediahandler/compare/v2.0.15...v2.0.16) (2023-03-21)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.6 ([eb0da47](https://github.com/adobe/helix-mediahandler/commit/eb0da471523d7a24a0f93cf73716ed4a45a1b4cc))

## [2.0.15](https://github.com/adobe/helix-mediahandler/compare/v2.0.14...v2.0.15) (2023-03-18)


### Bug Fixes

* **deps:** update external fixes ([ff76619](https://github.com/adobe/helix-mediahandler/commit/ff76619d96545285227614e6d082a7d822a48c8e))

## [2.0.14](https://github.com/adobe/helix-mediahandler/compare/v2.0.13...v2.0.14) (2023-03-13)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.5 ([#118](https://github.com/adobe/helix-mediahandler/issues/118)) ([9a4af73](https://github.com/adobe/helix-mediahandler/commit/9a4af73323c96df365d96c117490d16d01b579b3))

## [2.0.13](https://github.com/adobe/helix-mediahandler/compare/v2.0.12...v2.0.13) (2023-03-11)


### Bug Fixes

* **deps:** update external fixes ([3ee46ae](https://github.com/adobe/helix-mediahandler/commit/3ee46ae8c37ab7624adf5fb6dd3e6dd0973c0b8a))

## [2.0.12](https://github.com/adobe/helix-mediahandler/compare/v2.0.11...v2.0.12) (2023-03-04)


### Bug Fixes

* **deps:** update external fixes ([4a39d77](https://github.com/adobe/helix-mediahandler/commit/4a39d77d88528d0d33ef9b12ef432df09e88c458))

## [2.0.11](https://github.com/adobe/helix-mediahandler/compare/v2.0.10...v2.0.11) (2023-02-25)


### Bug Fixes

* **deps:** update external fixes ([bda54ff](https://github.com/adobe/helix-mediahandler/commit/bda54ff94c221a2addf5b36392af89fe7118bc36))

## [2.0.10](https://github.com/adobe/helix-mediahandler/compare/v2.0.9...v2.0.10) (2023-02-18)


### Bug Fixes

* **deps:** update external fixes ([#112](https://github.com/adobe/helix-mediahandler/issues/112)) ([f28799e](https://github.com/adobe/helix-mediahandler/commit/f28799e3eb2762d40b86194c3b4f3fe6a3d03ee4))

## [2.0.9](https://github.com/adobe/helix-mediahandler/compare/v2.0.8...v2.0.9) (2023-02-14)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.3 ([#111](https://github.com/adobe/helix-mediahandler/issues/111)) ([1908398](https://github.com/adobe/helix-mediahandler/commit/1908398056ccf8e656b539b4126c59fe5d4c38d5))

## [2.0.8](https://github.com/adobe/helix-mediahandler/compare/v2.0.7...v2.0.8) (2023-02-14)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4.0.2 ([08dca33](https://github.com/adobe/helix-mediahandler/commit/08dca33a53caec380a3dec7120ea3b42f4b9e638))

## [2.0.7](https://github.com/adobe/helix-mediahandler/compare/v2.0.6...v2.0.7) (2023-02-13)


### Bug Fixes

* **deps:** update external fixes ([#109](https://github.com/adobe/helix-mediahandler/issues/109)) ([7b379a5](https://github.com/adobe/helix-mediahandler/commit/7b379a54a6e6d879bb2fc324b5c8f7d34ea98d0e))

## [2.0.6](https://github.com/adobe/helix-mediahandler/compare/v2.0.5...v2.0.6) (2023-02-04)


### Bug Fixes

* **deps:** update external fixes ([d90f723](https://github.com/adobe/helix-mediahandler/commit/d90f723d9caedab15a7bf847585ff2bb5cf606f9))

## [2.0.5](https://github.com/adobe/helix-mediahandler/compare/v2.0.4...v2.0.5) (2023-01-31)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v4 ([9519c89](https://github.com/adobe/helix-mediahandler/commit/9519c89023190bb129ed4d0d219840cadaa8d52f))

## [2.0.4](https://github.com/adobe/helix-mediahandler/compare/v2.0.3...v2.0.4) (2023-01-28)


### Bug Fixes

* **deps:** update external fixes ([ae8d760](https://github.com/adobe/helix-mediahandler/commit/ae8d7606c09f14ddf99e8c7ab88a5cdcde97ea7f))

## [2.0.3](https://github.com/adobe/helix-mediahandler/compare/v2.0.2...v2.0.3) (2023-01-28)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v3.6.0 ([c36592f](https://github.com/adobe/helix-mediahandler/commit/c36592fa0155154314ecf0251d2994e72630202a))

## [2.0.2](https://github.com/adobe/helix-mediahandler/compare/v2.0.1...v2.0.2) (2023-01-21)


### Bug Fixes

* **deps:** update external fixes ([d94ed30](https://github.com/adobe/helix-mediahandler/commit/d94ed30792bc2c542e45903c4fc035a9358c7627))

## [2.0.1](https://github.com/adobe/helix-mediahandler/compare/v2.0.0...v2.0.1) (2023-01-12)


### Bug Fixes

* document R2 options ([6bf65bc](https://github.com/adobe/helix-mediahandler/commit/6bf65bc9f6ac95c96d42e51269f0495093d895b2))

# [2.0.0](https://github.com/adobe/helix-mediahandler/compare/v1.2.25...v2.0.0) (2023-01-12)


### Bug Fixes

* do not check environment variables ([#100](https://github.com/adobe/helix-mediahandler/issues/100)) ([8c46747](https://github.com/adobe/helix-mediahandler/commit/8c467479db9402621bee864af1ec09e1720f57e1))


### BREAKING CHANGES

* passing credentials in environment no longer supported

* chore(test): coverage to 100%

* chore: fix badges

## [1.2.25](https://github.com/adobe/helix-mediahandler/compare/v1.2.24...v1.2.25) (2023-01-07)


### Bug Fixes

* **deps:** update external fixes ([#98](https://github.com/adobe/helix-mediahandler/issues/98)) ([1261fb8](https://github.com/adobe/helix-mediahandler/commit/1261fb8786c9ebfd502e8c60c20744549637ac57))

## [1.2.24](https://github.com/adobe/helix-mediahandler/compare/v1.2.23...v1.2.24) (2022-12-31)


### Bug Fixes

* **deps:** update external fixes ([9460975](https://github.com/adobe/helix-mediahandler/commit/9460975e5805f13e931a4fd61466b6e1dc71ec3e))

## [1.2.23](https://github.com/adobe/helix-mediahandler/compare/v1.2.22...v1.2.23) (2022-12-25)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v3.3.1 ([166b959](https://github.com/adobe/helix-mediahandler/commit/166b9596f989667e446a8764e0c2e307d446a66c))

## [1.2.22](https://github.com/adobe/helix-mediahandler/compare/v1.2.21...v1.2.22) (2022-12-24)


### Bug Fixes

* **deps:** update external fixes ([ede2c37](https://github.com/adobe/helix-mediahandler/commit/ede2c37af6c622ecf6870de04939497634772247))

## [1.2.21](https://github.com/adobe/helix-mediahandler/compare/v1.2.20...v1.2.21) (2022-12-17)


### Bug Fixes

* **deps:** update external fixes ([30e9a2b](https://github.com/adobe/helix-mediahandler/commit/30e9a2b8724b0bd2b85b050d77d48bd04dbb3ee9))

## [1.2.20](https://github.com/adobe/helix-mediahandler/compare/v1.2.19...v1.2.20) (2022-12-10)


### Bug Fixes

* **deps:** update external fixes ([2003c47](https://github.com/adobe/helix-mediahandler/commit/2003c47d3adc1bdd82b6507e4acd5fd25dea0288))

## [1.2.19](https://github.com/adobe/helix-mediahandler/compare/v1.2.18...v1.2.19) (2022-12-03)


### Bug Fixes

* **deps:** update external fixes ([24baa64](https://github.com/adobe/helix-mediahandler/commit/24baa64f2670259dfbefcf0c5ccf4e92ba6aa48b))

## [1.2.18](https://github.com/adobe/helix-mediahandler/compare/v1.2.17...v1.2.18) (2022-11-26)


### Bug Fixes

* **deps:** update external fixes ([4945b30](https://github.com/adobe/helix-mediahandler/commit/4945b3038be21ce30f77f5818fa4a37597270804))

## [1.2.17](https://github.com/adobe/helix-mediahandler/compare/v1.2.16...v1.2.17) (2022-11-19)


### Bug Fixes

* **deps:** update external fixes ([5132d75](https://github.com/adobe/helix-mediahandler/commit/5132d75388984356340360763b6c6674258ce5c0))

## [1.2.16](https://github.com/adobe/helix-mediahandler/compare/v1.2.15...v1.2.16) (2022-11-12)


### Bug Fixes

* **deps:** update external fixes ([e49d3df](https://github.com/adobe/helix-mediahandler/commit/e49d3dffd76e2308e6e0cd3eb2181afd6d1c54d4))

## [1.2.15](https://github.com/adobe/helix-mediahandler/compare/v1.2.14...v1.2.15) (2022-11-05)


### Bug Fixes

* **deps:** update external fixes ([bf1b7c6](https://github.com/adobe/helix-mediahandler/commit/bf1b7c6f4542ff711ae8bad4b746bf31d1104664))

## [1.2.14](https://github.com/adobe/helix-mediahandler/compare/v1.2.13...v1.2.14) (2022-10-29)


### Bug Fixes

* **deps:** update external fixes ([df50d6e](https://github.com/adobe/helix-mediahandler/commit/df50d6ed0dc29e961fa1de53622b4e6bd08893c4))

## [1.2.13](https://github.com/adobe/helix-mediahandler/compare/v1.2.12...v1.2.13) (2022-10-26)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v3.3.0 ([9ade3ff](https://github.com/adobe/helix-mediahandler/commit/9ade3ff9380b5657d39e4501ea1f46464588b7ec))

## [1.2.12](https://github.com/adobe/helix-mediahandler/compare/v1.2.11...v1.2.12) (2022-10-22)


### Bug Fixes

* **deps:** update external fixes ([dedbce0](https://github.com/adobe/helix-mediahandler/commit/dedbce06d3f24fb565d1d32f064158cb3bd51a32))

## [1.2.11](https://github.com/adobe/helix-mediahandler/compare/v1.2.10...v1.2.11) (2022-10-15)


### Bug Fixes

* **deps:** update external fixes ([fbb5508](https://github.com/adobe/helix-mediahandler/commit/fbb5508dd5170ac82ea8456e208ef6040396a71e))

## [1.2.10](https://github.com/adobe/helix-mediahandler/compare/v1.2.9...v1.2.10) (2022-10-14)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v3.2.1 ([83d578c](https://github.com/adobe/helix-mediahandler/commit/83d578c4e58c6294c2fce396322df6222733624a))

## [1.2.9](https://github.com/adobe/helix-mediahandler/compare/v1.2.8...v1.2.9) (2022-10-13)


### Bug Fixes

* **deps:** update dependency @adobe/fetch to v3.2.0 ([#76](https://github.com/adobe/helix-mediahandler/issues/76)) ([cbaab12](https://github.com/adobe/helix-mediahandler/commit/cbaab1229ebe6310d4d9aec65ac3420032380314))

## [1.2.8](https://github.com/adobe/helix-mediahandler/compare/v1.2.7...v1.2.8) (2022-10-08)


### Bug Fixes

* **deps:** update external fixes ([3577c74](https://github.com/adobe/helix-mediahandler/commit/3577c7482e402d15db7e9255fb89123a395fa7d7))

## [1.2.7](https://github.com/adobe/helix-mediahandler/compare/v1.2.6...v1.2.7) (2022-10-06)


### Bug Fixes

* better content-type detection ([#74](https://github.com/adobe/helix-mediahandler/issues/74)) ([daa01e4](https://github.com/adobe/helix-mediahandler/commit/daa01e43bf1426ead942d394572bbc8480e7855e)), closes [#17](https://github.com/adobe/helix-mediahandler/issues/17)

## [1.2.6](https://github.com/adobe/helix-mediahandler/compare/v1.2.5...v1.2.6) (2022-10-01)


### Bug Fixes

* **deps:** update external fixes ([877de09](https://github.com/adobe/helix-mediahandler/commit/877de092309f6391c377ec665352e693f0e3ae48))

## [1.2.5](https://github.com/adobe/helix-mediahandler/compare/v1.2.4...v1.2.5) (2022-09-24)


### Bug Fixes

* **deps:** update external fixes ([02d6b72](https://github.com/adobe/helix-mediahandler/commit/02d6b72fb52a558249f05eefbb7d79040fdcf11e))

## [1.2.4](https://github.com/adobe/helix-mediahandler/compare/v1.2.3...v1.2.4) (2022-09-23)


### Bug Fixes

* @adobe/helix-fetch -> @adobe/fetch ([1a35040](https://github.com/adobe/helix-mediahandler/commit/1a35040f13fece9ab3ac8eed75c4fc6ffdc874e1))

## [1.2.3](https://github.com/adobe/helix-mediahandler/compare/v1.2.2...v1.2.3) (2022-09-17)


### Bug Fixes

* **deps:** update external fixes ([d74a30c](https://github.com/adobe/helix-mediahandler/commit/d74a30c97e16ce6894c86f298015542286e94385))

## [1.2.2](https://github.com/adobe/helix-mediahandler/compare/v1.2.1...v1.2.2) (2022-09-11)


### Bug Fixes

* improve resilience of s3 write ops ([c21ac95](https://github.com/adobe/helix-mediahandler/commit/c21ac9543824084dc14dd41277b28086756e2cb6))

## [1.2.1](https://github.com/adobe/helix-mediahandler/compare/v1.2.0...v1.2.1) (2022-09-10)


### Bug Fixes

* **deps:** update external fixes ([c6d747a](https://github.com/adobe/helix-mediahandler/commit/c6d747aeb3bf71321e80bd4f5b0faca25bc2c042))

# [1.2.0](https://github.com/adobe/helix-mediahandler/compare/v1.1.2...v1.2.0) (2022-09-05)


### Features

* allow to disable R2 client ([#67](https://github.com/adobe/helix-mediahandler/issues/67)) ([81076dd](https://github.com/adobe/helix-mediahandler/commit/81076dd4f82c0eee91d683d07978e47b420585b0))

## [1.1.2](https://github.com/adobe/helix-mediahandler/compare/v1.1.1...v1.1.2) (2022-09-02)


### Bug Fixes

* pre-reading first 8kb ([76e3077](https://github.com/adobe/helix-mediahandler/commit/76e30775a0dcfa163f222b752479f424021d470f))

## [1.1.1](https://github.com/adobe/helix-mediahandler/compare/v1.1.0...v1.1.1) (2022-09-01)


### Bug Fixes

* trigger release of reverted r2 sync ([dd6c933](https://github.com/adobe/helix-mediahandler/commit/dd6c93390e7f43f6d658c96c6bf75343a94b5541))

# [1.1.0](https://github.com/adobe/helix-mediahandler/compare/v1.0.42...v1.1.0) (2022-08-30)


### Features

* R2 mirror ([83cf611](https://github.com/adobe/helix-mediahandler/commit/83cf611966c8abea890e7cefaf2b94459624ba98))

## [1.0.42](https://github.com/adobe/helix-mediahandler/compare/v1.0.41...v1.0.42) (2022-08-27)


### Bug Fixes

* **deps:** update external fixes ([1559b52](https://github.com/adobe/helix-mediahandler/commit/1559b52c3087c198de92b9fea190f1fbd45c6232))

## [1.0.41](https://github.com/adobe/helix-mediahandler/compare/v1.0.40...v1.0.41) (2022-08-20)


### Bug Fixes

* **deps:** update external fixes ([39ed809](https://github.com/adobe/helix-mediahandler/commit/39ed809ff437512d53ea3beb66c7e44783650966))

## [1.0.40](https://github.com/adobe/helix-mediahandler/compare/v1.0.39...v1.0.40) (2022-08-13)


### Bug Fixes

* **deps:** update external fixes to v3.145.0 ([95a95cb](https://github.com/adobe/helix-mediahandler/commit/95a95cbd676bbc5184a74a67bc62378c0ad38675))

## [1.0.39](https://github.com/adobe/helix-mediahandler/compare/v1.0.38...v1.0.39) (2022-08-07)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.1.2 ([ad8dfe5](https://github.com/adobe/helix-mediahandler/commit/ad8dfe5bf881a37b140be95547daa67ec7d51065))

## [1.0.38](https://github.com/adobe/helix-mediahandler/compare/v1.0.37...v1.0.38) (2022-08-07)


### Bug Fixes

* **deps:** update external fixes to v3.142.0 ([#58](https://github.com/adobe/helix-mediahandler/issues/58)) ([99d8e4d](https://github.com/adobe/helix-mediahandler/commit/99d8e4dfaa05e3c6ac920e060f90325691e367b7))

## [1.0.37](https://github.com/adobe/helix-mediahandler/compare/v1.0.36...v1.0.37) (2022-08-02)


### Bug Fixes

* **deps:** update external fixes ([#57](https://github.com/adobe/helix-mediahandler/issues/57)) ([7608125](https://github.com/adobe/helix-mediahandler/commit/7608125140a4398b18d5eff47e9deffcfbb87a71))

## [1.0.36](https://github.com/adobe/helix-mediahandler/compare/v1.0.35...v1.0.36) (2022-07-23)


### Bug Fixes

* **deps:** update external fixes ([9e25456](https://github.com/adobe/helix-mediahandler/commit/9e254568420b9a859dbab6d0d56a864066cd4ad5))

## [1.0.35](https://github.com/adobe/helix-mediahandler/compare/v1.0.34...v1.0.35) (2022-07-16)


### Bug Fixes

* **deps:** update external fixes ([e04a0da](https://github.com/adobe/helix-mediahandler/commit/e04a0da8e9ca360eb8da22bc7a189b76c0cd7b07))

## [1.0.34](https://github.com/adobe/helix-mediahandler/compare/v1.0.33...v1.0.34) (2022-07-02)


### Bug Fixes

* **deps:** update external fixes ([#52](https://github.com/adobe/helix-mediahandler/issues/52)) ([53b4312](https://github.com/adobe/helix-mediahandler/commit/53b431283d7c6b928cf6b448e96d33e77e6a2748))

## [1.0.33](https://github.com/adobe/helix-mediahandler/compare/v1.0.32...v1.0.33) (2022-06-29)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.1.1 ([#51](https://github.com/adobe/helix-mediahandler/issues/51)) ([281962d](https://github.com/adobe/helix-mediahandler/commit/281962df2cd3c5e291ea5c50b01fbcee499aac20))

## [1.0.32](https://github.com/adobe/helix-mediahandler/compare/v1.0.31...v1.0.32) (2022-06-28)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.1.0 ([3e7b301](https://github.com/adobe/helix-mediahandler/commit/3e7b301442cc7920e08564d4f88bb3c52cc3ea76))

## [1.0.31](https://github.com/adobe/helix-mediahandler/compare/v1.0.30...v1.0.31) (2022-06-25)


### Bug Fixes

* **deps:** update external fixes ([0020643](https://github.com/adobe/helix-mediahandler/commit/0020643d1d502f1ef7d60ae6f09f7ed1ae3d73eb))

## [1.0.30](https://github.com/adobe/helix-mediahandler/compare/v1.0.29...v1.0.30) (2022-06-16)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.11 ([2418a4d](https://github.com/adobe/helix-mediahandler/commit/2418a4de763d6f66bb7faea452956f08b1718b65))

## [1.0.29](https://github.com/adobe/helix-mediahandler/compare/v1.0.28...v1.0.29) (2022-06-16)


### Bug Fixes

* use hlx.page instead of hlx3.page ([#47](https://github.com/adobe/helix-mediahandler/issues/47)) ([c0e2fe9](https://github.com/adobe/helix-mediahandler/commit/c0e2fe96a64e86073fdfa0a997db33903b87fdd5)), closes [#45](https://github.com/adobe/helix-mediahandler/issues/45)

## [1.0.28](https://github.com/adobe/helix-mediahandler/compare/v1.0.27...v1.0.28) (2022-06-11)


### Bug Fixes

* **deps:** update external fixes ([3f77be7](https://github.com/adobe/helix-mediahandler/commit/3f77be74f417955d6c365756b23e7b526e02cc80))

## [1.0.27](https://github.com/adobe/helix-mediahandler/compare/v1.0.26...v1.0.27) (2022-05-28)


### Bug Fixes

* **deps:** update external fixes ([#42](https://github.com/adobe/helix-mediahandler/issues/42)) ([24c1532](https://github.com/adobe/helix-mediahandler/commit/24c1532d175946113d7c523229be0a5574283eff))

## [1.0.26](https://github.com/adobe/helix-mediahandler/compare/v1.0.25...v1.0.26) (2022-05-21)


### Bug Fixes

* **deps:** update external fixes ([b878bef](https://github.com/adobe/helix-mediahandler/commit/b878befcc604fbec5213d0760824733588055784))

## [1.0.25](https://github.com/adobe/helix-mediahandler/compare/v1.0.24...v1.0.25) (2022-05-14)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.10 ([1229b81](https://github.com/adobe/helix-mediahandler/commit/1229b81d40478f61702dc9505e9124737b789c7c))

## [1.0.24](https://github.com/adobe/helix-mediahandler/compare/v1.0.23...v1.0.24) (2022-05-14)


### Bug Fixes

* **deps:** update external fixes ([#39](https://github.com/adobe/helix-mediahandler/issues/39)) ([f1cf769](https://github.com/adobe/helix-mediahandler/commit/f1cf769e3e47aa7da68e06d2ea007ad6df8627d2))

## [1.0.23](https://github.com/adobe/helix-mediahandler/compare/v1.0.22...v1.0.23) (2022-05-14)


### Bug Fixes

* generate correct dimensions fragment ([28c48de](https://github.com/adobe/helix-mediahandler/commit/28c48de9dc7b96896f61f22bc9616119101bb1fc)), closes [#38](https://github.com/adobe/helix-mediahandler/issues/38)

## [1.0.22](https://github.com/adobe/helix-mediahandler/compare/v1.0.21...v1.0.22) (2022-05-07)


### Bug Fixes

* **deps:** update external fixes ([c5a208c](https://github.com/adobe/helix-mediahandler/commit/c5a208c1cdd027dbefbe3c6a7df8ec98161e8e6a))

## [1.0.21](https://github.com/adobe/helix-mediahandler/compare/v1.0.20...v1.0.21) (2022-04-30)


### Bug Fixes

* **deps:** update external fixes ([b675eb7](https://github.com/adobe/helix-mediahandler/commit/b675eb7fa97636bc304ecf1e242011a93bc0c7b2))

## [1.0.20](https://github.com/adobe/helix-mediahandler/compare/v1.0.19...v1.0.20) (2022-04-23)


### Bug Fixes

* **deps:** update external fixes ([ec4360f](https://github.com/adobe/helix-mediahandler/commit/ec4360f1c8f388bbd6c1d7d74641c445f89e3a43))

## [1.0.19](https://github.com/adobe/helix-mediahandler/compare/v1.0.18...v1.0.19) (2022-04-16)


### Bug Fixes

* **deps:** update external fixes ([70d949b](https://github.com/adobe/helix-mediahandler/commit/70d949b3169afcb1140352bee3506385d629895b))

## [1.0.18](https://github.com/adobe/helix-mediahandler/compare/v1.0.17...v1.0.18) (2022-04-10)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.9 ([ee61d09](https://github.com/adobe/helix-mediahandler/commit/ee61d097145d659bd92fcdcff21a58e675be6bee))

## [1.0.17](https://github.com/adobe/helix-mediahandler/compare/v1.0.16...v1.0.17) (2022-04-09)


### Bug Fixes

* **deps:** update external fixes ([8e37a2b](https://github.com/adobe/helix-mediahandler/commit/8e37a2b358b0f74329de4b56f8b720293471aa71))

## [1.0.16](https://github.com/adobe/helix-mediahandler/compare/v1.0.15...v1.0.16) (2022-04-02)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.8 ([e4f4f4f](https://github.com/adobe/helix-mediahandler/commit/e4f4f4f5f588943d467863d9ff1b0e977ea4cc12))

## [1.0.15](https://github.com/adobe/helix-mediahandler/compare/v1.0.14...v1.0.15) (2022-04-02)


### Bug Fixes

* **deps:** update external fixes to v3.58.0 ([a3f3026](https://github.com/adobe/helix-mediahandler/commit/a3f302620f634b04af2eef0e65f6c098035ab911))

## [1.0.14](https://github.com/adobe/helix-mediahandler/compare/v1.0.13...v1.0.14) (2022-03-26)


### Bug Fixes

* **deps:** update external fixes ([8b4320a](https://github.com/adobe/helix-mediahandler/commit/8b4320aec34ed05623162d2fb1ef9eee4dd4043c))

## [1.0.13](https://github.com/adobe/helix-mediahandler/compare/v1.0.12...v1.0.13) (2022-03-20)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.7 ([b08c072](https://github.com/adobe/helix-mediahandler/commit/b08c072fd720f2d4425a598024b3c42c85afc4c4))

## [1.0.12](https://github.com/adobe/helix-mediahandler/compare/v1.0.11...v1.0.12) (2022-03-19)


### Bug Fixes

* **deps:** update external fixes ([bf5ae34](https://github.com/adobe/helix-mediahandler/commit/bf5ae34a22f81ec882dcdb0a38c2e5297d1809ad))

## [1.0.11](https://github.com/adobe/helix-mediahandler/compare/v1.0.10...v1.0.11) (2022-03-12)


### Bug Fixes

* **deps:** update external fixes ([#23](https://github.com/adobe/helix-mediahandler/issues/23)) ([67f2f94](https://github.com/adobe/helix-mediahandler/commit/67f2f94f51f5f79a8976487b30eb62007a9fa1ab))

## [1.0.10](https://github.com/adobe/helix-mediahandler/compare/v1.0.9...v1.0.10) (2022-02-28)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.6 ([#20](https://github.com/adobe/helix-mediahandler/issues/20)) ([f96414c](https://github.com/adobe/helix-mediahandler/commit/f96414cececc67a1e6be7a7ad19e3a2e53cbd67d))

## [1.0.9](https://github.com/adobe/helix-mediahandler/compare/v1.0.8...v1.0.9) (2022-02-26)


### Bug Fixes

* **deps:** update external fixes ([9c7c155](https://github.com/adobe/helix-mediahandler/commit/9c7c155c18456eb99fbd2dbccfc64405691ad79b))

## [1.0.8](https://github.com/adobe/helix-mediahandler/compare/v1.0.7...v1.0.8) (2022-02-19)


### Bug Fixes

* **deps:** update external fixes ([9a0e366](https://github.com/adobe/helix-mediahandler/commit/9a0e366bf047150fd32df1a0f9e3466da8d8c7f5))

## [1.0.7](https://github.com/adobe/helix-mediahandler/compare/v1.0.6...v1.0.7) (2022-02-14)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.5 ([c7384b2](https://github.com/adobe/helix-mediahandler/commit/c7384b20b4ca5a64bef1c012911a060c336c230c))

## [1.0.6](https://github.com/adobe/helix-mediahandler/compare/v1.0.5...v1.0.6) (2022-02-12)


### Bug Fixes

* **deps:** update external fixes ([6e7605d](https://github.com/adobe/helix-mediahandler/commit/6e7605d4fad1d656a1be19cd81cce078d280f6a0))

## [1.0.5](https://github.com/adobe/helix-mediahandler/compare/v1.0.4...v1.0.5) (2022-02-04)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.3 ([b9088ac](https://github.com/adobe/helix-mediahandler/commit/b9088ac5fb95c13f8101f08a5e060f0fb16373d8))

## [1.0.4](https://github.com/adobe/helix-mediahandler/compare/v1.0.3...v1.0.4) (2022-02-03)


### Bug Fixes

* **deps:** update dependency @adobe/helix-fetch to v3.0.2 ([a115e1f](https://github.com/adobe/helix-mediahandler/commit/a115e1f30dfceb8e720cd86b63fa812361d8a26b))

## [1.0.3](https://github.com/adobe/helix-mediahandler/compare/v1.0.2...v1.0.3) (2022-01-29)


### Bug Fixes

* **deps:** update external fixes ([c17ebde](https://github.com/adobe/helix-mediahandler/commit/c17ebde233a559163a6a04da6189d4decb54a56c))

## [1.0.2](https://github.com/adobe/helix-mediahandler/compare/v1.0.1...v1.0.2) (2022-01-22)


### Bug Fixes

* **deps:** update external fixes ([a9ac5a4](https://github.com/adobe/helix-mediahandler/commit/a9ac5a4f9bbb4acb6c47c25323b36d0616238a3f))

## [1.0.1](https://github.com/adobe/helix-mediahandler/compare/v1.0.0...v1.0.1) (2022-01-15)


### Bug Fixes

* **deps:** update external fixes ([ab382d5](https://github.com/adobe/helix-mediahandler/commit/ab382d57b00e049823728b5d557beb26064fc8e6))

# 1.0.0 (2022-01-11)


### Bug Fixes

* add extension and fragement to media uri ([#177](https://github.com/adobe/helix-mediahandler/issues/177)) ([48d31d6](https://github.com/adobe/helix-mediahandler/commit/48d31d6827b7f271ee2914572a16297caa7b4d19))
* **blob:** small images produce NPE ([4b68076](https://github.com/adobe/helix-mediahandler/commit/4b68076576c5814f9ee74a069d63e7326525e014)), closes [#105](https://github.com/adobe/helix-mediahandler/issues/105)
* **deps:** update external fixes ([#172](https://github.com/adobe/helix-mediahandler/issues/172)) ([a3d8247](https://github.com/adobe/helix-mediahandler/commit/a3d82478f6363531a2ae4608b1d4535ed7e12870))
* detect dimensions when creating resource ([#170](https://github.com/adobe/helix-mediahandler/issues/170)) ([fc04cdb](https://github.com/adobe/helix-mediahandler/commit/fc04cdb6bdd589ce4348ba23caf172d6c8451410))
* don't include type in meta ([#171](https://github.com/adobe/helix-mediahandler/issues/171)) ([6bb9b95](https://github.com/adobe/helix-mediahandler/commit/6bb9b95484aa3572c422baec43e5c02d9927f96a))
* handle stream errors correctly ([#191](https://github.com/adobe/helix-mediahandler/issues/191)) ([fa5e058](https://github.com/adobe/helix-mediahandler/commit/fa5e058d1910b17961d49f6c1b19efef9e9c00d8))
* **hash:** use better hashing ([f424fc5](https://github.com/adobe/helix-mediahandler/commit/f424fc54a414c8d68e41db51b93623193b833f39))
* **md:** remove markdown related utils ([#87](https://github.com/adobe/helix-mediahandler/issues/87)) ([0dfde02](https://github.com/adobe/helix-mediahandler/commit/0dfde022bf0cfb47f817858ce189f7a0d9720367))
* use hlx3.page instead of live ([#176](https://github.com/adobe/helix-mediahandler/issues/176)) ([5213d9c](https://github.com/adobe/helix-mediahandler/commit/5213d9ce8da094ba202d8657ccf9763c0b5fcfc2)), closes [#175](https://github.com/adobe/helix-mediahandler/issues/175)


### Features

* **blob:** add methods to upload blob ([#4](https://github.com/adobe/helix-mediahandler/issues/4)) ([a808d7c](https://github.com/adobe/helix-mediahandler/commit/a808d7c64258e73911d6ee954d78276e287ce2d6))
* compute image dimensions and store in metadata ([#169](https://github.com/adobe/helix-mediahandler/issues/169)) ([e4317b5](https://github.com/adobe/helix-mediahandler/commit/e4317b50d71165cc4f5cf7db58e05bd64cf077a7)), closes [#167](https://github.com/adobe/helix-mediahandler/issues/167)
* image dimension limit for QR decoding ([f1423f7](https://github.com/adobe/helix-mediahandler/commit/f1423f7260f80b7951e9c69a95ee71b681e3ab22)), closes [#17](https://github.com/adobe/helix-mediahandler/issues/17)
* implement media bus support ([825aeda](https://github.com/adobe/helix-mediahandler/commit/825aeda3d2695be35b2b6802186227f0d980c4b1)), closes [#163](https://github.com/adobe/helix-mediahandler/issues/163)
* **md:** add common helpers ([#56](https://github.com/adobe/helix-mediahandler/issues/56)) ([5919d20](https://github.com/adobe/helix-mediahandler/commit/5919d203954f18a9a06d8e63be8801c621dc820e))
* **md:** make tables more robust ([#58](https://github.com/adobe/helix-mediahandler/issues/58)) ([58d25bf](https://github.com/adobe/helix-mediahandler/commit/58d25bf56ed37f333eb2531932e870b73de25d1f))
* **md:** make tables more robust ([#59](https://github.com/adobe/helix-mediahandler/issues/59)) ([6852ea5](https://github.com/adobe/helix-mediahandler/commit/6852ea55fcdc1c9508567a8b8cfbccf56cbe7db7))
* use ESM ([15be4e4](https://github.com/adobe/helix-mediahandler/commit/15be4e443060bc6424df1c6d2e712c69b8f35540))


### BREAKING CHANGES

* only esm supported
* **hash:** the API and interfaces changed

- blob.sha1 was removed
- blob.hash and blob.uri now contain the 8k hash
- blob.hashV0 and blob.uriV0 contains the 1k hash
- QR code support was removed
- blob.meta contains the blob-agent and the hash alg (=8k)
- BlobHandler.process() was removed
- BlobHandler.needsProcess() was removed
- users can provide any blob.meta. but it's only written when creating the blob
- new method: BlobHandler.fetchMeta()
- backward compatibility: if a blob is not found using the 8k hash, it tries to fetch it via the 1k hash this should reduce the amount of new blobs generated due to word2md generation (only if legacyCheck options is enabled)
* **md:** the markdown related utils were moved to
                 @adobe/helix-markdown-support
