# DS5 第三方适配入门：从 HID 协议到引擎事件

> 写给想自己动手的人。按一个具体例子讲，不同引擎版本差异很大，细节以你的实测为准。  
> 前提：会一点 C/C#，用过 IDA 或 x64dbg，知道 DLL 注入是什么。(不知道的把这个文本/文件喂给ai）  
> 只讨论单机、只读、不绕过 DRM 的场景。

---

## 一、DS5 在 PC 上是什么

DualSense 插上 USB 后，Windows 会把它识别成两个设备：

1. **一个 HID 设备**——输入报告（0x01）、输出报告（0x02）；蓝牙下是 0x31。
2. **一块 4 声道声卡**——48kHz，ch0/ch1 是耳机/扬声器，ch2/ch3 是两个音圈（触觉）。

这就是为什么 DS5 的「精细触觉」不是马达，是**音频**：音圈跟着 ch2/ch3 的波形震。

蓝牙只有 2 声道，没有音圈，所以蓝牙下只剩傻震和扳机。

---

## 二、读输入

### 2.1 枚举设备

用 SetupAPI 找 `UsagePage=0x01, Usage=0x05` 的 HID 设备，拿到设备路径。

### 2.2 打开

|   |   |
| - | - |

```
CreateFile(path, GENERIC_READ | GENERIC_WRITE,
           FILE_SHARE_READ | FILE_SHARE_WRITE,
           NULL, OPEN_EXISTING, 0, NULL)
```

### 2.3 拿报告长度

```
HidD_GetPreparsedData(h, &pp)
HidP_GetCaps(pp, &caps)
// caps.InputReportByteLength / OutputReportByteLength
```

### 2.4 解析报告

USB 输入报告（0x01）：摇杆、扳机（0-255）、按键位图、触摸、陀螺仪、电量。  
蓝牙（0x31）：多一个字节，偏移整体后移，**不能照抄 USB 的偏移**。

先写一个「打印原始报告」的小工具，按一下摇杆记一次，把偏移自己标出来。

---

## 三、写输出：一个 0x02 报告管所有

所有输出都走同一个 48 字节报告（USB 0x02）：

```
字节 1    valid_flag0：马达、扳机、音量、音频开关
字节 2    valid_flag1：灯条、玩家灯、麦克风灯
0x0B     右扳机 11 字节
0x16     左扳机 11 字节
45/46/47 灯条 RGB
```

**具体偏移以你手上的固件实测为准**：写一个已知值进去，看灯变不变；不变就换偏移。

### 3.1 灯条

置 valid_flag1 的灯条位，再写 RGB。有些固件还要写一个亮度/设置字节。

### 3.2 玩家灯

5 颗灯的位掩码 + 亮度（1-2 档），一次性写。

### 3.3 自适应扳机

左右各 11 字节，第一个字节是模式：

```
0x01 简单阻力：起始, 力度
0x02 段落：起始, 终点, 力度
0x06 连发：频率, 力度
0x21 分区阻力：10 区掩码(2 字节) + 每区 3bit 力度(4 字节)
0x22 弓：两端区 + 力度/回弹
0x25 两段：同 0x22 的打包
0x26 分区振动：区掩码 + 力度 + 频率
```

**别照文档猜字节顺序**。拿游戏自己发出的包，和你的字节逐位对比，一致了再上。

### 3.4 马达

valid_flag0 置左右马达位，两个 0-255 字节。简单，但就是傻震。

### 3.5 音圈

用 WASAPI 打开那块 4ch/48k 端点，往 ch2/ch3 写浮点波形：

```
sink = new HapticsSink(device, 2, 3);
sink.Write(buffer, frames);
```

还要在 HID 报告里把音频路由打开，否则音圈不响。每个固件路由字节不同，实测。

---

## 四、冲突：游戏也在写这些字节

游戏每帧都在写 0x02（灯、扳机、马达），你也在写，**谁后写谁生效**。

1. **拦截**：钩 `WriteFile` / `HidD_SetOutputReport`，把游戏的输出丢掉；
2. **虚拟手柄 + 隐藏**：ViGEmBus 建虚拟手柄给游戏，HidHide 把物理手柄藏起来。

---

## 五、引擎事件：按引擎分别处理

### 5.1 先判断属于哪类

看三个地方就够了：

1. **进程模块**（Process Explorer）：`fmodstudio.dll` → FMOD；`AkSoundEngine.dll` → Wwise；`UnityPlayer.dll` → Unity；
2. **游戏目录**：`Content/Paks/*.utoc` → UE5 IoStore；`*.pak` → UE pak；`*.bank` → FMOD bank；`Init.bnk` + `*.pck` → Wwise 音频包；
3. **导入表**（CFF Explorer / Detect It Easy）：有 `FMOD_Studio_*` → FMOD 动态；有 `AK::SoundEngine` → Wwise 动态；都没有但游戏是 UE → 大概率静态链接或原生音频。

| 你看到的                      | 结论                   |
| ------------------------- | -------------------- |
| `fmodstudio.dll`          | FMOD Studio（动态）      |
| 导入表有 `FMOD_Studio_*`      | FMOD（动态）             |
| 导入表什么都没有，但有 `event:/` 字符串 | FMOD 静态链接            |
| `AkSoundEngine.dll`       | Wwise（动态）            |
| UE 游戏，没有 Ak 模块            | Wwise 静态链接，或 UE 原生音频 |
| `UnityPlayer.dll`         | Unity（Mono）          |
| `GameAssembly.dll`        | Unity（IL2CPP）        |
| `cri_ware*.dll`           | CRI ADX              |
| `Content/Paks/*.utoc`     | UE5 IoStore          |
| `Content/Paks/*.pak`      | UE4/UE5 pak          |
| `*.bank`                  | FMOD bank            |
| `Init.bnk` + `*.pck`      | Wwise 音频包            |

**判别错了会怎样**：拿 Wwise 的钩子去打 FMOD 游戏，钩子装上不报错，但一个事件都抓不到——别拿「没报错」当成功。

### 5.2 FMOD 的做法

两个可钩的点：

- `EventDescription::createInstance`：能拿到「要播哪个事件」；
- `EventInstance::start`：真正开始播。

钩住任意一个，拿实例指针，再调 `getPath` 反查 `event:/...` 的名字。

FMOD 的对象布局每个大版本都会变，钩之前先确认你面对的是哪一版。

### 5.3 Wwise 的做法

所有声音都从 `AK::SoundEngine::PostEvent` 进来：

- 动态链接：`GetProcAddress` 拿地址，IAT hook 或 inline hook；
- 静态链接（很多 UE 游戏）：函数没导出，得先反编译把地址定位出来，再挂钩子。

参数里能拿到事件 ID（名字的 FNV-1 哈希）和游戏对象 ID，用 QPC 打时间戳。

### 5.4 事件名从哪来

1. 离线解析 bank / utoc（只有名字，没时机）；
2. 运行时 `getPath` 反查（名字 + 时机）；
3. 内存字符串表扫描（兜底，误报多）。

### 5.5 送出去

用共享内存把「注入进程」和「宿主进程」解耦：

```
注入的 DLL：事件名 + QPC → 环形缓冲
宿主程序：读环 → 查配方 → 输出手柄
```

---

## 六、引擎状态：以 UE 为例

UE 的内存里三层：UObject（对象）、UClass（类）、FProperty（字段）。

要做四件事：

1. **找对象表**：UE 有全局对象数组（GUObjectArray），遍历枚举所有对象。偏移按引擎版本找；
2. **解类名**：FName 是「字符串池 + 哈希」，不同版本池的结构不一样，需要按版本对；
3. **导出字段**：顺着属性链，把「字段名 → 偏移 → 类型」导出来；
4. **读值**：锁定玩家对象链（GameEngine → GameInstance → LocalPlayers → PlayerController → Pawn → 组件），按偏移读，按类型解码。

读的时候必须防崩：

```
__try { memcpy(dst, (void*)(obj + off), n); }
__except (EXCEPTION_EXECUTE_HANDLER) { return 0; }
```

UE4.27 和 UE5 的对象数组、FName、属性布局都不一样，每代都得重新对一遍。

---

## 七、踩坑清单

1. **反作弊**：EAC/BE/xigncode/GameGuard/ACE 会拦注入，别碰在线游戏；
2. **独占**：游戏独占 HID 时你读不到，需要 HidHide + 虚拟手柄；
3. **双写**：不拦截游戏输出，你的灯/扳机一秒被覆盖几十次；
4. **版本**：同一中间件不同版本，vtable 和结构会变；
5. **蓝牙**：没有 4ch，音圈不可用；
6. **崩溃**：读内存全部加 SEH，野指针跳过；
7. **别猜字节**：扳机、灯、路由，全部抓官方游戏的包对比。

---

## 八、工具与学习路径

- 协议：Linux 内核 `hid-playstation` 驱动源码；
- 中间件：Wwise/FMOD 官方 SDK 文档；
- 逆向：IDA Free 或 Ghidra + x64dbg；
- HID 调试：HidView / USB 抓包工具；
- 音频：WASAPI loopback 先确认 4 通道映射。

建议顺序：**先让灯变红 → 再让扳机动 → 再让音圈震 → 最后接事件**。

希望能帮助到你

---

*本教程由羽月出品。有想法、有问题，欢迎加q群聊：1124463152*
