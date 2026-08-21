# qClip — developer pass-off & development plan

**Audience:** Engineers picking up qClip for the first time or returning after context loss.  
**Tone:** Plain language first, precise terms in parentheses where they matter.  
**Repo:** [WheresWellium/StreamClip](https://github.com/WheresWellium/StreamClip) · **Canonical clone:** `D:\Projects\streamclip`  
**Last updated:** 2026-08-21 · **Current desktop build:** `1.0.0-beta.27`

**Confluence:** Publish this page via [`docs/CONFLUENCE.md`](CONFLUENCE.md). Git wins on conflicts.

---

## 1. What you are inheriting

qClip (user-facing brand; repo folder still `streamclip`) is an **all-in-one clip studio**. A creator installs one desktop app, pastes a URL or uploads a file, and gets social-ready clips: auto-reframe (multiple aspect ratios), karaoke captions, optional meme overlays, virality ranking, and one-click publish to YouTube / TikTok inbox.

**The product is the desktop installer** — Electron shell + embedded Python sidecar (`streamclip-sidecar.exe`), SQLite, in-process worker, local file storage. **Docker Compose is dev-only** plus the backend for a future managed-cloud / Pro SKU. Do not hand raw `docker compose` to end users.

Tagline: *Clip any length. Frame any ratio. Rank what wins.*

---

## 2. Vocabulary (use these words consistently)

| Term | Meaning |
|------|---------|
| **Sidecar** | PyInstaller-bundled FastAPI server on `127.0.0.1:8765`; runs pipeline + serves static UI |
| **Electron shell** | Tray app in `apps/desktop/`; spawns/supervises sidecar, shows BrowserWindow |
| **Two runtimes, one core** | Desktop vs Docker differ only by queue, DB, and storage backends — same `core/` pipeline |
| **In-process worker** | Desktop task runner (`core/inprocess_worker.py`) — no Redis/Celery on product path |
| **Seam** | `core/task_dispatch.py` + `task_runner.py` — all async work must route here (never raw `.delay()`) |
| **Progress bus** | Desktop: in-memory SSE snapshot (`core/progress_bus.py`); Docker: Redis pub/sub |
| **Writable slots** | Registry in `Settings._writable_slots()` — every path the app writes must be listed or you get white-screen / 500 bugs (F1) |
| **Henna** | Public docs site: https://streamclip-henna.vercel.app/ (download + support ingest) |
| **SCPRO-** prefix | License key format (`SCPRO-XXXX-XXXX-XXXX-XXXX`) |
| **Phase 0 / desktop exit** | Beta gates in `BETA_GO_LIVE.md` — desktop cohort evidence, not Docker alone |
| **110% coverage** | Stretch goal: 100% line + hot-path branches + E2E — Phase 1+ blocker, not desktop ship |

---

## 3. Architecture in one breath

```
User → qClip-Setup.exe → Electron → sidecar (FastAPI + InProcessWorker + SQLite + LocalStorage)
                              ↓
        ingest → transcribe → highlights → virality → process_clip × N → finalise_job
```

**Three config switches** (see `docs/TECHNICAL_DESIGN.md` Rev 5):

| Switch | Desktop (product) | Docker (dev / Pro) |
|--------|-------------------|---------------------|
| `queue.backend` | `inprocess` | `celery` |
| `database.url` | `sqlite+aiosqlite` | `postgresql+asyncpg` |
| `storage.backend` | `local` | `minio` |

**Performance rule:** GPU queue tasks (`run_transcribe`, `process_clip`) stay on the GPU pool; never block GPU on LLM or network I/O. See `.cursor/rules/performance-first.mdc` and `docs/PERFORMANCE.md`.

---

## 4. Repository map

| Path | You touch this when… |
|------|----------------------|
| `core/` | Pipeline, highlights, reframe, export, virality, task dispatch, config |
| `backend/` | FastAPI routers, services, DB repos, SSE, static UI mount |
| `web/` | Next.js 15 UI (App Router, Server Actions); static export for desktop |
| `desktop_sidecar/` | Sidecar bootstrap, migrations at boot, writable-dir fail-fast |
| `apps/desktop/` | Electron main process, auto-updater, tray |
| `packaging/` | PyInstaller spec, NSIS/electron-builder, release checklists |
| `config/desktop.yaml` | Desktop profile defaults |
| `alembic/` | Migrations — **head:** `0010_password_reset_tokens` (re-run on every deploy) |
| `tests/` | pytest; desktop tests marked `@pytest.mark.desktop` |
| `scripts/` | Verification gates (`verify_*.ps1`), release publish |
| `docs/` | TDD, pass-off, beta ops — **start here after summarization:** `SESSION_STATE.md` |

---

## 5. Local development (Docker path)

For API, web, and contributor coverage work:

```bash
docker compose up --build -d
docker compose exec api alembic upgrade head
cd web && npm install && npm run dev
```

**Coverage gate (authoritative):**

```powershell
.\scripts\verify_coverage.ps1   # Docker pytest, backend+core, fail_under=95%
.\scripts\verify_stack.ps1      # Fast smoke (no cov by default)
.\scripts\verify_stack.ps1 -WithCoverage   # Pre-invite style
```

Scope: `backend` + `core` only; excludes `@pytest.mark.desktop`. Rules: `docs/MASTER_TODO.md` §3.10.

**Desktop verification (product path):**

```powershell
.\scripts\verify_desktop.ps1
.\scripts\verify_desktop_release.ps1   # Pre-ship battery: coverage F10, upgrade F5, boot F1/F12, signing F9
```

Sidecar dev (no Electron):

```bash
STREAMCLIP_CONFIG=config/desktop.yaml python -m desktop_sidecar
```

---

## 6. What is shipped (beta.27)

Evidence and version truth live in `docs/SESSION_STATE.md` and `apps/desktop/package.json`.

| Area | Status |
|------|--------|
| Windows installer | **beta.27** — [Latest Setup](https://github.com/WheresWellium/StreamClip/releases/latest/download/qClip-Setup-win-x64.exe) |
| macOS Apple Silicon DMG | **beta.27** — unsigned, not notarized |
| Desktop pipeline | Ingest → clip render on local GPU/CPU |
| Lemon Squeezy licensing | Webhook → persisted keys → activation → JWT tier |
| YouTube publish + OAuth | Per-install secrets on desktop |
| TikTok | Inbox/drafts flow (not direct public post until app audit) |
| Support / feedback (F13) | Help → Report → henna → GitHub Issues + [Project #4](https://github.com/users/WheresWellium/projects/4) |
| Twitch/upload honesty | beta.27 — Client-ID, early URL validation, React #185 toast fix |
| Create → job overview (U78) | beta.24 |
| Clip count submit when More options collapsed (U79) | beta.24 |

**Proxy clean-install evidence (2026-08-04):** `docs/evidence/clean-install-proxy-beta27.md` — not a Hyper-V snapshot.

---

## 7. Open gates (do not mark green without evidence)

These are **operator- or cohort-gated**, not code-complete fiction:

| Gate | Target | Where to look |
|------|--------|---------------|
| True clean-VM UI sign-off | Install → first clip, no white screen | `CLEAN_DESKTOP_VM_VERIFY.md` |
| Install → first-clip median | < 45 min | `DESKTOP_COHORT_EXIT.md` §2.2 |
| Crash-free sessions (7d) | > 98% | `DESKTOP_COHORT_EXIT.md` |
| EV Authenticode / SmartScreen | Signed build or accepted unsigned workaround | `DESKTOP_SIGNING.md` — **blocked on cert (O11)** |
| macOS notarization | Gatekeeper clean open | `MACOS_INSTALLER.md` §5.3 |
| Phase 0 exit pack | T0 matrix, on-call, LS staging | `BETA_COHORT_EXIT.md`, `BETA_GO_LIVE.md` |
| 110% coverage (Phase 1+) | 100% line + branch gate + E2E | `MASTER_TODO.md` §3.5, §8.1 |

**Product ship gate** = `verify_desktop_release.ps1` green + cohort rows above (`MASTER_TODO.md` §8.16d). **Not** `verify_coverage.ps1` alone.

---

## 8. Failure taxonomy (desktop) — know these IDs

Full register: `docs/DESKTOP_FAILURE_TAXONOMY.md`. Highest-signal classes:

| ID | Class | One-line |
|----|-------|----------|
| **F1** | Writable path | Unregistered write dir → white screen / 500; fixed via `_writable_slots` + sidecar `SystemExit(1)` |
| **F4** | Sidecar death | Blank window → startup-error.html + engine log |
| **F5** | SQLite migrate | Upgrade path — `verify_desktop_upgrade.ps1` |
| **F6** | First-run models | ~1.5 GB download; failures now show hint + Retry |
| **F8** | In-process Beat | Scheduled publish only while app is open — by design |
| **F9** | Unsigned trust | SmartScreen — EV cert pending |
| **F10** | Dual-runtime drift | Code assuming Celery/Redis — route through seam |
| **F11** | Doc rot | Docker treated as product — fixed by TDD Rev 5 + this pass-off |
| **F13** | Feedback black hole | **Closed** — henna ingest → GitHub |

**Regression rule:** new writable path → add slot; new task → `task_dispatch`; new desktop failure → row here + test.

---

## 9. Code conventions (non-negotiable)

1. **Minimal scope** — smallest correct diff; match surrounding style.
2. **No inline imports** — top of module unless documented circular dep.
3. **No sync blocking in API handlers** — enqueue work; return job id.
4. **Celery DB** in tasks: `backend.db.session.db_session` (not `core.db`).
5. **Errors:** `StreamClipError` with `user_message` for API responses.
6. **Toasts:** `useToastSafe` — not `sonner`.
7. **TypeScript:** exhaustive `switch` with `never` in default case.
8. **OpenAPI:** regen `web/lib/api/openapi.ts` after schema changes (`CONTRIBUTING.md`).
9. **Henna version lock:** `docs/index.md` + `BETA_DOWNLOAD.md` must match `apps/desktop/package.json`; gate via `verify_henna_docs.ps1` on push.

---

## 10. Git, branches, and parallel agents

- **Base branch:** `master`
- **Branch patterns:** `feat/`, `fix/`, `ops/`, `chore/` — see `AGENT_COORDINATION.md`
- **Never use** `C:\Users\locat\Projects\streamclip` — hollow skeleton, no `.git`
- **Parallel Cursor chats:** acquire `docs/.agent-lock.json` before editing protected paths (`SESSION_STATE.md`, `MASTER_TODO.md`, `AGENTS.md`, migrations, desktop version files)
- **Compaction:** update `docs/SESSION_STATE.md` (≤60 lines) before long threads summarize
- **Durable prefs:** `AGENTS.md` (≤12 bullets per section)

Cursor skill for day-one commands: `.cursor/skills/streamclip-development/SKILL.md`

---

## 11. Known limitations (tell testers the truth)

From `docs/BETA_KNOWN_ISSUES.md`:

- TikTok: inbox/drafts only; some networks IP-block yt-dlp — upload file instead
- Instagram: not supported
- Twitch: need VOD URL or upload; channel pages not downloadable
- SmartScreen: unsigned until EV cert — More info → Run anyway
- macOS: unsigned DMG — right-click Open
- Virality **HEURISTIC** badge when Ollama is down — clips still rank locally
- Scheduled publish: fires only while desktop app is open
- CPU desktop: slow vs GPU — use short sources for feedback loops

---

## 12. Development plan (ordered)

This is the **pass-off development plan** — what to do next, in priority order. Sync ticks to `MASTER_TODO.md` when items close.

### Track A — Desktop beta exit (PRIMARY)

1. **Operator:** Run true clean-VM checklist (`CLEAN_DESKTOP_VM_VERIFY.md`) — not proxy wipe alone.
2. **Operator:** Fill cohort metrics in `DESKTOP_COHORT_EXIT.md` (install→first-clip, crash-free).
3. **Ops:** EV Authenticode cert purchase + first signed release (`DESKTOP_SIGNING.md`, `publish_desktop_release.ps1 -RequireSigned`).
4. **Ops:** macOS notarization path when Apple Developer creds land (`MACOS_INSTALLER.md`).
5. **Eng:** On any desktop bug — add F-row + guard test; never fix only in Docker.

### Track B — Contributor / Pro stack (parallel, not launch-blocking)

1. Maintain **≥95% line coverage** on `backend`+`core` (`verify_coverage.ps1`).
2. Ratchet hot-path branches toward **≥85% enforced** (`verify_branch_coverage.ps1`).
3. Keep Playwright E2E green in CI (`E2E_RUN=1`, `verify_stack.ps1 -RunE2E`).
4. Phase 0 Docker exit evidence in `BETA_COHORT_EXIT.md` for Pro/self-host SKU.

### Track C — Explicitly deferred post-launch (FS-3 scope lock)

Do **not** open until desktop beta exits (`MASTER_TODO.md` FS-3):

- Speaker diarization, Instagram Reels, TikTok direct-post
- Large refactors: presign helper consolidation, OAuth adapter base, OpenAPI-only client types
- Live stream / OBS integration

### Track D — Documentation hygiene

1. Keep this pass-off and Confluence in sync after each beta.N release.
2. Run **streamclip-gap-analysis** skill before major doc edits.
3. Update `SESSION_STATE.md` at phase boundaries.

---

## 13. Key commands cheat sheet

| Intent | Command |
|--------|---------|
| Stack smoke | `.\scripts\verify_stack.ps1` |
| Coverage gate | `.\scripts\verify_coverage.ps1` |
| Desktop aggregate | `.\scripts\verify_desktop.ps1` |
| Pre-ship desktop | `.\scripts\verify_desktop_release.ps1` |
| Publish installer | `.\scripts\publish_desktop_release.ps1` |
| Henna/docs gate | `.\scripts\verify_henna_docs.ps1` |
| Install git hooks | `.\scripts\install_git_hooks.ps1` |
| Sidecar only | `python -m desktop_sidecar` |
| Frontend build | `cd web && npm run build` |
| Targeted tests | `pytest tests/test_config.py -q` |

---

## 14. Where to read next

| Question | Doc |
|----------|-----|
| Full system design | `docs/TECHNICAL_DESIGN.md` |
| Desktop packaging ADR | `docs/ADR-001-desktop-packaging.md` |
| Release checklist | `docs/BETA_GO_LIVE.md` |
| All remaining work | `docs/MASTER_TODO.md` |
| Doc/code drift audit | `docs/GAP_ANALYSIS.md` |
| Publish / OAuth ops | `docs/distribution-runbook.md` |
| Perf budgets | `docs/PERFORMANCE.md` |
| Confluence setup | `docs/CONFLUENCE.md` |
| Rolling session truth | `docs/SESSION_STATE.md` |

---

## 15. Handoff checklist (for the person leaving)

Before you rotate off the project, confirm:

- [ ] `docs/SESSION_STATE.md` reflects current branch, blockers, next steps
- [ ] This pass-off *Current build* matches `apps/desktop/package.json`
- [ ] Open gates in §7 are still accurate (no accidental greens)
- [ ] Confluence page updated from this file (if MCP connected)
- [ ] Any in-flight lock released in `docs/.agent-lock.json`
- [ ] On-call / operator placeholders filled in `BETA_ON_CALL.md` if invites active

---

*Questions the doc does not answer should land in GitHub Issues or the engineering Confluence space — then get pulled back into git on the next pass-off sync.*
