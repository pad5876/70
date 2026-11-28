# iQOO Neo8 一站式临时 root 解决工具

> 非官方修改版，基于 [DirtyFrag](https://github.com/mitschud/DirtyFrag)（CVE-2026-43284，临时 root）的
> iQOO Neo8 定制包 "iQOO Neo8 越狱 1.0.1" 修复而来。
>
> 一个 App，支持多种 SU 管理器，点一下拿临时 root，重启自动失效。

## 下载

- **最新版 v1.0.19**
  - GitHub 直链：https://github.com/pad5876/70/releases/download/v1.0.19/iQOO_Neo8_jailbreak_fixed_v19.apk
  - **jsDelivr（fastly，国内推荐）**：https://fastly.jsdelivr.net/gh/pad5876/70@master/apk/iQOO_Neo8_v1.0.19.apk
  - jsDelivr（gcore）：https://gcore.jsdelivr.net/gh/pad5876/70@master/apk/iQOO_Neo8_v1.0.19.apk
  - jsDelivr（testingcf）：https://testingcf.jsdelivr.net/gh/pad5876/70@master/apk/iQOO_Neo8_v1.0.19.apk
  - ghproxy 镜像：https://ghproxy.net/https://github.com/pad5876/70/releases/download/v1.0.19/iQOO_Neo8_jailbreak_fixed_v19.apk
  - sha256：`a5f85c654aea48f3d0266bbd6b58664c8508b9d0daa522eaba4a5480467d4d89`
- 历史版本：https://github.com/pad5876/70/releases

## 支持的管理器

| 管理器 | 状态 | 说明 |
|---|---|---|
| **BakaSU** | ✅ 已实测 | v4.2.0-rc3 |
| **SukiSU Nova** | ✅ 已实测 | v3.0.0，ksud 为 `liblaapkjdiji.so`，自动识别 |
| **YukiSU** | ✅ 已实测 | v1.9.0，自带 `libksud.so` |
| KernelSU | ⚠️ 同机制支持 | 需自带 `libksud.so`，未实测 |
| KernelSU Next | ⚠️ 同机制支持 | 同上 |
| FinaSU | ⚠️ 同机制支持 | 同上 |
| KowSU | ⚠️ 选 KernelSU | 与 KernelSU 同包名 `me.weishu.kernelsu` |
| APatch | ❌ 不支持 | KPatch 机制，没有 ksud |
| Magisk 系（WeaveMask / Canray / Alpha 等） | ❌ 不支持 | 没有 ksud late-load |

说明：管理器必须自带 ksud（`libksud.so` 或一个明显偏大的 ksud 库）。App 会优先用 `libksud.so`，
找不到时自动取管理器 lib 目录里最大的 `.so` 当 ksud。

## 适配设备（仅此一台已验证）

| 项目 | 值 |
|---|---|
| 机型 | iQOO Neo8（V2301A） |
| Android | 16 |
| 内核 | `5.10.246-gki-g8c3d0d7851ff` |
| 安全补丁 | 2026-08-01 |

**内核版本必须逐字节一致**，其他机型/内核不要刷。

## 使用方法

1. 安装一个上面支持的管理器（推荐 BakaSU / SukiSU Nova / YukiSU 这三个已实测的）。
2. 安装本工具的 APK。
3. **完全关机再开机**（不要用软重启/热重启，内核模块不会被卸载）。
4. 打开 App → ROOT 管理器选你装的那个 → 点「一键越狱」。
5. 管理器中显示「工作中 / LKM / 越狱模式」即成功。

## 注意

- 这是**临时 root**：重启后内核模块、su、已加载模块全部消失，需要重新跑一次。
- 生效期间 SELinux 会被设为 permissive，不要在 root 状态下安装来路不明的 App。
- 系统 OTA 更新内核后，本利用器和模块会失效。
- 仅供自有设备研究使用，风险自负。

## 修改内容

见 [MODIFICATIONS.md](MODIFICATIONS.md)。

## 许可证与来源

本项目是 GPL-2.0 衍生作品，详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
