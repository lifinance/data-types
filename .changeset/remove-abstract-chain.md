---
"@lifi/data-types": major
---

Remove the deprecated chain Abstract (`ABS`, 2741): its chain definition, foundry name, multicall address, and its `ETH`, `USDT`, `USDCe` and `WETH` entries plus its wrapped token. The chain shut down on 2026-12-15.
Requires `@lifi/types` 21.0.0, which removes `ChainId.ABS` and `ChainKey.ABS`.
