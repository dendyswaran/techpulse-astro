---
title: "npm Sets the Date: Bypass-2FA Tokens Lose Direct Publishing on February 28, 2027"
subtitle: "GitHub says npm will automatically expire every granular access token that can publish without 2FA. CI pipelines that run npm publish with a stored NPM_TOKEN have about ten weeks to move to trusted publishing (OIDC) or staged publishing with a human approval."
pubDate: 2026-12-16
category: "tech-update"
tags: ["npm", "GitHub", "Supply Chain", "CI/CD", "GitHub Actions", "OIDC", "Trusted Publishing", "2FA", "Node.js"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/npm-bypass-2fa-tokens-direct-publishing-ends-feb-28-2027-trusted-publishing.webp"
coverAlt: "Illustration of a post office counter with a row of old brass keys hung on hooks, one hook already empty, and a small stamped approval card waiting on the counter beside a parcel"
coverCaption: "Illustration by TechPulse Editorial · The spare keys come off the hook; parcels now need a stamp."
tldr:
  - "In a December 14, 2026 changelog post, GitHub said npm is targeting February 28, 2027 to end direct publishing with granular access tokens (GATs) that bypass two-factor authentication. On that date npm will automatically expire all bypass-2FA GATs with direct-publishing access."
  - "Two replacements: trusted publishing, where CI proves its identity with a short-lived OIDC token and no secret is stored, or a bypass-2FA token used for staged publishing, where a maintainer approves each release with 2FA. Publishing from your own machine with 2FA is not affected."
  - "Trusted publishing needs npm CLI 11.5.1+ and Node 22.14.0+ and works on GitHub-hosted runners, GitLab.com shared runners and CircleCI cloud. Self-hosted runners are not supported yet, so those pipelines need staged publishing (npm CLI 11.15.0+)."
  - "Gotchas: a new trusted publisher must complete its first publish within 2 days or it expires, and trusted publishers created after September 3, 2026 allow only npm stage publish unless you also tick direct npm publish."
  - "Earlier GitHub posts targeted January 2027; the new post moves the date to the end of February without saying why, and says npm is \"targeting\" it rather than fixing it."
sources:
  - label: "GitHub Changelog — npm to end direct publishing with bypass-2FA tokens (December 14, 2026)"
    url: "https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/"
  - label: "npm Docs — Trusted publishing for npm packages"
    url: "https://docs.npmjs.com/trusted-publishers"
  - label: "npm Docs — Staged publishing for npm packages"
    url: "https://docs.npmjs.com/staged-publishing"
  - label: "audiotale.net — npm ends bypass-2FA token publishing on 28 February 2027: what to do"
    url: "https://audiotale.net/articles/npm-ends-bypass-2fa-token-publishing-on-28-february-2027-what-to-do"
  - label: "ComputingForGeeks — npm Trusted Publishing: Migrate GitHub Actions and GitLab CI"
    url: "https://computingforgeeks.com/npm-trusted-publishing-github-actions-gitlab/"
---

If your release workflow has a line like `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` next to `npm publish`, it now has an end date. GitHub said on **December 14** that npm is targeting **February 28, 2027** to stop direct publishing with granular access tokens that bypass 2FA, and that npm "will automatically expire all bypass-2FA GATs with direct-publishing access" when it happens. Expired means expired: the old token won't keep working in some reduced form.

This is the last big step in a campaign against long-lived publish tokens, which have been behind a steady run of npm supply-chain compromises. A leaked bypass-2FA token can publish a new version of every package it covers with no second factor.

## Who is affected

| Publishing path | After Feb 28, 2027 | Human in the loop |
| --- | --- | --- |
| Bypass-2FA GAT, `npm publish` from CI | **Token expired, publish fails** | None |
| Trusted publishing (OIDC) from CI | Works, no stored secret | None |
| Bypass-2FA GAT with `npm stage publish` | Works, release waits for approval | Maintainer approves with 2FA |
| `npm publish` from a laptop with 2FA | Works | The publisher |
| Read-only tokens for installs | Not targeted | None |

## How we got here

According to GitHub's earlier changelog posts, as summarized by audiotale.net:

- **July 8, 2026:** npm v12 ships with install-time security defaults, and GitHub starts deprecating sensitive uses of bypass-2FA tokens, with direct publishing to end "around January 2027."
- **July 31:** bypass-2FA tokens can no longer manage tokens, maintainers, package access or trusted-publishing settings without an interactive 2FA check.
- **September 18:** stage-only tokens arrive as a migration path.
- **November 30:** batch approval for staged packages, so a monorepo release doesn't need one 2FA prompt per package.
- **December 14:** the date moves to February 28, 2027. GitHub doesn't say why it slipped from January.

## Option 1: trusted publishing (the default answer for CI)

Trusted publishing replaces the stored token with a short-lived OIDC identity. npm accepts a publish only from the exact repository and workflow you register on the package. On GitHub Actions and GitLab CI it also generates provenance attestations automatically.

Requirements from npm's docs: **npm CLI 11.5.1+**, **Node 22.14.0+**, and a supported runner: GitHub-hosted runners, GitLab.com shared runners or CircleCI cloud. Self-hosted runners are "planned for future releases."

On npmjs.com, open the package's settings, add a trusted publisher, and enter the org or user, repository and workflow filename (just `publish.yml`, not the path). Then strip the token from the workflow:

```yaml
# .github/workflows/publish.yml — trimmed from npm's docs
on:
  push:
    tags: ['v*']
permissions:
  id-token: write   # required for OIDC
  contents: read
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '24'
          registry-url: 'https://registry.npmjs.org'
      - run: npm ci
      - run: npm test
      - run: npm publish   # no NODE_AUTH_TOKEN
```

Three things trip people up:

- **The 2-day window.** A new trusted publisher must complete its first successful publish within 2 days, or it expires and must be deleted and recreated. Don't set it up weeks before your next release.
- **Allowed actions.** Trusted publishers created after September 3, 2026 allow `npm stage publish` by default. Tick direct `npm publish` if you want fully automated releases.
- **Leftover tokens.** If `NODE_AUTH_TOKEN` is still in the job's environment, you haven't really migrated. ComputingForGeeks found exactly this in a public release workflow that grants `id-token: write` and still passes the token.

## Option 2: staged publishing (self-hosted runners, or if you want a human gate)

`npm stage publish` uploads the release to a staging area. It goes public only after a maintainer approves it with 2FA, using `npm stage approve <stage-id>` or the Staged Packages tab on npmjs.com, where versions can be approved in batches. This needs **npm CLI 11.15.0+** and a token created as "Read and write (stage only)" or a bypass-2FA GAT used only for staging. One quirk: staging a package that doesn't exist yet publishes a public `0.0.0-stage` placeholder.

npm's docs suggest combining the two for maximum security: a trusted publisher with stage-only permission, so every CI release still needs a human 2FA approval.

## What to do this week

1. **Inventory.** List your npm tokens (`npm token list`) and note which have write access with "Bypass 2FA" on. Search CI secrets and workflows for `NPM_TOKEN`, `NODE_AUTH_TOKEN` and `_authToken` in `.npmrc`.
2. **Upgrade npm on runners** to the 11.x line or later. Distro-packaged npm is often too old for OIDC.
3. **Migrate one package end to end**, then the rest. Publish through the new path well before February.
4. **Lock the door behind you.** Delete the CI secret, revoke the token, and set the package's Publishing access to "Require two-factor authentication and disallow tokens." npm's docs say trusted publishers keep working with that setting.
