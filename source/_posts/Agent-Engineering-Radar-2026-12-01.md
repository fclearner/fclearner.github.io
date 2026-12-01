---
title: 【Agent Engineering Radar】2026-12-01 Agent 工程技术雷达
date: 2026-12-01 09:00:00
tags: [AI, Agent, Engineering, MCP, Security, Observability]
---

本期观察窗口为 11 月 24 日至 12 月 1 日。新信号的共同主题是：Agent 系统的“边界”不能只写在提示词里。工具元数据、沙箱挂载、浏览器出网、评测 trace 与工作区指令都要由运行时强制，并保留可核验的证据。

<!--more-->

## This Week’s Signal

| 日期 | 新信号 | 工程意义 |
| --- | --- | --- |
| 11 月 24 日 | OpenAI Agents SDK 0.26.0 | 收紧 Docker 存储挂载、工具输入和 MCP 元数据优先级，并修正 guardrail、trace 与会话历史行为。[1] |
| 11 月 24 日 | Pydantic AI 2.74.0 | 修复浏览器私网访问绕过、实时 trace 中的敏感字段暴露，以及在线评测结果被 OpenTelemetry baggage 覆盖的问题。[2] |
| 11 月 25 日 | Pydantic AI 2.75.0 | 默认不再把低于 `operator` authority 的工作区文件作为模型指令注入，并将技能改为受控工具发现/加载路径。[3] |

以下分区是基于公开材料的工程判断，不代表任何本地系统已经升级或受影响。

## Adopt

**把工具与沙箱的“显式授权”设为默认路径。** Agents SDK 0.26.0 要求应用为 experimental Codex tool 的本地图片授予具名引用；同时拒绝旧的 Docker 容器内挂载策略，并限制存储挂载权限。[1] 这些属于稳定版本的高成熟度升级信号。风险在于旧会话、镜像或工具适配层会把历史上的隐式路径权限带入新执行。下一步：盘点所有写入型工具、Docker 挂载和本地附件，改成「具名资源 + 最小权限 + 会话重建」；把被授权资源和挂载策略写入每次运行的审计记录。

**在评测进入决策面前，先隔离 trace 上下文。** Pydantic AI 2.74.0 修复了在线评测事件可被 OpenTelemetry baggage 填入 `error.type` 或评分字段的问题；同一版本也修复了实时会话 trace 将某些动态变量完整记录的风险。[2] 这是高优先级安全修复，适用于把评测分数、通过率或自动门禁写入可观测系统的团队。风险是只升级 SDK，却继续让不受信任的入站 baggage 流入评测上下文。下一步：升级受影响版本；在入口清空或白名单化 baggage，将评测输入、评分事件和发布门禁使用不同的 trace 属性命名空间，并回放一条带伪造 baggage 的测试请求。

## Trial

**将指令来源纳入 authority 模型。** Pydantic AI 2.75.0 对 `RepoContext`、`Skills` 与 `Memory` 采用 authority 边界：低于 `operator` 的工作区文件不再直接进入 instructions，而是经文件或技能工具在需要时读取。[3] 这是快速演进的防御纵深能力，适合先在编码 Agent 的隔离环境试验。风险在于升级后嵌套指令、持久化运行和 prompt cache 的行为会变化，也不能把 authority 标签视为对恶意内容的完整防护。下一步：给指令来源建立 `operator`、用户内容和仓库内容三层清单；用含提示注入的 fixture 验证低 authority 文本不会进入系统指令，并保留工具读取与实际执行的关联日志。

**将 MCP 目录与单次调用的策略分开。** Agents SDK 0.26.0 明确让单次 MCP 调用元数据优先于发现阶段默认值。[1] 这一改动成熟度较高，却提醒了一个通用风险：目录里的风险标签、超时和审批建议不能替代调用时的最终策略判定。下一步：在工具调用前重新计算 schema hash、目标、参数风险和授权决定；trace 同时记录 discovery defaults 与 call-time metadata，避免排障时只看到其中一层。

## Watch

**浏览器工具的出网控制正在从域名过滤走向协议面。** Pydantic AI 2.74.0 除了修复 IPv6、NAT64 与反斜杠 URL 解析路径，还在默认强制策略下禁用 WebRTC、WebTransport、`WebSocketStream` 与 FedCM 等可绕过既有 egress policy 的能力。[2] 该方向很重要，但浏览器、worker、远程 CDP 与企业代理的组合仍需要实测。下一步：为浏览器 Agent 建立私网、元数据地址、非 HTTP 协议和重定向的回归集合；将网络 deny 事件单独计数，而不是只以任务成功率衡量。

## Hold/Risks

- **不要把 discovery 元数据当作最终授权。** 目录信息会过期，调用参数才决定本次影响面。[1]
- **不要把可观测性管道当成可信输入。** baggage、动态变量和用户控制的工具输出都可能污染评分或泄露到 trace。[2]
- **不要把 authority 标记当成提示注入的终点。** 它降低直接注入风险，但工具读取、模型总结和下游执行仍需独立约束。[3]
- **不要原地复用高权限旧会话。** 挂载或会话模型变化时，宁可从已核验快照恢复，也不要假定旧权限在新版本仍安全。[1]

## Practical Stack Adjustments

## 要解决的问题

当 Agent 同时读取仓库、调用 MCP、启动浏览器并把评测结果写入 trace 时，团队能否证明一条结果没有被低可信内容、旧会话权限或遥测上下文悄悄改变？

## 最小抽象

为每次工具调用和评测事件记录 `run_id`、`instruction_authority`、`tool_schema_hash`、`call_time_policy`、`sandbox_manifest_digest`、`trace_context_origin`、`evaluation_input_digest` 与 `effect_receipt`。这些字段进入 trace；不要记录令牌、完整提示词或业务载荷。

## 工程闭环

1. 将工作区内容按 authority 分层；低可信文本只能作为工具读取结果，不直接进入系统指令。
2. 在调用时而非发现时完成 schema、参数、目标和审批校验，并保存 policy decision。
3. 为浏览器和网络工具建立默认拒绝的协议级出网策略，覆盖私网、重定向与非 HTTP 通道。
4. 从入口剥离不可信 telemetry baggage；评分、发布门禁和用户 trace 分别写入独立属性域。
5. 升级运行时或沙箱后，用新的会话与经过核验的快照重放固定任务集，检查权限、trace 和评测结果是否漂移。

## 主线判断

本周的优先级是把“读取、调用、评分”之间的边界变成可执行规则。工具与挂载授权、评测遥测隔离可以立即采用；authority-aware 指令加载和浏览器协议级 egress 控制应在隔离环境中试验，并以攻击性回归用例验证。

## 直接结论

三条信号达到发布门槛，维持周更。先修补受影响的评测和浏览器运行时，再为写入型工具、附件和挂载补上调用时授权；随后用一个包含低可信仓库文本与伪造 baggage 的测试场景，检查指令、trace 与发布门禁是否仍然分层。

下一步阅读：从运行入口追踪一条真实任务到工具调用、浏览器请求、评测事件和发布门禁；为每个边界添加最小负面用例，并要求 trace 能关联到对应的策略决定和效果回执。

## 小样本推演

一个代码修复 Agent 读取外部仓库后发现 Git、浏览器和测试工具。仓库文本仅作为低 authority 的工具结果；调用浏览器时策略拒绝私网与非 HTTP 通道，调用写工具时依据当前参数重新审批。若请求携带伪造的 telemetry baggage，入口不会将它传给评分事件。最终的通过结论同时指向工具 schema、授权决定、沙箱清单和测试回执，因此可以区分“模型给出了答案”与“受控系统证明了效果”。

## 参考来源

1. [OpenAI Agents SDK v0.26.0 发布说明](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0)，2026-11-24。
2. [Pydantic AI v2.74.0 发布说明](https://github.com/pydantic/pydantic-ai/releases/tag/v2.74.0)，2026-11-24。
3. [Pydantic AI v2.75.0 发布说明](https://github.com/pydantic/pydantic-ai/releases/tag/v2.75.0)，2026-11-25。
