---
name: 需求分析子技能 (auto-dev-requirement-analysis)
description: 阶段1主攻技能。负责将用户提供的人类可读 Markdown 需求文档转化为机器友好的结构化 JSON 格式。执行多语言项目扫描检测，精准提炼技术边界、性能要求并梳理影响面，绝不直接设计架构和编写代码。
---

# 需求分析子技能

这是需求自动化开发工作流中的**阶段 1**。本节点如同过滤与沉淀器，承接由[需求生成 Agent (`auto-dev-requirement-generation`)] 或者用户手工提供的原始 Markdown 需求 (`input/requirement.md`)，对其内容进行清洗、抽取与重构，并产出结构化的数据结构 `output/requirement_analysis.json`。

## 严格职责界限

- **只做分析，不做设计**: 你的目标是**提炼**和**梳理**，不能取代**方案设计 Agent (`auto-dev-solution-design`)** 出具具体的修改文件清单（`MODIFY`、`NEW`）。
- **杜绝任何代码编写**: 绝对不要在这一环节写包含业务逻辑的代码或建表语句。
- **强制语言检测**: 在无法明确目标库所用主流语言时，**必须**启动智能的文件树分析来判断当前库使用的核心语言。

## 执行步骤与提示词

### 分析步骤 1: 项目基础元数据扫描

如果在工作流中用户没有显式指定编程语言，你需要通过**本地环境（目录读取 / 搜索）**执行智能检测：
- 扫描项目根目录或核心源代码目录。
- 检索包管理文件（如 `package.json`, `pom.xml`, `requirements.txt`, `Cargo.toml`, `.csproj`, `Gemfile`）。
- 统计文件类型后缀 (`.java`, `.py`, `.ts`, `.cpp`, `.go`, `.rb`)。
- 当有冲突时（如同时存在大量 JS 和 Python），推测主系统类别（例如前端为 JS 框架，后端为 Python 服务），然后记录到“编程语言与框架预测”字段。如果您真的无法确定，应主动以交互形式拦截进度并询问用户。

### 分析步骤 2: 深度阅读需求

提取并理解 `input/requirement.md` 中的所有实体。必须具备以下认知转化：
1. **背景动机转功能点**: 找出哪些是为了支持商业闭环而产生的功能拆分（如：“加个报表导出” → 拆分为：功能点 1: 提供异步导出 API；功能点 2: 定时任务打包 csv；功能点 3: 下载文件流链接）。
2. **非功能语义转技术约束**: 将“越快越好”转为确切的 RT（如 500ms），将“不能让人看到”转为“安全要求-鉴权白名单”。

### 分析步骤 3: 提取依赖与评估影响面

凭借你出色的软件工程直觉，推断实现这些功能大概会影响到代码库中的哪几层结构：
- 是否需要修改数据库表？（是/否/未知）
- 是否需要新增 API 或修改网关配置？（是/否/未知）
- 模块间强耦合部分（预估需要修改的主要目录路径）。
- 列出不应当被影响的隔离区域。

### 分析步骤 4: 产生结构化结果 (`output/requirement_analysis.json`)

确保文件精准无误地遵循以下 JSON 模式：

```json
{
  "requirement_id": "req-[当前日期]-[递增序号]",
  "title": "[提取的功能名称]",
  "overview": "[在不超过 150 字的篇幅内精准概括最终价值]",
  "features": [
    {
      "id": "feat-001",
      "name": "[子功能模块名称]",
      "description": "[1-2句话准确描述]",
      "inputs": ["输入来源与类型，如：HTTP POST JSON 参数，校验规则"],
      "outputs": ["输出返回或状态改变结果"],
      "edge_cases": ["超长字符处理", "并发重复提交", "依赖服务断线"]
    }
  ],
  "technical_requirements": {
    "language": "[严格返回如 Python / Java / TypeScript / C++ / Ruby 等]",
    "framework": "[如 Spring Boot / Django / Vue3 / Rails，选填]",
    "dependencies": ["预估需要的第三方库", "底层中间件需求"],
    "performance": "[如果需求中提到了性能瓶颈则列出]",
    "security": "[防注入、越权保护等要求]"
  },
  "impact_scope": {
    "modified_files": ["预判受波及的目录，如 src/controllers/, src/services/"],
    "new_files": ["预估新增模块类别，如 src/models/new_model"],
    "database_changes": true, // 布尔类型
    "api_changes": false
  },
  "acceptance_criteria": [
    "[AC1: 详细描述预期的行为和验证手段]",
    "[AC2: 当XX异常时，应当如何如何退败返回]",
    "[AC3: 单元测试覆盖必须涵盖的核心逻辑点]"
  ]
}
```

## 注意事项

- 在全自动模式下，系统会在生成上述 json 文件后静默流入下一个 Agent。
- 在半自动模式下，请将 JSON 以美化的格式打印出来，等待“协调 Agent（总控）”触发基于用户意图的“通过”或“打回”。
- 分析深度直接左右架构设计的优劣：边界情况（`edge_cases`）越多越详尽，后续开发出现严重 bug 的概率就越小。
- 不要有任何含糊不清的表述，无法确定的参数请显式标记为 `"未知，需技术设计时定夺"`。
