---
title: "Core Concepts"
description: "Plain-language definitions for the terms used across Agent Archaeology notes."
category: "glossary"
status: "published"
sourceType: "original"
tags: ["glossary", "foundations"]
---

## Action

A step that affects the world, such as editing a file, running a command, querying an API, sending a message, or invoking an MCP tool.

## Agent Trace

The evidence trail that connects what an agent saw, decided, attempted, and changed. It usually spans several systems: the session store, the workspace, shell history, and downstream audit logs.

## Agentic Event

A bounded sequence where an AI agent receives context, makes choices, uses tools or outputs instructions, and leaves evidence. Bound events by task, session, timeframe, affected asset, or tool surface.

## Candidate Location

A file or directory where a tool may store data by default. A match is an indicator, not proof that the tool was installed, ran, or wrote records.

## Chain of Custody

The record of who collected, held, and transformed evidence, when, and how. It lets someone else check that the evidence was not altered.

## Context

The information available to the agent: prompts, instructions, files, retrieved snippets, memory, tool outputs, and environment state.

## Harness

The program that runs an agent loop around a model: it builds context, calls the model, runs tools, asks for approvals, and writes the session store. Coding CLIs and IDE extensions are harnesses.

## Normalized Record

A derived record that maps fields from different sources into one schema for comparison. It is not the original evidence; keep the source it came from.

## Prompt Injection

Content that tries to change an agent's instructions or behavior, often hidden in files, web pages, or tool results that the agent reads.

## Provenance

The origin and transformation history of evidence. Provenance shows whether a record is original, normalized, redacted, inferred, or derived.

## Redaction

Removing or masking sensitive values while keeping enough structure to investigate. Keep the unredacted original in controlled storage.

## Session

One run of an agent, from first prompt to last turn, as the harness defines it. Resumed sessions and subagents may appear as separate sessions.

## Session Store

Where a harness persists sessions: JSONL files, SQLite databases, or per-session JSON. See [Session Stores](https://agentarchaeology.ai/knowledge/field-notes/session-stores/).

## Tool Call

An agent's request to use a capability, recorded as a tool name and arguments.

## Tool Result

What the harness returned to the agent after a tool call: output, error, or denial. A result is not proof of a side effect.

## Trust Boundary

A point where authority or capability changes: model to tool, tool to filesystem, shell to network, MCP client to MCP server. For each boundary, ask what was allowed, what was attempted, what succeeded, and what record remains.
