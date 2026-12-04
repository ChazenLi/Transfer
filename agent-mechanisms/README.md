# Agent 机理讲解

本专题解释 agent 如何调用模型、管理上下文、分派子任务，以及如何理解缓存、成本和可靠性。

## 交接与当前进阶课程

- [交接提示词与进阶学习清单](study-handoff-and-learning-list.md)：可复制到新会话的 prompt、学习进度与七个后续模块。
- [Agent 的训练与信用分配](training-and-credit-assignment.md)：策略梯度、优势函数、时间尺度、过程奖励与离线训练局限。

- [推理时计算与搜索](inference-time-compute-and-search.md)：多候选、验证选择、树搜索、回溯和计算预算的收益与边界。

## 阅读顺序

1. [会话、子 agent、上下文窗口与缓存](context-and-cache.md)：从一次模型调用推导到多 agent 成本。
2. [执行循环与工具调用](execution-loop-and-tools.md)：一句需求如何触发多次模型调用，谁执行操作，怎样判断完成。
3. [上下文压缩的信息损失](context-compression-information-loss.md)：摘要为何导致错误决策、必须保留的状态，以及决策导向的压缩评估。
4. [长任务 Agent 的误差累积与闭环纠错](long-horizon-reliability-and-feedback.md)：部分可观测决策、错误传播、检测与恢复、验证器、执行一致性及故障注入评估。
5. [Agent 的六个理论边界](six-theoretical-boundaries.md)：记忆充分性与压缩极限、行动信息价值、验证独立性、误差传播、外部操作一致性及多 agent 收益边界。
6. [Agent 还需要理解什么](learning-roadmap.md)：执行循环、记忆、工具、安全、并发与评估的基础学习路线。
7. [Agent 进阶机理](advanced-mechanisms.md)：部分可观测性、压缩信息损失、故障恢复、并发一致性、评审错误相关性与验证器。已掌握基础可直接阅读。

本文以 Markdown 为正式交付格式，便于在 GitHub 阅读和持续修订。这里的通用原理不代表每个框架的具体实现；供应商缓存限制、价格和 API 字段应以其当前官方文档为准。
