# WatchTap

一个基于 **libxposed API 102** 的 LSPosed 模块，面向非 ColorOS（实测 HyperOS / Android 15–17）设备上的 **OPPO 健康（`com.heytap.health`）+ OPPO Watch** 生态：

- 打通 **手表睡眠模式 → 手机免打扰** 自动联动
- 补齐 **手机闹钟 ↔ 手表双向联动**（响铃推送、手表端关闭 / 推迟 5 分钟）
- 支持 **手表心率按需拉取** 与 **全量蓝牙 BLE 报文抓包分析**

---

## 目录

- [功能一览](#功能一览)
- [安装与配置](#安装与配置)
- [OPPO 健康版本适配矩阵](#oppo-健康版本适配矩阵)
- [核心工作原理](#核心工作原理)
- [蓝牙协议与逆向实测结论](#蓝牙协议与逆向实测结论)
- [排查与调试](#排查与调试)
- [从源码构建](#从源码构建)
- [项目结构](#项目结构)
- [已知限制与免责声明](#已知限制与免责声明)

---

## 功能一览

| 功能 | 说明 |
|---|---|
| **状态总览** | 实时展示手表睡眠模式、手机勿扰状态、生理睡眠状态与最近上报时间；超过 5 分钟未更新会标橙提示「上次记录」 |
| **睡眠模式联动勿扰** | 手表进入睡眠模式 → 手机自动开启勿扰（`INTERRUPTION_FILTER_ALARMS`，仅放行闹钟）；支持「同步静音」开关 |
| **联动开关显示修复** | 绕过 ColorOS ROM 检测，在非 ColorOS 手机上恢复 OPPO 健康「睡眠模式联动手机免打扰」设置项可见性 |
| **手机闹钟双向联动** | 手机响铃即时推送到手表；手表点「关闭」或「推迟（5 分钟）」直接操作 HyperOS 系统时钟原生闹钟 |
| **心率按需拉取** | 通过复用 OPPO 健康发送通道手动触发心率同步（`sid=5, cid=12`），展示最新值、区间与点数 |
| **自动化通知** | 睡眠模式切换时由宿主进程发出安静通知（低重要级通道），便于 Tasker / MacroDroid 等自动化工具触发 |
| **离线报文采集** | 可按需开关全量收发报文录制，按日存储、单文件 32MB 自动切分且不主动删除 |
| **诊断与更新** | 内置勿扰写入三路径诊断、运行详情、操作日志折叠查看与 GitHub Release 检查更新 |

### 三页原生界面（v2.23.0+）

采用深色背景、薄荷绿强调色与原生卡片布局，窄屏与大字体下自动纵向排布：

| 页面 | 内容 |
|---|---|
| **总览** | 手表睡眠模式、手机勿扰、生理睡眠、最近上报时间；手表心率与「上报一次」；勿扰权限引导与手动切换 |
| **联动** | 手机闹钟同步、同步静音、通知其他应用、报文采集开关 |
| **工具** | 兼容版本展示与开关修复、刷新状态、勿扰写入诊断、可展开运行详情与操作日志、检查更新 |

---

## 安装与配置

### 环境要求

- Android 12+（`minSdk = 31`，`targetSdk = 34`）
- LSPosed（支持 libxposed API 102，实测 LSPosed 2.2.1）
- 已安装 OPPO 健康（`com.heytap.health`）
- 实测设备：OPPO Watch X2 + HyperOS 4.0（Android 17）

### 1. 安装模块

从 [Releases](https://github.com/T-rabbit/WatchTap/releases) 下载最新 `WatchTap-v*.apk` 并安装（沿用固定签名 `e9f5acff…`，旧版可直接覆盖安装）：

```bash
adb install -r WatchTap-v2.24.0.apk
```

### 2. 启用模块并勾选作用域

**作用域必须同时勾选两个应用**：

- `com.heytap.health`（OPPO 健康）
- `com.android.deskclock`（系统时钟，用于手机闹钟联动）

**GUI 方式**：LSPosed 管理器 → 模块 → 启用 WatchTap → 勾选上述两个作用域 → **重启设备**（首次添加 `com.android.deskclock` 作用域后需重启生效）。

**命令行方式**（LSPosed 自带 `lspctl`）：

```bash
adb shell su -c "lspctl module enable --user=0 dev.watchtap"
adb shell su -c "lspctl scope add --user=0 dev.watchtap com.heytap.health"
adb shell su -c "lspctl scope add --user=0 dev.watchtap com.android.deskclock"
```

### 3. 授予勿扰权限并开启联动开关

1. 授予 WatchTap 勿扰访问权限（App 首页顶部未授权时也会出现红色引导条）：
   ```bash
   adb shell cmd notification allow_dnd dev.watchtap
   ```
   或前往 **系统设置 → 通知 → 勿扰权限访问 → 勾选 WatchTap**。
2. 打开 WatchTap → **工具 → 修复联动开关显示**（若需要），随后打开 OPPO 健康 → **设备 → 睡眠设置**，打开 **「睡眠模式联动手机免打扰」**。

验证系统勿扰状态：

```bash
adb shell settings get global zen_mode   # 0=关, 3=仅闹钟
```

---

## OPPO 健康版本适配矩阵

所有核心 Hook 均采用「候选类名 + 方法签名校验 + 报文实例去重」策略，**向后兼容旧版本**：

| Hook 目标 | 6.11.11 / 6.11.10 / 6.11.7 | 6.10.15 | 更早未混淆版 |
|---|---|---|---|
| **手表睡眠模式** | `com.heytap.device.sleep.o#c(SleepModelSettings)` | `com.heytap.device.sleep.n#c(SleepModelSettings)` | `SleepModeManager#onReceiveDeviceSleepModeData` |
| **全量入站消息** | `et.e#onMessageReceived(String, MessageEvent)` | `xs.e#onMessageReceived(String, MessageEvent)` | `BTClient#onMessageReceived` |
| **入站兜底** | `LM3Message$mMessageCallback$1#onMessageEvent` | 同左 | 同左 |
| **生理睡眠状态** | 报文 `sid=5, cid=0x20`（`f3`: `1`→睡眠 / `2`→清醒） | 同左 | `SleepStateRepository#reportSleepState` |
| **联动开关可见性** | `SleepDataServiceImpl#H0()Z` | `SleepDataServiceImpl#D0()Z` | `isPhoneSupportZenModeLinkage()` |
| **ROM 版本判据** | `com.heytap.health.base.app.v#g()I` | 同左 | `SystemUtils#getRomVersionCode()` |
| **闹钟控制器** | `com.heytap.wearable.watch.clock.manager.d`（`alarmClockRing` / `dismissClock` / `snoozeClock`） | 同左 | 同左 |
| **主动发送通道** | `com.heytap.health.devicemanager.client.impl.multiple.k#h(role, mac, MessageEvent, cb)` | 同左 | 同左 |
| **手表闹钟回传** | `com.heytap.wearable.watch.export.ClockSyncHandler#onMessageReceived` | 同左 | 同左 |

> 最新已核对构建：OPPO 健康 **`6.11.11_ef2b993_261127`**（`versionCode = 6111100`，官方应用内升级通道发布）。

---

## 核心工作原理

### 1. 睡眠模式 → 手机免打扰联动

OPPO 健康原版 `changePhoneDND()` 依赖 ColorOS 私有类 `android.app.OplusNotificationManager` 或 Epona 反射私有接口，在 HyperOS 上会静默失败。WatchTap 改为由模块自主控制勿扰：

```text
手表进入/退出睡眠模式
  ↓
SleepModeManager#c(SleepModelSettings)  /  消息层 cid=0xcc,0x49
  ↓
State.setSleepMode(on, ts, fromPush=true)
  ├─ push() → ContentProvider (StateStore) 更新 UI 状态
  ├─ DirectDnd.set(on, mute)   ← 宿主进程内直接生效，不依赖模块进程存活
  └─ WatchNotify.send(ctx, on) ← 可选发送低打扰通知给自动化软件
```

关键设计约束：

- **`targetSdk` 必须固定为 `34`**：从 Android 15（API 35）开始，`targetSdk >= 35` 的应用调用 `setInterruptionFilter()` 会被系统降级为应用私有 `AutomaticZenRule`，不会修改全局 `Settings.Global.zen_mode`。
- **使用 `INTERRUPTION_FILTER_ALARMS`（`zen_mode = 3`）而非 `NONE`**：静音通知与来电，但确保手机闹钟正常响铃。
- **勿扰写入三路径 + 实际值复核**（[Dnd.java](app/src/main/java/dev/watchtap/Dnd.java)）：依次尝试 `NotificationManager.setZenMode` → `INotificationManager.setZenMode` → `setInterruptionFilter`，以 `zen_mode` 实际变化为准。
- **开关可见性修复的坑**（[SwitchFixer.java](app/src/main/java/dev/watchtap/SwitchFixer.java)）：只拦截 `SleepDataServiceImpl#H0()` 和 `v#g()` 返回 ColorOS 15（`15`），**绝不能伪造 `isOppoBrand() = true`**，否则 `OPlusDeviceUtils.isFromColorOS14()` 会无 `try/catch` 直接访问不存在的 `com.oplus.os.OplusBuild$VERSION` 导致崩溃。

### 2. 手机闹钟 ↔ 手表双向联动

原版 OPPO 健康仅监听 ColorOS 平台闹钟服务 `com.coloros.alarmclock`，在 HyperOS 上整条链路断开。

```text
手机闹钟响铃
  系统时钟进程 AlarmService.onStartCommand 收到 ALARM_ALERT
    ↓ sendBroadcast(dev.watchtap.ALARM_FIRED)      ← 约 7ms
  OPPO 健康进程 (AlarmLink)
    ↓ 构造 PlatformClockInfo → 反射调用 d#alarmClockRing(info)
  手表弹出闹钟提醒（带「关闭」「推迟」按钮）

手表点「关闭」(sid=10, cid=24)
  → 广播到时钟进程 (ClockChannel)
  → stopAlarmKlaxon + clearAlarmAlertNotification + stopService

手表点「推迟」(sid=10, cid=25)
  → 广播到时钟进程 (ClockChannel)
  → AlarmHelper.snoozeAlarm(ctx, alarm, 5)（原生 5 分钟推迟，时钟 App 显示「已推迟」）
```

- **不创建代理闹钟**：直接注入系统时钟捕获真实响铃，避免双闹钟冲突；并按响铃周期去重。
- **为什么不借用小米运动健康通道**：小米运动健康接管后手机本机不再响铃，且时钟内部硬编码了包名 `"com.mi.health"` 与签名级权限 `com.mi.fitness.permission.CONSOLE_ALARM_RECEIVE`。

### 3. 心率按需拉取与报文采集

- **发送句柄复用**（[HealthTx.java](app/src/main/java/dev/watchtap/HealthTx.java)）：拦截 `multiple.k#h(...)` 捕获真实 `sender`、`role`、`mac`（重连或切换手表时自动刷新），使用三参 `MessageEvent(sid, cid, payload)` 构造器保留默认蓝牙传输通道（四参第三位是 `transport`，不可误传加密标志）。
- **心率协议**（[HeartRate.java](app/src/main/java/dev/watchtap/HeartRate.java)）：
  - 请求 `SEND sid=5, cid=12`：`08 <start_ts varint> 10 <end_ts varint>`
  - 响应 `RECV sid=5, cid=12`：`f2=基准时间戳`，`repeated f4={f1=相对秒, f2=bpm, f3=flag}`
- **离线报文采集**（[Capture.java](app/src/main/java/dev/watchtap/Capture.java)）：由 UI 开关（经 `watchtap_prefs.txt`）或标记文件 `capture_on` 触发，输出至 `/sdcard/Android/data/com.heytap.health/files/capture/<yyyyMMdd>/frame.log` 与 `meta.log`，超过 32MB 自动轮转切分。

---

## 蓝牙协议与逆向实测结论

以下结论均基于真机抓包与字节码反编译实测得出：

1. **手表手动切换睡眠模式不会主动推包**
   清空日志后在手表上切换睡眠模式并观察 35 秒，仅收到 4 条 `sid=2` 心跳，发送 0 条。App 仅在**蓝牙建连**或**修改睡眠设置项**时读取一次状态，无周期轮询。
2. **握手与能力清单与手机 ROM 品牌无关**
   握手包（`sid=1, cid=0x7`）仅包含手表自身协议版本、MAC、固件与型号；手机发出的 182 字节能力清单（`sid=1, cid=0x64`，`PermissionProto$Permission`）仅表示云端服务权限（如 `SLEEP_SERVICE=0x2`、`WATCH_FACE=0x5`、`WALLET_DEVICE_WALLET=0x11`、`HEALTH_AI_AGENT=0x14` 等 18 项）。实测强行改写 `SLEEP_SERVICE` 权限位（182B → 185B）对手表行为无任何影响。
3. **关键 Protobuf 结构与 `sid/cid` 对照**

   `FitnessProto$SleepModelSetting` 字段：`1=time`、`2=accordRestSwitch`、**`3=startNow`（存在且为 1 表示开启，缺失表示关闭）**、`4=stateSync`、`5=stateSyncTime`。

   | `sid` | `cid` | 说明 |
   |---|---|---|
   | 5 | `0x0c` (12) | 心率历史请求 / 回包 |
   | 5 | `0x20` (32) | `SleepStateChangeNotify` 生理睡眠变更（`f1=startTime`，`f3`: `1=入睡 / 2=退出`） |
   | 5 | `0x49` / `0xcc` | 读睡眠设置（`0xcc` 为 MCU 变体；仅建连首次完整返回 `f3`） |
   | 5 | `0x4a` / `0xcd` | 写睡眠设置 |
   | 5 | `0x4f` / `0xd1` | 设备上报睡眠设置 |
   | 10 | `0x18` (24) | 手表端点击「关闭闹钟」 |
   | 10 | `0x19` (25) | 手表端点击「稍后提醒」 |
   | 1 | `0x64` / `0x6e` / `0xa8` | 功能权限清单 / 手机 DND 能力查询 / 手机 DND 状态同步 |

---

## 排查与调试

### 检查 Hook 是否生效

```bash
adb shell su -c "lspctl hook-debug enable"
# 重启 OPPO 健康 / 时钟后查看，eq=true 表示真正生效
adb shell su -c "lspctl hook-debug dump"
```

### 查看日志与抓包

```bash
# 实时 logcat（部分 HyperOS 设备限制读取，以文件为准）
adb logcat -s WatchTap

# 闹钟联动与发送通道诊断日志
adb shell cat /sdcard/Android/data/com.heytap.health/files/alarmlink.log

# 离线抓包目录（需开启「报文采集」）
adb pull /sdcard/Android/data/com.heytap.health/files/capture/
```

### 常用调试广播

```bash
# 模拟一次手机闹钟推送到手表（不响铃）
adb shell am broadcast -a dev.watchtap.DEBUG_ALARM --el t $(date +%s%3N) -p com.heytap.health

# 单独测试自动化通知（不触发闹钟）
adb shell am broadcast -a dev.watchtap.DEBUG_NOTIFY --es state on -p com.heytap.health
```

---

## 从源码构建

### 方式 A：命令行直接构建（无需 Gradle，推荐）

依赖 JDK 17+、`android-35/android.jar`、Android `build-tools`（35.x）及 `io.github.libxposed:api:102.0.0`（从 `.aar` 解出 `classes.jar`）：

```bash
export JAVA_HOME=/path/to/jdk17
export PATH="$JAVA_HOME/bin:$PATH"
export ANDROID_JAR=/path/to/android-35/android.jar
export API_JAR=/path/to/libxposed-api-102/classes.jar
export BUILD_TOOLS=/path/to/build-tools/35.0.1

./build_apk.sh release
# 产物：build/watchtap-release.apk（约 81KB）
```

> 若根目录存在 `watchtap.jks` 会直接使用该签名；否则脚本会自动生成测试用自签名 keystore（位于 `.gitignore`，不入库）。

### 方式 B：Gradle

```bash
export ANDROID_HOME=/path/to/android-sdk   # 需 compileSdk 35
./gradlew :app:assembleRelease
```

---

## 项目结构

```text
WatchTap/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml          # Activity、StateStore Provider 与权限声明
│       ├── java/dev/watchtap/
│       │   ├── Main.java                # libxposed 入口：睡眠模式/生理睡眠/全量消息 Hook
│       │   ├── SwitchFixer.java         # 联动开关可见性与 ROM 版本伪装
│       │   ├── AlarmLink.java           # 手机闹钟 ↔ 手表联动及收发旁路拦截
│       │   ├── ClockChannel.java        # 系统时钟进程注入：响铃上报、原生关闭/推迟
│       │   ├── MiFitnessAlarm.java      # 小米运动健康通道实验性兼容代码
│       │   ├── HealthTx.java            # 复用 OPPO 健康发送通道主动发包
│       │   ├── HeartRate.java           # 心率按需拉取与 Protobuf 解析
│       │   ├── Capture.java             # 离线报文按日采集与 32MB 切分
│       │   ├── State.java               # Hook 侧状态缓存、基线恢复与联动触发
│       │   ├── StateStore.java          # 模块侧 ContentProvider（跨进程状态/日志/勿扰）
│       │   ├── Dnd.java                 # 标准 + 反射三路径勿扰写入与诊断
│       │   ├── DirectDnd.java           # 宿主进程内直控勿扰（不依赖模块进程存活）
│       │   ├── WatchNotify.java         # 睡眠模式低打扰自动化通知
│       │   ├── MainActivity.java        # 三页原生 UI（总览 / 联动 / 工具）
│       │   ├── WatchUi.java             # 深色主题样式与原生绘制图标工具
│       │   ├── UpdateChecker.java       # GitHub Releases 更新检查
│       │   ├── Prefs.java / ProviderPrefs.java / HookPrefsChannel.java / HookPrefsProvider.java
│       │   ├── Logs.java                # 三通道日志（logcat / 文件 / UI 缓冲）
│       │   └── Root.java                # Root 命令执行与环境探测
│       ├── res/values/                  # 字符串与暗色主题配置
│       └── resources/META-INF/xposed/   # java_init.list / module.prop (API 102) / scope.list
├── scripts/probe-alarm.sh               # 闹钟联调辅助脚本
├── build_apk.sh                         # 无 Gradle 命令行构建脚本
└── README.md
```

---

## 已知限制与免责声明

### 已知限制

1. **手表端手动切换睡眠模式可能无实时通知**：由手表固件行为决定，模块无法让手表主动发包；仅在建连或状态上报时触发联动。
2. **勿扰权限需手动授予**：`ACCESS_NOTIFICATION_POLICY` 为系统特殊权限，安装后需手动开启。
3. **依赖 OPPO 健康进程存活**：若系统杀掉 OPPO 健康后台进程，实时状态与闹钟转发会暂停。
4. **心率解析依赖实测协议**：不同手表固件版本报文格式若变化，可开启「报文采集」核对 `sid=5, cid=12` 后调整 [HeartRate.java](app/src/main/java/dev/watchtap/HeartRate.java)。

### 免责声明

本项目仅供**个人设备上的学习与研究**。Hook 系统时钟与第三方应用可能影响设备稳定性，请自行评估并承担使用风险。

---

## License

MIT
