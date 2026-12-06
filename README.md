# Fair-Batch-Exchange

An interactive simulation of a batch-auction exchange using the McAfee mechanism. It does not touch real money, wallets, or a blockchain — all state lives in memory and resets when the API server restarts.

## What it does

Place sealed buy/sell orders with a quantity and a limit price, then reveal and clear the batch once the simulated committee reaches its 3-of-5 threshold. The result reports matched quantity, the price paid by buyers, the price received by sellers, and any mechanism surplus.

- **Uniform-price branch:** every filled buyer and seller uses the same price.
- **Trade-reduction branch:** one marginal micro-unit is removed from the crossing allocation; buyers pay the marginal bid, sellers receive the marginal ask, and the retained spread appears as mechanism surplus.
- **Partial fills:** more competitive price levels fill first; orders at a tied marginal price share quantity pro rata, with integer remainders resolved by a deterministic order-id tie-break.

## Run it

```sh
pnpm install
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/fair-exchange run dev
```

The Replit artifact workflows provide the API and web-app ports automatically.

## Docs

- `USER_GUIDE.md` — how to use the simulator, read results, and run the failure lab
- `MECHANISM_COMPARISON.md` — mechanism comparison
- `STRATEGY_RISK_REPORT.md` — strategy and fairness analysis
- `whitepaper-outline.md` — whitepaper outline
- `threat_model.md` — threat model

## Developer commands

```sh
pnpm --filter @workspace/api-server run test:mechanisms
pnpm --filter @workspace/api-server run compare:mechanisms
pnpm --filter @workspace/api-server run strategy:risk
```

The active clearing mechanism is `artifacts/api-server/src/lib/mcafee.ts`; `max-volume.ts` is retained only as a comparator.

## Caveats

- The classic McAfee truthfulness result is for single-unit traders. This simulator accepts divisible quantities and therefore does **not** claim strategy-proof bidding.
- Orders are not encrypted, the committee and reveal are simulated, and there are no wallet signatures, asset transfers, contracts, or decentralized consensus. Do not treat any indicator in the app as a security, neutrality, or censorship-resistance claim.
