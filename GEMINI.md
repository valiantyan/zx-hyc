# zx-hyc 教学与开发规范

## 1. 教学节奏（先教 + 带做，做完再考）
- **先讲原理**：每个小节先用简明语言（结合 Java/Kotlin 思维类比）把概念讲清楚，不让零基础学习者凭空盲猜。
- **再带实操**：给出清晰的 Godot / Blender 操作步骤，完成当前小步实现并按运行亲眼看到效果。
- **最后验收提问**：只有在**教学 + 实现完毕之后**，才提出 1 个简短检验题确认理解，通过后再进入下一小步。

## 2. 从 0 动手原则
- 工程目录：`/Users/yanhao/Desktop/zx/zx-hyc`（GitHub：`https://github.com/valiantyan/zx-hyc`）。
- 参考项目：`/Users/yanhao/Desktop/zx/heyang_godot_demo` 仅作为最终功能与效果对照，不直接整段搬运源码或资产。
- 每个阶段（S1–S8）使用独立学习分支开发，验收通过后提交并推送到 GitHub。

## 3. 跨平台基础约束
- 同时支持 **Android / iOS + Windows / macOS**。
- 渲染器使用 `mobile`（兼容手机与桌面端），基准分辨率 `1280x720`（`canvas_items` + `expand` 自适应）。
- 输入统一走 Input Action 抽象，桌面端映射键鼠、移动端映射虚拟摇杆/按钮。
