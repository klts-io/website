---
title: "Maintenance plan"
weight: 15
---

This page describes the current KLTS Kubernetes maintenance windows, the exception releases, and the planned end date for each minor version. The policy change is recorded in [kubernetes-lts#292](https://github.com/klts-io/kubernetes-lts/pull/292). The active set is the `must: true` entries in [`releases.yml`](https://github.com/klts-io/kubernetes-lts/blob/main/releases.yml).

## Policy

The Kubernetes community provides about one year of patch support for minor versions 1.19 and later, and currently maintains the latest three minor releases (1.36, 1.37, and 1.38). 1.35 is still inside its approximately one-year patch window, with official EOL on 2027-02-28. After community maintenance ends, KLTS continues under these rules:

1. **Default window: 3 years after official EOL.** For example, 1.26 reached official EOL on 2024-02-28, so the default KLTS window ends on 2027-02-28.
2. **Important versions are extended separately.** 1.18 is maintained through **2027 Q2** (documented as 2027-06-30). 1.23 is maintained through **2027-12-31**. These two versions do not end on the default 3-year window.
3. **A version leaves active maintenance when its window ends.** That minor version is no longer part of the regular build and patch verification set. Previously published LTS artifacts remain available for existing clusters.
4. **New versions enter KLTS after official EOL.** 1.35 through 1.38 are still maintained by the community. KLTS will take them over after each official EOL, using the default 3-year window.

Active maintenance covers mid-to-high severity CVEs and serious bugs that affect production stability. It does not include backporting new features.

## Currently maintained versions

As of 2026-12-24, KLTS actively maintains these minor versions:

| Minor | Official EOL | KLTS end | Rule | Current KLTS release |
| --- | --- | --- | --- | --- |
| 1.34 | 2026-10-27 | 2029-10-27 | Default 3 years | [v1.34.13-lts.0](/docs/kubernetes/releases/v1.34/v1.34.13-lts.0/) |
| 1.33 | 2026-06-28 | 2029-06-28 | Default 3 years | [v1.33.13-lts.0](/docs/kubernetes/releases/v1.33/v1.33.13-lts.0/) |
| 1.32 | 2026-02-28 | 2029-02-28 | Default 3 years | [v1.32.13-lts.3](/docs/kubernetes/releases/v1.32/v1.32.13-lts.3/) |
| 1.31 | 2025-11-11 | 2028-11-11 | Default 3 years | [v1.31.14-lts.3](/docs/kubernetes/releases/v1.31/v1.31.14-lts.3/) |
| 1.30 | 2025-07-15 | 2028-07-15 | Default 3 years | [v1.30.14-lts.3](/docs/kubernetes/releases/v1.30/v1.30.14-lts.3/) |
| 1.29 | 2025-02-28 | 2028-02-28 | Default 3 years | [v1.29.15-lts.3](/docs/kubernetes/releases/v1.29/v1.29.15-lts.3/) |
| 1.28 | 2024-10-22 | 2027-10-22 | Default 3 years | [v1.28.15-lts.4](/docs/kubernetes/releases/v1.28/v1.28.15-lts.4/) |
| 1.27 | 2024-07-16 | 2027-07-16 | Default 3 years | [v1.27.16-lts.3](/docs/kubernetes/releases/v1.27/v1.27.16-lts.3/) |
| 1.26 | 2024-02-28 | 2027-02-28 | Default 3 years | [v1.26.15-lts.3](/docs/kubernetes/releases/v1.26/v1.26.15-lts.3/) |
| 1.23 | 2023-02-28 | 2027-12-31 | Extended important version | [v1.23.17-lts.3](/docs/kubernetes/releases/v1.23/v1.23.17-lts.3/) |
| 1.18 | 2021-06-18 | 2027-06-30 | Important version, maintained through 2027 Q2 | [v1.18.20-lts.4](/docs/kubernetes/releases/v1.18/v1.18.20-lts.4/) |

1.28 also keeps the [v1.28.15-lts.0](/docs/kubernetes/releases/v1.28/v1.28.15-lts.0/) release line. The official EOL table still lists 1.29.14 as the final 1.29 patch; the community later published 1.29.15, and KLTS uses 1.29.15 as the baseline.

## Versions whose KLTS window has ended

The KLTS window for the versions below has ended. KLTS no longer publishes new active-maintenance releases for them. Historical notes remain in the [release log](/docs/kubernetes/releases/).

| Minor | Official EOL | KLTS end | Last published KLTS release |
| --- | --- | --- | --- |
| 1.25 | 2023-10-28 | 2026-10-28 | [v1.25.16-lts.3](/docs/kubernetes/releases/v1.25/v1.25.16-lts.3/) |
| 1.24 | 2023-07-28 | 2026-07-28 | [v1.24.17-lts.3](/docs/kubernetes/releases/v1.24/v1.24.17-lts.3/) |
| 1.22 | 2022-12-08 | 2025-12-08 | [v1.22.17-lts.3](/docs/kubernetes/releases/v1.22/v1.22.17-lts.3/) |
| 1.21 | 2022-06-28 | 2025-06-28 | [v1.21.14-lts.4](/docs/kubernetes/releases/v1.21/v1.21.14-lts.4/) |
| 1.20 | 2022-02-28 | 2025-02-28 | [v1.20.15-lts.4](/docs/kubernetes/releases/v1.20/v1.20.15-lts.4/) |
| 1.19 | 2021-10-28 | 2024-10-28 | [v1.19.16-lts.5](/docs/kubernetes/releases/v1.19/v1.19.16-lts.5/) |
| 1.17 | 2021-01-13 | 2024-01-13 | [v1.17.17-lts.4](/docs/kubernetes/releases/v1.17/v1.17.17-lts.4/) |
| 1.16 | 2020-09-02 | 2023-09-02 | [v1.16.15-lts.4](/docs/kubernetes/releases/v1.16/v1.16.15-lts.4/) |
| 1.15 | 2020-05-06 | 2023-05-06 | [v1.15.12-lts.1](/docs/kubernetes/releases/v1.15/v1.15.12-lts.1/) |
| 1.14 | 2019-12-11 | 2022-12-11 | [v1.14.10-lts.1](/docs/kubernetes/releases/v1.14/v1.14.10-lts.1/) |
| 1.13 | 2019-10-15 | 2022-10-15 | [v1.13.12-lts.1](/docs/kubernetes/releases/v1.13/v1.13.12-lts.1/) |
| 1.12 | 2019-07-08 | 2022-07-08 | [v1.12.10-lts.1](/docs/kubernetes/releases/v1.12/v1.12.10-lts.1/) |
| 1.11 | 2019-05-01 | 2022-05-01 | [v1.11.10-lts.1](/docs/kubernetes/releases/v1.11/v1.11.10-lts.1/) |
| 1.10 | 2019-02-13 | 2022-02-13 | [v1.10.13-lts.1](/docs/kubernetes/releases/v1.10/v1.10.13-lts.1/) |

1.10 through 1.15 left active maintenance in 2022. For those versions, the KLTS end date in this table is the default 3-year window after official EOL, so the dates can be compared with the community schedule.

## Versions that will enter KLTS later

These versions are still maintained by the Kubernetes community. After official EOL, KLTS will take them over with the default 3-year window.

| Minor | Official GA | Official EOL | Planned KLTS end |
| --- | --- | --- | --- |
| 1.35 | 2025-12-17 | 2027-02-28 | 2030-02-28 |
| 1.36 | 2026-04-22 | 2027-06-28 | 2030-06-28 |
| 1.37 | 2026-08-26 | 2027-10-28 | 2030-10-28 |
| 1.38 | 2026-12-16 | 2028-02-28 | 2031-02-28 |

## Upcoming window end dates

Under the current plan, the next end dates are:

- 2027-02-28: default window for 1.26 ends
- 2027-06-30: extended window for 1.18 ends
- 2027-07-16: default window for 1.27 ends
- 2027-10-22: default window for 1.28 ends
- 2027-12-31: extended window for 1.23 ends

When a window ends, this page and `releases.yml` will be updated together. Official dates follow [Kubernetes Releases](https://kubernetes.io/releases/).
