# soulOS

soulOS is a constellation-based runtime for coordinating AI agents, external
tools, memory, and user interfaces. It combines Cloudflare Workers,
service bindings, D1 persistence, semantic memory integrations, and agent
identity/context registries.

## Runtime Overview

The deployed request path is:

```text
Browser / client
  -> soul-os-frontend
  -> soul-os-api
  -> siddartha
     -> agents, Coleco hydration, Comet Courier, and external integrations
```

- **Siddartha** is the core Constellation router and orchestration Worker.
- **soulOS API** is the public gateway for OpenAI-compatible chat and
  Constellation endpoints.
- **soulOS Frontend** serves the Cognitive Runtime UI and switchboard.
- **Coleco** assembles memory and supplemental context for agent hydration.
- **Comet Courier** handles transit, research, waypoints, passages, and
  outbound delivery.
- **Bridge Worker** connects UI-facing chat, memory, traces, and other
  integrations.
- **Gemini-Notion Proxy** provides isolated Gemini and Notion access.
- **Triptych API** provides a dedicated Castor/Pollux/Gem chat endpoint.
- **Castor Hub** is a static terminal-style interface for the Triptych surface.
- **Samsara** contains the PvE philosophical debate implementation and
  deployment patches. It is not a part of the active Siddartha Worker by
  default.

## Repository Layout

```text
apps/
  siddartha/           Core Constellation Worker
  soul-os-api/         Public API gateway
  soul-os-frontend/    Cognitive Runtime UI
  coleco/              Context broker and hydration service
  comet-courier/       Transit and research Worker
  bridge-worker/       Integration bridge Worker
  gemini-notion-proxy/ Gemini and Notion proxy
  triptych-api/        Triptych chat API
  castor-hub/          Castor Hub static interface
  samsara/             Debate-engine source and Siddartha patches
agents/                Experimental Python agent runtimes
constellation/         Canonical entities and alias/mapping registry
src/agents/            Minimal JavaScript orchestrator and memory agents
tools/                 Memory synchronization and external-memory smoke checks
scripts/               Deployment and local utility scripts
docs/                  Architecture, deployment, and policy notes
.github/workflows/     Worker deployment and automation workflows
```

There is currently no root Node or Python package manifest. The Workers are
deployed as standalone JavaScript modules with per-app Wrangler
configuration.

## Persistence and Memory

Siddartha supports D1-backed sessions and conversation traces:

- `sessions`
- `traces`
- `conversation_threads`
- `thread_edges`
- `agent_state`

The configured D1 database is `soul-os-cognitive-db`. Siddartha also uses
KV-style bindings for mailbox and campfire state.

### D1 setup

Apply the migration with Wrangler:

```bash
npx wrangler d1 execute soul-os-cognitive-db \
  --remote \
  --file=apps/siddartha/migrations/0001_initial.sql
```

No separate D1 migration workflow is currently present; apply the migration
from a local or CI shell with Wrangler.

### External memory smoke check

Install the Python dependencies:

```bash
python -m pip install -r requirements-soul-tools.txt
```

Set the required environment variables:

```bash
export CONSTELLATION_API_URL="https://api.soul-os.cc"
export CONSTELLATION_API_KEY="<Soul-Link key>"
python tools/smoke_check_external_memory.py
```

See `docs/external-memory-service.md` for the memory endpoint contract.

## Worker Secrets

Worker secrets are configured in Cloudflare or supplied to GitHub Actions.
Never commit credentials or `.dev.vars` files.

The main secret groups are:

| Area | Secrets / bindings |
| --- | --- |
| Siddartha | `MEM0_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_API_KEY`, `DEEPSEEK_API_KEY`, `MISTRAL_API_KEY`, `NOTION_TOKEN`, Discord/webhook keys, D1/KV/service bindings |
| Coleco | `MEM0_API_KEY`, Letta/Notion supplemental URLs and tokens, constellation registry/mapping URLs |
| Comet Courier | `COMET_SECRET`, `PERPLEXITY_API_KEY` |
| API gateway | `MASTER_KEY`, provider API keys/base URL, `SIDDARTHA` service binding |
| Gemini/Notion proxy | `GEMINI_API_KEY`, `NOTION_TOKEN` |
| Triptych API | `GEMINI_API_KEY`, `SOUL_OS_API_KEY` |

Consult each app's `wrangler.toml` for binding and secret declarations.

## Deployment

Each Worker has a separate Wrangler configuration under
`apps/<app>/wrangler.toml`. Deploy from the repository root using the app config:

```bash
npx wrangler deploy --config apps/siddartha/wrangler.toml
```

The corresponding GitHub Actions workflows deploy Workers on push or manual
dispatch. PowerShell deployment helpers are documented in
`docs/deploy.md`.

Before deploying:

1. Configure the app-specific Cloudflare bindings and secrets.
2. Install Wrangler with `npm install -g wrangler` or use `npx wrangler`.
3. Set `CLOUDFLARE_API_TOKEN` locally.
4. Deploy or upload the intended app only.

## Development Checks

There is no repository-wide build or test command yet. Use the narrow checks
that apply to the file you change:

```bash
# Inspect an app entry point
npx wrangler deploy --dry-run --config apps/siddartha/wrangler.toml

# Run the external-memory contract check
python tools/smoke_check_external_memory.py

# Run the hosted-to-local memory sync
python tools/mem0-sync/hosted_to_local_sync.py --dry-run
```

Check app-specific README files for additional routes and setup details.

## Key App References

- `apps/siddartha/README.md`
- `apps/soul-os-api/README.md`
- `apps/soul-os-frontend/README.md`
- `apps/coleco/README.md`
- `apps/comet-courier/README.md`
- `apps/gemini-notion-proxy/README.md`
- `apps/samsara/README.md`
- `docs/deploy.md`
- `CONTRIBUTING.md`

## Project Status

soulOS is under active development. The repository currently contains:

- ✅ Siddartha routing, D1 persistence, mailbox, campfire, and thread routes
- ✅ A public API gateway and browser frontend
- ✅ Coleco context hydration and the constellation entity/mapping registry
- ✅ Courier, bridge, Gemini/Notion, Triptych, and Castor surfaces
- ✅ GitHub Actions deployment workflows for existing Workers
- ⚠️ Samsara is provided as integration source/patches rather than active
  Siddartha code
- ⚠️ The JavaScript orchestrator and memory agent under `src/agents/` are
  a local experimental baseline
- ⚠️ There is no central test suite or package manifest yet
