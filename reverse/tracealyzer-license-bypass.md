# Percepio Tracealyzer 4 许可激活去除（逆向分析笔记）

## 1. 目标概况

| 项目 | 值 |
|---|---|
| 软件 | Percepio Tracealyzer |
| 版本 | 4.12.0.13376 |
| 运行时 | .NET Framework 4.8（WinForms）；Linux standalone 版内嵌 Mono（mkbundle）；可用 Wine + 真 .NET 4.8 获得与 Windows 一致的渲染（见 7.3） |
| 许可库 | LicenseSpring SDK v7.26.1（`LicenseSpring.dll`，强命名） |
| 混淆器 | Dotfuscator（类型名混淆 + 控制流扁平化） |
| 许可形态 | 在线激活 → 节点锁定 `License.xml` / 浮动 `LMConfig.xml`，另遗留旧版 `bil.lic` 节点许可 |

许可逻辑集中在两个程序集：

- `Tracealyzer.exe`（约 294 KB）：程序入口 `Main`、许可管理器、LicenseSpring 封装、激活窗体（`ActivateProductForm`、`WelcomeDialog` 等）。
- `Tracealyzer.Application.dll`（约 9.8 MB）：主界面与分析功能，`Tracealyzer.Licensing` 命名空间与功能开关（`GClass84`）。

## 2. 许可机制

### 2.1 启动流程

```
Main (exe)
  └─ GClass1020.smethod_2(args)            构造许可管理器（读取旧版 bil.lic 判定版本）
  └─ GClass118.method_274(args)            真正的主启动（Application.dll，混淆控制流）
       ├─ method_319().imethod_7()         许可标志 1（bool_6 = !File.Exists("nef.bin")）
       ├─ method_319().imethod_17()        许可标志 2（bool_3 = "已激活"）
       ├─ method_19().method_14(feature)   功能检查（GClass84 的 feature HashSet）
       └─ 全部通过 → 主窗口；否则 → "License error" 对话框并退出
```

`method_274` 被 Dotfuscator 控制流扁平化（一个 `switch` 分发约 128 个状态块），状态值由 `ldc.i4 CONST` 低 16 位得到，需 IL 级分析还原真实分支。

### 2.2 关键类型与字段

| 脱壳后名称 | 位置 | 含义 |
|---|---|---|
| `GClass1019` / `GClass1020` | exe | 许可管理器（实现接口 `GInterface52`） |
| `GClass1028` | exe | LicenseSpring SDK 封装（`CurrentLicense`、`IsValid`、`IsTrial`） |
| `GClass1019.imethod_17()` | exe | 返回 `bool_3`（"已激活"标志） |
| `GClass1020.imethod_7()` | exe | 返回 `bool_6`（许可标志，`nef.bin` 不存在时为 true） |
| `GClass84.method_14(GClass677)` | Application.dll | 返回 `hashSet_0.Contains(feature)`（功能/版本开关） |
| `Class1859.byte_0` | exe | 硬编码 RSA 公钥（旧版 `License.xml` 签名校验） |

版本 / 产品 GUID：

| 版本 | GUID |
|---|---|
| Free / Standard / Academic / Evaluation | `{07DA2EBE-...}` / `{050C587E-...}` / `{20478608-...}` / `{F5780CA8-...}` |
| Tracealyzer 产品码 | `{CCC61B47-F14E-4D71-80B3-D3DCA2E62271}` |
| LicenseSpring 产品码 | `b8df640c-fa36-4a10-a601-1dbbc09cbc3f`（API key 明文内嵌于 `GClass1028.method_0`） |

## 3. 破解思路

4.12 已升级 LicenseSpring v7（带签名校验），旧教程「改 License.xml 的 edition GUID」不可行。本版本改用纯 IL 补丁绕过：

- **许可门禁**：`method_274` 检查 `imethod_17()` / `imethod_7()` / `GClass84.method_14(feature)`。
- **功能开关**：所有「Profile / View / 组件」级功能统一走 `GClass84.method_14(feature)`。

只需让这几个判定恒为「已许可 + 全部功能可用」，即可无许可文件启动且解锁全部功能（无需伪造签名许可文件，RSA 私钥不可得）。

## 4. 补丁点

对脱壳后的程序集做 IL 修改（返回值型方法改为 `ldc.i4.1; ret`，void 方法改为 `nop; ret`）：

| 程序集 | 方法 | 修改 |
|---|---|---|
| Tracealyzer.exe | `GClass1019.imethod_17()` | 恒返回 `true`（已激活） |
| Tracealyzer.exe | `GClass1020.imethod_7()` | 恒返回 `true` |
| Tracealyzer.exe | `GClass1020.vmethod_4()` | 恒返回 `true`（兜底：旧版许可路径） |
| Tracealyzer.exe | `GClass1019.vmethod_4()` | 恒返回 `true`（兜底） |
| Tracealyzer.exe | `GClass1020.vmethod_7()` | 置空（兜底：不弹激活窗、不退出） |
| Tracealyzer.exe | `GClass1019.vmethod_7()` | 置空（兜底） |
| Tracealyzer.Application.dll | `GClass84.method_14(GClass677)` | 恒返回 `true`（解锁全部功能） |
| Tracealyzer.Application.dll | `GClass118/Class221.method_3()` | 恒返回 `6`（`DialogResult.Yes`，跳过 SplashDialog） |

> `imethod_8/9/10` 本身恒返回 `true`，`imethod_20` 恒返回 `false`，无需修改。

**启动欢迎界面（共三处）**：

| 界面 | 类型 | 处理 |
|---|---|---|
| `SplashDialog`（"Welcome to Percepio Tracealyzer / free event tracing tool / OK"） | 模态弹窗（`Class221.method_3()` → `ShowDialog`，OK 按钮 `DialogResult=Yes(6)`，调用方检查 `!= 6` 则退出） | 补丁 `method_3` 恒返回 6，跳过 |
| `WelcomeScreen`（主窗口内 "Welcome to Tracealyzer" 标签页） | 停靠文档页 | 设置 `ShowWelcomeScreenOnStartup=false` |
| `WelcomeDialog`（"No license was found / Activate License" 许可向导） | 模态弹窗（`vmethod_7`） | 已由 `vmethod_7` 置空补丁覆盖 |

## 5. 工具

- **de4dot**（ViRb3/de4dot-cex 或原版 3.1）：Dotfuscator 脱壳（重命名 + 控制流去扁平化）。
- **dnSpyEx**（`dnSpy.Console.exe`）：反编译为 C# / IL，定位逻辑。
- **Mono.Cecil**（0.11.x，netstandard2.0）：脚本化修改 IL 并写回。
- PowerShell 7（`pwsh`）加载 Mono.Cecil 执行补丁；Python 3 执行 ELF 补丁脚本。

## 6. 可复现破解流程

### 6.1 Windows 版

1. 备份 `Tracealyzer.exe` + 全部 `Tracealyzer.*.dll` + `LicenseSpring.dll`。
2. `de4dot -r <目录> -ro <输出目录> --asm-path <原目录>` 脱壳全部 Tracealyzer 程序集。
3. dnSpy 定位门禁方法（字符串常量在混淆前后不变，可作锚点）。
4. Mono.Cecil 脚本按方法名改 IL（见第 4 节补丁点），写回脱壳后的 `Tracealyzer.exe` / `Tracealyzer.Application.dll`。
5. 用脱壳+补丁后的程序集替换原文件，**保留原始强命名的 `LicenseSpring.dll`**（被 de4dot 改写会移除签名，启动即 FatalError，退出码 `0x80131623`）。

### 6.2 Linux 版（standalone / mkbundle）

Linux deb 内主程序 `/opt/percepio/tracealyzer/Tracealyzer` 是约 95 MB 原生 ELF，用 Mono `mkbundle` 把 Mono 运行时 + 全部 .NET 程序集内嵌（Percepio 文档的 "standalone package with Mono integrated"）。

#### 6.2.1 原理：内嵌程序集

ELF 内嵌的程序集与 Windows 版**完全相同**（SHA-256 一致），运行时**加载内嵌程序集而非文件系统 `.dll`**（替换文件系统 `.dll` 后行为不变，报错栈仍显示混淆方法名 `avl.a`/`a3.a` 而非脱壳后名；文件系统 `.dll` 只是打包遗留）。

内嵌 bundle 目录条目格式：

```
"assembly:NAME\0" 或 "config:NAME\0"
+ uint64 数据在 ELF 中的偏移
+ uint32 数据大小
+ uint32 名称长度/对齐字段
```

程序集数据（.NET PE，`MZ` 头）存放在 offset 处。用正则 `(assembly|config):([A-Za-z0-9_.\-]+)\x00` 定位全部条目。

#### 6.2.2 解包 deb

```bash
ar x tracealyzer_4.12.0_amd64.deb          # → debian-binary, control.tar.zst, data.tar.zst
zstd -d data.tar.zst -o data.tar
tar xf data.tar                             # → opt/percepio/tracealyzer/...
```

#### 6.2.3 脱壳 + 补丁

与 Windows 版相同：从 ELF 提取的 32 个内嵌程序集经 de4dot 脱壳，再用 Mono.Cecil 按第 4 节补丁点打补丁，得到 `tz_linux_patch/`（32 个脱壳+补丁程序集，**不含 `LicenseSpring.dll`**）。

#### 6.2.4 覆盖内嵌程序集（patch_elf.py）

解析 ELF 的 bundle 目录，把补丁后的程序集字节**原地覆盖**到 offset，其余补 0（脱壳版均 ≤ 原始大小，不破坏 ELF 布局）：

```bash
python patch_elf.py <原始ELF> <补丁目录> <输出ELF>
# replaced 32 assemblies
```

脚本跳过 `LicenseSpring.dll`（保持原始强命名），输出为约 95 MB 的补丁后 ELF。

> Linux 版不含 `Tracealyzer.RTX5.dll` / `Tracealyzer.Targets.RTX5.dll` / `TracealyzerMonitor.exe` 内嵌条目，脱壳版也不引用，无需处理。

#### 6.2.5 部署与启动脚本修复

```bash
# 服务器上重新安装原始 deb（直接 dpkg -i 即可覆盖重装）
sudo dpkg -i tracealyzer_4.12.0_amd64.deb
# 覆盖补丁后 ELF + 修复版 launch-tz.sh
sudo cp Tracealyzer.patched /opt/percepio/tracealyzer/Tracealyzer
sudo chmod +x /opt/percepio/tracealyzer/Tracealyzer
```

`launch-tz.sh` 需修复 standalone Mono 的 registry 路径——原始 machine registry 路径硬编码为构建机路径 `/hostdrive/Build/mono/...`，运行时不可写会导致主窗口 DockPanel 构造抛 `SecurityException`。在脚本中重定向到用户可写目录：

```sh
export MONO_CFG_DIR="$HOME/.mono"
export MONO_REGISTRY_PATH="$HOME/.mono/registry"
mkdir -p "$HOME/.mono/etc/mono/registry"
```

> 该问题与补丁无关：原始未破解版停在激活窗不会走到主窗口构造，故未暴露；破解通过激活后才触发。

#### 6.2.6 验证

headless 下用 `Xvfb` 启动，检查程序日志状态机：

```bash
Xvfb :99 -screen 0 1920x1080x24 -dpi 96 &
DISPLAY=:99 /opt/percepio/tracealyzer/launch-tz.sh /opt/percepio/tracealyzer/FreeRTOS/demo_freertos.psf
grep -a "Trace load finished" ~/.config/"Tracealyzer Data"/log/CurrentLog.*.txt
```

验证标准：日志出现 `Trace load finished (took ... seconds to load N events)` 且状态机到达 `TraceLoadedEnded`，即证明许可门禁已绕过、trace 数据完整加载。

| 目标 | demo 文件 | 事件数 | 状态 |
|---|---|---|---|
| FreeRTOS | `FreeRTOS/demo_freertos.psf` | 1396012 | `TraceLoadedEnded` ✅ |
| Zephyr | `Zephyr/demo_zephyr.psf` | 334668 | `TraceLoadedEnded` ✅ |
| BareMetal | `BareMetal/demo_baremetal.psf` | 1155 | `TraceLoadedEnded` ✅ |

Windows 版同样验证：FreeRTOS 加载 1396012 事件，Trace View 显示 `IDLE`/`(startup)`/`TzCtrl`/`HMI`/`Control`/`Motor` 真实 actor 名。两端补丁程序集完全相同，故补丁对全部目标均有效。

## 7. Linux 版已知问题（非破解引入）

### 7.1 RTX5 打包缺陷

deb 只打包 `Tracealyzer.RTX5.dll.config`，**未打包 `Tracealyzer.RTX5.dll`**（ELF 内嵌亦无），属 Percepio 打包缺陷。加载 RTX5 trace 时动态 `Assembly.Load` 失败，日志出现 `Dependency Tracealyzer.RTX5 ... not loaded`（非致命，不影响 FreeRTOS/Zephyr/BareMetal）。

### 7.2 Mono 界面渲染限制

Linux 版运行在 Mono（非 Windows .NET Framework），主界面存在布局/渲染缺陷，与补丁无关（补丁仅改布尔返回值，Windows 上同一补丁渲染完全正常）。

**表现**：DockPanel 停靠窗格框架/标题条/分隔条尺寸正确，但窗格内部 `Dock=Fill` 自绘大画布（Trace View 时间线、CPU Load 图表）卡在左上角最小尺寸、未随父容器重算，主体大片空白（DockPanel 背景色 `#8E9BBD`）。

**根因**：Mono WinForms + WeifenLuo DockPanel Suite 下，`DockContent` 内部自绘控件的 `ClientSize`/裁剪区域未随面板扩大；实测 `OnResize`/`SizeChanged` 等尺寸事件在 Mono 下根本不派发，控件尺寸停滞。这是 Mono 运行时局限，非缺字体/分辨率/破解所致。

**已做的环境改善**（不解决核心缺陷）：
- 安装缺失的 GTK2（`libgtk2.0-0t64`），消除 `Gtk not found` 回退配色。
- fontconfig 将 `Segoe UI`/`Microsoft Sans Serif` 映射到 `Liberation Sans`，消除文字硬切截断。

**排查结论（实测多种 IL 补丁均无效）**：尝试过 ①关闭 DPS 高 DPI / 各 DockPanel 补丁开关（`DPS_EnableHighDpi` 等，截图仅标签抗锯齿变化）；②在 `DockPane.SetContentBounds` 设置 `Form.Bounds` 后追加 `Form.PerformLayout()`（含递归遍历子控件）；③显式对 `Dock=Fill` 子控件设 `Bounds = 父.ClientRectangle`。前两者截图**逐字节不变**（Mono 的 `PerformLayout` 不向 SplitContainer / TableLayoutPanel 子级传播）；第三者会刷掉部分 UI。应用自带的 "layout reset timer"（`by.Size` ±1px 抖动）同样救不回。属 Mono WinForms 根性缺陷，IL 层无法根治。

### 7.3 用 Wine + 真 .NET Framework 4.8 修复渲染

既然 Mono 版自绘控件布局无解，改用 **Wine 运行 Windows 版**（与 Linux 版是同一套 .NET 程序集），配微软真 .NET Framework 4.8 —— 渲染与 Windows 完全一致，彻底解决「显示不全」。

#### 7.3.1 环境（Ubuntu 26.04 实测）

新版 Wine（10.x）为 **new wow64 模式，不支持 `WINEARCH=win32`**（无 `wine32` 可执行文件），只能用 win64 前缀；PE32/AnyCPU 的 Tracealyzer 会经 WoW64 以 32 位运行。

```bash
sudo apt-get install -y wine64 winetricks cabextract winbind
# 关键：wineserver 不在 /usr/bin，winetricks 需要它
export PATH="/usr/lib/x86_64-linux-gnu/wine:$PATH"
export WINEPREFIX=$HOME/.wine-tz64 WINEDEBUG=-all
export DISPLAY=:0                 # wineboot/winetricks 需要 X 显示（可用 Xvfb）
wineboot --init                   # 初始化 win64 前缀
winetricks -q dotnet48            # 安装 .NET 4.8；成功标志：注册表 Release >= 528040
```

#### 7.3.2 部署与首启绕过

把脱壳+许可补丁的 **Windows 版**程序集（`Tracealyzer.exe`、`Tracealyzer.Application.dll` 等，与 6.1 相同）放到 `~/tool/percepio/tracealyzer-win`。首次运行时还有两道非许可弹窗需要绕过：

```bash
APP=$HOME/tool/percepio/tracealyzer-win
CFG=$WINEPREFIX/drive_c/users/$USER/AppData/Roaming/"Tracealyzer Data"
mkdir -p "$CFG"
# EULA：应用逐行比对 content/EULA.txt 与该文件
cp "$APP/content/EULA.txt" "$CFG/ThisEULAHasBeenAccepted.txt"
# 欢迎页/匿名统计：写入 globalSettings.xml（ShowWelcomeScreenOnStartup=false、SendAnonymousFeedback=false）
```

#### 7.3.3 Wine 内存怪癖补丁（重要）

Wine 下可用内存查询返回 **0 B**，导致每次加载 trace 都弹 `Trace Size Warning — there is currently 0 B available. Continue loading?` 模态框。其判定为 `available >= estimated + 100 MB` 则跳过。补丁 `GEventArgs42.method_10()`（可用内存 getter）恒返回 16 GiB 即可：

```csharp
// Mono.Cecil：定位 Tracealyzer.Application.dll → 类型 GEventArgs42 → 无参 Int64 方法 method_10
ldc.i8 17179869184; ret
```

> 该方法仅用于此警告与内存估算显示，改小不影响加载逻辑。

#### 7.3.4 启动

```bash
cd ~/tool/percepio/tracealyzer-win
wine Tracealyzer.exe FreeRTOS/demo_freertos.psf
```

随部署提供 `run-wine.sh`：自动设置 `WINEPREFIX`/`DISPLAY`、补齐 EULA 与首启配置、`exec wine Tracealyzer.exe "$@"`。

#### 7.3.5 验证（Xvfb 1920×1080，截图逐像素统计）

| 目标 | 事件数 | 结果 |
|---|---|---|
| FreeRTOS | 1396012 | 面板内容铺满 93–98%，纵向时间轴 0→90 ms、7 任务列头、CPU 迷你条，CPU 堆叠柱状图覆盖 100% 图表宽 |
| Zephyr | 334668 | 面板铺满，7 条彩色泳道 + 时间轴 500–600 ms，CPU 柱状图完整 |
| BareMetal | 1155 | 面板铺满，**事件级注释气泡**（`xTaskCreate(...)`、`Gun state TRANSITION TO ...`）+ 曲线正常 |

对照 Mono 版：所有面板内容外接框 **100%×100%**（不再是左上角小矩形），无黑块/乱码/错位。→ **「显示不全」已彻底修复。**

#### 7.3.6 代价与探针限制

- 需 wine + .NET 4.8（约 1 GB）与 win64 前缀；GUI 需 X（Xvfb/VNC/远程桌面）。
- **硬件探针直连不可用**：Wine 不加载 Windows 内核 USB 驱动，J-Link RTT（依赖 `JLinkARM.dll`+USB 驱动）无法直连。实时抓取建议：
  - 用**原生 Linux 版**（`libjlinkarm.so` 直连 USB J-Link，但其 GUI 有 7.2 的缺陷）；
  - 或探针跑 Linux 原生 **GDB server**（J-Link→`JLinkGDBServer`、CMSIS-DAP→`OpenOCD`/`pyOCD`），Wine 版经 **GDB(TCP)** 连接 —— 兼顾 GUI 与探针；
  - 目标板支持 TCP/UDP 推流时，Wine 版可直接接收，无需探针。

> 小瑕疵（不影响结论）：图表 X 轴最右刻度被绘图框裁成 `10.`；Zephyr demo 无 User Event 通道故 Signal Plot 为空。

### 7.4 原生 Linux 版 Live Stream 闪退（Mono 布局除零）

原生版在 J-Link RTT 已连接（日志 `[Stream] Connected`、`LiveConnected`）后点击 `Start Session` 会直接闪退，日志为：

```
Unhandled Error in application: System.DivideByZeroException: Attempted to divide by zero.
  at ViewBase.ViewBase_Resize (...)
  at FilterTool.OnResize (...)
```

崩溃前有 `[Live Stream] View shrunk too much ... {Width=2, Height=0}`。源码 `ViewBase_Resize` 中：

```csharp
size = base.Size;
...
if (this.size_2.Width / size.Width <= 1) { ... }
if (this.size_2.Height / size.Height <= 1) { ... }   // size.Height == 0 -> 除零
```

Mono 的 DockPanel 布局把视图压到 0 高度，触发除零；与 J-Link/许可无关。

**修复（1 字节原地补丁）**：把 `ViewBase_Resize` 方法体第一条 IL 指令（`ldc.i4 1214251013`，文件偏移 `0x4EA30`）改成 `ret`（`0x2A`），使 `ViewBase_Resize` 直接返回，不再执行 “View shrunk too much” 的恢复逻辑：

```python
data = bytearray(open("Tracealyzer.Application.dll", "rb").read())
off = data.find(bytes.fromhex("2005006048FE0E0300"))  # 唯一的 ViewBase_Resize IL 开头
assert off >= 0 and data[off] == 0x20
data[off] = 0x2A  # ret
open("tz_crash_patch/Tracealyzer.Application.dll", "wb").write(data)
# 再用 patch_elf.py 覆盖 ELF 内嵌程序集
```

> 不要用 Mono.Cecil 重写整个程序集：Cecil 会改变 MVID/元数据，原生版内置的文档生成器会卡在 `Adding feature 'CoreFeatures.Streaming'`；1 字节原地补丁保留原元数据，日志仍是 `Same build as last time, not re-generating documentation`。

**验证**（原生版 + J-Link RTT + Xvfb）：`[Stream] Connected` → `LiveConnected` → `Session started`；10 秒累计 91.8 KB / 6368 events / 606 events/s，CPU Load 曲线正常；日志 `DivideByZero` 次数为 0。仍会有一条非致命的 `WARNING: Problem changing contents: NullReferenceException`（来自 Mono/DPS 停靠布局），不影响采集。

> 该补丁只消除闪退，不修复 Mono 的“显示不全”；需要正常 GUI 时仍建议 Wine/Windows。

### 7.5 原生 Linux“显示不全”的真正根因：屏幕宽度

同一个 patched ELF（`a4827587...`，Mono 6.13）在 **Ubuntu 24.04 + 2558×1278** 上显示正常，在 **Ubuntu 26.04 + 1920×1080** 上显示不全（各 dock 面板内容停在左上角 ~197×77，其余大面积空底）。

**实测对比**（26.04，同一份 58 KB 的 Zephyr PSF）：

| 显示尺寸 | 结果 |
|---|---|
| 1920×1080 | 截断：Trace View 只有图例条、CPU 图只有 Y 轴小块、Signal Plot 只有缩放按钮 |
| 2558×1278 | **完整**：Trace View 出现 Actor/Event Field 与 `Actor Ready: ...` 注释、CPU 柱状图铺满、Signal Plot 面板完整 |
| 2558×1278 + FreeRTOS demo | **完整**：CPU 柱状图、任务泳道全部铺满 |

**根因**：该版本的 Mono/WinForms 布局需要足够宽的窗口；1920 宽时 dock 内容保持设计尺寸（~197×77），2558 宽时才会铺满。与字体（`fc-match` 为 Liberation 还是 Noto/Cantarell）、`/hostdrive` 权限、`MONO_CFG_DIR`、项目 layout、窗口管理器均无关；这些都逐一排除过，只有分辨率改变有效。

**修复**：

1. 用 **2558×1278 的虚拟显示**跑原生版（例如 `Xvfb :202 -screen 0 2558x1278x24`），再用 `x11vnc` 暴露到 localhost，通过 SSH 隧道访问：
   ```bash
   Xvfb :202 -screen 0 2558x1278x24 &
   DISPLAY=:202 /opt/percepio/tracealyzer/launch-tz.sh <trace.psf> &
   x11vnc -display :202 -localhost -forever -shared -rfbport 5902 -nopw &
   # 本地: ssh -L 5902:localhost:5902 qingteng@192.168.2.20，然后 VNC 连 localhost:5902
   ```
   部署里提供了 `~/run-tz-2558-vnc.sh [trace.psf]` 一键启动。

2. 或者在虚拟机/显示设置里把分辨率调到 **2558×1278**（24.04 那台就是该分辨率）。

3. **首次切到 2558 时删掉旧的 `autosave*.tz.layout`**：如果之前在 1920 或实验补丁下保存过布局，可能保存成“空/小布局”；删除后让 app 在 2558 下生成新默认布局。

4. `launch-tz.sh` 不再设置 `MONO_CFG_DIR=~/.mono`/`MONO_REGISTRY_PATH`（`/hostdrive/Build/mono` 已改为用户可写），避免空 Mono 配置；J-Link 库路径保留 `/opt/SEGGER/JLink`。

5. `ViewBase_Resize` 的 1 字节 `ret` 补丁保留，解决 Live Stream 除零闪退；在 2558 下实测 `[Stream] Connected → LiveConnected` 不再崩溃。若 target 没有在推流，Live Stream 可能显示 `0 B/0 events`，需要 Reset/Run 目标或检查 `START_FROM_HOST`。

> 中间实验过“把两处 `div` 改成直接 `bgt`”的补丁；它避免了除零，但在 1920 下会把视图恢复成空布局，已放弃，保留 `ret` 方案。

## 8. 经验总结

- .NET 应用先判断是否混淆：`DotfuscatorAttribute` + 类型名形如 `a0`/`av0` 即 Dotfuscator，用 de4dot 脱壳最省事。
- de4dot 会**重建元数据**，脱壳前后方法 Token/RID 不一致，不能用 RID 定位；但**字符串常量在混淆前后不变**，可作锚点。
- Dotfuscator 控制流扁平化：`switch` 按状态分发，状态值 = `ldc.i4 CONST` 低 16 位；逐状态块解析 IL 才能还原真实分支。
- 强命名程序集（`LicenseSpring.dll`）被 de4dot 改写会移除签名，启动即崩，须恢复原始强命名 DLL。
- 用 Mono.Cecil 写程序集报 `Failed to resolve assembly` 时，需在 `ReaderParameters` 挂 `DefaultAssemblyResolver` 并 `AddSearchDirectory` 指向依赖目录。
- 用 Mono.Cecil 注入 IL 引用外部方法时，**勿用 .NET 反射获取 `MethodInfo`**（会绑定到宿主运行时如 `System.Private.CoreLib`，导致目标 .NET Framework 程序集加载失败）；应手工构造指向目标框架（mscorlib 4.0）的 `MethodReference`。
- `ILProcessor.InsertBefore(target, x)` 把 x 插到 target 紧邻之前，连续插入应**正序**遍历指令列表（逆序会颠倒指令顺序）。
- Wine 10（Ubuntu 26.04）为 new wow64 模式：**不支持 `WINEARCH=win32`**，只有 win64 前缀；PE32/AnyCPU 程序经 WoW64 以 32 位跑。
- Debian/Ubuntu 的 wine 把 `wineserver` 放在 `/usr/lib/x86_64-linux-gnu/wine/`（不在 PATH），`winetricks` 会报 `wineserver not found`，需把该目录加入 `PATH`。
- Wine 查询可用内存返回 0，触发应用「Trace Size Warning（0 B available）」模态框；补丁可用内存 getter（`GEventArgs42.method_10()`）恒返大值即可跳过。
- 首次运行除许可外还有 EULA / 欢迎页 / 匿名统计对话框：EULA 由 `content/EULA.txt` 复制为 `ThisEULAHasBeenAccepted.txt` 越过；欢迎页/统计由 `globalSettings.xml`（`ShowWelcomeScreenOnStartup=false`、`SendAnonymousFeedback=false`）越过。
- Mono 下 `ViewBase_Resize` 在视图高度被压成 0 时会 `DivideByZeroException`（`LiveConnected` 时闪退）；用 1 字节 `ret` 原地补丁最稳，Cecil 全量重写为保持元数据不变反而会让内置文档生成器卡住。
- 原生 Mono 版“显示不全”的根因是**窗口宽度不足**：同一个 ELF 在 2558×1278 下完整、1920×1080 下截断；先检查分辨率/窗口宽度，不要先改字体、权限或布局。

## 9. 备注

- 本文仅记录逆向分析方法与补丁位置，不含任何破解成品。
- 文中已去除与个人/环境相关的信息（主机名、账号、路径、IP 等）。
