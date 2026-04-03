---
name: 需求自动化开发工作流 (Auto Dev Workflow)
description: 基于多 Agent 协作的全自动需求开发流程总控中心，负责协调需求生成、分析、架构设计、代码实现、代码审查与测试验证。
---

# 需求自动化开发工作流 (总控中心)

本 Skill 是一个**独立的调度系统**, 作为全流程自动化的唯一入口。通过顺序调度 6 个专属子 Skill（Agent）协作完成从业务想法到代码交付的全流程自动化。

**通用性**: 适用于任何编程语言和项目。子 Skill 会自动检测项目语言并自适应相应的代码规范和测试框架。

## 适用场景

- 中小型功能开发
- 单模块功能增强
- Bug 修复与优化
- 配置文件更新

## 不适用场景

- 大型跨服务/跨系统重构
- 需要深度特定业务知识且无任何文档沉淀的核心逻辑变更
- 安全敏感模块（如支付核心、加解密底层）的非标准变更

## 多 Agent 协作架构栈

总控中心负责依次调用以下 6 个独立的子 Skill：
1. **阶段 0: 需求生成子技能 (`auto-dev-requirement-generation`)** - 负责根据零散业务想法生成标准的 `requirement.md`
2. **阶段 1: 需求分析子技能 (`auto-dev-requirement-analysis`)** - 负责将 Markdown 需求转化为结构化字典，预估影响面
3. **阶段 2: 方案设计子技能 (`auto-dev-solution-design`)** - 负责扫描代码架构，产出带文件修改清单的详尽实施计划
4. **阶段 3: 代码实现子技能 (`auto-dev-code-implementation`)** - 负责无情地按照实施计划编写和修改代码
5. **阶段 4: 代码审查子技能 (`auto-dev-code-review`)** - 负责白盒代码扫描，指出坏味道、性能瓶颈与安全漏洞
6. **阶段 5: 测试验证子技能 (`auto-dev-test-verification`)** - 负责生成用例、编写单元测试并执行沙盒验证

## 工作模式

- **全自动模式**: 所有阶段顺次自动执行, 无需人工干预（适合极小需求或高容错场景）
- **半自动模式 (默认)**: 关键节点（如需求确认、设计确认、Code Review）需要人工确认方可进入下一步

## 使用方法

### 启动工作流

在项目根目录,告诉 AI 助手:

```text
请使用 需求自动化开发工作流 (Auto Dev Workflow) Skill
当前业务目标为: [简要描述你想做的功能或给出一个已有的需求文档路径]
工作模式: [半自动(默认)/全自动]
```

### 总控调度逻辑

当 AI 助手接受到上述指令后，**必须**严格遵循以下顺序推进：

1. **环境初始化**: 
   - 建立 `.agent/workspace/<task-id>/` 工作区
   - 创建 `status.json` 并设定任务总状态与阶段空壳

2. **触发 - 阶段 0**:
   - 若用户**未提供**完整需求文档（只给了简短描述）：调用 `auto-dev-requirement-generation` 子技能生成 `requirement.md`。
   - 若用户**已提供**需求文档：跳过阶段 0。

3. **触发 - 阶段 1**:
   - 调用 `auto-dev-requirement-analysis` 子技能。
   - 输入: 需求文档
   - 输出: `output/requirement_analysis.json`
   - *【半自动检查点】*: 暂停，等待人类审核确认分析无误。

4. **触发 - 阶段 2**:
   - 调用 `auto-dev-solution-design` 子技能。
   - 输入: `requirement_analysis.json`
   - 输出: `output/implementation_plan.md`
   - *【半自动检查点】*: 暂停，等待人类审核架构方案与变更清单。

5. **触发 - 阶段 3**:
   - 调用 `auto-dev-code-implementation` 子技能。
   - 输入: `implementation_plan.md`
   - 输出: 修改后的源代码文件 & `output/code_changes.json`

6. **触发 - 阶段 4**:
   - 调用 `auto-dev-code-review` 子技能。
   - 输入: `code_changes.json` & 生成的代码
   - 输出: `output/code_review_report.md` & `output/code_design_doc.md`
   - *【半自动检查点】*: 暂停，等待人类审核代码质量与设计文档。此时人类可提出重构要求。

7. **触发 - 阶段 5**:
   - 调用 `auto-dev-test-verification` 子技能。
   - 输入: `implementation_plan.md` & `code_changes.json`
   - 输出: 测试用例代码 & `output/test_report.md`
   - *【错误处理】*: 若测试失败且重试机制未耗尽，总控中心需打回阶段 3 重新实现逻辑。

8. **归档与总结**:
   - 所有子技能完成后，总控中心汇总各步骤产物，生成最终的 `output/final_summary.md` 报告，交付用户。

## 状态管理与恢复机制

在项目根目录维护进度状态以防意外中断：

`.agent/workspace/<task-id>/status.json` 示例：
```json
{
  "task_id": "auto-dev-2026xxxx-xxx",
  "mode": "semi-auto",
  "global_status": "in_progress",
  "current_stage": "solution_design",
  "stages": {
    "requirement_generation": { "status": "completed", "output": "input/requirement.md" },
    "requirement_analysis": { "status": "completed", "output": "output/requirement_analysis.json" },
    "solution_design": { "status": "in_progress", "output": null },
    "code_implementation": { "status": "pending", "output": null },
    "code_review": { "status": "pending", "output": null },
    "test_verification": { "status": "pending", "output": null }
  }
}
```

任何中断后，重新调用本 Skill 时，系统应读取 `status.json` 并从当前处于 `in_progress` 或首个 `pending` 的环节无缝恢复。

## 最佳实践与注意事项

1. **强拆分原则**: 总控中心**绝对不**负责生成代码、审查代码或制定计划。一切重活必须通过转交并读取响应的子 Skill 提示词来完成。
2. **容错重试**: 各阶段若出现解析失败或测试红条，由总控中心控制回退步数（默认最多回退代码实现阶段 3 次）。
3. **日志留存**: 强烈建议在每切换一个子 Skill 时，将子技能产生的控制台输出沉淀在 `logs/` 文件夹对应的阶段文件内，保证开发流程的完全可被追溯。
