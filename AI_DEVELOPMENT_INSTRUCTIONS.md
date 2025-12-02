# AI 开发任务指令 - 完成剩余场景文档

## 🎯 任务目标

完成 Prompt Optimizer 技能的剩余5个场景文档,确保与已完成的场景1和场景3保持一致的质量和结构。

---

## 📋 任务清单

### 需要完成的场景

- [ ] **scene-2-creative.md** - 创意/风格化内容生成
- [ ] **scene-4-multi-step.md** - 多步骤/链式任务  
- [ ] **scene-5-research.md** - 研究和信息收集
- [ ] **scene-6-tool-use.md** - 工具使用/代理任务
- [ ] **scene-7-format-control.md** - 输出格式控制

---

## 📖 参考资料

### 必读文档(仓库中)

1. **SKILL.md** - 理解整体架构和工作流程
2. **scene-detection-rules.md** - 理解场景识别逻辑
3. **claude-4.5-specifics.md** - 理解Claude 4.5特性
4. **scene-1-simple-text.md** - 参考文档结构和风格(标杆)
5. **scene-3-reasoning.md** - 参考文档结构和风格(标杆)

### 官方文档来源

**主要参考**: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-4-best-practices

**关键章节**:
- 场景2相关: "Be explicit with your instructions", "Communication style", "Match your prompt style to the desired output"
- 场景4相关: "Chain complex prompts", "Long-horizon reasoning", "Multi-context window workflows", "State management"
- 场景5相关: "Research and information gathering", "Subagent orchestration"
- 场景6相关: "Tool usage patterns", "Default to action", "Parallel tool calling", "Tool usage and triggering"
- 场景7相关: "Control the format of responses", "Avoid excessive markdown", "Tell Claude what to do instead of what not to do"

---

## 📐 文档结构规范

### 必须包含的章节(严格遵循)

每个场景文档必须包含以下章节,顺序和格式参照scene-1和scene-3:

```markdown
# 场景X: [场景名称]

本场景适用于[适用范围描述]。

## 核心技术

### 1. [技术名称1]
**原则**: [核心原则]
**反模式** ❌: [错误示例]
**最佳实践** ✅: [正确示例]

### 2. [技术名称2]
...

## Prompt 模板结构

### 基础模板
```xml
[模板代码]
```

### 增强模板(含XX)
```xml
[增强模板代码]
```

## 常见子任务及最佳实践

### [子任务类型1]
**关键要素**: [列举]
**示例 Prompt**: [完整示例]

### [子任务类型2]
...

## Claude 4.5 特别注意事项

### 1. [特性1]
[说明]

### 2. [特性2]
...

## 常见陷阱

### 陷阱1: [陷阱名称]
❌ [错误做法]
✅ [正确做法]

## 质量检查清单

生成prompt前确认:
- [ ] [检查项1]
- [ ] [检查项2]
...

## 完整示例

### 示例1: [场景名称]
```xml
[完整的示例prompt]
```

### 示例2: [场景名称]
...
```

---

## 🎨 内容要求

### 风格和语气
- **简洁专业**: 避免冗余,直击要点
- **实用导向**: 每个技术都附带具体示例
- **结构清晰**: 使用标题、列表、代码块组织内容
- **中文为主**: 技术术语可保留英文,关键概念提供中英对照

### 质量标准

1. **准确性**: 100%基于官方文档,不添加未验证的内容
2. **完整性**: 参考scene-1(500+行)和scene-3(450+行)的详细程度
3. **一致性**: 与已有文档保持统一的格式和术语
4. **实用性**: 每个模板和示例都可以直接使用

### 代码块格式

所有Prompt模板使用XML格式:
```xml
<tag>
[内容]
</tag>
```

对比示例使用:
```
❌ 不佳: [错误示例]
✅ 更好: [正确示例]
```

---

## 📝 各场景的特定要求

### 场景2: 创意/风格化内容生成

**核心技术**(必须包含):
1. Role Prompting (角色设定)
2. Style Examples (风格示例)
3. Audience Definition (受众定义)
4. Context & Motivation (上下文和动机)

**必须涵盖的子任务**:
- 创意写作(故事、文章)
- 营销文案
- 专业文档(报告、邮件)
- 不同语气(正式、轻松、专业、友好)

**Claude 4.5特性**:
- 会匹配prompt的语气风格
- 示例必须风格完全一致
- 如需"超越基本"的创意,要明确说

**关键陷阱**:
- 示例风格不一致
- 没有明确受众
- 角色设定过于模糊

---

### 场景4: 多步骤/链式任务

**核心技术**(必须包含):
1. Prompt Chaining (提示链)
2. State Tracking (状态追踪)
3. Progress Management (进度管理)
4. Multi-context Window Workflows (多窗口工作流)

**必须涵盖的子任务**:
- 串行任务(A→B→C)
- 长期任务(跨多个上下文窗口)
- 迭代式任务

**Claude 4.5特性**:
- 长期推理和状态追踪能力
- 上下文感知(知道剩余token)
- 需要鼓励完整使用上下文

**状态管理最佳实践**(官方推荐):
- 使用git追踪状态
- 创建progress.txt
- 创建tests.json
- 使用结构化格式(JSON)

**关键陷阱**:
- 没有状态追踪
- 步骤依赖关系不清
- 没有进度检查点

---

### 场景5: 研究和信息收集

**核心技术**(必须包含):
1. Structured Research Method (结构化研究方法)
2. Hypothesis-driven Exploration (假设驱动探索)
3. Multi-source Verification (多源验证)
4. Self-critique and Calibration (自我批评和校准)

**必须涵盖的子任务**:
- 基础信息查找
- 深度研究
- 多源对比验证
- 假设树构建

**Claude 4.5特性**:
- "exceptional agentic search capabilities"
- 能主动进行结构化探索
- 需要明确成功标准

**官方推荐的研究prompt模式**:
```
Search for this information in a structured way. As you gather data, develop several competing hypotheses. Track your confidence levels in your progress notes. Regularly self-critique your approach and plan. Update a hypothesis tree or research notes file.
```

**关键陷阱**:
- 成功标准不明确
- 没有多源验证
- 缺少置信度评估

---

### 场景6: 工具使用/代理任务

**核心技术**(必须包含):
1. Default Behavior Setting (默认行为设定)
2. Tool Result Reflection (工具结果反思)
3. Parallel Tool Calling (并行工具调用)

**必须包含的两种模式**:

**主动模式**:
```xml
<default_to_action>
[官方推荐的prompt]
</default_to_action>
```

**保守模式**:
```xml
<do_not_act_before_instructions>
[官方推荐的prompt]
</do_not_act_before_instructions>
```

**并行工具调用优化**:
```xml
<use_parallel_tool_calls>
[官方推荐的prompt]
</use_parallel_tool_calls>
```

**Claude 4.5特性**:
- 需要明确指导才会使用工具
- 可以高效并行化操作
- 工具结果后需要反思

**必须涵盖的场景**:
- 文件操作
- 数据处理
- 多工具协同
- 串行vs并行选择

**关键陷阱**:
- 意图不明确(建议vs实施)
- 没有工具结果反思
- 盲目并行化有依赖的操作

---

### 场景7: 输出格式控制

**核心技术**(必须包含):
1. Positive Framing (正面描述)
2. XML Format Indicators (XML格式指示器)
3. Match Prompt Style (匹配prompt风格)
4. Detailed Format Guidance (详细格式指导)

**必须包含官方的格式控制prompt**:
```xml
<avoid_excessive_markdown_and_bullet_points>
[官方完整的prompt,在claude-4.5-specifics.md中有]
</avoid_excessive_markdown_and_bullet_points>
```

**Claude 4.5特性**:
- 对"不要做X"响应不如"做Y"好
- Prompt的格式风格会影响输出
- XML标签可精确控制格式

**必须涵盖的格式类型**:
- 避免markdown
- JSON输出
- 表格格式
- 流畅散文(无列表)
- 自定义结构

**关键对比**:
每种格式都要给出:
- ❌ 负面限制(错误)
- ✅ 正面描述(正确)

**关键陷阱**:
- 使用"不要"而非"要"
- 格式要求不够具体
- Prompt风格与期望输出不匹配

---

## 🔍 质量检查清单

完成每个场景后,自检:

### 结构完整性
- [ ] 包含所有必需章节
- [ ] 章节顺序与scene-1和scene-3一致
- [ ] 使用统一的标题格式(##、###)

### 内容质量
- [ ] 100%基于官方文档
- [ ] 每个技术都有说明+示例
- [ ] 至少3个完整的Prompt示例
- [ ] 包含Claude 4.5特性说明
- [ ] 包含常见陷阱和质量清单

### 格式规范
- [ ] XML代码块格式正确
- [ ] 使用❌和✅标记对比
- [ ] 中英文术语对照清晰
- [ ] 文档长度450-550行(参考标准)

### 实用性
- [ ] 所有模板可以直接使用
- [ ] 示例覆盖常见子任务
- [ ] 陷阱部分有具体的错误和正确对比

---

## 📦 交付标准

### 文件要求
- 文件名: `scene-X-[name].md` (如: scene-2-creative.md)
- 编码: UTF-8
- 换行: LF (Unix)
- 存放位置: `/references/` 目录

### 格式要求
- Markdown标准格式
- 代码块使用```xml或```markdown
- 中文标点符号
- 空行适当分隔章节

### 质量要求
- 无语法错误
- 无格式错误
- 无事实性错误(严格遵循官方文档)
- 内容完整(不能有TODO或待补充)

---

## 🎯 开发顺序建议

建议按以下顺序开发,由简单到复杂:

1. **scene-7-format-control.md** (最简单,独立性强)
2. **scene-2-creative.md** (相对简单,示例丰富)
3. **scene-6-tool-use.md** (中等,有明确的模式)
4. **scene-5-research.md** (较复杂,需要理解结构化方法)
5. **scene-4-multi-step.md** (最复杂,涉及状态管理)

---

## 💡 开发建议

### 深度阅读官方文档
每个场景开发前,务必:
1. 通读官方文档相关章节
2. 提取关键的官方推荐prompt
3. 理解Claude 4.5的特殊行为
4. 找到具体的使用案例

### 参照已完成场景
- **结构**: 严格参照scene-1和scene-3的章节结构
- **风格**: 保持一致的写作风格和语气
- **深度**: 达到相似的内容详细程度(450-550行)
- **示例**: 提供同等数量和质量的示例

### 注重实用性
- 每个模板都测试过可以直接使用
- 每个陷阱都有具体的错误示例
- 每个技术都解释"为什么"和"何时用"

### 保持准确性
- 直接引用官方文档的推荐prompt
- 不臆测或添加未验证的内容
- 如有不确定,标注来源或说明

---

## 📞 疑问处理

如果在开发过程中遇到:
- **结构疑问**: 参考scene-1和scene-3
- **技术疑问**: 查阅官方文档和claude-4.5-specifics.md
- **格式疑问**: 严格遵循已有文档的格式
- **内容疑问**: 优先参考官方原文,保持保守和准确

---

## ✅ 完成标准

所有5个场景文档完成后:
1. 每个文档都通过质量检查清单
2. 整体风格和结构与scene-1、scene-3一致
3. 所有内容基于官方文档,准确可靠
4. 所有模板和示例可以直接使用
5. 更新DEVELOPMENT.md中的完成状态

---

## 🚀 完成后的下一步

完成5个场景文档后:
1. 重新打包技能: `python3 package_skill.py`
2. 更新版本号为v1.0-beta
3. 进行测试和验证
4. 准备发布v1.0正式版

---

**任务开始前请确认**:
- [x] 已阅读所有参考文档
- [x] 理解场景的核心技术
- [x] 熟悉官方文档相关章节
- [x] 明确质量标准和交付要求

**祝开发顺利!** 🎉
