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
    B --> I["InputCollector 输入采样"]
    B --> C["BattleSimulation 单场逻辑内核"]
    I -->|PlayerInputFrame| C
    C --> P["BattleState 玩家、实体与战斗统计"]
    C --> A["AttackManager 攻击推进与碰撞查询"]
    C --> BC["BossController 各 Boss 独立决策"]
    C -->|快照、事件、结果| B
    B --> V["View 场地、角色、危险区域与 HUD"]
```

| 层级 | 核心职责 | 对外交互契约 |
| --- | --- | --- |
| `Game` | 启动引导、场景切换、实时战斗菜单开关、战斗结果接管与存档触发 | 提供 `start_battle`、`restart_battle`、`return_to_meta` 等控制入口 |
| `Meta`（局外） | 展示进度、选关、构筑配装、结算展示 | 向上发出 `battle_requested(selection)` 等意图信号 |
| `Services` | 维护玩家档案、解锁与奖励计算、读写存档与全局设置 | 接收只读查询与 `BattleResult` 结算，绝不直接耦合战斗节点 |
| `Battle`（场景） | 采集或回放输入、调度物理步、同步表现、通知 `Game` | 持有单局 `BattleSimulation`，对外保留 `configure`、`start`、`finished` |
| `BattleSimulation`（内核） | 按固定顺序更新实体、攻击、伤害和现有胜负判定，驱动 Boss 决策 | `initialize(config)` 初始化，`step(input_frame)` 推进一个 tick，返回快照、有序事件和可选结果 |
| `BattleState` | 保存当前 tick、玩家与实体状态、统计、随机流和运行状态 | 内核独占写入，外部只读快照 |
| `BossController` | 各 Boss 自行管理阶段、计时和招式选择 | 实现 `BossBase.tick(context)`，返回攻击请求与清场指令 |
| `AttackManager` | 管理攻击实例、推进阶段、查询碰撞和维护命中冷却 | 按稳定 ID 提供接触记录和攻击姿态，伤害由内核统一结算 |
| `View`（表现层） | 绘制角色、半透明攻击、指示和 HUD | 消费 `VisualSnapshot`、`AttackVisualStyle` 和一次性表现事件 |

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
│  └─ PlayerView               Node2D，绘制主角与受击反馈
├─ BattleHUD                   CanvasLayer，玩家血量、Boss 血条、阶段名与战斗提示
├─ InputCollector              Node，采集实机输入并处理失焦
└─ AttackViewDirector          Node，根据快照更新两层攻击视图
```

`Battle` 通过成员变量持有 `BattleSimulation`。内核、`BattleState`、`AttackManager` 和各 Boss 的决策脚本使用 `RefCounted`，不挂入场景树，不访问 `Node`、全局输入、系统时钟或渲染 API。测试可直接创建内核并注入输入帧。

- **窗口分辨率与逻辑场地解耦**：
  - 项目基准视口设为 `1920×1080`（拉伸模式 `canvas_items` + `expand`），保证主菜单、养成界面与 `BattleHUD` 拥有充裕的标准排版空间。
  - `Arena` 内部采用宽敞的独立**逻辑坐标系**：默认场地尺寸放大为 **`1600×800`**（`2:1` 规整比例，左上角 `(0, 0)`，中心点 `(800, 400)`，支持由 `BattleConfig.arena_size` 按特殊关卡覆盖）。在 `1920×1080` 基准分辨率下，`1600×800` 既提供了充足的纵向与横向走位纵深，又在左右各留出 `160 px`、上下各留出 `140 px` 的干净边距用于摆放顶部 Boss 血条与底部玩家状态 HUD。
  - `Battle` 监听窗口尺寸变化，计算等比缩放系数并将 `Arena` 居中摆放。无论外部窗口如何拉伸或切换分辨率，内部碰撞判定与几何尺度绝对恒定。
- **渲染器与工程参数约定**：
  - **物理步长**：`physics/common/physics_ticks_per_second = 120`。
  - **防卡顿追赶上限**：`physics/common/max_physics_steps_per_frame = 24`（允许最多追赶 `0.2s` 逻辑帧，避免偶发掉帧时立刻陷入慢动作，同时防止极端卡死螺旋）。
  - **后台调度**：目标配置为 `application/run/low_processor_mode = false`。固定步长定义游戏时间，实际后台执行频率受系统调度影响。
  - **渲染后端**：首期沿用 `Forward+`。在目标设备上测量透明叠加、裁剪和绘制开销后，再决定是否开启 HDR、辉光或调整渲染路径。

### 2.3 场景切换生命周期与 F6 单场景调试约定

`Game` 通过 `PackedScene.instantiate()` 手动管理 `SceneHost` 子节点（参见[手动切换场景](https://docs.godotengine.org/en/stable/tutorials/scripting/change_scenes_manually.html)）。标准开战四步流程：

1. **构建配置**：结合局外选关与角色构筑，组装不可变的 `BattleConfig`（含本次唯一 `run_id` 与确定好的随机种子 `seed`）。
2. **注入配置**：实例化 `Battle`，先调用 `battle.configure(config)` 暂存配置（此时不访问尚未 `_ready` 的子节点）。
3. **挂载与连线**：连接 `finished`、`restart_requested`、`leave_requested` 信号，加入 `SceneHost` 触发子树 `_ready()`。
4. **正式启动**：`battle.start()` 创建内核并调用 `simulation.initialize(config)`，初始化玩家、攻击管理器、随机流与 Boss，提交初始快照。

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

- **防重复结算保证**：`Battle` 内部设单次触发锁，确保每局 `finished(result)` 最多发出一次；`Game` 对回放仅展示结果。对实机对局，`Game` 与 `ProfileService` 同时按 `run_id` 幂等校验，杜绝重复发放奖励。
- **同种子快捷重开 vs 新开一局**：`restart_battle()` 生成新 `run_id`，但默认沿用当前 `seed` 以便开发者复现招式或支持练习模式；从局外正式新开一局则重新抽取 `seed`。

### 3.2 战斗禁停原则、后台持续运行与实时菜单浮层

高密度弹幕与几何预警的**限时瞬时读招压力**是核心玩法难度的一部分（能否停下画面观察箭头与安全区会彻底改变机制难度）。因此项目取消传统单机游戏的“冻结式战斗暂停”，改为与类魂 / 团本躲避游戏一致的实时规则：

1. **正式战斗禁止冻结画面**：
   - `BATTLE` 运行期间不设冻结战场的暂停键，**不调用 `SceneTree.paused = true`**。
   - 玩家按 `Esc` 仅在 `GlobalOverlay` 上开关半透明的**实时快捷系统菜单（Live Menu Overlay）**（提供“立即重开 / 放弃本局返回局外 / 基础音量调节”）。菜单展开期间，**底层 `Battle` 的 120 Hz 弹幕推进、旋转扫掠与伤害判定照常实时运行**，不给玩家停表读招的空间。
2. **切屏与失焦后台继续运行**：
   - 切屏、失焦或最小化时，游戏不主动暂停。恢复调度后每帧最多执行 24 个固定步，超出预算时允许游戏时间落后于现实时间。禁止用大步长跨过攻击判定，也不按挂起时长一次性补扣血量。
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
| `boss_definition` | 只读 `BossDefinition`，含 Boss ID、决策脚本标识、该 Boss 自定义参数与场地覆写 |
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
| `damage_taken` / `hit_count` | 玩家实际损失的生命值总和 / 造成生命损失的事件数 |
| `contact_count` / `blocked_count` | 玩家通过攻击冷却检查的接触次数 / 其中被无敌、格挡或完全吸收抵消的次数 |
| `resolved_attacks` / `dodged_attacks` | 对玩家进入生效期的攻击数 / 全判定窗口内从未接触玩家的攻击数 |
| `boss_hp_remaining_ratio` | 结束时 Boss 剩余血量比例（供进度统计与评价评级使用） |

### 4.3 静态 `Resource` 与运行时状态严格分离

所有可在编辑器 Inspector 调参并落盘为 `.tres` 的配置（如 `BossDefinition`、`AttackVisualStyle`、`MotionSegment`）均继承 `Resource`，战斗运行期间**一律视为只读共享资产**，严禁原地修改属性。所有随时间变化的计时器、坐标、随机数发生器（`RandomNumberGenerator`）和命中冷却表均在开战或生成实例时独立分配。

### 4.4 独立随机流与回放契约

复现范围限定在相同游戏与模拟版本、运行环境、逻辑配置、种子和逐 tick 输入下。跨平台逐位一致性暂不承诺。同种子重开只复用随机序列初态，玩家走位仍可改变 Boss 后续决策。

- **随机流**。用固定且版本化的派生算法，分别从 `seed` 和固定标签 `boss`、`attack`、`visual`、`reward` 生成子种子。禁止按模块初始化顺序从同一发生器取种子。内核只管理 Boss 决策和攻击随机流，表现层和局外服务各管自己的随机流。新增粒子或抽取奖励不能改变下一波招式。
- **记录**。`ReplayData` 保存 `game_version`、`simulation_version`、`config_hash`、可恢复的逻辑配置、`seed`、`input_frames`、`end_tick` 和结束原因。配置包含实际生效的角色属性与 Boss 参数，排除 `run_id` 和纯表现设置。保存每个 tick 真正送入 `step` 的输入值，包含失焦归零结果。主动放弃或重开另记发生在哪个 tick 之后。
- **回放**。校验版本和配置后，使用全新内核按序注入输入，按记录的边界重现外部终止。版本或配置不匹配时拒绝确定性验证。回放不发放奖励、不写入进度。
- **校验**。每 120 tick 及终局按稳定字段和 ID 顺序计算 `state_checksums`，覆盖玩家、Boss 私有状态、攻击阶段与姿态、冷却、统计及两条逻辑随机流状态。出现分歧时报告首个不一致的检查点，排除视觉状态和节点实例 ID。

---

## 5. 120 Hz 确定性战斗内核与攻击系统

### 5.1 逻辑步进与渲染提交彻底分离

`Battle._physics_process()` 是实机战斗唯一的物理步入口，每次调用 `simulation.step(input_frame)` 一次。以 120 Hz 整数 tick 记录阶段、冷却和无敌时长。无头测试和回放可以绕过场景调度，按相同接口连续步进。

**单个逻辑 tick 的执行顺序**

1. 保存玩家起点，应用输入与场地约束，得到本步终点。
2. 推进现有攻击的生命周期，求出当前有效区间及起止姿态，收集阶段事件。
3. 批量查询接触，按第 5.3 节的顺序结算伤害、冷却和统计。
4. 清理结束的攻击，在内核内检查玩家阵亡或 Boss 击破。若已终局，锁定结果并跳过第 5 步。
5. 向 `BossController.tick(context)` 传入只读战场快照。先执行清场，再按返回顺序分配递增的 `attack_id`，新攻击从下一 tick 开始计时。
6. 固化本步 `VisualSnapshot` 和有序事件，连同可选 `BattleResult` 一起返回。终局后停止步进，不再采集新输入或重复结算。

**渲染与结束通知**

`Battle` 保存最新快照，将每步事件按顺序排队。`_process()` 每帧最多更新一次视图和 HUD，再依次派发积累的事件。追赶多个 tick 时可合并画面，不能丢失或重复播放受击事件。

终局帧使用最终快照，跳过插值。视图更新和事件派发完成后，`Battle` 才单次发出 `finished(result)`。若需展示死亡定格，`Game` 保留子树至该帧绘制完成后再切场。无头调用者直接读取结果，无需等待渲染。

### 5.2 输入抽离（无头测试与录像回放基石）

内核只接收结构化的 `PlayerInputFrame`。实机、测试和回放共用同一输入格式。

```gdscript
class_name PlayerInputFrame
extends RefCounted

var move_dir: Vector2 = Vector2.ZERO # 已做 length <= 1 归一化，防止斜向超速
var is_slow: bool = false            # 精细慢速移动
var actions: int = 0                 # 位掩码：预留冲刺、反击、技能键位
```

实机运行时由 `InputCollector` 从 Godot `InputMap` 采样填充；自动化测试或回放模式下可直接注入合成的 `PlayerInputFrame` 序列，在 `--headless` 无窗口环境下高速跑完数千帧战斗回归测试。

### 5.3 同一 tick 的接触与受击结算

碰撞查询先收集全部接触，再修改生命值。`TargetCircle` 包含 `id`、`team`、`prev_center`、`center` 和 `radius`。`DamageEvent` 携带 `source_attack_id`、`target_id`、`team`、`base_damage`、`tick` 和 `tags`。

1. 对有效敌对目标记录几何接触。每个攻击与目标组合在同一 tick 最多产生一次候选伤害，多个扫掠子区间合并去重。攻击冷却期间的接触仍会取消该次躲避资格。
2. 通过攻击冷却检查的接触按 `(target_id, source_attack_id)` 升序处理。使用本局分配的稳定 ID，避免依赖节点顺序。每次候选计入 `contact_count`，并将该攻击对该目标的下次可判伤时间设为 `tick + hit_interval_ticks`，即使本次被挡也消耗间隔。
3. 依次检查目标无敌、格挡、护盾和减伤。完全抵消计入 `blocked_count`。实际扣血量以剩余生命为上限，只有扣血才累计 `damage_taken`、`hit_count` 并写入 `actor_hit` 事件。目标生命归零后忽略对该目标的后续伤害，其他目标照常结算。
4. **首期默认 `invulnerability_ticks = 0`**，不同攻击可在同一 tick 分别扣血。以后启用时，首次实际扣血立即设置 `invulnerable_until = tick + N`，后续事件在 `tick < invulnerable_until` 时被挡。该计时属于目标，独立于每条攻击的命中间隔。

例如在测试中让三条激光于第 100 tick 同时命中血量充足的玩家。默认可扣血三次。若设 `N = 12`，则按稳定顺序仅第一条实际扣血，另外两条被挡，第 112 tick 起恢复受击。三条攻击均不计为成功躲避。

### 5.4 攻击定义与运行时实例

`AttackRequest` 引用只读 `AttackDefinition`，附带本次生成的起始位置、方向和随机参数。`AttackManager` 为每次生成创建独立 `AttackInstance`，保存 ID、阶段计时、起止姿态、接触标记与各目标的冷却。复用定义的攻击互不修改运行状态。

| 定义字段 | 负责的内容 | CrossSpin 双激光示例 |
| --- | --- | --- |
| `shape` | 基础几何与尺寸 | 无限直线带，完整宽度 40～48 |
| `warning_motion` / `impact_motion` | 分别按预警和爆发阶段的局部时间求姿态 | 预警静止，爆发绕固定支点旋转 |
| `timeline` | 六阶段的时长与切换 | 预警 240 tick，爆发 60 tick |
| `hit_policy` | 判定窗口和同目标命中间隔 | 连续扫掠，间隔 60 tick |
| `visual_style` | 颜色、描边与材质引用，仅供视图消费 | 预警半透明，爆发高亮 |

预警运动支持多段 `Hold` 和 `Move`。按初始姿态、已完成段总位移与当前段进度直接求值。停顿保持预警终点，爆发从该姿态开始，收尾保持爆发终点。首期只开放已有碰撞实现的组合，加载时对不支持的组合明确报错。

**生命周期**

```text
Waiting (不可见延迟, >=0 tick)
  → Telegraph (可见预警, 含多段 Hold / Move, >=1 tick)
  → Pause (预警结束后的可选静止定格, >=0 tick, 默认 0)
  → Impact (生效爆发期, >=1 tick)
  → Recovery (无伤害收尾消散期, >=0 tick)
  → Finished (待回收)
```

零时长阶段直接跳过。每个攻击首次进入 `Impact` 时计入一次 `resolved_attacks`。只有完成整个判定窗口且从未接触玩家才计入 `dodged_attacks`。被提前清场或终局截断的未完成窗口不补记躲避。

| 判伤策略 | 支持范围 | 判定窗口 |
| --- | --- | --- |
| `SINGLE_ON_IMPACT` | 半平面、圆内或圆外爆炸、定格激光 | 仅在爆发首 tick 以玩家移动后的圆和爆发起始姿态判定一次，当步结算躲避。之后只保留高亮 |
| `CONTINUOUS_SWEEP` | 静止、匀速平移或固定支点匀速旋转的无限激光 | 第 k 个爆发 tick 检查局部时间 [k−1, k]，包括两端。最后一个区间判完即结算躲避，即使收尾为零也执行 |

### 5.5 几何原语体系（首期实装 + 长期扩展预留）

首期实装前 3 类基础几何（覆盖 4 种攻击玩法），每类形状对应独立的碰撞函数与模块化 `AttackView` 表现组件：

| 原语类型 (`ShapeType`) | 首期状态 | 核心几何参数 | 说明 |
| --- | --- | --- | --- |
| `HALF_PLANE` (`0`) | **首期实装** | 归一化直线 $(a,b,c)$ + 正负侧 `side ∈ {+1, -1}` | 半屏 / 斜切场地封锁 |
| `CIRCLE` (`1`) | **首期实装** | 圆心 $(cx, cy)$、半径 $R$ + 内外反转 `invert ∈ {+1, -1}` | `invert = -1` 即**圈外危险（安全圆）**（要求主角整个圆完全落入安全圆内才免伤）；`invert = +1` 即未来常用的**圆形爆炸** |
| `INFINITE_LINE` (`2`) | **首期实装** | 归一化直线 $(a,b,c)$、完整宽度 $W$，支点和角速度由运动配置提供 | 静态平移激光与持续旋转激光在表现侧共用同一类长条光束 `BeamAttackView` |
| `BOX_BEAM` (`3`) | 预留扩展 | 中心 $(cx, cy)$、朝向 $(\cos\theta, \sin\theta)$、半长、半宽 | 有限长度激光、矩形砸地、冲锋路径 |
| `RING` (`4`) | 预留扩展 | 圆心 $(cx, cy)$、外半径 $R_{out}$、内半径 $R_{in}$ | 扩散震荡波、环形安全带 |
| `SECTOR` (`5`) | 预留扩展 | 顶点 $(cx, cy)$、朝向角、半径 $R$、张角 $\alpha$ | Boss 扇形顺劈、锥形吐息 |

### 5.6 连续碰撞与精度边界

首期使用 `Vector2` 和标量运算。`ImplicitLine` 保存归一化直线系数，`BattleGeometry` 提供纯函数判定。拒绝零法向量。先在默认场地验证边界误差，发现精度不足后再局部提高精度。危险带外缘相切算接触，安全圆内切视为完全包含。

**玩家与激光共用一个时间参数**。设 `u ∈ [0, 1]`，玩家圆心沿 `p(u) = p0 + u·(p1 − p0)` 移动，判定距离 `h = W/2 + 玩家半径`。连续判定要求存在同一时刻使圆心到激光中心线的距离不超过 `h`。

- **静止或匀速平移**。法向不变，计算两端相对各自时刻中心线的有符号距离 `d0`、`d1`。区间 `[min(d0,d1), max(d0,d1)]` 与 `[−h,h]` 相交即命中，可检测单步穿越。
- **固定支点旋转**。支点为 `q`，单位法向为 `n(u)`，角度取 `θ0 + u·Δθ`。保留带符号的实际转角 `Δθ`（弧度），不从两端直线反推最短转角。判定函数为 `f(u) = abs(n(u) · (p(u) − q))`。CrossSpin 每步转 1.5°，60 步累计 90°。
- **旋转区间细分**。取变化率上界 `L = length(p1 − p0) + abs(Δθ) · max(length(p0 − q), length(p1 − q))`。对子区间 `[a,b]` 取中点 `m` 和误差界 `E = L·(b−a)/2`。任一端点或中点满足 `f ≤ h` 即命中。若 `f(m) − E > h` 则整段安全，否则按时间顺序二分。仍不确定且 `E ≤ ε` 时保守计为接触，允许最多 `ε` 的距离误差。
- **计算预算**。首期建议 `ε = 0.1` 逻辑像素、最大深度 12。加载时按允许的最大单步位移、支点到场地最远角的距离和转角估算最坏误差，超过预算的配置须降低转速或提高经测试的细分预算。禁止静默退回只测端点。移动支点、变宽或曲线轨迹需单独验证。


---

## 6. Boss 决策架构与独立状态机

### 6.1 `BossBase` 接口（支持重叠时间轴与阶段切换）

`BattleSimulation` 在每个未终局的逻辑 tick 调用一次 `BossController.tick(context)`。每个 Boss 自行决定状态机、阶段结构与出招节奏。公共接口只约定输入和输出，首期不引入统一的招式编排层。

| 接口 | 职责说明 |
| --- | --- |
| `configure(context: BattleContext, definition: BossDefinition, boss_rng: RandomNumberGenerator)` | 注入场地、该 Boss 的静态配置和专属随机流 |
| `reset()` | 清空该 Boss 的私有状态与波次计时，随机流由内核在开局时统一初始化 |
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

每条可见攻击使用独立的半透明 `AttackView`（`CanvasItem`），按当前阶段挂入预警层或爆发层。

1. **硬件 Alpha 混合自然叠深与多色兼容**：
   - 填充使用较低透明度系数，轮廓使用较高透明度系数。多条预警重叠时通过 Alpha 混合自然叠深。可承载的攻击数量以目标设备实测为准。
   - **原生支持异色机制混融**：不同招式可自由指定不同配色（如常规危险红、不可闪避机制紫、格挡/分摊机制黄），重叠处由 GPU 自动完成色彩混合，无需修改任何底层合成公式。
2. **`ArenaClipSurface` 场地裁剪（`CLIP_CHILDREN_AND_DRAW`）**
   - `ArenaClipSurface`（尺寸等于 `arena_size` 的底色 `ColorRect`）开启 Godot 4 原生 `clip_children = CanvasItem.CLIP_CHILDREN_AND_DRAW`。
   - 两层攻击视图共用场地裁剪边界。旋转或平移时更新视图变换，按 `arena_size` 计算覆盖范围，避免在场地墙壁处绘制多余的闭合描边。
3. **完全满足开闭原则与后期特效升级**：
   - 各形状的渲染彼此解耦。未来某个特定 Boss 招式想挂载滚动纹理激光（`Line2D`）、受击火花粒子（`GPUParticles2D`）、充能扫光动画或 `BLEND_MODE_ADD` 发光材质，只需为该招式配置专属 `AttackView` 场景，其余通用几何视图零改动。

### 7.2 各几何原语的轻量渲染实现

按形状特性选择最轻量的绘制手段，只在真正需要镂空或曲线抗锯齿的地方使用十几行的单形状局部 Shader：

| 视图组件 | 适用原语 | 渲染实现方式 | Shader 需求 |
| --- | --- | --- | --- |
| `BeamAttackView` | 静态直线激光、旋转激光、矩形束 | 以直线锚点（或旋转支点）为 `position`、切线角为 `rotation`，通过 `_draw()` 绘制跨越两倍场地对角线长度（`> 3600 px`）的半透明填充矩形及上下两条高亮平行边线，由 `ArenaClipSurface` 自动裁切至场地边界 | **无需自定义 Shader**（后期需要渐变光芯时可按需挂简单光束材质） |
| `HalfPlaneAttackView` | 半平面封锁 | 以分界线锚点与法线方向设定 `position` / `rotation`，向危险侧绘制覆盖全场的半透明大矩形，并沿分界线绘制一条高亮警戒线 | **无需自定义 Shader** |
| `CircleAttackView` | 圈外危险（安全圆镂空）、圆内爆炸、圆环 | 挂载覆盖场地的 `ColorRect` + 极简 `circle_danger.gdshader`。对安全圆（`invert = -1`），圆内区域输出 `COLOR.a = 0.0`（**完全透明，绝不遮挡穿过安全圆的其他激光图层**），圆外输出半透明填充色，并在 `abs(d - R) <= border_width` 处用 `fwidth` / `smoothstep` 绘制丝滑抗锯齿圆环边线 | **极简局部 Shader**（每个视图独立设置圆心、半径与内外模式） |
| `SectorAttackView`（预留） | 扇形 / 锥形 | 局部包围盒矩形 + 极简角度/半径局部 SDF Shader，天然消除多边形拼扇形的锯齿与半透明三角面重叠伪影 | 极简局部 Shader |

- **复合单招防自叠深技巧（按需启用）**：若未来某**单次**攻击自身由多个交叉子图形拼接而成（例如单发“十字架形炸弹”），不希望十字中心自己跟自己叠深一层，只需将该 `AttackView` 根节点设为 Godot 4 原生的 **`CanvasGroup`**，引擎会先将其内部子图形合并为单层透明度，再与场上其他独立攻击叠加。

### 7.3 双层级隔离、视图同步与配色可读性

1. **`WarningLayer` 与 `ImpactLayer` 严格分层**：
   - 处于 `Telegraph` / `Pause` 的视图挂在 `WarningLayer`；一旦切入 `Impact` / `Recovery`，立即移至上层 `ImpactLayer`。
   - **透明度梯度规范**：为保证 1~4+ 层半透明预警叠加时每一层都有清晰区分度，且绝不与已爆发攻击混淆，默认 `AttackVisualStyle` 遵循**“低填充 Alpha + 高描边 Alpha + 爆发高对比”**原则：
     - 预警填充色：建议 `alpha ≈ 0.24 ~ 0.30`（1 层 `26%` → 2 层 `45%` → 3 层 `59%` → 4 层 `70%`，层次分明）；
     - 预警边界线：建议 `alpha ≈ 0.80 ~ 0.90`（重叠区域内各招式的切割边界依然锐利可读）；
     - 爆发层（`Impact`）：高亮度饱和色（`alpha ≈ 0.90 ~ 1.0`，可选内层亮白光芯或 `BLEND_MODE_ADD` 辉光）；进入 `Recovery` 收尾阶段时直接随阶段进度平滑衰减视图 `modulate.a` 至 `0.0`，自然消散。
2. **按快照同步视图**
   - `AttackViewDirector` 维护 `attack_id → AttackView` 映射。每次提交快照时为新增攻击创建视图，更新已有视图的姿态、层级和 `phase_progress`，释放已经消失的视图。材质动画由快照进度驱动，禁用 `TIME`。
   - 首期直接创建和释放节点。若分析显示节点创建与销毁导致帧耗时尖峰，再按视图类型引入对象池。若瓶颈来自大面积透明叠加，优先减少像素覆盖和重复绘制。

### 7.4 辅助指示绘制与离散表现信号

- **`Indicators`** 在危险层之上、主角之下绘制箭头和旋转方向。预警停留时指向下一段有效移动，直线忽略切向平移，末段停留隐藏箭头。`F1` 显示玩家轨迹、激光起止姿态和命中子区间，便于排查擦边判定。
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
│  ├─ battle.tscn / battle.gd           场景调度、输入与表现提交、终局通知
│  ├─ simulation/
│  │  ├─ battle_simulation.gd           固定步进、伤害结算与终局检查
│  │  ├─ battle_state.gd                单局可变状态
│  │  ├─ random_streams.gd              独立随机流派生
│  │  ├─ battle_event.gd                有序事件
│  │  └─ visual_snapshot.gd             只读表现数据
│  ├─ replay/
│  │  ├─ replay_data.gd                 配置、输入帧、终止边界与校验值
│  │  └─ replay_recorder.gd             记录与校验
│  ├─ data/
│  │  ├─ battle_config.gd
│  │  ├─ battle_context.gd
│  │  ├─ battle_result.gd
│  │  ├─ damage_event.gd
│  │  ├─ player_input_frame.gd
│  │  ├─ player_stats.gd
│  │  └─ boss_definition.gd
│  ├─ geometry/
│  │  ├─ implicit_line.gd               归一化直线
│  │  └─ battle_geometry.gd             基础几何与连续碰撞查询
│  ├─ player/
│  │  ├─ input_collector.gd             InputMap 采样器
│  │  └─ player_state.gd                玩家位置、生命与无敌截止 tick
│  ├─ entities/                         预留场地内 Boss 本体与交互机关实体
│  ├─ attacks/
│  │  ├─ attack_manager.gd              实例管理、接触查询与冷却
│  │  ├─ attack_request.gd              Boss 生成请求
│  │  ├─ attack_definition.gd           只读攻击组合配置
│  │  ├─ attack_instance.gd             每次生成独立保存运行状态
│  │  ├─ attack_timeline.gd             六阶段时长
│  │  ├─ hit_policy.gd                  判定窗口与命中间隔
│  │  ├─ shapes/                        半平面、圆、无限直线带
│  │  └─ motions/                       静止、分段平移与定点旋转
│  ├─ bosses/
│  │  ├─ boss_base.gd                   逐帧 tick(context) 抽象基类
│  │  └─ cross_spin/
│  │     ├─ cross_spin_boss.gd          独立决策脚本
│  │     └─ cross_spin_definition.tres
│  └─ view/
│     ├─ player_view.gd                 玩家绘制与受击表现
│     ├─ attack_view_director.gd        视图映射与双层挂载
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

**命名空间约定**。仅跨模块公共契约类型注册全局 `class_name`。具体 Boss 决策脚本由标识映射到本地脚本并实例化，内部视图通过场景挂载或局部 `preload` 引用。

---

## 9. 分阶段落地路线与自动化验证体系

按六个可独立运行、独立验收的增量阶段推进：

| 阶段 | 核心交付物 | 验收标准 |
| --- | --- | --- |
| **1. 工程基线与场景入口** | 120 Hz、1080p、InputMap、`Game`、`SceneHost`、实时菜单与 F6 自举 | 可切场、重开和退出，菜单不暂停，失焦归零，挂起后按 24 步上限追赶 |
| **2. 独立内核与玩家移动** | `BattleSimulation`、`BattleState`、输入帧、场地缩放和伤害管线 | 不加载场景即可步进，斜向不超速，窗口缩放不影响判定，同 tick 受击顺序稳定 |
| **3. 攻击组合与碰撞** | 三种几何、预警与爆发运动、六阶段生命周期、两种判伤策略 | 同一定义可生成独立实例，零时长阶段无空帧，扫掠与冷却通过边界测试 |
| **4. 半透明图层与反馈** | 场地裁剪、双层视图、安全圆镂空、辅助指示 | 圆内激光可见，爆发层位于预警层上方，追赶时事件不丢失，终局显示最终状态 |
| **5. CrossSpin 与回放** | 独立 Boss 脚本、随机流、配置与输入记录、状态校验 | 支点无对角组合，双线各转 90°，同配置同输入回放通过校验，重开生成新 `run_id` |
| **6. 局外闭环与扩展验证** | 菜单、选关、结算、存档与第二个独立 Boss 或 HUD | 同一 `run_id` 幂等结算，回放不写进度，设置切换实时生效 |

### 9.1 回归测试与实机验证

| 测试范围 | 关键用例与预期 |
| --- | --- |
| 无头逻辑 | 激光外缘相切命中、安全圆内切安全、单步穿越细激光命中、玩家与激光同速平移且始终分离时不命中 |
| 旋转扫掠 | 正反转、首尾接触、在小场地（支点到最远角 200 像素、玩家静止）单步转 180° 且只在中途接触、超预算配置被拒绝。用已知接触时刻的轨迹验证，检查误差带外无误报 |
| 伤害与终局 | 三招同时命中分别测试无敌时长 0 和 12、冷却期内不重复扣血、最后一个爆发 tick 命中、零收尾、死亡当步不再出招、最终快照先于 `finished` |
| 回放 | 固定配置、种子和输入，改变每帧追赶步数、额外消耗表现随机数，检查状态校验值及战斗统计一致。另测主动放弃、配置不匹配和首个分歧检查点 |
| 渲染与性能 | 用启用渲染的 `SubViewport` 抽查透明叠加、圆内镂空、裁剪和边缘误差。在导出版本测量后台步进、恢复追赶、节点创建耗时及大面积透明叠加的 GPU 耗时 |
