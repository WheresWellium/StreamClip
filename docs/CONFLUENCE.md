# Confluence integration (qClip engineering)

**Purpose:** Connect Cursor agents and developers to Atlassian Confluence for searchable, versioned engineering handoffs. The repo remains the source of truth for code; Confluence is the conversational pass-off surface for humans joining mid-stream.

**Last updated:** 2026-08-21

---

## What we added

| Artifact | Role |
|----------|------|
| [`.cursor/mcp.json`](../.cursor/mcp.json) | Official **Atlassian Rovo MCP** endpoint — Jira, Confluence, Bitbucket in one OAuth connection |
| [`docs/DEV_PASSOFF.md`](DEV_PASSOFF.md) | Canonical dev pass-off + development plan (copy or link from Confluence) |
| This file | Setup, space layout, and publish workflow |

---

## One-time setup (Cursor desktop)

1. Open the repo in Cursor at **`D:\Projects\streamclip`** (canonical root — see [`AGENT_COORDINATION.md`](AGENT_COORDINATION.md)).
2. Confirm [`.cursor/mcp.json`](../.cursor/mcp.json) contains the Atlassian server block (already committed).
3. **Cursor → Settings → Tools & MCP** → enable **Atlassian**.
4. Trigger OAuth: ask the agent to *list Confluence spaces* or *search Confluence for qClip*. Approve access for the correct Atlassian Cloud site when prompted.
5. **Cloud Agents:** OAuth must be completed in the **desktop IDE** first. Cloud runs inherit the connection only after desktop auth succeeds.

### Endpoint (official)

```
https://mcp.atlassian.com/v1/mcp/authv2
```

No API token in the repo. Site and product scope are chosen at OAuth consent time.

### Legacy / headless (optional)

If your org disables OAuth for MCP, use an API token via a dedicated Confluence MCP package and store secrets in **Cursor user secrets** or your password manager — never commit tokens. See [Atlassian support: Setting up IDEs](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/).

---

## Recommended Confluence space layout

Create or reuse an engineering space (example key: **`QCLIP`**). Parent page: **qClip Engineering**.

| Confluence page | Source in repo | Audience |
|-----------------|----------------|----------|
| **Dev pass-off (living)** | [`docs/DEV_PASSOFF.md`](DEV_PASSOFF.md) | Any developer joining the project |
| **Technical design** | [`docs/TECHNICAL_DESIGN.md`](TECHNICAL_DESIGN.md) | Architects, senior devs |
| **Desktop failure taxonomy** | [`docs/DESKTOP_FAILURE_TAXONOMY.md`](DESKTOP_FAILURE_TAXONOMY.md) | Desktop / packaging engineers |
| **Beta go-live checklist** | [`docs/BETA_GO_LIVE.md`](BETA_GO_LIVE.md) | Release captains |
| **Master TODO snapshot** | [`docs/MASTER_TODO.md`](MASTER_TODO.md) | PM + eng leads (link only — edit in git) |
| **Performance / hot path** | [`docs/PERFORMANCE.md`](PERFORMANCE.md) | Pipeline perf work |
| **Distribution runbook** | [`docs/distribution-runbook.md`](distribution-runbook.md) | OAuth / publish ops |

**Rule:** Edit pass-off content in git first, then paste or use MCP to update Confluence. Do not let Confluence drift ahead of `master` without a matching commit.

---

## Publishing workflow

### Initial publish

1. Read [`docs/DEV_PASSOFF.md`](DEV_PASSOFF.md) end-to-end.
2. In Cursor (with Atlassian MCP connected), ask: *Create a Confluence page under **qClip Engineering** titled "Dev pass-off — qClip" from `docs/DEV_PASSOFF.md`.*
3. Add a **child page** "Development plan" with the *Development plan* section from the same doc.
4. Link back to GitHub: `https://github.com/WheresWellium/StreamClip/tree/master/docs/DEV_PASSOFF.md`.

### Ongoing updates

| Event | Action |
|-------|--------|
| Desktop beta release (`beta.N`) | Update pass-off *Current build* + *Shipped*; bump Confluence |
| New failure class (F*) | Add row to taxonomy in git → sync Confluence summary |
| Gate change (coverage, clean-VM) | Update pass-off *Verification gates* → Confluence |
| Phase exit (cohort evidence) | Update `BETA_GO_LIVE.md` + pass-off *Open gates* |

Invoke skill **streamclip-gap-analysis** before major pass-off edits to catch doc/code drift.

---

## MCP capabilities (after auth)

Typical agent tasks once connected:

- Search Confluence for onboarding or runbook pages
- Create or update pass-off pages from repo markdown
- Cross-link Jira issues to pass-off sections (e.g. desktop exit gate O4d)
- Pull Confluence decisions back into `docs/SESSION_STATE.md` at compaction boundaries

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `needsAuth` / no Atlassian tools | Complete OAuth in Cursor desktop (Settings → MCP → Connect) |
| Wrong site / missing spaces | Re-auth and pick the correct Cloud site at consent |
| Cloud agent cannot write Confluence | Auth in desktop IDE; retry cloud run |
| Page out of date vs repo | Re-sync from [`docs/DEV_PASSOFF.md`](DEV_PASSOFF.md) on `master` |

---

## Related

- [`docs/INTERNAL.md`](INTERNAL.md) — which docs are published vs operator-only
- [`docs/AGENT_COORDINATION.md`](AGENT_COORDINATION.md) — parallel chat locks and branch naming
- [`.cursor/skills/streamclip-development/SKILL.md`](../.cursor/skills/streamclip-development/SKILL.md) — day-to-day dev commands
