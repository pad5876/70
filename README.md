# iQOO Neo8 临时越狱修复版 (DirtyFrag 修改版 · 测试版)

> ⚠️ **这是测试版（Beta）**：目前**只在一台 iQOO Neo8 + BakaSU v4.2.0-rc3 上验证过**。
> KernelSU / FinaSU / KernelSU Next 均**未测试**，不保证可用。请勿在主力机或其他机型上使用。
>
> 非官方修改版，基于 [DirtyFrag](https://github.com/mitschud/DirtyFrag)（CVE-2026-43284，临时 root）的
> iQOO Neo8 定制包 "iQOO Neo8 越狱 1.0.1" 修复而来。

## 测试状态

| 管理器 | 状态 |
|---|---|
| **BakaSU v4.2.0-rc3** | ✅ 已验证（唯一测试过的管理器） |
| KernelSU | ❌ 未测试 |
| FinaSU | ❌ 未测试 |
| KernelSU Next | ❌ 未测试 |

版本：`1.0.16-test`（versionCode 18），精简版约 5.4 MB，不内置任何第三方 ksud。

## 适用设备（仅此一台已验证）

| 项目 | 值 |
|---|---|
| 机型 | iQOO Neo8（V2301A） |
| Android | 16 |
| 内核 | `5.10.246-gki-g8c3d0d7851ff` |
| 安全补丁 | 2026-08-01 |

**内核版本必须逐字节一致**，其他机型/内核不要刷。

## 使用方法

1. 安装 **BakaSU v4.2.0-rc3**（必须自带 `libksud.so`）。
2. 安装本仓库的 APK。
3. **完全关机再开机**（不要用软重启/热重启，内核模块不会被卸载）。
4. 打开 App → ROOT 管理器选 **BakaSU** → 点「一键越狱」。
5. 成功后管理器会显示「工作中 / LKM / 越狱模式」。

## 注意

- 这是**临时 root**：重启后内核模块、su、已加载模块全部消失，需要重新跑一次。
- 生效期间 SELinux 会被设为 permissive，不要在 root 状态下安装来路不明的 App。
- 系统 OTA 更新内核后，本利用器和模块会失效。
- 管理器如果不带 `libksud.so`（例如 SukiSU Ultra），本 App 无法使用它。
- 仅供自有设备研究使用，风险自负。

## 修改内容

见 [MODIFICATIONS.md](MODIFICATIONS.md)。

## 许可证与来源

本项目是 GPL-2.0 衍生作品，详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
