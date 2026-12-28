# Changelog

## 9.0.0

### Major Changes

- [#307](https://github.com/lifinance/data-types/pull/307) [`8bc99e2`](https://github.com/lifinance/data-types/commit/8bc99e26eeda6777ded267793ff1092c446d7da6) Thanks [@thesems](https://github.com/thesems)! - Remove the deprecated chain Abstract (`ABS`, 2741): its chain definition, foundry name, multicall address, and its `ETH`, `USDT`, `USDCe` and `WETH` entries plus its wrapped token. The chain shut down on 2026-12-15.
  Requires `@lifi/types` 21.0.0, which removes `ChainId.ABS` and `ChainKey.ABS`.

## 8.3.0

### Minor Changes

- [#308](https://github.com/lifinance/data-types/pull/308) [`2f468c6`](https://github.com/lifinance/data-types/commit/2f468c6637a89a0038d3f6163f6f62949be4ab90) Thanks [@thesems](https://github.com/thesems)! - Add Circle EURC on Stellar Testnet (`ChainId.XLMT`).

## 8.2.0

### Minor Changes

- [#304](https://github.com/lifinance/data-types/pull/304) [`a36d9d3`](https://github.com/lifinance/data-types/commit/a36d9d3497fb3d4e59be6e85858614eca7fb2edb) Thanks [@jamado95](https://github.com/jamado95)! - Add the Alpen chain.

## 8.1.0

### Minor Changes

- [#302](https://github.com/lifinance/data-types/pull/302) [`3aa89f6`](https://github.com/lifinance/data-types/commit/3aa89f6e313e1eae5da8f2ae02f3632f23162e62) Thanks [@thesems](https://github.com/thesems)! - Add the Stellar Testnet chain (`ChainId.XLMT`) with native XLM and Circle USDC.

## 8.0.0

### Major Changes

- [#293](https://github.com/lifinance/data-types/pull/293) [`94a3978`](https://github.com/lifinance/data-types/commit/94a397801debd9d25cd49a9ca86637d28584697f) Thanks [@melianessa](https://github.com/melianessa)! - Remove the deprecated chains Moonbeam (1284), Boba (288), BOB (60808), opBNB (204), Lens (232), Blast (81457), Gravity (1625) and Lisk (1135): their chain definitions, multicall addresses, foundry names, per-chain coin entries and wrapped tokens. Fusion (32659) loses its multicall address and foundry name; its chain definition was already gone.
  Remove the coins that only these chains carried: `GLMR`, `FSN`, `USDB` and `GHO`.

## 7.2.2

### Patch Changes

- [#295](https://github.com/lifinance/data-types/pull/295) [`f900bdd`](https://github.com/lifinance/data-types/commit/f900bdd59c55ea6b24138715d509e6bb09247dcb) Thanks [@melianessa](https://github.com/melianessa)! - Replace or remove public RPC URLs that no longer work:
  
  - XDC: replace `https://rpc.xdcrpc.com` (HTTP 429 on most calls, about 1,000 blocks behind the head) with `https://rpc.ankr.com/xdc` and `https://xdc.public-rpc.com`.
  - Mode: replace `https://mainnet.mode.network` (incomplete TLS certificate chain) with `https://1rpc.io/mode`.
  - World Chain: replace `https://worldchain-mainnet.gateway.tenderly.co` (HTTP 404) with `https://480.rpc.thirdweb.com`.
  - Mantle: remove `https://mantle.public-rpc.com` ("API key disabled").
  - Kaia: remove `https://klaytn.drpc.org` (the free plan does not serve `eth_getBlockByNumber` or `eth_getLogs`).
  - Stellar: remove `https://stellar-soroban-public.nodies.app` (HTTP 404 "Unsupported path").

- [#289](https://github.com/lifinance/data-types/pull/289) [`e04e4e2`](https://github.com/lifinance/data-types/commit/e04e4e20b8e07308b1503f714903738c4006fb5b) Thanks [@philippzentner](https://github.com/philippzentner)! - Upgrade vitest to 5.1.0 and add a `test:affected` script that reruns only the specs affected by changes since the last run. Dev tooling only; the published code is unchanged.

## 7.2.1

### Patch Changes

- [#290](https://github.com/lifinance/data-types/pull/290) [`ab95c10`](https://github.com/lifinance/data-types/commit/ab95c10788271ebe0546ae295d7cb734c18390ea) Thanks [@melianessa](https://github.com/melianessa)! - Add the public Elysium RPC (`https://rpc.elysium.kinetiq.xyz`), which Kinetiq opened at the mainnet launch. The Elysium chain had no RPC URL before.

## 7.2.0

### Minor Changes

- [#287](https://github.com/lifinance/data-types/pull/287) [`4046869`](https://github.com/lifinance/data-types/commit/4046869e9d7ecb2525ea88bff2661531f081205f) Thanks [@thesems](https://github.com/thesems)! - Add the Elysium chain (`ChainId.ELY`): chain entry, Multicall3, foundry name and HYPE, WHYPE and USDC.e tokens.

## 7.1.6

### Patch Changes

- [#283](https://github.com/lifinance/data-types/pull/283) [`91a4889`](https://github.com/lifinance/data-types/commit/91a488951c9625cd13d9c7ef55d72f7882551168) Thanks [@maxklenk](https://github.com/maxklenk)! - Fix the EIP-55 checksum of the USDT0 address on Rootstock, which was mis-cased and rejected by address lookups that compare verbatim.

## 7.1.5

### Patch Changes

- [#281](https://github.com/lifinance/data-types/pull/281) [`19fb4ce`](https://github.com/lifinance/data-types/commit/19fb4ce57f6fba7d0648cac4de3d5d579b8711fd) Thanks [@melianessa](https://github.com/melianessa)! - Switch the Zcash block explorer to CipherScan, with 3xpl as the second entry. The previous explorer routes transactions at `/transactions/`, so `/tx/{hash}` links returned 404, and it does not show Ironwood (v6) shielded value.

## 7.1.4

### Patch Changes

- [#279](https://github.com/lifinance/data-types/pull/279) [`95902b5`](https://github.com/lifinance/data-types/commit/95902b52c2108e608dfd005c4a35617ab90428a7) Thanks [@chybisov](https://github.com/chybisov)! - Build with TypeScript 7, and stop publishing the compiled spec files (the package no longer contains test files).

## Older releases (standard-version)

### [7.1.3](https://github.com/lifinance/data-types/compare/v7.1.2...v7.1.3) (2026-09-15)

### [7.1.2](https://github.com/lifinance/data-types/compare/v7.1.1...v7.1.2) (2026-09-15)

### [7.1.1](https://github.com/lifinance/data-types/compare/v7.1.0...v7.1.1) (2026-09-04)


### Bug Fixes

* **coins:** correct World Chain USDC to native Circle USDC ([#272](https://github.com/lifinance/data-types/issues/272)) ([ac19918](https://github.com/lifinance/data-types/commit/ac19918d2cb8d26cb48dbe1fba7162c83ef13f15))

## [7.1.0](https://github.com/lifinance/data-types/compare/v7.0.1...v7.1.0) (2026-08-27)


### Features

* add new chain Ethereum Sepolia Testnet ([#271](https://github.com/lifinance/data-types/issues/271)) ([c4b1313](https://github.com/lifinance/data-types/commit/c4b131338a56fa0dc99285bde394a5a30e58c87d))

### [7.0.1](https://github.com/lifinance/data-types/compare/v7.0.0...v7.0.1) (2026-08-10)


### Bug Fixes

* **coins:** remove invalid USDCe address on MegaETH ([#270](https://github.com/lifinance/data-types/issues/270)) ([bf9d5c3](https://github.com/lifinance/data-types/commit/bf9d5c318b6307707bdce189a6cb710036ef4bc0))
* correct chain name Nibiru ([#226](https://github.com/lifinance/data-types/issues/226)) ([8e79c5d](https://github.com/lifinance/data-types/commit/8e79c5d911c30baace5766258489f827f046232a))

## [7.0.0](https://github.com/lifinance/data-types/compare/v6.83.0...v7.0.0) (2026-08-05)


### ⚠ BREAKING CHANGES

* remove deprecated chains Taiko, Swellchain, Corn, Superposition, Sophon, Botanix (#268)

### Features

* remove deprecated chains Taiko, Swellchain, Corn, Superposition, Sophon, Botanix ([#268](https://github.com/lifinance/data-types/issues/268)) ([02d14e6](https://github.com/lifinance/data-types/commit/02d14e6a41435d38ccd6e24dbf34405697ba7112))

## [6.83.0](https://github.com/lifinance/data-types/compare/v6.82.4...v6.83.0) (2026-07-16)


### Features

* add new chain Injective ([#262](https://github.com/lifinance/data-types/issues/262)) ([e1ae7d5](https://github.com/lifinance/data-types/commit/e1ae7d5c269d0ed224637f0fbd0753b1455c16d5))

### [6.82.4](https://github.com/lifinance/data-types/compare/v6.82.3...v6.82.4) (2026-07-01)

### [6.82.3](https://github.com/lifinance/data-types/compare/v6.82.2...v6.82.3) (2026-07-01)

### [6.82.2](https://github.com/lifinance/data-types/compare/v6.82.1...v6.82.2) (2026-06-25)

### [6.82.1](https://github.com/lifinance/data-types/compare/v6.82.0...v6.82.1) (2026-06-19)

## [6.82.0](https://github.com/lifinance/data-types/compare/v6.81.1...v6.82.0) (2026-06-18)


### Features

* add new chain Outlaw ([#255](https://github.com/lifinance/data-types/issues/255)) ([f894033](https://github.com/lifinance/data-types/commit/f894033be66929df3a14f4bad4afba2bd31a070d))

### [6.81.1](https://github.com/lifinance/data-types/compare/v6.81.0...v6.81.1) (2026-06-04)

## [6.81.0](https://github.com/lifinance/data-types/compare/v6.80.1...v6.81.0) (2026-06-04)


### Features

* add new chain Arc ([#256](https://github.com/lifinance/data-types/issues/256)) ([419bf93](https://github.com/lifinance/data-types/commit/419bf93c21feed0b18bf1ba7074db78d7891a0c3))

### [6.80.1](https://github.com/lifinance/data-types/compare/v6.80.0...v6.80.1) (2026-05-21)

## [6.80.0](https://github.com/lifinance/data-types/compare/v6.79.1...v6.80.0) (2026-05-14)


### Features

* Add Somnia chain ([#253](https://github.com/lifinance/data-types/issues/253)) ([7e7e46a](https://github.com/lifinance/data-types/commit/7e7e46ab01ab1c5c3073a8c7396d5ccb7db8b11c))

### [6.79.1](https://github.com/lifinance/data-types/compare/v6.79.0...v6.79.1) (2026-04-29)

## [6.79.0](https://github.com/lifinance/data-types/compare/v6.78.1...v6.79.0) (2026-04-29)


### Features

* add new chain Lighter ([#251](https://github.com/lifinance/data-types/issues/251)) ([3b8ee73](https://github.com/lifinance/data-types/commit/3b8ee73bae3d22593e2421e6ab3bb0919d34e1cf))

### [6.78.1](https://github.com/lifinance/data-types/compare/v6.78.0...v6.78.1) (2026-04-20)

## [6.78.0](https://github.com/lifinance/data-types/compare/v6.77.3...v6.78.0) (2026-04-15)


### Features

* add new chain Pharos Mainnet ([#249](https://github.com/lifinance/data-types/issues/249)) ([5485b1b](https://github.com/lifinance/data-types/commit/5485b1becf6869c757af2dcea478ee54afa18be2))


### Bug Fixes

* **security:** AI Fix for 3rd party Github Actions should be pinned ([#248](https://github.com/lifinance/data-types/issues/248)) ([952b43a](https://github.com/lifinance/data-types/commit/952b43a1504cfea8a3da491539e0f4dff1f4938f))

### [6.77.3](https://github.com/lifinance/data-types/compare/v6.77.2...v6.77.3) (2026-04-09)

### [6.77.2](https://github.com/lifinance/data-types/compare/v6.77.1...v6.77.2) (2026-04-09)

### [6.77.1](https://github.com/lifinance/data-types/compare/v6.77.0...v6.77.1) (2026-04-02)

## [6.77.0](https://github.com/lifinance/data-types/compare/v6.76.0...v6.77.0) (2026-04-01)


### Features

* add custom solana priority fee ([#244](https://github.com/lifinance/data-types/issues/244)) ([8ebcd6e](https://github.com/lifinance/data-types/commit/8ebcd6e0b048a8d089242dee8fad69ce371494f9))

## [6.76.0](https://github.com/lifinance/data-types/compare/v6.75.0...v6.76.0) (2026-04-01)


### Features

* add new chains Base Sepolia and Arbitrum Sepolia ([#243](https://github.com/lifinance/data-types/issues/243)) ([e541219](https://github.com/lifinance/data-types/commit/e54121988221c148107ceb5288014e94d9045068))

## [6.75.0](https://github.com/lifinance/data-types/compare/v6.74.0...v6.75.0) (2026-04-01)


### Features

* update 0g foundry name ([#242](https://github.com/lifinance/data-types/issues/242)) ([e19eba7](https://github.com/lifinance/data-types/commit/e19eba7ec4b7168ddf35a9798a43d8e6210ce1fc))

## [6.74.0](https://github.com/lifinance/data-types/compare/v6.73.1...v6.74.0) (2026-03-30)


### Features

* add weth to opst ([#241](https://github.com/lifinance/data-types/issues/241)) ([8ded7d0](https://github.com/lifinance/data-types/commit/8ded7d02b1cf6451cec7f2cfb940f90c78d35c0d))

### [6.73.1](https://github.com/lifinance/data-types/compare/v6.73.0...v6.73.1) (2026-03-30)

## [6.73.0](https://github.com/lifinance/data-types/compare/v6.72.0...v6.73.0) (2026-03-26)


### Features

* add new chain Arbitrum Nova ([#239](https://github.com/lifinance/data-types/issues/239)) ([5e0708b](https://github.com/lifinance/data-types/commit/5e0708bcb947a3d4cb01321f0f6caa9911ea60d2))

## [6.72.0](https://github.com/lifinance/data-types/compare/v6.71.0...v6.72.0) (2026-03-26)


### Features

* update @lifi/types to 17.71.0 ([#238](https://github.com/lifinance/data-types/issues/238)) ([d645567](https://github.com/lifinance/data-types/commit/d64556741f22f2d31b872aa8036385ba9b28ffcb))

## [6.71.0](https://github.com/lifinance/data-types/compare/v6.70.0...v6.71.0) (2026-03-26)


### Features

* add 0G chain ([#237](https://github.com/lifinance/data-types/issues/237)) ([73de06d](https://github.com/lifinance/data-types/commit/73de06d1fcdcc637c9b2e34aee8f7f945ad4929c))

## [6.70.0](https://github.com/lifinance/data-types/compare/v6.69.0...v6.70.0) (2026-03-24)


### Features

* add stellar support ([#236](https://github.com/lifinance/data-types/issues/236)) ([0d749d1](https://github.com/lifinance/data-types/commit/0d749d13687ec32c08e59339cf016fd93d063851))

## [6.69.0](https://github.com/lifinance/data-types/compare/v6.68.0...v6.69.0) (2026-03-19)


### Features

* add Arc Testnet ([#235](https://github.com/lifinance/data-types/issues/235)) ([e83f165](https://github.com/lifinance/data-types/commit/e83f16543387ea71f24c62e57775dd57d4df9b71))

## [6.68.0](https://github.com/lifinance/data-types/compare/v6.67.0...v6.68.0) (2026-03-18)


### Features

* update tempo chains and coins ([#234](https://github.com/lifinance/data-types/issues/234)) ([b44f0ab](https://github.com/lifinance/data-types/commit/b44f0abd4f32e8623e59a544c658ba6915679bcd))

## [6.67.0](https://github.com/lifinance/data-types/compare/v6.66.0...v6.67.0) (2026-03-16)


### Features

* add stable frxUSD to STA chain ([#233](https://github.com/lifinance/data-types/issues/233)) ([10a28ad](https://github.com/lifinance/data-types/commit/10a28ad25404f854479270ddb8f339e830398fb7))

## [6.66.0](https://github.com/lifinance/data-types/compare/v6.65.0...v6.66.0) (2026-03-16)


### Features

* add frxUSD and correct frxETH ([#232](https://github.com/lifinance/data-types/issues/232)) ([0be142c](https://github.com/lifinance/data-types/commit/0be142cf293746c7ecba5149401c25b018e3e8d0))

## [6.65.0](https://github.com/lifinance/data-types/compare/v6.64.0...v6.65.0) (2026-03-16)


### Features

* add frxETH to coins ([#231](https://github.com/lifinance/data-types/issues/231)) ([e50dccd](https://github.com/lifinance/data-types/commit/e50dccd53d57aa155bc759e13b3e9efce8a25362))

## [6.64.0](https://github.com/lifinance/data-types/compare/v6.63.1...v6.64.0) (2026-03-09)


### Features

* add tempo chain and coin support ([#230](https://github.com/lifinance/data-types/issues/230)) ([eba5ad2](https://github.com/lifinance/data-types/commit/eba5ad2675bdec167f6317adc7be8def8fd9c959))

### [6.63.1](https://github.com/lifinance/data-types/compare/v6.63.0...v6.63.1) (2026-02-27)

## [6.63.0](https://github.com/lifinance/data-types/compare/v6.62.0...v6.63.0) (2026-02-25)


### Features

* add fogo chain ([#218](https://github.com/lifinance/data-types/issues/218)) ([9cf333f](https://github.com/lifinance/data-types/commit/9cf333f96c2f4beb035ad9335b25213bf961b87a))

## [6.62.0](https://github.com/lifinance/data-types/compare/v6.61.1...v6.62.0) (2026-02-25)


### Features

* add morph chain and coins ([#229](https://github.com/lifinance/data-types/issues/229)) ([6f5f740](https://github.com/lifinance/data-types/commit/6f5f740083b1ec890670766b8089e665f198d6d0))

### [6.61.1](https://github.com/lifinance/data-types/compare/v6.61.0...v6.61.1) (2026-02-23)


### Bug Fixes

* telos logo ([#228](https://github.com/lifinance/data-types/issues/228)) ([7d65047](https://github.com/lifinance/data-types/commit/7d650475125879059840e1e11945f08da6668577))

## [6.61.0](https://github.com/lifinance/data-types/compare/v6.60.1...v6.61.0) (2026-02-13)


### Features

* zcash ([#227](https://github.com/lifinance/data-types/issues/227)) ([30e55b1](https://github.com/lifinance/data-types/commit/30e55b1c61426071e8925feb0d650f9ad24bbaa8))

### [6.60.1](https://github.com/lifinance/data-types/compare/v6.60.0...v6.60.1) (2026-02-10)

## [6.60.0](https://github.com/lifinance/data-types/compare/v6.59.0...v6.60.0) (2026-02-05)


### Features

* use seiscan.io as the main block explorer for SEI ([#224](https://github.com/lifinance/data-types/issues/224)) ([04d74ca](https://github.com/lifinance/data-types/commit/04d74ca0a0d19f452743f1c54dba15a778cf1785))

## [6.59.0](https://github.com/lifinance/data-types/compare/v6.58.0...v6.59.0) (2026-01-29)


### Features

* add jovay chain and tokens ([#205](https://github.com/lifinance/data-types/issues/205)) ([7cbcf99](https://github.com/lifinance/data-types/commit/7cbcf9904a4ec4bf9347bb49ae50a501cb8f532a))

## [6.58.0](https://github.com/lifinance/data-types/compare/v6.57.1...v6.58.0) (2026-01-27)


### Features

* update Telos token addresses and scan urls ([#222](https://github.com/lifinance/data-types/issues/222)) ([bf6da02](https://github.com/lifinance/data-types/commit/bf6da02a2893ce838ab8d8d90a1d4f2fb9daf87b))

### [6.57.1](https://github.com/lifinance/data-types/compare/v6.57.0...v6.57.1) (2026-01-26)


### Bug Fixes

* correct ETH token on Telos ([#221](https://github.com/lifinance/data-types/issues/221)) ([e5fe2f1](https://github.com/lifinance/data-types/commit/e5fe2f106bba6ba380a019f82fb9d6d2c68c3324))

## [6.57.0](https://github.com/lifinance/data-types/compare/v6.56.0...v6.57.0) (2026-01-26)


### Features

* update Telos token addresses ([#220](https://github.com/lifinance/data-types/issues/220)) ([a875395](https://github.com/lifinance/data-types/commit/a875395528d2dedffe29bb44448626613928f82c))

## [6.56.0](https://github.com/lifinance/data-types/compare/v6.55.2...v6.56.0) (2026-01-23)


### Features

* add telo tokens ([#219](https://github.com/lifinance/data-types/issues/219)) ([116de86](https://github.com/lifinance/data-types/commit/116de860800516e15831a7295038d0275d3a13f8))

### [6.55.2](https://github.com/lifinance/data-types/compare/v6.55.1...v6.55.2) (2026-01-20)


### Bug Fixes

* missing address added ([#217](https://github.com/lifinance/data-types/issues/217)) ([8192322](https://github.com/lifinance/data-types/commit/81923224a4622de0597b9a3f847b12bf44097950))

### [6.55.1](https://github.com/lifinance/data-types/compare/v6.55.0...v6.55.1) (2026-01-20)

## [6.55.0](https://github.com/lifinance/data-types/compare/v6.54.1...v6.55.0) (2026-01-16)


### Features

* update USDm name to MegaUSD ([#215](https://github.com/lifinance/data-types/issues/215)) ([e7022ef](https://github.com/lifinance/data-types/commit/e7022efa99fa15305226cc2261670492ccd9e87e))

### [6.54.1](https://github.com/lifinance/data-types/compare/v6.54.0...v6.54.1) (2026-01-15)


### Bug Fixes

* correct WETH on MegaETH chain ([#214](https://github.com/lifinance/data-types/issues/214)) ([23e74a9](https://github.com/lifinance/data-types/commit/23e74a9950fefbeb004938b0089ed94225ba1252))

## [6.54.0](https://github.com/lifinance/data-types/compare/v6.53.0...v6.54.0) (2026-01-14)


### Features

* correct main version ([#213](https://github.com/lifinance/data-types/issues/213)) ([1372751](https://github.com/lifinance/data-types/commit/13727515a1c1e8f2d9a2a446c1a9b97bd88ef9f8))
* update botanix token ([#212](https://github.com/lifinance/data-types/issues/212)) ([8138118](https://github.com/lifinance/data-types/commit/8138118eee2a0af69d57934a2273179f646efaf1))

## [6.54.0](https://github.com/lifinance/data-types/compare/v6.53.0...v6.54.0) (2026-01-14)


### Features

* update botanix token ([#212](https://github.com/lifinance/data-types/issues/212)) ([8138118](https://github.com/lifinance/data-types/commit/8138118eee2a0af69d57934a2273179f646efaf1))

## [6.53.0](https://github.com/lifinance/data-types/compare/v6.52.0...v6.53.0) (2026-01-14)


### Features

* correct usdce token on botanix chain ([#211](https://github.com/lifinance/data-types/issues/211)) ([98ccdea](https://github.com/lifinance/data-types/commit/98ccdea242067f2dfccb9f70c4a807a8ca819805))

## [6.52.0](https://github.com/lifinance/data-types/compare/v6.51.0...v6.52.0) (2026-01-13)


### Features

* add Botanix support ([#210](https://github.com/lifinance/data-types/issues/210)) ([fefdf49](https://github.com/lifinance/data-types/commit/fefdf49f50ac02ed6d4ebde2ecbe9c49333af7ef))

## [6.51.0](https://github.com/lifinance/data-types/compare/v6.50.0...v6.51.0) (2026-01-12)


### Features

* add USDm stablecoin and USDT0 to MegaETH ([#209](https://github.com/lifinance/data-types/issues/209)) ([b00e558](https://github.com/lifinance/data-types/commit/b00e55805e1f6a3594e75c566d5b2b4d13744646))

## [6.50.0](https://github.com/lifinance/data-types/compare/v6.49.0...v6.50.0) (2025-12-23)


### Features

* add extra fraxtal rpc ([#203](https://github.com/lifinance/data-types/issues/203)) ([ea73c89](https://github.com/lifinance/data-types/commit/ea73c89522bfabfff0449f9c451e1989941280b8))
* update mantis rpc ([#208](https://github.com/lifinance/data-types/issues/208)) ([b63f6c8](https://github.com/lifinance/data-types/commit/b63f6c87294b727491acc02a6a6e09c61c070521))

## [6.49.0](https://github.com/lifinance/data-types/compare/v6.48.1...v6.49.0) (2025-12-22)


### Features

* update megaeth chain information ([#207](https://github.com/lifinance/data-types/issues/207)) ([ec4b2e2](https://github.com/lifinance/data-types/commit/ec4b2e2a0f9cc092ce93a17d0689c0f999283269))

### [6.48.1](https://github.com/lifinance/data-types/compare/v6.48.0...v6.48.1) (2025-12-16)


### Bug Fixes

* enable bsc relayer ([#206](https://github.com/lifinance/data-types/issues/206)) ([346dde1](https://github.com/lifinance/data-types/commit/346dde18c57f10cf1945a2d3a710e01f6728159c))

## [6.48.0](https://github.com/lifinance/data-types/compare/v6.47.0...v6.48.0) (2025-12-15)


### Features

* correct usdf decimal ([#204](https://github.com/lifinance/data-types/issues/204)) ([78cc0fd](https://github.com/lifinance/data-types/commit/78cc0fda98a522fe564df43a57ae01fa89e90b26))

## [6.47.0](https://github.com/lifinance/data-types/compare/v6.46.1...v6.47.0) (2025-12-04)


### Features

* add stable assets ([#202](https://github.com/lifinance/data-types/issues/202)) ([eff2d32](https://github.com/lifinance/data-types/commit/eff2d32af489f0e5003e4a9f3ff29293c9b5cb10))

### [6.46.1](https://github.com/lifinance/data-types/compare/v6.46.0...v6.46.1) (2025-12-03)

## [6.46.0](https://github.com/lifinance/data-types/compare/v6.45.0...v6.46.0) (2025-12-02)


### Features

* set internal megaETH rpc ([#200](https://github.com/lifinance/data-types/issues/200)) ([0111215](https://github.com/lifinance/data-types/commit/0111215f4d50b1bcc0c60b665d04c409f3844d11))

## [6.45.0](https://github.com/lifinance/data-types/compare/v6.44.0...v6.45.0) (2025-12-01)


### Features

* add megaeth chain ([#199](https://github.com/lifinance/data-types/issues/199)) ([2a98c3f](https://github.com/lifinance/data-types/commit/2a98c3fc3fda8bbb5696e9dd4abb07336907e172))

## [6.44.0](https://github.com/lifinance/data-types/compare/v6.43.3...v6.44.0) (2025-11-28)


### Features

* add Stable chain ([#193](https://github.com/lifinance/data-types/issues/193)) ([ba5a592](https://github.com/lifinance/data-types/commit/ba5a5925f50e946dd6b90f02bb6c7dc9778d72b1))

### [6.43.3](https://github.com/lifinance/data-types/compare/v6.43.2...v6.43.3) (2025-11-27)


### Features

* major asset tagging ([#198](https://github.com/lifinance/data-types/issues/198)) ([3ed576f](https://github.com/lifinance/data-types/commit/3ed576f26171cb35fd20827c0e8eac7afdd14594))
* update imx logo ([#197](https://github.com/lifinance/data-types/issues/197)) ([403d47c](https://github.com/lifinance/data-types/commit/403d47ce686be9f4c53a034c608525871bdfa6e4))

### [6.43.2](https://github.com/lifinance/data-types/compare/v6.43.1...v6.43.2) (2025-11-24)

### [6.43.1](https://github.com/lifinance/data-types/compare/v6.43.0...v6.43.1) (2025-11-24)

## [6.43.0](https://github.com/lifinance/data-types/compare/v6.42.1...v6.43.0) (2025-11-21)


### Features

* add Plume USDC ([#191](https://github.com/lifinance/data-types/issues/191)) ([e102c53](https://github.com/lifinance/data-types/commit/e102c53d45181f8b6661d1b298ab3b46d78e9691))
* update monad explorer ([#194](https://github.com/lifinance/data-types/issues/194)) ([e2dd7c4](https://github.com/lifinance/data-types/commit/e2dd7c4306b300d83b6a8597e8fc3f2754c3aa9b))


### Bug Fixes

* update monad rpc url ([15638a3](https://github.com/lifinance/data-types/commit/15638a3fc824b54fb9b3adfa8f529235b7ad632a))

### [6.42.1](https://github.com/lifinance/data-types/compare/v6.42.0...v6.42.1) (2025-10-31)

## [6.42.0](https://github.com/lifinance/data-types/compare/v6.41.2...v6.42.0) (2025-10-30)


### Features

* update polygon zkEVM explorer url ([#187](https://github.com/lifinance/data-types/issues/187)) ([fae9403](https://github.com/lifinance/data-types/commit/fae94031f90617c767a7a246f343e9ca8e2cbea3))


### Bug Fixes

* change invalid rpcs ([#188](https://github.com/lifinance/data-types/issues/188)) ([ea2acdf](https://github.com/lifinance/data-types/commit/ea2acdf3cbdcc30aa8efd2fc6469d1f9b174542d))

### [6.41.2](https://github.com/lifinance/data-types/compare/v6.41.1...v6.41.2) (2025-10-23)

### [6.41.1](https://github.com/lifinance/data-types/compare/v6.41.0...v6.41.1) (2025-10-17)

## [6.41.0](https://github.com/lifinance/data-types/compare/v6.40.0...v6.41.0) (2025-10-15)


### Features

* add Monad chain ([#184](https://github.com/lifinance/data-types/issues/184)) ([8963a18](https://github.com/lifinance/data-types/commit/8963a1862bdae5bc587db16ffa79c2f499889dd6))

## [6.40.0](https://github.com/lifinance/data-types/compare/v6.39.1...v6.40.0) (2025-10-06)


### Features

* add hemi chain ([#181](https://github.com/lifinance/data-types/issues/181)) ([4250587](https://github.com/lifinance/data-types/commit/425058773a054cb87844c916394c3ce3693b3a81))

### [6.39.1](https://github.com/lifinance/data-types/compare/v6.39.0...v6.39.1) (2025-09-30)

## [6.39.0](https://github.com/lifinance/data-types/compare/v6.38.0...v6.39.0) (2025-09-25)


### Features

* add flow chain ([#180](https://github.com/lifinance/data-types/issues/180)) ([407bb24](https://github.com/lifinance/data-types/commit/407bb246716b28145b085d753775f7d6b04f4ca4))

## [6.38.0](https://github.com/lifinance/data-types/compare/v6.37.0...v6.38.0) (2025-09-22)


### Features

* add foundry chain name mapping ([#178](https://github.com/lifinance/data-types/issues/178)) ([39f38c4](https://github.com/lifinance/data-types/commit/39f38c408381d0432be02ba2edf2753a3c19c704))
* add more plasma tokens ([#179](https://github.com/lifinance/data-types/issues/179)) ([fb581f2](https://github.com/lifinance/data-types/commit/fb581f24d27af7e400fb940002d16f7fb6d3bfd8))

## [6.37.0](https://github.com/lifinance/data-types/compare/v6.36.0...v6.37.0) (2025-09-19)


### Features

* add plasma coin and wrapped plasma coin ([#175](https://github.com/lifinance/data-types/issues/175)) ([8991385](https://github.com/lifinance/data-types/commit/8991385f13a3b9008510572c182d3674ebf792f6))

## [6.36.0](https://github.com/lifinance/data-types/compare/v6.35.2...v6.36.0) (2025-09-18)


### Features

* Add USDC on HyperEVM ([#177](https://github.com/lifinance/data-types/issues/177)) ([ea09dfc](https://github.com/lifinance/data-types/commit/ea09dfc781408c80880c946c806d472a768b992c))

### [6.35.2](https://github.com/lifinance/data-types/compare/v6.35.1...v6.35.2) (2025-09-08)

### [6.35.1](https://github.com/lifinance/data-types/compare/v6.35.0...v6.35.1) (2025-09-08)


### Bug Fixes

* update main solana explorer ([#171](https://github.com/lifinance/data-types/issues/171)) ([c0f54b2](https://github.com/lifinance/data-types/commit/c0f54b2f935ba8018ec26e8dbb7a6240d73c69e0))

## [6.35.0](https://github.com/lifinance/data-types/compare/v6.34.0...v6.35.0) (2025-08-29)


### Features

* add types with tron ([#162](https://github.com/lifinance/data-types/issues/162)) ([d901913](https://github.com/lifinance/data-types/commit/d9019134e6a9f32f9d64f6a9ce3d79cfbdea1ef4))

## [6.34.0](https://github.com/lifinance/data-types/compare/v6.33.0...v6.34.0) (2025-08-28)


### Features

* update kaia chain and coin ([#170](https://github.com/lifinance/data-types/issues/170)) ([a455ace](https://github.com/lifinance/data-types/commit/a455ace224c4bc59bee7df7580fe09e854bc3301))

## [6.33.0](https://github.com/lifinance/data-types/compare/v6.32.0...v6.33.0) (2025-08-27)


### Features

* update types to v17.34.0 ([#168](https://github.com/lifinance/data-types/issues/168)) ([9d93ea9](https://github.com/lifinance/data-types/commit/9d93ea9e18b60fe7e48200f6d7a7c131e1f9a33c))

## [6.32.0](https://github.com/lifinance/data-types/compare/v6.31.0...v6.32.0) (2025-08-27)


### Features

* update types to v17.33.0 ([#167](https://github.com/lifinance/data-types/issues/167)) ([98b789c](https://github.com/lifinance/data-types/commit/98b789c16185ed8bb6434a5384f0a69f2e31786b))

## [6.31.0](https://github.com/lifinance/data-types/compare/v6.30.0...v6.31.0) (2025-08-22)


### Features

* make wallet balance amount as string ([#166](https://github.com/lifinance/data-types/issues/166)) ([2cb33bb](https://github.com/lifinance/data-types/commit/2cb33bb1bac1a9228fb80dabe1e14c5b5fe6724b))

## [6.30.0](https://github.com/lifinance/data-types/compare/v6.29.3...v6.30.0) (2025-08-22)


### Features

* update wklay and klay icon url ([#163](https://github.com/lifinance/data-types/issues/163)) ([cec3f83](https://github.com/lifinance/data-types/commit/cec3f83c864aff8df9d7d9fc929d867e2efd294b))

### [6.29.3](https://github.com/lifinance/data-types/compare/v6.29.2...v6.29.3) (2025-08-22)


### Bug Fixes

* remove duplicated frxETH ([#165](https://github.com/lifinance/data-types/issues/165)) ([1e7a75c](https://github.com/lifinance/data-types/commit/1e7a75c6d161087b2b654f21548cffdfd8afdbc9))

### [6.29.2](https://github.com/lifinance/data-types/compare/v6.29.1...v6.29.2) (2025-08-22)


### Bug Fixes

* update fraxtal native token ([#164](https://github.com/lifinance/data-types/issues/164)) ([53e44fc](https://github.com/lifinance/data-types/commit/53e44fccd4cf225adafb4934edde454bd3035f33))

### [6.29.1](https://github.com/lifinance/data-types/compare/v6.29.0...v6.29.1) (2025-08-20)


### Bug Fixes

* update fraxtal tokens ([#161](https://github.com/lifinance/data-types/issues/161)) ([e129b05](https://github.com/lifinance/data-types/commit/e129b0587bf23a05f84d74a5732982c9324def60))

## [6.29.0](https://github.com/lifinance/data-types/compare/v6.28.1...v6.29.0) (2025-08-20)


### Features

* correct usdc address for celo ([#160](https://github.com/lifinance/data-types/issues/160)) ([e0fe20a](https://github.com/lifinance/data-types/commit/e0fe20a9749789b5f41936163312c2dd3248670b))

### [6.28.1](https://github.com/lifinance/data-types/compare/v6.28.0...v6.28.1) (2025-08-12)


### Bug Fixes

* remove USDC.n from SEI ([#158](https://github.com/lifinance/data-types/issues/158)) ([502728d](https://github.com/lifinance/data-types/commit/502728de21eedf0d13f1e6bbb263b567d1593698))

## [6.28.0](https://github.com/lifinance/data-types/compare/v6.27.2...v6.28.0) (2025-08-08)


### Features

* add sophon chain ([#157](https://github.com/lifinance/data-types/issues/157)) ([d517c2b](https://github.com/lifinance/data-types/commit/d517c2b126853bd28e2be5c760f9fc7203ec9469))

### [6.27.2](https://github.com/lifinance/data-types/compare/v6.27.1...v6.27.2) (2025-08-06)


### Bug Fixes

* Update Katana block explorer ([#156](https://github.com/lifinance/data-types/issues/156)) ([14d6ecc](https://github.com/lifinance/data-types/commit/14d6ecc818e842006854753d6d7944b991c553dc))

### [6.27.1](https://github.com/lifinance/data-types/compare/v6.27.0...v6.27.1) (2025-07-31)


### Bug Fixes

* **IMX:** remove dead explorer url ([#155](https://github.com/lifinance/data-types/issues/155)) ([de67471](https://github.com/lifinance/data-types/commit/de67471e4cb07b1b16e48b5e93dd9ec938f98622))

## [6.27.0](https://github.com/lifinance/data-types/compare/v6.26.0...v6.27.0) (2025-07-28)


### Features

* add usdt0 ([#153](https://github.com/lifinance/data-types/issues/153)) ([9413f6e](https://github.com/lifinance/data-types/commit/9413f6ebd6f4e4f11c341f6cbd912ff43dab08d1))

## [6.26.0](https://github.com/lifinance/data-types/compare/v6.25.0...v6.26.0) (2025-07-24)


### Features

* **coins:** update several USDC's ([#154](https://github.com/lifinance/data-types/issues/154)) ([382553b](https://github.com/lifinance/data-types/commit/382553b1a2e151a57080799ccbd0aca80937d9b2))

## [6.25.0](https://github.com/lifinance/data-types/compare/v6.24.0...v6.25.0) (2025-07-24)


### Features

* add hyperliquid support ([#152](https://github.com/lifinance/data-types/issues/152)) ([48c63dd](https://github.com/lifinance/data-types/commit/48c63dd230bd413d52bf1dc43bad6e7ac26a82d0))

## [6.24.0](https://github.com/lifinance/data-types/compare/v6.23.0...v6.24.0) (2025-07-21)


### Features

* enrich token ([#122](https://github.com/lifinance/data-types/issues/122)) ([829f0c0](https://github.com/lifinance/data-types/commit/829f0c0c2c90bfb87fa760e9b9884f059b805b80))

## [6.23.0](https://github.com/lifinance/data-types/compare/v6.22.0...v6.23.0) (2025-07-16)


### Features

* add Plume chain ([#151](https://github.com/lifinance/data-types/issues/151)) ([2b1e88d](https://github.com/lifinance/data-types/commit/2b1e88dbec39b4cbc15515c891fb6a8c0391d152))

## [6.22.0](https://github.com/lifinance/data-types/compare/v6.21.0...v6.22.0) (2025-07-11)


### Features

* add Ronin chain ([#150](https://github.com/lifinance/data-types/issues/150)) ([b0af5f1](https://github.com/lifinance/data-types/commit/b0af5f10fcfa1ff27587f9f2b86c9b198753c254))

## [6.21.0](https://github.com/lifinance/data-types/compare/v6.20.0...v6.21.0) (2025-07-10)


### Features

* **nibiru:** add chain data ([#148](https://github.com/lifinance/data-types/issues/148)) ([035b196](https://github.com/lifinance/data-types/commit/035b19693a1245c2bdaa55f15206f7cffe9876d9))

## [6.20.0](https://github.com/lifinance/data-types/compare/v6.19.1...v6.20.0) (2025-07-09)


### Features

* add usde and usdt on boc chain ([#149](https://github.com/lifinance/data-types/issues/149)) ([e535ce3](https://github.com/lifinance/data-types/commit/e535ce33f2b13be950facb1896e6fd428e2d90e4))
* **hyperevm:** use new explorer ([#147](https://github.com/lifinance/data-types/issues/147)) ([7472a01](https://github.com/lifinance/data-types/commit/7472a017ca306743fbe2b658f44bcc4f313ebb0f))

### [6.19.1](https://github.com/lifinance/data-types/compare/v6.19.0...v6.19.1) (2025-07-07)


### Bug Fixes

* **metis:** use AddressZero as native ([#146](https://github.com/lifinance/data-types/issues/146)) ([3b56a89](https://github.com/lifinance/data-types/commit/3b56a8906b63a3f6cee498220a8b36bc2af44164))

## [6.19.0](https://github.com/lifinance/data-types/compare/v6.18.0...v6.19.0) (2025-07-02)


### Features

* add Vana chain ([#145](https://github.com/lifinance/data-types/issues/145)) ([428b136](https://github.com/lifinance/data-types/commit/428b13601a96106c636a3508bde1fa5a24845b32))

## [6.18.0](https://github.com/lifinance/data-types/compare/v6.17.0...v6.18.0) (2025-06-23)


### Features

* add Katana chain ([#144](https://github.com/lifinance/data-types/issues/144)) ([8634fdf](https://github.com/lifinance/data-types/commit/8634fdf8b70b2ce1c42c26531c2656de858ec262))

## [6.17.0](https://github.com/lifinance/data-types/compare/v6.15.0...v6.17.0) (2025-06-11)


### Features

* add Flare chain ([#143](https://github.com/lifinance/data-types/issues/143)) ([52f49d7](https://github.com/lifinance/data-types/commit/52f49d79cf8b07a8ad77734b4068bd8151261342))
* add weth to SOE adn ERA ([#142](https://github.com/lifinance/data-types/issues/142)) ([b5ffc94](https://github.com/lifinance/data-types/commit/b5ffc94e17d0603defd38401632960b85f4cb115))

## [6.16.0](https://github.com/lifinance/data-types/compare/v6.15.0...v6.16.0) (2025-06-11)


### Features

* add weth to SOE ([fd19d74](https://github.com/lifinance/data-types/commit/fd19d74e15f49e96ace554fcf24595733b7f47b7))

## [6.15.0](https://github.com/lifinance/data-types/compare/v6.14.6...v6.15.0) (2025-06-05)


### Features

* add Viction chain ([#141](https://github.com/lifinance/data-types/issues/141)) ([d9fe606](https://github.com/lifinance/data-types/commit/d9fe6060e948dceccd9a00ff7a60178ab0431b5a))

### [6.14.6](https://github.com/lifinance/data-types/compare/v6.14.5...v6.14.6) (2025-06-05)


### Bug Fixes

* **chains:** add etherlink ([#140](https://github.com/lifinance/data-types/issues/140)) ([6791fc0](https://github.com/lifinance/data-types/commit/6791fc0c736c874b51472ab8be28cdc51ade441e))

### [6.14.5](https://github.com/lifinance/data-types/compare/v6.14.4...v6.14.5) (2025-05-30)

### [6.14.4](https://github.com/lifinance/data-types/compare/v6.14.3...v6.14.4) (2025-05-28)

### [6.14.3](https://github.com/lifinance/data-types/compare/v6.14.2...v6.14.3) (2025-05-28)

### [6.14.2](https://github.com/lifinance/data-types/compare/v6.14.1...v6.14.2) (2025-05-26)

### [6.14.1](https://github.com/lifinance/data-types/compare/v6.14.0...v6.14.1) (2025-05-23)

## [6.14.0](https://github.com/lifinance/data-types/compare/v6.13.0...v6.14.0) (2025-05-22)


### Features

* **chains:** add Bob ([#134](https://github.com/lifinance/data-types/issues/134)) ([e0a4455](https://github.com/lifinance/data-types/commit/e0a4455a7406656cb8ab1f756aa831b283ffc454))

## [6.13.0](https://github.com/lifinance/data-types/compare/v6.12.0...v6.13.0) (2025-05-21)


### Features

* **chain:** add XDC ([#133](https://github.com/lifinance/data-types/issues/133)) ([7a4b954](https://github.com/lifinance/data-types/commit/7a4b9540e93ba459fe35e6272e5073961d6166ad))

## [6.12.0](https://github.com/lifinance/data-types/compare/v6.11.6...v6.12.0) (2025-05-21)


### Features

* **chain:** add HyperEVM ([#132](https://github.com/lifinance/data-types/issues/132)) ([77bdbc3](https://github.com/lifinance/data-types/commit/77bdbc30a725a8200cf3574907ff5cf6561ee119))

### [6.11.6](https://github.com/lifinance/data-types/compare/v6.11.5...v6.11.6) (2025-05-19)


### Bug Fixes

* **coins:** rename USDCe on Sonic to USDC ([#131](https://github.com/lifinance/data-types/issues/131)) ([4e94e82](https://github.com/lifinance/data-types/commit/4e94e82e91ab28b88e96425988120ac764372799))

### [6.11.5](https://github.com/lifinance/data-types/compare/v6.11.4...v6.11.5) (2025-05-08)

### [6.11.4](https://github.com/lifinance/data-types/compare/v6.11.3...v6.11.4) (2025-04-30)

### [6.11.3](https://github.com/lifinance/data-types/compare/v6.11.2...v6.11.3) (2025-04-29)


### Bug Fixes

* remove outdated rpcs ([#128](https://github.com/lifinance/data-types/issues/128)) ([d8247b7](https://github.com/lifinance/data-types/commit/d8247b7741b4d9133d9f86d9634a8fed6b99c56c))

### [6.11.1](https://github.com/lifinance/data-types/compare/v6.11.0...v6.11.1) (2025-04-22)

## [6.11.0](https://github.com/lifinance/data-types/compare/v6.10.1...v6.11.0) (2025-04-17)


### Features

* add semantic PR title ([#123](https://github.com/lifinance/data-types/issues/123)) ([380c547](https://github.com/lifinance/data-types/commit/380c5479bb6635ebdc29c204f291bf33351220c0))
* **chain:** add Superposition ([#125](https://github.com/lifinance/data-types/issues/125)) ([2826404](https://github.com/lifinance/data-types/commit/28264041c2bd2dd9fd8f160355668bc4512fae65))

### [6.10.1](https://github.com/lifinance/data-types/compare/v6.10.0...v6.10.1) (2025-04-10)


### Bug Fixes

* disable relayer for ETH and BSC ([#121](https://github.com/lifinance/data-types/issues/121)) ([50fbd14](https://github.com/lifinance/data-types/commit/50fbd14fad11fcd945b5cb26568e6b7abf6b4915))

## [6.10.0](https://github.com/lifinance/data-types/compare/v6.9.0...v6.10.0) (2025-04-10)


### Features

* **Chain:** add Corn ([#120](https://github.com/lifinance/data-types/issues/120)) ([384abdb](https://github.com/lifinance/data-types/commit/384abdb36bddb52bcfd16c98275107c03b31521b))

## [6.9.0](https://github.com/lifinance/data-types/compare/v6.8.0...v6.9.0) (2025-04-09)


### Features

* **Chain:** add Swell ([caace83](https://github.com/lifinance/data-types/commit/caace830b96f094babab6306362ecdf8fef071d4))

## [6.8.0](https://github.com/lifinance/data-types/compare/v6.3.3...v6.8.0) (2025-04-04)


### Features

* add apeusd ([#117](https://github.com/lifinance/data-types/issues/117)) ([9694660](https://github.com/lifinance/data-types/commit/9694660338ab399740c971afcc5f9c1a980f0af4))
* **chains:** add Lens ([#118](https://github.com/lifinance/data-types/issues/118)) ([4709a70](https://github.com/lifinance/data-types/commit/4709a701f5f696ac127b64ffbdc59ad55f6f2018))
* **explorer:** use suivision as default explorer for Sui ([#114](https://github.com/lifinance/data-types/issues/114)) ([feb1df6](https://github.com/lifinance/data-types/commit/feb1df6082e2c743f2b5663270f9e995e0878f7f))
* update solana default explorer ([#116](https://github.com/lifinance/data-types/issues/116)) ([01998df](https://github.com/lifinance/data-types/commit/01998df25bbd2ff67692a356a5a47db2203de535))

## [6.7.0](https://github.com/lifinance/data-types/compare/v6.6.1...v6.7.0) (2025-03-24)


### Features

* add usdce, usdt and weth ([0fb134c](https://github.com/lifinance/data-types/commit/0fb134ca8c12835050d7f192308015cb9cfa7aa5))

### [6.6.1](https://github.com/lifinance/data-types/compare/v6.6.0...v6.6.1) (2025-03-21)

## [6.6.0](https://github.com/lifinance/data-types/compare/v6.3.3...v6.6.0) (2025-03-21)


### Features

* add apeusd ([6cd6706](https://github.com/lifinance/data-types/commit/6cd6706f53942fb8414296bd42528d417c8af086))
* **explorer:** use suivision as default explorer for Sui ([#114](https://github.com/lifinance/data-types/issues/114)) ([feb1df6](https://github.com/lifinance/data-types/commit/feb1df6082e2c743f2b5663270f9e995e0878f7f))
* update solana default explorer ([#116](https://github.com/lifinance/data-types/issues/116)) ([01998df](https://github.com/lifinance/data-types/commit/01998df25bbd2ff67692a356a5a47db2203de535))

## [6.5.0](https://github.com/lifinance/data-types/compare/v6.3.3...v6.5.0) (2025-03-20)


### Features

* **explorer:** use suivision as default explorer for Sui ([#114](https://github.com/lifinance/data-types/issues/114)) ([feb1df6](https://github.com/lifinance/data-types/commit/feb1df6082e2c743f2b5663270f9e995e0878f7f))
* update solana default explorer ([099e7d7](https://github.com/lifinance/data-types/commit/099e7d740460ae470504cd958e2c8f44343ac6b6))

### [6.4.1](https://github.com/lifinance/data-types/compare/v6.4.0...v6.4.1) (2025-03-18)

## [6.4.0](https://github.com/lifinance/data-types/compare/v6.3.3...v6.4.0) (2025-03-18)


### Features

* **explorer:** use suivision as default explorer for Sui ([82b0a82](https://github.com/lifinance/data-types/commit/82b0a8297713058dc8b3e79590cb91cd226cc69e))


### Bug Fixes

* revert version ([7e2d30c](https://github.com/lifinance/data-types/commit/7e2d30c847eb23ad6a9b822bed6617e5cc5c3ab0))

### [6.3.3](https://github.com/lifinance/data-types/compare/v6.3.1...v6.3.3) (2025-03-12)


### Bug Fixes

* wrong decimals for usdt on soneium ([#110](https://github.com/lifinance/data-types/issues/110)) ([c170388](https://github.com/lifinance/data-types/commit/c1703887747c19af76556558514ab9e124d4e555))

### [6.3.2](https://github.com/lifinance/data-types/compare/v6.3.1...v6.3.2) (2025-03-12)

### [6.3.1](https://github.com/lifinance/data-types/compare/v6.4.0...v6.3.1) (2025-03-06)

## [6.3.0](https://github.com/lifinance/data-types/compare/v6.3.0-beta.0...v6.3.0) (2025-03-04)

## [6.2.0](https://github.com/lifinance/data-types/compare/v6.0.0...v6.2.0) (2025-03-03)


### Features

* add relayer supported flag ([833096c](https://github.com/lifinance/data-types/commit/833096c03dd71941ae1c1c682e78fab946574cc2))
* add unichain assets ([#104](https://github.com/lifinance/data-types/issues/104)) ([e44d8b2](https://github.com/lifinance/data-types/commit/e44d8b229e65e20c86b31d305f6329cc81fdd297))

## [6.1.0](https://github.com/lifinance/data-types/compare/v5.28.0-beta.6...v6.1.0) (2025-02-28)


### Features

* sync package.json with main ([3f2f9d1](https://github.com/lifinance/data-types/commit/3f2f9d12b194d74683ab3382ad2e4e9493899cb7))

## [5.28.0](https://github.com/lifinance/data-types/compare/v5.28.0-beta.0...v5.28.0) (2025-02-21)

## [5.27.0](https://github.com/lifinance/data-types/compare/v5.24.0...v5.27.0) (2025-02-12)


### Features

* add Bera assets ([#98](https://github.com/lifinance/data-types/issues/98)) ([68b3dab](https://github.com/lifinance/data-types/commit/68b3dab4a3f8127c9a5a0c97cde6b129554bebcc))


### Bug Fixes

* rename BERA -> Berachain ([#101](https://github.com/lifinance/data-types/issues/101)) ([332b324](https://github.com/lifinance/data-types/commit/332b324e58e0a49679442689954a923cb6f5a611))
* rename SUI -> Sui ([#102](https://github.com/lifinance/data-types/issues/102)) ([410076a](https://github.com/lifinance/data-types/commit/410076a4e9781a1bf579da57114a757af5974761))
* update decimals for weth on berachain ([#100](https://github.com/lifinance/data-types/issues/100)) ([f9e6dcd](https://github.com/lifinance/data-types/commit/f9e6dcd0acc53426e6c78c631dbeb4a30d1646e7))

## [5.26.0](https://github.com/lifinance/data-types/compare/v5.24.0...v5.26.0) (2025-02-10)


### Features

* add Bera assets ([#98](https://github.com/lifinance/data-types/issues/98)) ([68b3dab](https://github.com/lifinance/data-types/commit/68b3dab4a3f8127c9a5a0c97cde6b129554bebcc))


### Bug Fixes

* update decimals for weth on berachain ([84e3e11](https://github.com/lifinance/data-types/commit/84e3e11de8cdd37893583ce6ac96019c4f771e68))

## [5.25.0](https://github.com/lifinance/data-types/compare/v5.24.0...v5.25.0) (2025-02-10)


### Features

* add Bera assets ([#98](https://github.com/lifinance/data-types/issues/98)) ([68b3dab](https://github.com/lifinance/data-types/commit/68b3dab4a3f8127c9a5a0c97cde6b129554bebcc))

### [5.24.1](https://github.com/lifinance/data-types/compare/v5.24.0-beta.3...v5.24.1) (2025-02-10)

## [5.24.0](https://github.com/lifinance/data-types/compare/v5.23.0...v5.24.0) (2025-02-05)


### Features

* Add MVM ecosystem and SUI chain ([#97](https://github.com/lifinance/data-types/issues/97)) ([268b804](https://github.com/lifinance/data-types/commit/268b804acfb74b53ba801903b5402af3e3bc1a49))

## [5.23.0](https://github.com/lifinance/data-types/compare/v5.19.1...v5.23.0) (2025-01-27)


### Features

* add new abstract RPC url ([#96](https://github.com/lifinance/data-types/issues/96)) ([7c7485c](https://github.com/lifinance/data-types/commit/7c7485c538524e30378cc7320b9220139e60ab7b))
* add new chain abstract ([#91](https://github.com/lifinance/data-types/issues/91)) ([2368997](https://github.com/lifinance/data-types/commit/2368997a6352ef56fa58bbcd9094751fe61832c1))
* migrate to pnpm ([#93](https://github.com/lifinance/data-types/issues/93)) ([14bda56](https://github.com/lifinance/data-types/commit/14bda5660ae68aeafedf50b25f1b21d40d56e12a))


### Bug Fixes

* abstract explorer update ([#95](https://github.com/lifinance/data-types/issues/95)) ([0917df0](https://github.com/lifinance/data-types/commit/0917df0e26a06d695083a78717800b517cb97c9c))
* abstract setting issues ([#92](https://github.com/lifinance/data-types/issues/92)) ([7345611](https://github.com/lifinance/data-types/commit/73456110ee019b3a6647dc23537dacb5e9da3fdb))
* remove old eth rpc url ([#94](https://github.com/lifinance/data-types/issues/94)) ([6e3b3be](https://github.com/lifinance/data-types/commit/6e3b3bed674fc20583f14a17756dc403353c2402))

## [5.22.0](https://github.com/lifinance/data-types/compare/v5.19.1...v5.22.0) (2025-01-22)


### Features

* add new chain abstract ([#91](https://github.com/lifinance/data-types/issues/91)) ([2368997](https://github.com/lifinance/data-types/commit/2368997a6352ef56fa58bbcd9094751fe61832c1))
* migrate to pnpm ([#93](https://github.com/lifinance/data-types/issues/93)) ([14bda56](https://github.com/lifinance/data-types/commit/14bda5660ae68aeafedf50b25f1b21d40d56e12a))


### Bug Fixes

* abstract explorer update ([450974a](https://github.com/lifinance/data-types/commit/450974a9ad3e108bbd10ee1f59118b1123e17696))
* abstract setting issues ([#92](https://github.com/lifinance/data-types/issues/92)) ([7345611](https://github.com/lifinance/data-types/commit/73456110ee019b3a6647dc23537dacb5e9da3fdb))
* remove old eth rpc url ([#94](https://github.com/lifinance/data-types/issues/94)) ([6e3b3be](https://github.com/lifinance/data-types/commit/6e3b3bed674fc20583f14a17756dc403353c2402))
* update pnpm-lock.yaml ([c41ff58](https://github.com/lifinance/data-types/commit/c41ff580afa57cf488fec76043d0c29f61480a01))

## [5.21.0](https://github.com/lifinance/data-types/compare/v5.19.1...v5.21.0) (2025-01-21)


### Features

* add new chain abstract ([#91](https://github.com/lifinance/data-types/issues/91)) ([2368997](https://github.com/lifinance/data-types/commit/2368997a6352ef56fa58bbcd9094751fe61832c1))
* migrate to pnpm ([#93](https://github.com/lifinance/data-types/issues/93)) ([14bda56](https://github.com/lifinance/data-types/commit/14bda5660ae68aeafedf50b25f1b21d40d56e12a))


### Bug Fixes

* abstract setting issues ([#92](https://github.com/lifinance/data-types/issues/92)) ([7345611](https://github.com/lifinance/data-types/commit/73456110ee019b3a6647dc23537dacb5e9da3fdb))
* remove old eth rpc url ([9ec4977](https://github.com/lifinance/data-types/commit/9ec4977a6519675395f7c6d187f33778b22c64b7))

## [5.20.0](https://github.com/lifinance/data-types/compare/v5.19.1...v5.20.0) (2025-01-16)


### Features

* add new chain abstract ([#91](https://github.com/lifinance/data-types/issues/91)) ([2368997](https://github.com/lifinance/data-types/commit/2368997a6352ef56fa58bbcd9094751fe61832c1))


### Bug Fixes

* abstract setting issues ([bfa9b3b](https://github.com/lifinance/data-types/commit/bfa9b3bc8b5693bcb073260847e4bfc008715939))

### [5.19.2](https://github.com/lifinance/data-types/compare/v5.20.0-beta.4...v5.19.2) (2025-01-15)

### [5.19.1](https://github.com/lifinance/data-types/compare/v5.19.0...v5.19.1) (2025-01-03)


### Bug Fixes

* update usdc addresses on era ([#89](https://github.com/lifinance/data-types/issues/89)) ([5771310](https://github.com/lifinance/data-types/commit/57713104c602ce762a7ec98116c11b51fd4158ef))

## [5.19.0](https://github.com/lifinance/data-types/compare/v5.18.0...v5.19.0) (2024-12-20)


### Features

* add lisk token assets ([#87](https://github.com/lifinance/data-types/issues/87)) ([d842b1a](https://github.com/lifinance/data-types/commit/d842b1a9dfc4ede713d98a087d61776fbc34da71))

## [5.18.0](https://github.com/lifinance/data-types/compare/v5.17.0...v5.18.0) (2024-12-19)


### Features

* add wbtc on sei chain ([#88](https://github.com/lifinance/data-types/issues/88)) ([1e1c759](https://github.com/lifinance/data-types/commit/1e1c7597a1c8a5cd05108244f141007c0e6ee3bb))

## [5.17.0](https://github.com/lifinance/data-types/compare/v5.16.0...v5.17.0) (2024-12-10)


### Features

* add weth to worldchain and fix worldchain explorer ([#86](https://github.com/lifinance/data-types/issues/86)) ([fc70f19](https://github.com/lifinance/data-types/commit/fc70f19d928c8a63ab3df61837d83ef61482923a))

## [5.16.0](https://github.com/lifinance/data-types/compare/v5.15.5...v5.16.0) (2024-12-09)


### Features

* add worldcoin assets ([#85](https://github.com/lifinance/data-types/issues/85)) ([adddbe8](https://github.com/lifinance/data-types/commit/adddbe8d17e8875f040c64c54d893b9e155ffc36))

### [5.15.5](https://github.com/lifinance/data-types/compare/v5.15.4...v5.15.5) (2024-11-25)

### [5.15.4](https://github.com/lifinance/data-types/compare/v5.15.3...v5.15.4) (2024-11-25)

### [5.15.3](https://github.com/lifinance/data-types/compare/v5.15.2...v5.15.3) (2024-11-15)


### Bug Fixes

* add WETH for TAI ([#82](https://github.com/lifinance/data-types/issues/82)) ([dcd8bd6](https://github.com/lifinance/data-types/commit/dcd8bd678316ab938d5313274ea548e1543ad933))

### [5.15.2](https://github.com/lifinance/data-types/compare/v5.15.1...v5.15.2) (2024-11-08)

### [5.15.1](https://github.com/lifinance/data-types/compare/v5.15.0...v5.15.1) (2024-11-08)


### Bug Fixes

* usdt decimals on opbnb ([#79](https://github.com/lifinance/data-types/issues/79)) ([1ea93d3](https://github.com/lifinance/data-types/commit/1ea93d35c391d9c280582b0b5997a1062b541f02))

## [5.15.0](https://github.com/lifinance/data-types/compare/v5.14.0...v5.15.0) (2024-11-05)


### Features

* update cronos assets ([#76](https://github.com/lifinance/data-types/issues/76)) ([dfb636a](https://github.com/lifinance/data-types/commit/dfb636a2501575b131cca2566c5f8faf934059c4))

## [5.14.0](https://github.com/lifinance/data-types/compare/v5.13.2...v5.14.0) (2024-10-28)


### Features

* add opbnb assets ([#75](https://github.com/lifinance/data-types/issues/75)) ([1919a70](https://github.com/lifinance/data-types/commit/1919a70d4f03a36505c5f82f00b5a77edb5f6257))

### [5.13.2](https://github.com/lifinance/data-types/compare/v5.13.1...v5.13.2) (2024-10-17)


### Bug Fixes

* add wsol as basic coin ([#74](https://github.com/lifinance/data-types/issues/74)) ([4c30b56](https://github.com/lifinance/data-types/commit/4c30b569cec91b99b028baa58602fbae5aa4c00c))

### [5.13.1](https://github.com/lifinance/data-types/compare/v5.13.0...v5.13.1) (2024-10-02)


### Bug Fixes

* usdce aurora and add native usdc ([#73](https://github.com/lifinance/data-types/issues/73)) ([33bc073](https://github.com/lifinance/data-types/commit/33bc073fc43ef86a5d760dcc08a0ad96906cbc71))

## [5.13.0](https://github.com/lifinance/data-types/compare/v5.12.3-beta.2...v5.13.0) (2024-09-26)


### Features

* add new chain xlay ([#72](https://github.com/lifinance/data-types/issues/72)) ([66e2b66](https://github.com/lifinance/data-types/commit/66e2b66d1a6153aff1c075e85ae06e3a50987939))

### [5.12.2](https://github.com/lifinance/data-types/compare/v5.12.0...v5.12.2) (2024-09-26)

### [5.12.1](https://github.com/lifinance/data-types/compare/v5.12.0...v5.12.1) (2024-09-26)

## [5.12.0](https://github.com/lifinance/data-types/compare/v5.11.0...v5.12.0) (2024-09-20)


### Features

* add axlusdc coin ([#71](https://github.com/lifinance/data-types/issues/71)) ([9dbcc72](https://github.com/lifinance/data-types/commit/9dbcc72b7b14c78f89a0aeab99ddcdcbf708cbcf))

## [5.11.0](https://github.com/lifinance/data-types/compare/v5.10.1...v5.11.0) (2024-09-16)


### Features

* add usdc on kaiai ([#70](https://github.com/lifinance/data-types/issues/70)) ([c28d8f1](https://github.com/lifinance/data-types/commit/c28d8f1905a13b42b64ce77a427eb87aaeb3e13b))

### [5.10.1](https://github.com/lifinance/data-types/compare/v5.10.0...v5.10.1) (2024-09-11)


### Bug Fixes

* add more block explorers and RPCs for Bitcoin ([#69](https://github.com/lifinance/data-types/issues/69)) ([5768f0a](https://github.com/lifinance/data-types/commit/5768f0acc16074a080e255b79d2afb7be0afa253))

## [5.10.0](https://github.com/lifinance/data-types/compare/v5.9.0...v5.10.0) (2024-09-10)


### Features

* sync type version ([#68](https://github.com/lifinance/data-types/issues/68)) ([2355135](https://github.com/lifinance/data-types/commit/23551354289197e61a440af9a4cfa3d789322f1a))

## [5.9.0](https://github.com/lifinance/data-types/compare/v5.8.0...v5.9.0) (2024-09-10)


### Features

* add klay chain ([#67](https://github.com/lifinance/data-types/issues/67)) ([8b40948](https://github.com/lifinance/data-types/commit/8b409486bf098ffc49fdb14377231622a43f3a8a))

## [5.8.0](https://github.com/lifinance/data-types/compare/v5.1.0...v5.8.0) (2024-09-06)


### Features

* add gravity chain ([#59](https://github.com/lifinance/data-types/issues/59)) ([eedaef0](https://github.com/lifinance/data-types/commit/eedaef05b37f51b0568db3a4b83fa456b3ba6089))
* add immutable-x chain ([#62](https://github.com/lifinance/data-types/issues/62)) ([d440f96](https://github.com/lifinance/data-types/commit/d440f96ff5cb7a00e110fb25f5d6cb51632cec23))
* enable taiko ([#58](https://github.com/lifinance/data-types/issues/58)) ([86cf72e](https://github.com/lifinance/data-types/commit/86cf72e95a935ac9949cf5ab2d2f955df1be9fca))
* support migration from Matic to Pol ([#64](https://github.com/lifinance/data-types/issues/64)) ([8773a23](https://github.com/lifinance/data-types/commit/8773a23f1c4dcb120fbd4f66fe4524029676b4e3))


### Bug Fixes

* update package version ([#66](https://github.com/lifinance/data-types/issues/66)) ([b216f96](https://github.com/lifinance/data-types/commit/b216f96a727c627629a6646952b3a811e0080cd0))
* update the version ([#61](https://github.com/lifinance/data-types/issues/61)) ([8b8000d](https://github.com/lifinance/data-types/commit/8b8000d6df4d9d0afc15eae458e51873e716c48f))
* wrong token name ([#60](https://github.com/lifinance/data-types/issues/60)) ([1ae332d](https://github.com/lifinance/data-types/commit/1ae332d9359457f65effe9fa4714e89daf44351f))

## [5.7.0](https://github.com/lifinance/data-types/compare/v5.1.0...v5.7.0) (2024-09-03)


### Features

* add gravity chain ([#59](https://github.com/lifinance/data-types/issues/59)) ([eedaef0](https://github.com/lifinance/data-types/commit/eedaef05b37f51b0568db3a4b83fa456b3ba6089))
* add immutable-x chain ([#62](https://github.com/lifinance/data-types/issues/62)) ([d440f96](https://github.com/lifinance/data-types/commit/d440f96ff5cb7a00e110fb25f5d6cb51632cec23))
* enable taiko ([#58](https://github.com/lifinance/data-types/issues/58)) ([86cf72e](https://github.com/lifinance/data-types/commit/86cf72e95a935ac9949cf5ab2d2f955df1be9fca))
* support migration from Matic to Pol ([#64](https://github.com/lifinance/data-types/issues/64)) ([8773a23](https://github.com/lifinance/data-types/commit/8773a23f1c4dcb120fbd4f66fe4524029676b4e3))


### Bug Fixes

* update the version ([#61](https://github.com/lifinance/data-types/issues/61)) ([8b8000d](https://github.com/lifinance/data-types/commit/8b8000d6df4d9d0afc15eae458e51873e716c48f))
* wrong token name ([#60](https://github.com/lifinance/data-types/issues/60)) ([1ae332d](https://github.com/lifinance/data-types/commit/1ae332d9359457f65effe9fa4714e89daf44351f))

## [5.6.0](https://github.com/lifinance/data-types/compare/v5.1.0...v5.6.0) (2024-09-02)


### Features

* add gravity chain ([#59](https://github.com/lifinance/data-types/issues/59)) ([eedaef0](https://github.com/lifinance/data-types/commit/eedaef05b37f51b0568db3a4b83fa456b3ba6089))
* add immutable-x chain ([#62](https://github.com/lifinance/data-types/issues/62)) ([d440f96](https://github.com/lifinance/data-types/commit/d440f96ff5cb7a00e110fb25f5d6cb51632cec23))
* enable taiko ([#58](https://github.com/lifinance/data-types/issues/58)) ([86cf72e](https://github.com/lifinance/data-types/commit/86cf72e95a935ac9949cf5ab2d2f955df1be9fca))
* support migration from Matic to Pol ([a82ca1e](https://github.com/lifinance/data-types/commit/a82ca1e9173255e5d8fc6a7eb73c3f669b26b8b5))


### Bug Fixes

* migrate wmatic ([1cd459a](https://github.com/lifinance/data-types/commit/1cd459a738bd1b1689d693bfa17fa49805c27c6d))
* update the version ([#61](https://github.com/lifinance/data-types/issues/61)) ([8b8000d](https://github.com/lifinance/data-types/commit/8b8000d6df4d9d0afc15eae458e51873e716c48f))
* wrong token name ([#60](https://github.com/lifinance/data-types/issues/60)) ([1ae332d](https://github.com/lifinance/data-types/commit/1ae332d9359457f65effe9fa4714e89daf44351f))

## [5.5.0](https://github.com/lifinance/data-types/compare/v5.1.0...v5.5.0) (2024-08-16)


### Features

* add gravity chain ([#59](https://github.com/lifinance/data-types/issues/59)) ([eedaef0](https://github.com/lifinance/data-types/commit/eedaef05b37f51b0568db3a4b83fa456b3ba6089))
* add immutable-x chain ([27959d8](https://github.com/lifinance/data-types/commit/27959d86d1a71c4fabbb9cf706a55ee9f7fa4fc9))
* enable taiko ([#58](https://github.com/lifinance/data-types/issues/58)) ([86cf72e](https://github.com/lifinance/data-types/commit/86cf72e95a935ac9949cf5ab2d2f955df1be9fca))


### Bug Fixes

* update the version ([#61](https://github.com/lifinance/data-types/issues/61)) ([8b8000d](https://github.com/lifinance/data-types/commit/8b8000d6df4d9d0afc15eae458e51873e716c48f))
* wrong token name ([#60](https://github.com/lifinance/data-types/issues/60)) ([1ae332d](https://github.com/lifinance/data-types/commit/1ae332d9359457f65effe9fa4714e89daf44351f))

## [5.1.0](https://github.com/lifinance/data-types/compare/v5.0.0...v5.1.0) (2024-07-25)


### Features

* bump types ([#56](https://github.com/lifinance/data-types/issues/56)) ([df3dcbd](https://github.com/lifinance/data-types/commit/df3dcbd5a80e680d8a2456ff2ee335940a7bd37d))

## [5.0.0](https://github.com/lifinance/data-types/compare/v4.10.5...v5.0.0) (2024-07-19)


### ⚠ BREAKING CHANGES

* improve data types and add tests (#54)

### Features

* improve data types and add tests ([#54](https://github.com/lifinance/data-types/issues/54)) ([e747f05](https://github.com/lifinance/data-types/commit/e747f055e9282ad19fbcb0516339aab3260a6099))

### [4.10.5](https://github.com/lifinance/data-types/compare/v4.10.4...v4.10.5) (2024-07-17)


### Bug Fixes

* improve solana icons ([#53](https://github.com/lifinance/data-types/issues/53)) ([c1f2bcb](https://github.com/lifinance/data-types/commit/c1f2bcb2571654def3fe7d805951709016bba5b2))

### [4.10.4](https://github.com/lifinance/data-types/compare/v4.10.3...v4.10.4) (2024-07-17)


### Bug Fixes

* yarn lock ([2333100](https://github.com/lifinance/data-types/commit/2333100fc30c193959b84834ef4192a7361e023a))

### [4.10.3](https://github.com/lifinance/data-types/compare/v4.10.2...v4.10.3) (2024-07-17)


### Bug Fixes

* update wSOL logoUri ([5e2bf9b](https://github.com/lifinance/data-types/commit/5e2bf9bd949f115ff2c2e55f290277f484f408fc))

### [4.10.2](https://github.com/lifinance/data-types/compare/v4.10.1...v4.10.2) (2024-07-17)


### Bug Fixes

* update types ([25b2186](https://github.com/lifinance/data-types/commit/25b21867333f87e3b33f0ec2ee6114915761cbab))

### [4.10.1](https://github.com/lifinance/data-types/compare/v4.10.0...v4.10.1) (2024-07-16)


### Bug Fixes

* update SOL and wSOL ([#52](https://github.com/lifinance/data-types/issues/52)) ([a6aa04d](https://github.com/lifinance/data-types/commit/a6aa04dc511d44076b0ea78656597cca8bec105b))

## [4.10.0](https://github.com/lifinance/data-types/compare/v4.9.1...v4.10.0) (2024-06-28)


### Features

* add frxETH on ETH chain ([#51](https://github.com/lifinance/data-types/issues/51)) ([3366065](https://github.com/lifinance/data-types/commit/3366065db8a159909e9ab063b1fccc2b70b6aeb6))

### [4.9.1](https://github.com/lifinance/data-types/compare/v4.9.0...v4.9.1) (2024-06-27)

## [4.9.0](https://github.com/lifinance/data-types/compare/v4.8.1...v4.9.0) (2024-06-25)


### Features

* add fraxtal chain and token support ([#50](https://github.com/lifinance/data-types/issues/50)) ([d95f41e](https://github.com/lifinance/data-types/commit/d95f41e72b2aea4fdc2a6f7081cae8db9772a606))

### [4.8.1](https://github.com/lifinance/data-types/compare/v4.8.0...v4.8.1) (2024-06-18)


### Bug Fixes

* native metis token address ([#46](https://github.com/lifinance/data-types/issues/46)) ([8994672](https://github.com/lifinance/data-types/commit/8994672a14cc2a19df5d14091f2b4f24fdf9192f))

## [4.8.0](https://github.com/lifinance/data-types/compare/v4.7.2...v4.8.0) (2024-06-13)


### Features

* update sei assets ([#45](https://github.com/lifinance/data-types/issues/45)) ([d4db146](https://github.com/lifinance/data-types/commit/d4db1469335e9f01d53daf3f2bbebc6b12ddf2bd))

### [4.7.2](https://github.com/lifinance/data-types/compare/v4.7.1...v4.7.2) (2024-06-11)

### [4.7.1](https://github.com/lifinance/data-types/compare/v4.7.0...v4.7.1) (2024-06-07)


### Bug Fixes

* wrong logo for rbtc ([#43](https://github.com/lifinance/data-types/issues/43)) ([bd8f111](https://github.com/lifinance/data-types/commit/bd8f11140f93a12b403fefa53009984d789cbb0a))

## [4.7.0](https://github.com/lifinance/data-types/compare/v4.6.1...v4.7.0) (2024-06-07)


### Features

* add tokens ([#42](https://github.com/lifinance/data-types/issues/42)) ([2140dd4](https://github.com/lifinance/data-types/commit/2140dd45616e1e719410a6cbac3c10f2e6a466bf))

### [4.6.1](https://github.com/lifinance/data-types/compare/v4.6.0...v4.6.1) (2024-06-05)

## [4.6.0](https://github.com/lifinance/data-types/compare/v4.5.2...v4.6.0) (2024-06-03)


### Features

* remove testnet ([#40](https://github.com/lifinance/data-types/issues/40)) ([9e076c0](https://github.com/lifinance/data-types/commit/9e076c0f37d3cb6fa51b3aafff7857075c095a13))

### [4.5.2](https://github.com/lifinance/data-types/compare/v4.5.1...v4.5.2) (2024-05-30)

### [4.5.1](https://github.com/lifinance/data-types/compare/v4.5.0...v4.5.1) (2024-05-29)


### Bug Fixes

* modified deprecated RPC for Polygon ([#38](https://github.com/lifinance/data-types/issues/38)) ([54117d1](https://github.com/lifinance/data-types/commit/54117d1c9fd2dbbf02da0b36378144c049b6f607))

## [4.5.0](https://github.com/lifinance/data-types/compare/v4.4.1...v4.5.0) (2024-05-28)


### Features

* add Rootstock support ([#36](https://github.com/lifinance/data-types/issues/36)) ([d155c3a](https://github.com/lifinance/data-types/commit/d155c3a2674291479bdba665dc2074860d10f78e))

### [4.4.1](https://github.com/lifinance/data-types/compare/v4.4.0...v4.4.1) (2024-05-24)


### Bug Fixes

* update mantle icon ([#37](https://github.com/lifinance/data-types/issues/37)) ([9811b2e](https://github.com/lifinance/data-types/commit/9811b2e5d9bf50fdd33c63649c5ee0814bd5bfad))

## [4.4.0](https://github.com/lifinance/data-types/compare/v4.3.0...v4.4.0) (2024-05-21)


### Features

* add ETH on blast ([#35](https://github.com/lifinance/data-types/issues/35)) ([5e95922](https://github.com/lifinance/data-types/commit/5e9592222acb1fd5e5bd4d7c9b3e2550857d5249))

## [4.3.0](https://github.com/lifinance/data-types/compare/v4.2.1...v4.3.0) (2024-05-20)


### Features

* enable Blast assets ([#34](https://github.com/lifinance/data-types/issues/34)) ([2e34aac](https://github.com/lifinance/data-types/commit/2e34aacd856676ee31bee1f97efdd6789894b260))

### [4.2.1](https://github.com/lifinance/data-types/compare/v4.2.0...v4.2.1) (2024-05-13)


### Bug Fixes

* bad explorer link ([#33](https://github.com/lifinance/data-types/issues/33)) ([a819b04](https://github.com/lifinance/data-types/commit/a819b049d95fc576ae4ad9c239247ff164d83ea5))

## [4.2.0](https://github.com/lifinance/data-types/compare/v4.1.0...v4.2.0) (2024-05-13)


### Features

* add mantle token to base coin list ([#32](https://github.com/lifinance/data-types/issues/32)) ([fc54524](https://github.com/lifinance/data-types/commit/fc5452478eee576f3e5d6610d5b8a4d0089a5c1c))

## [4.1.0](https://github.com/lifinance/data-types/compare/v4.0.0...v4.1.0) (2024-05-13)


### Features

* add support assets for Mantle chain ([#31](https://github.com/lifinance/data-types/issues/31)) ([73bf84f](https://github.com/lifinance/data-types/commit/73bf84f4772ea825f8b7dcdf9229837422bf2589))

## [4.0.0](https://github.com/lifinance/data-types/compare/v3.0.1...v4.0.0) (2024-04-19)


### ⚠ BREAKING CHANGES

* remove okx chain support (#30)

### Features

* add mode coins and chain ([#29](https://github.com/lifinance/data-types/issues/29)) ([e5ec629](https://github.com/lifinance/data-types/commit/e5ec629c78348f090bdbb4c820a5e7ff1ece16ac))
* remove okx chain support ([#30](https://github.com/lifinance/data-types/issues/30)) ([ef09a8f](https://github.com/lifinance/data-types/commit/ef09a8f5cdae3569e74d98e4ed41465a68068504))

### [3.0.1](https://github.com/lifinance/data-types/compare/v3.0.0...v3.0.1) (2024-04-12)

## [3.0.0](https://github.com/lifinance/data-types/compare/v2.6.2...v3.0.0) (2024-04-11)


### ⚠ BREAKING CHANGES

* remove GOR and MUM support (#26)

### Features

* remove GOR and MUM support ([#26](https://github.com/lifinance/data-types/issues/26)) ([4fdba27](https://github.com/lifinance/data-types/commit/4fdba278146d9f85c5fab41406420c757ca3ef45))

### [2.6.2](https://github.com/lifinance/data-types/compare/v2.6.1...v2.6.2) (2024-04-03)

### [2.6.1](https://github.com/lifinance/data-types/compare/v2.6.0...v2.6.1) (2024-03-27)


### Bug Fixes

* metis has a native token 0x0 ([#24](https://github.com/lifinance/data-types/issues/24)) ([d87f016](https://github.com/lifinance/data-types/commit/d87f0161e383ef6ec645271277463ab80bc9ee32))

## [2.6.0](https://github.com/lifinance/data-types/compare/v2.5.0...v2.6.0) (2024-03-14)


### Features

* Add wrapped gas on scroll ([#23](https://github.com/lifinance/data-types/issues/23)) ([124d3e4](https://github.com/lifinance/data-types/commit/124d3e49f4cc57c5017b701f3c749817dd490e9d))

## [2.5.0](https://github.com/lifinance/data-types/compare/v2.4.2...v2.5.0) (2024-03-12)


### Features

* add Scroll base coins and chain information ([#22](https://github.com/lifinance/data-types/issues/22)) ([4337c36](https://github.com/lifinance/data-types/commit/4337c363dfed62c83a684db7ea4e5ed27de1ff18))

### [2.4.2](https://github.com/lifinance/data-types/compare/v2.4.1...v2.4.2) (2024-03-11)


### Bug Fixes

* correct aurora weth address ([#21](https://github.com/lifinance/data-types/issues/21)) ([ea5ecdb](https://github.com/lifinance/data-types/commit/ea5ecdb0530b115600acb43d6fcd1b0f45ed2a2b))

### [2.4.1](https://github.com/lifinance/data-types/compare/v2.4.0...v2.4.1) (2024-02-15)


### Bug Fixes

* **metis:** set correct native token ([#20](https://github.com/lifinance/data-types/issues/20)) ([c6b6bb9](https://github.com/lifinance/data-types/commit/c6b6bb9dcfff80ef6a89670f54115878cfde94f5))

## [2.4.0](https://github.com/lifinance/data-types/compare/v2.3.1...v2.4.0) (2024-02-14)


### Features

* add Metis base coins ([#19](https://github.com/lifinance/data-types/issues/19)) ([6e93760](https://github.com/lifinance/data-types/commit/6e937608de0a6622fff4d9971e9037793fb1b983))

### [2.3.1](https://github.com/lifinance/data-types/compare/v2.3.0...v2.3.1) (2024-02-05)


### Bug Fixes

* expose chain type specific chain lists again ([eaa49d0](https://github.com/lifinance/data-types/commit/eaa49d09b8a10362dce8f55c87f260c2d7eab274))

## [2.3.0](https://github.com/lifinance/data-types/compare/v2.2.2...v2.3.0) (2024-02-01)


### Features

* add support for UTXO chains ([#18](https://github.com/lifinance/data-types/issues/18)) ([83b27db](https://github.com/lifinance/data-types/commit/83b27dbea50731c6b45800f40a149c072d532e78))

### [2.2.2](https://github.com/lifinance/data-types/compare/v2.2.1...v2.2.2) (2024-01-09)


### Bug Fixes

* replace dead Pocket RPC ([#15](https://github.com/lifinance/data-types/issues/15)) ([311dce4](https://github.com/lifinance/data-types/commit/311dce40d62bc8ead0239de3c41e864fd4b96c0d))

### [2.2.1](https://github.com/lifinance/data-types/compare/v2.2.0...v2.2.1) (2023-12-19)

## [2.2.0](https://github.com/lifinance/data-types/compare/v2.1.5...v2.2.0) (2023-12-13)


### Features

* add official USDC coin on base chain ([#13](https://github.com/lifinance/data-types/issues/13)) ([6047f76](https://github.com/lifinance/data-types/commit/6047f76ba52f985fddac6af89b7b10909acf51ae))

### [2.1.5](https://github.com/lifinance/data-types/compare/v2.1.4...v2.1.5) (2023-12-05)


### Bug Fixes

* base chain USDC symbol should be USDbC ([434c3f6](https://github.com/lifinance/data-types/commit/434c3f6baa5b592118ce43c21091bbcb70a885ee))

### [2.1.4](https://github.com/lifinance/data-types/compare/v2.1.3...v2.1.4) (2023-11-16)


### Bug Fixes

* add usdt on zksync era ([#11](https://github.com/lifinance/data-types/issues/11)) ([2a45c1f](https://github.com/lifinance/data-types/commit/2a45c1f04464bded748153448f808086ddaaf685))

### [2.1.3](https://github.com/lifinance/data-types/compare/v2.1.2...v2.1.3) (2023-10-31)

### [2.1.2](https://github.com/lifinance/data-types/compare/v2.1.1...v2.1.2) (2023-10-20)

### [2.1.1](https://github.com/lifinance/data-types/compare/v2.1.0...v2.1.1) (2023-10-19)

## [2.1.0](https://github.com/lifinance/data-types/compare/v2.0.0...v2.1.0) (2023-10-17)


### Features

* add usdt on polygon zkevm era chain ([07c6f2d](https://github.com/lifinance/data-types/commit/07c6f2dc5fe3dca29a9dedbb181e0e0b6a848219))
* add usdt on polygon zkevm era chain ([5cd08f8](https://github.com/lifinance/data-types/commit/5cd08f8c6ceecae61e60795c6cc8047b0591c52b))

## [2.0.0](https://github.com/lifinance/data-types/compare/v1.0.0-beta.5...v2.0.0) (2023-09-21)


### ⚠ BREAKING CHANGES

* **chains:** update solana chainType to SVM (#6)

### Features

* **chains:** update solana chainType to SVM ([#6](https://github.com/lifinance/data-types/issues/6)) ([858f639](https://github.com/lifinance/data-types/commit/858f6390db8c4f12d3c8fd32c6e43f2365d77ed9))

## [1.0.0](https://github.com/lifinance/data-types/compare/v1.0.0-beta.5...v1.0.0) (2023-09-21)


### ⚠ BREAKING CHANGES

* **chains:** update solana chainType to SVM (#6)

### Features

* **chains:** update solana chainType to SVM ([#6](https://github.com/lifinance/data-types/issues/6)) ([858f639](https://github.com/lifinance/data-types/commit/858f6390db8c4f12d3c8fd32c6e43f2365d77ed9))

## [1.0.0-beta.3](https://github.com/lifinance/data-types/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2023-09-12)


### Features

* **coins:** add DAI to Base chain ([#4](https://github.com/lifinance/data-types/issues/4)) ([0ea0e42](https://github.com/lifinance/data-types/commit/0ea0e420a5ed34802161bbfaf1f1117874705d45))


### Bug Fixes

* **solana:** fix wrongly named tokens and decimals ([#3](https://github.com/lifinance/data-types/issues/3)) ([d407e24](https://github.com/lifinance/data-types/commit/d407e247f451500ce8d9d6c50a67f76230a7da69))

## [1.0.0-beta.2](https://github.com/lifinance/data-types/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2023-09-05)


### Features

* **coins:** replace old Multichain token with Stargate as default USDC on FTM ([#2](https://github.com/lifinance/data-types/issues/2)) ([a6dc69b](https://github.com/lifinance/data-types/commit/a6dc69b4f16e94af47b2effd78b0f80eb795012d))
