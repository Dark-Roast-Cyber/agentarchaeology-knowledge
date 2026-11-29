---
title: "Locate Agent Records Before Collection"
description: "Find where an agent may have stored records, without opening them or collecting more than the case needs."
category: "checklist"
status: "published"
sourceType: "original"
tags: ["checklist", "session-stores", "preservation", "triage"]
---

Use this before you copy or open anything. It finds candidate locations. It does not show that a tool was installed, ran, or wrote readable records.

## Scope

- Write down the host, accounts, project, and time window you are authorized to examine.
- List the agent tools that might have been used. Start with the user, the workspace, IDE extensions, and shell history.

## Find Candidates

- Check each tool's default home, config, and data directories. Linux, macOS, and Windows differ. The [tool locations catalog](https://agentarchaeology.ai/field-guide/agent-traces/#tool-locations) lists defaults for many tools.
- Check environment overrides such as `*_HOME`, `*_CONFIG_DIR`, and `XDG_*`. Record which ones were set.
- Check project folders for hidden or log directories the tool creates.
- For an IDE extension, check that editor's global storage.

## Check Without Opening

- Use listings and file metadata first: existence, type, size, and modification time.
- Treat each match as an indicator. A folder can be empty, stale, shared, or a cache.
- Record each outcome separately: found, absent, wrong type, permission denied, unreadable, or not checked. Only "checked and absent" supports absence, and only for that location.

## Preserve

- Hash candidate files before opening them. Copy them to controlled storage if the case needs them.
- Copy SQLite databases with their `-wal` and `-shm` files. See [Session Stores](https://agentarchaeology.ai/knowledge/field-notes/session-stores/).
- Record each path, hash, tool version, and collection time.
- Keep raw copies out of shared notes and tickets.

## What This Cannot Prove

- That the tool was installed, executed, or used.
- That its current store format is one your parser or reviewer supports.
- That a file was not rewritten, compacted, or synced after the window you care about.

## Traps

- Tools rename or move stores between versions. A missing default may mean a relocation.
- Sync, backup, and cloud-storage tools create copies that look like separate sessions.
- A symlink can point outside the scope you checked. Record the link; follow it only if the case requires it.

## Provenance

Written from general filesystem and evidence-handling practice, not from one tool's documentation. Confirm tool-specific paths against that tool's current release notes or a test install before relying on them.
