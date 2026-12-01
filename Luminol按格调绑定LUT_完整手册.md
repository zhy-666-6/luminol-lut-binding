# Luminol `lut17` 按格调绑定 LUT —— 完整手册

**一份文件，包含原理、安装、测试、部署、使用、排障与完整补丁。**

| 项目 | 值 |
| --- | --- |
| 目标机型 | Panasonic LUMIX **DC-S5（MC801）**，固件 V2.90 |
| 上游项目 | [LumiMod/Luminol](https://github.com/LumiMod/Luminol)（MIT License） |
| 基线提交 | `ee4103af75c2849d574ec81c9589fac62f62afe0` |
| 产物 | `lut17.s5p`，36,368 B，SHA-256 `7c65c44ae0ea7de17a781fab7e161505166f031b8187bc7de7f0e350e3a8852d` |
| 版本 | 2026-12-01 |

---

## 目录

1. [这个功能解决什么问题](#1-这个功能解决什么问题)
2. [适用前提与安全须知](#2-适用前提与安全须知)
3. [三条安装路线，先选你的](#3-三条安装路线先选你的)
4. [路线 1：免编译（全平台，推荐）](#4-路线-1免编译全平台推荐)
5. [路线 2：源码编译（macOS / Linux）](#5-路线-2源码编译macos--linux)
6. [路线 3：源码编译（Windows）](#6-路线-3源码编译windows)
7. [写入 SD 卡（含各平台坑）](#7-写入-sd-卡含各平台坑)
8. [相机侧操作与使用方法](#8-相机侧操作与使用方法)
9. [故障排查与回退](#9-故障排查与回退)
10. [技术原理](#10-技术原理)
11. [验证证据](#11-验证证据)
12. [附录 A 校验值](#附录-a-校验值)
13. [附录 B 关键固件地址](#附录-b-关键固件地址dc-s5-mc801-v290)
14. [附录 C 开发踩坑清单](#附录-c-开发踩坑清单)
15. [附录 D 完整补丁](#附录-d完整补丁)

---

## 1. 这个功能解决什么问题

原版 `lut17.s5p` 只有**一个全局 LUT 槽位**（`LUT槽位`）。所有照片格调共用同一个 LUT；
`生效格调`（全部 / 仅V-Log自定）只是一个**白名单开关**，决定"哪些格调允许用 LUT"，
**不能给不同格调配不同 LUT**。

**本功能**：让**每一个照片格调**都能绑定**一个独立的 `.S5L`**。

| 能力 | 说明 |
| --- | --- |
| 任意格调可绑 | 标准 / 鲜艳 / 风景 / 人像 / 单色 / Cinelike / **自定1~4** / V-Log … |
| **四个自定互相独立** | 即使都基于同一个基础格调，也能各自绑定不同 LUT |
| 随时改绑 | 在相机里改，断电保留，不用重刷固件 |
| 安全回退 | 「绑定总开关」一关，完全回到原版行为 |
| 失败安全 | 绑定的文件不在卡上 → **跳过 LUT**，绝不套错 |
| 只动 SD 卡 | 不碰机身固件底座，出问题拔卡即回原状 |

### 和「两层 LUT」的区别

`生效格调 = 全部照片格调` **不会**让已绑定的格调套两层。绑定是**替代**全局选择，不是叠加：

```c
// 有绑定就直接返回，根本走不到全局槽位
if (有绑定) return 绑定的那个;
if (全局槽位 > 0) return 全局槽位;
return 0;   // 不套
```

真正存在的"两层调色"是：**相机照片格调（第 1 层）→ LUT（第 2 层）**，这层无法避免。
建议把格调当"底片"用（标准并把对比度/饱和/锐度各 −1，或选「平坦」）。

---

## 2. 适用前提与安全须知

### 2.1 必须满足的前提

- 相机**已经装好 Luminol 底座**：开机 → 菜单 → 设置（扳手）→ 其他，能看到 `Luminol`，
  且「版本显示」为 **`Ver.2.0`**。
- **如果相机还是原厂固件，请不要用本手册** —— 那需要完整刷机流程（服务模式解锁 + 底座刷写），
  风险高得多，应另找部署指南。

### 2.2 绝对不能做的事

| 禁止 | 原因 |
| --- | --- |
| ❌ 任何 SD 卡根目录放 `MC801e.upd` | 会走 mode=3 跳过 Phase C，**永久擦除 128 KiB `eep_adj` 工厂校准** |
| ❌ 格式化用户的卡 | 会清掉整个运行环境 |
| ❌ 在低电量下操作（虽本流程不刷固件） | 养成习惯：≥80% 电量 |
| ❌ 修改 `tools/` 里的安全校验逻辑 | 那是防变砖门禁 |
| ❌ 猜测固件地址 | 附录 B 的地址是在 **DC-S5 MC801 V2.90** 实测的，换机型/固件必须重新探测 |

### 2.3 给 AI 执行的约定

> 如果你是把这个文件交给 AI 执行，请让它遵守：
> - 中文交流；**相机侧物理操作（插卡、开关机、按键）必须让用户做**，需要时停下等待。
> - **写 SD 卡前必须让用户确认目标盘**（展示盘符/卷名/容量/挂载路径）。
> - **macOS 上每次写完卡必须清理 `._*` 边车文件**（Windows 不需要）。
> - 构建或测试有任何 FAIL 就停止并报告，**不要跳过测试**。
> - 地址不许猜；不确定就停下来问。

---

## 3. 三条安装路线，先选你的

| 你的情况 | 走哪条 | 耗时 |
| --- | --- | --- |
| **只想用，不想编译**（99% 的人） | [路线 1](#4-路线-1免编译全平台推荐) —— 直接拷编译好的插件 | 2 分钟 |
| macOS / Linux，想自己编译 | [路线 2](#5-路线-2源码编译macos--linux) | 20 分钟 |
| Windows，想自己编译 | [路线 3](#6-路线-3源码编译windows) | 30 分钟 |

三条路最终都要走 [第 7 节 写卡](#7-写入-sd-卡含各平台坑) 和 [第 8 节 相机操作](#8-相机侧操作与使用方法)。

---

## 4. 路线 1：免编译（全平台，推荐）

不需要任何工具链。

### 4.1 校验插件文件

**macOS / Linux**

```bash
shasum -a 256 lut17.s5p
# 期望：7c65c44ae0ea7de17a781fab7e161505166f031b8187bc7de7f0e350e3a8852d
```

**Windows（PowerShell）**

```powershell
Get-FileHash .\lut17.s5p -Algorithm SHA256
```

对不上就别用（文件损坏或被改过）。

### 4.2 复制进卡

**macOS / Linux**

```bash
# 先备份旧插件（可回退）
cp "/Volumes/<卡名>/MODS/lut17.s5p" ~/lut17.old.s5p
# 覆盖
cp lut17.s5p "/Volumes/<卡名>/MODS/lut17.s5p"
sync
```

**Windows（PowerShell）**

```powershell
Copy-Item D:\MODS\lut17.s5p D:\lut17.old.s5p     # 备份
Copy-Item .\lut17.s5p D:\MODS\lut17.s5p -Force   # 覆盖
```

然后直接跳到 [第 7.3 节](#73-macos-必须清理-_边车文件) 做清理（仅 macOS 需要）。

---

## 5. 路线 2：源码编译（macOS / Linux）

### 5.1 环境

```bash
uname -s && uname -m
python3 -V          # 需要 3.10+
node -v             # 需要 >= 20.15
arm-none-eabi-gcc --version
gcc --version
```

缺工具链：

```bash
# macOS
brew install arm-none-eabi-gcc libusb qemu
# Debian / Ubuntu
sudo apt install gcc-arm-none-eabi libnewlib-arm-none-eabi libusb-1.0-0-dev qemu-system-arm
```

### 5.2 取源码并固定提交

```bash
git clone https://github.com/LumiMod/Luminol.git
cd Luminol
git checkout ee4103af75c2849d574ec81c9589fac62f62afe0
git rev-parse HEAD    # 必须是 ee4103af75c2849d574ec81c9589fac62f62afe0
```

### 5.3 虚拟环境

```bash
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
./.venv/bin/pip check          # 期望 No broken requirements found.
```

### 5.4 写入并应用补丁

补丁全文在 [附录 D](#附录-d完整补丁)。整段复制：

```bash
cat > lut17-style-binding.patch <<'PATCH_EOF'
（粘贴附录 D 中 PATCH_EOF 之间的全部内容）
PATCH_EOF
```

**必须校验**（防止复制丢行）：

```bash
shasum -a 256 lut17-style-binding.patch
# 期望：6d88602d20f9fc869203572b2605c1c544b436b339fb7a04420e91a589b33be8
```

哈希不对就重新复制，**不要硬来**。

应用：

```bash
git apply lut17-style-binding.patch
git status --short
# 期望只有 3 行：
#  M plugins/lut17.c
#  M tools/run_qemu_suite.py
#  M tools/test_lut17_qemu.py
```

### 5.5 构建

```bash
./.venv/bin/python tools/build_devkit.py --mod-only
```

**必须看到**：

```
[PASS] Gate 3 [plugin:lut17.s5p]: payload≈34,176 B, bss≈32,348 B,
       relocs≈540, NEON-VFPv4=OPT-IN(softfp), Zero-ARM-BLX=OK, max_stack=440 B
 ALL 5/5 DEVKIT GATES PASSED
```

产物自检：

```bash
shasum -a 256 out/mods/lut17.s5p
# 期望：7c65c44ae0ea7de17a781fab7e161505166f031b8187bc7de7f0e350e3a8852d
```

> 若哈希不同但门禁全 PASS：通常是 `arm-none-eabi-gcc` 版本差异导致的机器码不同，
> **不影响功能，只要 Gate 3 与 Test 9 通过即可用**。

> 若报 `Safe-Updater v2 baseline not found`，用官方固件生成一次基线：
> ```bash
> ./.venv/bin/python tools/build_devkit.py --official /path/to/S5___V29.bin --mod-only
> ```
> （需要松下官方 DC-S5 V2.9 固件，自行从松下官网下载并接受许可）

### 5.6 测试

```bash
# 只跑 lut17 套件（含本功能的 Test 9）
./.venv/bin/python tools/run_qemu_suite.py --only lut17
```

**必须看到**：`[PASS] QEMU Test 9 (Per-Style LUT Binding …)` 与 `All 9/9 … PASSED`

```bash
# 全量 L2 回归（可选但建议）
./.venv/bin/python tools/run_qemu_suite.py --tier l2

# 预检
./.venv/bin/python tools/doctor.py     # 期望 12 PASS / 0 FAIL
```

Test 9 的第 3 条断言是本功能的核心：
**同基础格调的「自定2」不受「自定1」绑定影响** —— 这条不过就说明补丁没生效。

---

## 6. 路线 3：源码编译（Windows）

> ⚠️ 以下依据项目代码的跨平台适配（`os.name == "nt"` 分支、`.exe` 探测、L2 走 TCP 而非 UNIX socket）编写，
> **未在 Windows 实机验证**。因此**优先建议走路线 1**。

### 6.1 安装

| 软件 | 说明 |
| --- | --- |
| **Python 3.10+** | python.org，勾选 *Add python.exe to PATH* |
| **Node.js 20.15+** | nodejs.org LTS |
| **ARM GNU Toolchain**（arm-none-eabi） | developer.arm.com → Windows x86_64 安装包，勾选加入 PATH |
| **MSYS2 + MinGW-w64 GCC** | Gate 2 主机单测直接调用 `gcc`，必须有 |
| **Git for Windows** | 提供 `git` / `bash` |
| **QEMU for Windows**（可选） | 想跑 L2 仿真时用 |

验证（在 **Git Bash** 里）：

```bash
python --version && node -v && arm-none-eabi-gcc --version && gcc --version && git --version
```

### 6.2 构建（Git Bash）

```bash
git clone https://github.com/LumiMod/Luminol.git
cd Luminol
git checkout ee4103af75c2849d574ec81c9589fac62f62afe0

python -m venv .venv
./.venv/Scripts/python.exe -m pip install -r requirements.txt
```

> Windows 的虚拟环境在 `.venv/Scripts/`，不是 `.venv/bin/`。

补丁写入与校验同 5.4，然后：

```bash
git apply lut17-style-binding.patch
./.venv/Scripts/python.exe tools/build_devkit.py --mod-only
```

产物在 `out/mods/lut17.s5p`，校验：

```powershell
Get-FileHash .\out\mods\lut17.s5p -Algorithm SHA256
```

### 6.3 Windows 上的测试现实

| 测试 | Windows 可用性 |
| --- | --- |
| Gate 3 静态审计（栈/FPU/BLX/8.3） | ✅ 可用 |
| **L2 插件测试**（`run_qemu_suite.py --only lut17`） | ✅ 可用（L2 走 TCP，需装 QEMU for Windows） |
| **L3 全启动链**（`pvc03v`） | ❌ **不可行**（需自编译定制 QEMU 8.2.2 + `AF_UNIX` 带外通道） |

找不到 QEMU 时：

```bash
export S5_QEMU="C:/Program Files/qemu/qemu-system-arm.exe"
```

**L3 跳过不影响本功能的正确性**（本功能已在 macOS 上完成 L0–L3 全量验证）。

---

## 7. 写入 SD 卡（含各平台坑）

### 7.0 共同前置：确认目标盘

**这一步必须让用户确认。**

```bash
# macOS
diskutil list external physical
# Linux
lsblk
```

```powershell
# Windows
Get-Volume | Where-Object { $_.DriveType -eq 'Removable' } | Select DriveLetter, FileSystemLabel, FileSystem, Size
```

把「设备名 / 卷名 / 容量 / 挂载路径」展示给用户，**用户确认后**才继续。

安全检查：卡根目录**不能**有 `MC801e.upd`。

### 7.1 备份旧插件（可回退）

```bash
cp "/Volumes/<卡名>/MODS/lut17.s5p" ~/lut17.old.s5p
```

```powershell
Copy-Item D:\MODS\lut17.s5p D:\lut17.old.s5p
```

### 7.2 写入

```bash
cp out/mods/lut17.s5p "/Volumes/<卡名>/MODS/lut17.s5p"
sync
```

```powershell
Copy-Item .\out\mods\lut17.s5p D:\MODS\lut17.s5p -Force
```

### 7.3 macOS 必须清理 `._` 边车文件

macOS 在 exFAT/FAT 卷上会为带扩展属性的文件生成 `._文件名`，
它既不是 8.3 命名，也会让**相机找不到真文件**。**跳过这步就会失败。**

```bash
cd "/Volumes/<卡名>"
xattr -rc .
find . -name '._*' -delete
find . -name '.DS_Store' -delete
rm -rf .fseventsd
sync
ls -A MODS/      # 期望只看到 LIST.TXT 和 6 个 .s5p，没有 ._ 开头
```

### 7.4 Windows 说明

- **不需要**清理 `._*`（那是 macOS 机制，Windows 不产生）。
- 卡根目录可能出现 `System Volume Information` / `$RECYCLE.BIN`：它们在**根目录**、
  不在 `MODS\` 或 `LUT\` 里，相机不扫描根目录未知文件夹，**无害**。
- 不要用「格式化」。
- 复制完务必「安全删除硬件」。

### 7.5 校验与审计

```bash
# 哈希必须一致
shasum -a 256 "/Volumes/<卡名>/MODS/lut17.s5p" out/mods/lut17.s5p

# 项目自带审计，必须 PASS 且 FAIL=0
./.venv/bin/python tools/deploy_sd.py audit --target "/Volumes/<卡名>"
```

```powershell
# Windows
Get-FileHash D:\MODS\lut17.s5p -Algorithm SHA256
```

**期望**：`Summary: PASS (FAIL=0, WARN=0)`

### 7.6 弹出

```bash
diskutil eject "/Volumes/<卡名>"        # macOS
umount /media/<卷名>                    # Linux
```

Windows：任务栏「安全删除硬件并弹出媒体」。

---

## 8. 相机侧操作与使用方法

### 8.1 启动（必须重启一次）

1. SD 卡插入**卡槽 1**（机身右侧上方）
2. 电源 `OFF` → 等 2 秒 → `ON`
   —— 插件在启动时扫描 `LUT/` 和绑定表，**不重启看不到变化**
3. `MENU/SET` → **设置（扳手）** → **其他** → 应看到 **`Luminol`**
4. 进 `Luminol` → **`LUT`** 页 → 翻到最底部，应看到 6 个新项：

```
绑定总开关        开
目标LUT           1 xxx.S5L
绑定当前格调      执行 >
解绑当前格调      执行 >
清空全部绑定      执行 >
已绑定            未绑定 · 当前格调=0x0000
```

### 8.2 给某个格调绑定 LUT

1. **在取景画面**把照片格调切到目标格调（例如「自定1」）
   > ⚠️ **必须先在取景切、后进菜单**。菜单打开时相机把格调变量清零，插件读不到。
2. `MENU/SET` → 设置 → 其他 → `Luminol` → `LUT`
3. `目标LUT` → 选到想要的 LUT
4. `绑定当前格调` → 按 `MENU/SET`
5. `已绑定` 行出现 `N项 001E>002.S5L` 即成功

### 8.3 格调键对照（DC-S5 V2.90 真机实测）

| 格调 | 键 |
| --- | --- |
| 标准 | `0000` |
| **自定1** | **`001E`** |
| **自定2** | **`001F`** |
| **自定3** | **`0020`** |
| **自定4** | **`0021`** |

键 = `(基础格调 << 8) | 菜单槽位索引`。
**四个自定即使都基于「标准」，键也不同，因此可以各自绑定不同 LUT。**

### 8.4 生效规则

| 情况 | 行为 |
| --- | --- |
| 该格调有绑定 | 用它自己的 LUT（**绕过** `生效格调` 白名单） |
| 该格调没绑定 | 用全局 `LUT槽位` |
| 全局 `LUT槽位` = 「关闭 (直通)」 | 没绑定的格调**完全不套** LUT |
| 绑定的文件不在卡上 | 该格调**跳过** LUT（不会套错） |
| `绑定总开关` = 关 | 完全回到原版行为 |

绑定表存在卡上 KV（`S5_UD_A/B.BIN`，A/B 双槽 + CRC32），**断电不丢**，最多 12 个格调。

### 8.5 常用配置示例

| 格调 | 建议 LUT |
| --- | --- |
| 自定1 | 富士 CC |
| 自定2 | 富士 NC |
| 自定3 | 理光负片 |
| 自定4 | 理光正片 |
| （全局槽位） | 其它想临时试的 |

---

## 9. 故障排查与回退

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 菜单里没有 `Luminol` | 卡没读到 | 确认卡在卡槽 1、`S5_DK.BIN` 在根目录 |
| LUT 页没有 6 个新项 | 插件没更新 / 没重启 | 核对卡上 `lut17.s5p` 哈希；开关机一次 |
| `已绑定` 显示 `当前格调=0x0000` | 没在取景画面切过格调 | 回取景切一次格调，再进菜单 |
| 绑定了但拍照没效果 | `启用直出LUT` 关了 / `LUT强度`=0 | 检查这两项 |
| 取景画面没 LUT | `取景ISP同步` 默认**关** | 打开它 |
| 提示「无可用S5L」 | `LUT/` 无 `.S5L` / 非 8.3 命名 / 卡上有 `._*` | 按 7.3 清理；确认文件名形如 `001.S5L` |
| 提示「S5L CRC32 校验失败」 | 文件传坏 | 重新转换/复制 |
| 切格调后套错 LUT | 不应发生（设计上缺失就跳过） | 检查 `已绑定` 里的文件名是否仍存在 |
| 相机反复重启 | 底座熔断保护 | 连续 2 次异常自动进 safe_mode；拔卡即回原厂 |

### 回退

```bash
cp ~/lut17.old.s5p "/Volumes/<卡名>/MODS/lut17.s5p"
```

```powershell
Copy-Item D:\lut17.old.s5p D:\MODS\lut17.s5p -Force
```

或把 `MODS/LIST.TXT` 里 `lut17.s5p` 那行前面加 `#`（该插件就不加载了）。

---

## 10. 技术原理

### 10.1 问题：`0x08CC1864` 只有"基础格调"

项目原本用 `ADDR_PHOTO_STYLE = 0x08CC1864`。真机实测发现：

> 给「标准」绑定 LUT 后，**以「标准」为基础建立的「自定1」也套了同一个 LUT**。

分别选中「标准」和「自定1」读数**完全相同** —— 因为相机把"自定N"当作基于某个基础格调的预设，
选中时只把参数载入，`0x08CC1864` 里始终是**基础格调**，不带"我是自定N"的信息。

### 10.2 探测方法（可复现，换机型也适用）

不要靠猜，用运行时快照定位：

1. 在 **LV 钩子**（`lut17_lv_style_gate`，`0x066AE7C4` 的 BL hook）里，每次调用读
   `0x08CC1800` 起 **256 字节**，与上一份比对，不同就存进 8 槽环形缓冲；
2. 加一个 `S5_UI_ACTION` 按钮，把环形缓冲写成 2 KB 文件（如 `A:\STYDMP.BIN`）；
3. 在**取景画面**依次切换 5 个格调（标准 → 自定1..4），每个停 3 秒；
4. 导出文件，逐字节 diff。

> **注意**：菜单打开时 `0x08CC1864` 会变 0，所以快照必须在**取景画面**产生。
> 代码里缓冲必须是 **static**（栈上限 1024 B，不能放 2 KB 数组在栈上）。

代码骨架：

```c
#define PROBE_BASE    0x08CC1800u
#define PROBE_BYTES   256u
#define PROBE_SLOTS   8u
typedef struct { uint8_t used, style, pad[6]; uint8_t raw[PROBE_BYTES]; } ProbeRec;
static ProbeRec s_probe[PROBE_SLOTS];
static uint32_t s_probe_count;
static uint8_t  s_probe_out[8u + PROBE_SLOTS * (8u + PROBE_BYTES)];  /* static, 勿放栈 */

static void probe_capture(void) {
    const volatile uint8_t *src = (const volatile uint8_t *)(uintptr_t)PROBE_BASE;
    if (s_probe_count > 0u) {
        const ProbeRec *last = &s_probe[(s_probe_count - 1u) % PROBE_SLOTS];
        uint32_t k = 0u;
        while (k < PROBE_BYTES && last->raw[k] == src[k]) ++k;
        if (k == PROBE_BYTES) return;      /* 无变化不占槽 */
    }
    ProbeRec *r = &s_probe[s_probe_count % PROBE_SLOTS];
    r->used = 1u;
    for (uint32_t i = 0u; i < PROBE_BYTES; ++i) r->raw[i] = src[i];
    s_probe_count++;
}
/* 在 lut17_lv_style_gate() 里调用 probe_capture(); */
```

### 10.3 结论：`0x08CC185A` = 菜单槽位索引

DC-S5（MC801 V2.90）实机，8 份快照逐字节比对：

| 快照 | **`0x08CC185A`** | `0x08CC1864` |
| --- | ---: | ---: |
| 标准 | **0x00** | 0x00 |
| 自定1 | **0x1E** | 0x00 |
| 自定2 | **0x1F** | 0x00 |
| 自定3 | **0x20** | 0x00 |
| 自定4 | **0x21** | 0x00 |

- `0x08CC1864` = **基础格调**（自定继承其基础格调的值）
- `0x08CC185A` = **菜单槽位索引**（内置格调 0x00，自定1~4 = 0x1E~0x21）

**所以绑定键必须是组合键**，否则同基础格调的多个自定无法区分。

### 10.4 实现

```c
#define ADDR_PHOTO_STYLE  0x08CC1864u   /* 基础格调 */
#define ADDR_PHOTO_SLOT   0x08CC185Au   /* 菜单槽位索引 */

static uint16_t current_style_key(void) {
    uint8_t base = *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_STYLE;
    uint8_t slot = *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_SLOT;
    return (uint16_t)(((uint16_t)base << 8) | (uint16_t)slot);
}

#define LUT17_BIND_MAX  12u
typedef struct {
    uint16_t key;        /* (基础格调<<8)|槽位；0 = 空槽 */
    char     fname[13];  /* 绑定的 .S5L 严格 8.3 文件名 */
    char     pad;
} S5BindSlot;
```

**按文件名而不是索引存**：卡上 LUT 增删/重排不会让绑定错位；
反过来说，**换掉某个文件的内容，绑定会自动用上新内容**（很实用）。

**解析优先级**：

```
1) 该 key 有绑定            -> 用绑定的 LUT（并绕过「生效格调」白名单）
2) 无绑定                   -> 用全局 LUT槽位 s_mode
3) 全局槽位为 0             -> 该格调不套 LUT
4) 绑定存在但文件不在卡上    -> 明确跳过 LUT（绝不套错）
```

**单缓冲"换装"策略**（重要取舍）：没有做多 LUT 同时缓存，而是一个缓冲 + 切格调时重读文件。

```c
static int sync_lut_for_style(uint16_t key) {
    uint8_t want = resolve_lut_for_style(key);
    if ((int32_t)want == s_act_lut) return want != 0;
    s_beef_ready = 0u; s_lv_pending_dirty = 1u;
    if (want == 0u) { /* 关闭 */ }
    else if (load_catalog_s5l(want - 1)) { rebuild_active_lut(); s_act_lut = want; return 1; }
    else { /* 失败 -> 跳过本帧，不清空上次状态 */ }
    return 0;
}
```

理由：像素热循环里到处是 `s_lut_buf->ycbcr` 引用，改多缓冲要动几十处关键路径，风险大；
而"换装"只在**格调切换时发生一次**（17³ 22 KB / 33³ 147 KB，几十毫秒），日常拍摄感知不到。

**持久化**：KV BLOB，键名 `"BIND"`，格式 v2（magic `LBN2`）：

```
[0..3] 'L','B','N','2'   [4] 槽数   然后每项 16 B: [key_lo][key_hi][fname 13B][pad]
```

**UI**：L1「LUT」页末尾新增 6 项。

> ⚠️ **刻意不新建 L2 子页**：`lut17` 的 LUT 页原本是 L1-only（作者有意隐藏侧栏换宽布局），
> 新增 L2 会改变菜单按键层级，并会让上游 `verify_qemu.py` Test 10（导航/模态框回归）失败。

| 项 | 类型 | 说明 |
| --- | --- | --- |
| `绑定总开关` | TOGGLE（持久化） | 关 → 完全回退原版行为 |
| `目标LUT` | INT（持久化） | 要绑定的 LUT 序号 |
| `绑定当前格调` | ACTION | 把「最近一次取景/拍照的格调」绑到目标 LUT |
| `解绑当前格调` | ACTION | 取消当前格调绑定 |
| `清空全部绑定` | ACTION | 清空 |
| `已绑定` | INFO（500ms 刷新） | 显示 `N项 001E>002.S5L …` |

**为什么要"最近格调"**：菜单打开时 `0x08CC1864` 归零，无法实时读取。
插件在 LV 钩子与 CDU 钩子里持续记 `s_seen_style`，绑定动作使用这个值。

### 10.5 已知限制

| 限制 | 说明 |
| --- | --- |
| 绑定上限 12 个格调 | `LUT17_BIND_MAX`，超出提示"绑定表已满" |
| 同时只缓存 1 个 LUT | 切格调时重读文件；33³（147 KB）切换多几十毫秒 |
| 绑定按 8.3 文件名 | 改名/删除会使绑定失效（此时该格调跳过 LUT，不会套错） |
| 槽位索引依赖固件 | `0x08CC185A` 在 **MC801 V2.90** 实测；换固件/机型需重新探测 |
| 菜单内无法实时读格调 | 必须先在取景画面切格调，再进菜单绑定 |

---

## 11. 验证证据

### 11.1 静态门禁与测试

| 项目 | 结果 |
| --- | --- |
| Gate 3 插件审计 | PASS：payload 34,176 B、bss 32,348 B、relocs 540、`max_stack = 440 B`、Zero-ARM-BLX OK |
| `lut17` 套件 | **9/9 PASS**（含新增 Test 9） |
| 全量 QEMU 矩阵 | **10/10 套件 PASS**（core / neon / vpatch / lut17 / sfx / menubg / lidareye / devlink / pvc03v / deploy），87.66 s |
| `doctor.py` | 12 PASS / 0 FAIL |

### 11.2 Test 9 覆盖的场景

1. 白名单关闭 + 无绑定 → 跳过 LUT
2. **自定1 绑定 002 → 生效**
3. **同基础格调的「自定2」不受自定1 绑定影响 → 仍然跳过**（核心断言）
4. 自定2 独立绑 003 → 生效且与自定1 不同
5. 切回自定1 → 仍其自身绑定
6. 总开关关闭 → 完全回退白名单
7. 白名单全开 + 已绑定 → **仍然只套一层 LUT**
8. 绑定文件缺失 → 跳过而非套错

### 11.3 可复现性

在**全新克隆**的 `ee4103a` 上 `git apply` 本补丁后执行 `build_devkit.py --mod-only`，
产出的 `lut17.s5p` 与本手册给出的 SHA-256 **逐字节相同**。

### 11.4 真机验证

4 个自定槽位键值实测为 **`001E` / `001F` / `0020` / `0021`**，
各自独立绑定不同 LUT、互不干扰；基础格调（标准）不受自定绑定影响。

---

## 附录 A：校验值

| 项目 | 值 |
| --- | --- |
| 基线提交 | `ee4103af75c2849d574ec81c9589fac62f62afe0` |
| `lut17.s5p` | 36,368 B，SHA-256 `7c65c44ae0ea7de17a781fab7e161505166f031b8187bc7de7f0e350e3a8852d` |
| 补丁 SHA-256 | `6d88602d20f9fc869203572b2605c1c544b436b339fb7a04420e91a589b33be8` |
| 改动量 | 3 文件，+506 / −8 行 |
| 插件审计 | payload 34,176 B / bss 32,348 B / relocs 540 / max_stack 440 B |

---

## 附录 B：关键固件地址（DC-S5 MC801 V2.90）

| 地址 | 含义 |
| --- | --- |
| `0x08CC1864` | 照片格调**基础**（项目原有 `ADDR_PHOTO_STYLE`） |
| **`0x08CC185A`** | **菜单槽位索引**（本功能新增；内置=0x00，自定1~4=0x1E~0x21） |
| `0x066AE7C4` | Live View 格调门控 BL（LV 钩子） |
| `0x06890D38` / `0x0677A6E6` | CDU JPEG 编码入口（直出钩子） |

---

## 附录 C：开发踩坑清单

1. **绑定不能用 `0x08CC1864`** —— 它只有基础格调，"自定1"和它基于的"标准"取值相同。
2. **不要在 `lut17` 的 LUT 页新建 L2 子页** —— 会改变菜单导航层级，上游 `verify_qemu.py` Test 10 会失败。
3. **QEMU 逐位比对要先关 `dither`** —— 抖动会让 17³ 恒等 LUT 出现约 1.4% 的 ±1 差异。
4. **首帧有冷启动差异**（SMP/缓存预热）—— 逐位比对前先跑一帧预热并丢弃。
5. **macOS 写卡必清 `._*`**；Windows 反之不需要。
6. **改完 `plugins/lut17.c` 必须重新 `build_devkit.py`** —— 否则 QEMU 测试跑的还是旧二进制，
   会浪费大量时间排查（我踩过）。
7. **Windows 虚拟环境在 `.venv/Scripts/`**，不是 `.venv/bin/`。

---

## 附录 D：完整补丁

> 复制 `PATCH_EOF` 之间的全部内容，写入文件后 `shasum -a 256` 应为
> `6d88602d20f9fc869203572b2605c1c544b436b339fb7a04420e91a589b33be8`。
> 这是相对 `ee4103af75c2849d574ec81c9589fac62f62afe0` 的合并补丁，改动 3 个文件 / +506 −8 行。

````text
PATCH_EOF
diff --git a/plugins/lut17.c b/plugins/lut17.c
index 32a0c0b..b1ed8c0 100644
--- a/plugins/lut17.c
+++ b/plugins/lut17.c
@@ -39,7 +39,8 @@
 #define VA_LV_LUT_APPLY_CALL   0x066AE7DCu /* BL 0x066AE6BC (Sole lv_lut_apply callsite inside 0x066AE6EC) */
 #define FN_LV_LUT_APPLY        0x066AE6BDu /* Thumb |1 */
 
-#define ADDR_PHOTO_STYLE       0x08CC1864u
+#define ADDR_PHOTO_STYLE       0x08CC1864u /* 基础格调（自定槽位继承基础格调 -> 与基础格调同值） */
+#define ADDR_PHOTO_SLOT        0x08CC185Au /* 菜单槽位索引：标准=0x00，自定1..4=0x1E..0x21（真机实测） */
 #define ADDR_LUT_SLOT_U8       0x08CC576Au
 #define ADDR_LCD_VA_EN_U8      0x08CC576Bu
 #define ADDR_HDMI_VA_EN_U8     0x08CC576Cu
@@ -225,6 +226,39 @@ static int32_t          s_stamp_fmt   = 0;   /* 0=OFF, 1..6 = Retro Quartz Red D
 static int32_t          s_stamp_size  = 1;   /* 0=Small, 1=Medium(default), 2=Large */
 static int32_t          s_smp_en      = 1;   /* 3-Core SMP multi-threading (toggleable for A/B) */
 
+/* ============================================================================
+ * Per-Photo-Style LUT Binding ("格调绑定")
+ *
+ * 每个照片格调（0x08CC1864 的值）可绑定一个独立的 .S5L。绑定按 8.3 文件名存储，
+ * 因此 SD 卡 LUT 目录增删/重排不会让绑定错位。未绑定的格调回退到全局 LUT槽位
+ * (s_mode)；「绑定总开关」关闭时行为与旧版完全一致（只走 s_mode）。
+ *
+ * 菜单打开时 0x08CC1864 会被清零，因此绑定动作使用「最近一次取景/拍照观察到的
+ * 格调」s_seen_style —— 由 LV / CDU 钩子持续更新。
+ * ============================================================================ */
+#define LUT17_BIND_MAX      12u
+#define LUT17_STYLE_NONE    0xFFu
+#define LUT17_ACT_LUT_UNSET (-1)
+
+typedef struct {
+    uint16_t key;       /* 组合键 = (基础格调 << 8) | 菜单槽位索引；0 = 空槽 */
+    char     fname[13]; /* 绑定的 .S5L 严格 8.3 文件名；"\0" = 空槽 */
+    char     pad;       /* 补齐 16 字节 */
+} S5BindSlot;
+
+static S5BindSlot       s_bind[LUT17_BIND_MAX];
+static int32_t          s_bind_on    = 1;   /* 绑定总开关（默认开：未绑定时行为不变） */
+static int32_t          s_bind_sel   = 0;   /* UI「目标LUT」1-based；0 = 未选 */
+static uint16_t         s_seen_style = 0u;  /* 最近一次取景/拍照的 (基础格调<<8)|槽位；0 = 未记录 */
+static int32_t          s_act_lut    = LUT17_ACT_LUT_UNSET; /* 已加载 LUT 索引(1-based)；0=未加载 */
+static S5KvHandle       s_kv         = S5_KV_INVALID_HANDLE;
+
+static uint16_t current_style_key(void);
+static void     bind_reset(void);
+static int      bind_slot_of_style(uint16_t key);
+static uint8_t  resolve_lut_for_style(uint16_t key);
+static int      sync_lut_for_style(uint16_t key);
+
 /* Runtime telemetry & Pass-2 rate-control deduplication */
 static uint8_t          s_lut_ready        = 0u;
 static uint8_t          s_lut_grid         = 17u; /* 17 or 33 */
@@ -620,11 +654,27 @@ static int photo_style_matches(uint32_t style) {
            (style >= 0x1Eu && style <= 0x27u);
 }
 
+static uint16_t current_style_key(void) {
+    uint8_t base = *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_STYLE;
+    uint8_t slot = *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_SLOT;
+    return (uint16_t)(((uint16_t)base << 8) | (uint16_t)slot);
+}
+
+/* 该格调是否被显式绑定（绑定优先于「生效格调」白名单） */
+static int style_has_binding(uint32_t style) {
+    (void)style;
+    return s_bind_on && bind_slot_of_style(current_style_key()) >= 0;
+}
+
 static int lv_lut_should_enable(uint32_t style) {
-    return s_lv_sync && s_enabled && s_mode != MODE_OFF &&
+    uint8_t want = resolve_lut_for_style(current_style_key());
+    if (want == 0u)
+        return 0;
+    return s_lv_sync && s_enabled &&
            s_strength > 0 && s_beef_ready &&
            s_beef_act[0] == 0xBEEFu && s_beef_act[1] == 1u &&
-           photo_style_matches(style);
+           (photo_style_matches(style) || style_has_binding(style)) &&
+           (int32_t)want == s_act_lut;
 }
 
 static void lv_bind_slot1_beef(void) {
@@ -925,6 +975,7 @@ static void apply_current_mode(void) {
     if (s_catalog_cnt == 0u) {
         s_mode = MODE_OFF;
         s_lut_ready = 0u;
+        s_act_lut = 0;
         str_copy(s_active_title, "无可用S5L", sizeof(s_active_title));
         sync_liveview_isp();
         return;
@@ -932,6 +983,7 @@ static void apply_current_mode(void) {
 
     if (s_mode == MODE_OFF) {
         s_lut_ready = 0u;
+        s_act_lut = 0;
         str_copy(s_active_title, "关闭", sizeof(s_active_title));
         sync_liveview_isp();
         return;
@@ -944,13 +996,142 @@ static void apply_current_mode(void) {
 
     if (load_catalog_s5l((uint32_t)(s_mode - 1))) {
         rebuild_active_lut();
+        s_act_lut = s_mode;
     } else {
         s_lut_ready = 0u;
+        s_act_lut = 0;
         str_copy(s_active_title, "SD加载失败", sizeof(s_active_title));
     }
     sync_liveview_isp();
 }
 
+/* ============================================================================
+ * Per-Photo-Style LUT Binding — helpers
+ * ============================================================================ */
+
+static void bind_reset(void) {
+    for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+        s_bind[i].key = 0u;
+        s_bind[i].fname[0] = '\0';
+        s_bind[i].pad = 0;
+    }
+}
+
+static int bind_slot_of_style(uint16_t key) {
+    if (key == 0u)
+        return -1;
+    for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+        if (s_bind[i].fname[0] != '\0' && s_bind[i].key == key)
+            return (int)i;
+    }
+    return -1;
+}
+
+static int catalog_index_by_fname(const char *fname) {
+    if (fname == 0 || fname[0] == '\0')
+        return 0;
+    for (uint32_t i = 0u; i < s_catalog_cnt; ++i) {
+        const char *a = s_catalog[i].fname;
+        const char *b = fname;
+        while (*a != '\0' && *a == *b) { ++a; ++b; }
+        if (*a == '\0' && *b == '\0')
+            return (int)(i + 1u);
+    }
+    return 0;
+}
+
+/* 解析某格调应使用的 LUT 索引（1-based）；0 = 该格调不使用 LUT */
+static uint8_t resolve_lut_for_style(uint16_t key) {
+    if (s_bind_on) {
+        int slot = bind_slot_of_style(key);
+        if (slot >= 0) {
+            int idx = catalog_index_by_fname(s_bind[slot].fname);
+            if (idx > 0)
+                return (uint8_t)idx;
+            return 0u; /* 绑定存在但文件已不在卡上 -> 明确不用 LUT，避免套错 */
+        }
+    }
+    if (s_mode > 0 && s_mode <= (int32_t)s_catalog_cnt)
+        return (uint8_t)s_mode;
+    return 0u;
+}
+
+/* 让「已加载的 LUT」与给定格调所需一致；返回 1 = 可用 */
+static int sync_lut_for_style(uint16_t key) {
+    uint8_t want = resolve_lut_for_style(key);
+    if ((int32_t)want == s_act_lut)
+        return (want != 0u && s_lut_ready && s_beef_ready) ? 1 : 0;
+
+    s_beef_ready = 0u;
+    s_lv_pending_dirty = 1u;
+
+    if (want == 0u) {
+        s_act_lut = 0;
+        s_lut_ready = 0u;
+        str_copy(s_active_title, "关闭", sizeof(s_active_title));
+        return 0;
+    }
+    if (load_catalog_s5l((uint32_t)(want - 1))) {
+        rebuild_active_lut();
+        s_act_lut = (int32_t)want;
+        return 1;
+    }
+    s_lut_ready = 0u;
+    s_act_lut = 0;
+    str_copy(s_active_title, "SD加载失败", sizeof(s_active_title));
+    return 0;
+}
+
+/* ---- 绑定表持久化（KV BLOB："BIND" v2，每项 {key u16 LE, fname[13], pad}） ---- */
+#define LUT17_BIND_HDR_BYTES  5u
+#define LUT17_BIND_ENT_BYTES  16u
+
+static void bind_save(void) {
+    if (!s_api || s_kv == S5_KV_INVALID_HANDLE)
+        return;
+    uint8_t buf[LUT17_BIND_HDR_BYTES + LUT17_BIND_MAX * LUT17_BIND_ENT_BYTES];
+    uint32_t n = 0u;
+    buf[n++] = 'L'; buf[n++] = 'B'; buf[n++] = 'N'; buf[n++] = '2';
+    buf[n++] = (uint8_t)LUT17_BIND_MAX;
+    for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+        uint16_t k2 = s_bind[i].key;
+        buf[n++] = (uint8_t)(k2 & 0xFFu);
+        buf[n++] = (uint8_t)(k2 >> 8);
+        for (uint32_t k = 0u; k < 13u; ++k)
+            buf[n++] = (uint8_t)s_bind[i].fname[k];
+        buf[n++] = 0u;
+    }
+    (void)s_api->kv_set_blob(s_kv, "BIND", buf, n);
+    (void)s_api->kv_flush();
+}
+
+static void bind_load(void) {
+    bind_reset();
+    if (!s_api || s_kv == S5_KV_INVALID_HANDLE)
+        return;
+    uint8_t buf[LUT17_BIND_HDR_BYTES + LUT17_BIND_MAX * LUT17_BIND_ENT_BYTES];
+    uint32_t got = 0u;
+    if (s_api->kv_get_blob(s_kv, "BIND", buf, (uint32_t)sizeof(buf), &got) != S5_KV_OK)
+        return;
+    if (got < LUT17_BIND_HDR_BYTES ||
+        buf[0] != 'L' || buf[1] != 'B' || buf[2] != 'N' || buf[3] != '2')
+        return;   /* v1（1 字节格调）格式直接忽略 */
+    uint32_t cnt = buf[4];
+    if (cnt > LUT17_BIND_MAX)
+        cnt = LUT17_BIND_MAX;
+    uint32_t p = LUT17_BIND_HDR_BYTES;
+    for (uint32_t i = 0u; i < cnt; ++i) {
+        if (p + LUT17_BIND_ENT_BYTES > got)
+            break;
+        s_bind[i].key = (uint16_t)((uint16_t)buf[p] | ((uint16_t)buf[p + 1u] << 8));
+        for (uint32_t k = 0u; k < 13u; ++k)
+            s_bind[i].fname[k] = (char)buf[p + 2u + k];
+        s_bind[i].fname[12] = '\0';
+        s_bind[i].pad = 0;
+        p += LUT17_BIND_ENT_BYTES;
+    }
+}
+
 /* ============================================================================
  * High-Precision 17^3 Direct-YCbCr Tetrahedral + 2x2 Bayer Dithering Kernel
  *
@@ -2448,14 +2629,30 @@ static void lut17_cdu_process(uint8_t site, void *param) {
     rec->dt_ms    = 0u;
 
     int do_stamp = (s_stamp_fmt > 0);
-    int do_lut   = (s_enabled && s_lut_ready && s_lut_buf != 0 && s_strength > 0);
     (void)dual_4c;
 
     uint8_t photo_style = *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_STYLE;
+    uint16_t style_key  = current_style_key();
+    if (style_key != 0u)
+        s_seen_style = style_key;
+
+    /* 按 (基础格调|槽位) 组合键解析 LUT：绑定优先，未绑定回退全局 LUT槽位。 */
+    uint8_t want_lut = resolve_lut_for_style(style_key);
     int style_ok = s_all_styles || (photo_style == 0x0Au) || (photo_style == 0x0Bu) ||
                    (photo_style >= 0x1Eu && photo_style <= 0x27u);
+    if (!style_ok && style_has_binding(photo_style))
+        style_ok = 1;   /* 显式绑定优先于「生效格调」白名单 */
     if (!style_ok)
-        do_lut = 0;
+        want_lut = 0u;
+
+    /* 需要的 LUT 尚未装载时在此换装一次（每个格调切换只发生一次）。
+     * 若装载失败则本帧跳过 LUT —— 绝不把上一个格调的 LUT 套到当前画面。 */
+    if (want_lut != 0u && (int32_t)want_lut != s_act_lut)
+        (void)sync_lut_for_style(style_key);
+    if ((int32_t)want_lut != s_act_lut)
+        want_lut = 0u;
+
+    int do_lut = (want_lut != 0u && s_enabled && s_lut_ready && s_lut_buf != 0 && s_strength > 0);
 
     if (!do_lut && !do_stamp) {
         s_prev[prev_idx].y_va = 0u;
@@ -2768,6 +2965,13 @@ static int lut17_lv_hlg_gate(uint32_t style) {
 /* Live View V-Log style gate hook @ 0x066AE7C4 (BL 0x066A07F4 inside 0x066AE6EC):
  * Allows non-V-Log photo styles to reach the 3D-LUT apply callsite 0x066AE7DC. */
 static int lut17_lv_style_gate(uint32_t style) {
+    (void)style;
+    uint16_t key = current_style_key();
+    if (key != 0u)
+        s_seen_style = key;                      /* 记住最近格调，供「绑定当前格调」使用 */
+    uint8_t want = resolve_lut_for_style(key);
+    if ((int32_t)want != s_act_lut)
+        (void)sync_lut_for_style(key);           /* 格调切换时在此换装对应 LUT */
     if (lv_lut_should_enable(style))
         return 1;
     return s_next_style ? s_next_style(style) : 0;
@@ -2851,6 +3055,8 @@ static int flush_diag_log(void) {
     str_append_u32(s_log_buf, &pos, cap, *(const volatile uint8_t *)(uintptr_t)ADDR_LV_SUPPRESS);
     str_append(s_log_buf, &pos, cap, " sty=");
     str_append_u32(s_log_buf, &pos, cap, *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_STYLE);
+    str_append(s_log_buf, &pos, cap, "/");
+    str_append_u32(s_log_buf, &pos, cap, *(const volatile uint8_t *)(uintptr_t)ADDR_PHOTO_SLOT);
     str_append(s_log_buf, &pos, cap, " vt=");
     str_append_u32(s_log_buf, &pos, cap, *(const volatile uint32_t *)(uintptr_t)ADDR_LCD_VA_TYPE);
     str_append(s_log_buf, &pos, cap, "/");
@@ -3107,6 +3313,141 @@ static void format_status(void *ctx, char *buf, uint32_t max_len) {
     }
 }
 
+/* ============================================================================
+ * Per-Style LUT Binding — UI callbacks
+ * ============================================================================ */
+
+static void set_bind_on(void *ctx, int32_t v) {
+    (void)ctx;
+    s_bind_on = v ? 1 : 0;
+    s_act_lut = LUT17_ACT_LUT_UNSET;   /* 强制下次按格调重新解析并换装 */
+    s_lv_pending_dirty = 1u;
+    if (s_api)
+        s_api->ui_invalidate();
+}
+
+static void set_bind_sel(void *ctx, int32_t v) {
+    (void)ctx;
+    if (v < 0) v = 0;
+    if (v > (int32_t)s_catalog_cnt) v = (int32_t)s_catalog_cnt;
+    s_bind_sel = v;
+}
+
+static void on_bind_current(void *ctx) {
+    (void)ctx;
+    if (!s_api)
+        return;
+    if (!s_bind_on) {
+        s_api->ui_toast("请先打开「绑定总开关」", 1800u);
+        return;
+    }
+    if (s_seen_style == 0u) {
+        s_api->ui_toast("未检测到格调：请先在取景画面切一次照片格调", 2400u);
+        return;
+    }
+    if (s_bind_sel <= 0 || s_bind_sel > (int32_t)s_catalog_cnt) {
+        s_api->ui_toast("请先把「目标LUT」选到有效项", 2200u);
+        return;
+    }
+    const char *fname = s_catalog[(uint32_t)(s_bind_sel - 1)].fname;
+    int slot = bind_slot_of_style(s_seen_style);
+    if (slot < 0) {
+        for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+            if (s_bind[i].fname[0] == '\0') { slot = (int)i; break; }
+        }
+    }
+    if (slot < 0) {
+        s_api->ui_toast("绑定表已满（最多 12 个格调）", 2200u);
+        return;
+    }
+    s_bind[slot].key = s_seen_style;
+    str_copy(s_bind[slot].fname, fname, sizeof(s_bind[slot].fname));
+    bind_save();
+    s_act_lut = LUT17_ACT_LUT_UNSET;
+    s_lv_pending_dirty = 1u;
+    s_api->ui_invalidate();
+    s_api->ui_toast("已绑定当前格调 → 所选 LUT", 1800u);
+}
+
+static void on_unbind_current(void *ctx) {
+    (void)ctx;
+    if (!s_api)
+        return;
+    int slot = bind_slot_of_style(s_seen_style);
+    if (slot < 0) {
+        s_api->ui_toast("当前格调没有绑定", 1600u);
+        return;
+    }
+    s_bind[slot].key = 0u;
+    s_bind[slot].fname[0] = '\0';
+    bind_save();
+    s_act_lut = LUT17_ACT_LUT_UNSET;
+    s_lv_pending_dirty = 1u;
+    s_api->ui_invalidate();
+    s_api->ui_toast("已解绑当前格调", 1600u);
+}
+
+static void on_bind_clear(void *ctx) {
+    (void)ctx;
+    if (!s_api)
+        return;
+    bind_reset();
+    bind_save();
+    s_act_lut = LUT17_ACT_LUT_UNSET;
+    s_lv_pending_dirty = 1u;
+    s_api->ui_invalidate();
+    s_api->ui_toast("已清空全部格调绑定", 1600u);
+}
+
+static void format_bind_sel(void *ctx, char *buf, uint32_t max_len) {
+    (void)ctx;
+    uint32_t pos = 0u;
+    buf[0] = '\0';
+    if (s_catalog_cnt == 0u) {
+        str_copy(buf, "无可用S5L", max_len);
+        return;
+    }
+    if (s_bind_sel <= 0) {
+        str_copy(buf, "未选择", max_len);
+        return;
+    }
+    uint32_t idx = (uint32_t)s_bind_sel;
+    if (idx > s_catalog_cnt) idx = s_catalog_cnt;
+    const S5LutEntry *e = &s_catalog[idx - 1u];
+    str_append_u32(buf, &pos, max_len, idx);
+    str_append(buf, &pos, max_len, " ");
+    str_append(buf, &pos, max_len, e->title[0] ? e->title : e->fname);
+}
+
+static void format_bind_info(void *ctx, char *buf, uint32_t max_len) {
+    (void)ctx;
+    uint32_t pos = 0u;
+    buf[0] = '\0';
+    if (!s_bind_on) {
+        str_copy(buf, "总开关关闭 · 跟随全局LUT槽位", max_len);
+        return;
+    }
+    uint32_t n = 0u;
+    for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+        if (s_bind[i].fname[0] != '\0') n++;
+    }
+    if (n == 0u) {
+        str_append(buf, &pos, max_len, "未绑定 · 当前格调=0x");
+        str_append_hex32(buf, &pos, max_len, (uint32_t)s_seen_style);
+        return;
+    }
+    str_append_u32(buf, &pos, max_len, n);
+    str_append(buf, &pos, max_len, "项 ");
+    for (uint32_t i = 0u; i < LUT17_BIND_MAX; ++i) {
+        if (s_bind[i].fname[0] == '\0') continue;
+        if (pos + 20u >= max_len) break;
+        str_append_hex32(buf, &pos, max_len, (uint32_t)s_bind[i].key);
+        str_append(buf, &pos, max_len, ">");
+        str_append(buf, &pos, max_len, s_bind[i].fname);
+        str_append(buf, &pos, max_len, " ");
+    }
+}
+
 /* ============================================================================
  * Plugin Entry Point (Mandatory .text.s5_plugin_init)
  * ============================================================================ */
@@ -3117,8 +3458,14 @@ int s5_plugin_init(const S5CoreApi *api) {
         return -1;
     s_api = api;
 
+    /* Restore per-style LUT binding table from unified A/B KV (before catalog scan:
+     * bindings are stored by 8.3 filename, resolved against the catalog later). */
+    s_kv = api->kv_open_self();
+    bind_load();
+
     /* Discover all physically present SD *.S5L files (up to 256, zero missing slots!) */
     scan_sd_luts();
+    s_bind_sel = (s_catalog_cnt > 0u) ? 1 : 0;
     s_mode = (s_catalog_cnt > 0u) ? 1 : MODE_OFF;
     apply_current_mode();
 
@@ -3228,6 +3575,45 @@ int s5_plugin_init(const S5CoreApi *api) {
         .ctx = &s_smp_en, .get_val = get_i32, .set_val = set_smp_en,
     };
 
+    /* ---- 格调绑定（L2 子页）---- */
+    static S5UiItemSpec it_bon = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 21u, .kind = S5_UI_TOGGLE,
+        .flags = S5_UI_FLAG_PERSIST | S5_UI_FLAG_HIGHLIGHT_ON,
+        .label = "绑定总开关",
+        .ctx = &s_bind_on, .get_val = get_i32, .set_val = set_bind_on,
+    };
+    static S5UiItemSpec it_bsel = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 22u, .kind = S5_UI_INT,
+        .flags = S5_UI_FLAG_PERSIST | S5_UI_FLAG_HIGHLIGHT_ON,
+        .label = "目标LUT",
+        .int_min = 0, .int_max = 0, .int_step = 1, .int_fast_step = 1,
+        .ctx = &s_bind_sel, .get_val = get_i32, .set_val = set_bind_sel, .format_val = format_bind_sel,
+    };
+    static const S5UiItemSpec it_bact = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 23u, .kind = S5_UI_ACTION,
+        .flags = 0u,
+        .label = "绑定当前格调",
+        .on_action = on_bind_current,
+    };
+    static const S5UiItemSpec it_bunb = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 24u, .kind = S5_UI_ACTION,
+        .flags = 0u,
+        .label = "解绑当前格调",
+        .on_action = on_unbind_current,
+    };
+    static const S5UiItemSpec it_bclr = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 25u, .kind = S5_UI_ACTION,
+        .flags = 0u,
+        .label = "清空全部绑定",
+        .on_action = on_bind_clear,
+    };
+    static const S5UiItemSpec it_binf = {
+        .plugin_fourcc = FOURCC_LUT17, .item_id = 26u, .kind = S5_UI_INFO,
+        .flags = S5_UI_FLAG_LIVE, .refresh_ms = 500u,
+        .label = "已绑定",
+        .format_val = format_bind_info,
+    };
+
     if (api->ui_register_item(l1, &it_en)    < 0) return -10;
     if (api->ui_register_item(l1, &it_mode)  < 0) return -11;
     if (api->ui_register_item(l1, &it_str)   < 0) return -12;
@@ -3240,6 +3626,16 @@ int s5_plugin_init(const S5CoreApi *api) {
     if (api->ui_register_item(l1, &it_log)   < 0) return -17;
     if (api->ui_register_item(l1, &it_smp)   < 0) return -18;
 
+    /* 格调绑定（保持 L1-only 单页布局，不新增 L2 子页以免改变导航层级） */
+    it_bsel.int_max = (int16_t)s_catalog_cnt;
+    it_bsel.int_fast_step = (s_catalog_cnt >= 20u) ? 10 : 1;
+    if (api->ui_register_item(l1, &it_bon)  < 0) return -22;
+    if (api->ui_register_item(l1, &it_bsel) < 0) return -23;
+    if (api->ui_register_item(l1, &it_bact) < 0) return -24;
+    if (api->ui_register_item(l1, &it_bunb) < 0) return -25;
+    if (api->ui_register_item(l1, &it_bclr) < 0) return -26;
+    if (api->ui_register_item(l1, &it_binf) < 0) return -27;
+
     api->log_str("[lut17] initialized (CDU A/B + NEON + 3-Core SMP + PMU Profiler)\n");
     return 0;
 }
diff --git a/tools/run_qemu_suite.py b/tools/run_qemu_suite.py
index bd73d63..537b06d 100755
--- a/tools/run_qemu_suite.py
+++ b/tools/run_qemu_suite.py
@@ -6,7 +6,7 @@ Suites:
     - core   : tools/verify_qemu.py           (14 core/UI/KV/EGL/warm-reboot scenarios)
     - neon   : tools/test_neon_qemu.py        (15 NEON/VFPv4-D32 tests)
     - vpatch : tools/test_vpatch_qemu.py      (6 video spec/bitrate/sanitizer tests)
-    - lut17  : tools/test_lut17_qemu.py       (8 pixel-exact 17^3/33^3 LUT, dedup, estimate-pass + date-stamp tests)
+    - lut17  : tools/test_lut17_qemu.py       (9 pixel-exact 17^3/33^3 LUT, dedup, estimate-pass, per-style binding + date-stamp tests)
   L3 Full-Chain Hardware (-M pvc03v -smp 4):
     - pvc03v : tools/test_pvc03v_fullchain.py (loader1->program->RTOS->960x640 GUI + DRAM/NAND audit)
 
@@ -49,7 +49,7 @@ SUITE_META = (
     ("core",   "L2", "~18s", "14 core/UI/KV/EGL/Safe-Gate/warm-reboot scenarios"),
     ("neon",   "L2", " ~3s", "15 NEON/VFPv4-D32 tests (UI + postboot3 + single-step)"),
     ("vpatch", "L2", " ~3s", "6 video spec/bitrate/6K-guard/0x066B777E sanitizer tests"),
-    ("lut17",  "L2", "~16s", "8 pixel-exact 17^3/33^3 LUT + Pass-2 dedup + estimate-pass + date-stamp tests"),
+    ("lut17",  "L2", "~16s", "9 pixel-exact 17^3/33^3 LUT + dedup + estimate-pass + per-style binding + date-stamp tests"),
     ("sfx",    "L2", " ~5s", "5 28-slot custom WAV SFX + 3.50 MiB PB3 cave + 48kHz streaming + warm-reboot tests"),
     ("menubg", "L2", " ~4s", "5 1.42 MiB PB3 cave zero-copy OpenVG menu wallpaper + make_bg.py + hot-unload tests"),
     ("lidareye","L2"," ~4s", "5 LidarEye (lidareye.s5p) 09_postboot5 S5D gate bypass + USB/PTP spoof tests"),
diff --git a/tools/test_lut17_qemu.py b/tools/test_lut17_qemu.py
index e49fcb7..ec1f5cb 100644
--- a/tools/test_lut17_qemu.py
+++ b/tools/test_lut17_qemu.py
@@ -938,6 +938,108 @@ def main() -> None:
             "k=2 MCU-8 up/down Bayer parity, 6000px stride=18048 tight-pack, CH0/CH1 burst interleave, NV12 st=7): 100% PASS!"
         )
 
+        # --- Scenario 9: Per-Photo-Style LUT Binding（按 (基础格调|槽位) 组合键绑定）---
+        def plugin_sym_off(name: str) -> int:
+            from elftools.elf.elffile import ELFFile
+            with (DEVKIT_ROOT / "build" / "plg_lut17.elf").open("rb") as f:
+                symtab = ELFFile(f).get_section_by_name(".symtab")
+                for s_ in symtab.iter_symbols():
+                    if s_.name == name:
+                        return int(s_["st_value"])
+            raise AssertionError(f"plugin symbol missing: {name}")
+
+        ADDR_BASE_STYLE = 0x08CC1864   # 基础格调
+        ADDR_SLOT_IDX   = 0x08CC185A   # 菜单槽位索引（真机实测：自定1..4 = 0x1E..0x21）
+        BASE_STD = 0x00                # 标准（四个自定都基于它 -> 基础格调相同！）
+        KEY_C1   = (BASE_STD << 8) | 0x1E   # 自定1
+        KEY_C2   = (BASE_STD << 8) | 0x1F   # 自定2（与自定1 同基础格调）
+
+        qb, g, h, c, canvas, key_ = boot_lut17()
+        try:
+            led = vq.read_ledger(g, ledger_addr)
+            base = led["records"][0]["load_base"]
+            assert base, f"plugin load_base missing: {led}"
+
+            def pva(n: str) -> int:
+                return base + plugin_sym_off(n)
+
+            def put_i32(name: str, v: int) -> None:
+                g.wmem(pva(name), struct.pack("<i", v))
+
+            def put_bind(slot: int, style_key: int, fname: str) -> None:
+                blob = struct.pack("<H", style_key) + fname.encode("ascii").ljust(13, b"\x00") + b"\x00"
+                g.wmem(pva("s_bind") + slot * 16, blob)
+
+            def set_style(base_style: int, slot_idx: int) -> None:
+                g.wmem(ADDR_BASE_STYLE, bytes([base_style]))
+                g.wmem(ADDR_SLOT_IDX, bytes([slot_idx]))
+
+            def shoot():
+                g.wmem(Y_ADDR, orig_y)
+                g.wmem(C_ADDR, orig_c)
+                return run_shot(qb, g, h)
+
+            # 统一固定：强度100 / 关抖动 / 全局槽位 = 002 TealOrange（非恒等）
+            put_i32("s_enabled", 1); put_i32("s_strength", 100); put_i32("s_dither", 0)
+            put_i32("s_mode", 2); put_i32("s_bind_on", 1); put_i32("s_act_lut", -1)
+            shoot()   # 预热帧（丢弃）
+
+            # R2 参考：白名单全开 + 全局 002
+            put_i32("s_all_styles", 1); put_i32("s_act_lut", -1)
+            set_style(BASE_STD, 0x1E)
+            r2_y, r2_c = shoot()
+            assert (r2_y, r2_c) != (orig_y, orig_c), "参考 LUT 002 未生效"
+
+            # 9-1. 白名单关闭 + 无绑定 -> 跳过（原样）
+            put_i32("s_all_styles", 0); put_i32("s_act_lut", -1)
+            y_skip, c_skip = shoot()
+            assert (y_skip, c_skip) == (orig_y, orig_c), "白名单外格调仍被套了 LUT（应跳过）"
+
+            # 9A. 自定1 绑定 002 -> 即使白名单关闭也套 LUT
+            put_bind(0, KEY_C1, "002.S5L"); put_i32("s_act_lut", -1)
+            y_b, c_b = shoot()
+            assert (y_b, c_b) == (r2_y, r2_c), "自定1 绑定未生效"
+
+            # 9B. 核心：同基础格调的「自定2」(槽位 0x1F) 必须不受自定1 绑定影响 -> 跳过
+            set_style(BASE_STD, 0x1F); put_i32("s_act_lut", -1)
+            y_c2, c_c2 = shoot()
+            assert (y_c2, c_c2) == (orig_y, orig_c), "同基础格调的自定2 被自定1 的绑定污染了！"
+
+            # 9C. 给自定2 单独绑定 003 -> 生效且与自定1 结果不同
+            put_bind(1, KEY_C2, "003.S5L"); put_i32("s_act_lut", -1)
+            y_c, c_c = shoot()
+            assert (y_c, c_c) != (orig_y, orig_c), "自定2 独立绑定未生效"
+            assert (y_c, c_c) != (r2_y, r2_c), "自定2 应使用 003 而非 002"
+
+            # 9D. 切回自定1 -> 仍是 002（两槽各自独立）
+            set_style(BASE_STD, 0x1E); put_i32("s_act_lut", -1)
+            y_back, c_back = shoot()
+            assert (y_back, c_back) == (r2_y, r2_c), "切回自定1 未恢复其自身绑定"
+
+            # 9E. 总开关关闭 -> 完全回退白名单（两槽都跳过）
+            put_i32("s_bind_on", 0); put_i32("s_act_lut", -1)
+            y_off, c_off = shoot()
+            assert (y_off, c_off) == (orig_y, orig_c), "总开关关闭后未回退白名单逻辑"
+            put_i32("s_bind_on", 1)
+
+            # 9F. 白名单全开 + 已绑定 -> 仍然只套一层（与白名单关闭时逐位相同）
+            put_i32("s_all_styles", 1); put_i32("s_act_lut", -1)
+            y_e, c_e = shoot()
+            assert (y_e, c_e) == (r2_y, r2_c), "生效格调=全部时对已绑定格调产生了第二层 LUT"
+
+            # 9G. 绑定文件缺失 -> 跳过而不是套错
+            put_i32("s_all_styles", 0)
+            put_bind(0, KEY_C1, "099.S5L"); put_i32("s_act_lut", -1)
+            y_miss, c_miss = shoot()
+            assert (y_miss, c_miss) == (orig_y, orig_c), "绑定文件缺失时应跳过 LUT 而不是套错"
+
+            print(
+                "[PASS] QEMU Test 9 (Per-Style LUT Binding by (base|slot) key: 同基础格调的"
+                "自定1/自定2 各自独立绑定 / 改绑即换 / 总开关回退 / 单层不叠加 / 文件缺失跳过): 100% PASS!"
+            )
+        finally:
+            qb.__exit__(None, None, None)
+
         # Save side-by-side comparison PNG (Original | 100% TealOrange 17^3+Bayer | 50% Strength)
         im_orig = nv16_to_pil(orig_y, orig_c, W, H, scale=2)
         im_100  = nv16_to_pil(to100_y, to100_c, W, H, scale=2)
@@ -948,7 +1050,7 @@ def main() -> None:
         cmp.paste(im_50, (im_orig.width * 2 + 16, 0))
         cmp_path = DEVKIT_ROOT / "out" / "lut17_qemu_compare.png"
         cmp.save(cmp_path)
-        print(f"[DONE] All 8/8 lut17.s5p Cortex-A7 QEMU tests PASSED in {time.perf_counter() - t0:.2f}s -> {cmp_path} & {st_sheet_path}")
+        print(f"[DONE] All 9/9 lut17.s5p Cortex-A7 QEMU tests PASSED in {time.perf_counter() - t0:.2f}s -> {cmp_path} & {st_sheet_path}")
 
 
 if __name__ == "__main__":
PATCH_EOF
````

---

**许可**：本补丁基于 Luminol（MIT License）修改，同样以 MIT 分发，请保留原作者版权声明。
**免责**：刷写有风险。本补丁只改插件层，不动机身底座；出问题可拔卡或注释 `LIST.TXT` 立即回原状。
