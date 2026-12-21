---
title: "Serve shared SKILL.md playbooks from an MCP server instead of copying files to every laptop"
description: "Anthropic made MCP server skills generally available in Claude Code on December 18, 2026. Centralizing SKILL.md files on one MCP server eliminates drift across developer machines and lets you lock production skills behind permission rules."
pubDate: 2026-12-21T09:45:00+07:00
tags: ["mcp", "claude-code", "skills", "agent-orchestration", "team-workflows"]
difficulty: intermediate
author:
  name: Mazzden
sources:
  - handle: "shirahareads"
    platform: x
    url: "https://x.com/shirahareads/status/2134286954401325267"
    note: "Highlight on Claude Code MCP server skills GA replacing manual SKILL.md copies across team laptops"
  - handle: "Anthropic"
    platform: web
    url: "https://claude.com/changelog/skills-from-mcp-servers-are-generally-available"
    note: "Official Dec 18, 2026 GA changelog for skills delivered by MCP servers"
  - handle: "Claude Docs"
    platform: web
    url: "https://claude.com/docs/connectors/building/skills"
    note: "MCP Skills extension capability declaration and setup guide"
---

## The problem

Most engineering teams distribute agent playbooks by pasting `SKILL.md` files into dotfiles or asking every developer to pull a shared repo into `~/.claude/skills/`. Within a month, half the team is running stale deployment or migration instructions, and nobody can revoke a risky playbook globally when an internal API changes.

As @shirahareads noted after Anthropic's December 18 GA release: *"one server now hands the same skills to every session, and one permission rule keeps them off prod."*

## The tip

With **MCP server skills now generally available** in Claude Code (v2.1.331+ for local/custom servers, v2.1.347+ for claude.ai connectors), move team-wide `SKILL.md` playbooks onto your internal MCP server using the `io.modelcontextprotocol/skills` extension. Every connected session automatically receives the current version alongside the server's tools—no manual syncing, and you can gate sensitive skills behind organization or session permission rules.

Advertise the extension in your MCP server's `server/discover` response (or use `@modelcontextprotocol/server` 2.5.0+):

```json
{
  "supportedVersions": ["2026-07-28"],
  "capabilities": {
    "resources": {},
    "extensions": {
      "io.modelcontextprotocol/skills": {}
    }
  }
}
```

Keep any underlying tool in `tools/list` as well so older clients or sessions without skills enabled still work gracefully.

## When NOT to use it

Skip MCP-hosted skills for personal scratchpad workflows or repo-specific conventions that belong versioned alongside code in git (`AGENTS.md` / `.claude/skills/`), or if your team runs in a compliance-restricted Claude workspace (such as HIPAA) where remote MCP skill loading is disabled.
