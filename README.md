StreamDQ 是一个面向流式数据环境的实时数据质量与数据观测平台，用于在异构关系型数据库之间进行数据一致性校验与异常检测。

系统基于 Change Data Capture（CDC）技术，通过 Kafka 进行事件流转，使用 Apache Flink 进行流式规则计算，并将结果写入 ClickHouse 进行分析与可视化。

StreamDQ 支持用户定义多种数据质量规则，包括字段级约束、行级校验、跨表关联规则以及序列一致性规则，并在数据流动过程中实时执行。

## 核心能力

- 支持 MySQL / PostgreSQL / Oracle 等多种数据库的 CDC 数据接入
- 基于 Apache Flink 的实时流式规则计算引擎
- 使用 Broadcast State 实现规则动态热更新
- 支持字段级、行级、跨表及序列类数据质量规则
- 基于 Kafka 的高吞吐事件流架构
- 使用 ClickHouse 存储异常数据并支持分析查询
- 可扩展的规则引擎设计，支持 DSL 与 UI 扩展

## 系统架构

数据库系统 → CDC（Debezium）→ Kafka → Flink 流处理 → 规则引擎 → ClickHouse

## 模块划分

- streamdq-engine：基于 Flink 的核心流式计算引擎
- streamdq-control-plane：规则管理与 API 服务
- streamdq-ui：规则配置与监控可视化界面
- streamdq-dsl：规则表达语言与解析器
- streamdq-common：公共模型与工具库

## 应用场景

- 实时数据质量监控
- 跨系统数据一致性校验
- 数据治理与观测
- ETL / ELT 异常检测
- 企业级数据可观测性平台

## 技术栈

- Java 25（IO层使用虚拟线程）
- Apache Flink
- Kafka
- ClickHouse
- Go（控制面服务）
- React（前端）
