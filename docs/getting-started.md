# Getting Started

This page gets you from "I just heard about PezkuwiChain" to "I have an account
and can move tokens."

## 1. Get a wallet

On mobile, the easiest way in is the **[Pezkuwi Wallet](wallet.md)** app (Android,
on Google Play). On desktop, use the **[Pezkuwi browser extension](ecosystem.md#pezkuwi-extension)**
(Chrome / Firefox) to manage accounts and sign transactions in dApps. Either way,
a wallet lets you:

- create or import an account (a 12/24-word secret phrase),
- hold **HEZ**, **PEZ**, and **PEZ-20** assets,
- send and receive across the relay chain, Asset Hub, and People Chain.

!!! danger "Protect your secret phrase"
    Your recovery phrase **is** your account. Anyone who has it controls your
    funds. Write it down offline, never type it into a website, and never share
    it — no admin or "support" will ever ask for it.

## 2. Understand the addresses

A single account works across all PezkuwiChain chains, but balances are tracked
**per chain**. The same address can hold:

- HEZ on the **relay chain**,
- PEZ-20 assets (and staking) on **Asset Hub**,
- identity on the **People Chain**.

When you send tokens, make sure you're sending **on the right chain** — sending an
Asset Hub token expects an Asset Hub balance, etc. The wallet handles most of this
for you.

## 3. Do something useful

| Goal | Where to go |
|------|-------------|
| Send / receive tokens | [Pezkuwi Wallet](wallet.md) |
| Trade HEZ / PEZ / USDT | [PEX Exchange](exchange.md) |
| Earn staking rewards | [Staking & Collators](staking.md) |
| Vote on proposals | [Governance](governance.md) |
| Explore all apps | [Ecosystem](ecosystem.md) |

## 4. Connect to the network (developers)

Mainnet has not reached genesis yet. Build and test against the public testnet,
**Zagros**:

| Chain | Zagros testnet endpoint |
|-------|----------|
| Relay chain | `wss://zagros-rpc.pezkuwichain.io` |
| Asset Hub | `wss://zagros-asset-hub-rpc.pezkuwichain.io` |
| People Chain | `wss://zagros-people-rpc.pezkuwichain.io` |

The endpoints at `rpc.pezkuwichain.io`, `asset-hub-rpc.pezkuwichain.io` and
`people-rpc.pezkuwichain.io` belong to a closed tester network that is shut down on
the day mainnet reaches genesis; do not build on them.

Build with the `@pezkuwi/*` libraries (the sovereign equivalent of `@polkadot/*`).
See the **[SDK documentation](https://docs.pezkuwichain.io/)** for the API
reference and runtime/pallet details.
