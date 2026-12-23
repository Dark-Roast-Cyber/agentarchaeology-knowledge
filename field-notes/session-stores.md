---
title: "Session Stores"
description: "Where agent harnesses persist sessions, how to copy them without changing them, and what they leave out."
category: "field-note"
status: "published"
sourceType: "original"
tags: ["session-stores", "preservation", "sqlite", "jsonl"]
---

A session store is where an agent harness persists conversation turns, tool calls, tool results, and session metadata. It is usually the richest single record of an agentic event, and it is still a partial one.

## Where Evidence May Appear

- Append-only JSONL files, often one per session or per project.
- SQLite databases holding many sessions.
- Per-session JSON files or directories.
- Editor extension global storage for IDE-based agents.

Defaults differ by tool, version, and platform. Start from the [tool locations catalog](https://agentarchaeology.ai/field-guide/agent-traces/#tool-locations), then check for environment overrides and relocated homes.

## Preserve Safely

- Stop the agent, or record that it was running. An active writer changes the store while you copy it.
- SQLite in WAL mode keeps recent writes in a `-wal` file beside the database. Copy the database, `-wal`, and `-shm` files together. When the last connection closes, SQLite checkpoints the WAL into the database and removes it ([SQLite WAL](https://www.sqlite.org/wal.html)). Opening the original with a query tool can therefore change it.
- For JSONL, record size and hash at collection. A truncated final line is normal for a file that was being written.
- Record the tool version. Store formats change between releases.
- Collect early. Some harnesses delete old sessions on a timer; Claude Code removes transcripts after 30 days by default ([Claude Code data on disk](https://code.claude.com/docs/en/claude-directory)).

## What To Inspect

- Session and parent IDs. Subagents and resumed sessions often live in separate records.
- Timestamps and their time zone.
- Tool call IDs, to pair each request with its result.
- Records that mark context compaction or summarization.

## What This Can Prove

- The harness recorded these turns, calls, and results.
- Their order and timestamps, as the harness wrote them.

## What This Cannot Prove Alone

- What the model provider actually received. Harnesses can add, trim, or summarize context before sending it.
- That nothing was deleted. Users and tools can remove sessions, and compaction can replace earlier turns with a summary.
- That a recorded tool call had the side effect it describes. See [Tool Calls](https://agentarchaeology.ai/knowledge/field-notes/tool-calls/).

## Traps

- Sync, backup, and cloud folders create copies that look like separate sessions.
- One user can have several stores for the same tool: CLI, IDE extension, and container.
- A parser that reads one version's format may silently skip fields from another.

## Provenance

Original guidance from general evidence handling and documented SQLite behavior. Confirm tool-specific formats against a test install of the version in scope.
