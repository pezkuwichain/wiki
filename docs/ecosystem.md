# Ecosystem

The apps and services built on and around PezkuwiChain.

## Core apps

| App | What it is | Link |
|-----|------------|------|
| **Pezkuwi Wallet** | Official non-custodial mobile wallet (Android) | Google Play |
| **Pezkuwi Extension** | Browser wallet (Chrome) for accounts & signing | [Chrome Web Store](https://chromewebstore.google.com/detail/pezkuwi%7Bjs%7D-extension/fbnboicjjeebjhgnapneaeccpgjcdibn) · [GitHub](https://github.com/pezkuwichain/pezkuwi-extension) |
| **PEX Exchange** | Non-profit exchange for HEZ / PEZ / USDT | [pex.network](https://pex.network/) |
| **Governance app** | Live network stats + on-chain governance | [app.pezkuwichain.io](https://app.pezkuwichain.io/) |
| **Telegram Mini App** | Wallet & DeFi features inside Telegram | via the official Pezkuwi bot |
| **bereketli** | B2B / merchant-facing services | [bereketli.pezkiwi.app](https://bereketli.pezkiwi.app/) |

### Pezkuwi Extension

The **Pezkuwi browser extension** (*pezkuwi{.js} extension*) is the desktop
counterpart to the mobile wallet. It manages your accounts and signs transactions
for dApps — the Pezkuwi-native equivalent of the polkadot.js extension. Install it
from the **[Chrome Web Store](https://chromewebstore.google.com/detail/pezkuwi%7Bjs%7D-extension/fbnboicjjeebjhgnapneaeccpgjcdibn)**,
then connect to apps like the [governance app](https://app.pezkuwichain.io/) or
[PEX](https://pex.network/). (A Firefox build is also available from the
[source repository](https://github.com/pezkuwichain/pezkuwi-extension).)

!!! danger "Only install the official extension"
    Browser wallet extensions can see what you sign. Install only the official
    Pezkuwi extension from the
    [Chrome Web Store](https://chromewebstore.google.com/detail/pezkuwi%7Bjs%7D-extension/fbnboicjjeebjhgnapneaeccpgjcdibn)
    link above, and treat its account password and your recovery phrase the same
    way you would in any wallet — never share them.

## Infrastructure & developer resources

| Resource | Purpose | Link |
|----------|---------|------|
| **SDK documentation** | Runtime, pallets, and `@pezkuwi/*` API reference | [docs.pezkuwichain.io](https://docs.pezkuwichain.io/) |
| **Relay RPC (Zagros testnet)** | Connect to the testnet relay chain | `wss://zagros-rpc.pezkuwichain.io` |
| **Asset Hub RPC (Zagros testnet)** | Connect to the testnet Asset Hub | `wss://zagros-asset-hub-rpc.pezkuwichain.io` |
| **People Chain RPC (Zagros testnet)** | Connect to the testnet People Chain | `wss://zagros-people-rpc.pezkuwichain.io` |
| **GitHub** | Source code & SDK | [github.com/pezkuwichain](https://github.com/pezkuwichain) |

## How the pieces fit together

- The **wallet** and **mini app** let people hold and move tokens.
- **PEX** provides liquidity and trading.
- The **governance app** surfaces the live state of the network (validators,
  collators, nominators) and lets the community govern it.
- **bereketli** brings PezkuwiChain to businesses and merchants.
- Everything is built on the chains described in [Architecture](architecture.md),
  using the tokens and standards in [Tokens & Standards](tokens.md).

!!! note
    This list grows as the ecosystem does. If an app is missing, propose an edit
    via the ✏️ button.
