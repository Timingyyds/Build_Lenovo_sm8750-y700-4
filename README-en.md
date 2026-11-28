# Lenovo SM8750 Kernel Build Project

[简体中文](README.md) | **`English`**<br>

---

## 📖 Introduction

This project provides an automated kernel compilation workflow based on **GitHub Actions**, supporting **Lenovo** devices equipped with the **SM8750** platform. Through highly integrated scripts, it enables one-click compilation of GKI kernels featuring **BakaSU (formerly ReSukiSU)**, **SUSFS**, **ADIOS IOScheduler**, **ZRAM enhancement**, **BBR network tuning**, and more, with **NoMount** as an opt-in. (KPM support has been removed; the KSU kernel source always tracks upstream `main`.)

### ✨ Key Features

- 🚀 **Fully Automated Compilation** - Based on GitHub Actions, no local environment required
- 🔧 **BakaSU Integration** - Kernel-side and manager versions strictly aligned to avoid mismatch
- ⚡ **Performance Optimization** - Integrated ADIOS I/O scheduler patch
- 🗜 **ZRAM Enhancement** - Multi-compression streams + lz4hc backend + zstd default, with idle-page recompression and writeback
- 🌐 **BBR Network Tuning** - Default congestion control switched to BBR, default qdisc to fq
- 📂 **NoMount (opt-in, off by default)** - VFS-level path redirection metamodule: no mounts, no `/proc/mounts` pollution
- 💾 **ccache Caching** - Intelligent cache management, 50% speed boost for first compilation with public cache, 80% for subsequent compilations
- 🔐 **AOSP testkey Signing** - Automatically re-signs `boot.img`; some devices flash without unlocking the bootloader

---

## 🎯 Quick Start

### Method 1: GitHub Actions Cloud Compilation (Recommended)

#### Step 1. Fork This Repository

Click the **Fork** button in the upper right corner of the repository to copy this repository to your own GitHub account.

#### Step 2. Run Workflow

1. Enter your forked repository
2. Click the **Actions** tab
3. Select the corresponding workflow (see instructions below)
4. Click the **Run workflow** button
5. Fill in the compilation parameters
6. Wait for compilation to complete (first build takes approximately 12 minutes)
7. Download the compiled artifacts from **Artifacts**

### 📋 Available Workflows

| Workflow | Description |
|----------|-------------|
| [Build_Lenovo_sm8750.yml](.github/workflows/Build_Lenovo_sm8750.yml) | Full kernel compilation (BakaSU, SUSFS, ADIOS, etc.) |
| [Clear_All_Workflow.yml](.github/workflows/Clear_All_Workflow.yml) | Clear workflow run records to keep the Actions page tidy |

---

## 📦 Supported Kernel Versions

| Kernel | Firmware | `os_patch_level` | Source |
|--------|----------|------------------|--------|
| 6.6.89 | ColorOS 16.0.400 OPD | `2025-06` | upstream `common` release |
| 6.6.102 | TB322FC_1.5.10.096 | `2025-10` | upstream `common` release |
| 6.6.118 | TB322_ZUXOS_1.5.10.183 | `2026-01` | upstream `common` release |
| 6.6.139 | TB322_ZUXOS_2.5.10.018 | `2026-11` | this repo's `common` release |
| 6.6.144 | None (latest AOSP GKI; no matching Lenovo firmware) | `2026-11` | pulled from AOSP `+archive` |

The source URL is routed by `os_patch_level`: `2026-11` pulls from this repo, everything else from upstream `qdykernel/Build_Lenovo_sm8750`.

> The upstream maintainer stopped updating in Nov 2026. Versions from `6.6.139` onward must be maintained locally.

**About `6.6.144`**: this is the current top of the `android15-6.6` branch (upstream Linux LTS is at 6.6.163, but AOSP only merges up to 144). The KMI is identical to 6.6.139, so vendor modules work unchanged. Differences:

- No prebuilt source tarball; each build pulls ~238 MB directly from `android.googlesource.com` (1–2 min slower)
- **Version string format (since 2026-11-29)**: there is no matching official firmware, so `CONFIG_LOCALVERSION` keeps the official long format and `uname -r` reports
  `6.6.144-android15-8-g5d4cdf2ffe45-ab16023396-4k`. The `6.6.144` prefix is the real version; `g5d4cdf2ffe45` / `ab16023396` in the suffix are the commit and build ID of the official 6.6.139 build, not 144's.
- History: earlier the same day `SUBLEVEL` was temporarily rewritten to 139 so the string matched official 139 exactly; it has been reverted to the real 144 prefix at the device owner's request (see the comment block above the `Set Kernel name` step)
- `uname -v` contains only `SMP PREEMPT` with no build time (`KBUILD_BUILD_TIMESTAMP` is empty); override name/time with `custom_kernel_suffix` / `custom_kernel_time`
- The signing skeleton still reuses `TB322_ZUXOS_2.5.10.018` (AVB params belong to the device, not the kernel version)

---

## 🔧 Advanced Features

### Custom Compilation Options

During workflow execution, you can configure the following parameters:

- **kernel_version**: Kernel version to compile (`6.6.89` / `6.6.102` / `6.6.118` / `6.6.139` / `6.6.144`)
- **custom_kernel_suffix**: Custom kernel name suffix (leave empty to use the official `uname -r` suffix)
- **custom_kernel_time**: Custom kernel build timestamp (leave empty to use the official timestamp)
- **enable_bbg**: Integrate the BBG baseband guard (off by default)
- **enable_Adios**: Enable the ADIOS I/O scheduler (on by default)
- **enable_susfs**: Whether to enable SUSFS (on by default). Kernel-side patches come from `simonpunk/susfs4ksu` branch `gki-android15-6.6`, pinned to commit `f98f08223bbf`, version **v2.4.0**; enabling it also switches the KSU hook mode to SUSFS Inline Hook
- **enable_ksu_apk**: Whether to bundle a BakaSU Manager APK (on by default). The APK is taken from the **upstream CI build** (`Manager-release` via `nightly.link`, no login required) and includes `arm64-v8a` and `universal`. When enabled, the workflow parses that APK's version and **checks out the kernel-side KSU source at the commit matching the same version**, so kernel and manager versions match exactly instead of each tracking `main` independently. The APK is signed with the official key, so it installs over official releases; this repo no longer builds or signs its own APK. If the download fails, the APK is skipped with a warning and the kernel still builds
- **enable_zw_fix**: Whether to apply the Unicode zero-width bypass fix patch (CVE-2024-43093/CVE-2024-50089, enabled by default; patches auto-fetched from upstream ITxiao6666/Unicode_bypass_Fix)
- **enable_zram**: Whether to enable the ZRAM enhancement (on by default). On top of GKI's built-in `ZRAM=m` + `ZRAM_WRITEBACK` + `ZRAM_MULTI_COMP`, it adds `CONFIG_CRYPTO_LZ4HC=y` (lz4hc backend), `CONFIG_ZRAM_DEF_COMP_ZSTD=y` (zstd by default), `CONFIG_ZRAM_TRACK_ENTRY_ACTIME=y` (prerequisite for idle-page recompression), and `CONFIG_ZSMALLOC_STAT=y` / `CONFIG_ZRAM_MEMORY_TRACKING=y` (debugfs stats). Result: `lzo-rle` / `lz4` / `lz4hc` / `zstd` are all selectable backends
- **enable_bbr**: Whether to enable the BBR network enhancement (on by default). GKI already compiles `TCP_CONG_BBR` and `NET_SCH_FQ`, but the default congestion control is still cubic and the default qdisc is still fq_codel; this writes `CONFIG_DEFAULT_BBR=y` + `CONFIG_DEFAULT_FQ=y` so the kernel defaults to BBR + fq
- **enable_nomount**: Whether to build NoMount in (**off by default**). Copies `maxsteeel/nomount`'s `kernel/src` into the kernel tree (`fs/nomount`), enables `CONFIG_NOMOUNT=y`, and ships the official metamodule ZIP alongside the build. NoMount redirects paths at the VFS layer — no mounts are created, `/proc/mounts` is untouched, real partitions are never written (works on read-only erofs too). It also supports UID isolation so banking/anti-cheat apps see the stock filesystem. It is mutually exclusive with meta-overlayfs (KernelSU allows only one metamodule) and manipulates dcache directly, so it stays off unless you ask for it
- **enable_signed**: Whether to re-sign `boot.img` with the AOSP testkey (on by default). Requires the official `boot.img` of the matching firmware as the skeleton; if missing, signing is skipped with a warning and the kernel is still produced
- **enable_release**: Whether to publish the build to **GitHub Releases** (off by default). When enabled, a release tagged `KSU<version>-<kernel>-<run>` is created with the `Image`, the signed `boot.img`, and the Manager APK (if present); the body records the kernel version, KSU version, commit hash and feature toggles. Re-running cleans up any same-named release first, so it is idempotent

#### Using Public Cache

The project will automatically download pre-compiled cache from the public cache repository, allowing acceleration even for the first compilation.

#### Cleaning Old Cache

When build time exceeds 8 minutes, old ccache cache will be automatically cleaned to avoid occupying too much GitHub storage space. You can also manually run the [Clear_All_Workflow](.github/workflows/Clear_All_Workflow.yml) workflow to clean all caches.

---

## ➕ Adding a New Kernel Version

Three things are required: **the source tarball**, **the official uname suffix**, and **the official build timestamp**. Missing any one of them produces a kernel that won't match the device.

### Step 1: Prepare the source tarball

Download the tree for the target tag from the official AOSP source (**must be LF line endings**):

```bash
# Resolve the tag to a commit
git ls-remote --tags https://android.googlesource.com/kernel/common \
  'refs/tags/android15-6.6.139_r00*'

# Download via the official +archive endpoint (server-side packing from git objects)
curl -L --fail -o 2026-11.tar.gz \
  "https://android.googlesource.com/kernel/common/+archive/<commit>.tar.gz"

# Verify: top level is Makefile directly (no repo prefix); line endings must be LF
tar -tzf 2026-11.tar.gz | head -3
tar -xzOf 2026-11.tar.gz Makefile | sed -n '1,5p' | xxd | head -2
```

⚠️ **Do not use `git archive` on Windows** — Git for Windows converts text files to CRLF, which makes the SUSFS patch fail with `different line endings` and aborts the build. Always pass `-c core.autocrlf=false -c core.eol=lf`.

### Step 2: Upload to this repo's release

```bash
gh release create common 2026-11.tar.gz \
  --repo <your-name>/Build_Lenovo_sm8750-y700-4 \
  --title "common-refs_heads_android15-6.6" --prerelease
```

The tag must be `common` and the filename must be `<os_patch_level>.tar.gz`.

### Step 3: Edit four places in the workflow

In `.github/workflows/Build_Lenovo_sm8750.yml`, search for the previous version number and mirror it in four places:

| Location | Content |
|----------|---------|
| `options` | Add the version |
| First `case` | `os_patch_level` + `releases` (firmware build number) |
| Second `case` | `DEFAULT_SUFFIX` (official `uname -r` minus `6.6.x`) |
| Third `case` | `KERNEL_TIME` (timestamp from official `uname -v`) |

The last three can only be extracted from the **official boot.img of that firmware**:

```bash
# Pull from the device (requires root)
adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot.img"
adb pull /sdcard/boot.img

# Read the version string out of the kernel image
python -c "
import re
d = open('boot.img','rb').read()
print(re.search(rb'Linux version [^\x00]{0,120}', d).group(0).decode())
"
```

`DEFAULT_SUFFIX` is everything after `6.6.139` (including `-4k`). `KERNEL_TIME` comes from `uname -v`.

### Step 4: Verify

Run a build, download `kernel_image_<version>`, and confirm the version string matches the device:

```bash
python -c "
import re
d = open('kernel','rb').read()
print(re.search(rb'Linux version [^\x00]{0,120}', d).group(0).decode())
"
```

---

## 🔐 boot.img Signing

The `boot.img` carries an AVB footer at the end; the key used to sign it determines whether the bootloader accepts it.

These Lenovo devices (Y700 Gen 3/4 and similar) use the **AOSP public test key** across the whole AVB chain:

```
Public key sha1: 2597c218aae470a130f61162feaae70afd97f011
Algorithm:       SHA256_RSA4096
```

So a `boot.img` re-signed with the same testkey flashes directly, **without unlocking the bootloader**. The key itself is generic (it ships with AOSP), but the signing parameters must be inherited from the original `boot.img`:

| Parameter | Source |
|-----------|--------|
| `partition_size` | Original boot partition size (e.g. 100663296) |
| `algorithm` | Original AVB algorithm |
| `rollback_index` | Original anti-rollback counter |
| `salt` | Original hash salt |
| `props` | Original os_version / fingerprint / security_patch |

Also, in `vbmeta` the `boot` entry is a **Chain Partition** descriptor (verifies the public key only, not the content), so **flashing a new boot does not require touching vbmeta**.

Signing steps:

```bash
# 1. Take the original boot.img header, patch kernel_size (offset 8, LE u32)
# 2. Append the new Image, pad to 4096 alignment
# 3. Re-sign
python avbtool.py add_hash_footer \
  --image boot.img \
  --partition_size 100663296 \
  --partition_name boot \
  --algorithm SHA256_RSA4096 \
  --key testkey_rsa4096.pem \
  --salt <original salt> \
  --rollback_index <original value> \
  --prop com.android.build.boot.os_version:15 \
  --prop "com.android.build.boot.fingerprint:<original fingerprint>" \
  --prop com.android.build.boot.security_patch:<original value>
```

⚠️ **Some devices only accept 9008/EDL flashing.** Even when the partition is writable and `dd` can open a write handle, the bootloader still performs extra verification on the normal boot path; only EDL bypasses it. Always back up the original `boot.img` first.


---

## 🐛 Troubleshooting

### Common Issues

#### 1. Compilation Failure

**Possible Causes**:
- Network issues causing dependency download failures
- Source code conflicts
- Insufficient memory

**Solutions**:
- Check error messages in Actions logs
- Try re-running the workflow
- Clean cache and recompile


### Log Analysis

#### Viewing Compilation Logs

1. Go to the **Actions** page
2. Click on the corresponding workflow run record
3. Expand each step to view detailed output
4. Pay special attention to error steps

#### Key Log Markers

```
[INFO]    - General information
[SUCCESS] - Successfully completed
[ERROR]   - Error (requires immediate attention)
```

---

## 🔗 Related Resources

- [BakaSU Project](https://github.com/Baka-SU/BakaSU) (formerly ReSukiSU)
- [SUSFS Project](https://gitlab.com/simonpunk/susfs4ksu)
- [AOSP Common Kernel](https://android.googlesource.com/kernel/common)

---

## 📜 License

This project is licensed under the **GPL-3.0** License.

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
