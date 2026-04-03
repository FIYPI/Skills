# 需求自动化开发工作流 - 流程图

本文档使用 Mermaid 图表展示需求自动化开发工作流的完整流程。

## 整体流程图

```mermaid
graph TD
    Start([用户提供需求文档]) --> Init[协调 Agent 初始化]
    Init --> CreateWorkspace[创建工作空间]
    CreateWorkspace --> Stage1[阶段 1: 需求分析]
    
    Stage1 --> ReqAnalysis[需求分析 Agent 解析需求]
    ReqAnalysis --> ReqOutput[生成需求分析报告]
    ReqOutput --> Check1{半自动模式?}
    Check1 -->|是| UserReview1[用户审核需求分析]
    Check1 -->|否| Stage2
    UserReview1 -->|通过| Stage2[阶段 2: 方案设计]
    UserReview1 -->|不通过| ReqAnalysis
    
    Stage2 --> SolDesign[方案设计 Agent 设计方案]
    SolDesign --> SolOutput[生成实施计划]
    SolOutput --> Check2{半自动模式?}
    Check2 -->|是| UserReview2[用户审核实施计划]
    Check2 -->|否| Stage3
    UserReview2 -->|通过| Stage3[阶段 3: 代码实现]
    UserReview2 -->|不通过| SolDesign
    
    Stage3 --> CodeImpl[代码实现 Agent 编写代码]
    CodeImpl --> CodeOutput[生成代码变更]
    CodeOutput --> Stage4[阶段 4: 代码审查]
    
    Stage4 --> CodeReview[代码审查 Agent 审查代码]
    CodeReview --> ReviewOutput[生成审查报告和设计文档]
    ReviewOutput --> Check3{半自动模式?}
    Check3 -->|是| UserReview3[用户审核代码审查]
    Check3 -->|否| Stage5
    UserReview3 -->|通过| Stage5[阶段 5: 测试验证]
    UserReview3 -->|不通过| CodeImpl
    
    Stage5 --> TestGen[测试验证 Agent 生成测试]
    TestGen --> TestExec[执行测试]
    TestExec --> TestCheck{测试通过?}
    TestCheck -->|是| Stage6[阶段 6: 总结报告]
    TestCheck -->|否| RetryCheck{重试次数 < 3?}
    RetryCheck -->|是| CodeImpl
    RetryCheck -->|否| ManualIntervention[请求人工介入]
    
    Stage6 --> Summary[协调 Agent 生成总结]
    Summary --> End([完成,交付给用户])
    
    ManualIntervention --> End
```

## 详细阶段流程

### 阶段 1: 需求分析

```mermaid
graph LR
    A[读取需求文档] --> B[解析文档结构]
    B --> C[提取功能点]
    C --> D[提取技术要求]
    D --> E[识别影响范围]
    E --> F[生成需求分析报告]
    F --> G{格式验证}
    G -->|通过| H[输出 JSON 文件]
    G -->|失败| I[记录错误]
    I --> J[提示用户修正]
```

### 阶段 2: 方案设计

```mermaid
graph LR
    A[读取需求分析] --> B[扫描代码库]
    B --> C[分析现有结构]
    C --> D[设计技术方案]
    D --> E[识别变更文件]
    E --> F[评估风险]
    F --> G[生成实施计划]
    G --> H[输出 Markdown 文件]
```

### 阶段 3: 代码实现

```mermaid
graph LR
    A[读取实施计划] --> B[按计划实现代码]
    B --> C[遵循代码规范]
    C --> D[添加注释]
    D --> E[处理依赖]
    E --> F[生成变更记录]
    F --> G[输出 JSON 和源文件]
```

### 阶段 4: 代码审查

```mermaid
graph TD
    A[读取代码变更] --> B[代码质量检查]
    A --> C[代码规范检查]
    A --> D[性能分析]
    A --> E[安全审查]
    
    B --> F[生成质量报告]
    C --> F
    D --> G[生成性能分析]
    E --> H[生成安全报告]
    
    F --> I[生成代码设计文档]
    G --> I
    H --> I
    
    I --> J[输出审查报告]
    I --> K[输出设计文档]
```

### 阶段 5: 测试验证

```mermaid
graph TD
    A[读取实施计划和代码变更] --> B[生成测试用例]
    B --> C[编写单元测试]
    C --> D[执行单元测试]
    D --> E[执行集成测试]
    E --> F[代码质量检查]
    F --> G[验证验收标准]
    G --> H{全部通过?}
    H -->|是| I[生成测试报告]
    H -->|否| J[记录失败原因]
    J --> K[返回修复]
    I --> L[输出测试文件和报告]
```

### 阶段 6: 总结报告

```mermaid
graph LR
    A[收集各阶段输出] --> B[整合信息]
    B --> C[列出变更文件]
    C --> D[记录测试结果]
    D --> E[生成最终总结]
    E --> F[输出总结文档]
```

## Agent 协作关系图

```mermaid
graph TD
    Coordinator[协调 Agent] -->|调度| ReqAnalyst[需求分析 Agent]
    Coordinator -->|调度| SolDesigner[方案设计 Agent]
    Coordinator -->|调度| CodeImpl[代码实现 Agent]
    Coordinator -->|调度| CodeReviewer[代码审查 Agent]
    Coordinator -->|调度| TestVerifier[测试验证 Agent]
    
    ReqAnalyst -->|输出| ReqAnalysis[需求分析报告]
    SolDesigner -->|读取| ReqAnalysis
    SolDesigner -->|输出| ImplPlan[实施计划]
    CodeImpl -->|读取| ImplPlan
    CodeImpl -->|输出| CodeChanges[代码变更]
    CodeReviewer -->|读取| CodeChanges
    CodeReviewer -->|读取| ImplPlan
    CodeReviewer -->|输出| ReviewReport[审查报告]
    CodeReviewer -->|输出| DesignDoc[设计文档]
    TestVerifier -->|读取| ImplPlan
    TestVerifier -->|读取| CodeChanges
    TestVerifier -->|输出| TestReport[测试报告]
    
    Coordinator -->|收集| ReqAnalysis
    Coordinator -->|收集| ImplPlan
    Coordinator -->|收集| CodeChanges
    Coordinator -->|收集| ReviewReport
    Coordinator -->|收集| DesignDoc
    Coordinator -->|收集| TestReport
    Coordinator -->|生成| FinalSummary[最终总结]
```

## 数据流图

```mermaid
graph LR
    Input[需求文档] --> ReqAnalysis[需求分析报告]
    ReqAnalysis --> ImplPlan[实施计划]
    ImplPlan --> CodeChanges[代码变更]
    CodeChanges --> ReviewReport[审查报告]
    CodeChanges --> DesignDoc[设计文档]
    ImplPlan --> TestCases[测试用例]
    CodeChanges --> TestCode[测试代码]
    TestCases --> TestReport[测试报告]
    TestCode --> TestReport
    
    ReqAnalysis --> Summary[最终总结]
    ImplPlan --> Summary
    CodeChanges --> Summary
    ReviewReport --> Summary
    DesignDoc --> Summary
    TestReport --> Summary
    
    Summary --> Output[交付产物]
```

## 错误处理流程

```mermaid
graph TD
    Error[检测到错误] --> Type{错误类型}
    
    Type -->|需求格式错误| Format[提示格式问题]
    Format --> Suggest[提供模板参考]
    Suggest --> UserFix[用户修正]
    
    Type -->|代码实现失败| CodeError[记录错误日志]
    CodeError --> Analyze[分析错误原因]
    Analyze --> AutoFix[尝试自动修复]
    AutoFix --> Retry{重试次数 < 3?}
    Retry -->|是| Implement[重新实现]
    Retry -->|否| Manual[请求人工介入]
    
    Type -->|测试失败| TestError[分析失败原因]
    TestError --> BackToCode[返回代码实现]
    BackToCode --> Retry
    
    Type -->|Agent 异常| AgentError[记录异常]
    AgentError --> Restart[尝试重启 Agent]
    Restart --> Success{成功?}
    Success -->|是| Continue[继续执行]
    Success -->|否| Manual
```

## 状态转换图

```mermaid
stateDiagram-v2
    [*] --> Pending: 创建任务
    Pending --> RequirementAnalysis: 开始分析
    RequirementAnalysis --> WaitingReview1: 半自动模式
    RequirementAnalysis --> SolutionDesign: 全自动模式
    WaitingReview1 --> SolutionDesign: 审核通过
    WaitingReview1 --> RequirementAnalysis: 审核不通过
    
    SolutionDesign --> WaitingReview2: 半自动模式
    SolutionDesign --> CodeImplementation: 全自动模式
    WaitingReview2 --> CodeImplementation: 审核通过
    WaitingReview2 --> SolutionDesign: 审核不通过
    
    CodeImplementation --> CodeReview: 完成实现
    CodeReview --> WaitingReview3: 半自动模式
    CodeReview --> TestVerification: 全自动模式
    WaitingReview3 --> TestVerification: 审核通过
    WaitingReview3 --> CodeImplementation: 审核不通过
    
    TestVerification --> FinalSummary: 测试通过
    TestVerification --> CodeImplementation: 测试失败且重试次数 < 3
    TestVerification --> Failed: 测试失败且重试次数 >= 3
    
    FinalSummary --> Completed: 生成总结
    Completed --> [*]
    Failed --> [*]
```
