# 工作日志写作技能 (work-log)

[![en](https://img.shields.io/badge/English-README-blue)](README.en.md)

自动从当前 OpenCode 会话生成结构化工作日志，基于问题树模板。

---

## 设计理念：问题驱动

传统工作日志按时间线记录「做了什么」，但时间线只回答 what，不回答 why。

本技能采用**问题驱动型**结构：

```
初始问题 → 衍生问题 → 解决方案 → 今日解决 → 待办 → 经验
```

每一轮 AI 协作都始于一个待解决的问题，过程中可能衍生出新问题，最终收敛到解决方案。日志照此结构组织，读日志的人（包括未来的你）能一眼看清**当时在解决什么问题、为什么那样解决**，而非翻遍时间线拼凑上下文。

## 功能

- **一键生成** — 说"写工作日志"即触发，无需斜杠命令
- **问题树结构** — 按「初始问题 → 衍生问题 → 解决方案 → 待办 → 经验」组织
- **仅当日内容** — 自动过滤会话消息，只保留今天范围内的记录
- **多语言输出** — 根据用户消息语言自动选用中文或英文模板
- **增量追加** — 同一日重复触发不覆盖，追加 `## Session 2` 分节

## 安装

```bash
# 克隆仓库
git clone https://github.com/xumaximus/work-log.git

# 复制到 OpenCode 技能目录
cp -r work-log/work-log ~/.config/opencode/skills/
```

告诉你的 agent：

```bash
安装这个技能：https://github.com/xumaximus/work-log
```

## 兼容性

支持大多数 AI 编码代理（Claude Code、Codex CLI 等），仅在 OpenCode 上完成测试。

## 使用方法

在 OpenCode 会话中说出以下任一触发语：

```
写工作日志
总结今天工作
记录今日进展
write work log
summarize today's work
generate daily log
```

技能加载后自动完成以下步骤：

1. 获取当前日期时间
2. 读取当前会话全部消息
3. 过滤出今天的对话内容
4. 按问题树结构化摘要
5. 写入 `工作日志/YYYY-MM-DD 主题.md`

## 输出格式

```markdown
主题：**[自动生成的主题]**
更新时间：YYYY-MM-DD HH:MM

> [!info] 初始问题：[初始问题]
> **解决方案**：
> [解决方案]

>[!error] [衍生问题]
>**解决方案**：
>[解决方案]

> **今日解决问题**：
> 1. [已完成项] ✅

>[!example] **待办**
> 1. [待办项]

**经验**：
1. [经验总结]
```

## 文件结构

```
work-log/
├── SKILL.md      # 技能定义（核心入口）
├── README.md     # 本文档（中文）
└── README.en.md  # 英文文档
```

## 工作原理

| 步骤 | 使用的工具 | 说明 |
|------|-----------|------|
| 获取时间 | `bash` | `Get-Date -Format 'yyyy-MM-dd HH:mm'` |
| 读取会话 | `session_read` | 获取当前 session 消息历史 |
| 日期过滤 | — | 仅保留时间戳为今天的消息 |
| 内容分析 | LLM 推理 | 提取问题树、解决方案、待办、经验 |
| 语言检测 | LLM 推理 | 根据用户消息决定中英文输出 |
| 写入文件 | `write` | 输出到 `工作日志/` 目录 |

## 定制

编辑 `SKILL.md` 中的模板部分即可自定义输出格式。支持中英文两套独立模板。

## 贡献者

- **xumaximus** — 作者与维护者
- **[OpenCode](https://opencode.ai)** — AI 编码代理平台，本技能的主要测试与运行环境

## 许可证

MIT © 2026

本技能以 MIT 许可证开源。你可以自由使用、修改、分发，包括用于商业项目。详情见 [LICENSE](https://opensource.org/licenses/MIT)。

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```
