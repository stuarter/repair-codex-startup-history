---
name: repair-codex-startup-history
description: Use when Codex history disappears after fixing the new-chat initial loading delay or backfill rule, and Codex needs to keep the current provider while completing both the slow-startup repair and historical-session recovery.
---

# Repair Codex Startup And History

## Overview

Complete the paired repair that follows a new-chat initial loading fix: remove the slow-startup/backfill residue and restore historical-session visibility without switching away from the current provider. Treat both as local metadata repairs: preserve conversation content, avoid auth changes, and prove state before and after every write.

The slow startup is usually caused first by the network/provider path: different providers, accelerators, proxies, or forwarding services can make connection setup, API handshakes, DNS resolution, timeout retries, or model initialization slow. Local catalog issues are the follow-on repair surface: `backfill_state` may remain incomplete, or the preferred and legacy state databases may disagree about thread metadata.

## Core Rules

- Keep the current provider unless the user explicitly asks to switch. The target provider is the root `model_provider` in `~/.codex/config.toml`; if absent, treat `openai` as the implicit default.
- Do not edit `auth.json`, login state, message content, or encrypted payloads.
- Back up every database or JSONL file before writing it.
- Prefer `codex-provider-sync` for the standard sync path, then manually check edge cases it may not cover.
- Verify both known state DB locations: `~/.codex/sqlite/state_5.sqlite` and legacy `~/.codex/state_5.sqlite`.
- Use this skill for the combined case only: the new-chat initial loading rule was fixed or adjusted, and historical sessions then disappeared or became inconsistent.
- Treat network/provider/accelerator latency as the root cause of the original slow new-chat loading. Treat local catalog/backfill state and history disappearance as the follow-on repair target; verify the thread catalog before touching `backfill_state`.
- If `encrypted_content` exists from a different provider/account, only promise list visibility. Continuing or compacting old chats can still fail with `invalid_encrypted_content`.

## Workflow

1. Identify the current provider and available tool:

```bash
rg -n '^\s*model_provider\s*=' ~/.codex/config.toml
node -v
npm view git+https://github.com/Dailin521/codex-provider-sync.git name version bin --json
```

If the repo is not already local, inspect it in `/tmp`:

```bash
rm -rf /tmp/codex-provider-sync
git clone --depth 1 https://github.com/Dailin521/codex-provider-sync.git /tmp/codex-provider-sync
sed -n '1,220p' /tmp/codex-provider-sync/README.md
```

2. Run a read-only status check:

```bash
node /tmp/codex-provider-sync/src/cli.js status --codex-home ~/.codex
```

Record:

- current provider
- rollout provider counts
- SQLite provider counts
- project visibility for the affected `cwd`
- encrypted content warning, if any

3. Run the standard sync to the current provider:

```bash
node /tmp/codex-provider-sync/src/cli.js sync --codex-home ~/.codex --keep 8
```

This should create a backup under `~/.codex/backups_state/provider-sync/` and update rollout files, the preferred SQLite DB, and workspace-root cache.

4. Check for dual database drift. This is the common miss: Codex may have both the preferred DB and a legacy root DB.

```bash
sqlite3 ~/.codex/sqlite/state_5.sqlite "PRAGMA integrity_check; SELECT model_provider, archived, COUNT(*) FROM threads GROUP BY model_provider, archived;"
sqlite3 ~/.codex/state_5.sqlite "PRAGMA integrity_check; SELECT model_provider, archived, COUNT(*) FROM threads GROUP BY model_provider, archived;"
```

If either DB contains rows not matching the current provider, back it up and update only `threads.model_provider`:

```bash
backup_dir="$HOME/.codex/backups_state/provider-sync-manual-legacy-root/$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$backup_dir"
cp -p "$HOME/.codex/state_5.sqlite" "$backup_dir/state_5.sqlite.before-provider-sync"
cp -p "$HOME/.codex/state_5.sqlite-wal" "$backup_dir/state_5.sqlite-wal.before-provider-sync" 2>/dev/null || true
cp -p "$HOME/.codex/state_5.sqlite-shm" "$backup_dir/state_5.sqlite-shm.before-provider-sync" 2>/dev/null || true
sqlite3 "$HOME/.codex/state_5.sqlite" "PRAGMA busy_timeout=10000; BEGIN IMMEDIATE; UPDATE threads SET model_provider='CURRENT_PROVIDER' WHERE COALESCE(model_provider,'') <> 'CURRENT_PROVIDER'; COMMIT;"
```

Replace `CURRENT_PROVIDER` with the detected provider, such as `openai_http`.

5. Repair interaction visibility when rollout files prove there are user messages. A thread with `has_user_event = 0` can remain hidden even after provider sync.

Use the rollout JSONL files as evidence. For each thread whose rollout contains a user message, set `has_user_event = 1` in the DB. Keep this scoped to rows that already exist; do not invent thread rows from filenames alone.

6. Merge missing legacy rows into the preferred DB if needed. First compare IDs:

```bash
sqlite3 ~/.codex/sqlite/state_5.sqlite "ATTACH DATABASE '$HOME/.codex/state_5.sqlite' AS legacy; SELECT l.id, l.title, l.cwd, l.model_provider, l.has_user_event FROM legacy.threads l LEFT JOIN main.threads m ON m.id = l.id WHERE m.id IS NULL ORDER BY l.updated_at DESC; DETACH DATABASE legacy;"
```

If rows are missing, back up `~/.codex/sqlite/state_5.sqlite`, inspect `PRAGMA table_info(threads)` for both DBs, and insert only shared columns explicitly. Do not use `INSERT SELECT *`; Codex versions may have different columns such as `recency_at`.

7. Remove the "new chat loads for 60+ seconds" follow-on issue when it appears. This is usually Codex repeatedly rebuilding or backfilling its local thread catalog after provider/history repair.

Only do this after provider counts, missing-row checks, and `PRAGMA integrity_check` are clean. First inspect the catalog backfill marker in both DBs:

```bash
sqlite3 ~/.codex/sqlite/state_5.sqlite "SELECT * FROM backfill_state;"
sqlite3 ~/.codex/state_5.sqlite "SELECT * FROM backfill_state;"
```

If either DB has no row or a non-`complete` status even though the thread catalog has already been verified, back up that DB and mark the backfill complete:

```bash
backup_dir="$HOME/.codex/backups_state/provider-sync-manual-backfill/$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$backup_dir"
cp -p "$HOME/.codex/sqlite/state_5.sqlite" "$backup_dir/state_5.sqlite.before-backfill-complete"
cp -p "$HOME/.codex/sqlite/state_5.sqlite-wal" "$backup_dir/state_5.sqlite-wal.before-backfill-complete" 2>/dev/null || true
cp -p "$HOME/.codex/sqlite/state_5.sqlite-shm" "$backup_dir/state_5.sqlite-shm.before-backfill-complete" 2>/dev/null || true
sqlite3 "$HOME/.codex/sqlite/state_5.sqlite" "PRAGMA busy_timeout=10000; INSERT INTO backfill_state (id, status, last_watermark, last_success_at, updated_at) VALUES (1, 'complete', NULL, strftime('%s','now'), strftime('%s','now')) ON CONFLICT(id) DO UPDATE SET status='complete', last_watermark=NULL, last_success_at=strftime('%s','now'), updated_at=strftime('%s','now');"
```

Repeat for `~/.codex/state_5.sqlite` if that legacy DB exists and its marker is not complete. Do not mark backfill complete while thread rows are still missing or provider counts are still wrong; that can hide an unfinished repair.

8. Verify final state:

```bash
node /tmp/codex-provider-sync/src/cli.js status --codex-home ~/.codex
sqlite3 ~/.codex/sqlite/state_5.sqlite "PRAGMA integrity_check; SELECT COUNT(*) FROM threads; SELECT model_provider, archived, COUNT(*) FROM threads GROUP BY model_provider, archived;"
sqlite3 ~/.codex/state_5.sqlite "PRAGMA integrity_check; SELECT COUNT(*) FROM threads; SELECT model_provider, archived, COUNT(*) FROM threads GROUP BY model_provider, archived;"
sqlite3 ~/.codex/sqlite/state_5.sqlite "SELECT * FROM backfill_state;"
sqlite3 ~/.codex/state_5.sqlite "SELECT * FROM backfill_state;"
```

For the affected project, confirm `interactive > 0`, `first page > 0` when applicable, exact `cwd` matches, and provider counts use the current provider.

## Final Response

Report concise evidence:

- current provider
- updated locations and row/file counts
- affected project visibility
- backup paths
- any encrypted-content limitation
- whether slow new-chat loading was caused by an incomplete backfill marker and whether it was marked complete
- whether a Desktop refresh/restart is merely a UI-cache step rather than a required data repair
