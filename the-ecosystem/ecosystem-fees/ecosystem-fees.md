# PrimeFi Fees

These are the PrimeFi v2 settings read on-chain on 25 December 2026. PrimeFi v2 is [withdraw-only](https://docs.primefi.xyz/security/market-status).

## Interest

Borrowers pay interest. The reserve factor is the part kept by the protocol, and depositors receive the rest.

| Asset | Reserve factor |
| --- | --- |
| All assets except PRFI | 26.67% |
| PRFI | 75% |

## Liquidations

When a position is liquidated, a bonus is taken from its collateral. Half goes to the liquidator and half to the protocol.

| Collateral | Total bonus |
| --- | --- |
| Most assets | 15% |
| psXDC | 7.5% |
| PRFI | 0.5% |

## Leaving PRFI vesting early

PRFI earned as a v2 reward vests over 90 days. Leaving early costs a penalty that falls from 90% to 25% during that time. See [Vesting](https://docs.primefi.xyz/product/prime-liquidity-provider-plp/rewards/vesting).

{% hint style="info" %}
A share of PrimeFi fees for PRFI NFT holders is planned and not active.
{% endhint %}
