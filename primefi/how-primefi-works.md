# How PrimeFi Works

PrimeFi uses the same pool model as Aave: depositors supply assets to a pool, and borrowers take loans from it against collateral.

{% hint style="warning" %}
**PrimeFi v2 has been withdraw-only since 23 December 2026.** You can withdraw what is available and repay at any time. New deposits and borrows open again with PrimeFi v3, planned for March 2027. We will cover every v2 deposit before v3 launches. See [Market Status](https://docs.primefi.xyz/security/market-status).
{% endhint %}

## Depositors

* Deposits earn a variable rate paid by borrowers. On v2 it is capped at 15% APY.
* You can withdraw up to the liquidity available in the pool. More becomes available as loans are repaid.
* The protocol keeps part of the interest. See [PrimeFi Fees](../the-ecosystem/ecosystem-fees/ecosystem-fees.md).

## Borrowers

* Every loan needs collateral worth more than the loan.
* You can repay at any time, in full or in part.
* The Health Factor shows how close a loan is to liquidation. On v2, repaying is the way to raise it.

## Liquidations

A position with a Health Factor below 1 can be liquidated by anyone. The liquidator repays part of the loan and receives collateral plus half of the liquidation bonus. The protocol receives the other half.

## Cross-chain

v2 could deliver a loan on a different network from the collateral, using Stargate and LayerZero. That closed together with v2 borrows.

[Read the full PrimeFi docs](https://docs.primefi.xyz/)
