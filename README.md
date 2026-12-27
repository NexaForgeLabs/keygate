<p align="center">
  <img src="assets/keygate-logo.png" alt="Keygate" width="320" />
</p>

# Keygate Wallet

**Give your AI agent a wallet it cannot overspend.**

Keygate is an agent wallet on Stellar with spending rules enforced on-chain.
You grant an agent a capability — a per-payment cap, a daily cap, an allowlist
of who it can pay, and an expiry. The agent pays for APIs and services in USDC
(x402) inside those rules. Anything over the cap, off the allowlist, expired,
or revoked is refused by the Soroban policy contract, not by a prompt, a
config file, or good intentions.

- Live wallet: https://keygate-for-agents.vercel.app
- Live demo: https://keygate-stellar.vercel.app
- Network: Stellar testnet (preview)

## The 30-second flow

1. **Grant** — in the wallet, set the agent's per-payment cap, daily cap,
   recipient allowlist, and expiry. This creates a capability on-chain.
2. **Pay** — the agent calls a paid API; the x402 client signs and settles a
   USDC payment on Stellar, checked against the capability.
3. **Refuse** — over-cap, off-allowlist, expired, or revoked payments are
   rejected on-chain. Revoke any time; the next payment fails.

## Architecture

```
apps/wallet          owner UI: grant / inspect / revoke capabilities
      |
packages/agent-client  x402 guarded client the agent actually pays with
      |
contracts/agent-policy Soroban contract enforcing caps, allowlist, expiry
      |
   Stellar (USDC settlement)

packages/client      TypeScript SDK: capability transactions, signed decisions
packages/server      off-chain decision server: fast allow/deny mirror of chain state
contracts/*          core, policy, circuit-breaker, multisig, payments crates
apps/demo            guarded payment demo site
apps/demo-server     x402 paid API used by the demo
```

## Testnet deployment

| Contract | ID |
|---|---|
| agent-policy | `CC6Y2URWO74LRQPKN7GWFXEBJBR74Q7Z5QVSCP4WMJNKS7VANRAG7D36` |

Deployed IDs, caps, and transaction hashes: [`testnet.json`](./testnet.json).
This is a testnet preview — do not send mainnet funds.

## Quickstart

Contracts (Rust / Soroban):

```sh
cargo test --workspace
```

TypeScript packages (pnpm workspace — client SDK, decision server, agent client):

```sh
corepack enable
pnpm install
pnpm -r test
```

## Repository layout

```
contracts/   Soroban crates: core, policy, circuit-breaker, multisig,
             payments, agent-policy
packages/    client (TS SDK), server (decision server),
             agent-client (x402 guarded client)
apps/        wallet, demo, demo-server
docs/        events, testnet deployment, security notes
```

## History

Keygate was consolidated into this monorepo from four predecessor
repositories under NexaForgeLabs (contracts, server, client, and the agent
wallet). Their full commit history is preserved here via subtree imports, and
the archived predecessors remain linked from the org page.

## License

Apache-2.0
