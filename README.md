# clone-lin-lfj-pairparams

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `PairParameterHelper`
(uint64-scale leftover of `getDeltaId` / `updateVolatilityReference` /
`updateVolatilityAccumulator` / `getBaseFee` / `getVariableFee` / `getTotalFee`
/ `updateReferences` with BASIS=10000 bps and no 1e10 scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_pairparams/`, `make lfj-pairparams-proof`).

## What this is

Original LIN (`src/lin_lfj_pairparams.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Ids, volatility and fee parameters are function arguments.

## What this is not

- Not mainnet bytes32 / uint256 / uint24 / uint16 / uint40 / unchecked 1e10 parity
- Host packed-word encoding, wide wrapping products and `* 1e10` base-fee scale are **not executed**
- FeeHelper leftover, BinHelper leftover, TreeMath leftover, Encoded leftover, SampleMath leftover and PackedUint128Math leftover are cloned separately
- uint24 ids, uint20 vol, reduction > 10000, WAD-scale amounts and negatives fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `getDeltaId(100, 108) = 8` (and reverse); equal ids = 0
- `volRef(10000, 5000) = 5000`; dust `9999` at 50% floors to 4999 rem 5000
- `volAcc(0, 100, 108, 1e6) = 80000`; cap at 50000 when 100-bin walk would be 1e6
- `baseFee(5000, 25) = 125000` (no 1e10); `varFee(100, 25, 5000) = 312500000`
- total with variable = 312625000; vfc=0 is base only 125000
- refs: dt 10 keep, 30 decay, 600 zero vol; reconstruction identity holds
- uint24 / uint20 / WAD / negatives / filter>decay fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/PairParameterHelper.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `432769f0cb5d5e6405194726e8685ff521cb2461` SHA-256 `9b54c786afc6bd7b50e52752e2ba0a57731d359d13f3d981bdaf4e6f68d65e1d`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
