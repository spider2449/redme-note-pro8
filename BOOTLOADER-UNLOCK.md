# Redmi Note 8 Pro (begonia) Bootloader 解锁记录

> 实操记录，2026-11-28 完成。本机已成功解锁 bootloader。
> 方式：mtkclient 走 BROM 漏洞 + 直接改写 seccfg 分区，**不用 Mi Unlock、不等 168 小时**。

## 设备信息（本机实测）

| 项目 | 值 |
|------|-----|
| 机型 | Xiaomi Redmi Note 8 Pro |
| 代号 | begonia |
| SoC | MediaTek **MT6785** (Helio G90 / G90T), dacode `0x6785` |
| 闪存 | UFS，H9HQ53AECMMDAR，LU0 ≈ 0xee5800000（约 128GB） |
| seccfg | V4 Lockstate（硬件类型 V4，SEJ/HACC AES128-CBC 加密） |
| seccfg 分区偏移 | 0x13800000，长度 0x800000 |

## 用到的工具（都在本仓库里）

- **mtkclient 2.1.4** —— `F:\coding\otherPrj\redme-note-pro8\mtkclient`
  - 原生支持 begonia：`mtkclient/mtkclient/config/brom_config.py` 第 1584 行有 `MT6785` 条目；
    `mtkclient/mtkclient/Loader/Preloader/preloader_begonia.bin` 自带 preloader，**不需要自己找 DA/preloader**。
  - 运行方式：用 **uv**（仓库有 `uv.lock`）。系统 PATH 里没有 `python`，一律用 `uv run python ...`。
- **platform-tools**（adb/fastboot）—— `F:\coding\otherPrj\redme-note-pro8\phone-tools\platform-tools\`
- （`phone-tools\mtkclient\` 是第二份副本，未使用。）

### 环境准备（一次性）
```powershell
cd F:\coding\otherPrj\redme-note-pro8\mtkclient
uv sync            # 安装依赖：pyusb / pyside6 / pycryptodome 等
uv run python mtk.py --help   # 验证可运行
```

## 进入 BROM 模式（每条 mtk.py 命令都需要）

1. 手机**完全关机**（在 fastboot 里长按电源键约 10 秒强制关机到黑屏）。
2. 按住 **音量＋ 和 音量－** 两个键不放。
3. 保持按住，插 USB。
4. 电脑识别到 MediaTek 口即可松手。

Windows 驱动：本机用 mtkclient 的 **fallback backend（libusb）自动握手**成功，无需额外操作
（日志里 `Access denied with default backend, connected via fallback backend.` 属正常）。
若将来握手不上，再用 `mtkclient\Setup\Drivers\` 的 UsbDk，或 Zadig 给 VID `0e8d` 的
"MediaTek USB Port" 装 libusb-win32。

## 解锁流程（本机实际执行且成功的步骤）

> ⚠️ **会清空数据**：userdata + metadata 被格式化，不可逆。操作前务必备份。
> 这是机主本人的设备，刷机/解锁属正常操作。

命令都在 `F:\coding\otherPrj\redme-note-pro8\mtkclient` 目录下执行。
**每条命令开始前，手机都要重新进一次 BROM**（见下方"坑"）。

```powershell
# 1) 擦除（解锁前必须，本机没有 md_udc 分区，所以不带它）
uv run python mtk.py e metadata,userdata

# 2) 解锁 bootloader（改写 seccfg）
uv run python mtk.py da seccfg unlock

# 3) 重启（或直接手动长按电源重启也行）
uv run python mtk.py reset
```

成功标志（seccfg unlock 日志结尾）：
```
XFlashExt - Detected V4 Lockstate
SecCfgV4 - hwtype found: V4
Done  Write: (0x200/0x200)
DaHandler - Successfully wrote seccfg.
```

重启后：开机出现**黄色 "unlocked bootloader" 警告**，约 5 秒后继续；因 userdata 被擦，
首次开机走初始化/设置向导，比平时慢属正常。

### 重新上锁（将来需要时）
```powershell
uv run python mtk.py da seccfg lock
```

## 本次踩到的坑（重要，复刷时注意）

1. **分区表没有 `md_udc`**：文档示例里的 `e metadata,userdata,md_udc` 会因分区不存在报错。
   本机用 `e metadata,userdata` 即可。
2. **每条 mtk.py 命令之间设备会掉出 BROM**：一条命令跑完，这次 BROM 会话就结束了；
   下一条命令是全新握手，会卡在 `Waiting for PreLoader VCOM, please reconnect ...`。
   → **每条命令前都要把手机重新弄进 BROM**（关机→按住双音量键→插 USB）。
   实操中 seccfg unlock 第一次就是因为没重进 BROM 一直空等、被当超时挂起，重进 BROM 后才成功。
3. **PowerShell 管道 `| Select-Object` 会缓冲输出**：后台任务看不到实时进度。
   想看进度就让命令**直接输出到文件**（不要接 Select-Object），再 Read 那个文件。
4. **fastboot 没识别到设备**：擦除后手机自己进了 fastboot，但 `fastboot devices` 为空、
   `fastboot oem device-info` 一直 `waiting for any device`。疑似缺 Android Bootloader
   Interface 驱动。**解锁全程不依赖 fastboot**（走 BROM 即可），这个留待验证解锁状态时再解决。

## 验证解锁状态（可选，待 fastboot 驱动就绪后）

进系统 → 开发者选项开启 USB 调试，然后：
```powershell
F:\coding\otherPrj\redme-note-pro8\phone-tools\platform-tools\adb.exe reboot bootloader
F:\coding\otherPrj\redme-note-pro8\phone-tools\platform-tools\fastboot.exe oem device-info
# 期望看到 Device unlocked: true
```

## 后续可做（未执行）

- **Root**：Magisk patch `boot.img` → `uv run python mtk.py w boot boot.patched`，
  并 `uv run python mtk.py da vbmeta 3` 关闭 verity/verification。（见 mtkclient `README-USAGE.md`）
- 刷 recovery（TWRP/OrangeFox）或自定义 ROM（LineageOS 等）。

## 参考资料状态

- `https://wiki.nura.eco/wiki/Xiaomi_Redmi_Note_8_Pro_(xiaomi-begonia)` —— 抓取失败，
  被 Anubis 反爬页面挡掉（HTTP 200 但正文是 Access Denied）。**无内容纳入本记录。**
- XDA 帖 `...bootloader-unlock-xiaomi-mtk-...rpmb-bypass.4784527/` —— 抓取失败，HTTP 403。
  **无内容纳入本记录。** 本机解锁未用到该帖的任何步骤，mtkclient 自带的 seccfg 流程已足够。
- 实际依据：mtkclient 自带文档 `mtkclient/README-USAGE.md`（"Unlock bootloader" 一节）
  + 本次实操日志。
