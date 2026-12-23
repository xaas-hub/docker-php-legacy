# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.2](https://github.com/xaas-hub/docker-php-legacy/compare/v0.7.1...v0.7.2) (2026-12-23)

### Documentation

* **readme:** correct what the weekly rebuild refreshes ([6fa7d73](https://github.com/xaas-hub/docker-php-legacy/commit/6fa7d73baaef15720854fb6067b1d07775d0b8cc))

## [0.7.1](https://github.com/xaas-hub/docker-php-legacy/compare/v0.7.0...v0.7.1) (2026-12-23)

### Bug Fixes

* constrain redis to the 6.x stable releases from PHP 7.4 on ([ef90923](https://github.com/xaas-hub/docker-php-legacy/commit/ef909233b24836c67932e80925bd92476ed789fb))

## [0.7.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.6.3...v0.7.0) (2026-12-21)

### Features

* add rsync to the image ([dd8696d](https://github.com/xaas-hub/docker-php-legacy/commit/dd8696d72320e320c9f0cc6f22bca4b1adc5e6b2))

## [0.6.3](https://github.com/xaas-hub/docker-php-legacy/compare/v0.6.2...v0.6.3) (2026-12-20)

### Bug Fixes

* **check:** fit the listen queue warning to the pm mode ([0240b39](https://github.com/xaas-hub/docker-php-legacy/commit/0240b395c8f96c58facc189aecace3fdddce05f0))

## [0.6.2](https://github.com/xaas-hub/docker-php-legacy/compare/v0.6.1...v0.6.2) (2026-12-20)

### Bug Fixes

* **check:** tell FPM spawn delay from pool saturation ([081907e](https://github.com/xaas-hub/docker-php-legacy/commit/081907ee2f2b6e1066503da1f757413804f98e5e))

## [0.6.1](https://github.com/xaas-hub/docker-php-legacy/compare/v0.6.0...v0.6.1) (2026-12-19)

### Bug Fixes

* **check:** compare the interned strings buffer with its setting ([59cae84](https://github.com/xaas-hub/docker-php-legacy/commit/59cae84c9c57218171f1ae7bb6bcdba848eed2bc))

### Documentation

* **agents:** limit the no-own-PHP-code rule to PHP itself ([3bb7506](https://github.com/xaas-hub/docker-php-legacy/commit/3bb75067a861bddac7e8d9ea4074d5593814c33e))

## [0.6.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.5.2...v0.6.0) (2026-12-19)

### Features

* add docker-php-check sizing command ([6a7f332](https://github.com/xaas-hub/docker-php-legacy/commit/6a7f3320d8d907597d0d223abad89885c5e092ae))

## [0.5.2](https://github.com/xaas-hub/docker-php-legacy/compare/v0.5.1...v0.5.2) (2026-12-18)

### Bug Fixes

* **php:** pick up the PHP 8.2.37 security fixes ([923e501](https://github.com/xaas-hub/docker-php-legacy/commit/923e501c27ba3286faa895d9b253b6e57bee3507))

## [0.5.1](https://github.com/xaas-hub/docker-php-legacy/compare/v0.5.0...v0.5.1) (2026-11-19)

### Bug Fixes

* **php-5.6:** backport the PHP 8.2.36 security fixes ([d17f389](https://github.com/xaas-hub/docker-php-legacy/commit/d17f389efd1b4983c64162375f67bf965ccf3f92))
* **php:** move 7.0-8.1 to Remi Collet's 8.2.36 backports ([c890d73](https://github.com/xaas-hub/docker-php-legacy/commit/c890d73697be6c39e434ee50b393ebbc804940f9))

## [0.5.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.4.0...v0.5.0) (2026-11-04)

### Features

* add subversion for Composer packages with no dist ([67f70d2](https://github.com/xaas-hub/docker-php-legacy/commit/67f70d230d20a048a251f9615aab9a917fe7eb34))

## [0.4.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.3.0...v0.4.0) (2026-11-03)

### Features

* add PHP 7.0 ([98f23dc](https://github.com/xaas-hub/docker-php-legacy/commit/98f23dc47b46dded8380ba0f32e3f04b8402eb36))

### Bug Fixes

* pick up Remi's latest backports for 7.4, 8.0 and 8.1 ([ac3fe49](https://github.com/xaas-hub/docker-php-legacy/commit/ac3fe491c4ba82bf808423a9dd91f294cf216a4b))
* use the official php2shell fix of Remi's tree on 7.2 and 7.3 ([bef8cc4](https://github.com/xaas-hub/docker-php-legacy/commit/bef8cc4b62d6e9a8c5eb92c023eb73504895bdb2))

### Documentation

* mount the crontab directory for Supercronic ([d155c8a](https://github.com/xaas-hub/docker-php-legacy/commit/d155c8adefb4ea3f4fdb4aa00cb6017795d64c75))

## [0.3.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.2.1...v0.3.0) (2026-10-30)

### Features

* add procps for signalling Supercronic ([3c473e9](https://github.com/xaas-hub/docker-php-legacy/commit/3c473e9fceabb871c3a863a1402a346df596dc58))

## [0.2.1](https://github.com/xaas-hub/docker-php-legacy/compare/v0.2.0...v0.2.1) (2026-10-23)

### Documentation

* **readme:** update the php2shell-patches notes to 41fa62f ([4a39d4d](https://github.com/xaas-hub/docker-php-legacy/commit/4a39d4d560c4805c3110fd619e7b6dce6cd5406b))

## [0.2.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.1.4...v0.2.0) (2026-10-23)

### Features

* add the optional extensions of docker-php, plus mcrypt ([adf8b79](https://github.com/xaas-hub/docker-php-legacy/commit/adf8b79b37c93db299724c5001a20f61fffbd337))

### Bug Fixes

* **php:** turn session upload progress off by default ([e4e2766](https://github.com/xaas-hub/docker-php-legacy/commit/e4e2766ead1c8612580fdb89ea18d4d59f71559b))

## [0.1.4](https://github.com/xaas-hub/docker-php-legacy/compare/v0.1.3...v0.1.4) (2026-10-22)

### Bug Fixes

* publish the images of every branch ([5114b64](https://github.com/xaas-hub/docker-php-legacy/commit/5114b64b9931f85aaf40640634b0eeae4524963f))

## [0.1.3](https://github.com/xaas-hub/docker-php-legacy/compare/v0.1.2...v0.1.3) (2026-10-22)

### Bug Fixes

* **build:** install profile-command 2.1.4 on PHP < 7.2.24 ([f4c302f](https://github.com/xaas-hub/docker-php-legacy/commit/f4c302f729275b91a590ad90936159b5e943e17d))

## [0.1.2](https://github.com/xaas-hub/docker-php-legacy/compare/v0.1.1...v0.1.2) (2026-10-22)

### Bug Fixes

* **php-5.6:** build on arm64 with php-src d6d4f2a ([ef65531](https://github.com/xaas-hub/docker-php-legacy/commit/ef655310bcd6d7d35ac71f40d769d032d002eb12))

## [0.1.1](https://github.com/xaas-hub/docker-php-legacy/compare/v0.1.0...v0.1.1) (2026-10-22)

### Bug Fixes

* **build:** provide libssl1.1 for install-php-extensions on PHP < 8.1 ([174ee0b](https://github.com/xaas-hub/docker-php-legacy/commit/174ee0be63ddb49ae288d396b962973a55e59b46))

## [0.1.0](https://github.com/xaas-hub/docker-php-legacy/compare/v0.0.0...v0.1.0) (2026-10-22)

### Features

* initial release ([bdd5fb6](https://github.com/xaas-hub/docker-php-legacy/commit/bdd5fb6ab0fb564103c0dbcb9f526d25e94f75d6))
