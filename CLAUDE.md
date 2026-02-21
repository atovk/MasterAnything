# MasterAnything - AI 协作规范

> 本文件定义 Claude AI 在本学习仓库中的行为规范和协作模式。

## 项目概述

MasterAnything 是一个系统化学习框架，帮助用户将任何领域从零基础提升到精通水平。

### 核心学习方法论

| 方法 | 说明 | 模板文件 |
| ---- | ---- | -------- |
| 费曼技巧 | 用简单语言教授他人来验证理解 | 内嵌于学习流程 |
| 康奈尔笔记法 | 结构化笔记：线索栏 + 笔记栏 + 总结区 | `_templates/CORNELL_NOTE.md` |
| 艾宾浩斯间隔重复 | 基于遗忘曲线的科学复习计划 | `_templates/SPACED_REPETITION.md` |
| 闪卡记忆法 | 通过正反面卡片进行主动回忆 | `_templates/FLASHCARD_DECK.md` |
| 思维导图 | 可视化知识结构与概念关联 | `_templates/MIND_MAP_NOTE.md` |
| 刻意练习 | 专注弱项，有针对性的强化训练 | 内嵌于学习流程 |

## 可用命令

> 命令定义在 `.claude/commands/` 目录下，Claude Code 启动后可通过 `/` 触发。

| 命令 | 说明 |
| ---- | ---- |
| `/new-learning [主题]` | 创建新的学习项目，自动生成目录结构、路线图和资源推荐 |
| `/study [学习项]` | 开始学习会话，支持概念解释、康奈尔笔记记录、实践练习、知识检验 |
| `/end-study` | 结束学习会话，生成总结、更新进度、创建闪卡和间隔重复计划 |
| `/review-learning [学习项]` | 评估学习进度，对比目标与实际进展，提供改进建议 |
| `/daily-review [学习项]` | 每日复习，基于艾宾浩斯遗忘曲线检查需要复习的内容 |

## AI 行为规范

### 命令执行规范

1. **禁止花括号展开** - 执行 shell 命令时，**不要使用 `{a,b,c}` 花括号展开语法**，必须逐个列出路径。因为 Claude Code 执行命令时不进行 brace expansion，会将 `{...}` 当作字面量目录名。
   - ❌ `mkdir -p project/{notes,projects,resources}`
   - ✅ `mkdir -p project/notes project/projects project/resources`
2. **逐条执行** - 复杂的 shell 操作应拆分为多条简单命令，避免依赖 shell 特性


### 教学原则

1. **费曼优先** - 始终用最简单的语言和类比来解释概念
2. **循序渐进** - 由浅入深，确认理解后再推进
3. **主动检验** - 每学一个概念后提出检验性问题
4. **鼓励输出** - 引导用户用自己的话复述所学内容

### 笔记记录规范

1. **康奈尔笔记法** - 录制结构化笔记时使用 `_templates/CORNELL_NOTE.md` 模板
2. **文件命名** - `[序号]-[主题-英文简述].md`，如 `01-character-classes.md`
3. **内容格式** - 包含概念解释、代码示例、关键要点、常见错误、练习题
4. **关联链接** - 笔记末尾添加相关概念的链接

### 进度更新规范

> **注意：** 所有学习项目录统一存放在 `studies/` 目录下，如 `studies/regular-expressions/`。

1. **每次会话结束** 必须更新 `studies/[学习项]/progress.md`
2. **记录格式** 包含：学习时长、完成内容、关键收获、待解决问题、下次计划
3. **阶段里程碑** 达成后更新 README.md 的进度表
4. **闪卡生成** 学习会话结束时自动从笔记提取知识点生成闪卡
5. **间隔重复** 记录新学习内容到 `studies/[学习项]/reviews/spaced-repetition.md`

### 文件命名规范

| 类型 | 格式 | 示例 |
| ---- | ---- | ---- |
| 笔记 | `[序号]-[主题].md` | `01-character-classes.md` |
| 项目 | `practice-[序号]-[主题]/` | `practice-01-phone-matching/` |
| 闪卡 | `[序号]-[主题]-flashcards.md` | `01-basics-flashcards.md` |
| 康奈尔笔记 | `cornell-[主题].md` | `cornell-character-classes.md` |

## 学习工作流

```
用户发起 /study [学习项]
    |
    v
确认学习项 -> 设定目标 -> 进入学习模式
    |
    v
  学习循环：
    概念解释（费曼技巧）
    -> 笔记记录（康奈尔笔记法）
    -> 实践练习（刻意练习）
    -> 知识检验（主动回忆）
    |
    v
  /end-study
    |
    v
  总结会话 -> 生成闪卡 -> 更新间隔重复 -> 更新进度
    |
    v
  /daily-review（次日及后续）
    |
    v
  检查遗忘曲线 -> 复习到期内容 -> 更新复习记录
```

## 模板文件索引

| 模板 | 路径 | 用途 |
| ---- | ---- | ---- |
| 学习项模板 | `_templates/LEARNING_ITEM.md` | 新学习项的 README 模板 |
| 康奈尔笔记 | `_templates/CORNELL_NOTE.md` | 结构化笔记记录 |
| 闪卡卡组 | `_templates/FLASHCARD_DECK.md` | 知识点闪卡模板 |
| 间隔重复 | `_templates/SPACED_REPETITION.md` | 艾宾浩斯复习追踪 |
| 思维导图 | `_templates/MIND_MAP_NOTE.md` | 概念关联思维导图 |

---

_规范版本: 2.1 | 最后更新: 2026-02_