# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [0.10.6](https://github.com/BlackGlory/geyser-js/compare/v0.10.5...v0.10.6) (2026-11-26)

### [0.10.5](https://github.com/BlackGlory/geyser-js/compare/v0.10.4...v0.10.5) (2026-09-20)


### Features

* add `IGeyserClientOptions.basicAuth` ([bc1692a](https://github.com/BlackGlory/geyser-js/commit/bc1692a0e66de1b62f9cdf7f23f201860acfd0e7))

### [0.10.4](https://github.com/BlackGlory/geyser-js/compare/v0.10.3...v0.10.4) (2026-05-24)

### [0.10.3](https://github.com/BlackGlory/geyser-js/compare/v0.10.2...v0.10.3) (2026-05-24)


### Features

* add support for `IGeyserClientRequestOptions` ([166b41e](https://github.com/BlackGlory/geyser-js/commit/166b41e66105a51dd645ba73bc09cf24bbae0040))

### [0.10.2](https://github.com/BlackGlory/geyser-js/compare/v0.10.1...v0.10.2) (2026-02-12)


### Bug Fixes

* **reset-rate-limiter:** call `client.resetRateLimiter` ([8bc913e](https://github.com/BlackGlory/geyser-js/commit/8bc913e3f89e4e39a4e11710bc4d1eae544ef70b))

### [0.10.1](https://github.com/BlackGlory/geyser-js/compare/v0.10.0...v0.10.1) (2025-07-22)


### Features

* make the timeout apply to connect and reconnect ([9ec0029](https://github.com/BlackGlory/geyser-js/commit/9ec00295675dff8ae66d641539ab0e56165e297c))

## [0.10.0](https://github.com/BlackGlory/geyser-js/compare/v0.9.1...v0.10.0) (2025-05-29)


### ⚠ BREAKING CHANGES

* Replaced `timeout: number` with `signal: AbortSignal`
* Node.js v16 => Node.js v22

### Features

* replace `timeout: number` with `signal: AbortSignal` ([f8e4ebe](https://github.com/BlackGlory/geyser-js/commit/f8e4ebe01b9838b402b8af95f81b1c5c38dc1f09))


* upgrade dependencies ([3d590c0](https://github.com/BlackGlory/geyser-js/commit/3d590c071ecf2b357256b7ccc71b8b3e6f9e5a8d))

### [0.9.1](https://github.com/BlackGlory/geyser-js/compare/v0.9.0...v0.9.1) (2023-06-11)


### Bug Fixes

* export src ([45b8c42](https://github.com/BlackGlory/geyser-js/commit/45b8c4266b114f4200c1530a25dc0ba1a3b1b56a))

## [0.9.0](https://github.com/BlackGlory/geyser-js/compare/v0.8.1...v0.9.0) (2023-04-04)


### ⚠ BREAKING CHANGES

* It requires Geyser^0.5.0

### Features

* upgrade to Geyser^0.5.0 ([a896da3](https://github.com/BlackGlory/geyser-js/commit/a896da3b23024de46a1434a67aec32c580742552))

### [0.8.1](https://github.com/BlackGlory/geyser-js/compare/v0.8.0...v0.8.1) (2023-03-28)

## [0.8.0](https://github.com/BlackGlory/geyser-js/compare/v0.7.1...v0.8.0) (2023-03-11)


### ⚠ BREAKING CHANGES

* It requires Geyser^4.0.0

### Features

* upgrade to Geyser^4.0.0 ([9b35568](https://github.com/BlackGlory/geyser-js/commit/9b35568bf1e31912439252537d742531c20324df))

### [0.7.1](https://github.com/BlackGlory/geyser-js/compare/v0.7.0...v0.7.1) (2023-01-30)


### Bug Fixes

* build ([0e9f890](https://github.com/BlackGlory/geyser-js/commit/0e9f89091ca4b118fc4a4a082d4b1fe847c6ddc2))

## [0.7.0](https://github.com/BlackGlory/geyser-js/compare/v0.6.3...v0.7.0) (2023-01-29)


### ⚠ BREAKING CHANGES

* - CommonJS => ESM.
- The minimal version of Node.js is 16.
- It requires Geyser^0.3.0.

### Features

* upgrade ([5e1628c](https://github.com/BlackGlory/geyser-js/commit/5e1628c45c7f6f900f7c8a5efbe5da21b1ac1615))

### [0.6.3](https://github.com/BlackGlory/geyser-js/compare/v0.6.2...v0.6.3) (2022-10-31)

### [0.6.2](https://github.com/BlackGlory/geyser-js/compare/v0.6.1...v0.6.2) (2022-10-23)


### Bug Fixes

* replace `pathname` with `appendPathname` ([a873e81](https://github.com/BlackGlory/geyser-js/commit/a873e812ad3692aa8c6778f908eef438ab6ccf06))

### [0.6.1](https://github.com/BlackGlory/geyser-js/compare/v0.6.0...v0.6.1) (2022-10-21)


### Bug Fixes

* dependencies ([90a46f8](https://github.com/BlackGlory/geyser-js/commit/90a46f811c8154861c05f3fe2cfa782a3309fddd))

## [0.6.0](https://github.com/BlackGlory/geyser-js/compare/v0.5.5...v0.6.0) (2022-10-21)


### ⚠ BREAKING CHANGES

* Removed `HTTPClientError`, `HTTPError`, `AbortError`

* remove `HTTPClientError`, `HTTPError`, `AbortError` ([1a39503](https://github.com/BlackGlory/geyser-js/commit/1a39503b9046917aebd77c355b75c7ade122e4e7))

### [0.5.5](https://github.com/BlackGlory/geyser-js/compare/v0.5.4...v0.5.5) (2022-09-30)


### Bug Fixes

* keepalive ([1adaa82](https://github.com/BlackGlory/geyser-js/commit/1adaa82e095c4df91335f3d01c2e5c8773ff4c0b))

### [0.5.4](https://github.com/BlackGlory/geyser-js/compare/v0.5.3...v0.5.4) (2022-09-30)

### [0.5.3](https://github.com/BlackGlory/geyser-js/compare/v0.5.2...v0.5.3) (2022-08-01)

### [0.5.2](https://github.com/BlackGlory/geyser-js/compare/v0.5.1...v0.5.2) (2022-02-10)


### Features

* add Accept-Version to GeyserClient ([eafa4dc](https://github.com/BlackGlory/geyser-js/commit/eafa4dc282a428c829ce030bfb88c41148e8a58c))

### [0.5.1](https://github.com/BlackGlory/geyser-js/compare/v0.5.0...v0.5.1) (2022-02-05)


### Features

* add basic auth support ([b9d53a4](https://github.com/BlackGlory/geyser-js/commit/b9d53a46525ff4b2dd2c37bcb0f82862e44ad190))

## [0.5.0](https://github.com/BlackGlory/geyser-js/compare/v0.4.0...v0.5.0) (2022-02-01)


### ⚠ BREAKING CHANGES

* It requires Geyser 0.2.7

### Features

* add Cycle.resetCycle ([dc9b447](https://github.com/BlackGlory/geyser-js/commit/dc9b44777c92ca7933ff809ad01967b06c916848))

## [0.4.0](https://github.com/BlackGlory/geyser-js/compare/v0.3.1...v0.4.0) (2022-01-17)


### ⚠ BREAKING CHANGES

* requires Geyser 0.2.6

### Features

* add Accept-Version headers ([62065c4](https://github.com/BlackGlory/geyser-js/commit/62065c4e8ec7186bfa06228b8f8c2d43e44a7515))

### [0.3.1](https://github.com/BlackGlory/geyser-js/compare/v0.3.0...v0.3.1) (2021-12-17)

## [0.3.0](https://github.com/BlackGlory/geyser-js/compare/v0.2.7...v0.3.0) (2021-12-16)


### ⚠ BREAKING CHANGES

* - The minimum version is Node.js v16

* upgrade dependencies ([3ca5a14](https://github.com/BlackGlory/geyser-js/commit/3ca5a14c29b337b4d2cc9ff3604e5b19759ecc2b))

### [0.2.7](https://github.com/BlackGlory/geyser-js/compare/v0.2.6...v0.2.7) (2021-10-14)

### [0.2.6](https://github.com/BlackGlory/geyser-js/compare/v0.2.5...v0.2.6) (2021-10-06)

### [0.2.5](https://github.com/BlackGlory/geyser-js/compare/v0.2.4...v0.2.5) (2021-10-06)


### Features

* export AbortError ([3774fd0](https://github.com/BlackGlory/geyser-js/commit/3774fd06aa8efd60f57534fe66c3ab5efc2cb691))

### [0.2.4](https://github.com/BlackGlory/geyser-js/compare/v0.2.3...v0.2.4) (2021-09-18)


### Bug Fixes

* extra-request ([8af13b1](https://github.com/BlackGlory/geyser-js/commit/8af13b11ce53e187f41198d41b592d30874948c1))

### [0.2.3](https://github.com/BlackGlory/geyser-js/compare/v0.2.2...v0.2.3) (2021-09-16)

### [0.2.2](https://github.com/BlackGlory/geyser-js/compare/v0.2.1...v0.2.2) (2021-09-15)


### Features

* add keepalive, timeout ([b81a603](https://github.com/BlackGlory/geyser-js/commit/b81a6032e8a2924640be8b7f0067650c672ba02e))

### [0.2.1](https://github.com/BlackGlory/geyser-js/compare/v0.2.0...v0.2.1) (2021-07-03)

## [0.2.0](https://github.com/BlackGlory/geyser-js/compare/v0.1.2...v0.2.0) (2021-04-28)


### ⚠ BREAKING CHANGES

* rename

* rename ([b00ccbd](https://github.com/BlackGlory/geyser-js/commit/b00ccbd89bfd2351f7917b4f4dcbd22d3e297ccc))

### [0.1.2](https://github.com/BlackGlory/geyser-js/compare/v0.1.1...v0.1.2) (2021-03-20)


### Features

* export HTTPClientError ([501fe56](https://github.com/BlackGlory/geyser-js/commit/501fe56c3db0282c1242f89b416384e8a54a2d3b))

### [0.1.1](https://github.com/BlackGlory/geyser-js/compare/v0.1.0...v0.1.1) (2021-03-19)

## 0.1.0 (2021-03-17)


### Features

* init ([188acda](https://github.com/BlackGlory/geyser-js/commit/188acda72c492337d4708e9cbcc254fb25c451b6))
