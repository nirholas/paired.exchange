# paired.exchange

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/paired.exchange?style=flat&logo=github)](https://github.com/nirholas/paired.exchange/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/paired.exchange?style=flat)](https://github.com/nirholas/paired.exchange/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/paired.exchange/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/paired.exchange/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


paired.exchange is a permissionless token launchpad on Robinhood Chain (chain ID 4663) that launches fixed-supply coins quoted in tokenized stocks instead of a stablecoin or gas token, with locked liquidity, creator fees paid in the paired stock, and a remote MCP server that lets an AI assistant plan a launch for a person to sign.

> **Hosted instance:** `https://paired.exchange` and the original Cloud Run URL both returned HTTP 404 when checked on 2026-12-10, so the hosted site and its `/mcp` endpoint are not serving right now. Everything below runs from this repository ([Run it](#run-it)); point MCP clients at your own deployment until the hosted one is back.

Every coin here is quoted in a tokenized equity rather than a stablecoin or the
chain's gas token. A coin paired with NVDA trades against NVDA: its price, its
depth, and the fees it pays its creator are all denominated in the stock. Pick up
to five markets, pay one flat fee, and the curve runs forever.

```
launch  ──→  1B fixed supply split across 1..5 curves, one per stock
trade   ──→  constant product with a virtual quote reserve, no migration, no ceiling
earn    ──→  70% of every swap fee, claimable across all pairings in one transaction
```

---

## What is in here

| Directory | What it is | State |
|---|---|---|
| [`contracts/`](contracts) | Launchpad and token, Solidity, no dependencies | 30 tests pass, **unaudited** |
| [`apps/web/`](apps/web) | The site. React, Vite, Tailwind, wagmi | 7 pages, typechecked, builds |
| [`apps/api/`](apps/api) | Image and descriptor hosting, chain reads, the MCP server at `/mcp` | running, tested |
| [`packages/sdk/`](packages/sdk) | TypeScript SDK for launching programmatically | chain and stock registry |
| [`packages/mcp/`](packages/mcp) | `paired-mcp`, the stdio bridge for MCP clients that launch servers with `npx` | tested against the live tool set |
| [`docs/`](docs) | Deploy guide, architecture, API reference | |
| [`docs/research/launchpads.md`](docs/research/launchpads.md) | The launchpad report: UX, UI, mechanics and revenue of the ten highest-earning launchpads, with a ranked feature list for paired.exchange | 13,000 words |
| [`ROADMAP.md`](ROADMAP.md) | MCP, x402, agents, and the launchpad feature matrix | |

## Run it

```bash
npm install

# Contracts
cd contracts
forge install foundry-rs/forge-std --no-git   # once
forge test

# Deploy the launchpad and register every stock market in one run
forge script script/Deploy.s.sol:Deploy \
  --rpc-url https://rpc.mainnet.chain.robinhood.com \
  --private-key $PRIVATE_KEY --broadcast

# Then point the apps at it
cd ..
export PAIRED_LAUNCHPAD=0x...        # api
export VITE_LAUNCHPAD=0x...         # web
npm run dev
```

The web app runs on port 3000 and proxies `/api` to the API on 8787, so the app
always calls same-origin paths and there is no CORS difference between
development and production.

## Launch from Claude

paired.exchange is a remote MCP server, so Claude, or any assistant that speaks the
[Model Context Protocol](https://modelcontextprotocol.io), can browse markets,
read coins, price trades and plan a launch.

```bash
# Claude Code
claude mcp add --transport http paired https://paired.exchange/mcp
```

Claude on the web or desktop: Settings, Connectors, Add custom connector, then
paste the same URL. Clients that start servers over stdio run
`npx -y paired-mcp` ([packages/mcp](packages/mcp)).

| Tool | Does |
|---|---|
| `plan_launch` | Validate a coin and return a launch link the user signs with their wallet |
| `launch_status` | Whether a planned launch has been signed, and the coin once it has |
| `list_markets` | The stocks a coin can pair against |
| `list_coins` | Launched coins, filterable by market or by launched-from-an-assistant |
| `get_coin` | Price, curve and raise for every market a coin trades in |
| `quote_trade` | Price a buy or sell before committing |
| `claimable_fees` | Creator fees a wallet can claim right now |
| `fee_schedule` | Launch fee, swap fee and creator share, live from the contract |

**The assistant plans; a person signs.** `plan_launch` validates everything the
launch form would (ticker, markets live on the contract, weights totalling
100%), copies the logo onto this server, and stores a draft. It returns a
`/launch?draft=<id>` link that opens the launch page with every field filled in
and still editable. The user connects their own wallet and signs. There is no
server-held key that can spend, which is the safety design the roadmap asked
for.

**Every coin launched this way is provably marked.** The draft-bound descriptor
carries an `origin` block (channel, assistant, draft id) signed by the platform
attester, and the keccak of the descriptor bytes is committed on chain at
launch. Anyone can recover the signer of

```
paired.exchange launch origin v1
channel: prompt
draft: <draft id>
name: <coin name>
symbol: <ticker>
```

and compare it with `attester` from `GET /api/config`. The site shows these
coins with a "via Claude" badge and a filter on the explore page
(`/explore?origin=prompt`, `GET /api/tokens?origin=prompt`). `launch_status`
finds the coin with no report from the browser: it scans `Launched` events for
a descriptor naming the draft.

## How the curve works

Each pairing gets its own constant-product bonding curve with a **virtual quote
reserve**. The virtual reserve is what gives a curve a starting price without
anyone depositing the stock, which is why launching costs only the flat fee: a
creator can launch against NVDA while owning no NVDA.

Buying moves price up the curve, selling moves it back down, and the two sides
are symmetric minus fees. Rounding always favours the pool, so a round trip
returns slightly less than it cost and never more.

There is no graduation and no migration. Tokens are sold asymptotically, so price
rises without bound and there is never a moment where liquidity moves somewhere
else and something can break.

**Multiple markets do not arbitrage each other automatically.** A large buy
through one pool can leave that market priced differently from the others until
someone trades the gap. That is a property of independent pools, not a bug.

## Fees

| | Amount | Goes to |
|---|---|---|
| Launch fee | Flat, in ETH | Protocol treasury, once |
| Swap fee | Taken from the quote side of every trade | Split below |
| **Creator share** | **70% of swap fees** | The creator |
| Protocol share | 30% of swap fees | Treasury |

Fees accrue in the asset each pool quotes, so a coin paired with NVDA earns its
creator NVDA. Claim collects **every asset in one transaction**.

## Three things it does that the incumbent does not

These are not guesses. They came out of integrating against PAIR, and each one
cost real time to discover.

**Skipping the launch buy is the default and needs nothing.** On PAIR, "no
developer buy" has to be encoded as market index `255`. Passing index `0` with a
zero amount reverts with `InvalidDeveloperBuy()` (`0xc81a59ab`), the sentinel is
undocumented, and the only way to find it is to decode the calldata of launches
that already worked. Here the field is optional, the sentinel is a named
constant, and a launch with no buy needs no stock balance and no approval.

**Fees claim in one transaction.** A coin paired against three stocks earns in
three assets. Requiring three signatures to collect one day of fees is how fees
go unclaimed.

**The fee recipient can move.** Rotating wallets or handing a project to a DAO
should not cost you the revenue stream. Fees already accrued stay with whoever
earned them.

## Safety posture

**No admin surface on the tokens.** No mint, no owner, no pause, no blacklist,
no upgrade path. The supply at construction is the supply forever, and the
launchpad holds no privilege over a token it created beyond the balance it was
minted.

**Bounded admin on the launchpad.** The owner sets the launch fee, the swap fee
and the quote registry. The swap fee is capped at 5% **in code**, so the owner
key cannot be used to expropriate traders.

**Locked liquidity cuts both ways.** Nobody can rug the pool. Nobody can withdraw
it either, including the creator. The only thing extractable is the fee stream.

**The contracts are not audited.** They are tested, including fuzzing for
round-trip profitability, reserve backing and supply conservation. That is not
the same thing as someone trying to break them. Read them before you put money
behind them.

## Chain

| | |
|---|---|
| Network | Robinhood Chain, an Arbitrum Orbit L2 |
| Chain ID | 4663 |
| Gas | ETH |
| Explorer | https://robinhoodchain.blockscout.com |

Getting gas onto the chain is the only awkward step. The canonical bridge runs
from Ethereum L1 and costs more in L1 gas than most people want to spend.
[Relay](https://relay.link) and [Gas.zip](https://gas.zip) both support chain
4663 and cost cents from any L2.

## Disclaimer

Launching a coin is a public, permanent, irreversible act. Tokens launched here
are speculative and can go to zero. The pairing is launch liquidity, not backing:
a coin paired with AAPL is not a claim on AAPL, is not redeemable for it, and is
not an index or a fund. You are responsible for what you launch and for anyone
who buys it. Nothing here is financial advice.

## FAQ

### What does it mean for a coin to be paired with a stock?

Each coin trades on a constant-product curve whose quote asset is a tokenized stock such as NVDA, not a stablecoin or ETH. Its price, depth and the swap fees it pays its creator are all denominated in that stock. A coin can have one to five markets (`MAX_MARKETS = 5` in `PairedLaunchpad.sol`), and the allocation weights must total 10,000 bps.

### Is the coin backed by the stock?

No. The pairing is launch liquidity, not backing. A coin paired with AAPL is not a claim on AAPL, is not redeemable for it, and is not an index or a fund. Coins are speculative and can go to zero.

### How does the bonding curve work, and is there a graduation?

Each pairing is its own constant-product curve with a virtual quote reserve, so a creator needs no stock balance to launch and pays only the flat launch fee. There is no graduation or migration: tokens are sold asymptotically and price rises without bound. Rounding favors the pool, so a round trip never returns more than it cost.

### How much do creators earn, and how do they claim it?

The creator receives 70% of every swap fee (`CREATOR_FEE_SHARE_BPS = 7_000`) and the treasury receives 30%. Fees accrue in the asset each pool quotes. `claimFees` collects every asset in one transaction, and the current fee recipient can call `setFeeRecipient` to point future fees at another address.

### Can the creator or the owner rug the pool?

Not through the contracts as written. The token has no mint, owner, pause, blacklist or upgrade path, and the fixed supply is 1,000,000,000 at construction. Liquidity is locked, so nobody can withdraw it, including the creator. The owner can change the launch fee, swap fee and quote registry, but the swap fee is capped at 5% (500 bps) in code. The contracts are tested (30 Foundry tests, including fuzzing) but not audited.

### Can an AI assistant launch a coin?

An assistant can plan one; a person signs it. The MCP server in `apps/api/src/mcp.js` exposes eight tools: `plan_launch`, `launch_status`, `list_markets`, `list_coins`, `get_coin`, `quote_trade`, `claimable_fees` and `fee_schedule`. `plan_launch` validates the coin and returns a `/launch?draft=<id>` link that opens the launch page pre-filled. The user connects their own wallet and signs, and no server-held key can spend. Add it with `claude mcp add --transport http paired <your-server>/mcp`, or run the stdio bridge with `npx -y paired-mcp`.

### Which network does it run on, and how do I get gas?

Robinhood Chain, an Arbitrum Orbit L2, chain ID 4663, with ETH for gas and `https://robinhoodchain.blockscout.com` as the explorer. Relay and Gas.zip both support chain 4663 and are the cheapest way to bridge gas from another L2.

### How do I run it locally?

Run `npm install` at the root, then `cd contracts && forge install foundry-rs/forge-std --no-git && forge test` for the contracts. For the apps, set `PAIRED_LAUNCHPAD` (API) and `VITE_LAUNCHPAD` (web) to a deployed launchpad address and run `npm run dev`. The web app is on port 3000 and proxies `/api` to the API on 8787. See [Run it](#run-it) and [docs/deploy.md](docs/deploy.md).

## License

Apache-2.0

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/paired.exchange&type=Date)](https://www.star-history.com/#nirholas/paired.exchange&Date)

<!-- three.ws:growth -->
## Support the project

If paired.exchange saves you time, **[star it on GitHub](https://github.com/nirholas/paired.exchange)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=paired.exchange%3A%20Launch%20a%20coin%20paired%20with%20real%20stocks&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpaired.exchange) · [Share on Bluesky](https://bsky.app/intent/compose?text=paired.exchange%3A%20Launch%20a%20coin%20paired%20with%20real%20stocks%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fpaired.exchange) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpaired.exchange) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpaired.exchange&t=paired.exchange%3A%20Launch%20a%20coin%20paired%20with%20real%20stocks) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpaired.exchange&title=paired.exchange%3A%20Launch%20a%20coin%20paired%20with%20real%20stocks)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/paired.exchange` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/paired.exchange/issues) or [start a discussion](https://github.com/nirholas/paired.exchange/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/paired.exchange)](https://github.com/nirholas/paired.exchange/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
