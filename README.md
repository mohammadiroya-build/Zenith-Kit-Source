# Zenith Kit

Zenith Kit is a small, focused workspace for the Zenith EVM testnet. It keeps the things I reach for most in one place: a quick read on network health, a live view of transactions, a Sudoku round while you wait, and a complete contract workspace for writing, compiling, deploying and checking contracts.

**Live app:** https://zenithkit.assistant-7dd.workers.dev/

## What you can do

- Check the network heartbeat and see right away whether the testnet is responding.
- Follow recent activity in the transaction tracker as it moves from submitted to finalized.
- Play Sudoku two ways: a free practice round that needs no wallet, or an on-chain round played from your own address.
- Deploy contracts from three different workspaces, depending on how much control you want over the source.
- Compile against Solidity 0.8.28 or 0.8.24, with OpenZeppelin imports available when a contract needs them.
- Verify what actually landed on chain by comparing the deployed bytecode with your build.
- Manage an existing contract after deployment without starting over.

## Deploying contracts

The deploy workspace is the part I spent the most time on, because deploying a contract is rarely a single click. It is built around three ways to get to a deployed contract, and all three share the same compiler, fee handling and verification path.

**Ready contracts.** A set of prepared contracts for the common cases. You pick one, fill in the details it asks for, and deploy. It is the fastest path when the contract you need already exists and you only want to set the parameters.

**Custom compiler.** Bring your own Solidity source and compile it in the browser against Solidity 0.8.28 or 0.8.24. OpenZeppelin imports are resolved from the pinned 5.0.2 releases, so a contract that inherits from a standard base compiles without extra setup. Compilation happens locally in the page, and the compiler output, warnings and errors are shown next to the source so you can fix issues before spending anything.

**Contract assistant.** Describe the contract you want in plain language, in any language you are comfortable with, and the assistant drafts a complete Solidity file for you. It follows the compiler version you selected, keeps the values and text you provided intact, and limits itself to the standard OpenZeppelin bases rather than inventing dependencies. If the draft does not compile, you can send the compiler error back and it repairs the source instead of starting over. The draft lands in the same editor as a hand-written contract, so you can review and adjust every line before deploying.

**Upgradeable contracts.** When you ask for an upgradeable contract, the workspace deploys the implementation and the transparent proxy together, wires the admin correctly, and keeps both addresses in the deployment record, so you are not left with a half-finished setup.

**Fees.** Deployment costs are quoted before you sign, shown in ZTH, and submitted with the transaction, so the amount you see is the amount that goes with the deployment.

**Verification.** After a deployment you can check that the bytecode on chain matches what you compiled. The comparison ignores the metadata tail, which changes between builds for reasons unrelated to your code, and the result is saved with the deployment so you can come back to it later.

**Managing a deployed contract.** Once a contract is live, the same workspace reads it back from chain, shows its functions, and lets you call the ones you are allowed to call, with the proxy admin handled for you when the contract sits behind a proxy.

## The Sudoku gate

Contract deployment opens after you finish a Sudoku round. Each finished round unlocks a single deployment, so the next deployment asks for another finished round. If you try to deploy without one, the app explains why in plain language and takes you to the game. This applies to all three deploy workspaces, and nothing else in the app is restricted.

## How it is built

The interface is a React single-page app built with Vite and served as static assets from a Cloudflare Worker. The same Worker handles contract drafting through Workers AI, with rate limits in place so the endpoint stays usable for everyone. Wallet interaction runs through standard EIP-1193 providers against the Zenith EVM testnet, and Solidity compilation happens in the browser, so your source never has to leave the page unless you ask the assistant for a draft.

## Project layout

```
public/              built front-end assets, configuration and static files
  assets/            compiled JavaScript, styles and compiler builds
  index.html         application entry point
worker/contracts.mjs Cloudflare Worker handling the contract drafting endpoint
wrangler.toml        Worker configuration, assets directory and bindings
```

## Running locally

```bash
npx wrangler dev
```

The app is then available on the local address Wrangler prints. The static interface works on its own, while drafting and rate limiting depend on the Worker bindings described in `wrangler.toml`.

## Deployment

```bash
npx wrangler deploy
```

Wrangler reads `wrangler.toml`, uploads the contents of `public/` as static assets and publishes the Worker. The `AI` binding and the two rate limit bindings must exist in the target account before the assistant endpoint responds.

## Author

ROYA
