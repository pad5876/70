# iQOO Neo8 临时越狱修复版 (DirtyFrag 修改版)

> ⚠️ 本仓库包含两个版本：**正式版 v1.0.15**（实测可用）与**精简测试版 v1.0.16-test**。
> 目前**只在一台 iQOO Neo8 + BakaSU v4.2.0-rc3 上验证过**，其他机型/管理器未测试。
>
> 非官方修改版，基于 [DirtyFrag](https://github.com/mitschud/DirtyFrag)（CVE-2026-43284，临时 root）的
> iQOO Neo8 定制包 "iQOO Neo8 越狱 1.0.1" 修复而来。

## 下载

- **正式版 v1.0.15**（含内置 ksud 兜底，BakaSU 实测可用）  
  https://github.com/pad5876/70/releases/download/v1.0.15/iQOO_Neo8_jailbreak_fixed_v15.apk  
  sha256：`b9801b69a804bf66b1268f47d15a00e7c4fb2a4b52c4ae7c726422f8c2943b36`
- **精简测试版 v1.0.16-test**（不内置 ksud，GPL-2.0 干净，仅 BakaSU 验证）  
  `apk/iQOO_Neo8_jailbreak_fixed_v16_lite_test.apk`

## 管理器兼容

| 管理器 | 状态 |
|---|---|
| **BakaSU v4.2.0-rc3** | ✅ 实测可用（推荐） |
| KernelSU / KernelSU Next / FinaSU / KowSU | ⚠️ 官方支持列表内，理论可用，未实测（需自带 `libksud.so`） |
| SukiSU Ultra | ❌ 不支持（不带 `libksud.so`） |

## 适用设备（仅此一台已验证）

| 项目 | 值 |
|---|---|
| 机型 | iQOO Neo8（V2301A） |
| Android | 16 |
| 内核 | `5.10.246-gki-g8c3d0d7851ff` |
| 安全补丁 | 2026-08-01 |

**内核版本必须逐字节一致**，其他机型/内核不要刷。

## 使用方法

1. 安装一个带 `libksud.so` 的 SU 管理器（推荐 **BakaSU v4.2.0-rc3**）。
2. 安装对应版本的 APK。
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
正式版 v1.0.15 内置了 SukiSU 的 ksud（GPL-3.0），存在许可证混用提示；精简版 v1.0.16-test 不含该组件。
