# Nodus architecture

How Nodus is built: what runs where, how a debt goes from registered to cancelled, and what each piece is trusted with. The idea is in the [README](../README.md). This page is a summary in English; the full reference, in Spanish, is [arquitectura.md](arquitectura.md), and the trust model with the open assumptions is [seguridad.md](seguridad.md).

Everything runs on Stellar **testnet**. Nothing is audited.

## The pieces

```mermaid
flowchart TB
    subgraph Browser["Each business's browser"]
        UI["React UI<br/>smart-account-kit"]
        PK(["Passkey<br/>(WebAuthn)"])
    end

    subgraph Server["Next.js app (Vercel)"]
        API["API routes<br/>sessions, proposals, notices"]
        IDX["Indexer<br/>packages/indexer"]
        SOL["Circle solver<br/>packages/solver"]
    end

    DB[("Postgres<br/>Supabase or<br/>embedded PGlite")]
    OZ["OpenZeppelin Relayer<br/>(Channels)<br/>submits, pays fees"]
    RPC["Soroban RPC · Horizon"]

    subgraph Chain["Stellar testnet"]
        NODUS["Nodus contract<br/>contracts/nodus"]
        ACC["Smart accounts<br/>(OpenZeppelin)<br/>one per business"]
        POL["Allowlist policy<br/>contracts/allowlist"]
        VER["WebAuthn verifier"]
        TOK["Settlement token<br/>(Stellar Asset Contract)"]
    end

    UI -- "/api/* with session cookie" --> API
    PK -. "signs auth entries" .- UI
    UI -- "simulates, reads" --> RPC
    API --- IDX
    API --- SOL
    API --> DB
    IDX -- "contract events" --> RPC
    API -- "signed invocations" --> OZ
    OZ --> NODUS
    RPC --- Chain
    NODUS -- "require_auth" --> ACC
    ACC --> VER
    ACC -. "accountant keys only" .-> POL
    NODUS -- "net transfers" --> TOK
```

| Piece                | Where it runs                                                                   | What it does                                                                                              | Code                                                           |
| -------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Nodus contract**   | Soroban                                                                         | Stores the debts and executes settlements. The source of truth.                                           | `contracts/nodus`                                              |
| **Smart accounts**   | Soroban: the OpenZeppelin account contract that `smart-account-kit` 0.8 deploys | One per business. Its context rules say which passkey may sign what.                                      | `ACCOUNT_WASM_HASH`, `WEBAUTHN_VERIFIER` in `packages/stellar` |
| **Allowlist policy** | Soroban                                                                         | Lets an accountant's key call only `register`, `accept` and `reject` on Nodus.                            | `contracts/allowlist`                                          |
| **Settlement token** | Stellar Asset Contract of a test asset named `USDC`, issued by the deployment   | Net amounts and direct payments move in it.                                                               | `deployWorld` in `packages/e2e/src/harness.ts`                 |
| **Relayer**          | OpenZeppelin Channels on testnet, an external service                           | Wraps each invocation in a transaction from its own accounts and pays the fee, so businesses need no XLM. | `relay` in `packages/stellar/src/index.ts`, `/api/relay`       |
| **Indexer**          | Inside the app, on reads and on the daily `/api/sync` cron                      | Copies contract events to Postgres and reconciles the copy against contract storage.                      | `packages/indexer`                                             |
| **Solver**           | Inside the app, after every change to debts or proposals                        | Finds circles among accepted debts and proposes settlements. Not trusted.                                 | `packages/solver`, `apps/web/src/server/circles.ts`            |
| **App and API**      | Next.js on Vercel (or the `Dockerfile`)                                         | UI, sessions, proposals and signature collection, notices, rate limits.                                   | `apps/web`                                                     |
| **Postgres**         | Supabase in production; PGlite (Postgres in WebAssembly) without `DATABASE_URL` | Copy of debts, proposals and signatures, known passkeys, names, notices, limits.                          | `packages/db`                                                  |

There are no separate processes: the indexer and the solver are libraries that run inside the Next.js routes. The only thing that runs without anyone opening the app is the daily cron that calls `/api/sync`.

## A debt's life

On chain a debt is `Obligation { debtor, creditor, amount, accepted, reference, due }`, stored under `Obligation(id)` with sequential ids.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending: register (creditor signs)
    pending --> rejected: reject (debtor)
    pending --> cancelled: cancel (creditor)
    pending --> accepted: accept (debtor)
    accepted --> cancelled: cancel (creditor)
    accepted --> accepted: settle or pay lowers the amount
    accepted --> settled: amount reaches 0
```

| Function                                             | Who signs  | What it does                                                                               |
| ---------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------ |
| `register(creditor, debtor, amount, reference, due)` | creditor   | Creates an unaccepted debt and returns its id.                                             |
| `accept(id)` / `reject(id)`                          | debtor     | Accepts it, or deletes it if not yet accepted. Only accepted debts can be settled or paid. |
| `cancel(id)`                                         | creditor   | Deletes it, accepted or not: forgiven, or paid off-chain.                                  |
| `pay(id, amount)`                                    | debtor     | Pays part or all of it in the token, directly to the creditor.                             |
| `settle(clearings)`                                  | each party | Cancels the given amounts of the given debts and moves only the nets. See below.           |
| `keep_alive(ids)`                                    | nobody     | Extends the ledger lifetime of open debts; the app's maintenance calls it weekly.          |

Every change emits an event (`Registered`, `Accepted`, `Rejected`, `Cancelled`, `Paid`, one `Cleared` per debt a settlement touches, and a `Settled` summary). The events are the public receipt, and the indexer turns them into rows.

`reference` is the SHA-256 of a text the creditor writes (an invoice number, say); the chain keeps only the hash. `due` is informative: the contract does not enforce it.

## Settling a circle

```mermaid
sequenceDiagram
    autonumber
    participant B as Business browser
    participant S as Nodus server
    participant R as Relayer (Channels)
    participant C as Nodus contract

    S->>S: Solver finds a circle among accepted debts
    B->>S: POST /api/proposals {clearings}
    S->>S: Circle must be one the solver offers now, payers must have balance
    S->>C: Simulate settle without signatures
    S-->>B: This party's unsigned auth entry (expires in ~1 day)
    B->>B: assertMatches: entry is for this account, calls settle with exactly the circle on screen, at most one transfer for the net shown
    B->>B: Passkey signs the auth entry
    B->>S: POST /api/proposals/{id}/signatures
    S->>S: Same entry as requested, signed by an owner passkey of that account
    Note over S: Repeat for every party, then with the last signature
    S->>R: settle invocation + all signed entries
    R->>C: One transaction, fee paid by the relayer
    C->>C: require_auth for every party, then debtors pay the contract and the contract pays creditors
    C-->>S: Cleared and Settled events, or the whole transaction fails
```

What makes this safe without trusting the server:

- **The contract computes the nets.** It does not receive them. For any set of clearings, what each party stops collecting equals what it stops owing plus what it receives. Debts must be accepted, sorted by id, not repeated, positive and no larger than what is owed.
- **Every party authorizes, even with a zero net.** `settle` calls `require_auth` for each address in the clearings. A signature covers that exact invocation (those debts, those amounts, in that order), its transfer if the party pays, a nonce and an expiry ledger. It cannot be reused for another settlement.
- **Atomic.** If one authorization is missing, a debt changed, or a payer lacks balance, the whole transaction fails and nothing changes.
- **The browser checks what it signs.** `assertMatches` (`apps/web/src/lib/actions.ts`) refuses to sign anything other than the `settle` call for exactly the debts and amounts of the circle the app shows, with no transfer other than the party's own net payment. The list of debts and the summary on screen both come from the server, so what this binds is the signature to that list and that net; the contract is what guarantees that no list can leave a party worse off.
- **The server checks each signature before storing it** (`isSignatureOf`, `isOwnerSignature`, and `isSignedByPasskey` in `packages/stellar/src/passkey.ts`, which repeats off chain what the account and its WebAuthn verifier check). An accountant's key cannot sign a settlement.

What the server can still do: it sees every debt, stores the signatures, runs the solver and decides when to submit. It can delay or fail to submit, but it cannot change what was signed and never holds funds. So Nodus has **no trusted operator and no custody**, but it does have an operator.

### Two ways to settle

The solver searches in "settle all" mode and also derives a "no money moved" variant for each circle that would move money:

- **Settle all** cancels every debt in the circle in full and moves the nets.
- **No money moved** cancels only what all the debts in the circle have in common, so every net is zero and the rest of each debt stays open.

### How the solver searches

All the debts from one business to another act as one edge. The solver walks simple cycles of up to 8 businesses in the app (`MAX_PARTIES`), ranks them by the debt they free beyond the money they move (fewer parties first on a tie) and takes them in order, skipping any that shares a debt with one already taken. It stops at 50,000 circles or after a 2-second budget (`BUDGET_MS`), and reports `cutShort`. The clock is only checked every 256 circles found (`CLOCK_EVERY`), so the budget is a soft limit: a large network with few circles is walked to the end even if it takes longer.

A proposal holds its debts until it settles or fails. Open proposals fail when their signatures expire (17,280 ledgers, about a day) or their debts change; a submitted proposal the network never confirms fails 120 seconds after the last signature.

## Accounts and keys

Each business is an OpenZeppelin smart account created by `smart-account-kit` with a passkey as the only signer of rule 0. There are no seed phrases and no browser extensions, and the account creation goes through the relayer.

| Key              | Rule on the account                                                                           | Session role | Can                             |
| ---------------- | --------------------------------------------------------------------------------------------- | ------------ | ------------------------------- |
| Original passkey | Rule 0, `Default`, no policies                                                                | `owner`      | Everything.                     |
| Backup passkey   | Its own `Default` rule, no policies                                                           | `owner`      | Everything, including settling. |
| Accountant       | `CallContract(<Nodus contract>)` with the allowlist policy for `register`, `accept`, `reject` | `clerk`      | Only those three functions.     |

Sessions are opened with a WebAuthn assertion over a one-use server nonce, and kept in an HMAC-signed, HttpOnly cookie. The role comes from the passkey's rule on chain, not from the browser. The server records a passkey only if the account's rule names it on chain.

### Example businesses

The landing page lets a visitor try the app without creating a passkey ("Probar con un negocio de ejemplo"). The visitor gets a made-up bakery in a small world of made-up neighbours, each one a real smart account on testnet. These are the only accounts whose keys the server holds: it keeps their passkeys encrypted in Postgres (`apps/web/src/server/examples.ts`), hands the bakery's to the visitor's browser, where it lives in storage without the device's protection, and signs for the neighbours when a circle waits for them. The route that creates these worlds refuses any network other than a test one, the server signs only for accounts marked as examples and only inside their own world, and an account created from the app always starts with a passkey on the device. The full description, in Spanish, is in [arquitectura.md](arquitectura.md#negocios-de-ejemplo).

## Sync and maintenance

- **On reads.** `/api/state` refreshes the copy if it is older than 2 seconds: it pulls new contract events from the RPC, applies each one once, and if there was a gap it reconciles against contract storage.
- **After every change** (`afterChange`): close stale proposals, run the solver, store candidate circles per contract, send notices.
- **Daily cron** (`/api/sync`, protected by `CRON_SECRET`): refresh, `keep_alive` every 7 days for open debts, and a full reconcile every day. The RPC keeps about a week of events; Horizon is used for older transactions such as account creation.

## Privacy

Debts, amounts and settlements are public contract events, by address. Inside the app, a business sees names and amounts only for itself and the two businesses it deals with in a circle; the rest of the circle appears as random `anon:` markers. The browser still receives the full list of debt ids and amounts in the circle, because it needs them to check what it signs. The server and its database see everything. Details are in [seguridad.md](seguridad.md#qué-no-protege).

## Limits worth knowing

- Circles of up to 8 businesses in the app. A 20-business settlement was done on testnet with a script ([transaction](https://stellar.expert/explorer/testnet/tx/da968b3a8e5ec4a1008d67e5f6ef1bc9df330bf922fbb0e58862245558039b63)), with WebAuthn signatures made by software test keys.
- Up to 200 debts per proposal in the API.
- The solver's 2-second budget is soft, as described above.
- The settlement token is a test asset; the network is fixed to testnet in `packages/stellar`.

What should be reviewed before mainnet is listed in [seguridad.md](seguridad.md#supuestos-a-revisar-antes-de-mainnet).
