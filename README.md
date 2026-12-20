# SwiftChain

**A Sepolia-testnet remittance prototype: wallet-signed ETH and Circle USDC transfers, INR-denominated pricing, and an off-chain transfer ledger reconciled against on-chain receipts.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![wagmi 3 + viem 2](https://img.shields.io/badge/wagmi_3_%2B_viem_2-EVM-1C1C1C)
![Drizzle + Neon Postgres](https://img.shields.io/badge/Drizzle-Neon_Postgres-C5F74F?logo=drizzle&logoColor=black)
![Network: Sepolia](https://img.shields.io/badge/network-Ethereum_Sepolia-6B8AFF?logo=ethereum&logoColor=white)

Repository: [github.com/CherukuriPavanKumar/SwiftChain](https://github.com/CherukuriPavanKumar/SwiftChain)

---

## Overview

SwiftChain explores stablecoin settlement as an alternative to bank wires and money-transfer operators for sending money out of India. A signed-in user connects an EVM wallet, picks an asset (native Sepolia ETH or Circle's Sepolia USDC), and sends it to a recipient address. The application:

- prices the asset in INR and USD from live market data,
- builds the transaction in the browser and has the user's wallet sign and broadcast it,
- records the transfer and its INR pricing metadata in Postgres, keyed by transaction hash,
- tracks the transaction to a receipt and moves the record through a server-enforced state machine.

**The core design choice:** the blockchain is the settlement layer, and the database is an application-side ledger *about* that settlement. SwiftChain deploys no smart contracts of its own. It sends plain native-ETH transfers and calls `transfer()` on Circle's existing USDC ERC-20 contract. Funds never pass through anything SwiftChain controls, and the server never holds a key.

**Status:** this is a development prototype that runs on Ethereum Sepolia only. No real money moves. INR is never on-chain, since fiat values are display and record-keeping only, and the "destination payout" (fiat delivery to the recipient) is a labelled simulation. The project has not been audited.

---

## Core capabilities

### Implemented

| Capability | Where | Notes |
|---|---|---|
| Wallet connection | `config.ts`, dashboard header/sidebar/wallet views | wagmi connectors: injected MetaMask, generic injected, WalletConnect, Safe |
| Network gating to Sepolia | `send-money-view.tsx` | Sending is blocked off Sepolia. The UI offers `switchChain` and a `wallet_addEthereumChain` helper |
| Native ETH transfer | `send-money-view.tsx` | `sendTransactionAsync({ to, value, gas, gasPrice })` |
| USDC (ERC-20) transfer | `send-money-view.tsx`, `lib/tokens.ts` | `transfer(recipient, amount)` calldata encoded with viem, sent via `sendTransactionAsync` |
| Balance reads | `hooks/use-token-balances.ts` | `useBalance` (ETH) and `useReadContract` → `balanceOf` (USDC), both pinned to Sepolia |
| Gas estimation | `lib/tx-helper.ts` | `estimateGas` + 25%, `getGasPrice` + 20%, 1.5 gwei floor, legacy (type-0) pricing |
| Receipt tracking | `lib/tx-helper.ts`, `send-money-view.tsx` | viem polling (3 s interval, 120 s timeout) plus wagmi `useWaitForTransactionReceipt` |
| Server-side reconciliation | `app/api/transfers/reconcile/route.ts` | Re-checks receipts for the user's `pending` rows (max 20 per call) |
| Transfer ledger | `app/api/transfers/route.ts`, `lib/db/schema.ts` | Auth-gated create/update, Zod validation, state machine, tx-hash idempotency |
| Market data + INR/USD valuation | `app/api/exchange-rate/route.ts`, `lib/pricing.ts` | CoinGecko, with Binance + open.er-api.com fallback. Returns 503 rather than inventing a price |
| INR → token quote | `lib/quote.ts`, `exchange-view.tsx` | Indicative quote with gas estimate and a 60 s refresh countdown |
| Cost comparison | `lib/comparison.ts`, `exchange-view.tsx` | SwiftChain vs. bank wire vs. MTO, using illustrative fee assumptions |
| Email/password accounts | `lib/auth/server.ts`, `app/auth/*` | Neon Auth (Better Auth) via server actions |
| Activity history | `activity-view.tsx`, `recent-transactions.tsx`, `wallet-view.tsx` | Read from the database, with filters, pagination and an Etherscan link |

### Partially implemented

- **Transfer state machine.** `lib/transfer-state.ts` defines `draft → awaiting signature → pending → confirmed | failed`, plus `rejected`, and the API enforces it. The live send flow writes only `pending`, `confirmed` and `failed`. A transfer the user rejects in the wallet is shown as an error and never persisted.
- **"Lock rate & send".** The Exchange tab computes a quote and passes `(asset, amount)` to its callback. The dashboard keeps only the asset and switches to the Send tab, so the quoted amount and rate are not carried over or enforced.
- **Destination payout.** `payoutStatus` is set to `simulated_completed` as soon as the receipt is successful. No fiat rail is integrated.
- **Database migrations.** The committed migrations in `drizzle/` lag behind `lib/db/schema.ts`. See [Database](#database-and-persistence).

### Not implemented

- Custom Solidity contracts (escrow, payment router, fee collection). None exist in the repository.
- Mainnet or L2 support for payments. `mainnet` and `base` are configured in wagmi, but the payment path is hard-wired to Sepolia.
- Sign-In with Ethereum, or any binding between a user account and a wallet address.
- On-chain indexing. History only contains transfers made through the app.
- Global state store. `zustand` is listed in `package.json` but not imported anywhere. State lives in React component state, the wagmi store, and the TanStack Query cache.

---

## System architecture

```mermaid
flowchart LR
    User((User))

    subgraph Browser["Browser - Next.js client components"]
        UI["Dashboard views<br/>send / exchange / activity / wallet"]
        RQ["TanStack Query cache<br/>prices, transfers"]
        WG["wagmi config<br/>connectors + Sepolia transports"]
        PC["viem public client<br/>lib/tx-helper.ts"]
    end

    Wallet["Wallet<br/>MetaMask / injected /<br/>WalletConnect / Safe"]

    subgraph Server["Next.js server"]
        PX["proxy.ts<br/>cookie-based route gating"]
        AUTHR["/api/auth/* + server actions"]
        RATE["/api/exchange-rate"]
        TX["/api/transfers"]
        REC["/api/transfers/reconcile"]
    end

    subgraph Chain["Ethereum Sepolia"]
        RPC["RPC pool<br/>Alchemy optional, Tenderly,<br/>thirdweb, viem default"]
        USDC["Circle USDC<br/>ERC-20 contract"]
    end

    DB[("Neon Postgres<br/>transfers table<br/>Drizzle neon-http")]
    NA["Neon Auth service"]
    PRICES["CoinGecko<br/>fallback: Binance +<br/>open.er-api.com"]

    User --> UI
    UI <--> RQ
    UI --> WG
    WG -- "sign request" --> Wallet
    Wallet -- "signed tx broadcast" --> RPC
    RPC --> USDC
    WG -- "reads: balances, gas, blocks" --> RPC
    PC -- "estimateGas, receipts" --> RPC
    RQ -- "fetch" --> RATE
    RQ -- "fetch / POST / PATCH" --> TX
    UI -- "POST" --> REC
    RATE --> PRICES
    TX --> DB
    REC --> DB
    REC -- "getTransactionReceipt" --> RPC
    TX -.->|session| NA
    AUTHR --> NA
    PX -.->|redirects| UI
```

| Layer | Responsibility |
|---|---|
| **Route gating** (`proxy.ts`) | Next.js 16 proxy (the successor to `middleware.ts`). It checks only whether a session-looking cookie is present: signed-out visitors to `/app` are sent to `/auth/sign-in`, signed-in visitors to `/` or `/auth/*` are sent to `/app`, and the legacy paths `/send`, `/wallet` and the rest go to `/app?tab=…`. Real session validation happens in `app/app/page.tsx` and in each API route. |
| **Dashboard** (`app/app/page.tsx` → `overview-dashboard.tsx`) | A server component validates the session and renders one client component, which switches between six tabs in local state. All wallet and blockchain interaction is client-side. |
| **Wallet / chain client** (`config.ts`, `lib/tx-helper.ts`) | wagmi handles connection, signing, balance reads and chain switching. A separate viem `PublicClient` on a `fallback()` RPC pool estimates gas and polls receipts, because the wallet's own RPC was unreliable on Sepolia. |
| **Server-state** (TanStack Query) | `["multi-asset-price"]` refreshes every 60 s. `["transfers", address]` polls every 2.5–15 s depending on the view, and mutations invalidate `["transfers"]`. |
| **API** (`app/api/*`) | Route handlers proxy market data, persist and update transfer records, and reconcile pending transfers against chain receipts. The server never signs a transaction. |
| **Persistence** (`lib/db/*`) | Drizzle over Neon's HTTP driver, with one `transfers` table. `lib/db/client.ts` installs an IPv4-only `fetch` shim for `*.neon.tech` hosts, to work around IPv6 failures in the author's environment. |
| **Auth** (`lib/auth/server.ts`) | A Neon Auth server instance, wrapped so cookie writes during Server Component rendering are silently ignored. It provides email/password sign-up, sign-in and sign-out through server actions. |

---

## Payment lifecycle

This traces the live path in `app/components/dashboard/send-money-view.tsx`, the **Send** tab.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant V as SendMoneyView
    participant P as viem PublicClient
    participant W as Wallet
    participant S as Sepolia
    participant A as /api/transfers
    participant D as Postgres

    U->>V: Choose ETH or USDC, recipient, amount
    V->>V: validateForm()<br/>wallet connected, chain is Sepolia,<br/>isAddress(recipient), amount > 0, balance check
    alt validation fails
        V-->>U: Inline error, nothing sent
    end
    V->>P: estimateGas + getGasPrice
    P-->>V: gas x1.25, gasPrice x1.2 (floor 1.5 gwei)
    V->>W: sendTransactionAsync(to, value or USDC transfer calldata, gas, gasPrice)
    alt user rejects in wallet
        W-->>V: UserRejectedRequestError
        V-->>U: "Transaction was cancelled in your wallet." No DB row
    end
    W->>S: Broadcast signed transaction
    W-->>V: txHash
    V->>A: POST status=pending, txHash, INR estimate, reference rate
    A->>A: Session check (401), rate limit (429), Zod (400)
    A->>D: SELECT by txHash (idempotency)
    alt hash already recorded
        D-->>A: existing row, returned with 200
    else new
        A->>D: INSERT, returned with 201
    end
    V-->>U: Open settlement tracker (pending) with Etherscan link
    loop every 3 s, up to 120 s
        V->>P: waitForTransactionReceipt(txHash)
    end
    S-->>P: Receipt
    alt receipt.status = success
        V->>A: PATCH status=confirmed, payoutStatus=simulated_completed
        A->>A: canTransition(pending, confirmed)
        A->>D: UPDATE
        V-->>U: Confirmed, then simulated payout shown complete
    else receipt.status = reverted
        V->>A: PATCH status=failed
        A->>D: UPDATE
        V-->>U: Failed
    else no receipt within 120 s
        Note over V,D: Row stays pending. The Activity tab later calls<br/>POST /api/transfers/reconcile to settle it server-side
    end
```

### Scenario handling, as implemented

| Scenario | Behaviour |
|---|---|
| **Wrong network** | `isSepolia` gates the form. The user gets a "Switch to Sepolia" button (`useSwitchChain`) and a helper that calls `wallet_addEthereumChain` with thirdweb and Tenderly RPCs. |
| **Insufficient funds** | ETH: the amount is compared with the balance, but the gas cost is *not* included in that check. The "Max" button leaves 0.001 ETH. USDC: the token balance is compared with the amount, and the ETH balance only has to be greater than zero. No exact gas-cost check exists, so a send can still fail at the wallet or node. |
| **Wallet rejection** | The error message is matched for `User rejected` and shown as a cancellation. Nothing is persisted. |
| **RPC rate limiting** | Messages containing Infura or "too many errors" produce a hint to switch the wallet RPC. |
| **Pending** | The row is `pending` with a hash. The tracker modal and Activity list poll. Stale rows are reconciled by `/api/transfers/reconcile` when the Activity tab mounts with pending items. |
| **Reverted** | The row becomes `failed`, and `payoutStatus` is set to `failed`. |
| **Transaction hash** | Stored in `transfers.transaction` (66 characters) and validated with `^0x[a-fA-F0-9]{64}$`. The UI shows it truncated, with a link to `sepolia.etherscan.io/tx/<hash>`. |
| **Duplicate submission** | The submit button is disabled while the wallet prompt is open. The server returns the existing row if the same hash is POSTed again. The schema also declares a partial unique index on the hash, but see the migration caveat below. |
| **Recording fails after broadcast** | If `POST /api/transfers` fails, for example with a 401, the on-chain transaction has still happened. The user sees the API error, and receipt polling for that transaction is not started. |

> **Note:** `useWaitForTransactionReceipt` in the Send view watches the hash returned by `useWriteContract` when USDC is selected. The live USDC path uses `sendTransactionAsync`, so for USDC that hook never fires, and confirmation relies only on `pollReceiptAndConfirm`.

---

## Smart contracts and blockchain integration

**SwiftChain contains no Solidity source, no compiled artifacts and no deployment tooling** (no Hardhat or Foundry). Every on-chain interaction targets either the native ETH transfer mechanism or a contract SwiftChain does not own:

| Contract | Address (Sepolia) | Defined in | Used functions |
|---|---|---|---|
| Circle USDC (ERC-20, 6 decimals) | `0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238` | `lib/tokens.ts` | `balanceOf(address)` (read), `transfer(address,uint256)` (write) |

The ABI is a hand-written minimal fragment, `ERC20_MINIMAL_ABI` in `lib/tokens.ts`, covering `balanceOf`, `decimals`, `symbol` and `transfer`. No events are subscribed to. Settlement is detected from transaction receipts (`receipt.status`), not from `Transfer` logs.

### Networks

- **wagmi chains:** `mainnet`, `base`, `sepolia` (`config.ts`). Each transport is a viem `fallback([...])`, with Alchemy first when `NEXT_PUBLIC_ALCHEMY_API_KEY` is set.
- **Payment chain:** Sepolia only (chain ID `11155111`). Balances, gas estimation, the quote engine (`chainId: sepolia.id`) and the API's recorded `chainId` are all pinned to Sepolia.
- `config.ts` sets `ssr: true` so wagmi can hydrate after server rendering.

### Transaction construction

- **ETH:** `{ to, value: parseEther(amount), gas, gasPrice }`
- **USDC:** `{ to: USDC_ADDRESS, data: encodeFunctionData(transfer, [recipient, parseUnits(amount, 6)]), gas, gasPrice }`
- Legacy `gasPrice` (type-0) is used on purpose. `lib/tx-helper.ts` explains that some Sepolia RPCs returned EIP-1559 fee values that MetaMask rejected.
- Gas is always paid in Sepolia ETH, including for USDC transfers.

### Confirmation

Two independent paths can move a row out of `pending`:

1. **Client:** `pollReceiptAndConfirm()` polls the RPC pool, then PATCHes `/api/transfers`. For ETH, wagmi's `useWaitForTransactionReceipt` effect may send the same PATCH. A repeat PATCH to an unchanged status passes the transition check.
2. **Server:** `POST /api/transfers/reconcile` calls `getTransactionReceipt` for up to 20 of the caller's `pending` rows and writes `confirmed` or `failed`. A missing receipt leaves the row `pending`.

No confirmation-depth requirement is applied. A single successful receipt is treated as final.

### Wallet lifecycle

Connection uses `useConnect` with the configured connectors. The Send view prefers a MetaMask connector and opens metamask.io if no `window.ethereum` exists. Disconnection uses `useDisconnect`, from the header, sidebar or account view. Account and chain changes trigger a balance refetch in `useTokenBalances`.

---

## Currency and exchange rates

All fiat handling is **off-chain and informational**. Nothing in the payment path converts INR to crypto on-chain. The user enters a token amount, and INR figures are estimates attached to the record.

| Aspect | Implementation |
|---|---|
| **Source** | `GET /api/exchange-rate` calls CoinGecko `simple/price` for `ethereum,usd-coin` in USD and INR when `CG_API_KEY` is set (sent as `x-cg-demo-api-key`). Otherwise, or on failure, it uses Binance `ETHUSDT` plus open.er-api.com USD→INR, with USDC taken as 1.00 USD. If both fail, it returns **HTTP 503**, never a fabricated rate. |
| **Caching** | The route is ISR with `revalidate = 60` and sends `Cache-Control: s-maxage=60, stale-while-revalidate=30`. On the client, `useEthPrice()` refetches every 60 s, with `staleTime` 45 s and 2 retries. |
| **Validation** | `getMarketSnapshot()` (`lib/pricing.ts`) accepts only positive finite numbers, sets `available: false` when ETH or USDC INR prices are missing, and flags data older than 180 s as `isStale`. |
| **Representation** | On-chain quantities are `bigint` base units (`parseUnits`/`formatUnits`). Fiat values are JS `number`s rounded to cents. Quote amounts are fixed to 6 decimals before `parseUnits`. Formatters in `lib/format.ts` return `"Unavailable"` rather than `NaN` or `0`. |
| **Where conversion runs** | In the browser, from the shared snapshot. The server only fetches and normalises the prices. |
| **Persisted** | `inr_source_amount` (an estimate derived from the token amount), `reference_rate` (INR per token), and `estimated_destination_usd`. All are stored as strings. |
| **Quote engine** | `calculateRemittanceQuote()` gives INR → token amount, an estimated gas fee in ETH and INR, a 0% platform fee and a 60 s TTL. It is used by the Exchange tab. The quote is **not** carried into the Send flow or enforced. |
| **Comparison** | `calculateRemittanceComparison()` uses the live USD/INR rate for the SwiftChain row. The bank-wire and MTO rows use fixed illustrative assumptions (₹1,500 + 3% FX + $15 intermediary; ₹400 + 2.2% FX). The GBP, EUR and AED corridor multipliers are hard-coded constants, not live rates. |

---

## Database and persistence

Neon serverless Postgres is accessed through `drizzle-orm/neon-http` (`lib/db/client.ts`). It has a single table:

**`transfers`** (`lib/db/schema.ts`)

| Column | Type | Notes |
|---|---|---|
| `id` | integer identity PK | |
| `user_id` | varchar(255), nullable | Neon Auth user ID. Rows with a null value are "legacy", and any signed-in user can claim them on update |
| `sender_address`, `recipient_address` | varchar(42) | As submitted by the client. Not checked against the transaction |
| `amount` | varchar | Decimal string in token units |
| `chain_id` | integer | |
| `asset_symbol`, `token_address` | varchar | `ETH` / `USDC`. The token address is set for USDC |
| `inr_source_amount`, `reference_rate`, `estimated_destination_usd`, `network_fee_eth`, `platform_fee_inr` | varchar, nullable | Pricing metadata |
| `status` | varchar(30) | State-machine value |
| `transaction` | varchar(66), nullable | Transaction hash |
| `is_simulated_payout`, `payout_status`, `payout_completed_at` | | Simulated payout fields |
| `created_at`, `confirmed_at`, `updated_at` | timestamptz | |

**Users** are managed by the Neon Auth service. There is no local `users` table. **Wallet addresses** appear only as sender and recipient on transfer rows, and are not linked to accounts.

**History** comes from this table, not from the chain. The chain is consulted only to resolve the status of known hashes.

> **Migration drift:** the three migrations in `drizzle/` create `transfers` (and a `db_test` table that is later dropped), but they do **not** add the `updated_at` column or the `transfers_transaction_hash_unique` partial index that `schema.ts` declares. A database built with `drizzle-kit migrate` alone will be missing `updated_at`, and the PATCH and reconcile endpoints write to that column. Use `drizzle-kit push`, which syncs from `schema.ts`, as shown below, or generate a new migration.

---

## Technology stack

| Technology | Version (package.json) | Used for |
|---|---|---|
| Next.js (App Router) | 16.3.3 | Pages, route handlers, server actions, `proxy.ts` routing |
| React | 19.2.8 | UI |
| TypeScript | ^5 | Strict mode, `@/*` path alias |
| Tailwind CSS | ^4 | Styling via `@tailwindcss/postcss`. No component library; icons from `lucide-react` |
| wagmi | ^3.7.7 | Wallet connectors, signing, balance and contract reads, chain switching |
| viem | ^2.56.1 | Public client, gas and receipt polling, ABI encoding, unit conversion |
| TanStack Query | ^5.102.8 | Market data and transfer-list caching and polling |
| Drizzle ORM / drizzle-kit | ^1.0.0-rc.4 | Schema, queries, schema push and migrations |
| Neon serverless Postgres | `@neondatabase/serverless` ^1.2.0 | Database (HTTP driver) |
| Neon Auth | `@neondatabase/auth` ^0.6.0-beta | Email/password sessions |
| Zod | ^4.5.4 | API request validation |
| AWS SDK S3 client | ^3.1152.0 | Neon Object Storage, used only by `/api/neon/health` |
| Vitest | ^5.0.5 | Unit tests |
| ESLint | ^9 | `eslint-config-next` (core-web-vitals + TypeScript) |

`zustand`, `pg`, `@metamask/connect-evm`, `@metamask/connect-multichain` and `@neon/env` are declared dependencies with no imports in application code.

---

## Project structure

```text
.
├── app/
│   ├── app/page.tsx                # Authenticated dashboard entry (server component, session check)
│   ├── page.tsx, landing/          # Public landing page
│   ├── auth/                       # sign-in / sign-up / sign-out pages and server actions
│   ├── api/
│   │   ├── exchange-rate/route.ts  # Market data proxy (CoinGecko → Binance fallback)
│   │   ├── transfers/route.ts      # GET / POST / PATCH transfer ledger
│   │   ├── transfers/reconcile/    # Server-side receipt reconciliation
│   │   ├── auth/[...path]/         # Neon Auth proxy handler
│   │   └── neon/health/            # DB + object-storage health check
│   ├── components/
│   │   ├── dashboard/              # Tab views: send-money, exchange, activity, wallet, account …
│   │   ├── settlement-tracker-modal.tsx
│   │   └── eth-price-ticker.tsx    # useEthPrice() / useMarketSnapshot() hooks
│   └── send/, wallet/, …           # Legacy routes that redirect to /app?tab=…
├── wagmi/web_provider.tsx          # WagmiProvider + QueryClientProvider
├── config.ts                       # wagmi config: chains, connectors, RPC fallbacks
├── hooks/use-token-balances.ts     # ETH + USDC balances on Sepolia
├── lib/
│   ├── tokens.ts                   # Supported assets, USDC address, minimal ERC-20 ABI
│   ├── tx-helper.ts                # viem public client, gas params, receipt polling
│   ├── transfer-state.ts           # State machine (canTransition)
│   ├── transfer-client.ts          # Typed fetch wrappers for /api/transfers
│   ├── pricing.ts, quote.ts        # Market snapshot, valuation, INR → token quote
│   ├── comparison.ts, format.ts    # Rail comparison, number/currency formatting
│   ├── db/                         # Drizzle client, schema, connection test
│   └── auth/                       # Neon Auth server/client instances
├── drizzle/                        # Generated migrations (see migration drift note)
├── tests/                          # Vitest suites
├── scripts/                        # Quote/comparison sanity scripts, stale-pending fixer
├── proxy.ts                        # Cookie-based route gating
├── drizzle.config.ts, neon.ts      # drizzle-kit and Neon project config
└── .env.example
```

Some files are present but not reachable from the UI. `app/components/inr-eth-calculator.tsx`, `transfer-review-modal.tsx`, `savings-comparison.tsx`, `app/transfer-history.tsx`, `eth-price-ticker.tsx`'s default ticker component, `wagmi/connection.tsx`, `wagmi/send-transaction.tsx` and `wagmi/profile.tsx` are imported by the dashboard (or by each other) but never rendered. `transfer-review-modal.tsx` and `wagmi/send-transaction.tsx` are earlier implementations of the send flow.

---

## Getting started

### Prerequisites

- **Node.js ≥ 20.9** (required by Next.js 16) and **npm**. The repository ships a `package-lock.json`.
- A **Neon** project with a Postgres database and Neon Auth enabled. The code uses Neon-specific drivers (`neon-http`, `@neondatabase/auth`), so a plain local Postgres is not a drop-in replacement.
- **Neon Object Storage** (S3-compatible) credentials. These are needed for `npm run build`. See [Environment variables](#environment-variables).
- A browser wallet, such as MetaMask, with Sepolia test funds:
  - Sepolia ETH, for gas and ETH transfers. `lib/tokens.ts` links `https://sepoliafaucet.com/`.
  - Sepolia USDC from Circle's faucet: `https://faucet.circle.com/`.

### Install and run

```bash
git clone https://github.com/CherukuriPavanKumar/SwiftChain.git
cd SwiftChain

npm install                      # .npmrc sets legacy-peer-deps=true

cp .env.example .env.local       # then fill in the values (see below)

npx drizzle-kit push             # create/sync the transfers table from lib/db/schema.ts
npx tsx lib/db/test-connection.ts  # optional: confirms DATABASE_URL works

npm run dev                      # http://localhost:3000
```

`npm run dev` runs `NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt next dev`. That CA path is Linux-specific. On other systems, run `npx next dev` directly.

Then sign up at `/auth/sign-up`, open the **Wallet** or **Send** tab, connect your wallet, switch to Sepolia, and send a small amount.

### Tests and builds

```bash
npm test             # vitest run: 6 suites, 29 tests
npm run test:watch   # vitest in watch mode
npm run lint         # eslint
npx tsc --noEmit     # type check
npm run build        # production build
npm start            # serve the production build
```

The test suites cover pure logic only: `quote`, `comparison`, `pricing`, `format`, `tokens` and `transfer-state`. There are no tests for API routes, database access, wallet flows or React components.

At the time of writing, `npm test`, `npx tsc --noEmit` and `npm run build` succeed. `npm run lint` reports **33 errors and 26 warnings**, mostly `no-explicit-any`, `no-unused-vars` and React-hooks purity rules, so it exits non-zero.

---

## Environment variables

Every variable below is read by application code, unless noted. Next.js loads them from `.env.local`, and `drizzle.config.ts` loads `.env.local` explicitly.

| Variable | Purpose | Required | Example |
|---|---|---|---|
| `DATABASE_URL` | Neon pooled connection string used at runtime. `lib/db/client.ts` throws on import if it is unset | Yes | `postgresql://USER:PASSWORD@ep-xxxx-pooler.REGION.aws.neon.tech/neondb?sslmode=require` |
| `DATABASE_URL_UNPOOLED` | Direct connection string. `drizzle-kit` prefers it and falls back to `DATABASE_URL` | No | `postgresql://USER:PASSWORD@ep-xxxx.REGION.aws.neon.tech/neondb?sslmode=require` |
| `NEON_AUTH_BASE_URL` | Neon Auth endpoint for this project | Yes | `https://YOUR-AUTH-ENDPOINT.example` |
| `NEON_AUTH_COOKIE_SECRET` | Secret for session cookies, validated by `@neondatabase/auth`. `.env.example` asks for 32+ characters | Yes | `replace-with-a-long-random-string` |
| `CG_API_KEY` | CoinGecko demo API key. Without it, prices come from the Binance + open.er-api.com fallback | No | `CG-your-demo-key` |
| `NEXT_PUBLIC_ALCHEMY_API_KEY` | Adds Alchemy as the first RPC for mainnet, Base and Sepolia (client and server). **Bundled into browser JavaScript** | No | `your-alchemy-key` |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | WalletConnect Cloud project ID. `config.ts` has a hard-coded fallback | No | `your-walletconnect-project-id` |
| `AWS_ACCESS_KEY_ID` | Neon Object Storage access key | For build + `/api/neon/health` | `your-access-key-id` |
| `AWS_SECRET_ACCESS_KEY` | Neon Object Storage secret | For build + `/api/neon/health` | `your-secret-access-key` |
| `AWS_ENDPOINT_URL_S3` | Neon Object Storage endpoint | For build + `/api/neon/health` | `https://YOUR-STORAGE-ENDPOINT.example` |
| `AWS_REGION` | Object storage region | For build + `/api/neon/health` | `us-east-2` |
| `NEXT_PUBLIC_ALCHEMY_RPC_URL` | Only read by `scripts/fix-stale-pending.ts` | No | `https://eth-sepolia.g.alchemy.com/v2/your-key` |

Notes:

- `lib/storage.ts` throws on import when any `AWS_*` value is empty. `next build` loads every route while collecting page data, so the build fails if these are missing. This was verified by building with them blank. During `next dev`, only requests to `/api/neon/health` are affected.
- `NEON_BRANCH` appears in `.env.example` but is not read by any code.
- `NEXT_PUBLIC_ALCHEMY_API_KEY` is used in code but is missing from `.env.example`.
- No private key, mnemonic or signing key is used by the application. All signing happens in the user's wallet.

---

## Development workflow

**Running locally.** Use `npm run dev`. The dashboard lives at `/app?tab=overview|send|exchange|activity|wallet|account`.

**Working with Sepolia.** No local chain (Anvil or Hardhat) is configured. Development runs against public Sepolia. If your wallet's default RPC is rate-limited, use the in-app "add Sepolia RPC" helper on the Send tab, or set `NEXT_PUBLIC_ALCHEMY_API_KEY` to improve the app-side RPC pool. Note that the wallet still broadcasts through its own RPC.

**Contracts.** There is nothing to compile or deploy. To support another ERC-20, add an entry to `SUPPORTED_TOKENS` in `lib/tokens.ts`. Several components assume exactly `ETH | USDC`, so the `SupportedAssetSymbol` type and the UI would need extending too.

**Database changes.** Edit `lib/db/schema.ts`, then either:

```bash
npx drizzle-kit push       # apply schema directly (what the drift note above assumes)
npx drizzle-kit generate   # or emit a new SQL migration into drizzle/
npx drizzle-kit migrate    # and apply it
```

**Reconciling stuck transfers.** Opening the Activity tab triggers `POST /api/transfers/reconcile` for the signed-in user. There is also a maintenance script. It does not load `.env.local` itself, and it updates **every** pending row in the database regardless of owner, bypassing the API's state-machine checks. It also marks hash-less pending rows as `failed`.

```bash
npx tsx --env-file=.env.local scripts/fix-stale-pending.ts
```

**Logic sanity scripts.** These print sample calculations and do not touch the database or the network:

```bash
npx tsx scripts/test-quote.ts
npx tsx scripts/test-comparison.ts
```

**Health check.** `GET /api/neon/health` runs `select 1` against Postgres and lists one object in the `assets` bucket.

---

## Security considerations

This section describes the boundaries that exist in the code. It is not an assessment, and the project has not been audited. Any production deployment needs an independent security review.

**What the design gets right**

- **No custody.** The server never sees a private key or signs anything. Every transaction is built in the browser and signed in the user's wallet.
- **Server-side input validation.** POST and PATCH bodies are parsed with Zod. Addresses must match `^0x[a-fA-F0-9]{40}$`, hashes `^0x[a-fA-F0-9]{64}$`, amounts must be positive, and status must be in the enum.
- **State machine enforced on the server.** Terminal states (`confirmed`, `failed`, `rejected`) return 409 on change, and invalid transitions return 422 with the allowed targets.
- **Authenticated writes.** POST and PATCH on `/api/transfers` and the reconcile endpoint return 401 without a valid Neon Auth session. Updates are scoped to `user_id = session user`, or to legacy rows where `user_id IS NULL`.
- **Rate limiting.** 20 POSTs and 20 PATCHes per user per 60 s fixed window, kept in process memory.
- **Market data failures** produce a 503 and "Unavailable" in the UI, rather than a default price.

**Known gaps**

- **The client asserts transfer status.** PATCH accepts `status: "confirmed"` from the browser after checking only the state transition, not the chain. Likewise, POST does not verify that `transactionHash` exists or that its sender, recipient and amount match the submitted fields. The reconcile endpoint is the only server-side chain check, and it only acts on `pending` rows.
- **Unauthenticated history lookup.** `GET /api/transfers?wallet=0x…` without a session returns every row where that address is sender or recipient, including INR amounts and rates.
- **Legacy-row claiming.** Any signed-in user can PATCH a row with `user_id IS NULL`, and doing so assigns the row to them.
- **Cookie-presence routing.** `proxy.ts` only checks that a session-like cookie exists. Pages and APIs re-validate, but the proxy alone is not an auth boundary.
- **In-memory rate limiting** resets on restart and is per-instance in serverless deployments.
- **Exposed keys.** `NEXT_PUBLIC_ALCHEMY_API_KEY` is shipped to the browser by design. Restrict it, for example by allowed origins, in the Alchemy dashboard. The WalletConnect project ID has a hard-coded fallback in `config.ts`.
- **Single-receipt finality.** There is no confirmation-depth policy, which is acceptable on a testnet but not for real value.
- **Gas pricing.** Fees use legacy `gasPrice` plus buffers and are not EIP-1559 aware.
- **TLS workaround.** The custom IPv4 `fetch` shim in `lib/db/client.ts` handles Neon traffic over Node's `https` module, with SNI set explicitly. It changes how database requests are transported, so review it before deploying anywhere else.

---

## Current limitations and roadmap

**Existing limitations, established from the code**

- Sepolia only. ETH and Circle USDC are the only assets.
- The INR→token quote on the Exchange tab is informational. The Send tab takes a token amount and does not apply a locked rate.
- Destination payout is simulated (`payoutStatus: simulated_completed`). There is no fiat on- or off-ramp, KYC or AML.
- History covers only transfers initiated in the app. There is no chain indexing or event subscription.
- Migrations in `drizzle/` are behind `schema.ts`.
- The UI copy says rates are "guaranteed for 60 seconds". Nothing enforces that.
- The Recent Transactions widget labels rows with rotating placeholder descriptions ("Vendor payment", "Treasury rebalance", …) chosen by list index, not real metadata.
- Lint does not pass, and several components and dependencies are unused (listed above).
- There are no integration or end-to-end tests.

**Roadmap.** The repository has no committed roadmap or issue tracker content. `ARCHITECTURE.md` lists production prerequisites the authors identified: mainnet or L2 deployment, a real fiat ramp, Redis-backed rate limiting, KYC/AML, banking-partner integration, and a double-entry ledger with an audit log. Treat these as stated intentions, not scheduled work.

For the original design rationale, see [`ARCHITECTURE.md`](ARCHITECTURE.md). Parts of it predate the current code. For example, it describes a 3-second payout delay that the current tracker does not have.

---

## License

No license file or `license` field in `package.json` is present. Under default copyright rules, no rights to use, modify or distribute this code are granted unless the authors add a license.
