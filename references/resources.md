---
title: "Resources"
description: "Primary sources for preserving and interpreting evidence from AI agents."
category: "reference"
status: "published"
sourceType: "upstream-docs"
tags: ["references", "standards", "preservation"]
---

Use primary sources for claims about protocols, storage, and evidence handling.

## Evidence Handling

- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227). Order of volatility and collection principles.
- [NIST SP 800-86: Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final). Collection, examination, analysis, and reporting.

## Agent Protocols and Telemetry

- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-06-18). How clients discover and call tools on MCP servers.
- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/). Standard span and attribute names for model and agent operations. Check each convention's stability status before relying on it.

## Storage

- [SQLite write-ahead logging](https://www.sqlite.org/wal.html). Why the `-wal` and `-shm` files matter when you copy a database.

## Risks

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/). Common risk categories, including prompt injection and excessive agency.

## On This Site

- [Tool locations](https://agentarchaeology.ai/field-guide/agent-traces/#tool-locations). Default files and directories that may hold agent data, generated from [Telltale](https://github.com/Dark-Roast-Cyber/telltale) discovery code.
- [Locate Agent Records Before Collection](https://agentarchaeology.ai/knowledge/checklists/locate-agent-records/).
