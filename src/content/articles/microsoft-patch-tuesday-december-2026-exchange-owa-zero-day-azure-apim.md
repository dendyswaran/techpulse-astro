---
title: "December 2026 Patch Tuesday: A Record Release, an Exploited Azure API Management Flaw, and an Exchange OWA Zero-Day That Still Only Has a Mitigation"
subtitle: "Microsoft's December update is its biggest ever, at 1,327 to 1,541 CVEs depending on who is counting. The two bugs that matter most were already being exploited: CVE-2026-139934 in Azure API Management, and CVE-2026-145693 in Exchange Outlook on the web, which CISA wants mitigated by December 10."
pubDate: 2026-12-09
category: "security"
tags: ["Microsoft", "Patch Tuesday", "Exchange Server", "Azure", "API Management", "Entra ID", "Zero-Day", "CISA KEV", "CVE"]
readingTime: "5 min read"
author:
  name: "Mazzden"
  role: "Editor-in-Chief, TechPulse"
featured: true
cveIds: ["CVE-2026-145693", "CVE-2026-139934", "CVE-2026-135312", "CVE-2026-20961"]
severity: "CRITICAL"
cvss: 9.8
affectedVersions: "Exchange Server Subscription Edition (any update level; Exchange 2016/2019 out of support and permanently vulnerable); Azure API Management Classic (Developer, Basic, Standard, Premium tiers); Windows with Microsoft-account sign-in (Narrator); Microsoft Entra Connect Sync"
patchedVersions: "Azure API Management fixed service-side on November 19, 2026 (credentials still need rotation). Exchange CVE-2026-145693: emergency mitigation via EEMS or EOMT; no security update as of December 8. Other fixes ship in the December 8, 2026 cumulative updates."
coverImage: "/images/covers/microsoft-patch-tuesday-december-2026-exchange-owa-zero-day-azure-apim.webp"
coverAlt: "Soft gouache illustration of a quiet archive hall lined with hundreds of small drawers, a few fitted with tiny brass patches, and an open envelope on a desk trailing a thin thread toward a half-open door"
coverCaption: "Illustration by TechPulse Editorial · Hundreds of drawers patched, one envelope still leaking through the door."
tldr:
  - "Microsoft's December 8 Patch Tuesday is its largest ever. ThreatLocker counts 1,327 Microsoft CVEs (105 Critical), SecurityWeek 1,329, and BleepingComputer 1,541."
  - "CVE-2026-139934 (Azure API Management, CVSS 9.8) was exploited to steal API credentials and secrets, including at Norwegian energy companies. Microsoft fixed it service-side on November 19, but the fix does not invalidate credentials that were already exposed."
  - "CVE-2026-145693 (Exchange Server, CVSS 9.3) is an OWA cross-site scripting flaw triggered by a crafted email. It's exploited and on CISA's KEV list with a December 10 deadline. Exchange SE only has an emergency mitigation (EEMS or EOMT) so far, not a security update."
  - "Two more flaws were publicly disclosed: CVE-2026-135312, a Windows Narrator lock-screen bypass (\"FastUnlock\"), and CVE-2026-20961, an Entra Connect \"Syncjacking\" privilege escalation to cloud tenant admin."
  - "Order of work: rotate APIM secrets, confirm the Exchange mitigation is applied, then patch SharePoint, .NET Framework and Hyper-V criticals."
sources:
  - label: "BleepingComputer — Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days"
    url: "https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/"
  - label: "SecurityWeek — Microsoft's December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day"
    url: "https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/"
  - label: "Microsoft Exchange Team — Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693"
    url: "https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588"
  - label: "ThreatLocker — Patch Tuesday recap, December 8, 2026"
    url: "https://www.threatlocker.com/blog/patch-tuesday-recap-december-8-2026"
  - label: "CISA — Adds One Known Exploited Vulnerability to Catalog (December 7, 2026)"
    url: "https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog"
  - label: "Microsoft Security Update Guide — December 2026 release notes"
    url: "https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec"
---

Microsoft's December release is huge, and most of it is routine Windows, Office and SQL Server work. Two entries are different. Both were exploited before this Patch Tuesday, and for neither one does installing the cumulative update finish the job.

## How big is it?

It depends on who is counting. ThreatLocker, working from the Security Update Guide, counts **1,327 Microsoft CVEs**: 105 Critical, 1,221 Important. SecurityWeek has 1,329, and BleepingComputer reports **1,541**. Whichever number you use, it's Microsoft's biggest Patch Tuesday yet. November's was 1,079. BleepingComputer ties the growth to Microsoft using AI to find and fix bugs.

Elevation of privilege makes up the largest share (about 42%), followed by remote code execution (about 30%). Excel (115 fixes), SQL Server (103) and Hyper-V (54) top the component list.

## Exploited: Azure API Management, CVE-2026-139934 (CVSS 9.8)

An incorrect-authorization flaw let an unauthenticated attacker send crafted requests to an Azure API Management (APIM) instance and perform admin operations, **including secrets management**. BleepingComputer links it to attacks on Norwegian organizations, among them the energy companies Equinor and Skagerak Energi. It affects the Developer, Basic, Standard and Premium tiers of **APIM Classic**.

Microsoft fixed the service on **November 19**, so you don't install anything. Microsoft's own warning is the part that matters, though: the fix **doesn't invalidate credentials that were already exposed**. If you run APIM Classic, rotate the secrets and named values stored in APIM and the Key Vault secrets that APIM references. Then review what those credentials could reach.

## Exploited: Exchange Server OWA, CVE-2026-145693 (CVSS 9.3)

This is a cross-site scripting bug in Outlook on the web. An unauthenticated attacker sends a crafted email, and when the recipient opens it in OWA, script runs in their session and can **read or send mail as that user**. Microsoft disclosed it on December 6. CISA added it to KEV on December 7 and gave federal agencies until **Thursday, December 10**.

The affected product is **Exchange Server Subscription Edition**, at any update level. Exchange Online isn't affected. Exchange 2016 and 2019 are out of support, and Microsoft says to treat them as permanently vulnerable.

There's **no security update yet**. Microsoft's Exchange team blog and SecurityWeek's Patch Tuesday coverage both describe a mitigation only. (BleepingComputer's roundup lists it among the fixed zero-days, so check the Security Update Guide before you assume a build fixes it.) The mitigation is the same one Microsoft shipped for the May OWA bug, CVE-2026-42897:

- **EEMS:** the Exchange Emergency Mitigation Service applies it automatically, but only on servers running a June 2026 or newer build.
- **EOMT:** for air-gapped servers or servers with EEMS turned off, run `.\EOMT.ps1 -CVE "CVE-2026-145693"` from an elevated Exchange Management Shell.

Know the trade-offs. The mitigation relies on Content Security Policy, so it doesn't protect users on Internet Explorer or Edge in IE mode. Microsoft also lists known issues while it's active: OWA calendar printing breaks, inline images may not render, published calendars can return HTTP 500, and the OWACalendar.Proxy health set may show as unhealthy.

## Publicly disclosed: Narrator and Entra Connect

- **CVE-2026-135312 (Windows Narrator):** someone with physical access can use Narrator from the lock screen to run code as the sign-in account, on devices that offer a Microsoft-account sign-in. It appears to be the "FastUnlock" bypass that was demonstrated publicly on GitHub.
- **CVE-2026-20961 (Entra Connect Sync):** "Syncjacking." Write access to a synced on-prem account can be escalated to **admin in the Entra cloud tenant**. The update blocks hard matching when the target cloud account holds an assigned or eligible Entra role.

## Other criticals to schedule

ThreatLocker flags SharePoint RCE **CVE-2026-130196** (9.8, exploitation more likely), .NET Framework RCE **CVE-2026-142748** (9.8, unauthenticated, network), Exchange RCE **CVE-2026-118158** (9.8) and Hyper-V **CVE-2026-144371** (9.0, use-after-free).

## What to do this week

1. **APIM Classic:** rotate APIM secrets and the Key Vault secrets it references, then review access logs from before November 19.
2. **Exchange SE:** confirm the CVE-2026-145693 mitigation shows as applied, using the Health Checker or the EEMS applied-mitigations view. Turn EEMS on if it's off. Move OWA users off IE mode.
3. **Exchange 2016/2019:** you won't get a fix. Put OWA behind authentication at the edge or take it off the internet, and plan the move to SE.
4. **Entra Connect:** install the December update on sync servers and audit who can write to synced on-prem accounts.
5. **Everything else:** start with internet-facing SharePoint, Exchange and .NET services, then Hyper-V hosts, then the long tail.
