# Awesome Base

A short, hand-checked list of resources for building on [Base](https://base.org). Every link in the **Official docs** sections was opened and checked against Base's documentation on **2026-11-22**. Base's docs move often, so if a link breaks, please open an issue or a pull request.

## Contents

- [Start here](#start-here)
- [Network details](#network-details)
- [Get test ETH](#get-test-eth)
- [Build and deploy contracts](#build-and-deploy-contracts)
- [Builder Codes (attribution)](#builder-codes-attribution)
- [Apps and wallets](#apps-and-wallets)
- [Security and avoiding wallet warnings](#security-and-avoiding-wallet-warnings)
- [Bridges and explorers](#bridges-and-explorers)
- [Using AI assistants with Base](#using-ai-assistants-with-base)
- [Heads up: products that changed](#heads-up-products-that-changed)
- [Contributing](#contributing)

## Start here

- [Base documentation](https://docs.base.org/): the official docs.
- [Connect to Base](https://docs.base.org/get-started/connect-to-base): chain IDs, RPC URLs and explorers.
- [Make a transaction](https://docs.base.org/get-started/make-a-transaction): send your first transaction with viem.
- [Build on Base](https://docs.base.org/build-on-base/overview): guides organized by what you want to build.
- [SDKs & APIs](https://docs.base.org/get-started/sdks-and-apis): how to choose the right SDK, API or CLI.
- [Base on GitHub](https://github.com/base): the official organization.

## Network details

| | Base Mainnet | Base Sepolia (testnet) |
|---|---|---|
| Chain ID | `8453` (`0x2105`) | `84532` (`0x14a34`) |
| RPC | `https://mainnet.base.org` | `https://sepolia.base.org` |
| Explorer | [basescan.org](https://basescan.org) | [sepolia.basescan.org](https://sepolia.basescan.org) |
| Currency | ETH | ETH |

Source: [Connect to Base](https://docs.base.org/get-started/connect-to-base). The docs say to send transactions through the sequencer endpoint (`https://mainnet-sequencer.base.org`, `https://sepolia-sequencer.base.org`) and use the RPC endpoint for everything else. Public endpoints can be rate limited, so use a provider's RPC for production.

- [Base RPC overview](https://docs.base.org/base-chain/api-reference/rpc-overview): JSON-RPC methods supported by Base nodes.
- [Contract addresses](https://docs.base.org/specifications/reference/base-contracts): Base system contracts on mainnet and testnet.
- [Upgrades](https://docs.base.org/upgrades/overview): activation dates and what each protocol upgrade changes.

## Get test ETH

- [Get funds (official list of faucets)](https://docs.base.org/base-chain/network-information/network-faucets)
- [Coinbase Developer Platform faucet](https://portal.cdp.coinbase.com/onchain-tools/faucet)
- [Alchemy faucet](https://www.alchemy.com/faucets/base-sepolia) (needs a free Alchemy account)
- [thirdweb faucet](https://thirdweb.com/base-sepolia-testnet)
- [QuickNode faucet](https://faucet.quicknode.com/base/sepolia)
- [Circle faucet](https://faucet.circle.com): test USDC on Base Sepolia.

## Build and deploy contracts

- [Smart contracts on Base](https://docs.base.org/specifications/reference/smart-contracts): basics and deploying to Base Sepolia.
- [Foundry for Base](https://docs.base.org/sdks/base-anvil): use Foundry with Base's native precompiles.
- [Run a local devnet](https://docs.base.org/build-on-base/run-a-local-devnet): run Base locally.
- [Remix IDE](https://remix.ethereum.org): deploy from the browser. No setup needed.
- [Hardhat](https://hardhat.org/docs): JavaScript toolchain for compiling, testing and deploying.
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/5.x/): audited building blocks for ERC-20, ERC-721 and access control.
- [viem](https://viem.sh) and [wagmi](https://wagmi.sh): TypeScript libraries for reads, writes and wallet connection. Base's docs recommend them for wallet connection and transactions.

Remember to set the EVM version to **cancun** when compiling recent OpenZeppelin v5 releases.

## Builder Codes (attribution)

Builder Codes attribute onchain activity to your app ([ERC-8021](https://docs.base.org/specifications/builder-codes/overview)).

- [Base Builder Codes overview](https://docs.base.org/specifications/builder-codes/overview)
- [For app developers](https://docs.base.org/specifications/builder-codes/for-app-developers): `dataSuffix` with viem and wagmi.
- [For wallet developers](https://docs.base.org/specifications/builder-codes/for-wallet-developers)
- [For agent developers](https://docs.base.org/specifications/builder-codes/for-agent-developers)
- [Base Dashboard](https://dashboard.base.org): register your project and copy your Builder Code (Settings → Project Settings → Builder Code).

To verify attribution, open a transaction on the explorer. The last 16 bytes of its input data should be the repeating `8021` marker.

## Apps and wallets

- [Farcaster mini app specification](https://miniapps.farcaster.xyz): the spec for Farcaster mini apps.
- [Base Dashboard](https://dashboard.base.org): register your web app for listing.
- [Coinbase Wallet SDK docs](https://docs.cdp.coinbase.com/coinbase-wallet/overview): the package is still named `@base-org/account`.
- [Basenames](https://www.base.org/names): human-readable names on Base. [FAQ](https://docs.cdp.coinbase.com/coinbase-wallet/basenames/basenames-faq).
- [Coinbase Developer Platform docs](https://docs.cdp.coinbase.com): services such as the [Paymaster](https://docs.cdp.coinbase.com/paymaster/introduction/welcome) for gas sponsorship.

## Security and avoiding wallet warnings

If MetaMask or another wallet shows a "phishing" or "wallet-draining" warning for your legitimate app, start here:

- [Avoid getting flagged as malicious](https://docs.base.org/specifications/security/avoid-malicious-flags). Common causes it lists: unverified contracts, requesting more funds than needed, onchain actions that do not match the UI, no audit, and limited wallet sign-in options.
- [Blockaid: request verification](https://report.blockaid.io/) and [report a false positive](https://report.blockaid.io/mistake).
- [Verify your contract on BaseScan](https://basescan.org/verifyContract).
- [Reporting vulnerabilities and bug bounties](https://docs.base.org/specifications/security/report-a-vulnerability)
- [Reliability and liveness](https://docs.base.org/specifications/security/reliability-and-liveness): network status and incident history.
- [Troubleshooting transactions](https://docs.base.org/specifications/transactions/troubleshooting-transactions)

## Bridges and explorers

- [Bridge to Base](https://docs.base.org/base-chain/network-information/ecosystem-bridges): bridges and aggregators for ETH, stablecoins and tokens.
- [Standard bridges](https://docs.base.org/specifications/base-protocol/bridging/standard-bridges): the L1-L2 bridge contracts.
- [Deposits](https://docs.base.org/specifications/base-protocol/bridging/deposits) and [withdrawals](https://docs.base.org/specifications/base-protocol/bridging/withdrawals): how each flow works and how long it takes.
- [Bitpont Bridge](https://www.bitpont.com/bridge/ethereum/usdc/base/usdc/): compare fees and minimum output for USDC transfers from Ethereum to Base.
- [BaseScan](https://basescan.org) and [Base Sepolia BaseScan](https://sepolia.basescan.org): block explorers.

## Using AI assistants with Base

- [Resources for AI agents](https://docs.base.org/get-started/resources-for-ai-agents)
- [Docs MCP server setup](https://docs.base.org/get-started/docs-mcp)
- [`llms.txt` and `llms-full.txt`](https://docs.base.org/get-started/docs-llms): machine-readable copies of the docs.
- [Base Skills](https://github.com/base/skills): installable agent skills.

## Heads up: products that changed

According to Base's [migrated and deprecated products](https://docs.base.org/sdks/migrated-products) page (checked 2026-11-22):

| Product | Status |
|---|---|
| OnchainKit | Retired. Use wagmi and viem, plus Coinbase Developer Platform services. |
| MiniKit and Mini Apps | Retired. Base App supports standard web apps. Register them on the Base Dashboard. |
| Base Account SDK | Docs moved to Coinbase Developer Platform. |
| Base MCP | Renamed Wallet MCP. |
| Base App | Renamed Coinbase Wallet. |
| Flashblocks | Retired with the Denim upgrade. |

Older tutorials may still use these, so check the date of any guide you follow.

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
