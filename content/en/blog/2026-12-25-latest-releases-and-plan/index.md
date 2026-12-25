---
layout: blog
title: "KLTS Kubernetes LTS Releases and Maintenance Plan (December 25, 2026)"
date: 2026-12-25
---

KLTS has published the December 2026 Kubernetes LTS patchset and updated the public maintenance plan. This post summarizes the current release set, the security fixes in this round, and the windows KLTS will keep through 2027 and beyond.

The latest artifacts are on [GitHub Releases](https://github.com/klts-io/kubernetes-lts/releases). Dates, rules, and current patch versions are on the [maintenance plan](/docs/maintenance-plan/).

## Current releases

As of 2026-12-24, KLTS actively maintains 11 minor versions. The default window is three years after official EOL. 1.18 and 1.23 are important versions with separately extended dates.

| Minor | Current KLTS release | KLTS end | Rule |
| --- | --- | --- | --- |
| 1.34 | [v1.34.13-lts.0](/docs/kubernetes/releases/v1.34/v1.34.13-lts.0/) | 2029-10-27 | Default 3 years |
| 1.33 | [v1.33.13-lts.0](/docs/kubernetes/releases/v1.33/v1.33.13-lts.0/) | 2029-06-28 | Default 3 years |
| 1.32 | [v1.32.13-lts.3](/docs/kubernetes/releases/v1.32/v1.32.13-lts.3/) | 2029-02-28 | Default 3 years |
| 1.31 | [v1.31.14-lts.3](/docs/kubernetes/releases/v1.31/v1.31.14-lts.3/) | 2028-11-11 | Default 3 years |
| 1.30 | [v1.30.14-lts.3](/docs/kubernetes/releases/v1.30/v1.30.14-lts.3/) | 2028-07-15 | Default 3 years |
| 1.29 | [v1.29.15-lts.3](/docs/kubernetes/releases/v1.29/v1.29.15-lts.3/) | 2028-02-28 | Default 3 years |
| 1.28 | [v1.28.15-lts.4](/docs/kubernetes/releases/v1.28/v1.28.15-lts.4/) | 2027-10-22 | Default 3 years |
| 1.27 | [v1.27.16-lts.3](/docs/kubernetes/releases/v1.27/v1.27.16-lts.3/) | 2027-07-16 | Default 3 years |
| 1.26 | [v1.26.15-lts.3](/docs/kubernetes/releases/v1.26/v1.26.15-lts.3/) | 2027-02-28 | Default 3 years |
| 1.23 | [v1.23.17-lts.3](/docs/kubernetes/releases/v1.23/v1.23.17-lts.3/) | 2027-12-31 | Extended important version |
| 1.18 | [v1.18.20-lts.4](/docs/kubernetes/releases/v1.18/v1.18.20-lts.4/) | 2027-06-30 | Important version, maintained through 2027 Q2 |

1.28 also keeps the [v1.28.15-lts.0](/docs/kubernetes/releases/v1.28/v1.28.15-lts.0/) release line. The active set matches the `must: true` entries in [`releases.yml`](https://github.com/klts-io/kubernetes-lts/blob/main/releases.yml).

## What shipped in December 2026

The April 22, 2026 update covered 1.16 through 1.32. Since then, KLTS published the 2026 CVE patchset between December 22 and December 24, and added the first KLTS builds for 1.33 and 1.34.

### New lines: 1.33 and 1.34

- [v1.33.13-lts.0](/docs/kubernetes/releases/v1.33/v1.33.13-lts.0/) is the first KLTS release of the 1.33 line. It is built with Go 1.25.11, includes the CVE-2025-1767 gitRepo path check, and carries the 2026 CVE patchset.
- [v1.34.13-lts.0](/docs/kubernetes/releases/v1.34/v1.34.13-lts.0/) is the first KLTS release of the 1.34 line. It is built with Go 1.26.10. Upstream v1.34.13 already contains CVE-2026-2270, CVE-2026-76654, and CVE-2026-19444; KLTS adds CVE-2025-1767, CVE-2026-126533, and CVE-2026-124275.

### Refreshed lines still in the window

- 1.32, 1.31, 1.30, and 1.29 moved to `.lts.3` on top of the April builds. These lines remain on Go 1.25.9.
- 1.28 moved to [v1.28.15-lts.4](/docs/kubernetes/releases/v1.28/v1.28.15-lts.4/) and keeps the scheduler volume binding fix from the previous KLTS release.
- 1.27, 1.26, 1.23, and 1.18 received the same 2026 CVE patchset. 1.18 and 1.23 continue as the two extended important versions.

### Security fixes in this round

| CVE | Severity | What it affects |
| --- | --- | --- |
| [CVE-2026-126533](/docs/kubernetes/patches/cve-2026-126533/) | High, CVSS 8.8 | Crafted owner references can disclose the garbage collector service account token |
| [CVE-2026-124275](/docs/kubernetes/patches/cve-2026-124275/) | High, CVSS 8.0 | JSONPath `range` data race in kube-apiserver |
| [CVE-2026-19444](/docs/kubernetes/patches/cve-2026-19444/) | Medium, CVSS 6.5 | Windows `kubectl cp` can write files outside the intended destination |
| [CVE-2026-2270](/docs/kubernetes/patches/cve-2026-2270/) | Medium, CVSS 5.9 | StatefulSet and ControllerRevision write access can create pods in another namespace |
| [CVE-2026-76654](/docs/kubernetes/patches/cve-2026-76654/) | Medium, CVSS 5.8 | Windows kubelet subPath symlinks can expose NTLM authentication material |

Active maintenance continues to cover mid-to-high severity CVEs and serious bugs that affect production stability.

## Versions that left the active window

The KLTS windows for 1.24 and 1.25 ended in 2026. Their last published releases remain downloadable:

- 1.25: window ended 2026-10-28, last release [v1.25.16-lts.3](/docs/kubernetes/releases/v1.25/v1.25.16-lts.3/)
- 1.24: window ended 2026-07-28, last release [v1.24.17-lts.3](/docs/kubernetes/releases/v1.24/v1.24.17-lts.3/)

Earlier ended lines, including 1.16, 1.17, and 1.19 through 1.22, also stay in the [release log](/docs/kubernetes/releases/) for existing clusters. Day-to-day builds and patch verification now follow the current active set.

## Subsequent plan

KLTS will keep the current policy recorded in [kubernetes-lts#292](https://github.com/klts-io/kubernetes-lts/pull/292):

1. After community maintenance ends, KLTS maintains a minor version for three more years by default.
2. 1.18 stays in maintenance through 2027 Q2 (documented as 2027-06-30). 1.23 stays in maintenance through 2027-12-31.
3. A version leaves active maintenance when its window ends. Published LTS artifacts remain available.
4. New versions enter KLTS after official EOL.

### Versions that will enter KLTS later

1.35 through 1.38 are still maintained by the Kubernetes community. After each official EOL, KLTS will take them over with the default 3-year window.

| Minor | Official GA | Official EOL | Planned KLTS end |
| --- | --- | --- | --- |
| 1.35 | 2025-12-17 | 2027-02-28 | 2030-02-28 |
| 1.36 | 2026-04-22 | 2027-06-28 | 2030-06-28 |
| 1.37 | 2026-08-26 | 2027-10-28 | 2030-10-28 |
| 1.38 | 2026-12-16 | 2028-02-28 | 2031-02-28 |

### Upcoming window end dates

The next planned end dates are:

- 2027-02-28: default window for 1.26 ends; 1.35 reaches official EOL and is planned to enter KLTS
- 2027-06-30: extended window for 1.18 ends
- 2027-07-16: default window for 1.27 ends
- 2027-10-22: default window for 1.28 ends
- 2027-12-31: extended window for 1.23 ends

When a window ends, the maintenance plan and `releases.yml` will be updated together. Official dates follow [Kubernetes Releases](https://kubernetes.io/releases/).

## Where to follow updates

- [Maintenance plan](/docs/maintenance-plan/)
- [Kubernetes release log](/docs/kubernetes/releases/)
- [Kubernetes patches](/docs/kubernetes/patches/)
- [kubernetes-lts releases](https://github.com/klts-io/kubernetes-lts/releases)
