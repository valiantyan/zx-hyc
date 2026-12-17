# 从 0 手工打造 3D 河阳城 RPG（Blender + Godot 4 学习计划）

- **工程目录**：`/Users/yanhao/Desktop/zx/zx-hyc`
- **参考备份**：`/Users/yanhao/Desktop/zx/heyang_godot_demo`（仅对照比例、结构和功能，不直接搬运）
- **目标平台**：Android / iOS + Windows / macOS
- **教学方式**：实战驱动（讲清原理 → 手把手做出来 → 验收文件 → 推送 GitHub）

---

## 8 阶段从 0 实战路线

### 阶段一：从 0 制作 3D 河阳城场景与角色资产
- **S1. 从 0 制作 3D 地图并导入 Godot**（分支：`s1-map-scene`）
  - S1-1：建跨平台 Godot 工程与基础光照/天空/相机（已完成）
  - S1-2：用 Blender 从 0 建模「河阳城中心广场」（石板地、高台台阶、牌坊/城墙白盒、基础材质着色），按 Godot 碰撞命名规范（`-col`）导出 `.glb`
  - S1-3：将自制 `.glb` 地图导入 Godot，替换测试方块，配好真实阳光阴影与环境氛围
  - S1-4：在 Godot 给自制地图烘焙 `NavigationRegion3D`（NavMesh 寻路网格），让后续主角和怪物能自动绕过柱子和城墙寻路
- **S2. 从 0 制作 3D 人物、武器与骨骼绑定**（分支：`s2-character-rig`）
  - Blender 从 0 捏出简化版少侠人形（比例 `1.75m`）+ 独立长剑模型
  - 搭建人体骨架（Armature）、刷骨骼权重、创建右手武器挂点骨骼 `Bone_weapon`
  - 导出 `.glb` 到 Godot，用 `BoneAttachment3D` 把独立武器挂到手上（实现换装/换武器基础）

### 阶段二：角色动作、操控与 UI
- **S3. 从 0 制作角色动作与第三人称控制**（分支：`s3-anim-control`）
  - Blender K 帧制作核心动作：`idle`（待机）、`run`（奔跑）、`jump`（跳跃）、`attack`（挥剑），打包进同一个 `.glb` 动作轨道（NLA）
  - Godot 用 `CharacterBody3D` + `_physics_process(delta)` 实现 PC 键鼠 + 手机虚拟摇杆移动、三段跳、第三人称跟拍镜头与 `AnimationPlayer` 动作切换
- **S4. 从 0 搭建跨平台游戏 UI 与主流程**（分支：`s4-ui-flow`）
  - 制作角色创建页 → 角色选择页 → 进入河阳城主场景切换与本地存档（`user://characters.json`）
  - 搭主界面 HUD：左上角头像框（含 `SubViewport` 实时 3D 头像）、右上角圆形小地图与点击大地图自动寻路、左下摇杆与左侧可折叠任务/组队面板

### 阶段三：RPG 核心数据与系统（Java/Kotlin 业务架构思维）
- **S5. 从 0 制作 NPC 与任务对话系统**（分支：`s5-npc-quest`）
  - 制作 NPC 模型摆放到广场，设计静态任务配置 JSON + 运行时进度分离架构
  - 实现 NPC 靠近交互、头顶感叹号/问号状态标记、剧情对话面板、按等级解锁接/交任务与任务追踪
- **S6. 从 0 制作道具与背包系统**（分支：`s6-item-bag`）
  - 制作基础道具图标与物品配置表（药水、装备、任务物品）
  - 实现经典 8 列 54 格背包 UI、堆叠/整理、悬浮详情与侧边按钮、使用药水回血与任务奖励发放

### 阶段四：战斗、技能与特效闭环
- **S7. 从 0 制作野怪 AI 与少侠技能战斗**（分支：`s7-combat-skills`）
  - 制作简化野怪模型与动作，实现刷新、巡逻、仇恨追击、攻击、20m 脱战、死亡重生与掉落
  - 实现少侠技能轮盘（普攻连击 + 重击 + 勇气 Buff + 疗伤 HoT + 被动警觉）、CD/蓝耗/暴击飘字与升级
- **S8. 从 0 制作武器刀光与技能特效**（分支：`s8-vfx-polish`）
  - 实现挂载在 `Bone_weapon` 上的动态刀光拖尾（`ImmediateMesh`）
  - 制作粒子系统（`GPUParticles3D`）、Shader 加法混合阵法贴图、技能释放与受击火花特效，完成完整河阳城 Demo
