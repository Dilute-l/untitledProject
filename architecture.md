# Godot 4.7+ 长期项目架构设计

本文档定义项目在 Godot 4.7+ 上的正式技术架构，覆盖从全局流程编排、局外与战斗数据契约、120 Hz 确定性战斗内核、可扩展 Boss 决策接口，到基于**分层半透明图层叠加 + 硬件场地裁剪（`clip_children`）**的模块化危险区域渲染方案。

项目以高响应度、强几何可读性的 2D 弹幕 / Boss 战为核心玩法。首期里程碑以纯色几何图层、轻量单形状镂空 Shader 与首个验证 Boss（`CrossSpin`）打通完整战斗闭环；同时在接口层为**多阶段复杂 Boss、重叠时间轴出招、玩家反击机制、异色机制预警、丰富视觉特效及局外养成存档**预留清晰的演进路径，不背负早期原型代码的历史包袱。

---

## 1. 整体分层与职责边界

`Game` 作为常驻总控节点，协调平级的**局外模块（Meta）**与**单场战斗模块（Battle）**，跨场景持久存在的数据统一由挂载在根场景下的**常驻服务（Services）**管理。

```mermaid
flowchart TD
    G["Game 总控制"] --> M["Meta 局外模块：菜单、选关、配装、结算"]
    G --> B["Battle 单场战斗"]
    G --> S["Services 常驻服务：进度、配置、存档"]
    B --> P["Player 主角与输入执行"]
    B --> E["Entities 场地实体（Boss 本体 / 交互机关）"]
    B --> A["AttackManager 攻击生命周期与碰撞判定"]
    B --> BC["BossController 阶段状态机与时间轴出招"]
    B --> V["View 半透明图层池与辅助指示绘制"]
```

| 层级 | 核心职责 | 对外交互契约 |
| --- | --- | --- |
| `Game` | 启动引导、场景切换、实时战斗菜单开关、战斗结果接管与存档触发 | 提供 `start_battle`、`restart_battle`、`return_to_meta` 等控制入口 |
| `Meta`（局外） | 展示进度、选关、构筑配装、结算展示 | 向上发出 `battle_requested(selection)` 等意图信号 |
| `Services` | 维护玩家档案、解锁与奖励计算、读写存档与全局设置 | 接收只读查询与 `BattleResult` 结算，绝不直接耦合战斗节点 |
| `Battle` | 统筹单场 120 Hz 逻辑主循环、伤害管线、胜负判定与表现同步 | 接收只读 `BattleConfig`，产出独立 `BattleResult` 与离散表现信号 |
| `BossController` | 按每帧战场快照推进阶段状态机与时间轴，产出新攻击或清场指令 | 实现 `tick(context)`，不直接操作主角或渲染节点 |
| `AttackManager` | 驱动所有活跃攻击实例的状态演进、几何扫掠判定与命中冷却 | 纯数据推进，每帧产出命中事件、统计变更与视觉状态快照 |
| `View`（表现层） | 以池化半透明 `AttackView` 图层渲染预警与爆发，绘制实体与箭头指示 | 消费 `VisualSnapshot`、`AttackVisualStyle` 及一次性音效/特效信号 |

单场战斗结束后，`Game` 可直接销毁整棵 `Battle` 子树回收内存，常驻服务不受影响。子场景不硬编码查找父节点或全局菜单，符合 Godot 官方推荐的[场景组织原则](https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html)。

---

## 2. 场景树组织与引擎工程配置

### 2.1 常驻根场景（`game.tscn`）

项目主场景固定为 `game.tscn`，运行期间常驻内存，业务场景仅在 `SceneHost` 容器内按需挂载与替换：

```text
Game                           Node (game.gd)
├─ Services                    Node
│  ├─ ProfileService           Node，玩家档案、解锁与奖励结算规则
│  ├─ SettingsService          Node，分辨率、音量、键位等偏好设置
│  └─ SaveService              Node，版本化存档序列化与原子读写
├─ SceneHost                   Node
│  └─ Meta 或 Battle           按需实例化，同一时刻只挂载一个业务主场景
└─ GlobalOverlay               CanvasLayer，战斗内实时系统菜单浮层与转场遮罩
```

- **克制使用 Autoload**：核心业务服务挂在 `Game/Services` 下显式注入，避免全局单例隐式耦合导致单场景测试困难。仅真正横跨全局的工具层（如开发期 MCP 调试桥接或未来的全局音效池）才考虑 [Autoload](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html)。
- **首期开发直通入口**：在 `Meta` 尚未实装前，`Game` 启动后可直接按默认配置进入 `Battle` 场景。

### 2.2 战斗子场景（`battle.tscn`）与视口缩放

```text
Battle                         Node2D (battle.gd)
├─ Arena                       Node2D，逻辑场地根节点，负责等比缩放与屏幕居中
│  ├─ ArenaClipSurface         ColorRect，场地底色画布（开启 clip_children = CLIP_CHILDREN_AND_DRAW）
│  │  ├─ WarningLayer          Node2D，处于预警/停顿期的半透明攻击视图（硬件 Alpha 自然叠深）
│  │  └─ ImpactLayer           Node2D，处于爆发与收尾期的攻击视图（层级压在所有预警之上）
│  ├─ ArenaBorder              Node2D，独立于裁剪层之外的清晰场地边框
│  ├─ Entities                 Node2D，场地内实体层（预留 Boss 受击本体、掩体、交互物）
│  ├─ Indicators               Node2D，绘制移动方向箭头、旋转支点/弧线与 F1 调试框
│  └─ Player                   Node2D，主角表现与受击闪烁反馈（始终处于最顶层）
├─ BattleHUD                   CanvasLayer，玩家血量、Boss 血条、阶段名与战斗提示 UI
├─ AttackManager               Node（或由 Battle 持有的纯逻辑系统），管理活跃攻击实例
└─ BossController              Node，挂载具体 Boss 的决策场景或脚本实例
```

- **窗口分辨率与逻辑场地解耦**：
  - 项目基准视口设为 `1920×1080`（拉伸模式 `canvas_items` + `expand`），保证主菜单、养成界面与 `BattleHUD` 拥有充裕的标准排版空间。
  - `Arena` 内部采用宽敞的独立**逻辑坐标系**：默认场地尺寸放大为 **`1600×800`**（`2:1` 规整比例，左上角 `(0, 0)`，中心点 `(800, 400)`，支持由 `BattleConfig.arena_size` 按特殊关卡覆盖）。在 `1920×1080` 基准分辨率下，`1600×800` 既提供了充足的纵向与横向走位纵深，又在左右各留出 `160 px`、上下各留出 `140 px` 的干净边距用于摆放顶部 Boss 血条与底部玩家状态 HUD。
  - `Battle` 监听窗口尺寸变化，计算等比缩放系数并将 `Arena` 居中摆放。无论外部窗口如何拉伸或切换分辨率，内部碰撞判定与几何尺度绝对恒定。
- **渲染器与工程参数约定**：
  - **物理步长**：`physics/common/physics_ticks_per_second = 120`。
  - **防卡顿追赶上限**：`physics/common/max_physics_steps_per_frame = 24`（允许最多追赶 `0.2s` 逻辑帧，避免偶发掉帧时立刻陷入慢动作，同时防止极端卡死螺旋）。
  - **后台持续运行**：保持 `application/run/low_processor_mode = false`，确保切出窗口或失焦时主循环与 120 Hz 物理步进在后台持续运行不降频挂起。
  - **渲染后端**：保留 `Forward+` 可直接启用 2D HDR 与 `WorldEnvironment` 辉光（Glow）增强 `ImpactLayer` 激光爆发表现；标准 `CanvasItem` 半透明混合在 `Forward+`、`Mobile`、`Compatibility` 全后端均原生支持且支持 2D 自动合批（Auto-Batching）。

### 2.3 场景切换生命周期与 F6 单场景调试约定

`Game` 通过 `PackedScene.instantiate()` 手动管理 `SceneHost` 子节点（参见[手动切换场景](https://docs.godotengine.org/en/stable/tutorials/scripting/change_scenes_manually.html)）。标准开战四步流程：

1. **构建配置**：结合局外选关与角色构筑，组装不可变的 `BattleConfig`（含本次唯一 `run_id` 与确定好的随机种子 `seed`）。
2. **注入配置**：实例化 `Battle`，先调用 `battle.configure(config)` 暂存配置（此时不访问尚未 `_ready` 的子节点）。
3. **挂载与连线**：连接 `finished`、`restart_requested`、`leave_requested` 信号，加入 `SceneHost` 触发子树 `_ready()`。
4. **正式启动**：调用 `battle.start()` 初始化主角、Boss 状态机与开场节奏。

**F6 单场景开箱即调约定**：日常调优 Boss 弹幕时，直接按 `F6` 单独运行 `battle.tscn` 效率最高。`Battle._ready()` 会检查自身是否已被外部 `configure()`：若未注入，则自动生成一份默认开发 `BattleConfig` 完成自举并立即 `start()`。

---

## 3. 全局流程、实时战斗菜单与后台运行规则

### 3.1 `Game` 宏观状态机

| 状态 | 行为定义 |
| --- | --- |
| `BOOT` | 加载玩家设置与存档，决定进入 `META` 或开发直通 `BATTLE` |
| `META` | 处于局外界面，响应选关、配装与开战请求 |
| `SWITCHING` | 场景异步卸载/装载过渡期，屏蔽一切重复切场输入 |
| `BATTLE` | 战斗实时进行中，响应快捷重开、实时系统浮层菜单与主动放弃退出 |
| `RESULT` | 收到 `BattleResult` 并完成存盘结算，展示结算面板或等待快捷重开 |

- **防重复结算保证**：`Battle` 内部设单次触发锁，确保每局 `finished(result)` 最多发出一次；`Game` 与 `ProfileService` 同时按 `run_id` 幂等校验，杜绝重复发放奖励。
- **同种子快捷重开 vs 新开一局**：`restart_battle()` 生成新 `run_id`，但默认沿用当前 `seed` 以便开发者复现招式或支持练习模式；从局外正式新开一局则重新抽取 `seed`。

### 3.2 战斗禁停原则、后台持续运行与实时菜单浮层

高密度弹幕与几何预警的**限时瞬时读招压力**是核心玩法难度的一部分（能否停下画面观察箭头与安全区会彻底改变机制难度）。因此项目取消传统单机游戏的“冻结式战斗暂停”，改为与类魂 / 团本躲避游戏一致的实时规则：

1. **正式战斗禁止冻结画面**：
   - `BATTLE` 运行期间不设冻结战场的暂停键，**不调用 `SceneTree.paused = true`**。
   - 玩家按 `Esc` 仅在 `GlobalOverlay` 上开关半透明的**实时快捷系统菜单（Live Menu Overlay）**（提供“立即重开 / 放弃本局返回局外 / 基础音量调节”）。菜单展开期间，**底层 `Battle` 的 120 Hz 弹幕推进、旋转扫掠与伤害判定照常实时运行**，不给玩家停表读招的空间。
2. **切屏与失焦后台继续运行**：
   - 窗口失去焦点（如 `Alt+Tab` 切屏、点击副屏）时，**绝不挂起或自动暂停战斗**，后台照常按 120 Hz 推进逻辑，彻底封堵通过切窗口变相白嫖读招思考时间的漏洞。
   - 窗口失焦期间，`InputCollector` 将主角移动输入归零（避免按键松开事件丢失导致角色在后台一直朝单方向撞墙），待窗口重新获焦后立刻恢复实时响应。
3. **开发调试冻结与正式玩法严格隔离**：
   - 仅在 `BattleConfig.allow_debug_freeze == true`（仅限开发者 `F6` 单跑调优几何像素，或未来专门标记为不计成绩的拆招沙盒）时，才允许通过调试快捷键冻结逻辑帧步进；正式 `BOSS_FIGHT` 模式从配置构建层强制锁死为 `false`。
   - 局部 Shader 中的动态表现（如充能进度、消散衰减）统一由逻辑帧算出的 `phase_progress` 驱动，**不使用内置 `TIME`**，确保终局死亡定格画面、自动化测试截帧与开发期单步调试完全确定可控。

---

## 4. 局外与战斗的数据契约

```mermaid
sequenceDiagram
    participant M as Meta 局外场景
    participant G as Game 总控
    participant S as Services 服务层
    participant B as Battle 战斗场景
    M->>G: battle_requested(selection)
    G->>S: 查询角色构筑、属性加成与关卡定义
    G->>B: configure(BattleConfig) -> add_child -> start()
    B-->>G: finished(BattleResult)（单次幂等）
    G->>S: 按 run_id 结算奖励并持久化
    G->>M: 切换结算面板或返回选关页
```

### 4.1 `BattleConfig`（入场只读契约）

`BattleConfig` 继承 `RefCounted`，只承载纯数据与只读 `Resource` 引用，所有局外养成/装备加成在入场前预先折算完毕：

| 字段 | 类型 / 含义 |
| --- | --- |
| `run_id` | `StringName` / `int`，本局唯一流水号 |
| `mode` | `DEMO`（无限循环练习）或 `BOSS_FIGHT`（正式 Boss 讨伐） |
| `boss_definition` | `BossDefinition`（只读 `Resource`，含 Boss 场景、阶段表、场地覆写等） |
| `arena_size` | `Vector2`，逻辑场地宽高，默认 `Vector2(1600, 800)` |
| `player_stats` | `PlayerStats`（判定半径、最大生命、常规移速、精细慢速、受击无敌帧时长等） |
| `player_effects` | 入场携带的护盾、减伤、擦弹回能或主动技能配置列表 |
| `seed` | `int`，本局确定性随机种子 |
| `allow_debug_freeze` | `bool`，是否允许开发期帧冻结调试（正式 `BOSS_FIGHT` 强制为 `false`） |

### 4.2 `BattleResult`（出场结算数据包）

独立于 `Battle` 节点生命周期的 `RefCounted` 结果对象：

| 字段 | 含义 |
| --- | --- |
| `run_id` / `boss_id` / `seed` | 战斗溯源与回放复现标识 |
| `outcome` | `VICTORY`、`DEFEAT` 或 `ABORTED` |
| `elapsed_ticks` | 实际经历的 120 Hz 逻辑帧数 |
| `damage_taken` / `hit_count` | 累计承受伤害与受击次数 |
| `resolved_attacks` / `dodged_attacks` | 经历的生效攻击总数与完整无伤躲过次数 |
| `boss_hp_remaining_ratio` | 结束时 Boss 剩余血量比例（供进度统计与评价评级使用） |

### 4.3 静态 `Resource` 与运行时状态严格分离

所有可在编辑器 Inspector 调参并落盘为 `.tres` 的配置（如 `BossDefinition`、`AttackVisualStyle`、`MotionSegment`）均继承 `Resource`，战斗运行期间**一律视为只读共享资产**，严禁原地修改属性。所有随时间变化的计时器、坐标、随机数发生器（`RandomNumberGenerator`）和命中冷却表均在开战或生成实例时独立分配。

---

## 5. 120 Hz 确定性战斗内核与攻击系统

### 5.1 逻辑步进与渲染提交彻底分离

- **`_physics_process()` 单入口推进逻辑**：仅 `Battle` 启用 `_physics_process()`，子节点（`Player`、`BossController`、`AttackManager`）不各自挂载 `_physics_process()`，由 `Battle` 按严格顺序显式调用，彻底杜绝执行时序竞争。所有时长与冷却均使用**整数 `tick`** 记账（`const TICK_RATE := 120`），消除浮点累加误差。
- **`_process()` 按需提交渲染**：`_physics_process()` 末尾仅更新内存中的 `prev_snapshot` / `curr_snapshot` 并标记 `_visual_dirty = true`，绝不在物理步中直接操作表现节点或调用 `queue_redraw()`。这样即便偶发卡顿单帧连续追赶多个物理步，每个渲染帧也最多向池化的 `AttackView` 图层同步一次坐标与材质状态；后续若需在 144 Hz / 240 Hz 屏幕上消除微抖动，只需在 `_process()` 中用 `Engine.get_physics_interpolation_fraction()` 对前后快照做视觉插值，逻辑层零改动。

**单次逻辑 Tick 标准执行流水线**：

1. **采集输入与实体移动**：读取当前帧 `PlayerInputFrame`，驱动主角移动与场地边界约束（后续玩家主动技能/攻击亦在此步触发）。
2. **推进现有攻击**：调用 `AttackManager.step()`，推进所有活跃攻击的阶段流转、预警位移与旋转角度，收集本帧刚进入爆发或刚完整结束爆发的生命周期事件。
3. **碰撞检测与伤害结算**：调用 `AttackManager.query_hits(targets)` 产出 `DamageEvent` 列表，经 `Battle` 伤害管线统一结算（无敌帧 → 护盾/减伤 → 扣血 → 统计与受击信号）。
4. **清理与终局判定**：移除已 `Finished` 的攻击；检查主角阵亡或 Boss 击破条件，若触发终局则冻结战斗并发出 `finished(BattleResult)`。
5. **驱动 Boss 决策**：构造只读 `BattleContext` 传入 `BossController.tick(context)`，执行清场指令（如有转阶段）并注册新产出的 `AttackRequest`（新攻击从下一 tick 起步进）。
6. **生成视觉快照**：刷新 `curr_snapshot` 并置脏标记，等待渲染帧提交。

### 5.2 输入抽离（无头测试与录像回放基石）

`Player` 严禁直接访问全局 `Input` 单例，而是只接收结构化的 `PlayerInputFrame`：

```gdscript
class_name PlayerInputFrame
extends RefCounted

var move_dir: Vector2 = Vector2.ZERO # 已做 length <= 1 归一化，防止斜向超速
var is_slow: bool = false            # 精细慢速移动
var actions: int = 0                 # 位掩码：预留冲刺、反击、技能键位
```

实机运行时由 `InputCollector` 从 Godot `InputMap` 采样填充；自动化测试或回放模式下可直接注入合成的 `PlayerInputFrame` 序列，在 `--headless` 无窗口环境下高速跑完数千帧战斗回归测试。

### 5.3 双向可扩展的伤害结算管线

为支持未来玩家反击/攻击 Boss 或场地多目标交互，碰撞与伤害不写死“只能打主角”，而是基于通用碰撞圆目标（`TargetCircle { id, team, center, radius }`）与 `DamageEvent`：

```text
DamageEvent (source_attack_id, target_id, team, base_damage, tick, tags)
    → 检查目标无敌帧 / 格挡态
    → 结算护盾吸收与词条减伤修正
    → 扣减目标生命值
    → 记录战斗统计并发出 actor_hit / attack_dodged 等表现信号
```

首期 Demo 阶段无敌帧时长可配为 `0`、效果列表为空，管线直接透传扣血；后续转入正式 `BOSS_FIGHT` 时只需在管线节点插入规则。

### 5.4 统一攻击生命周期与几何精度规范

所有攻击统一采用清晰的六阶段状态机与两种判伤策略，消除特殊分支与 1 帧边界歧义：

```text
Waiting (不可见延迟, >=0 tick)
  → Telegraph (可见预警, 含多段 Hold / Move, >=1 tick)
  → Pause (预警结束后的可选静止定格, >=0 tick, 默认 0)
  → Impact (生效爆发期, >=1 tick)
  → Recovery (无伤害收尾消散期, >=0 tick)
  → Finished (待回收)
```

| 判伤策略 (`HitPolicy`) | 适用攻击 | 精确判定语义 |
| --- | --- | --- |
| `SINGLE_ON_IMPACT` | 半平面、圆内/圆外爆炸、定格直线激光 | 仅在切入 `Impact` 的**第 1 个 tick** 判定一次命中并计入 `resolved_attacks`（未中则当场计入 `dodged_attacks`）；剩余 `impact_ticks - 1` 仅保留爆发高亮视觉，后续走入不补判 |
| `CONTINUOUS_SWEEP` | 持续旋转激光、驻留激光束、移动扫射束 | 切入 `Impact` 时计入 `resolved_attacks`；在 `Impact` 持续的**全部 `impact_ticks` 内**每帧检测前一帧到当前帧的**闭合扫掠区域**（第 1 帧扫掠 `[0, Δθ]` 天然涵盖起点 `0°`，第 `N` 帧涵盖终点 `θ_end`），按 `target_id` 独立维护 `hit_interval_ticks` 受击冷却；离开 `Impact` 进入 `Recovery` 时若该目标全程零命中，则计入 `dodged_attacks` |

**几何计算与精度约定**：
- **CPU 侧 64 位直线表达**：Godot 4 标准构建中 GDScript 标量 `float` 为 **64 位双精度**，而 `Vector2` / `Vector3` 分量为 **32 位单精度**。CPU 碰撞内核使用轻量 `Line2D` 对象（三个 `float` 字段 `a, b, c`）表达归一化直线 $ax + by + c = 0$（构造时强制除以 $\sqrt{a^2 + b^2}$ 保证 $a^2 + b^2 = 1$）。这样点到直线有符号距离直接为 $ax + by + c$，在大坐标旋转与过中心校验时保持双精度稳定性，仅在最后同步给 `AttackView` 节点变换或局部 Shader 参数时转为 32 位。
- **分段预警位移（`WarningMotion`）**：支持串联任意多段 `Hold(ticks)` 与 `Move(ticks, delta)`。每段位移基于初始几何与**累计总位移**直接求值（圆心 $\mathbf{p} = \mathbf{p}_0 + \Delta\mathbf{p}$，直线 $c = c_0 - a\Delta x - b\Delta y$），杜绝逐帧累加漂移。移动箭头在 `Move` 段指示当前运动方向，在前置/中间 `Hold` 段预指下一段**有效法向位移**方向（自动跳过沿无限直线切线方向的无效平移），末尾 `Hold` 段隐藏箭头。
- **旋转扫掠防穿模**：旋转激光角度由 $\theta(k) = \omega \cdot (k / 120.0)$ 直接算出。单 tick 扫掠区域等于“上一帧激光带 $\cup$ 当前帧激光带 $\cup$ 两条中心线反向符号构成的场地裁剪扇形楔块”，保证再高的角速度也不会漏判擦边玩家。

### 5.5 几何原语体系（首期实装 + 长期扩展预留）

首期实装前 3 类基础几何（覆盖 4 种攻击玩法），每类形状对应独立的碰撞函数与模块化 `AttackView` 表现组件：

| 原语类型 (`ShapeType`) | 首期状态 | 核心几何参数 | 说明 |
| --- | --- | --- | --- |
| `HALF_PLANE` (`0`) | **首期实装** | 归一化直线 $(a,b,c)$ + 正负侧 `side ∈ {+1, -1}` | 半屏 / 斜切场地封锁 |
| `CIRCLE` (`1`) | **首期实装** | 圆心 $(cx, cy)$、半径 $R$ + 内外反转 `invert ∈ {+1, -1}` | `invert = -1` 即**圈外危险（安全圆）**（要求主角整个圆完全落入安全圆内才免伤）；`invert = +1` 即未来常用的**圆形爆炸** |
| `INFINITE_LINE` (`2`) | **首期实装** | 归一化直线 $(a,b,c)$、完整宽度 $W$（旋转激光额外持支点与角速度） | 静态平移激光与持续旋转激光在表现侧共用同一类长条光束 `BeamAttackView` |
| `BOX_BEAM` (`3`) | 预留扩展 | 中心 $(cx, cy)$、朝向 $(\cos\theta, \sin\theta)$、半长、半宽 | 有限长度激光、矩形砸地、冲锋路径 |
| `RING` (`4`) | 预留扩展 | 圆心 $(cx, cy)$、外半径 $R_{out}$、内半径 $R_{in}$ | 扩散震荡波、环形安全带 |
| `SECTOR` (`5`) | 预留扩展 | 顶点 $(cx, cy)$、朝向角、半径 $R$、张角 $\alpha$ | Boss 扇形顺劈、锥形吐息 |

---

## 6. Boss 决策架构：逐帧驱动与模式组合

### 6.1 `BossBase` 接口（支持重叠时间轴与阶段切换）

不把“等场上弹幕清空再出下一波”写死在 `Battle` 主循环里，而是让 `Battle` **在每个逻辑 tick 都调用 `BossController.tick(context)`**，把节奏控制权完全交给各 Boss 自己：

| 接口 | 职责说明 |
| --- | --- |
| `configure(context: BattleContext, definition: BossDefinition)` | 注入场地规格、独立 `RandomNumberGenerator`（按 `seed` 初始化）与静态配置 |
| `reset()` | 重置阶段状态机、波次计时器与随机数序列（保证同种子重开完全复现） |
| `tick(context: BattleContext) -> BossStepOutput` | 每逻辑 tick 调用一次，读取只读战场快照，返回本帧要生成的 `Array[AttackRequest]` 及可选的清场指令（如 `clear_existing: bool`） |

`BattleContext` 提供只读快照：`tick`、`arena_size`、`player_pos`、`active_attack_count`、`boss_hp_ratio`。
- 对简单循环型 Boss（如首期 `CrossSpin`），`tick()` 只需在 `context.active_attack_count == 0` 时吐出一组招式，几行代码即可实现；
- 对后续复杂多阶段 Boss，内部可用状态机 + Tick 时间轴表自由实现**前一波旋转激光尚未结束时提前刷出下一波安全圆预警**、**追踪玩家当前坐标瞄准**、以及**半血转阶段瞬间清空场上残余预警**，核心战斗主循环无需任何改动。

### 6.2 首期验证 Boss：`CrossSpin` 参数规范

以放大后的标准场地尺寸 **`1600×800`**（中心 `(800, 400)`，短边 $L = 800$）为基准：

- **中心安全圆**：圆心固定 `(800, 400)`，半径 $0.34 L = 272$，`CIRCLE`（`invert = -1`），单次爆发结算。
- **四候选旋转支点**：相对场地中心横纵各偏移 $\pm 0.25 L$（`200`），四角坐标恰好为规整整数 `(600, 200)`、`(1000, 200)`、`(600, 600)`、`(1000, 600)`，编号 `0`（左上）、`1`（右上）、`2`（左下）、`3`（右下）。
- **相邻配对约束**：每波从 `[(0,1), (0,2), (1,3), (2,3)]` 四组共行或共列的相邻支点中等概率随机抽取一组（严格排除对角线组合）。
- **双旋转激光**：两个选中支点各生成一条旋转激光（随场地放大，完整宽度建议设为 `40`~`48`，与主角半径/移速在 `.tres` 配置中配套调优），初始直线连接“该支点”与“场地中心”；随后绕各自支点独立随机以 $+180^\circ/\text{s}$ 或 $-180^\circ/\text{s}$（内部统一用弧度 $\pm \pi\ \text{rad/s}$）旋转。
- **同步时序**：首波带 `0.75s`（`90 tick`）不可见启动等待；三者同步预警 `2.0s`（`240 tick`），停顿 `0 tick`，同时进入 `0.5s`（`60 tick`）`Impact`（安全圆在第 1 tick 单次结算并保持高亮 `60 tick`；双激光在 `60 tick` 内连续扫过 $90^\circ$，同目标重复受击间隔 `0.5s = 60 tick`），随后同步经历 `0.75s`（`90 tick`）`Recovery` 后结束并触发下一波。

---

## 7. 模块化半透明图层渲染与表现层架构

### 7.1 核心机制：独立半透明图层叠加 + 硬件场地裁剪

摒弃早期“单张全屏 Shader 循环遍历所有攻击计数”的临时方案，全面采用更符合 Godot 2D 渲染管线的**独立池化 `AttackView`（`CanvasItem`）半透明叠加方案**：

1. **硬件 Alpha 混合自然叠深与多色兼容**：
   - 每条可见攻击对应一个独立的半透明绘制视图（填充采用低中透明度，边缘轮廓采用高透明度）。多条预警重叠时，直接通过 GPU 标准 Alpha Blending 自然产生层层加深的视觉密度梯度，**无任何并发攻击数量硬上限**。
   - **原生支持异色机制混融**：不同招式可自由指定不同配色（如常规危险红、不可闪避机制紫、格挡/分摊机制黄），重叠处由 GPU 自动完成色彩混合，无需修改任何底层合成公式。
2. **`ArenaClipSurface` 硬件模板裁剪（`CLIP_CHILDREN_AND_DRAW`）**：
   - `ArenaClipSurface`（尺寸等于 `arena_size` 的底色 `ColorRect`）开启 Godot 4 原生 `clip_children = CanvasItem.CLIP_CHILDREN_AND_DRAW`。
   - 所有挂在 `WarningLayer` 与 `ImpactLayer` 下的攻击视图，超出 `1600×800` 场地的部分由 GPU 模板缓冲自动整齐裁切。因此旋转激光或平移半平面在渲染侧**无需每帧做 CPU 多边形裁剪**——直接更新节点 `position` 与 `rotation` 即可，同时避免了场地墙壁处出现多余的闭合裁剪描边。
3. **完全满足开闭原则与后期特效升级**：
   - 各形状的渲染彼此解耦。未来某个特定 Boss 招式想挂载滚动纹理激光（`Line2D`）、受击火花粒子（`GPUParticles2D`）、充能扫光动画或 `BLEND_MODE_ADD` 发光材质，只需为该招式配置专属 `AttackView` 场景，其余通用几何视图零改动。

### 7.2 各几何原语的轻量渲染实现

按形状特性选择最轻量的绘制手段，只在真正需要镂空或曲线抗锯齿的地方使用十几行的单形状局部 Shader：

| 视图组件 | 适用原语 | 渲染实现方式 | Shader 需求 |
| --- | --- | --- | --- |
| `BeamAttackView` | 静态直线激光、旋转激光、矩形束 | 以直线锚点（或旋转支点）为 `position`、切线角为 `rotation`，通过 `_draw()` 绘制跨越两倍场地对角线长度（`> 3600 px`）的半透明填充矩形及上下两条高亮平行边线，由 `ArenaClipSurface` 自动裁切至场地边界 | **无需自定义 Shader**（享受 Godot 2D 原生自动合批；后期需要渐变光芯时可按需挂简单光束材质） |
| `HalfPlaneAttackView` | 半平面封锁 | 以分界线锚点与法线方向设定 `position` / `rotation`，向危险侧绘制覆盖全场的半透明大矩形，并沿分界线绘制一条高亮警戒线 | **无需自定义 Shader** |
| `CircleAttackView` | 圈外危险（安全圆镂空）、圆内爆炸、圆环 | 挂载覆盖场地的 `ColorRect` + 极简 `circle_danger.gdshader`。对安全圆（`invert = -1`），圆内区域输出 `COLOR.a = 0.0`（**完全透明，绝不遮挡穿过安全圆的其他激光图层**），圆外输出半透明填充色，并在 `abs(d - R) <= border_width` 处用 `fwidth` / `smoothstep` 绘制丝滑抗锯齿圆环边线 | **极简局部 Shader**（仅 3~4 个标量参数，可用 `instance uniform` 实现多圆同材质合批，无数组、无循环） |
| `SectorAttackView`（预留） | 扇形 / 锥形 | 局部包围盒矩形 + 极简角度/半径局部 SDF Shader，天然消除多边形拼扇形的锯齿与半透明三角面重叠伪影 | 极简局部 Shader |

- **复合单招防自叠深技巧（按需启用）**：若未来某**单次**攻击自身由多个交叉子图形拼接而成（例如单发“十字架形炸弹”），不希望十字中心自己跟自己叠深一层，只需将该 `AttackView` 根节点设为 Godot 4 原生的 **`CanvasGroup`**，引擎会先将其内部子图形合并为单层透明度，再与场上其他独立攻击叠加。

### 7.3 双层级隔离、对象池同步与配色可读性规范

1. **`WarningLayer` 与 `ImpactLayer` 严格分层**：
   - 处于 `Telegraph` / `Pause` 的视图挂在 `WarningLayer`；一旦切入 `Impact` / `Recovery`，立即移至上层 `ImpactLayer`。
   - **透明度梯度规范**：为保证 1~4+ 层半透明预警叠加时每一层都有清晰区分度，且绝不与已爆发攻击混淆，默认 `AttackVisualStyle` 遵循**“低填充 Alpha + 高描边 Alpha + 爆发高对比”**原则：
     - 预警填充色：建议 `alpha ≈ 0.24 ~ 0.30`（1 层 `26%` → 2 层 `45%` → 3 层 `59%` → 4 层 `70%`，层次分明）；
     - 预警边界线：建议 `alpha ≈ 0.80 ~ 0.90`（重叠区域内各招式的切割边界依然锐利可读）；
     - 爆发层（`Impact`）：高亮度饱和色（`alpha ≈ 0.90 ~ 1.0`，可选内层亮白光芯或 `BLEND_MODE_ADD` 辉光）；进入 `Recovery` 收尾阶段时直接随阶段进度平滑衰减视图 `modulate.a` 至 `0.0`，自然消散。
2. **`AttackViewPool` 节点对象池与脏同步**：
   - 逻辑层 `AttackBase` 依然保持纯 `RefCounted` 数据对象，不混入任何 `Node2D` 引用。
   - 表现层的 `AttackViewDirector` 维护按视图类型分组的对象池与 `attack_id -> AttackView` 活跃映射表：
     - 在 `_process()` 检测到 `_visual_dirty` 时，新出现的 `attack_id` 从池中取出 `show()`，运行中的更新变换/进度/层级，已结束的回收到池中 `hide()`；
     - 战斗全程无运行时节点频繁创建与销毁开销；所有局部材质动画（如预警充能进度、呼吸脉冲）均由快照中的 `phase_progress` 驱动，**严禁在任何局部 Shader 中使用 `TIME`**，确保终局死亡定格、测试截帧与开发期单步冻结完全静止确定。

### 7.4 辅助指示绘制与离散表现信号

- **`Indicators`（`Node2D._draw()`）**：位于危险图层之上、主角之下，负责绘制分段移动方向箭头、旋转支点圆心与顺/逆时针弧形箭头，以及 `F1` 调试模式下的 CPU 精确碰撞多边形/扫掠扇形线框（方便肉眼核对 CPU 判定与半透明视图边界是否严丝合缝）。仅在快照变化时调用 `queue_redraw()`。
- **离散表现信号（供音效、震屏、粒子特效订阅）**：
  - `attack_impacted(attack_id: int, shape_type: int)`：单条攻击切入爆发瞬间（触发激光发射音效、轻微震屏）
  - `actor_hit(damage_event: DamageEvent, actual_damage: int)`：角色受击（触发受击音效、顿帧、闪白、血条抖动）
  - `wave_spawned(batch_count: int)`：Boss 新一批攻击入场

---

## 8. 目标目录结构

```text
res://
├─ addons/                              本地开发期插件目录（已纳入 .gitignore，各成员独立维护版本）
│  └─ godot_ai/                         MCP 编辑器桥接插件（导出时自动剥离运行时辅助）
├─ game/
│  ├─ game.tscn / game.gd               常驻总控根场景与状态机
│  └─ services/
│     ├─ profile_service.gd             玩家档案与结算规则
│     ├─ settings_service.gd            显示、音频与输入设置
│     └─ save_service.gd                存档序列化与读写
├─ meta/                                局外界面模块
│  ├─ meta.tscn / meta.gd
│  └─ screens/                          主菜单、选关、配装养成、结算面板
├─ battle/
│  ├─ battle.tscn / battle.gd           单场战斗主循环与伤害管线
│  ├─ data/
│  │  ├─ battle_config.gd
│  │  ├─ battle_context.gd
│  │  ├─ battle_result.gd
│  │  ├─ damage_event.gd
│  │  ├─ player_input_frame.gd
│  │  ├─ player_stats.gd
│  │  └─ boss_definition.gd
│  ├─ geometry/
│  │  ├─ line_2d.gd                     64 位归一化直线数据结构
│  │  └─ geometry_2d.gd                 纯函数几何裁剪、圆碰撞与旋转扇形扫掠算法
│  ├─ player/
│  │  ├─ input_collector.gd             InputMap 采样器
│  │  └─ player.gd                      主角状态与绘制
│  ├─ entities/                         预留场地内 Boss 本体与交互机关实体
│  ├─ attacks/
│  │  ├─ attack_manager.gd              攻击池推进、命中查询与视觉快照生成
│  │  ├─ attack_request.gd              Boss 产出的声明式生成请求
│  │  ├─ attack_base.gd                 统一六阶段状态机与公共接口基类
│  │  ├─ warning_motion.gd              多段 Hold / Move 位移时间轴
│  │  ├─ motion_segment.gd
│  │  ├─ half_plane_attack.gd
│  │  ├─ circle_attack.gd               统一支持圈外安全区（invert=-1）与圆爆（invert=+1）
│  │  └─ line_attack.gd                 支持平移定格激光与持续旋转扫掠激光
│  ├─ bosses/
│  │  ├─ boss_base.gd                   逐帧 tick(context) 抽象基类
│  │  └─ cross_spin/
│  │     ├─ cross_spin_boss.tscn / cross_spin_boss.gd
│  │     └─ cross_spin_definition.tres
│  └─ view/
│     ├─ attack_view_director.gd        AttackView 对象池管理、双层挂载与脏快照同步
│     ├─ views/
│     │  ├─ attack_view_base.gd
│     │  ├─ beam_attack_view.gd         直线与旋转激光半透明长条绘制
│     │  ├─ half_plane_attack_view.gd   半平面半透明封锁区绘制
│     │  └─ circle_attack_view.gd       安全圆镂空与圆形危险区视图
│     ├─ shaders/
│     │  └─ circle_danger.gdshader      极简圆形/圆外镂空抗锯齿局部着色器
│     ├─ indicators.gd                  方向箭头、旋转支点/弧线与 F1 调试层
│     ├─ attack_visual_style.gd         预警/爆发填充色、描边色与透明度 Resource
│     └─ default_attack_style.tres
└─ tests/                               无头确定性逻辑测试与 SubViewport 渲染一致性测试
```

**命名空间约定**：仅跨模块公共契约类型（如 `BattleConfig`、`BattleContext`、`BossBase`、`PlayerInputFrame`、`AttackVisualStyle`）注册全局 `class_name`；具体 Boss 脚本与内部视图节点直接通过场景挂载或局部 `preload` 引用，保持全局符号表干净。

---

## 9. 分阶段落地路线与自动化验证体系

按六个可独立运行、独立验收的增量阶段推进：

| 阶段 | 核心交付物 | 验收标准 |
| --- | --- | --- |
| **1. 游戏外壳与工程基线** | `project.godot` 120 Hz/1080p/后台运行/InputMap 配置、`Game` 状态机、`SceneHost`、实时菜单浮层、空 `Battle`、F6 自举 | 主场景切场/重开/退出闭环跑通，切屏后台持续运行不挂起，呼出 `Esc` 菜单底层战斗不停，F6 单跑 `battle.tscn` 正常 |
| **2. 场地缩放、主角与伤害管线** | `1600×800` `Arena` 等比居中缩放、`PlayerInputFrame`（含失焦归零）、主角常速/慢速移动与边界约束、`DamageEvent` 管线 | 任意拉扯窗口内部判定尺度不变，斜向移动不超速，无头注入虚拟输入序列可精确驱动主角 |
| **3. 几何内核与攻击生命周期** | 64 位 `Line2D`、`Geometry2D`（含旋转扫掠防穿模）、统一六阶段状态机、`WarningMotion`、三类首期攻击原语 | 单元测试覆盖擦边命中、安全圆全包含判定、分段位移无漂移、高速旋转扫掠不漏判、受击冷却准确 |
| **4. 模块化半透明图层与表现层** | `ArenaClipSurface` 硬件裁剪、`WarningLayer`/`ImpactLayer`、池化 `AttackView`、`circle_danger.gdshader`、`Indicators` | 安全圆中心透明不遮挡内部激光、多层预警半透明自然叠深、爆发层稳压预警层、终局死亡定格画面静止 |
| **5. Boss 框架与 `CrossSpin` 实战** | `BossBase.tick(context)`、`CrossSpin` 场景与 `.tres` 配置、同种子重开复现、统计结算 | 四组相邻支点随机（无对角）、双线独立正反转 90°、死亡冻结与按 `R` 同种子复现完整可玩 |
| **6. 局外闭环与扩展能力** | `Meta`（主菜单/选关/设置/结算页）、`ProfileService`、`SaveService`、第二个多阶段示例 Boss 或 HUD 接入 | 从选关进战斗到结算存盘全链路打通，同一 `run_id` 幂等防刷，分辨率与配色切换实时生效 |

**双重自动化测试保障**：
1. **无头确定性逻辑测试（Headless Logic Tests）**：固定 `seed` + 喂入 `PlayerInputFrame` 序列，验证阶段跳转边界、多段位移坐标、旋转扫掠碰撞、冷却间隔与同种子复现，毫秒级跑完。
2. **渲染图层与几何对齐测试（`SubViewport` Pixel Readback）**：在独立 `1600×800` `SubViewport` 中渲染代表性组合（单层预警、多层半透明叠加、安全圆镂空叠加穿过圆心的激光、场地外硬件裁剪），抽样关键像素验证裁剪边界、圆内全透明镂空与几何碰撞边界完全一致。
