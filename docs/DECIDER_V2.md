# Decider v2 升级与验证

2026-12-19，主站实时 Decider 升级为 **`StrandsAgents/strands-decider-E2B-gemma4-v2-2611`**，SDK 固定为 **0.5.0**。支付、模型路由、工作台、工具守卫、五模型对比中的 Decider 和图片决策共用一个 v2 服务。原有输入、判断条件、候选顺序和执行保护保持不变。

历史回放保留采集时的 v19 返回。独立 [StrandsDeciderVLLM](https://github.com/milan9527/StrandsDeciderVLLM) 项目及其公共接口仍保留 v19，原来的并发报告不代表 v2 性能。

## v2 改变了什么

| 项目 | 原主站 v19 | 本次 v2 E2B |
| --- | --- | --- |
| 底座 | Qwen3.5-2B | Gemma 4 E2B |
| 决策读出 | Pointer head | 候选映射为单 token 答案代码，读取最后位置的代码分数 |
| 注意力 | 原 v19 适配 | 官方 prefix-bidirectional 上下文／问题分段注意力 |
| 请求协议 | `/v1/systemone`，state / questions | 保持协议，支持文本与 images |
| 返回类型 | choice / noul / score | 保持类型、概率、confidence 和 usage |
| 本项目推理引擎 | 文字 vLLM，图片官方 Transformers | 文字和图片统一使用官方 Transformers / BF16 |
| 实例 | 文字 L4，图片 A10G | 现有 g5.xlarge / A10G，与 Liquid LoRA 共卡 |

E2B 的有效参数约 2.3B，包含嵌入等部分约 5.1B；检查点约 10 GB。不能把旧 v19 权重路径改成新模型名，就继续使用旧的 vLLM 插件。

SDK 0.5.0 已提供 v2 vLLM 路径，但官方说明按 H100 级 GPU 与 FlashAttention 提供支持，并拒绝 Ampere / Ada 所需的非 FlashAttention 后端；该路径还不支持图片。本项目现有 L4 / A10G 因此采用已经实测通过的官方 Transformers 路径，没有新增 GPU，也没有把原生推理标为 vLLM。

## 相同输入的实测

先采集旧服务的 40 次文字请求，再用完全相同的请求测试 v2；图片使用本次升级前已经在同一 A10G 验证的 12 张原图。下表为预热后的 HTTP 模型服务耗时中位数，不包含 CloudFront / ECS 往返及目标模型执行。只跑一轮串行验收，不能作为稳定的压测分位数或通用准确率。

| 场景 | 请求数 | v19 中位耗时 | v2 中位耗时 | 与演示参考一致：v19 → v2 |
| --- | ---: | ---: | ---: | --- |
| 原始支付流程，四场景各五步 | 20 | 50.1 ms | 62.0 ms | **14/20 → 18/20** |
| 模型路由，四场景各两步 | 8 | 52.2 ms | 64.8 ms | 流程分类 **4/4 → 4/4**；具体型号不计算准确率 |
| 设备控制 | 6 | 50.3 ms | 63.8 ms | **4/6 → 6/6** |
| 常用温度，含一次 15 项独立判断 | 3 | 50.3 ms | 66.2 ms | 17/17 → 17/17 |
| 工作台三种类型 | 3 | 97.4 ms | 118.4 ms | 验证响应协议，未标注准确率 |
| 图片决策 | 12 | 199.1 ms | 198.9 ms | **27/28 → 25/28** |

文字的两组耗时同时包含模型、引擎和 GPU 型号的变化：v19 是 L4 + vLLM，v2 是 A10G + Transformers。它们比较的是两套实际部署方案，不能据此断言 v2 本身比 v19 慢多少。图片在同一 A10G 上比较。

52 次正式 HTTP 请求全部成功；额外验证缺失／错误密钥被拒绝，并完成三组 v2 图片请求与 Liquid LoRA 请求同时执行的检查。Liquid LoRA 的选择没有变化。主站切换后另通过 69 次接口验收，包含四个原始支付流程及执行保护、四个原始路由流程、图片与历史回放；桌面和手机页面也完成实际推理检查。详见 [逐请求结果](results/decider-v2-upgrade-2026-12-19.json)。

### 支付：改善与仍需保护的选择

v2 正确识别了待确认支付的审批适用范围，以及退款目的地址需要核验；退款动作改为暂缓，退款和结算异常的工单改为继续跟进。因此原始流程参考一致从 14/20 提升到 18/20。

仍有两个执行步骤错误：链上确认不足、支付金额不足时，v2 都建议 `credit_order`。应用继续依据实际业务条件拦截入账，保留模型原始建议和实际执行结果。升级没有取消执行保护，也没有把被保护的结果算成模型选对。

### 模型路由：分类相同，型号选择发生变化

| 输入任务 | v19 选择 | v2 选择 |
| --- | --- | --- |
| 支付状态客服答复 | Claude Opus 5 | Claude Opus 5.5 |
| 支付 webhook 代码 | Claude Fable 5.1 | Claude Opus 5.5 |
| 商户结算差额分析 | Claude Fable 5.1 | GPT-5.6 Sol |
| 中英文工单向量索引 | Embed English | **Embed Multilingual** |

这些名称来自原流程已经提供给模型的候选证据，没有新增优先级、重排选项或用程序代替模型选择。中英文索引从英文嵌入模型改为多语言嵌入模型，方向更符合任务。客服仍选择价格较高的模型，不能宣称成本最优。此次不重新执行所选目标模型，也不为四个具体型号指定一个唯一正确标签。

### 图片：签名识别存在退步

支付状态和中文客服队列判断保持正确。凭证 `case-09` 中，v2 漏认签名，并建议补签；`case-11` 中也漏认签名，但下一步动作从错误的接受凭证改成了补充参考号。整体与样例预期一致从 27/28 降到 25/28。页面显示实际返回，不把历史 v19 记录改写成 v2 的结果。

## 当前调用结构

```mermaid
flowchart LR
    Browser[浏览器] --> CF[CloudFront]
    CF --> S3[私有 S3 / OAC]
    CF --> Origin[VPC Origin / 内网 ALB]
    Origin --> ECS[ECS FastAPI / 登录鉴权]
    ECS -->|私网 HTTP / Bearer| V2[现有 G5 A10G / Decider v2 / Transformers]
    ECS --> Other[现有 G6 L4 / Liquid 与 H2O]
    ECS --> Bedrock[Amazon Bedrock GPT]
    ECS --> Lambda[Lambda / Jev API]
    V2 --- Shared[同卡 Liquid LoRA / 独立进程]
```

v2 只在私网开放，密钥只在 GPU 服务和 ECS 后端使用。前端仍通过原有用户名、密码和会话 Cookie 调用业务 API。服务使用固定模型 revision `eca68159a790d1e7ff93559d166dc3fbe24d5975`，BF16、8192 token、单个活动请求；健康检查返回实际 v2 模型 ID 与 `engine=transformers`。旧文字服务及图片容器保留用于回退。

## 官方来源

- [SDK 0.5.0 发布](https://github.com/strands-labs/strands-decider/releases/tag/v0.5.0)
- [E2B v2 模型卡](https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v2-2611)
- [固定版本 v2 推理流程](https://github.com/strands-labs/strands-decider/blob/v0.5.0/designs/inference-flow.md)
- [固定版本 vLLM 实现与限制](https://github.com/strands-labs/strands-decider/blob/v0.5.0/designs/vllm-inference-flow.md)

模型卡中的 JevBench 87.4、H100 延迟等是官方报告的数据，不是本项目此次的测量结果。本次没有重跑完整 JevBench，也没有重新采集 Jev / GPT 的完整性能对比批次。
