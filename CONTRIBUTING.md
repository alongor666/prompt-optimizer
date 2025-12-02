# 贡献指南

感谢您考虑为 Prompt Optimizer 做出贡献！

## 🎯 当前优先任务

### 完成剩余场景文档 (最高优先级)

我们目前最需要的是完成5个场景文档:

- [ ] scene-2-creative.md - 创意/风格化内容生成
- [ ] scene-4-multi-step.md - 多步骤/链式任务
- [ ] scene-5-research.md - 研究和信息收集
- [ ] scene-6-tool-use.md - 工具使用/代理任务
- [ ] scene-7-format-control.md - 输出格式控制

**详细开发指令**: 请参阅 [AI_DEVELOPMENT_INSTRUCTIONS.md](AI_DEVELOPMENT_INSTRUCTIONS.md)

## 🚀 如何开始

### 1. Fork 和 Clone

```bash
# Fork 本仓库
# 然后 clone 到本地
git clone https://github.com/YOUR_USERNAME/prompt-optimizer.git
cd prompt-optimizer
```

### 2. 创建分支

```bash
git checkout -b feature/scene-X-name
# 例如: git checkout -b feature/scene-2-creative
```

### 3. 开发

参考已完成的文档:
- `references/scene-1-simple-text.md` (标杆)
- `references/scene-3-reasoning.md` (标杆)

确保遵循:
- 结构与现有文档一致
- 内容基于官方文档
- 包含完整的示例和模板
- 代码块使用正确的格式

### 4. 测试

- [ ] 检查Markdown格式
- [ ] 验证所有链接
- [ ] 确保代码块可以正确渲染
- [ ] 通过质量检查清单

### 5. 提交 Pull Request

```bash
git add .
git commit -m "feat: 添加场景X文档"
git push origin feature/scene-X-name
```

然后在 GitHub 上创建 Pull Request。

## 📋 文档规范

### 必须包含的章节

每个场景文档必须包含:

1. 场景描述
2. 核心技术 (2-4个)
3. Prompt 模板结构
4. 常见子任务及最佳实践
5. Claude 4.5 特别注意事项
6. 常见陷阱
7. 质量检查清单
8. 完整示例 (3-5个)

### 格式要求

- 使用Markdown标准格式
- 代码块使用 ```xml 或 ```markdown
- 对比使用 ❌ 和 ✅
- 中文为主,技术术语保留英文
- 文档长度: 450-550行

### 质量标准

- ✅ 100%基于官方文档
- ✅ 每个技术都有说明+示例
- ✅ 所有模板可直接使用
- ✅ 包含完整的Claude 4.5特性说明
- ✅ 无语法和格式错误

## 🎨 代码风格

### Markdown

```markdown
# 一级标题

## 二级标题

### 三级标题

**粗体** 用于强调
*斜体* 用于术语

- 列表项
- 列表项

1. 有序列表
2. 有序列表
```

### 代码块

```xml
<task>
任务描述
</task>

<instructions>
指令内容
</instructions>
```

### 对比格式

```
❌ 不佳:
[错误示例]

✅ 更好:
[正确示例]
```

## 🐛 Bug 报告

发现bug? 请创建 Issue 并包含:

1. **问题描述**: 简洁明确的描述
2. **复现步骤**: 如何触发这个问题
3. **期望行为**: 应该是什么样的
4. **实际行为**: 现在是什么样的
5. **环境信息**: Claude版本等

## 💡 功能建议

有新想法? 请创建 Issue 并包含:

1. **功能描述**: 你想要什么功能
2. **使用场景**: 什么时候会用到
3. **预期收益**: 这个功能有什么价值
4. **实现建议**: (可选)如何实现

## ✅ Pull Request 检查清单

提交PR前确认:

- [ ] 代码遵循项目风格
- [ ] 添加了必要的文档
- [ ] 所有测试通过
- [ ] Commit信息清晰
- [ ] 更新了相关的README
- [ ] 解决了所有合并冲突

## 🏆 贡献者

感谢所有贡献者!

<!-- 自动生成的贡献者列表 -->

## 📞 需要帮助?

- 💬 [GitHub Discussions](https://github.com/alongor/prompt-optimizer/discussions)
- 📧 通过 Issue 提问
- 📖 阅读 [开发文档](DEVELOPMENT.md)

## 📜 行为准则

### 我们的承诺

为了营造开放和友好的环境,我们承诺:

- 使用友好和包容的语言
- 尊重不同的观点和经验
- 优雅地接受建设性批评
- 关注对社区最有利的事情
- 对其他社区成员表示同理心

### 不可接受的行为

- 使用性化语言或图像
- 侮辱/贬损性评论和人身攻击
- 公开或私下骚扰
- 未经明确许可发布他人私人信息
- 其他不道德或不专业的行为

## 📄 许可证

通过贡献,您同意您的贡献将按照本项目的 MIT 许可证授权。

---

**感谢您的贡献!** 🎉
