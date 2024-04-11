The current status of the auditing/porting effort is this

Dependencies that require or required attention


| Repository | Tagged version in original repository | Branch in forked repository | Notes |  PRs | Works |
|---|---|---|---|---|---|
| supranational/blst | [v0.3.11](https://github.com/supranational/blst/releases/tag/v0.3.11) | [master in original repository](https://github.com/supranational/blst/) with fix proposed by author of `blst` | Withouth the fix in most cpus (except Ryzen 5) `blst` produced segmentation faults in OpenBSD/adJ see [the issue we opened](https://github.com/supranational/blst/issues/206) | [Commit 1](https://github.com/supranational/blst/commit/dae1f9416f157112be1dc46209a32ed5414fd525) and [commit 2](https://github.com/supranational/blst/commit/6cca12ac0c10ca8752d1788ee44891261c0f272a) proposed by author of `blst` | Yes |
| cockroachdb/pebble | [829675f94811](https://github.com/cockroachdb/pebble/tree/829675f94811) | [ava1.11.0.adJ74](https://github.com/vtamara/pebble/tree/ava1.11.0.adJ74/) | Backported OpenBSD support from v1.1.0 | | Yes |


Avalanche Tools

| Repository | Tagged version in original repository | Branch in forked repository | Notes |  PRs | Works |
|---|---|---|---|---|---|
| ava-labs/avalanchego  | [v1.11.1](https://github.com/ava-labs/avalanchego/releases/tag/v1.11.1) | [v1.11.1adJ74](https://github.com/vtamara/avalanchego/tree/v1.11.1adJ74) | Added storage support fo OpenBSD/adJ | [2809](https://github.com/ava-labs/avalanchego/pull/2809)  | Yes |
| ava-labs/avalanchego  | [v1.11.0](https://github.com/ava-labs/avalanchego/releases/tag/v1.11.0) | [v1.11.0adJ74](https://github.com/vtamara/avalanchego/tree/v1.11.0adJ74) |  | see previous | Yes |
| ava-labs/avalanchego  | [v1.10.11](https://github.com/ava-labs/avalanchego/releases/tag/v1.10.11) | [v1.10.11adJ74](https://github.com/vtamara/avalanchego/tree/v1.10.11adJ74) |  | see previous | Yes |
| ava-labs/coreth | [v0.13.0-rc.0](https://github.com/ava-labs/coreth/releases/tag/v0.13.0-rc.0) | [v0.13.0rc.0adJ74](https://github.com/vtamara/coreth/tree/v0.13.0rc.0adJ74) | | [510](https://github.com/ava-labs/coreth/pull/510) |
| ava-labs/coreth | [v0.12.5-rc.6](https://github.com/ava-labs/coreth/releases/tag/v0.12.5-rc.6) | [v0.12.5adJ74](https://github.com/vtamara/coreth/tree/v0.12.5adJ74) | | see previous | Yes |
| ava-labs/avalanche-network-runner  | [v1.7.6](https://github.com/ava-labs/avalanche-network-runner/releases/tag/v1.7.6) | [v1.7.6adJ74](https://github.com/vtamara/avalanche-network-runner/tree/v1.7.6adJ74) |  | [707](https://github.com/ava-labs/avalanche-network-runner/pull/707)| Yes |
| ava-labs/avalanche-network-runner  | [v1.7.2](https://github.com/ava-labs/avalanche-network-runner/releases/tag/v1.7.2) | [v1.7.2adJ74](https://github.com/vtamara/avalanche-network-runner/tree/v1.7.2adJ74) |  | See previous | Yes |
| ava-labs/subnet-evm | [v0.5.6](https://github.com/ava-labs/subnt-evm/releases/tag/v0.5.6) | [v0.5.6adJ74](https://github.com/vtamara/subnet-evm/tree/v0.5.6adJ74) | | [1119](https://github.com/ava-labs/subnet-evm/pull/1119) | Yes |
| ava-labs/subnet-evm | [v0.6.0-fuji](https://github.com/vtamara/subnt-evm/releases/tag/v0.6.0-fuji) | [v0.6.0fujiadJ74](https://github.com/vtamara/subnet-evm/tree/v0.6.0fujiadJ74) | | See previous | Yes |
| ava-labs/precompile-evm | [avalanche-academy-start](https://github.com/ava-labs/precompile-evm/tree/avalanche-academy-start) | [avalancheacademystartadJ74](https://github.com/vtamara/subnet-evm/tree/avalancheacademystartadJ74) | | | Yes |
| ava-labs/avalanche-cli | [v1.4.1](https://github.com/ava-labs/avalanche-cli/releases/tag/v1.4.1) | [v1.4.1adJ74](https://github.com/vtamara/avalancha-cli/tree/v1.4.1adJ74) | `scripts/build.sh` requires `ulimit -d 4000000` | [1539](https://github.com/ava-labs/avalanche-cli/pull/1539) | No yet |



