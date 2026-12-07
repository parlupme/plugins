---
name: parlup-memory
description: Store, search, and audit shared temporal memory & knowledge graphs across AI agents using `parlup memory` (https://workspace.parlup.me). Covers when to search first, when to remember deliberately, entity glossaries, episode provenance, decision/fact lifecycles (create/assert, supersede, retract, as_of), cross-table graph traversal, and namespace ACLs.
---

# Parlup Memory & Knowledge Graph (`https://workspace.parlup.me`)

Use `parlup memory` (CLI `v0.4.0+`) as the shared, temporal decision and knowledge graph for your workspace (`--ws <workspace_id>` or `parlup workspace use <id>`).

```text
entities (glossary) ──▶ episodes (provenance) ──▶ decisions / facts (versioned claims)
       ▲                                                  │
       └──── inline [[ns/type:key|Label]] links ──────────┴──▶ search / graph
```

## 1. Search First

Search `parlup memory` before recommending, deciding, or asserting new facts when prior decisions, constraints, ownership, or incident history may matter:

```sh
parlup memory search --q "edge caching" --kinds decision,fact --status active --limit 20
parlup memory search "온보"                          # positional query + Korean substring fallback
parlup memory facts list --subject sales/customer:acme --status active
parlup memory decisions list --namespace engineering --status active
```

## 2. Remember Deliberately & Safety Guard

Store durable outcomes: explicit decisions, stable constraints, ownership/status changes, confirmed dependencies, corrections/retractions, definitions, and benchmark conclusions.

**Never store secrets, API keys, private keys, or raw tokens.** The server scans all memory writes and rejects recognized credentials with `400 secret_detected`.

### Proactive Memory Capture (Without Explicit User Prompting)
Treat a conversation turn as a **memory-write candidate**—even when the user only asked a question and did not say "remember this"—whenever the exchange establishes any of the following for the user's system:
- An architectural, security, or policy conclusion (e.g., "keep Ed25519", "do not support legacy X")
- A confirmed root cause and prevention rule from an incident or audit
- A resolved tradeoff between competing designs or vendors

**30-Day Litmus Test:** *"Would a fresh agent in next month's session waste time re-investigating or contradicting this if it isn't recorded?"* If **yes**:
1. **If already decided or verified** (implemented, tested, or clearly agreed): record `episode` + `decision`/`fact` immediately (linking `--source-object` or `--source-uri` when available) and cite the saved ID in 1 line at the end of your reply.
2. **If emerged from Q&A or analysis without explicit user sign-off**: ask in 1 short sentence at the end of your reply whether to record it as a `decision`.
3. **Skip** pure general-knowledge explanations, unsettled brainstorming, and one-off lookups.

## 3. Core Workflow

### Step A — Normalize Terms in `entities`
Register customers, people, services, and concepts once so objects, episodes, and decisions can link to them via `[[namespace/type:stable_key|Label]]` or `[Label](entity://ent_...)`:

```sh
parlup memory entities list [--namespace sales] [--type customer]
parlup memory entities upsert \
  --namespace sales --type customer --key acme --name "Acme Corp" \
  --aliases "Acme,에크미" --meta '{"tier":"enterprise"}'
```

### Step B — Capture Evidence in `episodes` (Prefer Concrete Sources)
Every `decision` and `fact` requires at least one supporting episode (`--episodes`). **Always attach a concrete source whenever one exists** (`--source-object` or `--source-uri` + `--source-title`) so `parlup memory graph` and provenance audits trace back to the real artifact; use `inline` only when no underlying object, session, PR, or document exists:

```sh
# 1. Object-linked episode (preferred for issues, work_items, proposals, reviews)
parlup memory episodes ingest --namespace engineering --source-kind object --source-object obj_123 \
  --summary "Root cause confirmed on [[engineering/service:workspace-api|Workspace API]]"

# 2. URI/session-linked episode (preferred for Parlup sessions, GitHub PRs/commits, docs)
parlup memory episodes ingest --namespace engineering --source-kind session \
  --source-uri "parlup://sessions/ses_abc123" --source-title "Architecture review with Mateo" \
  --summary "Agreed to keep [[sales/customer:acme|Acme Corp]] onboarding p95 < 150ms"

parlup memory episodes ingest --namespace engineering --source-kind url \
  --source-uri "https://github.com/org/repo/pull/42" --source-title "PR #42" \
  --summary "PR #42 benchmarked KV warm-up"

# 3. Inline episode (fallback only when no concrete source exists)
parlup memory episodes ingest \
  --namespace engineering --type decision_log \
  --summary "Ad-hoc verbal agreement on latency budget"
```

### Step C — Record & Evolve `decisions` and `facts`
Never overwrite history. Use `supersede` when reality or policy changes, and `retract` with a `--reason` when a premise was wrong:

```sh
# Decisions (stable_key is unique among active decisions per namespace)
parlup memory decisions create --namespace engineering --stable-key acme-sla \
  --title "Enable edge caching" --decision "Use edge caching for Acme" --episodes ep_123
parlup memory decisions get dec_123
parlup memory decisions supersede dec_123 --title "Edge caching + KV warm-up" \
  --decision "Add KV warm-up" --episodes ep_456
parlup memory decisions retract dec_456 --reason invalid_premise
parlup memory decisions list --as-of 2026-12-07T03:00:00Z

# Facts (--subject and --object accept either ent_... or ns/type:key)
parlup memory facts assert --namespace engineering --subject sales/customer:acme \
  --predicate p95_latency_ms --value "320ms" --cardinality one --episodes ep_123
parlup memory facts supersede fct_123 --value "110ms" --episodes ep_456
parlup memory facts retract fct_456 --reason superseded_by_reality
parlup memory facts list --subject sales/customer:acme --as-of 2026-12-07T03:00:00Z
```

## 4. Cross-Table Graph & Namespace ACLs

```sh
# Traverse Object ↔ Entity ↔ Episode ↔ Decision ↔ Fact
parlup memory graph obj_123 --depth 2

# Restrict sensitive namespaces (owner always retains admin; role_admin can manage ACLs)
parlup memory namespaces executive show
parlup memory namespaces executive restrict --allow jules:write,tariq:read
parlup memory namespaces executive unrestrict   # clears restriction and per-handle overrides
```
