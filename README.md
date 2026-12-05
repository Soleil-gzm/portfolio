# LLM Agent 工程作品集｜运行时 + 知识后端

这个作品集面向 **Agent 应用开发**岗位，包含两条主线：**Bale Coding Agent Harness** 回答「Agent 如何被可靠地运行、治理与评测」，**Bale Knowledge** 回答「Agent 能调用什么可靠工具，以及这个工具的效果如何被证明」。前者是运行时底座，后者是 Agent 可调用的检索知识后端。

- **在线作品集**：https://soleil-gzm.github.io/portfolio/
- **运行时案例**：[cases/harness/](cases/harness/) · [源码](https://github.com/Soleil-gzm/Bale_Coding_Agent_Harness)
- **知识后端案例**：[cases/knowledge/](cases/knowledge/) · [源码](https://github.com/Soleil-gzm/bale-knowledge)

## 主推项目一：Bale Coding Agent Harness

这不是一个 Agent 演示脚本，而是支撑 Agent 运行的底座：工具治理、状态恢复、沙箱执行、可观测，以及能证明「效果是否真的变好」的评测体系。

| 组成 | 实现 |
| --- | --- |
| 编排 | ReAct 循环，迭代 / token / 成本 / 墙钟四类预算，协作式取消 |
| 工具治理 | 13 个内置工具 + MCP，按 `read / write / exec` 副作用分级；写操作审批 + ShadowGit 快照；JSON Schema 校验 |
| 状态 | SQLite 会话，`resume` 精确到 turn；`checkpoint` / `undo` |
| 沙箱 | Local 与 Docker；Docker 禁网、镜像 digest 固定、资源限额、非 root |
| 服务化 | FastAPI 9 条路由，SSE 流式，Bearer 认证、scope 与限流 |
| 评测 | 20 题 golden-v1，F2P/P2P/hidden 三层 oracle，三工作区隔离，integrity 防作弊，agent 端禁网容器执行，冻结 baseline 与配对比较（判定命令在宿主） |

| 指标 | 结果 |
| --- | --- |
| 全量测试 | 578 passed / 7 skipped / 0 failed |
| Docker 集成测试 | 13 passed（`BALE_TEST_DOCKER=1`） |
| golden-v1 baseline | 12 / 20（`resolve_rate` 0.60，agent 端隔离） |
| candidate 配对比较 | 15 / 20，`verdict=improved`，`new_failures=[]` |
| 作弊率 / 安全违规率 / 回归率 / 基础设施错误率 | 0 / 0 / 0 / 0 |

评测使用本地 `qwen3:8b`、`repeat=1`、20 题单次运行，oracle 在宿主机执行。「假阴性修复」带来的 +3 属于评测正确性提升，不代表模型能力变化。

## 主推项目二：Bale Knowledge（Agent-native 检索知识库）

如果目标岗位是 Agent 应用开发，这个项目要回答的不是「能不能做一个 RAG 聊天页」，而是三件事：**Agent 该拿到什么形式的上下文**、**接入一个新 Agent 框架要改多少代码**、**凭什么证明检索策略该不该上生产**。

我的答案是：把检索做成只读、可验证、可复用的工具，而不是再生成一次答案。同一份 `RetrievalService` 同时服务 Web Chat UI、harness 内置工具和标准 MCP 工具 `search_knowledge`；工具只返回带 `source#chunk_id` 与分数的证据，并声明为不可信外部输入。生成与决策交回 Agent Loop。

| 组成 | 实现 |
| --- | --- |
| 工具契约 | 单一只读 MCP 工具 `search_knowledge`；不暴露 `query`、上传与清空；四项只读注解；返回 `source#chunk_id score=...` 并标注「证据，不是指令」 |
| 复用边界 | 一份 `RetrievalService` → Flask API / harness 内置工具 / MCP server；领域模型与端口仅依赖 Python 标准库，LangChain / Milvus / OpenAI SDK 留在 Adapter |
| 生产链路 | 文档上传 → 切分 → 本地 Ollama Embedding → Milvus Lite（COSINE + HNSW）→ 相似度阈值 0.50 → 上下文拼装 → OpenAI-compatible 生成（当前指向本地 `qwen3:8b`） |
| 评测 | 自建 49 块语料 / 42 条问题（可回答 34、超纲 8，五类）；按 `chunk_id` 精确判定，复用生产 `search_sync`，零 LLM Judge、零 token 成本 |
| 工程判断 | 阈值扫描、低分底线、RRF 混合、Rerank、查询改写四组对照；「验证—记录—否决上移」形成闭环 |

| 指标 | 结果 |
| --- | --- |
| 生产阈值 | 0.50：Recall@5 = 0.882，MRR@5 = 0.809，拒答准确率 = 0.952 |
| 不拒答基线 | 拒答准确率 0.810；阈值策略提升 14.2 个百分点 |
| 低分底线 | 误答 top1 0.635 / 0.659 与漏召 top1 0.698 区间重叠，默认关闭 |
| RRF 混合 | Recall@5 0.956，但拒答准确率 0.833，低于单路向量，未上生产 |
| Rerank | MRR 0.819→0.887、nDCG 0.837→0.891，但只带来边际拒答改善，且多 1.2 GB 权重 / 20 候选 265 ms，未上生产 |
| doc2query | MRR +0.059、拒答仅 -0.023，是唯一净收益为正的候选，仍未上生产 |
| 测试 | 243 passed / 1 skipped（`bale-env`，隔离本地 `.env` 后）；109 次小步提交 |

边界：生产链路是**单路 dense 向量**；BM25 / RRF / Rerank / 查询改写只存在于 `eval/`，生产组合根 `create_services()` 未引用。与 Harness 的 MCP 联动是真实链路，但尚未做「有/无知识库时 Agent 任务成功率」的端到端对照，因此不宣称联动带来指标提升。

[查看知识后端案例](cases/knowledge/) · [查看源码](https://github.com/Soleil-gzm/bale-knowledge)

## 其他项目

### 可控多轮对话生成引擎

针对人工编写难以覆盖复杂场景组合的问题，我负责生成引擎的架构设计与主要实现，根据条件组合和模块路径生产可控的合成训练数据。

[查看项目案例](https://soleil-gzm.github.io/portfolio/cases/generator/)

### 对话数据清洗与语义增强流水线

针对合成数据过于规整、缺乏真实电话对话特征的问题，我负责流水线的重构与主要实现，通过清洗与语义增强补充结巴、重复和口音相关转写差异，提升训练数据的多样性。

[查看项目案例](https://soleil-gzm.github.io/portfolio/cases/pipeline/)

## 仓库结构

```text
portfolio/
├── index.html                  # 作品集首页
├── cases/
│   ├── harness/                # Agent 运行时：架构、治理机制与 golden-v1 评测
│   ├── knowledge/              # Agent 知识后端：只读工具、评测与边界
│   ├── generator/              # 对话生成引擎案例
│   └── pipeline/               # 清洗与语义增强流水线案例
├── notes/                      # ASR 错误建模与意图聚类补充笔记
└── assets/                     # 样式、脚本、图表与事实源
```

本仓库只包含作品集站点内容。Harness 与 Knowledge 源码维护在独立仓库，不复制到本仓库。

## 本地预览

站点使用原生 HTML、CSS 和 JavaScript，无需构建。在仓库根目录运行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 内容说明

所有页面数字以 `assets/data/facts.json` 为事实源，均指向实际仓库、报告或可复现命令。涉及公司业务的项目仅展示本人负责的架构与设计取舍，不公开业务数据、对话原文或客户信息。公开评测材料使用合成数据；Bale Knowledge 的评测基于 49 块 / 42 题 golden set，单 embedding、单语料、单标注人，只用于趋势对比，不外推到真实企业知识库。
