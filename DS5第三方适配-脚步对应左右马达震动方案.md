# DS5第三方适配：脚步左右马达震动方案

> 目标：根据角色脚步落地，驱动手柄左/右马达交替震动，实现“左脚落地左马达震、右脚落地右马达震”的触觉反馈。
>
> 适用场景：游戏只提供通用 `Footstep` 事件，没有明确的 `LeftFoot` / `RightFoot` 事件名；也适用于能读取骨骼、动画或音频的第三方适配环境。

---

## 1. 核心原理

脚步左右震动分为三步：

1. **捕获脚步落地时机**：监听动画事件、动画通知、音频脚步、骨骼数据或内存数据。
2. **判断或推断左右脚**：事件自带左右脚参数则直接使用；否则用“状态交替法”或“数据推断法”。
3. **映射到左右马达**：左脚落地只驱动左马达，右脚落地只驱动右马达，采用短促、低强度脉冲。

---

## 2. 方案总览

| 方案 | 数据来源 | 优点 | 缺点 | 推荐度 |
|---|---|---|---|---|
| A. 状态交替法 | 通用 `Footstep` 事件 | 实现简单、兼容性广 | 非匀速或停顿动作可能短暂错位 | ★★★★★ |
| B. 骨骼/动画数据推断法 | 骨骼速度、接触曲线、相位曲线 | 精度高 | 实现复杂，需要访问动画或骨骼数据 | ★★★★ |
| C. 音频分析法 | 游戏音频输出 | 不依赖游戏事件 | 精度受音频识别影响 | ★★★ |
| D. 事件自带左右脚 | `LeftFoot` / `RightFoot` | 最精确 | 多数游戏没有 | ★★★★★（有则优先） |

**选择建议：**

- 只有通用 `Footstep` 事件：优先使用 **方案 A：状态交替法**。
- 能读取骨骼或动画数据：使用 **方案 B** 提升精度。
- 完全无法挂钩事件：可考虑 **方案 C：音频分析** 作为兜底。
- 如果事件自带左右脚参数：直接使用 **方案 D**。

---

## 3. 方案 A：状态交替法（推荐默认方案）

### 3.1 核心逻辑

维护一个布尔状态 `nextIsLeft`，每收到一次 `Footstep` 事件就翻转一次：

```text
bool nextIsLeft = true; // 假设从左脚开始

OnFootstepEvent() {
    if (nextIsLeft) {
        VibrateLeft();
    } else {
        VibrateRight();
    }
    nextIsLeft = !nextIsLeft;
}
```

### 3.2 完整伪代码

```text
// 全局状态
bool nextIsLeft = true;
const float STEP_STRENGTH = 0.25f; // 脚步强度，建议 0.15 ~ 0.35
const int STEP_DURATION_MS = 80;   // 脚步时长，建议 50 ~ 120ms

// 当游戏触发通用 Footstep 事件时调用
void OnFootstepEvent() {
    if (nextIsLeft) {
        SetMotorSpeeds(left: STEP_STRENGTH, right: 0.0f);
    } else {
        SetMotorSpeeds(left: 0.0f, right: STEP_STRENGTH);
    }

    nextIsLeft = !nextIsLeft;

    // 短促脉冲：到时自动停止
    StartCoroutine(StopVibrationAfter(STEP_DURATION_MS));
}

IEnumerator StopVibrationAfter(int ms) {
    yield return new WaitForMilliseconds(ms);
    SetMotorSpeeds(left: 0.0f, right: 0.0f);
}
```

### 3.3 注意事项

- **事件去重**：同一个脚步帧触发多次事件时，需要做时间窗口去重，例如 60~100ms 内只接受一次。
- **状态重置**：角色停止移动、死亡、传送、切换场景时，可将 `nextIsLeft` 重置为 `true`。
- **不同移动状态**：走路、奔跑、不同地面材质的脚步强度可不同，但左右交替逻辑保持一致。
- **无脚步事件时**：可用“移动距离累计法”，移动距离达到步长时手动触发交替。

---

## 4. 方案 B：骨骼/动画数据推断法

### 4.1 思路

不依赖事件名，直接观察左右脚骨骼或动画曲线：

- **脚部速度法**：脚落地瞬间，脚部骨骼速度接近局部最小值。
- **脚部高度法**：脚落地瞬间，脚部骨骼高度接近最低点。
- **接触曲线**：动画中如果有 contact curve，直接读取左脚/右脚接触值。
- **相位曲线**：读取 walk/run 相位，相位区间对应左右脚落地。

### 4.2 伪逻辑

```text
每帧更新：
  leftFootSpeed = 计算左脚骨骼速度
  rightFootSpeed = 计算右脚骨骼速度

如果 leftFootSpeed 从高位降到阈值以下，且冷却时间已过：
    触发左脚震动
如果 rightFootSpeed 从高位降到阈值以下，且冷却时间已过：
    触发右脚震动
```

### 4.3 数据访问方式

骨骼和动画数据属于游戏内部数据，第三方程序可通过以下方式访问：

1. **游戏内 API / Mod 环境**
   - Unity：`Animator.GetBoneTransform(HumanBodyBones.LeftFoot)` / `RightFoot`
   - 其他引擎：查找骨骼节点、动画通知接口。

2. **资源文件解析**
   - Unity：解析 `SerializedFiles`、AnimatorController、AnimationClip。
   - Unreal：外部解析库导出 SDK 或运行时数据。
   - Spine / DragonBones：解析骨骼动画资源文件。

3. **内存读取**
   - 只读方式读取游戏进程内存中的骨骼数组、组件变换等。
   - 风险较高，需注意反作弊与游戏条款。

4. **音频分析兜底**
   - 用轻量模型识别音频流中的脚步声，再配合交替逻辑左右分配。

---

## 5. 方案 C：音频分析法

### 5.1 思路

不依赖游戏事件系统，直接分析游戏音频输出：

- 实时识别音频流中的“脚步声”。
- 每次识别到脚步声，使用状态交替法分配左右马达。
- 可结合音量、频率特征调整震动强度。

### 5.2 优缺点

- **优点**：完全绕开游戏事件系统，适用范围广。
- **缺点**：识别延迟和误判会影响同步感；环境音可能干扰。

### 5.3 适用场景

- 无法挂钩动画事件。
- 无法读取骨骼数据。
- 作为其他方案失败时的兜底。

---

## 6. 方案 D：事件自带左右脚参数

如果游戏事件本身提供 `LeftFoot` / `RightFoot` 或类似参数，直接使用：

```text
OnFootstepEvent(string foot) {
    if (foot == "Left") {
        VibrateLeft(0.25f, 80);
    } else if (foot == "Right") {
        VibrateRight(0.25f, 80);
    }
}
```

这是最精确的方案，有则优先使用。

---

## 7. 手柄左右马达 API 映射

| 平台/API | 左右独立控制方式 | 备注 |
|---|---|---|
| Xbox / Windows XInput | `XINPUT_VIBRATION.wLeftMotorSpeed` / `wRightMotorSpeed`，范围 0~65535 | 左马达传统为低频重马达，右马达为高频轻马达 |
| Unity `IDualMotorRumble` | `SetMotorSpeeds(leftSpeed, rightSpeed)` | 适合 Unity Mod 或适配层 |
| Nintendo Switch HD 震动 | `VibrationValue` 左右振幅/频率 | 可做更细腻的脚步质感 |
| PlayStation DualSense | 左右握把音圈致动器独立驱动 | 可通过左右时间差营造空间感 |
| Android | `triggerVibrationMultiChannel` 等 | 分别指定左右马达强度与时长 |

**统一封装建议：**

```text
void VibrateLeft(float strength, int durationMs);
void VibrateRight(float strength, int durationMs);
void SetMotorSpeeds(float left, float right);
```

---

## 8. 参数建议

| 参数 | 建议值 | 说明 |
|---|---|---|
| 脚步震动强度 | 0.15 ~ 0.35 | 远低于攻击/受击，避免干扰 |
| 脚步震动时长 | 50 ~ 120ms | 短促脉冲，避免拖沓 |
| 事件去重窗口 | 60 ~ 100ms | 防止同一脚步重复触发 |
| 左右交替初始脚 | 左脚或右脚均可 | 保持一致即可 |
| 停止移动重置 | 是 | 防止状态漂移 |

---

## 9. 推荐实现流程

1. **挂钩通用 `Footstep` 事件**。
2. **事件去重**：同一脚步时间窗口内只处理一次。
3. **左右判断**：
   - 有左右脚参数：直接使用。
   - 无左右脚参数：使用 `nextIsLeft` 交替。
4. **调用马达接口**：只驱动对应侧马达。
5. **短促停止**：50~120ms 后归零。
6. **状态重置**：停止移动、死亡、传送、切场景时重置交替状态。
7. **可选增强**：接入骨骼速度、接触曲线或音频分析提升精度。

---

## 10. 验收清单

- [ ] 左脚落地时仅左马达震动。
- [ ] 右脚落地时仅右马达震动。
- [ ] 连续奔跑时左右交替自然，无明显错位。
- [ ] 停止移动后再次起步，交替状态合理。
- [ ] 同一脚步不会重复触发多次震动。
- [ ] 脚步震动强度不会掩盖攻击、受击、环境反馈。
- [ ] 不同移动速度下脚步节奏基本匹配。
- [ ] 死亡、传送、切换场景后不出现异常连续震动。

---

## 11. 风险与注意事项

- 第三方适配需遵守游戏用户协议与相关法律法规。
- 内存读取可能触发反作弊，建议优先使用事件挂钩、Mod API、资源解析等低风险方式。
- 脚步震动属于细微反馈，强度过高会破坏整体触觉层次。
- 如果游戏本身没有脚步事件，可考虑“移动距离累计 + 交替”作为替代触发源。
- 音频分析方案存在延迟和误判，建议仅作兜底。

---

## 12. 最小可用结论

如果拿到的只有通用 `Footstep` 事件，直接使用：

```text
bool nextIsLeft = true;

OnFootstepEvent() {
    if (nextIsLeft) VibrateLeft(0.25f, 80);
    else VibrateRight(0.25f, 80);
    nextIsLeft = !nextIsLeft;
}
```

这就是最通用、最稳定的左右脚脚步震动实现方案。


### 本教程由羽月出品希望能帮助到你，q群：1124463152
[^1]: 