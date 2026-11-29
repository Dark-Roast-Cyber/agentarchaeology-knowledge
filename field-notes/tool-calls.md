---
title: "Tool Calls"
description: "Separate what an agent asked for, what the harness reported, and what actually changed."
category: "field-note"
status: "published"
sourceType: "original"
tags: ["tool-calls", "timeline", "side-effects"]
---

A tool call leaves up to three kinds of evidence. Keep them separate:

1. **Request:** the tool name and arguments the agent produced.
2. **Result:** the output, error, or denial the harness returned to the agent.
3. **Side effect:** what changed in a file, repository, shell, or remote system.

The session store usually holds the first two. Only the affected system can confirm the third.

## What To Inspect

- Pair each request with its result by call ID. A request without a result may have been interrupted, denied, still running, or lost.
- Record the approval path: approved by a person, allowed by a policy, or denied. A missing approval record does not show that the call was auto-approved.
- Compare the recorded result with the original output. Harnesses may truncate or summarize long output before storing it.
- For shell commands, the record shows the requested command line. Expansion, aliases, and child processes happen later and may not be recorded.

## Confirm Side Effects Elsewhere

- Files: content, hashes, and modification times. For repositories, check `git status`, diffs, and reflog.
- Remote systems: API, SaaS, identity, and cloud audit logs.
- Network: proxy, DNS, or egress logs for requested URLs.

## What This Can Prove

- The agent requested a specific action with specific arguments.
- The harness returned a specific result to the agent.

## What This Cannot Prove Alone

- That the action ran as recorded, or ran only once.
- That a reported success had the intended effect.
- That no other process made the same change.

## Provenance

Original guidance. Field names, ID formats, and approval records differ by harness; check them against the version in scope.
