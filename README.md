# Lenovo SM8750 内核构建项目

**`简体中文`** | [English](README-en.md)<br>

---

## 📖 项目简介

本项目提供基于 **GitHub Actions** 的自动化内核编译工作流，支持 **Lenovo** 搭载 **SM8750** 平台的设备。通过高度集成的脚本，实现一键编译包含 **BakaSU（原 ReSukiSU）**、**SUSFS**、**ADIOS调度**、**ZRAM 增强**、**BBR 网络增强** 等功能的 GKI 内核（已移除 KPM 支持，KSU 内核源始终跟随上游最新 main）。

### ✨ 主要特性

- 🚀 **全自动化编译** - 基于 GitHub Actions，无需本地环境
- 🔧 **BakaSU 集成** - 内核侧与管理器版本严格对齐，避免版本错配
- ⚡ **性能优化** - 集成ADIOS I/O调度补丁
- 🗜 **ZRAM 增强** - 多压缩流（multi-comp）+ lz4hc 后端 + 默认 zstd，支持空闲页重压缩与写回
- 🌐 **BBR 网络增强** - 默认拥塞控制切到 BBR，默认队列切到 fq
- 📂 **NoMount（可选，默认关）** - VFS 层路径重定向元模块，不挂载、不污染 `/proc/mounts`，按需开启
- 💾 **ccache 缓存** - 智能缓存管理，首次编译使用公共缓存提速 50%，二次编译提速 80%
- 🔐 **AOSP testkey 签名** - 自动重签 `boot.img`，部分机型无需解锁 BL 即可刷入

---

## 🎯 快速开始

### 方式一：GitHub Actions 云编译（推荐）

#### 步骤 1. Fork 本仓库

点击仓库右上角的 **Fork** 按钮，将本仓库复制到你自己的 GitHub 账户。

#### 步骤 2. 运行工作流

1. 进入你 Fork 的仓库
2. 点击 **Actions** 标签页
3. 选择对应的工作流（见下方说明）
4. 点击 **Run workflow** 按钮
5. 填写编译参数
6. 等待编译完成（首次构建约12分钟）
7. 在 **Artifacts** 中下载编译产物

### 📋 可用工作流

| 工作流 | 说明 |
|--------|------|
| [Build_Lenovo_sm8750.yml](.github/workflows/Build_Lenovo_sm8750.yml) | 完整内核编译（含 BakaSU、SUSFS、ADIOS 等） |
| [Clear_All_Workflow.yml](.github/workflows/Clear_All_Workflow.yml) | 清理工作流运行记录，保持 Actions 界面整洁 |

---

## 📦 支持的内核版本

| 内核版本 | 对应固件 | `os_patch_level` | 源码来源 |
|---------|---------|------------------|---------|
| 6.6.89 | ColorOS 16.0.400 OPD | `2025-06` | 上游 `common` release |
| 6.6.102 | TB322FC_1.5.10.096 | `2025-10` | 上游 `common` release |
| 6.6.118 | TB322_ZUXOS_1.5.10.183 | `2026-01` | 上游 `common` release |
| 6.6.139 | TB322_ZUXOS_2.5.10.018 | `2026-11` | 本仓库 `common` release |
| 6.6.144 | 无（AOSP 当前最新 GKI，联想无对应固件） | `2026-11` | AOSP `+archive` 直拉 |

源码地址按 `src_asset` 自动分流：有预打包走 release，没有就直接从 `android.googlesource.com` 拉归档。

> 上游维护者已于 2026-11 停止更新，`6.6.139` 及之后的版本需自行维护源码包。

**关于 `6.6.144`**：这是 `android15-6.6` 分支当前最高版本（上游 Linux LTS 已到 6.6.163，AOSP 只合并到 144）。KMI 与 6.6.139 完全一致，vendor 模块可直接用。差异：

- 没有预打包源码，每次构建从 `android.googlesource.com` 直拉（约 238MB，慢 1~2 分钟）
- **版本串格式（2026-11-29 起）**：没有对应官核固件，`CONFIG_LOCALVERSION` 沿用官方长格式，`uname -r` 输出为
  `6.6.144-android15-8-g5d4cdf2ffe45-ab16023396-4k`。前缀 `6.6.144` 是真实版本；后缀里的 `g5d4cdf2ffe45` / `ab16023396` 是 6.6.139 那次官方构建的 commit 与 build ID，不是 144 的。
- 历史：同日曾临时把 `SUBLEVEL` 改成 139，让版本串与官方 139 完全一致；按设备所有者要求已还原为真实的 144 前缀（详见 `Set Kernel name` 步骤上方的注释记录）
- `uname -v` 只有 `SMP PREEMPT`，不含构建时间（`KBUILD_BUILD_TIMESTAMP` 为空）；需要自定义内核名/时间就用 `custom_kernel_suffix` / `custom_kernel_time`
- 签名骨架仍复用 `TB322_ZUXOS_2.5.10.018`（AVB 参数跟设备走，跟内核版本无关）

---

## 🔧 高级功能

### 自定义编译选项

在工作流运行时，您可以配置以下参数：

- **kernel_version**: 选择要编译的内核版本（`6.6.89` / `6.6.102` / `6.6.118` / `6.6.139` / `6.6.144`）
- **custom_kernel_suffix**: 自定义内核名称后缀（留空则使用对应官核的 `uname -r` 后缀）
- **custom_kernel_time**: 自定义内核编译时间（留空则使用对应官核的时间戳）
- **enable_bbg**: 是否集成 BBG 基带守护（默认关闭）
- **enable_Adios**: 是否启用 ADIOS I/O 调度器（默认开启）
- **enable_susfs**: 是否启用 SUSFS（默认开启）。内核侧补丁取自 `simonpunk/susfs4ksu` 的 `gki-android15-6.6` 分支，固定 commit `f98f08223bbf`，版本 **v2.4.0**；启用时会自动把 KSU 钩子模式切到 SUSFS Inline Hook
- **enable_ksu_apk**: 是否附带 BakaSU Manager APK（默认开启）。产物取自 **官方 CI 最新构建**（`nightly.link` 的 `Manager-release`，免登录），内含 `arm64-v8a` 与 `universal`。开启时会解析该 APK 的版本号，并把**内核侧 KSU 源码对齐到同一版本对应的提交**，因此内核与管理器版本严格一致（而非各走各的 main）。APK 由官方密钥签名，可直接覆盖安装官方发布版；本仓库不再自建签名。若下载失败会跳过 APK 并给出提示，内核照常构建
- **enable_zw_fix**: 是否应用 Unicode 零宽绕过修复补丁（CVE-2024-43093/CVE-2024-50089，默认开启，补丁自动从上游 ITxiao6666/Unicode_bypass_Fix 获取）
- **enable_zram**: 是否启用 ZRAM 增强（默认开启）。在 GKI 自带的 `ZRAM=m` + `ZRAM_WRITEBACK` + `ZRAM_MULTI_COMP` 基础上补齐：`CONFIG_CRYPTO_LZ4HC=y`（lz4hc 后端）、`CONFIG_ZRAM_DEF_COMP_ZSTD=y`（默认 zstd）、`CONFIG_ZRAM_TRACK_ENTRY_ACTIME=y`（空闲页重压缩前置）、`CONFIG_ZSMALLOC_STAT=y` / `CONFIG_ZRAM_MEMORY_TRACKING=y`（debugfs 统计）。开启后 zram 可选 `lzo-rle` / `lz4` / `lz4hc` / `zstd` 四种后端
- **enable_bbr**: 是否启用 BBR 网络增强（默认开启）。GKI 本来就把 `TCP_CONG_BBR` 和 `NET_SCH_FQ` 编进去了，但默认拥塞控制仍是 cubic、默认 qdisc 仍是 fq_codel；开启后写入 `CONFIG_DEFAULT_BBR=y` + `CONFIG_DEFAULT_FQ=y`，内核默认走 BBR + fq
- **enable_nomount**: 是否内建 NoMount（**默认关闭**）。把 `maxsteeel/nomount` 的 `kernel/src` 拷进内核树（`fs/nomount`），打开 `CONFIG_NOMOUNT=y`，随构建产物附赠官方元模块 ZIP。NoMount 在 VFS 层做路径重定向，不产生任何 mount、不写真实分区，对只读 erofs 同样有效；支持 UID 隔离，可让银行/风控类 App 看到原版文件系统。它与 meta-overlayfs 互斥（KernelSU 同一时间只允许一个元模块），且直接改 dcache，属于研究性质的功能，所以默认不开
- **enable_signed**: 是否用 AOSP testkey 重签 `boot.img`（默认开启）。需要用对应固件的官方 `boot.img` 作为骨架，缺失时会跳过签名并给出提示，内核照常产出
- **enable_release**: 是否把本次产物发布到 **GitHub Releases**（默认关闭）。开启后会创建 tag 为 `KSU<版本>-<内核版本>-<运行号>` 的 Release，附带 `Image`、已签名的 `boot.img` 以及 Manager APK（若有），正文自动写入内核版本、KSU 版本、提交哈希和功能开关状态；重复运行会先清理同名 Release，保证幂等

### 🗜 ZRAM 与 BBR 运行时调优

内核侧只负责把能力和默认值打开，具体参数在设备上按需调整：

```bash
# 查看 zram 当前算法与多压缩流配置
cat /sys/block/zram0/comp_algorithm          # 带 [] 的是当前算法
cat /sys/block/zram0/multi_comp               # 形如 "zstd lz4hc"

# 换成 lz4hc 主压缩 + zstd 二级重压缩（需先 swapoff）
swapoff /dev/block/zram0
echo lz4hc > /sys/block/zram0/comp_algorithm
echo "lz4hc zstd" > /sys/block/zram0/multi_comp
mkswap /dev/block/zram0 && swapon /dev/block/zram0

# 确认 BBR 生效
sysctl net.ipv4.tcp_congestion_control       # 应为 bbr
sysctl net.core.default_qdisc                # 应为 fq
```

> `CONFIG_ZRAM_TRACK_ENTRY_ACTIME` 是空闲页重压缩的前提，没有它 `multi_comp` 的二级算法不会被触发。

### 📂 NoMount 使用说明（需手动勾选）

构建时勾上 `enable_nomount` 才会产出，产物里会多一个 `NoMount_Metamodule_vX.Y.Z` 工件：

1. 先在 KernelSU / BakaSU 管理器里**卸载 meta-overlayfs**（KernelSU 同一时间只允许一个元模块）
2. 刷入 `NoMount-metamodule.zip`
3. 重启。内核侧 `CONFIG_NOMOUNT=y` 已内建，脚本里 `nm version` 能直接通，不会去 `insmod` 那个 `.ko`
4. 之后正常装模块，`system/` 下的文件由 VFS 重定向注入，`/proc/mounts` 里看不到任何新增挂载

ZIP 里的 `lkm/nomount.ko` 是给标准 GKI 用的；本内核已经内建，用不到它，留着只是方便你换内核时复用。

> 该功能直接改 dcache 的 dentry 操作，属于研究性质。不勾选时内核完全不含相关代码，零影响。

#### 使用公共缓存

项目会自动从公共缓存仓库下载预编译缓存，首次编译也能享受加速效果。

#### 清理旧缓存

当构建时间超过 8 分钟时，会自动清理旧的 ccache 缓存，避免占用过多 GitHub 存储空间。也可手动运行 [Clear_All_Workflow](.github/workflows/Clear_All_Workflow.yml) 工作流清理全部缓存。

---

## ➕ 添加新的内核版本

新增一个内核版本需要三样东西：**源码包**、**官核 uname 后缀**、**官核编译时间**。缺一样都编不出可用的内核。

### 第 1 步：准备源码包

从 AOSP 官方源下载对应 tag 的源码树（**必须是 LF 行尾**）：

```bash
# 查 tag 对应的 commit
git ls-remote --tags https://android.googlesource.com/kernel/common \
  'refs/tags/android15-6.6.139_r00*'

# 下载（官方 +archive 接口，服务端从 git 对象打包）
curl -L --fail -o 2026-11.tar.gz \
  "https://android.googlesource.com/kernel/common/+archive/<commit>.tar.gz"

# 校验：顶层直接是 Makefile，无仓库前缀；行尾必须是 LF
tar -tzf 2026-11.tar.gz | head -3
tar -xzOf 2026-11.tar.gz Makefile | sed -n '1,5p' | xxd | head -2
```

⚠️ **不要用 `git archive` 在 Windows 上打包**——Git for Windows 会把文本文件转成 CRLF，导致 SUSFS 补丁报 `different line endings` 而中止构建。必须加 `-c core.autocrlf=false -c core.eol=lf`。

### 第 2 步：上传到本仓库 Release

```bash
gh release create common 2026-11.tar.gz \
  --repo <你的用户名>/Build_Lenovo_sm8750-y700-4 \
  --title "common-refs_heads_android15-6.6" --prerelease
```

tag 必须是 `common`，文件名必须是 `<os_patch_level>.tar.gz`。

### 第 3 步：改 workflow 四处

`.github/workflows/Build_Lenovo_sm8750.yml` 里搜索上一个版本号，照抄改四处：

| 位置 | 内容 |
|------|------|
| `options` | 加版本号 |
| 第一个 `case` | `os_patch_level` + `releases`（固件版本号） |
| 第二个 `case` | `DEFAULT_SUFFIX`（官核 `uname -r` 去掉 `6.6.x` 的部分） |
| 第三个 `case` | `KERNEL_TIME`（官核 `uname -v` 的时间） |

后三个参数只能从**对应固件的官方 boot.img** 里提取：

```bash
# 从设备上取（需要 root）
adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot.img"
adb pull /sdcard/boot.img

# 从内核镜像里读版本字符串
python -c "
import re
d = open('boot.img','rb').read()
print(re.search(rb'Linux version [^\x00]{0,120}', d).group(0).decode())
"
```

`DEFAULT_SUFFIX` 就是 `6.6.139` 后面那一段（含 `-4k`）。`KERNEL_TIME` 用 `uname -v` 的输出。

### 第 4 步：验证

跑一次构建，下载 `kernel_image_<版本>`，确认里面的版本字符串和设备一致：

```bash
python -c "
import re
d = open('kernel','rb').read()
print(re.search(rb'Linux version [^\x00]{0,120}', d).group(0).decode())
"
```

---

## 🔐 boot.img 签名说明

Android 的 `boot.img` 末尾有 AVB footer，签名用的密钥决定了 bootloader 是否放行。

联想这批设备（Y700 三代/四代等）的 AVB 链用的是 **AOSP 公开测试密钥**：

```
公钥 sha1: 2597c218aae470a130f61162feaae70afd97f011
算法:      SHA256_RSA4096
```

所以用同一把 testkey 重签的 `boot.img` 可以直接刷入，**不需要解锁 BL**。密钥本身是通用的（AOSP 源码里就有），但签名参数必须继承自原 `boot.img`：

| 参数 | 来源 |
|------|------|
| `partition_size` | 原 boot 分区大小（如 100663296） |
| `algorithm` | 原 AVB 算法 |
| `rollback_index` | 原 boot 的防回滚计数器 |
| `salt` | 原 boot 的 hash salt |
| `props` | 原 boot 的 os_version / fingerprint / security_patch |

另外 `vbmeta` 里 `boot` 是 **Chain Partition** 描述符（只校验公钥，不校验内容），所以**换 boot 不需要动 vbmeta**。

签名流程：

```bash
# 1. 取原 boot.img 的 header，改 kernel_size（offset 8，LE u32）
# 2. 拼接新 Image，按 4096 对齐补零
# 3. 重签
python avbtool.py add_hash_footer \
  --image boot.img \
  --partition_size 100663296 \
  --partition_name boot \
  --algorithm SHA256_RSA4096 \
  --key testkey_rsa4096.pem \
  --salt <原 salt> \
  --rollback_index <原值> \
  --prop com.android.build.boot.os_version:15 \
  --prop "com.android.build.boot.fingerprint:<原 fingerprint>" \
  --prop com.android.build.boot.security_patch:<原值>
```

⚠️ **部分机型只能用 9008/EDL 刷入**。即使分区可写、`dd` 也能打开写句柄，bootloader 在正常启动路径上仍有额外校验，只有 EDL 写闪存能绕过。刷前务必备份原 `boot.img`。


---

## 🐛 故障排除

### 常见问题

#### 1. 编译失败

**可能原因**:
- 网络问题导致依赖下载失败
- 源代码存在冲突
- 内存不足

**解决方案**:
- 检查 Actions 日志中的错误信息
- 尝试重新运行工作流
- 清理缓存后重新编译


### 日志分析

#### 查看编译日志

1. 进入 **Actions** 页面
2. 点击对应的 workflow 运行记录
3. 展开各个步骤查看详细输出
4. 重点关注报错步骤

#### 关键日志标记

```
[INFO]    - 一般信息
[SUCCESS] - 成功完成
[ERROR]   - 错误（需立即处理）
```

---

## 🔗 相关资源

- [BakaSU 项目](https://github.com/Baka-SU/BakaSU)（原 ReSukiSU）
- [SUSFS 项目](https://gitlab.com/simonpunk/susfs4ksu)
- [AOSP 通用内核](https://android.googlesource.com/kernel/common)

---

## 📜 许可证

本项目采用 **GPL-3.0** 许可证。

```
Copyright (C) 2024 qdykernel
Modifications Copyright (C) 2026 qingjiu1337

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
