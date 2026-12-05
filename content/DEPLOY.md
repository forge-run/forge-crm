# Deploying Forge CRM to `demos.forge.run`

Standing up the `demos` workspace on the branded `demos.forge.run` host combines
self-serve workspace creation + `forge push` with operator-only custom domain
and edge setup. Steps marked **[operator]** require control-plane admin / DNS
access.

> Never commit the CP admin token, DNS API keys, or operator SSH config. They
> live in the operator's environment, not in this repo.

## 0. Authenticate the CLI

```bash
forge login            # browser device flow against app.forge.run
forge whoami           # confirm subject + role
```

## 1. Create the `demos` workspace (self-serve)

In the portal: `app.forge.run` → your organization → **Workspaces → + Create** →
name it `demos`. Note its workspace ID (`ws-…`) and default host, then select
it in the CLI:

```bash
forge tenant use <org_id>
forge ws use <demos_workspace_id>
```

## 2. Claim the hostname and issue the certificate **[operator]**

```bash
export FORGE_CP_URL=...            # control-plane URL (operator env)
export FORGE_ADMIN_TOKEN=...       # operator admin token (never commit)

forge domain add demos.forge.run           # prints the DNS TXT record to add
# Add the TXT record in the forge.run DNS zone [operator]
forge domain validate demos.forge.run      # polls ACME; issues + serves cert via forge-edge
forge domain status demos.forge.run        # confirm: validated + cert active
```

## 3. DNS for the host **[operator]**

In the `forge.run` zone, point `demos` at the edge (same target as
`app.forge.run`). Once DNS propagates and `forge-edge` polls the updated
control-plane routing table, `demos.forge.run` routes directly to the `demos`
workspace.

## 4. Schema, operations, and deployment

> **Migration status (2026-12-05):** `forge-crm`'s 22 Java operations
> (`ops/*.java`) and declarative page bindings (`pages/**/*.page.{json,html}`)
> have been migrated to ADR 0042 vocabulary (`@Operation`, `OperationContext`,
> `@operation:crm::*`). The repository still uses the pre-interpreted single-app
> layout (`app.json`, `service.json`, `pages/{anon,app}/*.page.{json,html,css}`,
> `components/crm_shell.component.*`, and `Cargo.toml`/`build.rs` compiling
> `src/jgen/`). Full migration to the interpreted multi-domain workspace layout
> (`workspace.json`, `.forge-interpret`, `domains/`, TSX `apps/`) and updating
> `Cargo.toml`'s `forge-sdk-v2` path dependency to `forge-sdk` is tracked as
> follow-up work.

Until that migration lands, deploying this repo requires:

1. Updating `Cargo.toml` to point at `../forge/forge-sdk` (renamed from
   `forge-sdk-v2`) if building from the monorepo working root, or completing
   the interpreted workspace migration (`workspace.json` + `.forge-interpret` +
   `forge check` + `forge push`).
2. Applying the table schemas under `schemas/*.json`.
3. Pushing desired state to the `demos` workspace's `forge-git` remote once
   migrated (`forge push`).

## 5. Verify

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://demos.forge.run/
curl -s -o /dev/null -w "%{http_code}\n" https://demos.forge.run/login
curl -s -o /dev/null -w "%{http_code}\n" https://demos.forge.run/app
```

`pages/anon/index.page.*` and `pages/anon/login.page.*` provide the public
landing and login screens; once signed in, walk `/app`, `/app/pipeline`,
`/app/leads`, and the account/contact/opportunity workbenches.
