# Changelog

## [1.3.0](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.2.0...v1.3.0) (2026-12-29)


### Features

* report disk reads and writes per process ([#94](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/94)) ([96fc5fe](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/96fc5feff2567fe89305df0920173dede81cce2c))

## [1.2.0](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.11...v1.2.0) (2026-12-29)


### Features

* **metrics:** publish total disk size and percent used ([#91](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/91)) ([5f26896](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/5f26896524969715e19d9ab21c348eb501a91b05))

## [1.1.11](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.10...v1.1.11) (2026-12-07)


### Bug Fixes

* describe an unpublished third-party integration by role ([#87](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/87)) ([dfa551a](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/dfa551ab9bbb83bbe5275ebb84770f814cf684e8))

## [1.1.10](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.9...v1.1.10) (2026-12-07)


### Bug Fixes

* drop events that no pack route consumes ([#85](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/85)) ([98409d9](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/98409d9da31302c7dc3ea3795a4bd68657b760ad))

## [1.1.9](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.8...v1.1.9) (2026-11-23)


### Bug Fixes

* **mlx-metrics:** name process metrics by process and label the model ([#67](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/67)) ([7b14c76](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/7b14c76a54aa0c84fee817658972a405e8624d78))

## [1.1.8](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.7...v1.1.8) (2026-11-10)


### Bug Fixes

* replace private names with role words ([#48](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/48)) ([bbf49d2](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/bbf49d2ae15d573902365481533e800b9905d47a))

## [1.1.7](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.6...v1.1.7) (2026-11-04)


### Bug Fixes

* restore the finite-number drop filter on MacMon samples ([#39](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/39)) ([f53ccd5](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/f53ccd54b63032b16e4ad23244e31e7bb0ed2c60))

## [1.1.6](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.5...v1.1.6) (2026-11-04)


### Bug Fixes

* drop non-finite metric samples with a comparison filter ([#36](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/36)) ([eb7754c](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/eb7754c5e1b20dd57a14c1e015ee48095874bdc2))

## [1.1.5](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.4...v1.1.5) (2026-11-02)


### Bug Fixes

* drop non-finite metric samples instead of writing -1 ([#33](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/33)) ([61a3cd0](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/61a3cd0b2a7131b25d2e0791cea321957ab691a7))

## [1.1.4](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.3...v1.1.4) (2026-10-31)


### Bug Fixes

* stamp source and time on aggregated process metrics ([#31](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/31)) ([410288d](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/410288dc5e0b367a0a97324c151bb9a31dd5b0de))

## [1.1.3](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.2...v1.1.3) (2026-10-31)


### Bug Fixes

* publish listed host metrics and aggregate per-process samples ([#29](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/29)) ([087262e](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/087262ecedcf51528759a34d60d546fc476de560))

## [1.1.2](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.1...v1.1.2) (2026-10-30)


### Bug Fixes

* disable the default route so unmatched events are dropped ([#27](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/27)) ([7e36974](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/7e36974e5daef40eeae3cbe4b2d9428531113d82))

## [1.1.1](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.1.0...v1.1.1) (2026-10-30)


### Bug Fixes

* drop events no route of the pack consumed ([#25](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/25)) ([4155fc1](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/4155fc1bc90616334bc454c7a28800d37eaf8c49))

## [1.1.0](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.0.1...v1.1.0) (2026-10-16)


### Features

* normalize MacMon Prometheus metrics ([#5](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/5)) ([1288e4f](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/1288e4fe64023bc9109741b4589558c52f29d6a8))

## [1.0.1](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/compare/v1.0.0...v1.0.1) (2026-10-13)


### Bug Fixes

* keep every label as a dimension on named metrics ([#3](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/3)) ([baa0334](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/baa0334d2a90ec727860a864a742a419be1046e2))

## 1.0.0 (2026-10-13)


### Features

* add Apple MLX native metrics pack ([#1](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/issues/1)) ([c7c7e53](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/c7c7e539f734de8384e503593db557a314cd0ca8))
* backport incident-repo harness improvements to template e2e ([087a4da](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/087a4daa5700729bfd7f34b4a0b32db44793a48d))
* scaffold Cribl Stream pack template from cc-edge-pack-template ([c623e08](https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/commit/c623e086caa72673404deddb3b4311747f16275e))
