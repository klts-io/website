---
layout: blog
title: "KLTS Kubernetes LTS 最新发布与后续规划（2026 年 12 月 25 日）"
date: 2026-12-25
---

KLTS 已发布 2026 年 12 月的 Kubernetes LTS 补丁集，并更新了公开的维护计划。本文汇总当前发布集合、本轮安全修复，以及 2027 年及之后仍会继续的维护窗口。

最新产物见 [GitHub Releases](https://github.com/klts-io/kubernetes-lts/releases)。日期、规则和当前补丁版本见 [维护计划](/zh/docs/maintenance-plan/)。

## 当前版本

截至 2026-12-24，KLTS 活跃维护 11 个小版本。默认窗口是官方 EOL 之后 3 年。1.18 和 1.23 作为重要版本单独延长。

| 小版本 | 当前 KLTS 版本 | KLTS 维护结束 | 规则 |
| --- | --- | --- | --- |
| 1.34 | [v1.34.13-lts.0](/zh/docs/kubernetes/releases/v1.34/v1.34.13-lts.0/) | 2029-10-27 | 默认 3 年 |
| 1.33 | [v1.33.13-lts.0](/zh/docs/kubernetes/releases/v1.33/v1.33.13-lts.0/) | 2029-06-28 | 默认 3 年 |
| 1.32 | [v1.32.13-lts.3](/zh/docs/kubernetes/releases/v1.32/v1.32.13-lts.3/) | 2029-02-28 | 默认 3 年 |
| 1.31 | [v1.31.14-lts.3](/zh/docs/kubernetes/releases/v1.31/v1.31.14-lts.3/) | 2028-11-11 | 默认 3 年 |
| 1.30 | [v1.30.14-lts.3](/zh/docs/kubernetes/releases/v1.30/v1.30.14-lts.3/) | 2028-07-15 | 默认 3 年 |
| 1.29 | [v1.29.15-lts.3](/zh/docs/kubernetes/releases/v1.29/v1.29.15-lts.3/) | 2028-02-28 | 默认 3 年 |
| 1.28 | [v1.28.15-lts.4](/zh/docs/kubernetes/releases/v1.28/v1.28.15-lts.4/) | 2027-10-22 | 默认 3 年 |
| 1.27 | [v1.27.16-lts.3](/zh/docs/kubernetes/releases/v1.27/v1.27.16-lts.3/) | 2027-07-16 | 默认 3 年 |
| 1.26 | [v1.26.15-lts.3](/zh/docs/kubernetes/releases/v1.26/v1.26.15-lts.3/) | 2027-02-28 | 默认 3 年 |
| 1.23 | [v1.23.17-lts.3](/zh/docs/kubernetes/releases/v1.23/v1.23.17-lts.3/) | 2027-12-31 | 重要版本延长 |
| 1.18 | [v1.18.20-lts.4](/zh/docs/kubernetes/releases/v1.18/v1.18.20-lts.4/) | 2027-06-30 | 重要版本，维护到 2027 年第二季度 |

1.28 同时保留 [v1.28.15-lts.0](/zh/docs/kubernetes/releases/v1.28/v1.28.15-lts.0/) 这条发布线。活跃集合与 [`releases.yml`](https://github.com/klts-io/kubernetes-lts/blob/main/releases.yml) 中 `must: true` 的条目一致。

## 2026 年 12 月发布情况

2026 年 4 月 22 日的更新覆盖 1.16 到 1.32。此后，KLTS 在 12 月 22 日到 12 月 24 日发布了 2026 CVE 补丁集，并首次提供 1.33 和 1.34 的 KLTS 构建。

### 新进入维护的 1.33 和 1.34

- [v1.33.13-lts.0](/zh/docs/kubernetes/releases/v1.33/v1.33.13-lts.0/) 是 1.33 分支的首个 KLTS 版本。该版本使用 Go 1.25.11 构建，包含 CVE-2025-1767 的 gitRepo 路径校验，并带上本轮 2026 CVE 补丁集。
- [v1.34.13-lts.0](/zh/docs/kubernetes/releases/v1.34/v1.34.13-lts.0/) 是 1.34 分支的首个 KLTS 版本。该版本使用 Go 1.26.10 构建。上游 v1.34.13 已包含 CVE-2026-2270、CVE-2026-76654 和 CVE-2026-19444；KLTS 另外加入 CVE-2025-1767、CVE-2026-126533 和 CVE-2026-124275。

### 仍在窗口内的刷新版本

- 1.32、1.31、1.30、1.29 在 4 月构建之上更新到 `.lts.3`。这些分支继续使用 Go 1.25.9。
- 1.28 更新到 [v1.28.15-lts.4](/zh/docs/kubernetes/releases/v1.28/v1.28.15-lts.4/)，并保留前一个 KLTS 版本中的 scheduler volume binding 修复。
- 1.27、1.26、1.23、1.18 同步发布本轮 2026 CVE 补丁集。1.18 和 1.23 继续作为两个延长维护的重要版本。

### 本轮安全修复

| CVE | 等级 | 影响 |
| --- | --- | --- |
| [CVE-2026-126533](/zh/docs/kubernetes/patches/cve-2026-126533/) | 高危，CVSS 8.8 | 构造的 owner reference 可能泄露垃圾回收器的 ServiceAccount token |
| [CVE-2026-124275](/zh/docs/kubernetes/patches/cve-2026-124275/) | 高危，CVSS 8.0 | kube-apiserver 在 JSONPath `range` 求值中的数据竞争 |
| [CVE-2026-19444](/zh/docs/kubernetes/patches/cve-2026-19444/) | 中危，CVSS 6.5 | Windows 上的 `kubectl cp` 可能将文件写到预期目标目录之外 |
| [CVE-2026-2270](/zh/docs/kubernetes/patches/cve-2026-2270/) | 中危，CVSS 5.9 | StatefulSet 和 ControllerRevision 写入权限可能在其他命名空间创建 Pod |
| [CVE-2026-76654](/zh/docs/kubernetes/patches/cve-2026-76654/) | 中危，CVSS 5.8 | Windows kubelet 的 subPath 符号链接可能暴露 NTLM 身份验证信息 |

活跃维护继续覆盖中高危 CVE，以及影响生产稳定的重大 bug。

## 已退出活跃窗口的版本

1.24 和 1.25 的 KLTS 窗口已在 2026 年结束。最后发布的版本仍可下载：

- 1.25：窗口于 2026-10-28 结束，最后版本为 [v1.25.16-lts.3](/zh/docs/kubernetes/releases/v1.25/v1.25.16-lts.3/)
- 1.24：窗口于 2026-07-28 结束，最后版本为 [v1.24.17-lts.3](/zh/docs/kubernetes/releases/v1.24/v1.24.17-lts.3/)

更早结束的版本，包括 1.16、1.17 以及 1.19 到 1.22，历史记录仍保留在 [版本日志](/zh/docs/kubernetes/releases/) 中，供现有集群继续使用。日常构建和补丁验证按当前活跃集合执行。

## 后续规划

KLTS 将继续执行 [kubernetes-lts#292](https://github.com/klts-io/kubernetes-lts/pull/292) 中记录的当前策略：

1. 社区停止维护后，KLTS 默认再维护该小版本 3 年。
2. 1.18 维护到 2027 年第二季度（文档按 2027-06-30 计）。1.23 维护到 2027-12-31。
3. 窗口结束后，该版本退出活跃维护。已发布的 LTS 产物继续提供下载。
4. 新版本在官方 EOL 之后进入 KLTS。

### 即将进入 KLTS 的版本

1.35 到 1.38 目前仍由 Kubernetes 社区维护。对应官方 EOL 之后，KLTS 按默认 3 年窗口接手。

| 小版本 | 官方 GA | 官方 EOL | 计划中的 KLTS 维护结束 |
| --- | --- | --- | --- |
| 1.35 | 2025-12-17 | 2027-02-28 | 2030-02-28 |
| 1.36 | 2026-04-22 | 2027-06-28 | 2030-06-28 |
| 1.37 | 2026-08-26 | 2027-10-28 | 2030-10-28 |
| 1.38 | 2026-12-16 | 2028-02-28 | 2031-02-28 |

### 接下来会到期的窗口

按当前计划，最近几个节点是：

- 2027-02-28：1.26 默认窗口结束；1.35 到达官方 EOL，计划进入 KLTS
- 2027-06-30：1.18 延长窗口结束
- 2027-07-16：1.27 默认窗口结束
- 2027-10-22：1.28 默认窗口结束
- 2027-12-31：1.23 延长窗口结束

窗口到期后，维护计划和 `releases.yml` 会同步更新。官方日期以 [Kubernetes Releases](https://kubernetes.io/releases/) 为准。

## 持续关注

- [维护计划](/zh/docs/maintenance-plan/)
- [Kubernetes 版本日志](/zh/docs/kubernetes/releases/)
- [Kubernetes 补丁](/zh/docs/kubernetes/patches/)
- [kubernetes-lts 发布页](https://github.com/klts-io/kubernetes-lts/releases)
