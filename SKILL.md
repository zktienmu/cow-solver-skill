---
name: cow-solver-revenue
description: Query DINNGO CoW Protocol solver (prod-Portus) revenue from the Dune dashboard. Use when user says "cow solver revenue", "portus revenue", "solver income", "cow-solver dashboard", or wants to check solver earnings for a specific period.
allowed-tools: Read, Grep, Glob, Bash, AskUserQuestion, mcp__dune__getDuneQuery, mcp__dune__executeQueryById, mcp__dune__getExecutionResults, mcp__dune__searchTables, mcp__dune__searchDocs, mcp__dune__createDuneQuery
model: sonnet
metadata:
  author: dinngo
  version: '1.0.0'
---

# CoW Solver Revenue Query

Query prod-Portus solver revenue from the DINNGO CoW Solver Dune dashboard (https://dune.com/dinngo/cow-solver).

## Instructions for Claude Code

### Step 1: Collect Parameters

Ask the user for:
- **Time range**: start_time and end_time in `YYYY-MM-DD HH:MM:SS` format (UTC+0)
- **Chains**: which chains to query (default: all 5 — ethereum, gnosis, base, arbitrum, bnb)

### Step 2: Execute Chain-Specific Queries

Execute the CowSwap Rewards queries for each chain using `executeQueryById` with the user's time parameters.

**Chain Query IDs:**

| Chain | Query ID | Notes |
|---|---|---|
| Ethereum | `4456028` | Includes MEV + Flashbots refund |
| Gnosis | `4445307` | |
| Base | `4486376` | |
| Arbitrum | `4442018` | |
| BNB | `6088438` | |

**Parameters for each query:**
```json
[
  {"key": "start_time", "value": "<user_start_time>", "type": "datetime"},
  {"key": "end_time", "value": "<user_end_time>", "type": "datetime"}
]
```

Execute all 5 chains in parallel for efficiency.

### Step 3: Extract prod-Portus Row

Each query returns results for ALL solvers. Filter for `name = 'prod-Portus'` in the results.

The key field is **`total_income`** — this is the Total Revenue shown on the dashboard.

### Step 4: Present Results

Present a summary table like:

| Chain | Total Revenue | COW Reward | Slippage | Income |
|---|---|---|---|---|
| Ethereum | $X | Y COW | Z ETH | W ETH |
| ... | ... | ... | ... | ... |
| **Total** | **$X** | | | |

Include reference prices (COW, ETH, xDAI, BNB) from the query results.

## Revenue Formula

```
total_income = total_cow_reward_with_quote × cow_price
             + slippage_eth × native_token_price
             + income_eth × native_token_price
             + total_kickbacks_in_eth × eth_price  (Ethereum only)
```

### Component Breakdown

| Component | Description |
|---|---|
| `total_cow_reward_with_quote` | COW token rewards + quote rewards (in COW) |
| `slippage_eth` | Net slippage captured by the solver (in native token) |
| `income_eth` | Solver net income = network_fee - execution_cost (in native token) |
| `total_kickbacks_in_eth` | MEV refunds + Flashbots refunds (Ethereum only) |
| `cow_price` | Average COW token price in USD for the period |
| `eth_price` | Average native token price in USD for the period |

## Query Architecture

The dashboard uses a 4-layer nested query pipeline:

```
query_4559509 (Overview — selects chain via enum)
  ├── query_4456028 (Ethereum)
  │     ├── query_4444621 (Core reward calculation engine)
  │     ├── query_4282665 (MEV refund data)
  │     └── query_6336388 (Flashbots refund data)
  ├── query_4445307 (Gnosis)    → query_4444621
  ├── query_4486376 (Base)      → query_4444621
  ├── query_4442018 (Arbitrum)  → query_4444621
  └── query_6088438 (BNB)      → query_4444621
```

Core engine `query_4444621` accepts parameters:
- `blockchain`: chain name
- `start_time` / `end_time`: time range
- `quote_reward`: quote reward amount (default: 6)
- `quote_cap_native_token`: cap per chain (ETH: 0.0007, Gnosis: 0.15, Base/Arbitrum: 0.00024, BNB: 0.001)

## Prod-Portus Solver Addresses

| Chain | Address |
|---|---|
| All chains | `0x6bf97afe2d2c790999cded2a8523009eb8a0823f` |
| Arbitrum (additional) | `0x5932b2c05172aafe097ce0fbd27d18a7d5a45ee1` |

## Important Notes

- Time range is **exclusive of end_time** (e.g., "2/17-2/24" means start=`2026-02-17 00:00:00`, end=`2026-02-24 00:00:00`)
- Queries may take 30-150 seconds to execute due to nested sub-queries
- Poll `getExecutionResults` until state is `COMPLETED`
- The `total_income` can be negative for solvers that lost money in the period
- Do NOT attempt to reverse-engineer revenue from raw tables (`dataset_prod_batch_data`, `order_rewards`, etc.) — always use the dashboard queries above
