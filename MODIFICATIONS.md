# 相对原包的修改

原包：`iQOO Neo8 越狱 1.0.1`（`com.iqooneo8.dirtyfrag`，2.96 MB，签名 CN=iQOO Neo8 DirtyFrag）。

修复版：`dx.root`，**v1.0.16-test**（精简测试版，仅在 BakaSU 上验证）。

## 1. 包名与路径对齐

原包 native 里写死的是 `/data/user_de/0/df.root/...`，但包名是 `com.iqooneo8.dirtyfrag`，两边对不上，
内核模块执行 ksud 时永远找不到文件。

- 包名改为 `dx.root`；
- `libdfroot.so` / `libbootstrap.so` 内的 `df.root` 等长替换为 `dx.root`。

## 2. ksud / bootstrap 落地目录

原包把 ksud 拷到 `<filesDir>/ksud`，而内核模块要的是 `/data/user_de/0/<pkg>/ksud`（DE 父目录）。

- 改为使用 `createDeviceProtectedStorageContext()` + `getFilesDir().getParentFile()`；
- ksud 直接使用所选管理器 APK 里的 `libksud.so`（**不内置**第三方 ksud）。

## 3. 权限

原包 manifest 缺 `android.permission.INTERNET`，利用器创建 UDP / IpSec 封装 socket 时报
`SocketException: EPERM`。已补上。

## 4. 管理器列表

- 移除 SukiSU Ultra（不带 `libksud.so`，官方 DirtyFrag 也不支持它）；
- 保留 KernelSU / FinaSU / KernelSU Next / BakaSU（**只有 BakaSU 已测试**）。

## 5. 利用链替换

原包的 `libdfroot.so`（40 KB）缺少执行 bootstrap 的步骤，加载模块后一直超时。
已替换为 DirtyFrag 1.15 的完整 `libdfroot.so`（123 KB），并把其中写死的 `/data/user_de/0/df.root` 改为 `dx.root`。

## 6. 状态误判

App 通过读 `/proc/modules` 判断 `kernelsu` 是否加载，普通 App 无权限读该文件，导致成功后仍显示 FAIL。
已改为以利用器退出码为准。

## 7. 其他

- 版本号 1.0.16-test（versionCode 18），精简版约 5.4 MB；
- 签名：独立 debug keystore（CN=DSH Fix），不能覆盖安装原版；
- 内核模块的 ksud 输出重定向到 `/sdcard/dfk` 便于排查。
