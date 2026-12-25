---
title: "Overview"
weight: 10
---
KLTS, known as Kubernetes Long Term Support, has a primary mission to provide free long-term maintenance support for early versions of Kubernetes.

One of the reasons to maintain early versions is the fact that in a real production environment, the latest release is not the best or the most stable. The Kubernetes community provides about one year of patch support for minor versions 1.19 and later. For details see [Kubernetes release cycle](#release-cycle). After the community ends maintenance, KLTS maintains a version for 3 more years by default. 1.18 and 1.23 are important versions with separately extended windows. Full dates are on the [maintenance plan](/docs/maintenance-plan/).

Why is the choice of most enterprises today to stay with early versions and not rush to upgrade?

- Firstly, the high frequency of upgrades may cause more risks and each upgrade must be fully verified. In the financial industry, the change cycle of a PaaS platform is usually relatively long, because once the updated version has a bug, it needs to be forced to roll back or quickly respond and upgrade to a updated version, which will cause unnecessary expenditures.

- Secondly, once an enterprise upgrades their the Kubernetes kernel, some functional alternatives may not yet fully ready for production, and incompatibility often occurs in the production environment.

- Finally, the Kubernetes community only supports minor version upgrades one by one, and does not support cross-version upgrades, because the later upgrades often have some uncontrollable factors that may cause some production problems.

Therefore, the choice of most enterprises today is to stay with early versions and not rush to upgrade. The Kubernetes community currently maintains the latest three minor releases. KLTS keeps early versions that are still inside a maintenance window safe from CVEs and bugs that the community may discover later. We provide free maintenance for those versions and actively fix mid-to-high severity CVEs and critical bugs.

## KLTS release cycle {#maint-cycle}
Kubernetes versions are expressed as x.y.z, where x is the major version, y is the minor version, and z is the patch version. KLTS patch versions use suffixes such as lts.0, lts.1, and lts.n. For convenience, this section uses the first two digits x.y to describe the Kubernetes version.

According to the [Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/#supported-versions), the community currently maintains the latest three minor releases. KLTS takes over versions that the community has stopped maintaining and that production clusters still run. As of 2026-12-24, the active set is:

- Versions inside the default 3-year window: 1.26, 1.27, 1.28, 1.29, 1.30, 1.31, 1.32, 1.33, and 1.34
- Separately extended important versions: 1.18 through 2027 Q2, and 1.23 through the end of 2027

The KLTS windows for 1.10 through 1.17, 1.19 through 1.22, 1.24, and 1.25 have ended. Historical releases for those versions remain downloadable, and they are no longer part of day-to-day maintenance. Official EOL dates, KLTS end dates, and current patch versions are listed on the [maintenance plan](/docs/maintenance-plan/).

When the Kubernetes community discovers new CVE vulnerabilities or bugs that may affect production, the affected set can include versions that the community has already stopped maintaining, that some enterprises still run, and that cannot be upgraded immediately. KLTS maintains those versions while they remain inside a window.

The Kubernetes community usually maintains a minor version for about one year. KLTS then maintains it for three more years by default, and can extend important versions that are still widely used in production. When a window ends, that version leaves active maintenance.

## Bugs fixed by KLTS {#bug-fix}
Some high-priority CVEs or serious bugs in the production environment may cause greater security risks. CVE security issues are the lifeblood of the cluster, so KLTS will fix mid-to-high-risk CVEs, and then fix major bugs to guarantee stable operation of the production environment.

As an example, the [CVE-2021-3121](https://www.cvedetails.com/cve/CVE-2021-3121) vulnerability discovered in January 2021 has a CVSS score of 7.5. However, as of September 2021 the Kubernetes community:

- Only fixed four versions: 1.18, 1.19, 1.20, 1.21
- Announced that “all prior versions remain exposed and users should stop using them immediately”
- Requests to [fix early versions](https://github.com/kubernetes/kubernetes/issues/101435) are denied:

![CVE-2021-3121](../cve2021.png)

KLTS addressed this situation by fixing earlier versions that were heavily affected by the [CVE-2021-3121](https://www.cvedetails.com/cve/CVE-2021-3121) vulnerability. The list below is that historical fix set. 1.10 through 1.17 are no longer in active maintenance:

- v1.17.17
- v1.16.15
- v1.15.12
- v1.14.10
- v1.13.12
- v1.12.10
- v1.11.10
- v1.10.13

If you feel that the KLTS team’s efforts are valuable and interesting to you, don’t hesitate to join the [KLTS community](https://github.com/klts-io) to talk and contribute.
## Welcome to talk and join {#klts-benefits}
After careful maintenance and diligent support by developers, KLTS brings the following results to these early versions:

- **A defined maintenance window**: The Kubernetes community maintains each version for about one year. After community maintenance ends, KLTS maintains it for three more years by default. 1.18 is maintained through 2027 Q2, and 1.23 is maintained through the end of 2027. See the [maintenance plan](/docs/maintenance-plan/).
- **Safe and stable**: Minor version upgrades are safer with high compatibility. This kind of progressive upgrade is more stable. For example, the new features provided by the latest version may be very attractive, but it may not be able to meet the standards available for production and require a long time to adapt.
- **Easy to install**: Combined with domestic image acceleration, it natively supports Kubeadm, and CentOS, Ubuntu, and openSUSE, and also provides a one-click installation script.
- **Open and transparent**: KLTS is an open source project hosted on GitHub and the whole process is open.
- **more in roadmap**: Long-term maintenance of Containerd and other components will be added later.

Here is a sincere invitation to developers. If you feel that the KLTS team’s contributions are valuable and make you trustworthy, you are welcome to join the KLTS community to talk and contribute. We look forward to any comments, suggestions, or solutions.

- [KLTS community](https://github.com/klts-io)
- [KLTS Slack channel](https://klts.slack.com/archives/C02H8DMB6SZ)

## Kubernetes release cycle {#release-cycle}
Recent Kubernetes community release dates are listed below. Official dates follow [Kubernetes Releases](https://kubernetes.io/releases/). KLTS end dates are on the [maintenance plan](/docs/maintenance-plan/).

| **Ver.** | **Initial date** | **Official EOL** | **Current status** |
| :----------- | :--------------- | :----------- | :----------- |
| 1.38 | 2026-12-16 | 2028-02-28 | Community maintained |
| 1.37 | 2026-08-26 | 2027-10-28 | Community maintained |
| 1.36 | 2026-04-22 | 2027-06-28 | Community maintained |
| 1.35 | 2025-12-17 | 2027-02-28 | Community maintained |
| 1.34 | 2025-08-27 | 2026-10-27 | KLTS maintained through 2029-10-27 |
| 1.33 | 2025-04-23 | 2026-06-28 | KLTS maintained through 2029-06-28 |
| 1.32 | 2024-12-11 | 2026-02-28 | KLTS maintained through 2029-02-28 |
| 1.31 | 2024-08-13 | 2025-11-11 | KLTS maintained through 2028-11-11 |
| 1.30 | 2024-04-17 | 2025-07-15 | KLTS maintained through 2028-07-15 |
| 1.29 | 2023-12-13 | 2025-02-28 | KLTS maintained through 2028-02-28 |
| 1.28 | 2023-08-15 | 2024-10-22 | KLTS maintained through 2027-10-22 |
| 1.27 | 2023-04-11 | 2024-07-16 | KLTS maintained through 2027-07-16 |
| 1.26 | 2022-12-08 | 2024-02-28 | KLTS maintained through 2027-02-28 |
| 1.25 | 2022-08-23 | 2023-10-28 | KLTS window ended 2026-10-28 |
| 1.24 | 2022-05-03 | 2023-07-28 | KLTS window ended 2026-07-28 |
| 1.23 | 2021-12-07 | 2023-02-28 | KLTS maintained through 2027-12-31 |
| 1.22 | 2021-08-04 | 2022-12-08 | KLTS window ended 2025-12-08 |
| 1.21 | 2021-04-08 | 2022-06-28 | KLTS window ended 2025-06-28 |
| 1.20 | 2020-12-08 | 2022-02-28 | KLTS window ended 2025-02-28 |
| 1.19 | 2020-08-26 | 2021-10-28 | KLTS window ended 2024-10-28 |
| 1.18 | 2020-03-25 | 2021-06-18 | KLTS maintained through 2027 Q2 |
| 1.17 | 2019-12-07 | 2021-01-13 | KLTS window ended 2024-01-13 |
| 1.16 | 2019-09-18 | 2020-09-02 | KLTS window ended 2023-09-02 |

An initial date refers to the date of first official release of a minor version such as 1.16.0, 1.17.0 … 1.38.0, etc.

An EOL date refers to the date of End Of Life (EOL) release, i.e., the community will not maintain this version from then on. For 1.19 and later, this is usually about one year after the initial release.
