# LDC — Local Data Center

LDC 是一个个人本地数据中心（personal local data center / home AI infrastructure）架构：将大模型推理、知识吸收与日常信息处理尽量放在本地运行，隐私优先，数据不出本地。

## 理念

- **隐私优先**：个人数据默认只在本地处理与存储，不上传到云端。
- **本地推理**：以 Apple Silicon 大内存机器为核心，运行本地大模型，兼顾速度、功耗与内存容量。
- **可看守**：自动化任务持续值守，异常时提醒，而不是事后补救。

## 架构

```mermaid
flowchart TD
    Sources[邮件 / 文档 / 网页 / 行情数据] --> Ingest[吸收层 Ingestion]
    Ingest --> KB[(本地知识库)]
    KB --> RAG[检索增强 RAG]
    LLM[本地大模型推理<br/>Apple Silicon 大内存] --> RAG
    RAG --> Assistant[本地助手]
    Ingest --> MailDoc[邮件与文档处理]
    Ingest --> Stocks[股票数据分析]
    MailDoc --> Assistant
    Stocks --> Assistant
    Watchdog[自动化看守 Watchdog] --> Ingest
    Watchdog --> LLM
    Watchdog --> Assistant
```

## 模块清单

| 模块 | 职责 |
| --- | --- |
| 本地大模型推理 | 在本地运行大模型，提供 OpenAI 兼容接口 |
| 知识库吸收 | 抓取、清洗、切分并索引文档与笔记 |
| 邮件与文档处理 | 分类、摘要、提取待办与关键信息 |
| 股票数据分析 | 行情采集、指标计算与复盘分析 |
| 自动化看守 | 定时任务、健康检查、异常提醒与自动恢复 |

## 说明

本仓库记录架构设计与模块说明，不包含个人数据。所有处理默认在本地完成。
