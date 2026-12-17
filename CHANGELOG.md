# Changelog

## [0.1.1](https://github.com/unfunco/work-item-to-issue/compare/v0.1.0...v0.1.1) (2026-12-17)


### ⚙️ Continuous integration

* Label PRs on pull_request instead of pull_request_target ([#29](https://github.com/unfunco/work-item-to-issue/issues/29)) ([4aca4c3](https://github.com/unfunco/work-item-to-issue/commit/4aca4c3e03e7ea3fa3f2b6b363db69baa6c33cd6))
* Use shared PR labelling and add Dependabot ([#23](https://github.com/unfunco/work-item-to-issue/issues/23)) ([ce0c93a](https://github.com/unfunco/work-item-to-issue/commit/ce0c93a34ac3cc38a93280745f30732aa9e09f63))


### 🧹 Miscellaneous

* Adopt Meta v0.4.1 workflows ([#26](https://github.com/unfunco/work-item-to-issue/issues/26)) ([4d1c2cb](https://github.com/unfunco/work-item-to-issue/commit/4d1c2cb5698f6d72838e56d13be4b2d33603087b))
* Bump actions/checkout from 6.0.2 to 7.0.1 ([#24](https://github.com/unfunco/work-item-to-issue/issues/24)) ([5ba0922](https://github.com/unfunco/work-item-to-issue/commit/5ba092227962a5ffbbe599d68de06be5b2f828bc))
* Bump actions/setup-go from 6.0.0 to 7.0.0 ([#25](https://github.com/unfunco/work-item-to-issue/issues/25)) ([8abf20d](https://github.com/unfunco/work-item-to-issue/commit/8abf20d526cb9d6a2b09b85308f1f3d9033393f8))
* Bump actions/setup-go from 7.0.0 to 7.1.0 ([#28](https://github.com/unfunco/work-item-to-issue/issues/28)) ([2170993](https://github.com/unfunco/work-item-to-issue/commit/2170993011c1fc39e67b986e5f785f7a323edf41))
* Lock GitHub Actions workflow dependencies ([#22](https://github.com/unfunco/work-item-to-issue/issues/22)) ([cbd6c2b](https://github.com/unfunco/work-item-to-issue/commit/cbd6c2bff731a38213fb215e4ee1ba1fb9292e90))
* Standardise changelog emoji sections ([#27](https://github.com/unfunco/work-item-to-issue/issues/27)) ([a238d00](https://github.com/unfunco/work-item-to-issue/commit/a238d00366a7a854dbee720fb8ccbc0f840463a6))
* Use ubuntu-slim runner ([#10](https://github.com/unfunco/work-item-to-issue/issues/10)) ([ebcc9d1](https://github.com/unfunco/work-item-to-issue/commit/ebcc9d1f09298392b0038364fbfb7e7cffee89b4))
* Use unfunco/meta v0.2.0 release-please workflow ([#20](https://github.com/unfunco/work-item-to-issue/issues/20)) ([899a202](https://github.com/unfunco/work-item-to-issue/commit/899a2020852f759432205bf7c0d662816fab9ef2))
* Use unfunco/meta v0.3.0 release-please workflow ([#21](https://github.com/unfunco/work-item-to-issue/issues/21)) ([a479ab5](https://github.com/unfunco/work-item-to-issue/commit/a479ab544ce0527d6e776ecc6235dfbb874f8efc))

## 0.1.0 (2026-05-19)


### 🎉 New features

* Add assign-to-copilot input and README description ([#5](https://github.com/unfunco/work-item-to-issue/issues/5)) ([8aee134](https://github.com/unfunco/work-item-to-issue/commit/8aee134c4816037180c2dc4fd0ce59103526918a))
* Assign issues to Copilot via REST API ([eb6dea2](https://github.com/unfunco/work-item-to-issue/commit/eb6dea2cefe40a809f4951bf0e560b3b866d20d5))
* Create GitHub issues from Azure DevOps work items ([633d94f](https://github.com/unfunco/work-item-to-issue/commit/633d94f49ecc56435d432e0fec6834a68edd8397))
* Fetch work items from Azure DevOps ([7747554](https://github.com/unfunco/work-item-to-issue/commit/77475541a1d08a472a10f127b5758a20b8597d50))


### 🐛 Bug fixes

* Allow Azure login without a subscription ([2c96577](https://github.com/unfunco/work-item-to-issue/commit/2c96577860e6f1026a07ebf03b08117e928f1a1b))
* Avoid SIGPIPE failures in work item sync ([af25b6c](https://github.com/unfunco/work-item-to-issue/commit/af25b6c48c2d79e74eb496e29b631ae0e75985b0))
* Drop assignee that the issues API rejects ([b7f42dd](https://github.com/unfunco/work-item-to-issue/commit/b7f42dda4260d8992727144f3c481a6f87aa0087))
* Prepare sync workflow for public use ([0a8520f](https://github.com/unfunco/work-item-to-issue/commit/0a8520f2148a9b8c83d433399006b70d9c06be4f))
* Remove unused subscription input from Azure login ([7d8d31a](https://github.com/unfunco/work-item-to-issue/commit/7d8d31a1426bde3c7d021e4ce439e9cda414100a))
* Use [@project](https://github.com/project) macro instead of unsupported WIQL parameter binding ([a9bf000](https://github.com/unfunco/work-item-to-issue/commit/a9bf0003d0306fa6d83d34d1661ed540d4e3f82b))
* Use a user token for Copilot assignment ([bfb9702](https://github.com/unfunco/work-item-to-issue/commit/bfb970279692c985decfe609c1b67219592700f9))


### 🧹 Miscellaneous

* Add release automation ([#7](https://github.com/unfunco/work-item-to-issue/issues/7)) ([99b2d2a](https://github.com/unfunco/work-item-to-issue/commit/99b2d2a30c186dfd88194810d2d93e6ea4fa24a7))
* Add some repository boilerplate ([0fad861](https://github.com/unfunco/work-item-to-issue/commit/0fad8611f56164eb4c4f2aafc84eb6bf1f2c31b2))
* Initialise the repository ([48b160b](https://github.com/unfunco/work-item-to-issue/commit/48b160ba729bbf7759ba00e49d6bbf00bc421b6d))
