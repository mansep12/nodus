# Nodus

**Multilateral debt netting between businesses on Stellar.** Nodus finds circles of debt between small businesses, cancels them all at once in one atomic Soroban transaction and moves only the net balance.

[![CI](https://github.com/mansep12/nodus/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mansep12/nodus/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Network: Stellar testnet](https://img.shields.io/badge/network-Stellar%20testnet-black.svg)

🏆 **1st place, University Track** at [Find Your Way: Hackathon](https://blog.telluscoop.com/p/findyourway) ([winners](https://blog.telluscoop.com/p/ganadores-find-your-way-hackathon), in Spanish).

**[Live app](https://nodus-stellar.vercel.app)** (testnet) · **[Demo video](https://www.youtube.com/watch?v=HY0Obkx1N60)** (Spanish, English subtitles) · **[Architecture](docs/architecture.md)**

![The Nodus landing page: "cancel what you owe with what you are owed, without waiting to be paid", next to a circle of three businesses](docs/img/landing.png)

## The idea

Small businesses owe each other money in circles: A owes B, B owes C, C owes A. Each one waits to get paid before it can pay, and liquidity stays locked up.

Nodus finds those circles, cancels all the debts at once and settles only the net balance.

> In the example below, 270 in debt is cleared by moving 20.

## How it works

```mermaid
flowchart LR
    R["<b>1. Register</b><br/>the creditor records<br/>the debt, the debtor<br/>accepts it"]
    F["<b>2. Find</b><br/>an off-chain solver<br/>looks for circles"]
    S["<b>3. Sign</b><br/>each business signs<br/>only its own part<br/>with a passkey"]
    X["<b>4. Settle</b><br/>one transaction cancels<br/>every debt and moves<br/>the nets, or nothing happens"]
    R --> F --> S --> X
```

1. **Register.** The creditor registers what it is owed and the debtor accepts it with its signature.
2. **Find.** An off-chain solver finds debt circles and proposes the netting. It is not trusted: the contract checks everything again.
3. **Sign.** Each party sees how much its debt goes down, how much its receivables go down and how much it pays net, and signs only its own part.
4. **Settle.** With the last signature, a single transaction cancels every obligation in the circle and moves the net amounts. Either everything happens or nothing does.

![A circle of five businesses in the inbox: 870 cancelled by moving 70, four of five signatures collected](docs/img/circulo.png)

<sub>Screens of the app with made-up data (the `/muestra` routes of the development server). The app's interface is in Spanish.</sub>

## Why Stellar

A business stuck in a circle of debt waits to be paid, or pays a third party to get out: it borrows, or sells the invoice to a factor at a discount. Netting avoids that, and national systems such as Slovenia's have done it for decades, but through a central operator that every company has to trust. On Stellar a contract does that job:

- **No trusted operator and no custody.** Each participant signs only its own part (`require_auth`) and all the signatures travel in the same transaction. The server stores the signatures, runs the solver and submits the settlement, but it cannot alter what was signed and never holds the money; the contract validates everything again.
- **Atomic.** Cancelling the debts and paying the net amounts happen together or not at all.
- **Verifiable.** The contract events are the receipt.
- **Fast and cheap.** Ledgers close in about five seconds, so a circle settles seconds after the last signature. The 20-business settlement below paid about 0.11 XLM in fees on testnet, and fees go through a relayer, so a business never needs XLM.

## Two ways to settle

For a circle where A owes B 100, B owes C 80 and C owes A 90:

|                    | What gets cancelled                | Money that moves                        |
| ------------------ | ---------------------------------- | --------------------------------------- |
| **Settle all**     | The three debts in full: 270       | 20 (A and C pay 10 each, B receives 20) |
| **No money moved** | What the debts have in common: 240 | 0. Debts of 20 and 10 remain open       |

In both cases no one ends up better or worse off than before: what each business stops collecting equals what it stops owing plus what it receives.

## Tested on testnet

- **20 businesses in [a single transaction](https://stellar.expert/explorer/testnet/tx/da968b3a8e5ec4a1008d67e5f6ef1bc9df330bf922fbb0e58862245558039b63).** Each business is a passkey smart account. The 20 WebAuthn signatures were made by a script with software test keys (`packages/e2e`) and verified on chain by the accounts. Measured on 3 October 2026 against the protocol 29 limits, it used 33% of the compute and 44% of the transaction size the network allows; the size of the events was not measured. Testnet has since moved to protocol 30.
- **3 businesses [without moving money](https://stellar.expert/explorer/testnet/tx/a2f068a9bf2dbdf736ddabf5860edcce487f0bf3230af49e246881f819558fdd),** settled through the app's API and the relayer, which paid the fee. It was driven by a script against a local instance of the app, with software test keys (`bun run e2e:web`).
- **3 businesses [from the live app](https://stellar.expert/explorer/testnet/tx/1ee32827c52b566dc9e504f19637c537fa8ac7367f39305e621ad5925b9b59ba),** on 4 December 2026: 270 cancelled by moving 20, signed at `nodus-stellar.vercel.app` by the example businesses any visitor can try (see below), with the fee paid by the relayer.

## Architecture

```
contracts/nodus          Soroban contract (Rust): debt registry and atomic settlement
contracts/allowlist      Smart account policy: limits a key to some Nodus functions
packages/contract-client TypeScript client generated from the contract
packages/stellar         Network config, relayer and passkey signature verification
packages/solver          Circle solver
packages/db              Postgres schema and migrations
packages/indexer         Copies contract events to Postgres
packages/api             Types of what the API returns
packages/e2e             Deployment and end-to-end tests against testnet
apps/web                 Next.js app and its API
```

- **Contract.** The creditor registers (`register`) and can void (`cancel`); the debtor accepts or rejects (`accept`, `reject`) and can pay directly (`pay`). `settle` takes the debts to cancel, computes each party's net amount, requires authorization from all of them and moves the net amounts in the settlement token. `keep_alive` keeps open debts from expiring on the network.
- **Accounts.** Each business is an OpenZeppelin smart account controlled by a passkey. No seed phrases, no extensions. A backup passkey can be added, which can do everything, and an accountant's passkey, which registers and accepts debts but cannot settle or move money.
- **Fees.** Every transaction is sent through OpenZeppelin Relayer (Channels), so no business needs XLM.
- **Example businesses.** "Probar con un negocio de ejemplo" (try with an example business) on the landing page gives a visitor a made-up bakery and its neighbours without creating a passkey. These are test accounts: the server keeps their keys (encrypted), hands the bakery's to the visitor's browser and signs for the neighbours. They exist only on testnet; an account created from the app always starts with a passkey on the device, and the server holds no key of such an account.
- **Signatures.** Each business signs its authorization entry separately. The server stores and forwards them but cannot alter them: before signing, the browser checks that the entry is the `settle` call for exactly the debts and amounts of the circle the app shows, with no transfer other than its own net payment, and the server verifies each signature before accepting it.
- **Solver.** Runs off-chain, inside the app, every time the debts change. It is not trusted: the contract validates everything again.

The pieces, how they talk to each other and what each one is trusted with are in [docs/architecture.md](docs/architecture.md). The full reference, in Spanish, is [docs/arquitectura.md](docs/arquitectura.md), and the trust model is [docs/seguridad.md](docs/seguridad.md).

## How to run it

Requirements: [Bun](https://bun.sh), [Node.js](https://nodejs.org) (Next.js runs on it; CI uses version 24), Rust with the `wasm32v1-none` target and the [Stellar CLI](https://developers.stellar.org/docs/tools/cli/install-cli).

```bash
bun install
bun run contract:build                           # builds the contract and the policy
cp packages/e2e/.env.example packages/e2e/.env   # and fill in the relayer key
bun run deploy:testnet                           # deploys test token, contract and policy
bun run dev                                      # http://localhost:3000
```

`deploy:testnet` writes the addresses and keys the app needs to `apps/web/.env.local`. Without `DATABASE_URL` the app uses an embedded Postgres; with it, it connects to any Postgres (`bun run db:migrate` applies the schema). To deploy on Vercel with Supabase, or with the `Dockerfile`, see [deployment](docs/arquitectura.md#despliegue) (in Spanish).

### Tests

```bash
bun run contract:test    # contracts
bun run test             # solver, indexer, signatures and UI
bun run e2e:settle 3 10  # measures a settlement of 3 and of 10 businesses on testnet
bun run e2e:netting      # debts, indexer, solver and settlement on testnet
```

CI runs `format:check`, `lint`, `typecheck`, `bun run test`, the app build, the contract build and the contract tests. The end-to-end scripts (`e2e:*`) are run by hand: `e2e:settle` and `e2e:netting` talk to testnet directly, and with `--relayer` they send the settlement through the relayer; `e2e:web` and `e2e:roles` drive a running instance of the app through its API.

`bun run deploy:sandbox && bun run dev:sandbox` starts a second instance on port 3001 with test keys instead of passkeys, and `bun run e2e:web http://localhost:3001` walks through all of it. `bun run demo:neighbors <address>` gives your business two neighbors driven by a script, so you can close a circle without playing every role.

The animated scenes of the video live in `apps/web/src/components/pitch` and play at `/pitch` on the development server only; the deployed app answers that route with its "page not found" screen. How the video was made is in [pitch/README.md](pitch/README.md) (Spanish).

## Known limitations

- Debts are declared by the parties; there is no link to the invoices filed with the tax authority (SII, in Chile).
- Business identity is not verified: the name is just a label.
- On-chain netting has no legal or accounting effect on its own.
- Who owes whom and how much is public. The app does not name the third parties in a circle, but their debts are on-chain and the server sees all of them.
- The settlement token is a test asset, not real USDC.
- The app proposes circles of up to 8 businesses; the 20-business one was built with a script.
- Runs only on testnet and nothing is audited. What should be reviewed before mainnet is in [docs/seguridad.md](docs/seguridad.md).

## License

[MIT](LICENSE). Built for [Find Your Way: Hackathon](https://blog.telluscoop.com/p/findyourway), where it won 1st place in the University Track.
