# Hi, I'm Gregory Jing 👋

AI 应用开发工程师，专注于 **LLM Application Engineering**。关注如何将非结构化数据转化为可信知识，并构建能够可靠检索、执行与持续验证的大模型应用。

我目前主要关注三个方向：

- **Knowledge & Data Engineering** —— 面向大模型应用的数据与知识工程，包括异构文档解析、结构化抽取、领域术语体系、实体关联、数据质量与来源追溯。
- **LLM Application & Agent Engineering** —— 大模型应用架构与 Agent 工程，包括 RAG、混合检索、证据约束问答、多轮会话、任务规划、工作流编排与可靠执行。
- **LLM Quality & Reliability Engineering** —— 大模型应用的质量评估与工程可靠性，包括 Benchmark、验收标准、基线管理、回归测试、异常恢复、置信度分流与持续验证。

我关注的不只是让模型完成任务，而是从应用工程的完整链路出发，解决数据如何进入系统、知识如何组织和使用、任务如何可靠执行，以及结果如何被验证和持续改进。

通过独立项目探索这些问题，覆盖从**数据接入与知识构建，到检索问答、Agent 执行和质量评估**的关键环节。

其中，中医文献智能应用是我在领域知识工程方向的一次实践。中医是具体的应用领域，而术语标准化、实体关联、知识追溯、证据约束检索与可信问答，则是能够迁移到医疗、法律、金融及企业知识管理等其他垂直领域的工程问题。

---

## 🚀 Projects

### [tcm-literature-agent](https://github.com/gregoryjing/tcm-literature-agent)

**An evidence-grounded knowledge retrieval and conversational QA system for Traditional Chinese Medicine literature.**

面向中医文献的结构化知识检索与对话问答系统，将多格式文献转化为可检索、可追溯、可约束校验的结构化知识，并通过检索优先的方式回答用户问题。

- **Document Ingestion**：支持 PDF / DOCX / TXT 等多格式文档接入、解析与版本化管理。
- **Structured Knowledge Extraction**：建立方剂、外治技术、病证方案、医案等结构化记录模型。
- **Domain Terminology Engineering**：9 个术语域、1,793 条术语，支持规范词、别名、口语映射与同形词处理。
- **Entity Linking**：将领域实体关联到统一术语 ID，建立标准化知识关联。
- **Hybrid Retrieval**：融合名称直查、术语匹配、类目召回、范围过滤与可选语义召回。
- **Conversational State Management**：支持缺槽追问、否定处理、查询纠正与多轮会话联动。
- **Evidence-grounded Answering**：基于结构化记录组装事实，保留字段级原文依据；缺失信息明确标记，不依赖模型常识补全。
- **Evaluation & Regression Gates**：闭卷检索评测、不变量检查、变异测试与回归门禁。

> **Focus:** Domain Knowledge Engineering · Data Provenance · Hybrid Retrieval · Grounded QA · Conversational State · Evaluation

---

### [docflow-ai](https://github.com/gregoryjing/docflow-ai)

**An enterprise document intelligence platform: from heterogeneous files to validated and traceable structured data.**

面向企业异构文档的数据处理平台，将散落在 Excel / CSV / PDF / Word / 扫描件中的非结构化数据，转化为可校验、可追溯、可流转的结构化数据。

- **Multi-stage OCR Pipeline**：RapidOCR → 本地 VL 模型，基于置信度进行分级处理与模型路由。
- **Intelligent Field Mapping**：三级字段映射策略（同义词词典 → 模糊匹配 → LLM 兜底）。
- **Data Quality Assurance**：四层质量校验，识别字段缺失、格式异常与数据冲突。
- **Human-in-the-Loop**：基于置信度的人工复核与异常分流机制。
- **Configurable Workflow**：TOML 驱动的 Pipeline 配置，支持步骤级断点续跑。
- **Knowledge Retrieval**：在处理结果上构建 RAG 检索与引用问答能力。
- **132 项自动化测试**覆盖核心处理链路。

> **Focus:** Document Intelligence · Data Quality · OCR Pipeline · Human-in-the-Loop · RAG · Workflow Automation

---

### [llm-intel-kb](https://github.com/gregoryjing/llm-intel-kb)

**An engineering-oriented RAG knowledge base with retrieval evaluation and regression testing.**

面向实际应用场景的工程化 RAG 知识库，不仅关注能否检索到答案，也关注检索与生成能力能否被量化、验证和持续回归。

- **Hybrid Retrieval**：融合多种检索策略，优化知识召回能力。
- **RAG Pipeline**：模块化检索增强生成流程。
- **Retrieval / Generation Benchmark**：分别评估检索与生成环节。
- **Baseline Management**：记录基线结果，支持不同版本间的效果对比。
- **Regression Testing**：持续检测能力变化与性能退化。
- **146 项单元测试**，ruff + mypy strict 质量门禁。

> **Focus:** RAG Engineering · Hybrid Retrieval · LLM Evaluation · Benchmark · Regression Testing

---

### [AgentFlow](https://github.com/gregoryjing/agentflow)

**A reliable execution engine for multi-step AI agents.**

面向多步骤 Agent 的轻量级工作流执行引擎，关注从任务规划到执行完成的可靠性，探索复杂任务的可控编排、状态管理与异常恢复。

- 四阶段 Agent Pipeline。
- DAG 工作流编排与并行执行。
- 双模型协作的任务规划。
- Checkpoint 状态持久化与断点恢复。
- 异常处理与执行容错。
- **95 项自动化测试**覆盖核心执行链路。

> **Focus:** Agent Runtime · Workflow Orchestration · DAG Execution · Fault Tolerance · Checkpoint Recovery

---

## 🧩 Engineering Approach

These projects explore different but complementary layers of LLM application engineering:

| Engineering Layer | Focus | Project |
|---|---|---|
| Data Ingestion | Document parsing, data validation, structured extraction | docflow-ai |
| Knowledge Engineering | Domain modeling, terminology normalization, entity linking, provenance | tcm-literature-agent |
| Retrieval & Evaluation | Hybrid retrieval, benchmarking, regression testing | llm-intel-kb |
| Agent Execution | Planning, DAG orchestration, state management, fault recovery | AgentFlow |

The common engineering objective is to establish a reliable path from raw data to usable knowledge, and from model-generated results to verifiable application behavior.

---

## 📚 Research

### Research on Decoding EEG Signals Based on Grey Wolf Optimization Algorithm for Multi-Feature Fusion

**Yujing Guo · Pengfei Ma**

Published at **CAICE 2025 — The 4th International Conference on Computer, Artificial Intelligence and Control Engineering**

[**DOI: 10.1145/3727648.3727818**](https://doi.org/10.1145/3727648.3727818)

This work investigates **motor imagery EEG signal decoding** using the BCI Competition IV 2a dataset. A multi-feature fusion framework combines **Discrete Wavelet Transform (DWT)**, **Autoregressive (AR) modeling**, and **Common Spatial Patterns (CSP)**, with **Grey Wolf Optimization (GWO)** for feature selection.

- **Dataset:** BCI Competition IV 2a
- **Methods:** DWT · AR · CSP · GWO
- **Accuracy:** **96.20%**
- **Precision:** **97.71%**
- **Recall:** **94.81%**

> **Focus:** EEG Signal Processing · Feature Fusion · Feature Selection · Machine Learning · Optimization

**Paper:** [ACM Digital Library](https://dl.acm.org/doi/10.1145/3727648.3727818) · [DOI](https://doi.org/10.1145/3727648.3727818)

---

## 🎯 Engineering Focus

Building LLM applications with a focus on **trustworthy data, grounded intelligence, and reliable execution**.

`Knowledge Engineering` · `Document Intelligence` · `Grounded RAG` · `Agent Runtime` · `LLM Evaluation` · `Data Provenance` · `Quality Engineering`

> **Ground the knowledge. Validate the output. Engineer for reliability.**
