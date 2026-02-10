# MasterAnything Plugin

系统化学习任何领域到 Master 级别的 Claude Code 插件。

## 安装方式

### 通过 Marketplace 安装（推荐）

```
/plugin marketplace add atovk/MasterAnything
/plugin install master-anything@atovk-MasterAnything
```

### 本地安装（开发测试）

```bash
claude --plugin-dir ./plugins/master-anything
```

## 插件结构

```
master-anything/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据
├── commands/                # Slash 命令
│   ├── new-learning.md      # 创建新学习项目
│   ├── study.md             # 开始学习会话
│   ├── end-study.md         # 结束学习会话
│   ├── review-learning.md   # 学习进度评估
│   └── daily-review.md      # 每日间隔复习
├── skills/                  # AI 技能
│   └── learning-system/
│       └── SKILL.md         # 学习系统核心技能
└── README.md                # 本文件
```

## 可用命令

| 命令 | 说明 |
| ---- | ---- |
| `/new-learning [主题]` | 创建新的学习项目，自动生成目录结构、路线图和资源推荐 |
| `/study [学习项]` | 开始学习会话，支持概念解释、康奈尔笔记、实践练习、知识检验 |
| `/end-study` | 结束学习会话，生成总结、闪卡和间隔重复计划 |
| `/review-learning [学习项]` | 评估学习进度，对比目标与实际，提供改进建议 |
| `/daily-review [学习项]` | 每日复习，基于艾宾浩斯遗忘曲线 |

## 学习方法论

本插件融合多种经过科学验证的学习方法：

- **费曼技巧** - 通过教授他人来深化理解
- **康奈尔笔记法** - 结构化笔记提升回忆效率
- **艾宾浩斯间隔重复** - 基于遗忘曲线定时复习
- **闪卡记忆法** - 主动回忆强化长期记忆
- **刻意练习** - 专注弱项进行针对性练习

## 许可证

MIT
