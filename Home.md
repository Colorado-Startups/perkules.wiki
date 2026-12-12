# 🏛️ Perkules Wiki (`PERK-yoo-leez`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  BP["blueprints/perkules.yaml<br/>+ startup-credits Sync"] --> W["Cloudflare Worker<br/>SSR + API + /mcp"]
  W --> D1["D1<br/>Perks, Claims, Freshness"]
  W --> R2["R2<br/>Sponsor Assets"]
  W --> MCP["8 AI Desktop Apps<br/>Streamable HTTP /mcp"]
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Visibility & license | Public · `Apache-2.0` (`main` [`5c1efc83`](https://github.com/Colorado-Startups/perkules/commit/5c1efc83)) |
| Stack | `GitHub + Cloudflare Free Edge + AI Desktop MCP` (`$0` Free Tier ready) |
| Buckets | `3` (`incorporated`, `funded_or_partner`, `sponsor_exclusive`) |
| MCP tools (`/mcp`) | `4` (`list_perks`, `match_perks`, `check_perk_traps`, `get_savings_summary`) |
| Supported AI clients | `8` (`Claude Desktop`, `Gemini`, `Antigravity`, `OpenCode`, `Devin Desktop`, `Zed`, `Goose`, `GitHub Copilot CLI`) |
| Test suite | `node --test worker/test/*.test.mjs` (`5 passed, 0 failed`) |
| Colorado Startups Keeper | **Perkus** serves Colorado Startups at [`coloradostartups.org/perks/`](https://coloradostartups.org/perks/) & [`/mcp/perkus`](https://coloradostartups.org/mcp/perkus) |

## 🛡️ Perks Buckets & Redaction Guard

| Bucket | Who It Fits | Public & `/mcp` Visibility |
| --- | --- | --- |
| `incorporated` | Public startup credit programs requiring a registered company | Public URLs & trap notes visible |
| `funded_or_partner` | Investor-network or partner-code cloud & GPU programs | Public requirements visible; partner routing noted |
| `sponsor_exclusive` | Community-negotiated local or sponsor vendor discounts | `redemption_code` gated strictly to verified members; never returned unverified or on `/mcp` |

## 🎯 Next Session Pickup ([Board `#32`](https://github.com/orgs/Colorado-Startups/projects/32), Ordered `P1` to `P2`)

| Pos | Priority | Status | Item | Action |
| ---: | :---: | --- | --- | --- |
| `0` | `P1` | `Todo` | [`#1`](https://github.com/Colorado-Startups/perkules/issues/1) | `feat(sync): automated startup-credits catalog sync script and Action` |
| `1` | `P1` | `Todo` | [`#2`](https://github.com/Colorado-Startups/perkules/issues/2) | `ops(deploy): deploy reference Perkules Cloudflare Worker demo with D1 and /mcp` |
| `2` | `P2` | `Todo` | [`#3`](https://github.com/Colorado-Startups/perkules/issues/3) | `feat(sponsors): self-serve local sponsor perk PR template and JSON validator` |
| `3` | `P1` | `Todo` | [`#5`](https://github.com/Colorado-Startups/perkules/issues/5) | [Ecosystem Alignment](Ecosystem-Alignment): Free Linux OSS, 13-surface MCP (`server.json`), TS 100% |
| `Done` | `P1` | `Done` | [`2df3f875`](https://github.com/Colorado-Startups/perkules/commit/2df3f875) | `feat: initial Perkules OSS Hub shipped (D1 schema/seeds, matcher, trap guard, SSR UI, /mcp, CI)` |
| `Done` | `P1` | `Done` | [`PR #4`](https://github.com/Colorado-Startups/perkules/pull/4) | `docs: style Mermaid in Brand Navy and link Wiki and Project #32` (`5c1efc83`) |

## 📚 Canonical Docs

| Document | Link |
| --- | --- |
| Overview & quickstart | [`README.md`](https://github.com/Colorado-Startups/perkules/blob/main/README.md) |
| Declarative hub blueprint | [`blueprints/perkules.yaml`](https://github.com/Colorado-Startups/perkules/blob/main/blueprints/perkules.yaml) |
| Worker config & bindings | [`worker/wrangler.jsonc`](https://github.com/Colorado-Startups/perkules/blob/main/worker/wrangler.jsonc) |
| Contributing guide | [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/perkules/blob/main/CONTRIBUTING.md) |
| Security policy | [`SECURITY.md`](https://github.com/Colorado-Startups/perkules/blob/main/SECURITY.md) |
| Project board `#32` | [`Project #32`](https://github.com/orgs/Colorado-Startups/projects/32) |
| Open issues | [`Issues`](https://github.com/Colorado-Startups/perkules/issues) |
