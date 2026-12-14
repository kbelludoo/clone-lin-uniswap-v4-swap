# clone-lin-uniswap-v4-swap

Experimental **LIN** clone of Uniswap v4-core `Pool.swap` leftover
(uint64-scale remaining Pool library loop: fee compose, limit gates,
remaining/calculated, protocol take, Q16 growth, crossTick addDelta,
toBalanceDelta pack).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Pool.sol` sha256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e` blob `65a77a20344b700c200ea4d81e1dca050cc5a647` (BUSL-1.1)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_swap.lin`](src/lin_uniswap_v4_swap.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_swap_c11.c`](test/oracles/uniswap_v4_swap_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_swap_kernel.c`](test/oracles/uniswap_v4_swap_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_swap/` and `make uniswap-v4-swap-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/int256/uint128/int128/int24/uint160/uint24/Yul/CustomRevert/unchecked/mapping. Not a production Uniswap v4 Pool.

Named goldens (uint64-scale leftover of `Pool.swap`):

| id | inputs | result |
|---|---|---|
| swapfee(0, 30) | leftover of protocol==0 uses lp | **30** |
| swapfee(10, 30) | leftover of calculateSwapFee | **40** |
| override(32768) | leftover of OVERRIDE_FEE_FLAG | **1** |
| exact_out 100% fee | leftover of InvalidFeeForExactOut | **0** |
| dir equal | leftover of PriceLimitAlreadyExceeded | **0** |
| bound MIN_SQRT | leftover of PriceLimitOutOfBounds | **0** |
| fee_amt(1000, 30) | leftover of ceil 0.30% of 1000 | **3** |
| amount_in | leftover of 1000-in at 0.30% | **997** |
| proto(40, 10, 996, 4) | leftover of (ain+fee)*protocol/PIPS | **1** |
| growth(3, 1000) | leftover of Q16 simpleMulDiv | **196** |
| cross zfo 1000-500 | leftover of -net | **500** |
| tick zfo hit | leftover of tickNext-1 | **-9** |
| apply zfo exact-in | leftover of toBalanceDelta(-1000, 997) | **4229432293** |
| apply ofo exact-in | leftover of (997, -1000) | **65403928** |
| WAD / I64MIN / exact-out / zero | leftover of uint256 / int256 | **ok=0** |

zfo, amountSpecified, pool L, lpFee and protocolFee are function arguments (Solidity uses storage).
Distinct from SwapMath.computeSwapStep leftover, getSqrtPriceTarget leftover, SqrtPriceMath leftovers, crossTick leftover as standalone, TickBitmap leftover, ProtocolFeeLibrary leftover, LPFeeLibrary leftover, LiquidityMath.addDelta leftover as standalone, and BalanceDelta leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-swap-proof
```

## Not claimed

uint256 / int256 / uint128 / int128 / int24 / uint160 / uint24 / Yul / CustomRevert / unchecked / mapping.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
SwapMath.computeSwapStep leftover (cloned separately). TickBitmap leftover (cloned separately).
crossTick leftover (cloned separately). ProtocolFeeLibrary leftover (cloned separately).
LPFeeLibrary leftover (cloned separately).
