---
name: new-learning
description: 创建新的学习项目并初始化完整的学习目录结构
---

请使用 TodoWrite 工具创建以下任务列表，然后逐步执行：

## 任务列表

1. 验证学习项名称并检查目录冲突
2. 创建目录结构（notes, projects, resources）
3. 复制并初始化 README.md（从模板生成）
4. 创建 progress.md 进度追踪文件
5. 创建初始笔记文件 notes/00-overview.md
6. 创建资源收集文件 resources/learning-resources.md
7. 询问用户学习目标并生成个性化学习路线图
8. 更新主 README.md 的学习项目表格

## 执行指南

### 步骤 1: 验证名称
- 使用 Bash 检查目录是否已存在：`ls -d [学习项名称] 2>/dev/null`
- 如已存在，询问用户是否要继续或更换名称

### 步骤 2: 创建目录
```bash
mkdir -p [学习项名称]/{notes,projects,resources}
```

### 步骤 3: 初始化 README
- 读取 `_templates/LEARNING_ITEM.md`
- 替换占位符：`[学习项名称]` → 实际名称，`YYYY-MM-DD` → 今天日期
- 使用 Write 工具创建 `[学习项名称]/README.md`

### 步骤 4-6: 创建辅助文件
- progress.md: 包含当前阶段、开始日期、总时长（初始 0 小时）
- notes/00-overview.md: 预留空间让用户记录初步疑问
- resources/learning-resources.md: 创建书籍、课程、文档、社区四个分类模板

### 步骤 7: 个性化学习计划
使用 AskUserQuestion 询问：
- 每周可用学习时间？
- 主要学习目标是什么？
- 是否有特定感兴趣的子领域？

基于回答：
- 生成 5 个阶段的学习路线图（参考模板中的 Novice→Master 路径）
- 推荐 3-5 个优质入门资源

### 步骤 8: 更新主 README
- 读取根目录 README.md
- 在学习项目表格中添加新行
- 使用 Edit 工具更新

## 完成确认

完成所有任务后：
1. 显示创建的目录结构（使用 `tree` 或 `ls -R`）
2. 提供首周学习建议
3. 询问用户：是否需要立即开始第一个学习任务？（可使用 `/study [学习项名称]` 开始）
