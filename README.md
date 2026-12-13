<div align="center">

<a id="english"></a>

# susfs4ksu (Android 17 · GKI 6.18)

**Unofficial SUSFS v2.4.0 adaptation for GKI `android17-6.18`**

[![Target](https://img.shields.io/badge/Kernel-android17--6.18-2ea44f?style=flat-square&logo=linux&logoColor=white)](https://android.googlesource.com/kernel/common/+/refs/heads/android17-6.18)
[![Coolapk](https://img.shields.io/badge/Follow-Coolapk-3DDC84?style=flat-square&logo=android&logoColor=white)](http://www.coolapk.com/u/38407386)
[<img src="https://img.shields.io/badge/Join-QQ%20Group-blue?style=flat-square&logo=github&logoColor=white">](https://qm.qq.com/q/PZIFvlcbqU)
[![SUSFS](https://img.shields.io/badge/SUSFS-Integrated-E67E22?style=flat-square)](https://gitlab.com/simonpunk/susfs4ksu)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)](LICENSE)

**English** | [简体中文](#chinese)

</div>

## Introduction

- An addon root-hiding kernel patchset and userspace helper for KernelSU.
- Since upstream [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) does not yet provide official `android17-6.18` support, this repository independently maintains a **GKI Android 17 (Linux 6.18)** adaptation of `SUSFS v2.4.0` and periodically syncs upstream fixes and symbol-hiding updates.
- Both the `ksu_susfs` userspace tool and the demo KernelSU module require a SUSFS-patched kernel to work.

> [!WARNING]
> This is experimental kernel code. It may cause boot failures, instability, or performance impact. Always back up your stock `boot.img` before flashing.

## Key Adaptations for Android 17 (Linux 6.18)

Key kernel changes for the `android17-6.18` adaptation:

- Ported kernel patch as `kernel_patches/50_add_susfs_in_gki-android17-6.18.patch`
- Migrated mount ID allocation from `mnt_id_ida` to `mnt_id_xa` (XArray) and updated `struct mount` hlist fields
- Updated SELinux hooks for `cred_security_struct`, `neveraudit_map`, and Android sandbox UID exclusion
- Adapted VFS, mm, and kallsyms hooks (`vfs_readlink` `IOP_CACHED_LINK`, `vfs_fstat` `CLASS(fd_raw)`, `readdir` `FILLDIR_FLAG_NOINTR`, `fanotify_fdinfo`, `show_map_vma`, `__access_remote_vm` `vma_lookup`, `scripts/kallsyms.c`)
- Added missing global function prototypes for 6.18 `-Werror=missing-prototypes` and relocated `ND_FLAGS_LOOKUP_LAST` to `BIT(29)`

## Patch Instructions (GKI android17-6.18)

### Prerequisites

1. Upstream `10_enable_susfs_for_ksu.patch` targets **official KernelSU** (`tiann/KernelSU`). If you use a KernelSU fork that integrates SUSFS natively on the driver side (such as SukiSU-Nova, BakaSU, or FinaSU), skip `10_enable_susfs_for_ksu.patch` and only apply the kernel patch and SUSFS source files (`fs/` and `include/linux/`).
2. Since v2.0.0, SUSFS does not rely on `KPROBES`, `KRETPROBES`, or `HAVE_SYSCALL_TRACEPOINTS` and patches sucompat hooks inline in `fs/exec.c`, `fs/open.c`, and `fs/stat.c`.
3. Do **not** apply third-party manual sucompat hooks alongside SUSFS.

### Apply SUSFS Patches

Assuming your GKI `android17-6.18` kernel workspace is `$KERNEL_REPO` (with kernel sources in `$KERNEL_REPO/common`):

1. Clone this repository (`gki-android17-6.18` branch):
   ```bash
   git clone -b gki-android17-6.18 https://github.com/LingLuo17/susfs4ksu.git
   ```
2. Copy the SUSFS source files and 6.18 kernel patch into `$KERNEL_REPO/common`:
   ```bash
   cp ./susfs4ksu/kernel_patches/50_add_susfs_in_gki-android17-6.18.patch "$KERNEL_REPO/common/"
   cp ./susfs4ksu/kernel_patches/fs/* "$KERNEL_REPO/common/fs/"
   cp ./susfs4ksu/kernel_patches/include/linux/* "$KERNEL_REPO/common/include/linux/"
   ```
3. *(Official `tiann/KernelSU` only)* Copy and apply the KernelSU-side patch:
   ```bash
   cp ./susfs4ksu/kernel_patches/KernelSU/10_enable_susfs_for_ksu.patch "$KERNEL_REPO/KernelSU/"
   cd "$KERNEL_REPO/KernelSU" && patch -p1 < 10_enable_susfs_for_ksu.patch
   ```
4. Apply the 6.18 kernel patch (resolve any minor sublevel context rejects manually if needed):
   ```bash
   cd "$KERNEL_REPO/common" && patch -p1 < 50_add_susfs_in_gki-android17-6.18.patch
   ```
5. Ensure `CONFIG_KSU=y` and `CONFIG_KSU_SUSFS=y` (plus any desired `CONFIG_KSU_SUSFS_*` options) are enabled in your kernel config.
6. When building from official Google GKI sources, remove `$KERNEL_REPO/common/android/abi_gki_protected_exports_aarch64` and `$KERNEL_REPO/common/android/abi_gki_protected_exports_x86_64` if present; otherwise some vendor modules (e.g. Wi-Fi) may fail to load.
7. Build the kernel and package/flash it with `AnyKernel3` or `magiskboot`.

## Build Userspace Tool & Module

- **Userspace tool (`ksu_susfs`)**: Run `./build_ksu_susfs_tool.sh` (requires Android NDK `ndk-build` in `PATH`). The compiled binary is copied to `ksu_module_susfs/tools/ksu_susfs_arm64`.
- **Demo KernelSU module**: Run `./build_ksu_module.sh` to package `ksu_module_susfs.zip`.
- Run `ksu_susfs` in a root shell for detailed runtime usage, and refer to KernelSU `kernel/Kconfig` for all supported `CONFIG_KSU_SUSFS_*` options.

## Credits

- **Upstream SUSFS**: [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) ([@simonpunk](https://gitlab.com/simonpunk)) — original author of SUSFS (adapted from upstream `gki-android16-6.12`)
- **GKI 6.18 Adaptation**: [LingLuo17](https://github.com/LingLuo17)
- **KernelSU**: [tiann/KernelSU](https://github.com/tiann/KernelSU) & [5ec1cff/KernelSU](https://github.com/5ec1cff/KernelSU)
- **@Kartatz**: original ideas and reference commit

---

<div align="center">

<a id="chinese"></a>

# susfs4ksu (Android 17 · GKI 6.18)

**面向 GKI `android17-6.18` 的 SUSFS v2.4.0 非官方适配**

[English](#english) | **简体中文**

</div>

## 简介

- 面向 KernelSU 的内核级 Root 隐藏补丁集与用户态辅助工具。
- 由于上游 [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) 尚未提供官方 `android17-6.18` 支持，本仓库独立维护 **GKI Android 17（Linux 6.18）** 的 `SUSFS v2.4.0` 适配，并持续同步上游修复与符号隐藏列表更新。
- 用户态工具 `ksu_susfs` 及示例 KernelSU 模块均需在已打入 SUSFS 补丁的内核上使用。

> [!WARNING]
> 本项目包含实验性内核代码，可能导致不开机、系统不稳定或性能损耗，刷入前请务必备份原厂 `boot.img`。

## Android 17（Linux 6.18）核心适配内容

面向 `android17-6.18` 的主要内核适配改动：

- 移植生成 `kernel_patches/50_add_susfs_in_gki-android17-6.18.patch` 内核补丁
- 将挂载 ID 分配从 `mnt_id_ida` 迁移到 `mnt_id_xa`（XArray），并更新 `struct mount` 的 hlist 字段
- 更新 SELinux 钩子，适配 `cred_security_struct`、`neveraudit_map` 及 Android 沙盒 UID 排除逻辑
- 适配 VFS、内存管理与 kallsyms 钩子（`vfs_readlink` `IOP_CACHED_LINK`、`vfs_fstat` `CLASS(fd_raw)`、`readdir` `FILLDIR_FLAG_NOINTR`、`fanotify_fdinfo`、`show_map_vma`、`__access_remote_vm` `vma_lookup`、`scripts/kallsyms.c`）
- 补齐 6.18 `-Werror=missing-prototypes` 所需的全局函数声明，并将 `ND_FLAGS_LOOKUP_LAST` 调整至 `BIT(29)`

## 补丁应用指南（GKI android17-6.18）

### 前置说明

1. 上游 `10_enable_susfs_for_ksu.patch` 面向**官方 KernelSU**（`tiann/KernelSU`）。若使用驱动侧已原生集成 SUSFS 的分支（如 SukiSU-Nova、BakaSU 或 FinaSU），请跳过 `10_enable_susfs_for_ksu.patch`，仅应用内核补丁及 SUSFS 源码文件（`fs/` 与 `include/linux/`）。
2. 自 v2.0.0 起，SUSFS 不再依赖 `KPROBES`、`KRETPROBES` 或 `HAVE_SYSCALL_TRACEPOINTS`，直接内联修补 `fs/exec.c`、`fs/open.c` 与 `fs/stat.c` 中的 sucompat 钩子。
3. 请**不要**在 SUSFS 之外同时叠加第三方手动 sucompat 钩子补丁。

### 应用 SUSFS 补丁

假设你的 GKI `android17-6.18` 内核工作目录为 `$KERNEL_REPO`（内核源码位于 `$KERNEL_REPO/common`）：

1. 克隆本仓库（`gki-android17-6.18` 分支）：
   ```bash
   git clone -b gki-android17-6.18 https://github.com/LingLuo17/susfs4ksu.git
   ```
2. 复制 SUSFS 源码文件与 6.18 内核补丁到 `$KERNEL_REPO/common`：
   ```bash
   cp ./susfs4ksu/kernel_patches/50_add_susfs_in_gki-android17-6.18.patch "$KERNEL_REPO/common/"
   cp ./susfs4ksu/kernel_patches/fs/* "$KERNEL_REPO/common/fs/"
   cp ./susfs4ksu/kernel_patches/include/linux/* "$KERNEL_REPO/common/include/linux/"
   ```
3. *（仅官方 `tiann/KernelSU` 需要）* 复制并应用 KernelSU 侧补丁：
   ```bash
   cp ./susfs4ksu/kernel_patches/KernelSU/10_enable_susfs_for_ksu.patch "$KERNEL_REPO/KernelSU/"
   cd "$KERNEL_REPO/KernelSU" && patch -p1 < 10_enable_susfs_for_ksu.patch
   ```
4. 应用 6.18 内核补丁（不同子版本如出现少量上下文冲突请手动解决）：
   ```bash
   cd "$KERNEL_REPO/common" && patch -p1 < 50_add_susfs_in_gki-android17-6.18.patch
   ```
5. 确保内核配置已启用 `CONFIG_KSU=y` 与 `CONFIG_KSU_SUSFS=y`（以及所需的 `CONFIG_KSU_SUSFS_*` 选项）。
6. 若基于 Google 官方 GKI 源码构建，请删除 `$KERNEL_REPO/common/android/abi_gki_protected_exports_aarch64` 与 `$KERNEL_REPO/common/android/abi_gki_protected_exports_x86_64`（如存在），否则部分厂商模块（如 Wi-Fi）可能无法加载。
7. 编译内核，并通过 `AnyKernel3` 或 `magiskboot` 打包刷入。

## 构建用户态工具与模块

- **用户态工具（`ksu_susfs`）**：运行 `./build_ksu_susfs_tool.sh`（需在 `PATH` 中配置 Android NDK 的 `ndk-build`），编译产物会复制到 `ksu_module_susfs/tools/ksu_susfs_arm64`。
- **示例 KernelSU 模块**：运行 `./build_ksu_module.sh` 打包生成 `ksu_module_susfs.zip`。
- 在 root 终端运行 `ksu_susfs` 可查看详细运行时用法；所有支持的 `CONFIG_KSU_SUSFS_*` 选项请查阅 KernelSU 的 `kernel/Kconfig`。

## 致谢

- **上游 SUSFS**：[simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)（[@simonpunk](https://gitlab.com/simonpunk)）—— SUSFS 原作者（本仓库改编自上游 `gki-android16-6.12`）
- **GKI 6.18 适配**：[LingLuo17](https://github.com/LingLuo17)
- **KernelSU**：[tiann/KernelSU](https://github.com/tiann/KernelSU) 与 [5ec1cff/KernelSU](https://github.com/5ec1cff/KernelSU)
- **@Kartatz**：早期思路与参考提交
