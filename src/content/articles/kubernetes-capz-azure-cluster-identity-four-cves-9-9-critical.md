---
title: "Four Kubernetes CAPZ AzureClusterIdentity Flaws—Two Rated CVSS 9.9—Let Tenants Steal Cross-Namespace Azure Keys"
subtitle: "Kubernetes Security Response Committee discloses CVE-2026-150035, CVE-2026-153060, CVE-2026-153059, and CVE-2026-153061 in Cluster API Provider Azure; patch to v1.26.3, v1.27.2, v1.28.2, or v1.29.0 immediately."
pubDate: 2026-12-21T09:40:00+07:00
category: security
tags: ["Kubernetes", "Azure", "CAPZ", "CVE", "Cloud Security", "Multi-Tenancy"]
readingTime: "5 min read"
author:
  name: Mazzden
  role: "Security & Infrastructure Editor"
featured: false
coverImage: "/images/covers/kubernetes-capz-azure-cluster-identity-four-cves-9-9-critical.webp"
coverAlt: "Editorial gouache illustration of four minimalist sandstone vault chambers in architectural cutaway with a thin brass bridge crossing a dividing wall"
coverCaption: "Four AzureClusterIdentity bugs break namespace isolation in multi-tenant CAPZ management clusters."
tldr:
  - "Four vulnerabilities in Kubernetes Cluster API Provider Azure (CAPZ) were disclosed on December 18–19, 2026: CVE-2026-150035 (CVSS 9.9), CVE-2026-153060 (CVSS 9.9), CVE-2026-153059 (CVSS 9.6), and CVE-2026-153061 (CVSS 8.5)."
  - "In multi-tenant management clusters, a namespace-scoped tenant can steal or impersonate another namespace's Azure service principal credentials, read controller pod files including service account tokens, or hijack another managed identity."
  - "Core Kubernetes control-plane components are NOT affected—only management clusters running sigs.k8s.io/cluster-api-provider-azure."
  - "Upgrade immediately to CAPZ v1.26.3, v1.27.2, v1.28.2, or v1.29.0, audit existing AzureClusterIdentity objects for cross-namespace references, and rotate any exposed Azure credentials."
cveIds: ["CVE-2026-150035", "CVE-2026-153060", "CVE-2026-153059", "CVE-2026-153061"]
severity: CRITICAL
cvss: 9.9
affectedVersions: "CAPZ < 1.26.3, 1.27.0–1.27.1, 1.28.0–1.28.1 (CVE-2026-153059 >= 1.18.0; CVE-2026-153061 >= 1.19.0)"
patchedVersions: "CAPZ v1.26.3, v1.27.2, v1.28.2, and v1.29.0"
sources:
  - label: "Kubernetes Security Announce — Four CAPZ AzureClusterIdentity Vulnerabilities"
    url: "https://groups.google.com/g/kubernetes-security-announce/c/YUiKR9hgGd4/m/Tklb-A_MAAAJ"
  - label: "GitHub Security Advisory — GHSA-j8rp-m8w3-6jwm (CVE-2026-150035)"
    url: "https://github.com/kubernetes-sigs/cluster-api-provider-azure/security/advisories/GHSA-j8rp-m8w3-6jwm"
  - label: "GitHub Security Advisory — GHSA-hxf7-fh84-qwmh (CVE-2026-153060)"
    url: "https://github.com/kubernetes-sigs/cluster-api-provider-azure/security/advisories/GHSA-hxf7-fh84-qwmh"
  - label: "Kubernetes Tracking Issue #145134 (CVE-2026-150035)"
    url: "https://github.com/kubernetes/kubernetes/issues/145134"
---

The Kubernetes Security Response Committee and the **Cluster API Provider Azure (CAPZ)** maintainers have disclosed four severe authorization and credential-handling vulnerabilities in `sigs.k8s.io/cluster-api-provider-azure`, including two rated **CVSS 9.9 Critical** and a third rated **CVSS 9.6 Critical**.

Core Kubernetes clusters and standard control-plane components are **not affected**. The blast radius is specifically **Cluster API management clusters** running CAPZ—especially multi-tenant platforms where non-admin teams can create Cluster API or `AzureClusterIdentity` resources inside their own namespaces.

## Breakdown of All Four Vulnerabilities

All four flaws center on how CAPZ resolves and enforces trust boundaries around the `AzureClusterIdentity` custom resource:

| CVE | Severity / CVSS | Root Cause & Impact |
| --- | --- | --- |
| **CVE-2026-150035** (`GHSA-j8rp-m8w3-6jwm`) | **CRITICAL (9.9)** | `AzureClusterIdentity.spec.allowedNamespaces` was enforced only in the `AzureCluster` and `AzureManagedControlPlane` controllers. Other CAPZ controllers skipped the check, letting a tenant in an excluded namespace reference and use another namespace's identity credentials. |
| **CVE-2026-153060** (`GHSA-hxf7-fh84-qwmh`) | **CRITICAL (9.9)** | `AzureClusterIdentity.spec.clientSecret.namespace` was never validated against the identity's own namespace. A tenant could create an identity in their namespace pointing to a Secret in another tenant's or platform namespace; CAPZ read that Secret using its cluster-wide RBAC and copied the credentials into the tenant's namespace (`<cluster>-aso-secret` and `azure.json`). |
| **CVE-2026-153059** | **CRITICAL (9.6)** | Unvalidated `certPath` handling (affecting CAPZ >= 1.18.0) allowed reading arbitrary files from the CAPZ controller pod filesystem, including the controller's Kubernetes service account token. |
| **CVE-2026-153061** | **HIGH (8.5)** | An unvalidated credentials path paired with an under-keyed token cache (affecting CAPZ >= 1.19.0) could allow a tenant to authenticate to Azure as another user-assigned managed identity. |

## Why This Matters in Multi-Tenant Cloud Operations

Because CAPZ management clusters hold high-privilege Azure credentials capable of provisioning networks, virtual machines, and AKS clusters across subscriptions, breaking namespace boundaries turns a single low-privilege namespace RBAC role into full cross-team cloud takeover. Worse, in **CVE-2026-153060**, `allowedNamespaces` provides **zero protection** because the attacker owns the `AzureClusterIdentity` object they create—CAPZ's own controller performs the cross-namespace Secret read and materializes the stolen secret directly inside the attacker's namespace.

## Immediate Remediation Checklist

1. **Upgrade CAPZ immediately** on all management clusters to one of the patched releases: **v1.26.3**, **v1.27.2**, **v1.28.2**, or **v1.29.0**.
2. **Audit existing `AzureClusterIdentity` objects** across every namespace for:
   - Any `spec.clientSecret.namespace` value that does not match the identity's `metadata.namespace`.
   - Any unexpected `certPath` values pointing into controller pod paths.
   - Cross-namespace references to platform or other teams' identities.
3. **Rotate Azure credentials** immediately if your audit uncovers any suspicious cross-namespace Secret references or unauthorized `<cluster>-aso-secret` / `azure.json` copies.
4. **Tighten management-cluster RBAC** so non-platform users cannot create or mutate `AzureClusterIdentity` resources unless strictly required.
