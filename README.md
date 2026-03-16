# DJI RC2 遥控器逆向探索记录

## 基本信息

| 项目 | 信息 |
|------|------|
| 产品名称 | DJI RC2 (带屏遥控器) |
| 内部代号 | **KATMAI-IDP** |
| 平台标识 | `rc331` |
| 序列号 | [REDACTED] |
| USB SN Hash | [REDACTED] |
| VID:PID (正常模式) | `2ca3:1021` |
| VID:PID (启动 ADB) | `18d1:4ee7` |
| VID:PID (DIAG 模式) | `05c6:901d` (Qualcomm) |
| SoC | **高通 QCS5430** (lahaina 平台，Cortex-A55) |
| 系统 | Android 11, kernel 5.4.210 |
| 固件版本 | V00.01.12.50 |
| 签名 | **test-keys** |
| 内存 | 1.75GB |
| 构建指纹 | `DJI/rc331/rc331:11/V00.01.12.50/11250:user/test-keys` |

## 硬件详情

- **CPU**: ARM Cortex-A55 (ARMv8, CPU part 0xD05), **运行在 32 位模式 (armv8l)**
- **平台**: Qualcomm lahaina (QCS5430)
- **内核**: `5.4.210-qgki-g572c06e63af5`, 2025-10-27 编译, clang 11.0.2
- **存储**: eMMC (mmcblk0), 90 个分区, QCS EMMC variant
- **USB-C**: 支持 DisplayPort Alt Mode 视频输出（需开机前连接）
- **注意**: arm64 APK 不兼容，需使用 armeabi-v7a 版本

## USB 启动序列

```
关机
  ↓ 按开机键
纯 ADB 模式 (~15秒)
  VID:PID = 18d1:4ee7 (Google ADB)
  配置字符串: "adb"
  接口: 1x ADB Interface (SubClass 0x42)
  状态: offline (DJI 魔改 adbd 拒绝连接)
  ↓ 自动切换
正常模式
  VID:PID = 2ca3:1021
  配置字符串: "mtp_bulk_adb"
  接口: 3个 (见下表)
```

### DIAG 模式 (通过开发助手切换)

```
VID:PID = 05c6:901d (Qualcomm DIAG)
配置字符串: "diag_adb"
接口:
  IF0: Qualcomm DIAG (0xFF/0xFF/0x30) — 高通诊断端口
  IF1: ADB Interface (SubClass 0x42) — 仍然 offline
```

## USB 接口 (正常模式)

| 接口 # | 类型 | 端点 | 说明 |
|--------|------|------|------|
| IF0 | Vendor BULK (SubClass 0x43) | EP 0x01 OUT / 0x81 IN | DJI DUML 协议，**双向通信，有响应** |
| IF1 | MTP (PTP/Imaging) | EP 0x02 OUT / 0x82 IN / 0x83 INT | 文件传输 |
| IF2 | ADB (SubClass 0x42) | EP 0x03 OUT / 0x84 IN | Android Debug，始终 offline |

## 遥控器内部 USB 设备 (dumpsys usb)

遥控器内部识别到飞机：

| 项目 | 值 |
|------|------|
| USB 设备路径 | /dev/bus/usb/002/006 |
| VID:PID | `2ca3:1020` |
| 产品名 | **C5** (Neo 2 内部代号) |
| 序列号 | 123456789abcdef (假序列号) |
| 通信接口 | **MA Channel** (Mobile App Channel, vendor-specific BULK) |

## DUML 通信 (USB BULK IF0)

### 心跳广播

RC2 持续通过 BULK IF0 广播 DUML 心跳包 (~2对/秒)：

- **CmdSet=0x00, CmdId=0x81** — 心跳包 A
- **CmdSet=0x00, CmdId=0x82** — 心跳包 B
- 来源: `0x0D` (遥控器) → 目标: `0x0A` (PC/Assistant)
- Payload 包含 `rc331` 平台标识

### 命令响应

以 PC (0x0A) 身份向 RC (0x0D) 发送 DUML 命令：

| CmdSet | CmdId | 描述 | 响应 |
|--------|-------|------|------|
| 0x00 | 0x00 | Handshake | 0x01 |
| 0x00 | 0x01 | Get Version | 0x01 |
| 0x00 | 0x07 | Enter Upgrade Mode | 0x01 |
| 0x00 | 0x09 | Get FW Version | 0x01 |
| 0x00 | 0x0B | Get Date/Time | 0x01 |
| 0x00 | 0x42 | Get Activation Status | 0x01 |
| 0x00 | 0x05 | Get Device Info | 无响应 |
| 0x00 | 0x30 | Get Serial Number | 无响应 |
| 0x01-0x0E | 0x01 | 其他命令集 | 无响应 |

所有有响应的命令均返回单字节 `0x01`，推测为"未认证"或"参数不足"错误码。

## WiFi 网络服务

RC2 开机后连接 WiFi，暴露以下 TCP 端口：

| 端口 | 协议 | 内容 | 数据量 |
|------|------|------|--------|
| 5037 | ADB (仅 localhost?) | 连接被拒 | - |
| **8901** | DUML | 心跳包 (`rc331`) | 低 |
| **8902** | 私有二进制 | IMU/传感器原始数据流 | **~1MB/s** |
| **40007** | DJI v2 (`55CC` 前缀) | 遥测/控制命令转发 | 低 |
| 40008 | 未知 | 无数据 | - |
| **40009** | DUML 混合 | RC 控制命令 (cmdset=0x06) | 中 |

### 端口 8902 数据流

- 包头: `0xAAAA` + 类型字 + 变长数据
- 最高频包: type=0x1014, len=208 (~3000包/秒)
- 内容: IMU 陀螺仪/加速度计原始数据、时间戳、传感器状态
- **不含摇杆数据** (推摇杆无显著变化)

### 端口 40007/40009 协议

- 40007: `55CC` 前缀的 DJI v2 协议包 (与标准 DUML `554D` 不同)
- 40009: 标准 DUML 包，主要命令:
  - `cs=0x06 ci=0xAE` — RC 状态广播 (17B payload, ~10Hz)
  - `cs=0x06 ci=0x8E` — RC 控制
  - `cs=0x06 ci=0xA4` / `0x77` — RC 命令

## 系统探索 (通过"开发助手" DJI 内部工具)

### 获取 Shell

通过 MTP 推送 DJI 内部"开发助手" APK 安装后获得 system shell：

- **UID**: system (1000)
- **SELinux**: `u:r:system_app:s0`
- **权限**: 可修改系统属性、启停服务、安装 APK

### 已安装包

**DJI 自有包：**
- `dji.go.v5` — DJI Fly
- `com.fly.simulator` — 飞行模拟器
- `com.dpad.devicetest` — 设备测试
- `com.dpad.fuli` — 娱乐内容
- `com.dpad.setup` — 初始化设置

### 开发助手功能

| 模块 | 功能 |
|------|------|
| TypeC | DIAG 模式 / VCOM 模式 / 默认模式切换 |
| MCU 工具 | 风扇、蜂鸣器、振动、LED、使能/禁止 JOYST |
| 产测 | FTM 模式 (WiFi-FTM, BT-FTM) — **会卡死系统** |
| NTP 请求 | 不可用 (灰色) |
| Share | **会卡死系统** |

### 开发者模式

通过连续点击版本号 7 次打开隐藏开发者选项页面：
- USB 调试开关
- OEM 解锁开关
- 默认 USB 配置选择 (MTP/PTP/MIDI/网络共享)

### SSH 访问

通过 MTP 推送 SimpleSSHD APK 安装，端口 2222：
- 一次性密码认证（每次连接在遥控器屏幕显示）
- 运行为 `untrusted_app` (uid 10025)
- 无法访问 /data 等系统目录

## ADB 深度分析

### 系统属性

```
[init.svc.adbd]: [running]
[persist.adb.tcp.port]: [5555]
[persist.sys.usb.config]: [adb]
[persist.vendor.usb.config]: [adb]
[ro.adb.secure]: [0]
[sys.usb.config]: [mtp,bulk,adb]
[sys.usb.state]: [mtp,bulk,adb]
```

### 为什么 ADB 始终 offline

- `ro.adb.secure=0` → 理论上不需要授权
- `sys.usb.state=mtp,bulk,adb` → ADB 功能已启用
- TCP 5555 端口已开放 → 网络可达
- **但 DJI 魔改了 adbd** → 协议层面拒绝所有连接
- 发送 ADB CNXN 握手包后设备立即断开 USB
- 无论 USB 还是 WiFi，都是 offline
- 无线调试配对成功但连接仍 offline
- 写入 adb_keys 公钥文件无效
- 授权弹窗不会出现（USB 调试）

## 安全防护体系

DJI RC2 实施了多层安全防护：

| 防护层 | 措施 | 效果 |
|--------|------|------|
| **adbd 魔改** | 协议层拒绝所有 ADB 连接 | USB/WiFi ADB 始终 offline |
| **授权弹窗屏蔽** | USB 调试授权对话框不弹出 | 无法通过正常流程授权 |
| **`reboot bootloader` 劫持** | 命令被劫持为恢复出厂设置 | 无法进入 fastboot 模式 |
| **DJI Fly 加密校验** | OEM 解锁后 app 解密失败，错误码 15 | OEM 解锁导致系统不可用 |
| **UI 拦截** | 错误状态下安装按钮不可用 | 无法在异常状态安装修复工具 |
| **出站网络限制** | 反向 shell (nc) 无法连出 | 即使有 shell 也无法建立远程连接 |
| **WiFi 防火墙** | 入站端口严格限制 | 自定义监听端口被阻止 |

### 攻击面总结

| 对比 | NEO2 飞机 | RC2 遥控器 |
|------|----------|-----------|
| USB 网络 | RNDIS 但无服务 | 无 |
| USB BULK | 不响应 | **DUML 双向通信** |
| WiFi TCP | 无 (不暴露) | **6 个端口开放** |
| ADB | 无接口 | 有接口 (魔改 offline) |
| MTP | 无 | 有 |
| 启动窗口 | 零窗口 | ~15 秒 ADB 模式 (仍 offline) |
| 传感器流 | 无 | **实时 IMU 数据** |
| System Shell | 无 | **通过开发助手可获得** |
| DIAG 模式 | 无 | **高通诊断端口可用** |

### 已尝试但失败的方法

1. ~~ADB 公钥注入 (`/data/misc/adb/adb_keys`)~~ — adbd 忽略密钥文件
2. ~~`setprop ro.adb.secure 0` + 重启 adbd~~ — 属性已为 0 但无效
3. ~~`settings put global adb_enabled 1`~~ — 设置项被忽略
4. ~~无线调试配对~~ — 配对成功但连接 offline
5. ~~`reboot bootloader`~~ — 触发恢复出厂 + DJI Fly 解密失败
6. ~~OEM 解锁~~ — 导致 DJI Fly 错误码 15 无法启动
7. ~~反向 shell (nc)~~ — 出站被阻止
8. ~~自定义端口监听~~ — 入站被防火墙阻止

### 仍可尝试的方向

1. **高通 DIAG 端口 (05c6:901d)** — 可通过 QPST/QXDM 读写 NV 项和 EFS
2. **RM500 风格的命令注入** — 参考 icanhack.nl 的工厂测试代码漏洞
3. **DUML 协议深度研究** — 找到正确的握手/认证序列
4. **固件降级** — 降到可能有漏洞的旧版本
5. **硬件 UART/JTAG** — 物理调试接口

## 参考资源

- [icanhack: DJI RM500 提权漏洞](https://icanhack.nl/blog/dji-rm500-privilege-escalation/) — 工厂测试代码命令注入
- [fpv-wtf/margerine](https://github.com/fpv-wtf/margerine) — FPV 系列 root 工具
- [XDA: Root for DJI remotes](https://xdaforums.com/t/root-for-dji-drones-and-remotes-running-android-for-flight-software.4520723/)
- [DUMLRacer](https://github.com/CunningLogic/DUMLRacer) — 老版本 root exploit
- [DUMLdore](https://github.com/jezzab/DUMLdore) — 固件刷写工具

## 工具脚本

| 文件 | 用途 |
|------|------|
| `duml_probe.py` | DUML 协议探测 (NEO2 飞机 BULK 接口) |
| `ep0_probe.py` | USB EP0 vendor control transfer 扫描 |
| `catch_fastboot.py` | 启动时 ADB 模式捕获 (Python 版) |
| `catch_fastboot2.sh` | 启动时 ADB 模式捕获 (Shell 快速版) |
| `oem_unlock.sh` | OEM 解锁脚本 (fastboot 模式捕获) |
| `rc_stick_read.py` | RC2 WiFi 端口 DUML 数据分析 |
| `stick_test.py` | 8902 端口 DUML 包提取 |
| `stick_diff.py` | DUML payload 对比 (中心 vs 推杆) |
| `aaaa_stick.py` | 0xAAAA 数据包对比分析 |
| `probe_40009.py` | 端口 40007/40009 协议分析 |

## DJI Fly 解密失败分析

### 故障现象

OEM 解锁开关开启 + `reboot bootloader`（被劫持为恢复出厂）后，DJI Fly 启动报错码 15（解密失败），恢复出厂重置无效。

### 根因分析

**确认为 efuse tamper bit 永久烧写。**

通过 fastboot 抓取确认了完整时序：

1. DJI Assistant 2 刷固件后：`unlocked:no`，`Device unlocked: false` — BL 软件标志已重置
2. `fastboot flashing unlock` 执行后：`unlocked:yes` — BL 再次解锁
3. **无论 BL 锁定状态如何，DJI Fly 始终解密失败（错误码 15）**

结论：
- BL 的 `unlocked` 标志只是**软件状态**，可通过刷固件重置
- 但高通 efuse 中的 **tamper bit 已永久烧写**，记录了"设备曾被解锁"
- DJI Fly 检查的是 **efuse 层面的 tamper 标记**，而非 bootloader 软件状态
- **efuse 不可逆** — 刷固件、恢复出厂、重新锁定 BL 均无法清除
- 这是硬件级别的一次性熔断，等同于**硬件永久改变**

### Fastboot 完整信息

```
(bootloader) unlocked:yes
(bootloader) secure:yes
(bootloader) product:lahaina
(bootloader) variant:QCS EMMC
(bootloader) current-slot:b
(bootloader) slot-count:2
(bootloader) serialno:a4a4d92b
(bootloader) max-download-size:180879360
(bootloader) kernel:uefi

Verity mode: true
Device unlocked: true
Device critical unlocked: true
```

### Verified Boot 状态

```
ro.boot.verifiedbootstate = orange   ← BL 解锁，启动链未验证
ro.boot.flash.locked = 0             ← BL 未锁定
ro.boot.veritymode = enforcing       ← dm-verity 仍执行
ro.oem_unlock_supported = 1
```

### TEE 详细状态

**DJI 加密状态**: `persist.dji.crypto.state = 15` （错误码 15，解密失败）

| TEE 组件 | 状态 | 说明 |
|----------|------|------|
| qfprom (efuse) | `780000.qfprom` 在线 | 高通 efuse 控制器 |
| QSEE | `/dev/qseecom` 存在 | 安全执行环境设备节点正常 |
| Keymaster 4.1 | running (PID 545) | 密钥管理服务 |
| Gatekeeper | running | 凭据验证 |
| qteeconnector | running | TEE 连接器 |
| secureprocessor | running | 安全处理器 |
| secureelement | running | 安全元件 |
| FBE 加密 | encrypted, type=file | `dm-default-key` 文件级加密 |
| SELinux | permissive (Magisk) | 所有 AVC permissive=1 |

**qfprom 寄存器读取:**
- `feat_conf_m7`: `00 e0 00 00`
- `feat_conf_m9`: `00 00 07 00`
- `gpu_model_bin`: `ac 00`

**dmesg 关键日志:**
- `dji_link` (active_process) 持续调用 `vendor_hal_qseecom_default` 失败 — DJI 链路服务不断尝试 TEE 验证但被拒
- `DUSS` 系统 USB/LTE 通道报错 — 无飞机连接时的正常超时

**结论:** TEE 硬件本身仍在运行，但 BL 解锁触发了 TEE 内部的 tamper 响应，DJI 加密密钥被标记为无效。`persist.dji.crypto.state=15` 是最终结果。

### DJI Fly 自毁机制

DJI Fly 检测到 `persist.dji.crypto.state=15` 后会**自我卸载**，不留任何 APK。

**DJI Fly 的安装方式:**
- 不在 system/product/vendor 分区中预装
- 存储在 `/dji_apk/app.img`（406MB, 版本 11.94.10.85）
- 格式: `IM*H` + `PRAK` + `TBIE` 加密，标记为 `flyapp`
- 安装时通过 TEE (QSEE) 解密 → 无 TEE 密钥则无法解密

**验证链条:**
```
dji_link → libtee_util.so → /dev/qseecom (QSEE) → TEE trustlet
    ↓                                                    ↓
qsee_msg_cmac_verify                              读取 efuse tamper bit
qsee_write_root_key                                      ↓
qsee_pkcs12_parse                                  验证失败
qsee_rtk_data_enc                                        ↓
    ↓                                          persist.dji.crypto.state=15
DJI Fly 读取 state=15 → 自我卸载
```

**尝试修复:**
- `setprop persist.dji.crypto.state 0` — 属性可改，但 dji_link 重启后会重新检测 efuse 并设回 15
- 固件 payload.bin 中 system/product 分区均无 DJI Fly APK
- app.img 是 TBIE 加密的，无法在没有 TEE 密钥的情况下解密
- 唯一获取解密 APK 的方式：从另一台正常 RC2 提取

**潜在绕过方向（未验证）:**
1. Frida hook `dji_link` 中的 `qsee_msg_cmac_verify` 使其返回成功
2. 二进制 patch `dji_link` 跳过 TEE 验证逻辑
3. 替换 `libtee_util.so` 绕过 QSEE 调用
4. 从正常 RC2 提取已解密的 DJI Fly APK 直接安装

### devinfo 分区

4096 字节全零 — 解锁状态不存储在此分区，确认存在 efuse 中。

### secdata 分区

25KB ELF 文件（ARM 64位），高通安全相关可信应用（QSEE trustlet）。

### DJI 特有分区

| 分区 | 大小 | 挂载点 | 说明 |
|------|------|--------|------|
| `dji_apk` (p80) | 512MB | `/dji_apk` | DJI 应用存储 |
| `dji_persist` (p78) | 120MB | `/mnt/dji_persist` | DJI 持久数据 (ext4) |
| `blackbox` (p79) | 2GB | — | 黑匣子/飞行记录 |
| `quantumsdk` (p86) | 40MB | — | 量子安全SDK? |
| `qmcs` (p85) | 30MB | — | 未知 |

### dji_persist 分区内容

**设备证书:**
- `device.cer` — 设备证书
- `device.p12` — 设备私钥 (PKCS#12)

**Sparrow2 无线通信模组固件:**
- 13 个频段变体: wa020, wa140, wa141, wa150, wa151, wa152, wa233, wa234, wa341, wa521, wa530, wa720, universal
- 每个含: ap.img, cp.img, dsp.img, l1c.img, ipc.bin, pwr.bin, cp_nvram.bin
- 射频校准数据: `sparrow2/cali/` (rf_nvram, cp_nvram, amt, share_info 等)

**设备信息:**
- WiFi MAC: `[REDACTED]` (`wlan_mac.bin`)
- 语言: zh-CN (`system_persist/language_persist.txt`)
- 激活标志: `active_flag.bin`
- 量产标志: `mass_flag.bin`

**固件升级记录:** (`upgrade_center/qcom/cfg/device_info.json`)

| 模块 | 固件包 | 大小 |
|------|--------|------|
| rc331_0205 | v00.01.12.50 (2025-10-27) | 964MB |
| rc331_0200 | v11.94.10.85 (2025-12-04) | 406MB |
| rc331_1400 | v10.00.17.02 (2025-12-01) | 23MB |
| rc331_0600 | v10.06.00.46 (2025-08-04) | 106KB |

## Root 获取

### 完整流程

1. BL 解锁: `fastboot flashing unlock` + `fastboot flashing unlock_critical`
2. 从 DJI 官网下载 RC2 固件 (`3cfcd102b40e54ee73a0c7ddae1861a5.cache`, 964MB)
3. 固件结构: 480 字节 DJI 头 (`IM*H`, PRAK auth, no enc, QCS62) + ZIP
4. ZIP 内含: `META-INF/`, `payload.bin` (964MB), `payload_properties.txt`
5. 使用 `payload-dumper --partitions boot` 提取 `boot.img` (96MB, `ANDROID!` header)
6. Magisk v30.7 patch → `magisk_patched-30700_2uOiI.img`
7. `fastboot flash boot_b magisk_patched-30700_2uOiI.img`
8. 重启，安装 Magisk APK，获得完整 root

### 远程访问

- **Termux SSH**: `sshpass -p "[REDACTED]" ssh -p 8022 [REDACTED]`
- **Root 命令**: `su -c 'command'`
- **分区 dump**: `su -c 'dd if=/dev/block/by-name/xxx of=/sdcard/xxx.bin bs=4096'`

### 当前状态

- **Magisk v30.7** 已安装
- **BL**: unlocked + critical unlocked
- **Root**: 完整 root (su)
- **Slot**: boot_b 已刷入 Magisk patched image
- **系统运行模式**: armv8l (32位)，APK 需使用 armeabi-v7a

### 已安装工具

| 包名 | 说明 |
|------|------|
| `com.dpad.fuli` | 开发助手 (system shell) |
| `com.dpad.devicetest` | DJI 设备测试 |
| `com.dpad.setup` | DJI 初始设置 |
| `com.fly.simulator` | 飞行模拟器 |
| `bin.mt.plus` | MT 管理器 |
| `com.termux` | Termux (SSH 8022) |
| `app.lawnchair` | Lawnchair 启动器 |
| `com.topjohnwu.magisk` | Magisk |

## 教训

- **`reboot bootloader` 在 DJI 设备上会触发恢复出厂** — 切勿执行
- **`fastboot flashing unlock` 会永久烧写 efuse tamper bit** — 不可逆，刷固件也无法恢复
- **DJI Fly 检查 efuse 而非 BL 状态** — 错误码 15 = efuse tamper bit 被烧，硬件级永久损坏
- **DJI 的 adbd 是深度定制的** — 所有常规 ADB 突破方法均无效
- **开发助手是核心工具** — 提供 system shell 和硬件模式切换

## Framework Patch — 蓝色 Overlay 移除

### 问题

`persist.dji.crypto.state != 4` 时，`ActivityManagerService` 会画一个全屏蓝色 SYSTEM_OVERLAY 显示"飞机应用解密失败，错误码 (X)"，阻止正常使用。

### 检查逻辑（反编译自 services.jar）

**ActivityManagerService.java:7505-7510:**
```java
int i3 = SystemProperties.getInt("persist.dji.crypto.state", 0);
if (4 == i3 || 10 == i3) {
    this.mAtmInternal.startHomeOnAllDisplays(currentUserId, "systemReady");
} else {
    showDJIFLYWarningWindow(i3);  // ← 蓝色全屏 overlay
}
```

**SystemUiHelper.isDJICryptoSuccess():**
```java
// state 必须等于 "4" 才返回 true，否则阻止 APK 安装等操作
String str = SystemProperties.get("persist.dji.crypto.state", "0");
return "4".equals(str);
```

**DjiServicesHelper.bootCompleted():**
- `state == 4` 时清理 `/data/fly_self.img`
- 其他值时广播解密错误

### Patch 方法

1. baksmali 反编译 `classes.dex` / `classes2.dex`
2. **AMS patch**: 将 `if-eq v1, v0, :cond_264` 改为无条件 `goto :goto_264`，跳过 overlay
3. **SystemUiHelper patch**: `isDJICryptoSuccess()` 开头插入 `const/4 v0, 0x1; return v0`，永远返回 true
4. smali 重编译回 dex，打包成 `services_patched.jar`
5. 做成 Magisk 模块 `dji-crypto-bypass` 覆盖 `/system/framework/services.jar`

### 效果

- 蓝色 overlay 消失，正常进桌面
- `isDJICryptoSuccess()` 永远返回 true，APK 安装限制解除
- framework 层不再检查 crypto.state

## Zygisk + LSPosed

| 组件 | 版本 | 状态 |
|------|------|------|
| Zygisk | Magisk 30.7 内置 | 已启用 |
| LSPosed | v1.9.2 (7024) 官方版 | 已激活 |

**注意事项:**
- DJI 定制了 `persist.dji.zygote_policy=4`，boot_completed 后会杀掉 zygote 重启，导致 Zygisk 注入失效
- 解决: `resetprop persist.dji.zygote_policy 0` (已持久化)
- JingMatrix fork v1.11.0 与 Magisk 30.7 不兼容，管理器检测不到 daemon，需用官方 v1.9.2

## 存储扩展

### SD 卡融合 (Adopted Storage)

```
sm partition disk:179,24 private   # 全部融合为内部存储
```

| 存储 | 容量 | 说明 |
|------|------|------|
| 内部 eMMC | 22GB | /data |
| 融合 SD 卡 | 119GB | dm-crypt 加密，/mnt/expand/ |
| **总计** | **141GB** | |

### Swap 配置

| Swap | 大小 | 优先级 | 说明 |
|------|------|--------|------|
| zRAM | 1.5GB | 高 (32758) | 压缩内存，优先使用 |
| /data/swapfile | 2.0GB | 低 (10) | eMMC，zRAM 满了才用 |
| **总计** | **3.5GB** | | RAM 1.75GB + Swap 3.5GB = 5.25GB 虚拟内存 |

## 开机自启脚本 (Magisk service.d)

| 脚本 | 功能 | 延迟 |
|------|------|------|
| `swap.sh` | 挂载 2GB eMMC swap | 10s (后台) |
| `sshd.sh` | 启动 Termux sshd (端口 8022) | 15s (后台) |

## DJI 系统工具

### 系统二进制

| 工具 | 路径 | 功能 |
|------|------|------|
| `dji_link` | /system/bin/ | 核心通信 — DUML 消息总线、USB 通信、TEE 验证、激活 |
| `dji_mb_ctrl` | /system/bin/ | DUML 消息总线控制器，可直接给飞机发底层指令 |
| `dji_decrypt` | /system/bin/ | 解密工具 |
| `dji_config_store` | /system/bin/ | 配置存储 |
| `dji_amt` | /system/bin/ | AMT 测试工具 |
| `dji_upgrade` | /system/bin/ | 固件升级 |
| `dji_lte` | /system/bin/ | LTE 4G 增强图传 |
| `dji_sdrs_agent` | /system/bin/ | SDR 通信代理 |
| `dji_wlm` / `dji_wlm_slave` | /system/bin/ | 无线链路管理 |
| `dji_blackbox` | /system/bin/ | 黑匣子记录 |
| `dji_gps_update` | /system/bin/ | GPS 固件更新 |
| `dji_verify` / `dji_verify_self` | /system/bin/ | 完整性校验 |

### dji.json 核心配置 (/vendor/etc/dji.json, 187KB)

- **platform**: `rc331`, machine_id=0
- **HAL 设备列表**: usb-bulk-host, /dev/ttyGS0, /dev/ttyACM0-1, /dev/ttyUSB0-4, /dev/ttyHS3-4, GPIO, Sparrow2 bulk
- **blackbox**: /blackbox/misc, 端口 8919, 8 个通道 (file_id, osal_info, mb_msg, tm_msg, rti_msg, data_info, MCU, LTE)
- **消息合并**: MTU 4096, 2ms 周期
- **param_manager**: dji_link (hdvt_gnd 通道), dji_sdrs_agent

### 内部网络路由 (dji_start_system.sh)

遥控器 ↔ 飞机之间的子网架构：
```
192.168.41.x  — 主通信子网
100.x / 101.x — 图传链路
120.x / 121.x — 通信通道 A
130.x / 131.x — 通信通道 B
140.x / 141.x — 通信通道 C
网关: 192.168.50.2 (飞机端)
```

### 黑匣子分区 (/blackbox, 1.9GB)

| 目录 | 内容 |
|------|------|
| `dji_logs/logs/` | Android log (34MB) + kernel log (2MB) |
| `dji_logs/tombstones/` | crash dumps |
| `dji_logs/anr/` | ANR traces |
| `RMRecord/` | 遥控器录制记录 |
| `mcu/` | MCU 日志 |
| `lte/` | LTE 模块日志 |
| `sdrs_log/` | SDR 通信日志 |
| `upgrade_logs/` | 固件升级日志 |

### 隐藏 Vendor App

| 包名 | APK 路径 | 说明 |
|------|----------|------|
| `com.dpad.devicetest` | /vendor/app/dpad_devicestest/ | 产测2.0 (单板/整机/农机/老化/项目测试) |
| `com.dpad.fuli` | /vendor/app/dpad_fuli/ | 开发助手 + GoShare 投屏 |
| `com.dpad.setup` | /product/priv-app/dpad_setup/ | 首次激活向导 |
| `com.fly.simulator` | /vendor/app/fly_simulator/ | 飞行模拟器 (v1.2.1, 无独立 Activity) |
| `dpad_settings` | /vendor/app/dpad_settings/ | DJI 自定义设置 |
| `CneApp` | /vendor/app/CneApp/ | Qualcomm 连接引擎 |
| `QCC-TR-UI` | /vendor/app/QCC-TR-UI/ | QCC 传输 UI |
| `gboard_go` | /vendor/app/gboard_go/ | Google 输入法精简版 |

## 硬件详情 (来自 DJI 内部维修培训 PPT)

### 核心板芯片

| 序号 | 芯片 | 功能 |
|------|------|------|
| 1 | **S2 (Sparrow2)** | 图传基带芯片 — 数字信号处理、编码、调制 |
| 2 | **PMIC** | SOC 电源管理 |
| 3 | **DDR** | 数据存储 |
| 4 | **Charger** | 电池充放电管理 |
| 5 | **IMU** | 惯性测量单元（加速计+陀螺仪） |
| 6 | **MCU** | 主控单元 |
| 7 | **IE1000** | 图传射频芯片 |
| 8 | **EMMC** | 系统闪存、固件、用户数据 |
| 9 | **Compass** | 地磁传感器 |
| 10 | **WIFI 芯片** | 无线网络 |
| 11 | **SOC (QCS5430)** | 主处理器 |

### 硬件架构

```
          ┌─ 3色LED×1 + 绿色LED×4 ─┐
左电位器摇杆 ─┤   GPS按键板              ├─ 右电位器遥杆
          │ 急停/返航键  CNS切换键    │
          │ 开关机键     蜂鸣器      │
录像按键板 ─┤                         ├─ 拍照按键板
扬声器 ────┘           │             └
                      │
              ┌───────┴───────┐
              │    核心板      │
   屏幕 ──────┤ Ant0-3 (4天线) ├────── C1/C2按键板
   电池1 ─────┤ MCU  S2  信号  ├────── 左/右波轮板
              │ SD  Type-C    ├────── 电池2
              └───────────────┘
```

### 与 DJI RC (一代) 对比

| 差异 | DJI RC 2 | DJI RC |
|------|----------|--------|
| 天线 | 4天线双发四收 (**外置**) | 2天线单发双收 (内置) |
| Type-C | 1 个 | 2 个 (盖子里还有一个) |
| LOGO | "RC 2" | "DJI RC" |
| 图传 | **O4** 20km 1080P 60fps | O3+ |
| 内存 | 32GB | 32GB |

### 维修测试方案

| 序号 | 测试项目 | 测试软件 | 说明 |
|------|----------|----------|------|
| 1 | 一次认证 | **ET8FY10** | 免激活产测，重启失效 |
| 2 | 大包升级 | **DA2** | 固件更新到最新 |
| 3 | 整机APP功能测试 | 产测APP | 检查各项功能 |
| 4 | 整机外设链路测试 | **ET8FY13** | 硬件链接检测 (Labview + DJI虚拟COM口) |
| 5 | 整机漏光检查 | 目视 | 屏幕漏光 |
| 6 | APP对频测试 | 产测APP | 与飞机对频 |
| 7 | 电池ID写入 | **ET8FY14** | 更换电池后重写ID |

### 可更换模块

GPS按键板、录像按键板、拍照按键板、扬声器组件、拨轮板&C1C2组件、波轮组件、电池、上盖组件(含屏幕)

### 故障排查流程

1. **无法开机**: 检查电量LED → 充电激活 → 检查双电池 → 检查核心板-GPS排线 → 核心板/GPS板故障
2. **图传异常丢失**: 检查固件版本 → 拆机检查天线座子 → 核心板故障
3. **DP屏幕出图失败**: 换 DP-TypeC 线 → 检查显示器DP模式 → 核心板故障

## DJI 包管理器清单 (dji_pms_manifest.json)

DJI 通过 `/vendor/etc/dji_pms_manifest.json` 控制哪些 Android 原生应用保留/裁剪：

- **white_list**: 保留的 app（存储、蓝牙、Gallery、音乐、WebView、Launcher3、SystemUI 等）
- **black_list**: 被裁剪的 app — **大量 Android 原生应用被移除**

### 被裁剪但仍存在 APK 的应用

| APK | 路径 | 说明 |
|-----|------|------|
| QCC | /system_ext/app/QCC/ | Qualcomm 连接中心（已恢复安装） |
| QCC-AUTHMGR | /system_ext/app/QCC-AUTHMGR/ | QCC 认证管理（已恢复安装） |
| NetworkSetting | /system_ext/app/NetworkSetting/ | 移动网络设置（已恢复安装） |
| QCC-TR-UI | /vendor/app/QCC-TR-UI/ | QCC 传输 UI（已安装） |
| dpad_settings | /vendor/app/dpad_settings/ | DJI 自定义设置（已安装） |

### 被完全删除的应用（APK 不存在）

浏览器 (Browser2)、日历 (Calendar)、时钟 (DeskClock)、文件管理器、相机 (Camera2/SnapdragonCamera)、电话/联系人/短信、FM 收音机 (FM2)、NFC、传感器测试 (QSensorTest) 等。

## 系统能力发现

### CPU 频率（Performance Governor 全开）

| 核心 | 频率 | 类型 |
|------|------|------|
| CPU 0-3 | 1.96GHz | 小核 (Cortex-A55) |
| CPU 4-6 | 2.4GHz | 大核 |
| CPU 7 | **2.7GHz** | 超大核 |

### 电池

- 双电池设计，Li-ion
- **60W PD 快充**: 12V / 5A (AC powered)
- 温度传感器: msm-skin-therm

### 多媒体能力

| 功能 | 状态 | 说明 |
|------|------|------|
| **蓝牙音频** | 支持 | SBC/AAC/aptX/aptX HD/**LDAC**/**LC3** (A2DP offload) |
| **WiFi Display (Miracast)** | 服务运行中 | `wifidisplayhalservice` |
| **DisplayPort Alt Mode** | 支持 | Type-C 视频输出 + DP 音频 |
| **HDMI Passthrough** | 支持 | 音频直通 |
| **HDR 显示** | 支持 | `has_HDR_display=true` |
| **Wide Color** | 支持 | `has_wide_color_display=true` |
| **虚拟显示器** | 最大 4096px | |

### 已安装 Magisk 模块

| 模块 | 功能 |
|------|------|
| `zygisk_lsposed` | LSPosed v1.9.2 (Zygisk) |
| `dji-crypto-bypass` | 移除蓝色 overlay + isDJICryptoSuccess 永远 true |

## DJI Fly 安装与变砖事件

### DJI Fly RC2 版本安装

- 群友提取的预解密 APK: `DJI Fly_RC2_1.18.0_07.00.0100.apk(1).1` (417MB)
- 来源: 另一台 RC2 提取，绕过了 app.img TBIE 加密
- 安装方式: `pm install -r -d` 成功
- **误操作**: 在 app 内触发了自动更新，更新后设备卡 boot logo

### 变砖症状

- 卡在 DJI 开机 logo（动态闪烁），无法进入系统
- USB 状态: 仅暴露 ADB 接口 (`18d1:4ee7`)，永久 offline
- WiFi 未启动（boot 未走到 WiFi 服务阶段）
- SSH 不可用（依赖 WiFi + Magisk service.d）
- USB-C 口不输出电力（OTG host 模式未激活，无法接键盘）
- 无法进入 fastboot/recovery/EDL 模式

### 尝试过的恢复方案

| 方案 | 结果 |
|------|------|
| `adb reboot recovery/bootloader/edl` | 拒绝 — device offline |
| `adb reconnect offline` | 重连但仍 offline |
| 原始 USB ADB 协议握手 (pyusb) | CNXN 发送成功但读取响应时设备断开 |
| 拔 SD 卡重启 | 无效 |
| USB 键盘模拟音量下 (Magisk safe mode) | USB-C 不输出电力，键盘无法工作 |
| 各种按钮组合开机 | 均正常启动进入卡 logo 状态 |
| DJI Assistant 2 | 不识别 — 需要 `2CA3:0020` DBUS 接口，设备只暴露 ADB |
| 等待 30+ 分钟 | 无变化 |
| 拆机 (尝试进 EDL) | 已拆开，PCB 版本与社区参考图不同（封装更先进） |
| OTG 键盘 (音量减+电源) | 成功关机，确认按键映射有效 |
| OTG 以太网 | 链路建立但 RC2 无网络包（boot logo 阶段网络栈未运行） |
| AOA HID 键盘模拟 | 注册成功但发送事件 pipe error（DJI USB 栈不支持 AOA） |
| PCB 测试点短接 GND | 测试点众多无标识，逐个尝试中，尚未触发 EDL/fastboot |
| ADB brute force 抢窗口 (500次) | 失败 — adbd 上线即 offline，无正常窗口期 |
| USB reset + ADB 循环 (50次) | 失败 — reset 后 adbd 仍 offline |
| 伪装 DJI 身份 CNXN | 设备主动断开 USB 连接 |
| AOA 切换 accessory+ADB (`18d1:2d01`) | 成功切换模式！但 ADB 仍 offline，accessory 通道无 handler |
| AOA accessory 通道发送 DUML 命令 | 超时 — 设备端 boot logo 阶段无 accessory handler |
| USB control vendor request 全扫描 | 0x33 返回 AOA 版本 (0x0200)，无 DJI 私有命令 |
| USB gadget 配置操作 (SET_CONFIG) | 无法触发新 USB 模式 |
| ADB AUTH 签名认证 (RSA key) | adbd 不回应 CNXN，根本走不到 AUTH 阶段 |
| EP0 control transfer 溢出 (4KB vendor req) | 接受但不崩溃 — USB 栈缓冲区足够 |
| AOA string 溢出 (4KB × 6 strings) | 全部接受，不崩溃 |
| HID 注册洪泛 (255 个 HID 设备) | 全超时但不崩溃 |
| GET_DESCRIPTOR 溢出 (wLength=65535) | 无异常 |
| SET_ADDRESS 篡改 + SET/CLEAR_FEATURE | 100 轮无效 |
| Bulk + Control 并发轰炸 (200 轮) | 不崩溃 |
| 无电池纯 USB 供电启动 | 板子不拉电流，无法启动 |

### USB 攻击面分析

**ADB 路线已确认死亡。所有软件层面攻击均失败。** DJI 魔改的 adbd 在内核层面锁死：
- 不响应任何 ADB CNXN 握手（无论身份标识如何）
- 收到 bulk 端点数据后主动断开 USB 连接
- USB reset 后重新初始化仍为 offline 状态
- 无时序窗口可利用（500次高频尝试均失败）

**AOA 发现：** 设备支持 AOA 2.0，可通过 control transfer 成功切换到 accessory+ADB 模式 (`18d1:2d01`)，暴露两个接口：
- IF0: AOA accessory 数据通道 (class 0xFF/0xFF) — 可写入但设备端无 handler
- IF1: ADB (class 0xFF/0x42) — 仍 offline

**USB vendor request 发现：**
- `0x33` (IN): 返回 `0x0200` — AOA 协议版本
- `0x34` (OUT): 接受 — AOA SEND_STRING (可承受 4KB 数据不崩溃)
- `0x35` (OUT): 接受 — AOA START_ACCESSORY
- `0x3a` (OUT): 接受 — AOA REGISTER_HID
- 无 DJI 私有 vendor request 响应

**USB 栈稳健性：** Qualcomm kernel 5.4 的 USB gadget 驱动极其稳健，经受了溢出、洪泛、并发攻击均未崩溃。标准 fuzzing 无法打穿。

### RC2 按键定义 (来自社区)

| 测试点/按键 | 映射 |
|-------------|------|
| 时钟 (Clock) | 音量减 (Volume Down) |
| 电源 (Power) | 音量加 (Volume Up) |
| 触发方式 | 串联 1kΩ 电阻接地 |

### 变砖原因分析

DJI Fly 更新后检测到 TEE 失效 (efuse tamper bit)，在启动早期进入死循环。系统卡在 logo 阶段：
- 内核和 init 正常运行（adbd 已启动）
- DJI 魔改的 adbd 在 boot 完成前拒绝 ADB 连接
- USB 未切换到 DJI DBUS 模式（`2CA3:0020`），DJI 工具无法通信

## DJI Assistant 2 逆向分析

### 通信架构

DJI Assistant 2 **不走 ADB**，通过私有 DBUS 协议与设备通信：

| 组件 | 功能 |
|------|------|
| `DJIService.exe` (17MB) | 主服务进程 |
| `DJIRc2Service.dll` (4MB) | RC2 专用通信/升级逻辑 |
| `DJIDevice.dll` | USB 设备检测与管理 |
| `fs_usb.dll` | USB bulk 传输驱动 (libusb) |
| `fs_dbus_lib.dll` | DBUS 协议实现 |

### USB 设备检测

DJI 通过 `dbus_pc.json` 配置 USB 匹配规则：
- **VID `0x2CA3`** — DJI 自有 Vendor ID
- **PID `0x0020`** — DBUS 通信接口
- **Interface 3** — DBUS 协议
- **Interface 5** — v1 协议

驱动列表支持的 VID/PID：
| VID | PID | 用途 |
|-----|-----|------|
| `2CA3` | `0020` | DJI DBUS 主通信 |
| `2CA3` | `0022` | DJI DBUS (新型号) |
| `2CA3` | `0025` | DJI DBUS (另一型号) |
| `2CA3` | `1021` | DJI 正常模式 (RC2 等) |
| `2CA3` | `1022` | DJI 另一型号 |
| `2CA3` | `1023` | DJI 另一型号 |
| `2DC9` | `0001` | DJI 新 VID |
| `2756` | `000B` | DJI 相关 |
| `05C6` | `1021` | **Qualcomm** (刷机/诊断) |

### 固件升级流程

从 `DJIRc2Service.dll` 逆向的升级协议：

```
1. ActionEnterUpgrade
   → 发送 DUSS 命令 0x07 (Enter Upgrade Mode)
   → 等待设备切换到 loader 状态

2. ActionDoUpgradePrepare
   → 协商传输方式 (FTP 或 bulk transfer)
   → 检查是否支持 FTP

3. 固件传输
   → 通过 FTP 或 USB bulk 传输固件包
   → 进度回调: "Firmware transfer progress is %2"

4. ActionDoUpgradeVerify
   → 校验固件完整性

5. ActionDoReboot
   → 重启设备

超时: 进入升级模式后 180 秒内需要检测到 loader 状态
特殊: 2401 模块需要设备重启后等待 50 秒
```

### 固件缓存

DJI Assistant 2 缓存了 RC2 固件包：

| 文件 | 大小 | 说明 |
|------|------|------|
| `3cfcd102b40e54ee73a0c7ddae1861a5.cache` | 1010MB | 完整固件 (PRAK, 无加密) |
| `bcdf0d0662bd2792c3298a71893c20ac.cache` | 426MB | 分区固件 |
| `830557c4854307f814c791efee07627f.cache` | 24MB | 小分区 |
| `1ec2070158c4a9906a20e408f78fcbd7.cache` | 108KB | 配置/元数据 |
| `de0e721acc8e65dd7010e07c5d648742.cache` | 2.5KB | 配置/元数据 |

固件头部结构：
```
Magic: IM*H
Auth: PRAK (Public Release Auth Key, 无加密)
平台: QCS62 (Qualcomm QCS6250)
型号: 0205
```

### DJI Assistant 2 配置

`defaultsettings.ini` 支持设备列表：
```
wm1605|hg330|hg330_ds|hg330_vtx|asvl01_vtx|wa233|wa140|wa234
```

注意: RC2 不在此列表中，可能通过 DJIRc2Service.dll 插件动态支持。

### 日志加密

DJI Assistant 2 的所有日志 (`ui_ass2.log`) 均进行了 base64 加密，无法直接读取。

---

*探索日期: 2026-03-10 ~ 2026-03-16*
*当前状态: **已变砖，已拆机，ADB 软件攻击面已穷尽** — DJI Fly 自动更新后卡 boot logo。所有 ADB/USB 软件层面恢复手段均已尝试并失败。仅剩物理方式（PCB 测试点进 EDL 9008，需 1kΩ 电阻+万用表）或寄 DJI 官方售后。*
*⚠️ 严禁回锁 BL — 回锁可能导致硬砖（vbmeta 校验失败无法启动）。售后拒修。*
*⚠️ **切勿在 root 后的 RC2 上更新 DJI Fly** — 更新后检测 TEE 失效会导致无法启动。*
