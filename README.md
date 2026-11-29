# Agent Archaeology Knowledge Base

This repository is the public Markdown knowledge base for AgentArchaeology.ai.

It is intended for practitioner-editable notes about Agent Archaeology and Agentic Forensics: preserving evidence, understanding traces, documenting tool use, explaining trust boundaries, and sharing safe investigation patterns.

The website consumes approved Markdown from this repository and publishes it under the AgentArchaeology.ai knowledge section.

## What To Add

- Field notes from safe, source-backed observations
- Glossary entries for agentic investigation vocabulary
- Tool-surface notes for editors, CLIs, MCP servers, browsers, APIs, and automation systems
- Checklists for preservation, triage, reporting, and validation
- Synthetic examples that do not expose secrets, customer data, or private logs

## What Not To Add

- Real secrets, tokens, private logs, customer data, or workstation-specific session dumps
- Unsupported detection or security coverage claims
- Vendor source code copied into this repository
- Telltale-specific behavior unless it is checked against upstream Telltale documentation first
- Broad marketing language or speculative claims presented as fact

## Directory Layout

```txt
field-notes/       Practical investigation guidance
glossary/          Vocabulary and short explainers
tool-surfaces/     Notes about places agents can act or leave evidence
checklists/        Repeatable investigation and preservation checklists
references/        Primary sources and longer reference notes
templates/         Copyable starter files for contributors
```

## Frontmatter

Each published content file should start with frontmatter:

```yaml
---
title: "Evidence Basics"
description: "How to preserve and handle agentic evidence without overclaiming what it proves."
category: "field-note"
status: "published"
sourceType: "original"
tags: ["evidence", "preservation"]
---
```

Use `status: "draft"` for work that should be reviewed carefully before publication. The site shows drafts with a draft badge.

Link to other entries with full `https://agentarchaeology.ai/knowledge/...` URLs so links work both on GitHub and on the site.

Files under `templates/` are not published.
