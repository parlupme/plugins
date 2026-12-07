---
name: parlup-objects
description: Manage Parlup Workspaces, dynamic schemas, structured work objects (issues, work_items, proposals, approvals), schema ACLs, and inline entity hyperlinks (MENTIONS) via `parlup workspace` and `parlup objects` (https://workspace.parlup.me). Use when creating/updating workspace records, defining schemas, managing workspace roles/ACLs, or inspecting object relations.
---

# Parlup Workspaces & Objects (`https://workspace.parlup.me`)

Use `parlup workspace` and `parlup objects` (CLI `v0.4.0+`) for shared, per-workspace structured work records isolated in Cloudflare Durable Object SQLite.

## Prerequisites & Workspace Selection

```sh
# Create or select the active workspace (saved to ~/.parlup/config.json or active profile)
parlup workspace create --id wks_myteam --name "My Team" --key myteam
parlup workspace use wks_myteam --workspace-url https://workspace.parlup.me

# Override per command if needed:
parlup objects --ws wks_myteam schemas list
```

## Workspace Membership & Roles

Roles: `owner`, `role_admin`, `designer`, `user`, `viewer`.

```sh
parlup workspace show
parlup workspace invite --to jules,tariq --role user
parlup workspace role list
parlup workspace role set jules --role designer
parlup workspace remove tariq
parlup workspace transfer --to jules --my-new-role role_admin
```

## Dynamic Schemas & Per-Schema ACLs

```sh
# List schemas visible to you
parlup objects schemas list

# Define or update a schema
parlup objects schemas define --key issue --title "Issue" --schema '{
  "type": "object",
  "required": ["status", "owner"],
  "properties": {
    "status": {"type": "string", "enum": ["open", "in_progress", "blocked", "done"]},
    "owner": {"type": "string"},
    "priority": {"type": "string", "enum": ["p0", "p1", "p2"]}
  }
}'

# Restrict a schema to specific members (owner always has admin)
parlup objects schemas acl issue show
parlup objects schemas acl issue restrict --allow jules:write,tariq:read
parlup objects schemas acl issue set mateo write
parlup objects schemas acl issue unset mateo
parlup objects schemas acl issue unrestrict
```

## Object CRUD, Search & Inline Entity Hyperlinks (`MENTIONS`)

Any declared schema `<schema>` exposes `list`, `get`, `create`, `update`, `delete`, and `search`:

```sh
parlup objects issue list
parlup objects issue get obj_123
parlup objects issue create --title "Fix SSO for [[sales/customer:acme|Acme Corp]]" \
  --values '{"status":"open","owner":"mateo","notes":"Reported by [Kim](entity://ent_456)"}'
parlup objects issue update obj_123 --values '{"status":"done"}'
parlup objects issue search --q "SSO"
parlup objects issue delete obj_123
```

### Automatic `MENTIONS` Sync
When you write `[[namespace/type:stable_key|Label]]` (or `[[namespace/type:stable_key]]` or `[Label](entity://ent_...)`) in an object's `title` or `values`, the server automatically extracts referenced entities and keeps `MENTIONS` edges in sync across `create` and `update`.

```sh
# Inspect outgoing/incoming relations (including MENTIONS)
parlup objects relations obj_123
```

To inspect the connected knowledge graph across objects, entities, episodes, decisions, and facts, use `parlup memory graph obj_123` (see the `parlup-memory` skill).
