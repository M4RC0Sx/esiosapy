# esiosapy

All notable changes to this project will be documented in this file. See
[Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [3.0.3](https://github.com/M4RC0Sx/esiosapy/compare/v3.0.2...v3.0.3) (2026-12-20)

### Documentation

* credit Marcos Alonso as author ([15a883d](https://github.com/M4RC0Sx/esiosapy/commit/15a883dd75359598ad0cc163aef752e47256d240))

## [3.0.2](https://github.com/M4RC0Sx/esiosapy/compare/v3.0.1...v3.0.2) (2026-02-26)

### Continuous Integration

* docs workflow redispatch ([60ce316](https://github.com/M4RC0Sx/esiosapy/commit/60ce31628bc7d3fa7a954e5f92765b85d82213c3))

## [3.0.1](https://github.com/M4RC0Sx/esiosapy/compare/v3.0.0...v3.0.1) (2026-02-26)

### Continuous Integration

* update gh pages action to avoid duplicate artifacts ([ac0e463](https://github.com/M4RC0Sx/esiosapy/commit/ac0e463363b19ad68c62fe2dbfffc7795af0dc94))

## [3.0.0](https://github.com/M4RC0Sx/esiosapy/compare/v2.2.3...v3.0.0) (2026-02-26)

### ⚠ BREAKING CHANGES

* drop support for Python 3.9

### Features

* improve retry conditions ([d3a2489](https://github.com/M4RC0Sx/esiosapy/commit/d3a2489c7bee099270aee425fdf3404eaf514efd))

### Bug Fixes

* typo on fifteen minutes time trunc ([0cec580](https://github.com/M4RC0Sx/esiosapy/commit/0cec58047372c18e656dcd6b39ac2a018a457f98))

### Documentation

* add conributing guide ([71c81d9](https://github.com/M4RC0Sx/esiosapy/commit/71c81d92ef7214f1bdf0c8eb73cc3b828db54aae))
* add missing properties on pyproject ([ac7b9ce](https://github.com/M4RC0Sx/esiosapy/commit/ac7b9cefc77e4cc1e5019d0ed36ea3b0094ff75a))
* change pip install command in docstrings ([3056655](https://github.com/M4RC0Sx/esiosapy/commit/3056655da14468268ad9935c50ebfa384e62a9f9))
* improve readme ([16d4a3f](https://github.com/M4RC0Sx/esiosapy/commit/16d4a3f9260620a7843b66850449956cabaea782))

### Tests

* add coverage report on tests ([277fa12](https://github.com/M4RC0Sx/esiosapy/commit/277fa1281bc5ce225f81f4bcbdbe4c098ba31897))

### Build System

* drop support for Python 3.9 ([35e1709](https://github.com/M4RC0Sx/esiosapy/commit/35e17093a4f08c044b6f02decba6f0efbb5ffc41))

### Continuous Integration

* add codecov config ([0f31aab](https://github.com/M4RC0Sx/esiosapy/commit/0f31aabdb24bc1a478e816f598ae75e1856c0b8f))
* codecov ci trace ([907b514](https://github.com/M4RC0Sx/esiosapy/commit/907b5144d7e6896e010efc810eb8edcc860bfcd4))
* continue if coveralls is unavailable ([952827b](https://github.com/M4RC0Sx/esiosapy/commit/952827bc3512a828bbf87588f8e229beb18b8f52))
* disable pycov default files ([ca17399](https://github.com/M4RC0Sx/esiosapy/commit/ca173995e32e30e94080ea3b9efccf90395f9c52))
* disable pycov default files ([b9f493e](https://github.com/M4RC0Sx/esiosapy/commit/b9f493ebebb55ae56d349f039afba3efe4e41b3f))
* pytest cov with relative paths to work with codecov ([eebdbba](https://github.com/M4RC0Sx/esiosapy/commit/eebdbba1d83a0329275159b149bd67982d12d733))
* read codecov token ([c50b3cd](https://github.com/M4RC0Sx/esiosapy/commit/c50b3cd047385771a79e11e198f1c7f84a3b32b2))
* switch to coveralls ([8aa5432](https://github.com/M4RC0Sx/esiosapy/commit/8aa5432f4cff12680b1073ad64cc32dd08076d7e))
* upload coverage artifact directly to codecov ([0e1082c](https://github.com/M4RC0Sx/esiosapy/commit/0e1082c509d158901bba5de797e85caf2c8ef409))
* use codecov action v4 ([d8ea1f5](https://github.com/M4RC0Sx/esiosapy/commit/d8ea1f5a5c81d5dc5d10ed3d02ab99279914236f))

## [2.2.3](https://github.com/M4RC0Sx/esiosapy/compare/v2.2.2...v2.2.3) (2026-02-14)

### Continuous Integration

* re-add environment ([c4aaa29](https://github.com/M4RC0Sx/esiosapy/commit/c4aaa29791a669d263a8824392f57caeeef39671))

## [2.2.2](https://github.com/M4RC0Sx/esiosapy/compare/v2.2.1...v2.2.2) (2026-02-14)

### Continuous Integration

* remove pages deploy protection ([ad3612d](https://github.com/M4RC0Sx/esiosapy/commit/ad3612d76238d6a8876ad0b0a1d4c2664f1b0245))

## [2.2.1](https://github.com/M4RC0Sx/esiosapy/compare/v2.2.0...v2.2.1) (2026-02-14)

### Documentation

* set up mkdocs ([903bdc3](https://github.com/M4RC0Sx/esiosapy/commit/903bdc3cf9412f02921ce567f445cbbb948e6539))

## [2.2.0](https://github.com/M4RC0Sx/esiosapy/compare/v2.1.0...v2.2.0) (2026-02-14)

### Features

* add cli and module entrypoint for quick testing ([547ce5b](https://github.com/M4RC0Sx/esiosapy/commit/547ce5bcea81d494505f897b966fb106dd93a0e5))
* add configurable timeout on both clients ([525c6a1](https://github.com/M4RC0Sx/esiosapy/commit/525c6a17a86d4ce8cf35f1747bee9409bf42b65c))
* add default user agent header ([6e0101c](https://github.com/M4RC0Sx/esiosapy/commit/6e0101cefdafbad1df3860c8f5c3450e3ade8fc5))
* add logging and retry logic ([45967c3](https://github.com/M4RC0Sx/esiosapy/commit/45967c345b14a5ff251f6f82828b520ae5716b08))
* allow sync client to be used as a context manager ([79033ac](https://github.com/M4RC0Sx/esiosapy/commit/79033ac28667fe3746c65cc057d7938e5c06a02b))

### Code Refactoring

* remove duplicate code between sync and async ([e4373b8](https://github.com/M4RC0Sx/esiosapy/commit/e4373b849323aa934a2b0a84cb7443fc2e4748fc))

### Tests

* do not look for a specific version on headers tests ([1fcbe76](https://github.com/M4RC0Sx/esiosapy/commit/1fcbe76e266d0e7e45b1f2d1a49aee0a9e5fffa1))
* increase coverage ([1aa4729](https://github.com/M4RC0Sx/esiosapy/commit/1aa47293b84282632daad29e4c6bfac6505b51ac))

### Continuous Integration

* test on every python version matrix ([1767f86](https://github.com/M4RC0Sx/esiosapy/commit/1767f86b5fdfcdf0bdc13f9f2776605c8dd12660))

## [2.1.0](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.5...v2.1.0) (2026-02-12)

### Features

* add async support ([ad92a50](https://github.com/M4RC0Sx/esiosapy/commit/ad92a50eb6af8ec167ff1ec591b920d1a58ab0d9))
* custom exception handling ([e1013b5](https://github.com/M4RC0Sx/esiosapy/commit/e1013b5405fd65b18551ba2fc9cbb74b0a400fd1))
* **request-helper:** add http session to improve performance ([9e1d0d0](https://github.com/M4RC0Sx/esiosapy/commit/9e1d0d0345a569a063db49e27e7c29bc48e151a0))

### Bug Fixes

* **archive:** remove mutable defaults ([105f72a](https://github.com/M4RC0Sx/esiosapy/commit/105f72a76811fc88f7802fbd4ca7863f834a8875))
* pydantic imports and type_checking blocks ([c42cec7](https://github.com/M4RC0Sx/esiosapy/commit/c42cec7fc6745d837c07ad5c779b8fac0f18dd6e))
* **utils:** add module export to init file ([9ceb224](https://github.com/M4RC0Sx/esiosapy/commit/9ceb2244516862fdb924aebf02a0c7d75cd5c7fc))

### Miscellaneous Chores

* install bs4 as dev dep ([de8965e](https://github.com/M4RC0Sx/esiosapy/commit/de8965e400cb0cb915c7f010d0e2d47705535c21))
* remove bs4 type ignore ([01cbafc](https://github.com/M4RC0Sx/esiosapy/commit/01cbafc4a7cdebb41029d675aa06735b2f6414b9))

### Tests

* increase coverage to 88% ([752365a](https://github.com/M4RC0Sx/esiosapy/commit/752365ab991d02518b8d0239abad889c56bee0e4))
* increase coverage to 88% ([5153e31](https://github.com/M4RC0Sx/esiosapy/commit/5153e31f99691f8c7aae479ef19d11d7979e85ed))
* install httpx as test dep ([4ec8b49](https://github.com/M4RC0Sx/esiosapy/commit/4ec8b49028c611b2b9e608badc27dc9feb49ccb2))

## [2.0.5](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.4...v2.0.5) (2026-02-10)

### Miscellaneous Chores

* use python 3.9 type hints ([05cead4](https://github.com/M4RC0Sx/esiosapy/commit/05cead45924abaf252ab72bee3e825e456e3c0a8))

## [2.0.4](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.3...v2.0.4) (2026-02-10)

### Miscellaneous Chores

* dummy commit to trigger release ([2903dbf](https://github.com/M4RC0Sx/esiosapy/commit/2903dbf25459d1f6fd6939da06b7ecf8f8eaa63d))

## [2.0.3](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.2...v2.0.3) (2026-02-10)

### Miscellaneous Chores

* undo failed regex version [skip-ci] ([8593812](https://github.com/M4RC0Sx/esiosapy/commit/8593812e1a69023989ea88d95132002568060b4d))

## [2.0.2](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.1...v2.0.2) (2026-02-10)

### Continuous Integration

* fix version regex ([1ab401f](https://github.com/M4RC0Sx/esiosapy/commit/1ab401f81b0237e8bff3ee8d02463cd4d5f01756))

## [2.0.1](https://github.com/M4RC0Sx/esiosapy/compare/v2.0.0...v2.0.1) (2026-02-10)

### Continuous Integration

* fix release stuff ([5b3dd30](https://github.com/M4RC0Sx/esiosapy/commit/5b3dd3039215b9262d62eb141455047e076c939a))

## [2.0.0](https://github.com/M4RC0Sx/esiosapy/compare/v1.0.4...v2.0.0) (2026-02-10)

### ⚠ BREAKING CHANGES

* remove support for Python 3.8 and migrate to uv

### Miscellaneous Chores

* typing stuff ([a559993](https://github.com/M4RC0Sx/esiosapy/commit/a55999341228f10e7d3e743d95ca9bc0b9a86b5f))

### Code Refactoring

* update files to fit new ruff rules ([0d940b8](https://github.com/M4RC0Sx/esiosapy/commit/0d940b86210c67f1e13f74f2d09e21bb5ff91f50))

### Build System

* remove support for Python 3.8 and migrate to uv ([04062ee](https://github.com/M4RC0Sx/esiosapy/commit/04062eefb06cd91a3df4f28706f435e624f07fb5))

### Continuous Integration

* change pipelines to use uv ([03c2eb1](https://github.com/M4RC0Sx/esiosapy/commit/03c2eb1cd666e1d75a170af31752cfc9f4e1053a))
* improve sr config ([b3d0dd5](https://github.com/M4RC0Sx/esiosapy/commit/b3d0dd5e119442a8e92ba2c0bd29a9788848ccc7))

## [1.0.4](https://github.com/M4RC0Sx/esiosapy/compare/v1.0.3...v1.0.4) (2024-08-26)

### Documentation

* **archive:** add docstrings to archive manager ([3634c0b](https://github.com/M4RC0Sx/esiosapy/commit/3634c0b8df19567894b7d8561b4618c8139ee46f))
* **archive:** add docstrings to archive models ([3ce4cae](https://github.com/M4RC0Sx/esiosapy/commit/3ce4cae1bee899259be314d79b08940941f9bd7d))
* **client:** add docstrings to client module ([bb45129](https://github.com/M4RC0Sx/esiosapy/commit/bb45129bd56fedcd421694b17080e6601bef5b72))
* fix code typo ([ea81ee0](https://github.com/M4RC0Sx/esiosapy/commit/ea81ee09055cb03ce0ada5a446cab680dda6e427))
* **indicator:** add docstrings to indicator manager ([646aa39](https://github.com/M4RC0Sx/esiosapy/commit/646aa39a621725991addc2d600c51ad396f70898))
* **indicator:** add docstrings to indicator models ([10ac21d](https://github.com/M4RC0Sx/esiosapy/commit/10ac21d3a8a66a43eae9ac2a206bf0f4d0fcef85))
* **offer-indicator:** add docstrings to offer indicator manager ([f4a3802](https://github.com/M4RC0Sx/esiosapy/commit/f4a380245476676f2f56aebb38c42e3f3ff8cabe))
* **offer-indicator:** add docstrings to offer indicator models ([48c36f9](https://github.com/M4RC0Sx/esiosapy/commit/48c36f999f4dbd4432e770150634d08da6afd918))
* to-do list updated ([c646162](https://github.com/M4RC0Sx/esiosapy/commit/c646162b756fafc25acdb8f202f5917a5d4de9b4))
* **utils:** add docstrings to utils module ([8a5b8b0](https://github.com/M4RC0Sx/esiosapy/commit/8a5b8b0df0407a4e3322aa0d502d4de5f8dade0d))

## [1.0.3](https://github.com/M4RC0Sx/esiosapy/compare/v1.0.2...v1.0.3) (2024-08-19)

### Continuous Integration

* **semantic-release:** include all commit types in changelog and release notes ([4ddcfc2](https://github.com/M4RC0Sx/esiosapy/commit/4ddcfc27fc506ec60d53b6d99c04f505bb653a5e))
* **test:** fix job name ([aebd4ba](https://github.com/M4RC0Sx/esiosapy/commit/aebd4ba663fcd022529fd985ec633de4431a9633))

## [1.0.2](https://github.com/M4RC0Sx/esiosapy/compare/v1.0.1...v1.0.2) (2024-08-19)

## [1.0.1](https://github.com/M4RC0Sx/esiosapy/compare/v1.0.0...v1.0.1) (2024-08-17)

### Bug Fixes

* **client:** remove hardcoded headers ([2ecae0c](https://github.com/M4RC0Sx/esiosapy/commit/2ecae0cfbef5194e2750f1c8e5e6b4a4139adcf6))

## 1.0.0 (2024-08-17)

### Features

* **archive:** handled all archives pydantic models ([e1e1842](https://github.com/M4RC0Sx/esiosapy/commit/e1e1842dc51d148e3ef04a957a08fe76a1c9f447))
* **archive:** implement archive manager ([902cefd](https://github.com/M4RC0Sx/esiosapy/commit/902cefd7e0a2ba6db3d354fcf08f4d79996c6dff))
* **client:** core esiosapy client ([93601bc](https://github.com/M4RC0Sx/esiosapy/commit/93601bc2f9c2133567944db765f5cb05c38d27e3))
* implement common request helper ([c52320b](https://github.com/M4RC0Sx/esiosapy/commit/c52320ba4973b23d15e529a66aa379af2c4ca8c9))
* **indicator:** add indicator manager to client ([99b34e4](https://github.com/M4RC0Sx/esiosapy/commit/99b34e4a742ff41f0d361e954bce28cfcef4c76d))
* **indicator:** indicator data model ([4cd27dd](https://github.com/M4RC0Sx/esiosapy/commit/4cd27ddaf605550f435441f2e32851faee5797f3))
* **indicator:** set up indicator manager ([6f77579](https://github.com/M4RC0Sx/esiosapy/commit/6f77579556041e0157ad43993819d2f913d9dfde))
* main file ([212b797](https://github.com/M4RC0Sx/esiosapy/commit/212b797012c2785b02819e0f99f0cbbf28fbd577))
* **offer-indicator:** add offer indicator manager to client ([c3baf1f](https://github.com/M4RC0Sx/esiosapy/commit/c3baf1f0a2c88744deb01e50449ad2f3e06643dc))
* **offer-indicator:** offer indicator data model ([f31f9e6](https://github.com/M4RC0Sx/esiosapy/commit/f31f9e691908d709feba39ff42ceeed44f33f2d3))
* **offer-indicator:** set up offer indicator manager ([73b32b9](https://github.com/M4RC0Sx/esiosapy/commit/73b32b9f42ce91a1859efc0fa0345a4ddc003f6f))
* remove main file ([d43b8b0](https://github.com/M4RC0Sx/esiosapy/commit/d43b8b0e0bfe56e2350ea10f886cddc3a0665b46))
* **utils:** recursive unzip function ([f394789](https://github.com/M4RC0Sx/esiosapy/commit/f3947892af95cc9df84560dabef3b6ff040f7f76))
