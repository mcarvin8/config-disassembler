# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.12.4](https://github.com/mcarvin8/config-disassembler/compare/v0.12.3...v0.12.4) - 2026-12-16

### 🐛 Bug Fixes


- *(deps)* Update all dependencies ([#210](https://github.com/mcarvin8/config-disassembler/pull/210)) - ([3bd4a9e](https://github.com/mcarvin8/config-disassembler/commit/3bd4a9e2a0da6ca873193a1a311e0498734056c9))

### ⚙️ Miscellaneous Tasks


- Update test.yml trigger comment - ([4b7db79](https://github.com/mcarvin8/config-disassembler/commit/4b7db7996b51d3b643b881ed563014d5fb14c642))
- Only run tests on ubuntu when push to main - ([4b87b02](https://github.com/mcarvin8/config-disassembler/commit/4b87b02862c0e97a2c5808b98a3b2359af3e056d))

### Build


- *(cargo)* Bump the cargo group with 8 updates ([#205](https://github.com/mcarvin8/config-disassembler/pull/205)) - ([6dc9e24](https://github.com/mcarvin8/config-disassembler/commit/6dc9e241f141390fa27c266d696fe3803c19ed19))


## [0.12.3](https://github.com/mcarvin8/config-disassembler/compare/v0.12.2...v0.12.3) - 2026-11-18

### 🐛 Bug Fixes


- *(xml)* Bring sidecar elements back as their original text ([#203](https://github.com/mcarvin8/config-disassembler/pull/203)) - ([48044ef](https://github.com/mcarvin8/config-disassembler/commit/48044efad135e0edfddd506178a4d827f347b5d8))


## [0.12.2](https://github.com/mcarvin8/config-disassembler/compare/v0.12.1...v0.12.2) - 2026-11-18

### 🐛 Bug Fixes


- *(xml)* Keep leading whitespace of text after comments in mixed content ([#201](https://github.com/mcarvin8/config-disassembler/pull/201)) - ([a8b9d29](https://github.com/mcarvin8/config-disassembler/commit/a8b9d29fad2c5c8ee4f6d70aea236f90c8cc7eaa))


## [0.12.1](https://github.com/mcarvin8/config-disassembler/compare/v0.12.0...v0.12.1) - 2026-11-18

### 🐛 Bug Fixes


- *(xml)* Keep source order of siblings spread across group files ([#200](https://github.com/mcarvin8/config-disassembler/pull/200)) - ([0ac0b4a](https://github.com/mcarvin8/config-disassembler/commit/0ac0b4ad34fa17b8769ce8b1f5f813d6547faa78))
- *(xml)* Honor post-purge for sidecar types and skip them cleanly ([#198](https://github.com/mcarvin8/config-disassembler/pull/198)) - ([e1f45fd](https://github.com/mcarvin8/config-disassembler/commit/e1f45fd90d0e178a2c79f39a8f3ccc952e26b6af))


## [0.12.0](https://github.com/mcarvin8/config-disassembler/compare/v0.11.17...v0.12.0) - 2026-11-17

### ⛰️ Features


- [**breaking**] Drop non-XML formats and keep only the xml subcommand ([#197](https://github.com/mcarvin8/config-disassembler/pull/197)) - ([6885061](https://github.com/mcarvin8/config-disassembler/commit/6885061756f96b1102c43417aaae620e8ad6aa6e))

### ⚙️ Miscellaneous Tasks


- Create separate workflow for lint checks - ([6caca6c](https://github.com/mcarvin8/config-disassembler/commit/6caca6c21b1825a6f6ab31b5f8dfeb41f95c43b9))
- Only run CI on PRs - ([b62eacd](https://github.com/mcarvin8/config-disassembler/commit/b62eacd8b584cadb274e32a69f065491b5dc5433))


## [0.11.17](https://github.com/mcarvin8/config-disassembler/compare/v0.11.16...v0.11.17) - 2026-11-17

### 🐛 Bug Fixes


- *(xml)* Keep a trailing comment in mixed content stable ([#194](https://github.com/mcarvin8/config-disassembler/pull/194)) - ([063f862](https://github.com/mcarvin8/config-disassembler/commit/063f862eb3c2768ab9413f0eeb3a7d278fa1df3c))


## [0.11.16](https://github.com/mcarvin8/config-disassembler/compare/v0.11.15...v0.11.16) - 2026-11-17

### ⛰️ Features


- *(xml)* Keep comments in place through disassemble and reassemble ([#192](https://github.com/mcarvin8/config-disassembler/pull/192)) - ([cdb76ce](https://github.com/mcarvin8/config-disassembler/commit/cdb76ce99dcc700c50c11e0eff3ebf66fd635292))


## [0.11.15](https://github.com/mcarvin8/config-disassembler/compare/v0.11.14...v0.11.15) - 2026-11-17

### 🐛 Bug Fixes


- *(xml)* Leave files with unplaceable comments undisassembled ([#191](https://github.com/mcarvin8/config-disassembler/pull/191)) - ([2d30f7f](https://github.com/mcarvin8/config-disassembler/commit/2d30f7fc74b6c925d64a6fe6aeb9e360b4aab935))
- *(xml)* Keep identical repeated siblings under unique-id ([#189](https://github.com/mcarvin8/config-disassembler/pull/189)) - ([1ac0261](https://github.com/mcarvin8/config-disassembler/commit/1ac0261b719d80fd8c7cc1009f693b0f92941a44))


## [0.11.14](https://github.com/mcarvin8/config-disassembler/compare/v0.11.13...v0.11.14) - 2026-11-17

### 🐛 Bug Fixes


- *(xml)* Keep text in its source escaping through round trip ([#188](https://github.com/mcarvin8/config-disassembler/pull/188)) - ([47b4ac8](https://github.com/mcarvin8/config-disassembler/commit/47b4ac8ee2336398e495e6713afa4c227d5e549b))
- *(xml)* Keep files whose root has no child elements ([#186](https://github.com/mcarvin8/config-disassembler/pull/186)) - ([b9d46a1](https://github.com/mcarvin8/config-disassembler/commit/b9d46a14a4f5ccf2be4009ad124921de9ff68a92))


## [0.11.13](https://github.com/mcarvin8/config-disassembler/compare/v0.11.12...v0.11.13) - 2026-11-17

### 🐛 Bug Fixes


- *(xml)* Write empty elements in their original form ([#185](https://github.com/mcarvin8/config-disassembler/pull/185)) - ([b13690b](https://github.com/mcarvin8/config-disassembler/commit/b13690bdcc1936882873e91a076f377f792b2bb8))
- *(xml)* Keep empty elements among repeated siblings ([#184](https://github.com/mcarvin8/config-disassembler/pull/184)) - ([3adf3b9](https://github.com/mcarvin8/config-disassembler/commit/3adf3b9dc22c15321cbd3ea8b60a8e508aff3bd3))
- *(xml)* Preserve the original XML declaration through round trip ([#182](https://github.com/mcarvin8/config-disassembler/pull/182)) - ([66e382f](https://github.com/mcarvin8/config-disassembler/commit/66e382febc21bf415161e96f9b357c0747c7e06c))


## [0.11.12](https://github.com/mcarvin8/config-disassembler/compare/v0.11.11...v0.11.12) - 2026-11-13

### ⚙️ Miscellaneous Tasks


- Bump rustix to resolve RUSTSEC-2026-0486 ([#180](https://github.com/mcarvin8/config-disassembler/pull/180)) - ([c56a276](https://github.com/mcarvin8/config-disassembler/commit/c56a276839ca2976e41652a89487972289b64565))


## [0.11.11](https://github.com/mcarvin8/config-disassembler/compare/v0.11.10...v0.11.11) - 2026-11-12

### 🐛 Bug Fixes


- *(xml)* Preserve the original order of repeated sibling elements ([#177](https://github.com/mcarvin8/config-disassembler/pull/177)) - ([e46ebdd](https://github.com/mcarvin8/config-disassembler/commit/e46ebddd3c21a30230e8d4a9085b35882516f100))


## [0.11.10](https://github.com/mcarvin8/config-disassembler/compare/v0.11.9...v0.11.10) - 2026-11-10

### ⚡ Performance


- *(xml)* Move multi-level segment content instead of cloning it ([#174](https://github.com/mcarvin8/config-disassembler/pull/174)) - ([547b930](https://github.com/mcarvin8/config-disassembler/commit/547b9308c255b0252798ec558b8bdda38ee8c153))
- *(xml)* Reassemble from serialized fragments instead of a merged tree ([#173](https://github.com/mcarvin8/config-disassembler/pull/173)) - ([027cd6a](https://github.com/mcarvin8/config-disassembler/commit/027cd6ae80d8012aa1427d5a6f9ca2c64086d680))
- *(xml)* Stop copying text runs in the parser's flush_text_buffer ([#172](https://github.com/mcarvin8/config-disassembler/pull/172)) - ([e37c7d2](https://github.com/mcarvin8/config-disassembler/commit/e37c7d2c86577f4d4460f66ea5b3f8cfb650e517))
- *(xml)* Compute directory sort keys once per entry on reassemble ([#170](https://github.com/mcarvin8/config-disassembler/pull/170)) - ([81f3e19](https://github.com/mcarvin8/config-disassembler/commit/81f3e199c8db30961ce250263708e21c5879b764))
- *(xml)* Stream reassembled output to the file instead of a String ([#168](https://github.com/mcarvin8/config-disassembler/pull/168)) - ([50ecfe6](https://github.com/mcarvin8/config-disassembler/commit/50ecfe61e2b18f60e74d22a630c4290a95c09786))

### ⚙️ Miscellaneous Tasks


- *(profile)* Report spread and a rank test in the A/B summary ([#171](https://github.com/mcarvin8/config-disassembler/pull/171)) - ([0675df0](https://github.com/mcarvin8/config-disassembler/commit/0675df02e532600e0208f438dd690b0c80a1afe4))


## [0.11.9](https://github.com/mcarvin8/config-disassembler/compare/v0.11.8...v0.11.9) - 2026-11-08

### ⚡ Performance


- *(xml)* Serialize without deep-copying the document or its output ([#166](https://github.com/mcarvin8/config-disassembler/pull/166)) - ([fd431c6](https://github.com/mcarvin8/config-disassembler/commit/fd431c627fe8f1ecbad1e6757929bed9e53866f5))


## [0.11.8](https://github.com/mcarvin8/config-disassembler/compare/v0.11.7...v0.11.8) - 2026-11-08

### ⚡ Performance


- *(xml)* Move the root and sibling arrays out on disassemble instead of cloning ([#163](https://github.com/mcarvin8/config-disassembler/pull/163)) - ([1c32d44](https://github.com/mcarvin8/config-disassembler/commit/1c32d4456f24fff4c3aef4fdee77a20cfd147eb8))

### ⚙️ Miscellaneous Tasks


- *(profile)* Add dhat heap profiling (heap mode) ([#164](https://github.com/mcarvin8/config-disassembler/pull/164)) - ([9d0636a](https://github.com/mcarvin8/config-disassembler/commit/9d0636a2b64be5e985a73f47e6b4819856207dfb))


## [0.11.7](https://github.com/mcarvin8/config-disassembler/compare/v0.11.6...v0.11.7) - 2026-11-07

### ⚡ Performance


- *(xml)* Write each sibling group's shards with one blocking task ([#162](https://github.com/mcarvin8/config-disassembler/pull/162)) - ([a5cfc9c](https://github.com/mcarvin8/config-disassembler/commit/a5cfc9cfde1c04eb3699cbaf4d09d8a5025dd8c7))

### ⚙️ Miscellaneous Tasks


- *(profile)* Add same-runner A/B mode (compare_ref) ([#160](https://github.com/mcarvin8/config-disassembler/pull/160)) - ([e5fa34c](https://github.com/mcarvin8/config-disassembler/commit/e5fa34c7469b64e232bd5f177be6ade5f084cd7e))


## [0.11.6](https://github.com/mcarvin8/config-disassembler/compare/v0.11.5...v0.11.6) - 2026-11-06

### ⚡ Performance


- *(xml)* Write each shard with one blocking-pool task ([#158](https://github.com/mcarvin8/config-disassembler/pull/158)) - ([1cd2068](https://github.com/mcarvin8/config-disassembler/commit/1cd20681bf21eabbb91ae69724752a4e860efa0e))


## [0.11.5](https://github.com/mcarvin8/config-disassembler/compare/v0.11.4...v0.11.5) - 2026-11-06

### ⚡ Performance


- *(xml)* Compile declaration and xmlns regexes once ([#156](https://github.com/mcarvin8/config-disassembler/pull/156)) - ([b61d48d](https://github.com/mcarvin8/config-disassembler/commit/b61d48d843b2a8ca625f8a8bb69c5673746cbe55))

### ⚙️ Miscellaneous Tasks


- *(profile)* Profile the crate under sf-decomposer's real workload ([#155](https://github.com/mcarvin8/config-disassembler/pull/155)) - ([1a50974](https://github.com/mcarvin8/config-disassembler/commit/1a50974e560e45062143d891603282fecc38b6d4))


## [0.11.4](https://github.com/mcarvin8/config-disassembler/compare/v0.11.3...v0.11.4) - 2026-11-06

### 📚 Documentation


- Add CodSpeed badge - ([5abbdd5](https://github.com/mcarvin8/config-disassembler/commit/5abbdd5d7398db5a15bc1404da11fdfc45e70e06))

### ⚡ Performance


- *(xml)* Strip whitespace in place and merge shards by move ([#154](https://github.com/mcarvin8/config-disassembler/pull/154)) - ([c558973](https://github.com/mcarvin8/config-disassembler/commit/c55897384548b60f583306996a076340df309b7b))


## [0.11.3](https://github.com/mcarvin8/config-disassembler/compare/v0.11.2...v0.11.3) - 2026-11-06

### ⚡ Performance


- *(xml)* Parse reassemble shards concurrently ([#152](https://github.com/mcarvin8/config-disassembler/pull/152)) - ([aa9e44e](https://github.com/mcarvin8/config-disassembler/commit/aa9e44e6405def8090b142c05978a4a10c01ee49))

### ⚙️ Miscellaneous Tasks


- *(bench)* Add criterion benches and CodSpeed workflow ([#150](https://github.com/mcarvin8/config-disassembler/pull/150)) - ([32a558a](https://github.com/mcarvin8/config-disassembler/commit/32a558a7760557c76b963ee6e17aba050ebec9ab))


## [0.11.2](https://github.com/mcarvin8/config-disassembler/compare/v0.11.1...v0.11.2) - 2026-11-02

### ⚙️ Miscellaneous Tasks


- Update dependabot commit prefixes - ([0257e3b](https://github.com/mcarvin8/config-disassembler/commit/0257e3b0d6142b6e410898b7a0542b92c042e978))

### Build


- *(cargo)* Bump the cargo group across 1 directory with 6 updates ([#148](https://github.com/mcarvin8/config-disassembler/pull/148)) - ([c962740](https://github.com/mcarvin8/config-disassembler/commit/c962740995160beef9ff75213e1c1163ce957064))


## [0.11.1](https://github.com/mcarvin8/config-disassembler/compare/v0.11.0...v0.11.1) - 2026-10-30

### 🐛 Bug Fixes


- *(deps)* Bump tokio to 1.54.1 for RUSTSEC-2026-0386 ([#146](https://github.com/mcarvin8/config-disassembler/pull/146)) - ([6e6b0e9](https://github.com/mcarvin8/config-disassembler/commit/6e6b0e928f2f43ae317fe33c93d2338c2880307c))


## [0.11.0](https://github.com/mcarvin8/config-disassembler/compare/v0.10.9...v0.11.0) - 2026-10-15

### 🐛 Bug Fixes


- [**breaking**] Replace serde_yaml with serde-saphyr ([#142](https://github.com/mcarvin8/config-disassembler/pull/142)) - ([8b8c63f](https://github.com/mcarvin8/config-disassembler/commit/8b8c63fb2160c2c9dc22a412657cbd3f8d3d378d))


## [0.10.9](https://github.com/mcarvin8/config-disassembler/compare/v0.10.8...v0.10.9) - 2026-10-01

### ⚙️ Miscellaneous Tasks


- *(ci)* Migrate test runner to cargo-nextest ([#136](https://github.com/mcarvin8/config-disassembler/pull/136)) - ([f289a55](https://github.com/mcarvin8/config-disassembler/commit/f289a55e06938a8df863f2273a9018f131d4a356))

### Build


- Bump actions-rust-lang/setup-rust-toolchain ([#139](https://github.com/mcarvin8/config-disassembler/pull/139)) - ([5e6b401](https://github.com/mcarvin8/config-disassembler/commit/5e6b4018025aa6847e0274005f995273a89e7c48))


## [0.10.8](https://github.com/mcarvin8/config-disassembler/compare/v0.10.7...v0.10.8) - 2026-09-09

### 🐛 Bug Fixes


- *(xml)* Stop losing/duplicating text mixed with child elements and CDATA ([#134](https://github.com/mcarvin8/config-disassembler/pull/134)) - ([5fad12e](https://github.com/mcarvin8/config-disassembler/commit/5fad12ece2b62f7ac6d5ff6df866e5f698f1efd7))


## [0.10.7](https://github.com/mcarvin8/config-disassembler/compare/v0.10.6...v0.10.7) - 2026-09-09

### 🐛 Bug Fixes


- *(xml)* Stop trailing text after comment+CDATA growing on every round trip ([#132](https://github.com/mcarvin8/config-disassembler/pull/132)) - ([0e58f2c](https://github.com/mcarvin8/config-disassembler/commit/0e58f2c510a96d6fb5e0b10d13be292367026e11))


## [0.10.6](https://github.com/mcarvin8/config-disassembler/compare/v0.10.5...v0.10.6) - 2026-09-09

### 🐛 Bug Fixes


- *(xml)* Preserve multiple sibling comments under the same element ([#130](https://github.com/mcarvin8/config-disassembler/pull/130)) - ([e9e7d6e](https://github.com/mcarvin8/config-disassembler/commit/e9e7d6e78df9caa391de7d04f8b121e0ae66dda4))


## [0.10.5](https://github.com/mcarvin8/config-disassembler/compare/v0.10.4...v0.10.5) - 2026-09-09

### 🐛 Bug Fixes


- *(xml)* Stop double-escaping comment content on every round trip ([#128](https://github.com/mcarvin8/config-disassembler/pull/128)) - ([71aa0f8](https://github.com/mcarvin8/config-disassembler/commit/71aa0f8f70a9e25979441bd7886e6aacb7e4ba8b))


## [0.10.4](https://github.com/mcarvin8/config-disassembler/compare/v0.10.3...v0.10.4) - 2026-09-09

### 🐛 Bug Fixes


- *(xml)* Preserve direct mixed content on elements that also have real children ([#127](https://github.com/mcarvin8/config-disassembler/pull/127)) - ([2108e9e](https://github.com/mcarvin8/config-disassembler/commit/2108e9e1acc9734f3bbb5278ba2f5b10c76f9211))

### 🧪 Testing


- Raise line coverage to 99.21% ([#126](https://github.com/mcarvin8/config-disassembler/pull/126)) - ([232eda4](https://github.com/mcarvin8/config-disassembler/commit/232eda45d7801b38b71142fbe71b94cf22fa8555))

### ⚙️ Miscellaneous Tasks


- Create funding file - ([66a6ed0](https://github.com/mcarvin8/config-disassembler/commit/66a6ed07f403f05c413647db0a1d2c2ca89f188c))


## [0.10.3](https://github.com/mcarvin8/config-disassembler/compare/v0.10.2...v0.10.3) - 2026-09-08

### 🐛 Bug Fixes


- *(xml)* Preserve compact single-child element formatting on round-trip ([#123](https://github.com/mcarvin8/config-disassembler/pull/123)) - ([00e0413](https://github.com/mcarvin8/config-disassembler/commit/00e0413f4a2f9d33dd6ed0fcfaf4c7266b092fa8))


## [0.10.2](https://github.com/mcarvin8/config-disassembler/compare/v0.10.1...v0.10.2) - 2026-09-03

### 🐛 Bug Fixes


- *(xml)* Preserve source file's trailing newline on reassembly ([#121](https://github.com/mcarvin8/config-disassembler/pull/121)) - ([214fd4c](https://github.com/mcarvin8/config-disassembler/commit/214fd4c8a1caeef4dbc1c20f5c996721b734756a))


## [0.10.1](https://github.com/mcarvin8/config-disassembler/compare/v0.10.0...v0.10.1) - 2026-09-01

### ⚙️ Miscellaneous Tasks


- *(deps)* Bump the cargo group with 2 updates ([#119](https://github.com/mcarvin8/config-disassembler/pull/119)) - ([f4a44f6](https://github.com/mcarvin8/config-disassembler/commit/f4a44f6ad2cb85fa347155f9e020a44835fcabea))
- Remove skip rule for chore(deps) in release config - ([4ab65f3](https://github.com/mcarvin8/config-disassembler/commit/4ab65f30ee4e5d357bfb7caed385cc3c5aa19cae))


## [0.10.0](https://github.com/mcarvin8/config-disassembler/compare/v0.9.4...v0.10.0) - 2026-08-18

### ⛰️ Features


- *(xml)* Accept explicit base_dir for ignore-path resolution ([#117](https://github.com/mcarvin8/config-disassembler/pull/117)) - ([a6363c8](https://github.com/mcarvin8/config-disassembler/commit/a6363c8135f36bc755ba77de4653f2dd1152b92c))


## [0.9.4](https://github.com/mcarvin8/config-disassembler/compare/v0.9.3...v0.9.4) - 2026-08-12

### ⚙️ Miscellaneous Tasks


- *(ci)* Add github actions group - ([aaa1f03](https://github.com/mcarvin8/config-disassembler/commit/aaa1f03b633ececdaaa3b1e2e565c9def01c2577))
- *(ci)* One group for all cargo dependencies - ([3a8fb4c](https://github.com/mcarvin8/config-disassembler/commit/3a8fb4cc31ea91eac02071d5dc6b63f49bc21ab9))
- *(ci)* Group dependencies into prd and dev ([#113](https://github.com/mcarvin8/config-disassembler/pull/113)) - ([32be4dd](https://github.com/mcarvin8/config-disassembler/commit/32be4dd5f78623366c89f8adbd220abdccd97322))


## [0.9.3](https://github.com/mcarvin8/config-disassembler/compare/v0.9.2...v0.9.3) - 2026-08-03

### 🐛 Bug Fixes


- Resolve clippy warnings blocking CI ([#110](https://github.com/mcarvin8/config-disassembler/pull/110)) - ([aac5540](https://github.com/mcarvin8/config-disassembler/commit/aac554024d6ed756751b643bd686a9df1b7c8b88))

### ⚙️ Miscellaneous Tasks


- Drop cargo-mutants SHA pin, use released v27.1.0 ([#112](https://github.com/mcarvin8/config-disassembler/pull/112)) - ([d6cee3d](https://github.com/mcarvin8/config-disassembler/commit/d6cee3df292df24607f71f15d7ba1c8f9fa79326))

### Build


- Bump schneegans/dynamic-badges-action from 1.8.0 to 1.9.0 ([#101](https://github.com/mcarvin8/config-disassembler/pull/101)) - ([a06feb8](https://github.com/mcarvin8/config-disassembler/commit/a06feb8d204d3172dc43245cebd7ecb6ae923f0c))


## [0.9.2](https://github.com/mcarvin8/config-disassembler/compare/v0.9.1...v0.9.2) - 2026-07-08

### ⚡ Performance


- Skip concurrency setup for single-file directories ([#99](https://github.com/mcarvin8/config-disassembler/pull/99)) - ([34c27d5](https://github.com/mcarvin8/config-disassembler/commit/34c27d5c5cc97e8a5e7664bd93ff920f29424e52))


## [0.9.1](https://github.com/mcarvin8/config-disassembler/compare/v0.9.0...v0.9.1) - 2026-07-08

### ⚡ Performance


- Disassemble files within a directory concurrently ([#97](https://github.com/mcarvin8/config-disassembler/pull/97)) - ([d25c198](https://github.com/mcarvin8/config-disassembler/commit/d25c1987e4f8bc27f0fd17092f291c5b9be534ff))


## [0.9.0](https://github.com/mcarvin8/config-disassembler/compare/v0.8.3...v0.9.0) - 2026-07-07

### 🐛 Bug Fixes


- *(xml)* Verify_roundtrip mislocates reconstructed file for dotted filenames ([#95](https://github.com/mcarvin8/config-disassembler/pull/95)) - ([d45db35](https://github.com/mcarvin8/config-disassembler/commit/d45db35e4c6be721d307a7540be243b803d18730))

### ⚙️ Miscellaneous Tasks


- *(release-plz)* Include timestamp in release version entries - ([4415de6](https://github.com/mcarvin8/config-disassembler/commit/4415de67596631c92cd0249748893e8edfa30b3e))


## [0.8.3](https://github.com/mcarvin8/config-disassembler/compare/v0.8.2...v0.8.3)

### ⛰️ Features


- *(xml)* Add round-trip verify API ([#94](https://github.com/mcarvin8/config-disassembler/pull/94)) - ([84f7d12](https://github.com/mcarvin8/config-disassembler/commit/84f7d1256f5f8da37cc91af6f5ad138d2eeca8bc))

### 📚 Documentation


- Fix README CLI inaccuracies - ([5b348b0](https://github.com/mcarvin8/config-disassembler/commit/5b348b0678fc5a8b4c08689b9693d16cc88dedfe))

### ⚙️ Miscellaneous Tasks


- *(release-plz)* Add release-plz configuration - ([805dcde](https://github.com/mcarvin8/config-disassembler/commit/805dcdeb78c341d6d008f03d7f4a4573c26161a7))


## [0.8.2](https://github.com/mcarvin8/config-disassembler/compare/v0.8.1...v0.8.2) - 2026-07-07

### Other

- update Cargo.lock dependencies

## [0.8.1](https://github.com/mcarvin8/config-disassembler/compare/v0.8.0...v0.8.1) - 2026-07-01

### Other

- *(deps)* bump ignore from 0.4.25 to 0.4.27 ([#87](https://github.com/mcarvin8/config-disassembler/pull/87))
- *(deps)* bump env_logger from 0.11.10 to 0.11.11 ([#85](https://github.com/mcarvin8/config-disassembler/pull/85))
- *(deps)* bump quick-xml from 0.40.1 to 0.41.0 ([#86](https://github.com/mcarvin8/config-disassembler/pull/86))
- *(deps)* bump configparser from 3.1.0 to 3.2.0 ([#81](https://github.com/mcarvin8/config-disassembler/pull/81))
- *(deps)* bump regex from 1.12.3 to 1.12.4 ([#84](https://github.com/mcarvin8/config-disassembler/pull/84))
- *(deps)* bump log from 0.4.30 to 0.4.33 ([#82](https://github.com/mcarvin8/config-disassembler/pull/82))
- *(deps)* bump codecov/codecov-action from 6 to 7 ([#80](https://github.com/mcarvin8/config-disassembler/pull/80))
- *(deps)* bump actions/checkout from 6 to 7 ([#79](https://github.com/mcarvin8/config-disassembler/pull/79))
- *(ci)* set commit message prefixes for Dependabot

## [0.8.0](https://github.com/mcarvin8/config-disassembler/compare/v0.7.0...v0.8.0) - 2026-06-30

### Added

- preserve original format of sidecar content through round-trip ([#76](https://github.com/mcarvin8/config-disassembler/pull/76))

### Fixed

- update anyhow to 1.0.103 to address RUSTSEC-2026-0190 ([#78](https://github.com/mcarvin8/config-disassembler/pull/78))

## [0.7.0](https://github.com/mcarvin8/config-disassembler/compare/v0.6.0...v0.7.0) - 2026-06-29

### Added

- add sidecar-elements for extracting embedded non-XML blobs ([#73](https://github.com/mcarvin8/config-disassembler/pull/73))

## [0.6.0](https://github.com/mcarvin8/config-disassembler/compare/v0.5.4...v0.6.0) - 2026-06-08

### Fixed

- preserve original JSONC indentation through disassemble/reassemble ([#72](https://github.com/mcarvin8/config-disassembler/pull/72))
- four JSONC and directory-walk correctness bugs ([#69](https://github.com/mcarvin8/config-disassembler/pull/69))

### Other

- *(docs)* update Node.js bindings information in README
- avoid double disk read per split file during JSONC reassembly ([#71](https://github.com/mcarvin8/config-disassembler/pull/71))

## [0.5.4](https://github.com/mcarvin8/config-disassembler/compare/v0.5.3...v0.5.4) - 2026-06-01

### Other

- *(deps)* bump quick-xml from 0.39.2 to 0.40.1 ([#67](https://github.com/mcarvin8/config-disassembler/pull/67))
- *(deps)* bump tokio from 1.52.1 to 1.52.3 ([#65](https://github.com/mcarvin8/config-disassembler/pull/65))
- *(deps)* bump jsonc-parser from 0.32.3 to 0.32.4 ([#66](https://github.com/mcarvin8/config-disassembler/pull/66))
- *(deps)* bump log from 0.4.29 to 0.4.30 ([#63](https://github.com/mcarvin8/config-disassembler/pull/63))
- *(deps)* bump serde_json from 1.0.149 to 1.0.150 ([#62](https://github.com/mcarvin8/config-disassembler/pull/62))
- *(deps)* bump toon-format from 0.4.5 to 0.5.0 ([#64](https://github.com/mcarvin8/config-disassembler/pull/64))
- *(deps)* bump schneegans/dynamic-badges-action from 1.7.0 to 1.8.0 ([#61](https://github.com/mcarvin8/config-disassembler/pull/61))
- *(deps)* bump actions/upload-artifact from 4 to 7 ([#60](https://github.com/mcarvin8/config-disassembler/pull/60))
- *(coverage)* round 2 — target remaining 77 missed lines ([#59](https://github.com/mcarvin8/config-disassembler/pull/59))
- *(coverage)* add 15 targeted tests to close remaining coverage gaps ([#58](https://github.com/mcarvin8/config-disassembler/pull/58))
- *(format)* cover remaining 1% — empty-key null and dead-code path ([#57](https://github.com/mcarvin8/config-disassembler/pull/57))
- streamline docs for new user onboarding

## [0.5.3](https://github.com/mcarvin8/config-disassembler/compare/v0.5.2...v0.5.3) - 2026-05-20

### Other

- create formats.md
- create xml.md
- simplify readme
- *(mutation)* publish mutation score to a shields.io endpoint badge ([#54](https://github.com/mcarvin8/config-disassembler/pull/54))

## [0.5.2](https://github.com/mcarvin8/config-disassembler/compare/v0.5.1...v0.5.2) - 2026-05-14

### Fixed

- *(mutants)* anchor exclude_re on mutant-name format (`replace <fn>`) ([#37](https://github.com/mcarvin8/config-disassembler/pull/37))

### Other

- *(mutants)* exclude three loop-bound infinite-loop hazards ([#53](https://github.com/mcarvin8/config-disassembler/pull/53))
- *(mutants)* extract pure helpers from reassemble/cli ([#52](https://github.com/mcarvin8/config-disassembler/pull/52))
- *(mutants)* extract pure helpers from disassemble/multi_level ([#51](https://github.com/mcarvin8/config-disassembler/pull/51))
- *(builders)* cover decl/fields/leaf-count guards + exclude equivalent strategy branch ([#50](https://github.com/mcarvin8/config-disassembler/pull/50))
- *(build-xml-string)* cover Null/comment/tail/sibling indent + drop dead has_children ([#49](https://github.com/mcarvin8/config-disassembler/pull/49))
- disable Swatinem/rust-cache cache-bin to fix macOS flake ([#48](https://github.com/mcarvin8/config-disassembler/pull/48))
- *(strip-whitespace)* cover #cdata and #text-tail whitespace stripping ([#47](https://github.com/mcarvin8/config-disassembler/pull/47))
- replace dtolnay/rust-toolchain with actions-rust-lang/setup-rust-toolchain ([#46](https://github.com/mcarvin8/config-disassembler/pull/46))
- *(mutants)* exclude five cosmetic / equivalent mutants surfaced by full sweep ([#45](https://github.com/mcarvin8/config-disassembler/pull/45))
- *(mutants)* skip all parse_reassemble_args mutants (broaden exclude) ([#44](https://github.com/mcarvin8/config-disassembler/pull/44))
- *(mutants)* exclude destructive (None, *, true) parse_reassemble_args mutants ([#43](https://github.com/mcarvin8/config-disassembler/pull/43))
- *(mutants)* install cargo-mutants from upstream main (post-#613) ([#42](https://github.com/mcarvin8/config-disassembler/pull/42))
- *(mutants)* add --in-place to dodge cargo-mutants v27.0.0 #611 tmp-tree bug ([#41](https://github.com/mcarvin8/config-disassembler/pull/41))
- *(xml/cli)* use iterator-based loop in parse_disassemble_args ([#40](https://github.com/mcarvin8/config-disassembler/pull/40))
- *(cli)* kill run_reassemble guard mutant + exclude one equivalent ([#39](https://github.com/mcarvin8/config-disassembler/pull/39))
- *(jsonc)* kill 5 surviving JSONC arithmetic / guard mutants ([#38](https://github.com/mcarvin8/config-disassembler/pull/38))
- update Node.js binding reference in README
- *(mutants)* fall back to --file when --in-diff finds no mutants ([#36](https://github.com/mcarvin8/config-disassembler/pull/36))
- *(mutants)* skip help-text mutants and cover xml_cmd shim ([#35](https://github.com/mcarvin8/config-disassembler/pull/35))
- *(jsonc)* kill mutation-survivors in jsonc + helper paths ([#34](https://github.com/mcarvin8/config-disassembler/pull/34))
- *(xml/cli)* cover separated-form arg parsing edge cases ([#33](https://github.com/mcarvin8/config-disassembler/pull/33))
- add cargo-mutants mutation testing ([#31](https://github.com/mcarvin8/config-disassembler/pull/31))

## [0.5.1](https://github.com/mcarvin8/config-disassembler/compare/v0.5.0...v0.5.1) - 2026-05-08

### Fixed

- remove dead code for disassembled directories ([#29](https://github.com/mcarvin8/config-disassembler/pull/29))

## [0.5.0](https://github.com/mcarvin8/config-disassembler/compare/v0.4.5...v0.5.0) - 2026-05-05

### Fixed

- *(xml)* flush + shutdown disassembled file handle before returning ([#28](https://github.com/mcarvin8/config-disassembler/pull/28))
- *(xml)* sanitize unique-id values + detect sibling collisions ([#26](https://github.com/mcarvin8/config-disassembler/pull/26))

## [0.4.5](https://github.com/mcarvin8/config-disassembler/compare/v0.4.4...v0.4.5) - 2026-05-04

### Added

- *(xml)* support compound keys in unique-id-elements (`+` syntax) ([#22](https://github.com/mcarvin8/config-disassembler/pull/22))

## [0.4.4](https://github.com/mcarvin8/config-disassembler/compare/v0.4.3...v0.4.4) - 2026-05-04

### Fixed

- *(xml)* preserve dotted fullNames in disassembled output directory ([#21](https://github.com/mcarvin8/config-disassembler/pull/21))

### Other

- set dependabot to monthly

## [0.4.3](https://github.com/mcarvin8/config-disassembler/compare/v0.4.2...v0.4.3) - 2026-05-01

### Fixed

- *(xml)* hash outer element on unique-id fallback ([#18](https://github.com/mcarvin8/config-disassembler/pull/18))

## [0.4.2](https://github.com/mcarvin8/config-disassembler/compare/v0.4.1...v0.4.2) - 2026-04-30

### Fixed

- reassemble nested multi-level segments without stripping wrapper elements ([#16](https://github.com/mcarvin8/config-disassembler/pull/16))

### Other

- fix link formatting in readme

## [0.4.1](https://github.com/mcarvin8/config-disassembler/compare/v0.4.0...v0.4.1) - 2026-04-30

### Fixed

- allow multiple multi-level rules ([#15](https://github.com/mcarvin8/config-disassembler/pull/15))

### Other

- add Node.js support details

## [0.4.0](https://github.com/mcarvin8/config-disassembler/compare/v0.3.0...v0.4.0) - 2026-04-29

### Added

- add INI format ([#11](https://github.com/mcarvin8/config-disassembler/pull/11))

### Other

- *(ini)* enhance INI serialization with pretty-print options ([#13](https://github.com/mcarvin8/config-disassembler/pull/13))

## [0.3.0](https://github.com/mcarvin8/config-disassembler/compare/v0.2.0...v0.3.0) - 2026-04-28

### Added

- support JSONC ([#10](https://github.com/mcarvin8/config-disassembler/pull/10))
- add TOON format ([#9](https://github.com/mcarvin8/config-disassembler/pull/9))

### Other

- add husky notes
- *(docs)* update contributing
- test fix
- format capabilities ([#8](https://github.com/mcarvin8/config-disassembler/pull/8))
- update flaky test assert

## [0.2.0](https://github.com/mcarvin8/config-disassembler/compare/v0.1.1...v0.2.0) - 2026-04-28

### Added

- port xml-disassembler in-tree and add ignore-file/directory support across formats ([#6](https://github.com/mcarvin8/config-disassembler/pull/6))
- add INI support ([#4](https://github.com/mcarvin8/config-disassembler/pull/4))

### Other

- update readme

## [0.1.1](https://github.com/mcarvin8/config-disassembler/compare/v0.1.0...v0.1.1) - 2026-04-27

### Other

- *(deps)* bump sha2 from 0.10.9 to 0.11.0 ([#3](https://github.com/mcarvin8/config-disassembler/pull/3))
- Merge pull request #2 from mcarvin8/dependabot/github_actions/actions/checkout-6
- make hook executable
