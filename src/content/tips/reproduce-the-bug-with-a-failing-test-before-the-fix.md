---
title: "Make your coding agent write the failing test before the fix"
description: "For bug fixes, ask the agent to reproduce the bug with a test, confirm it fails for the right reason, and only then fix the code without touching the test. Red/green gives the agent a finish line it can't fake."
pubDate: 2026-12-09T09:00:00+07:00
tags: ["agents", "prompting", "testing", "claude-code", "codex"]
difficulty: beginner
author:
  name: Mazzden
sources:
  - handle: "anisvahora786"
    platform: x
    url: "https://x.com/anisvahora786/status/2129833286474276886"
    note: "Anis Vahora, red/green bug-fix workflow for Claude Code and Codex, with an AGENTS.md snippet"
  - handle: "Simon Willison"
    platform: web
    url: "https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/"
    note: "Agentic Engineering Patterns: Red/green TDD"
---

## The problem

You tell the agent "the API returns 200 when it should return 403, fix it." It edits the authorization code, says "Fixed!", and nothing ever showed the bug existed or that it's gone. Sometimes it fixes a nearby problem instead. Sometimes it "fixes" a test by loosening the assertion.

## The tip

For bug fixes, make the **first** artifact a failing test, not a patch. This is classic red/green TDD, and it suits agents well because it gives them a concrete, checkable target.

Three details make it work:

1. **Confirm it fails for the expected reason.** A test that fails because of a typo or a missing import proves nothing. Have the agent quote the failure message.
2. **Lock the test.** Once it's red, the agent fixes the implementation and doesn't edit the test or weaken existing assertions. That closes the "make the test pass by changing the test" shortcut.
3. **Put it in your rules file** so you don't have to type it every session. Anis Vahora's version is a short "Bug-fixing workflow" section in AGENTS.md or CLAUDE.md.

## Example

```markdown
## Bug-fixing workflow
1. Reproduce the reported bug with a regression test.
2. Run it and confirm it fails for the expected reason (quote the failure).
3. Implement the smallest fix. Do not edit the new test or weaken existing assertions.
4. Run the regression test plus the related suite.
5. Report: files changed, test output, anything you could not verify.
```

Per task, it can be as short as:

```text
GET /api/admin/users returns 200 for a non-admin token; it should be 403.
Reproduce with a test, confirm it fails for that reason, then fix without changing the test.
```

Simon Willison makes the same point in his Agentic Engineering Patterns guide: "use red/green TDD" is a short prompt that reliably gets better results from coding agents.

## When NOT to use it

Skip it for bugs that are hard to capture in a fast automated test, like visual glitches, flaky timing or infra misconfiguration. For those, give the agent a different check it can run, such as a script, a curl call or a browser check.
