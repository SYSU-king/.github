# SYSU-king

<p align="center">
  <em>Multi-Agent application engineering · 中山大学</em>
</p>

---

## 关于我们

SYSU-king 是一支多智能体（Multi-Agent）应用开发小组，关注大模型 Agent 在真实业务场景中的落地：从运行时编排、结构化产物持久化，到前端仪表盘的可视化消费。

我们更在意"跑通闭环"，而不只是做出 demo —— 一个 Agent 能稳定地产生、存下、并被页面正确消费的结果，才算完成。

---

## 项目

### [Cerebra](https://github.com/SYSU-king/Cerebra)

面向企业经营分析的多 Agent 仪表盘。FastAPI 后端 + Next.js 前端，结构化 Agent 结果统一写入后端 `runtime_data`，前端消费预先聚合好的 `dashboard_payload`。

```
TypeScript · Python · FastAPI · Next.js
```

当前已完成前后端联调、产物持久化、页面消费与增量更新的完整闭环。配套文档覆盖开发流程、故障排查与 Agent 开发约束。

### [LIFEPATH-ENGINE](https://github.com/SYSU-king/hackthon)

基于多智能体的人生抉择推演引擎 —— 黑客松参赛项目，赛道 AI for Social Good（AI 向善）。

用户输入个人禀赋与关键选择节点，系统实例化多个代表不同立场的 AI Agents（跨界导师、家人、未来的自己、行业专家）在沙盘中进行动态博弈，并在关键转折点自动克隆世界状态，分化出平行推演分支。配套十维人生状态雷达量化追踪推演结果。

```
JavaScript · Python · Multi-Agent Sandbox
```

设计目标不是给标准答案，而是让普通人以低成本"预演"不同的人生选择。

---

## 技术方向

| 方向 | 内容 |
|------|------|
| **Agent 编排** | 多角色 Agent 的运行时调度、上下文管理与状态传递 |
| **数据契约** | Agent 输出与前端消费之间的结构化契约设计 |
| **可观测性** | 推演过程的状态追踪、增量更新与历史回放 |
| **工程闭环** | 从本地联调到产物落库再到页面呈现的完整链路 |

---

## 成员

[@handsomezhuzhu](https://github.com/handsomezhuzhu) · [@bouderer](https://github.com/bouderer) · [@lin-hongkuan](https://github.com/lin-hongkuan) · [@starswishes](https://github.com/starswishes)

---

<p align="center">
  <sub>中山大学 · Sun Yat-sen University</sub>
</p>
