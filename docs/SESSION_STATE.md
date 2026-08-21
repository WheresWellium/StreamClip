# Session state (compaction anchor)

**Purpose:** Single source of truth when conversation is summarized. Keep ≤60 lines.
**Last updated:** 2026-08-21 (Confluence MCP + dev pass-off docs)

## Active chats

| Branch | Task | Lock id | Paths / notes |
|--------|------|---------|----------------|
| `cursor/confluence-dev-passoff-844a` | Confluence + dev pass-off | — | `.cursor/mcp.json`, `docs/DEV_PASSOFF.md`, `docs/CONFLUENCE.md` |

## Shipped

- **1.0.0-beta.27** Latest — Win Setup + Mac arm64 (Twitch/upload honesty + React #185 + Client-ID)

## Clean-install proxy (2026-08-04)

Evidence: [`docs/evidence/clean-install-proxy-beta27.md`](evidence/clean-install-proxy-beta27.md)  
Wipe+silent install beta.27 → upload done/1 + Twitch clip done/1 + tester VOD download started (Client-ID). **Not** a Hyper-V snapshot.

## Still operator-gated

True clean-VM UI sign-off ☐ · EV / notarization ☐ · cohort numbers ☐

## Download

Windows → https://github.com/WheresWellium/StreamClip/releases/latest/download/qClip-Setup-win-x64.exe  
Mac (arm64) → https://github.com/WheresWellium/StreamClip/releases/latest/download/qClip-mac-arm64.dmg  
Henna → https://streamclip-henna.vercel.app/
