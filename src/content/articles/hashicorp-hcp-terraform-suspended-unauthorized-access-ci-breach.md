---
title: "HashiCorp Suspends HCP Terraform After Unauthorized Access, Days After Bots Stole Secrets From Its CI"
subtitle: "HCP Terraform has been offline since December 9 with no restoration date. HashiCorp says a small subset of customers was impacted and self-managed Vault and Terraform are not. The earlier CI incident saw two HashiCorp bot accounts push secret-stealing workflows to 12 repositories."
pubDate: 2026-12-14
category: "security"
tags: ["HashiCorp", "HCP Terraform", "Terraform", "Vault", "Supply Chain", "CI/CD", "GitHub Actions", "Incident", "IBM"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: false
coverImage: "/images/covers/hashicorp-hcp-terraform-suspended-unauthorized-access-ci-breach.webp"
coverAlt: "Illustration of terraced garden plots seen from above, neat rows of beds stepping down a hillside, with one plot roped off and its small wooden gate standing open"
coverCaption: "Illustration by TechPulse Editorial · One plot is roped off, and its gate was already open."
tldr:
  - "HashiCorp (an IBM company) found unauthorized access inside HCP Terraform (formerly Terraform Cloud) and suspended the service on December 9, 2026. As of its December 11 update the service is still suspended, with no restoration date."
  - "On December 11 HashiCorp said a small subset of customers was impacted and has been notified directly. It hasn't named the attacker, said how they got in, or said what data (state, variables, tokens) was accessed."
  - "This came two days after HashiCorp disclosed malicious activity in its CI systems (spotted December 5). Aikido Security tied that to two HashiCorp bot accounts that pushed secret-stealing GitHub Actions workflows to 12 repos, including Vault, Packer and the AWS, Azure, Google and HCP Terraform providers."
  - "HashiCorp says self-managed Vault, Terraform, Packer, Boundary, Consul and Nomad are not affected. It verified its releases and HashiCorp-maintained providers, and found no evidence its Signore1 signing key was exfiltrated. It hasn't said whether the two incidents are linked."
  - "HashiCorp's advice: review logs against its indicators, pin providers with .terraform.lock.hcl, use only official channels and pause automated upgrades. HCP Terraform users should also review state for secrets and plan to rotate credentials."
sources:
  - label: "HashiCorp — HCSEC-2026-64: Security Update Regarding HashiCorp CI Systems (updated December 11, 2026)"
    url: "https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844"
  - label: "HashiCorp Services Status — Unauthorized access within the HCP Terraform environment"
    url: "https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W"
  - label: "Help Net Security — HCP Terraform breached, HashiCorp suspends service to contain intrusion"
    url: "https://www.helpnetsecurity.com/2026/12/10/hashicorp-hcp-terraform-breach-service-suspended/"
  - label: "Aikido Security — Stolen HashiCorp release keys put Terraform and Vault users at risk"
    url: "https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk"
  - label: "StepSecurity — Seven Payloads in 80 Minutes: How the HashiCorp CI attacker adapted"
    url: "https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline"
  - label: "Daily CISO — Briefing, December 13, 2026"
    url: "https://www.dailyciso.com/briefing/2026-12-13"
---

If your Terraform runs live in **HCP Terraform**, they haven't run since Wednesday. HashiCorp suspended the service on **December 9** after finding unauthorized access inside it, and as of its last update on December 11 there is still no date for bringing it back. Neither plans nor applies run, and state can't be read from the hosted service until it returns.

## Timeline

| Date (UTC) | Event |
| --- | --- |
| Dec 5 | HashiCorp identifies malicious activity in its CI systems. Two HashiCorp bot accounts push secret-stealing branches to 12 repositories the same day. |
| Dec 7, 18:51 | HashiCorp opens bulletin **HCSEC-2026-64**, restricts new releases and publishes indicators. Aikido Security publishes its analysis. |
| Dec 8, 21:49 | Update: no evidence the **Signore1** signing key was compromised or exfiltrated, and no unauthorized successful release signing between Dec 4 and 8. Vault binaries pass integrity checks. |
| Dec 9, 16:13 | HashiCorp reports **unauthorized access inside HCP Terraform** and suspends the service. The status page also lists HCP Waypoint as affected. |
| Dec 11, 18:25 | "A small subset of customers have been impacted" and were notified directly. The service stays suspended for "security hardening activities in preparation for service restoration." |

## What HashiCorp has and hasn't said

**Confirmed:** self-managed and on-prem **Vault, Terraform, Packer, Boundary, Consul and Nomad** are out of scope. Releases on releases.hashicorp.com and IBM Passport Advantage have been verified as authentic, and HashiCorp-maintained Terraform providers (including AWS, Azure and GCP) and Vault plugins passed integrity checks. Third-party and community providers don't use HashiCorp's CI or signing and are out of scope.

**Not said:** who the attacker is, how they got into HCP Terraform, when the access began, how many customers are in the "small subset", and whether **Terraform state, workspace variables or tokens** were read. HashiCorp also hasn't said whether the HCP Terraform access is connected to the CI incident, even though both are in the same bulletin. Treat them as separate until it does.

## The CI incident behind it

According to [Aikido Security](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk), two HashiCorp bot accounts, `hc-github-team-secure-vault-core` and `hashibot-web`, pushed branches with GitHub Actions workflows and Go tests that steal CI secrets and cloud identity tokens to **12 repositories**, including Vault, Packer, dev-portal and the AWS, Google, Azure and HCP Terraform providers. Aikido says credentials left CI in at least six of them. They appear to include production and staging release keys, the Signore signing-service credentials, an Artifactory token, a Terraform Registry sync token, GitHub tokens and a **Vercel token for the developer site**, which could be used to change download links. "Those credentials are what an actor needs to build, sign and publish a release," Aikido's Oliver Smith wrote.

StepSecurity rebuilt the attack from GitHub's public event data. The attacker changed technique six times in about 80 minutes, ran an "echo hello" canary to check that workflows ran without approval, and moved to payloads with no network calls once runs were held. One workflow referenced a branch in the private `vault-enterprise` repo with `secrets: inherit`. Neither firm found malicious code in any release, default or release branch, or production developer-site deploy. As Aikido puts it, the risk is the **next** release, until HashiCorp confirms the credentials are rotated.

## What to do

HashiCorp's own precautions, unchanged since December 7:

- **Review activity logs** against the published indicators: `154.192.25[.]245`, `32.197.127[.]15`, `84.75.40[.]249`, `euploading[.]com`, `app.lhr[.]life`.
- **Pin providers** with the dependency lock file, and get them only from the Terraform Registry and official channels.
- **Pause automated upgrades** of Terraform, providers and other HashiCorp software.

```sh
# Commit the lock file and refuse to silently change it in CI
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
git add .terraform.lock.hcl
terraform init -lockfile=readonly
```

For HCP Terraform customers, a few more steps make sense even without a direct notice from HashiCorp:

- **Assume workspace secrets could be exposed.** Terraform state and variables often hold database passwords, cloud keys and private keys in plain text. Make a rotation plan now, and start with long-lived cloud credentials and anything HCP Terraform used to reach your providers.
- **List what HCP Terraform could reach**: cloud credentials, OIDC trust relationships, VCS connections and team or API tokens. Plan to reissue them when the service comes back.
- **Watch the account owners' inboxes and spam folders** for HashiCorp's notification, along with the status page and HCSEC-2026-64.

The lock-file advice protects you against a tampered **provider** release. It doesn't cover remote modules, and it does nothing about secrets already stored in a hosted service. That's why rotation planning matters more than usual this time.
