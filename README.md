# 郭梓萌 · 大模型应用开发作品集

面向 **大模型应用开发工程师** 岗位。核心内容：Coding Agent 运行时（工具治理、断点恢复、沙箱隔离、可复现评测）与企业知识库问答（向量检索、引用、拒答、MCP 工具化），以及工作中交付的数据生产系统。

- **在线作品集**：https://soleil-gzm.github.io/portfolio/
- **Coding Agent 案例**：[cases/harness/](cases/harness/) · [源码](https://github.com/Soleil-gzm/Bale_Coding_Agent_Harness)
- **知识库问答案例**：[cases/knowledge/](cases/knowledge/) · [源码](https://github.com/Soleil-gzm/bale-knowledge)

## 两个主推项目

### Bale Coding Agent Harness

输入 Issue 后自动完成定位、修复、验证的闭环：工具按副作用分级治理、ShadowGit 快照回滚、SQLite 断点续跑、Docker 禁网沙箱；配套 20 题 golden-v1 配对评测流水线，578 项测试通过。

### Bale Knowledge（企业知识库问答）

上传 PDF/Word/Excel 自动向量化入库，提问时先检索私有知识再生成带引用的答案；相似度阈值过滤 + 拒答机制，检索不到不硬编。同一套 RetrievalService 复用至 Web 问答、Agent 内置工具、MCP search_knowledge 三端，与 Coding Agent 真实联动。

## 工作中交付的大模型工程系统

以下两个项目是我在公司独立设计并交付的系统（涉及业务，仅展示架构与设计取舍），是上述两个应用的数据上游。

- [可控多轮对话生成引擎](cases/generator/)：配置驱动的批量对话数据生成，单次批量任务 20 万条起稳定运行。
- [对话数据清洗与语义增强流水线](cases/pipeline/)：5 步清洗 + 8 类语义增强器，以插件方式接入 Agent。

## 仓库结构

```text
portfolio/
├── index.html                  # 作品集首页（定位 + 关于我 + 能力链路 + 项目卡）
├── cases/
│   ├── harness/                # Coding Agent：演示视频、架构与评测
│   ├── knowledge/               # 知识库问答：界面、检索设计与评测
│   ├── generator/              # 对话生成引擎（私有，仅架构）
│   └── pipeline/               # 清洗与语义增强流水线（私有，仅架构）
├── notes/                      # ASR 错误建模与意图聚类补充笔记（仅页脚入口）
└── assets/                     # 样式、脚本、图表与事实源
```

## 本地预览

站点使用原生 HTML、CSS 和 JavaScript，无需构建。在仓库根目录运行：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 内容说明

所有页面数字以 `assets/data/facts.json` 为事实源，均指向实际仓库、报告或可复现命令。涉及公司业务的项目仅展示本人负责的架构与设计取舍，不公开业务数据、对话原文或客户信息。
