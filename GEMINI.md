# zx-hyc 教学与开发规范

## 1. 核心目标（纯从 0 手工制作）
- 工程目录：`/Users/yanhao/Desktop/zx/zx-hyc`（GitHub：`https://github.com/valiantyan/zx-hyc`）。
- 参考备份：`/Users/yanhao/Desktop/zx/heyang_godot_demo` **仅作为效果参考与备份**，不直接复制其源码或商业资产进本工程。
- 地图、人物、骨骼动作、道具、UI、技能、任务、武器/技能特效全部**从 0 手工制作**（Blender + Godot 4.7），走完完整的真实游戏研发闭环。

## 2. 教学方式（实战驱动，取消强制考试）
- 每一步按固定 4 步推进：**① 讲清本步目标与底层原理（结合 Java/Kotlin 类比） → ② 手把手给出 Blender / Godot 实操步骤 → ③ 你亲手做出可见效果并由我核验工程文件 → ④ 提交推送到对应 GitHub 分支**。
- **不强制穿插苏格拉底问答/考试**；学习过程中你有任何疑问随时打断提问。

## 3. 跨平台与工程规范
- 同时支持 **Android / iOS + Windows / macOS**（`mobile` 渲染器、`1280x720` `canvas_items/expand` 自适应、Input Action 输入抽象）。
- 每个阶段（S1–S8）使用独立分支开发，验收通过后提交并推送到 GitHub。
- 统一世界尺度：**Blender `1m` = Godot `1m`**，角色身高约 `1.75m`，广场/建筑按真实比例搭建。
