# openscalar

**scalarfx** — a multi-user MetaTrader 5 core-node relay: one typed API surface
(REST / WebSocket / UDP / gRPC) in front of many MT5 broker accounts, with
per-user quotas, broker-slot pinning, a typed SDK, an MCP server, and agent
skills for AI agents.

```
clients                               node (private)                      brokers
───────                               ──────────────                      ───────
SDK / MCP / REST / UDP / gRPC  ───▶  scalarfxd  ──MT5 wire protocol──▶  MT5 servers
                                      multi-user, slots, quota            (demo & real)
                                      SQLite primary, PG mirror
```

This repo is the umbrella for the [openscalar](https://github.com/openscalar)
organization. The core node (`scalarfxd`) and the broker gateway
(`scalarfx_core`, which vendors the MT5 wire implementation) are **private** —
the public surface is everything below.

## Repositories

| Repo | Crate | crates.io | What it is |
|---|---|---|---|
| [scalarfx_api](https://github.com/openscalar/scalarfx_api) | `scalarfx_api` | [![crates.io](https://img.shields.io/crates/v/scalarfx_api.svg)](https://crates.io/crates/scalarfx_api) | Client-facing API boundary: 28 REST operations, 2 WebSocket streams, UDP + gRPC transports, DTOs, operation traits — zero broker-wire knowledge |
| [scalarfx_db](https://github.com/openscalar/scalarfx_db) | `scalarfx_db` | [![crates.io](https://img.shields.io/crates/v/scalarfx_db.svg)](https://crates.io/crates/scalarfx_db) | Persistence: users, broker accounts, API keys — SQLite primary store, PostgreSQL real-time mirror |
| [scalarfx_sdk](https://github.com/openscalar/scalarfx_sdk) | `scalarfx_sdk` | [![crates.io](https://img.shields.io/crates/v/scalarfx_sdk.svg)](https://crates.io/crates/scalarfx_sdk) | Typed REST + WebSocket client SDK — full API surface, slot pinning, retry policy |
| [scalarfx_mcp](https://github.com/openscalar/scalarfx_mcp) | `scalarfx_mcp` | [![crates.io](https://img.shields.io/crates/v/scalarfx_mcp.svg)](https://crates.io/crates/scalarfx_mcp) | MCP server (`scalarfx_mcpd`) over streamable HTTP — 30 tools covering the full API |
| [scalarfx_skills](https://github.com/openscalar/scalarfx_skills) | *(Agent Skills)* | — | Skills for AI agents: safe MCP trading workflows + grounded market analysis |

Dependency direction (one-way): node → `scalarfx_core` (private) →
`scalarfx_api` → `scalarfx_db`.

## Features

- **Four transports, one operation set** — REST (28 routes), WebSocket
  (tick/book streams), UDP envelopes, gRPC (30 RPCs incl. server streaming) —
  all over the same wire-agnostic `MarketOps` trait.
- **Multi-user by design** — API keys (stored hashed), per-user broker
  account quotas, self-service broker registration with **live credential
  validation** (a dead login never lands in the database).
- **Broker slots** — one user, many MT5 accounts; every call pins a slot
  (`X-Broker-Slot` header / UDP field / gRPC metadata), default = lowest slot.
- **Full trading surface** — account state, symbols & specs, quotes, ticks,
  market depth, candles & charts, deals & order history, positions, pending
  orders, market/pending execution, modify/cancel, and an emergency
  multi-pass `close_all` sweep.
- **AI-ready** — the MCP server exposes every operation as a tool with
  JSON Schema parameters, read-only/destructive annotations, and per-call
  slot pinning; requests authenticate per call via
  `Authorization: Bearer <api key>` (env-bound key as fallback). Agent Skills
  for safe trading workflows and grounded market analysis ship in
  [scalarfx_skills](https://github.com/openscalar/scalarfx_skills).
- **SQLite primary, PostgreSQL mirror** — every read/write goes through
  SQLite; writes mirror to PostgreSQL in real time when configured.

## Quick start

### SDK

```sh
cargo add scalarfx_sdk
```

```rust
use scalarfx_sdk::{Client, MarketOrderRequest};

#[tokio::main]
async fn main() -> Result<(), scalarfx_sdk::SdkError> {
    let client = Client::new("https://scalarfx.xyz", "your-api-key")?;
    let acct = client.account().await?;
    println!("balance {:.2} {}", acct.balance, acct.currency);

    let receipt = client
        .open_market(&MarketOrderRequest {
            symbol: "BTCUSD".into(),
            side: "buy".into(),
            volume: 0.01,
            sl: 0.0, tp: 0.0,
            comment: "hello".into(),
        })
        .await?;
    println!("ticket {:?}", receipt.ticket);
    Ok(())
}
```

See [scalarfx_sdk/README](https://github.com/openscalar/scalarfx_sdk#readme)
for the full API reference, bootstrap flow (first broker account), and
multi-broker fan-out examples.

### MCP

The hosted MCP server is at `https://mcp.scalarfx.xyz/mcp` — a pure provider:
every client sends its own `Authorization: Bearer <api key>`, and that key
decides whose broker accounts are reachable per call:

```json
{
  "mcp": {
    "scalarfx": {
      "type": "remote",
      "url": "https://mcp.scalarfx.xyz/mcp",
      "enabled": true,
      "headers": {
        "Authorization": "Bearer scalarfx_..."
      }
    }
  }
}
```

30 tools: `health`, `version`, `account`, market data, positions/orders,
checks & calcs, trading (`open_market`, `place_pending`, `close_all`, …),
broker management (`add_broker`, `edit_broker`, `delete_broker`), and
`list_skills` / `get_skill`, which serve the Agent Skills below live — no
manual install needed.

### Agent skills

Copy the skills into your agent's skills directory (Claude Code
`~/.claude/skills`, OpenCode `~/.config/opencode/skill`):

```sh
git clone https://github.com/openscalar/scalarfx_skills
cp -r scalarfx_skills/skills/scalarfx-* ~/.claude/skills/
```

Six skills: setup & bootstrap, market data, trade execution (with destructive-
call safety rules), broker management, market analysis (indicator computation,
trend structure, risk sizing), and trade journal (performance review from deal
history).

## Requirements

Rust 1.88+ (edition 2024). The node runs without the MT5 desktop — it speaks
the MT5 web-terminal wire protocol directly.

## Status & license

v0.1.x — the API surface is complete and live-tested against demo broker
accounts (market + pending order lifecycles, multi-slot isolation, MCP smoke
suite). MIT licensed; see each repo's `LICENSE`.
