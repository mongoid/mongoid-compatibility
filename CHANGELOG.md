### 1.1.2 (Next)

* [#31](https://github.com/mongoid/mongoid-compatibility/pull/31): Update development dependencies: simplecov 1.3, rubocop 1.93, and rubocop-rspec 3.11, and pin `bigdecimal` 1.4 for Mongoid 5 - [@dblock](https://github.com/dblock).
* [#32](https://github.com/mongoid/mongoid-compatibility/pull/32): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#32](https://github.com/mongoid/mongoid-compatibility/pull/32): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#32](https://github.com/mongoid/mongoid-compatibility/pull/32): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 1.1.1 (2026/11/24)

* [#29](https://github.com/mongoid/mongoid-compatibility/pull/29): Upgrade danger-pr-comment to 0.3.0 from the `danger` organization and skip empty Danger report comments - [@dblock](https://github.com/dblock).
* [#25](https://github.com/mongoid/mongoid-compatibility/pull/25): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#26](https://github.com/mongoid/mongoid-compatibility/pull/26): Run CI pushes only on the default branch, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).
* [#27](https://github.com/mongoid/mongoid-compatibility/pull/27): Release with ruby-gem-release from a manually dispatched GitHub Actions workflow using RubyGems Trusted Publishing, with dry runs - [@dblock](https://github.com/dblock).
* [#30](https://github.com/mongoid/mongoid-compatibility/pull/30): Fix release blockers: ignore `.bundle`, which `bundler-cache` writes and the release workflow's clean-checkout check rejects, and exempt pinned workflow lines from `Layout/LineLength` so lint passes on `master` - [@dblock](https://github.com/dblock).

### 1.1.0 (2026/10/18)

* [#24](https://github.com/mongoid/mongoid-compatibility/pull/24): Cover supported require aliases and the public gem version - [@dblock](https://github.com/dblock).
* [#23](https://github.com/mongoid/mongoid-compatibility/pull/23): Replace Code Climate with SimpleCov and Coveralls reporting in CI and update status badges - [@dblock](https://github.com/dblock).
* [#22](https://github.com/mongoid/mongoid-compatibility/pull/22): Modernize CI with representative MongoDB 3.6–8.0, Mongoid 3–9, and Ruby 2.6–4.0 coverage - [@dblock](https://github.com/dblock).
* [#21](https://github.com/mongoid/mongoid-compatibility/pull/21): Migrate Danger to use danger-pr-comment workflow - [@dblock](https://github.com/dblock).
* [#20](https://github.com/mongoid/mongoid-compatibility/pull/20): Add gem caching to CI - [@saisrinivasan](https://github.com/SairamSrinivasan).

### 1.0.0 (2024/06/19)

* [#18](https://github.com/mongoid/mongoid-compatibility/pull/18): Test MongoDB 6 and 7 - [@saisrinivasan](https://github.com/SairamSrinivasan).
* [#16](https://github.com/mongoid/mongoid-compatibility/pull/16): Add support for Mongoid 9 - [@saisrinivasan](https://github.com/SairamSrinivasan).

### 0.6.0 (2022/08/18)

* [#13](https://github.com/mongoid/mongoid-compatibility/pull/13): Compatibility with Mongoid 8.x - [@joe1chen](https://github.com/joe1chen).
* [#15](https://github.com/mongoid/mongoid-compatibility/pull/15): Upgraded to mongoid-danger 0.2.0 - [@dblock](https://github.com/dblock).

### 0.5.1 (2017/12/02)

* [#8](https://github.com/mongoid/mongoid-compatibility/issues/8): Added `mongoidX_or_newer?` and `mongoidX_or_older?` helpers - [@dblock](https://github.com/dblock).

### 0.5.0 (2017/09/13)

* [#10](https://github.com/mongoid/mongoid-compatibility/pull/10): Compatibility with Mongoid 7.x - [@joeyAghion](https://github.com/joeyAghion).

### 0.4.1 (2017/01/19)

* [#5](https://github.com/mongoid/mongoid-compatibility/pull/5): Compatibility with Ruby 2.4.0 and Mongoid 6.0 - [@moodlemags](https://github.com/moodlemags).
* [#4](https://github.com/mongoid/mongoid-compatibility/pull/4): Use the `mongoid-danger` gem - [@dblock](https://github.com/dblock).
* [#3](https://github.com/mongoid/mongoid-compatibility/pull/3): Added Danger, PR linter - [@dblock](https://github.com/dblock).

### 0.4.0 (2016/05/21)

* Compatibility with Mongoid 6 prerelease - [@phyllisstein](https://github.com/phyllisstein).

### 0.3.1 (2015/09/25)

* Compatibility with Mongoid 2 - [@dblock](https://github.com/dblock).
* Use constants to yield version, avoid matching regexp every time - [@dblock](https://github.com/dblock).

### 0.2.0 (2015/09/18)

* [#1](https://github.com/mongoid/mongoid-compatibility/issues/1): Require `mongoid/compatibility` - [@dblock](https://github.com/dblock).

### 0.1.0 (2015/09/17)

* Initial public release - [@dblock](https://github.com/dblock).
