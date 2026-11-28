# NOTICE / 来源说明

本仓库不是官方发布，是第三方修改版。

## 上游

- **DirtyFrag** — https://github.com/mitschud/DirtyFrag
  - 许可证：GPL-2.0-only
  - 本项目的利用链（`libdfroot.so` / `libbootstrap.so` / 内核模块）来自其 1.15 发布版，仅对硬编码路径做了等长替换。
- **iQOO Neo8 越狱 1.0.1**（包名 `com.iqooneo8.dirtyfrag`）
  - 原始作者未知；本项目的 APK 外壳、界面与签名流程基于这个第三方重打包版本。
- 管理器：BakaSU、SukiSU Nova、YukiSU、KernelSU、KernelSU Next、FinaSU 均为各自项目所有。
- AndroidX / Kotlin：Apache-2.0。

## 关于 ksud

本工具**不内置任何第三方 ksud**。运行时直接使用你安装的 SU 管理器 APK 里的 ksud
（`libksud.so`，或管理器 lib 目录里最大的 `.so`），因此不涉及与 GPL-3.0 组件的混合分发，
许可证为 GPL-2.0。

## 免责声明

本项目仅用于自有设备的兼容性修复与研究。使用者需自行承担设备损坏、数据丢失、保修失效等风险。
