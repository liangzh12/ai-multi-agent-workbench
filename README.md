# AI-Driven Multi-Agent Content Creation Workbench

基于 **Claude Code 多 Agent 编排架构** 的智能创作工作台，用于演讲大赛的演讲稿撰写与演示文稿自动生成。

## 架构概览

```
用户意图 → Orchestrator 拆解任务 → 并行分发子 Agent → 结果汇流 → 质量校验
```

采用 **Orchestrator-Worker 模式**，主对话线程不直接执行任务，仅负责任务拆解、并行调度与质量门禁。

## 项目结构

```
.
├── CLAUDE.md              # Agent 编排协议 (Orchestrator 角色)
├── AGENTS.md              # Agent 编排协议 (Worker 角色)
└── ppt/
    ├── index.html         # 瑞士国际主义风格网页 PPT (含 WebGL 背景)
    ├── assets/            # 静态资源
    └── images/            # 图片素材
```

## 核心技术点

- **Multi-Agent 并行调度**：每批次 1-3 个独立子 Agent，FIFO 队列管理，无依赖并行 + 有依赖串行
- **上下文窗口管理**：主线程轻量化，子 Agent 隔离执行重型操作，防止 Context Dilution
- **Quality Gate**：完整性检查 → 多 Agent 语义冲突消解 → 格式验证，三阶段校验
- **错误恢复**：自动重试 + 降级回主线程 + 级联失败检测
- **MCP 协议集成**：通过 Model Context Protocol 连接外部服务扩展能力边界
- **自定义 Skill**：gui‌zang-ppt-skill — 横向翻页网页 PPT 生成

## 产出物

- 省级演讲大赛参赛演讲稿（多轮 AI 辅助迭代）
- 瑞士国际主义风格网页 PPT（单 HTML 文件，浏览器直接演示）
- WeChat MCP 通道技术验证
