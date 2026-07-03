# Work Log Writer Skill (work-log)

[![zh](https://img.shields.io/badge/中文版-README-green)](README.md)

Auto-generate structured daily work logs from your current AI coding agent session, organized as a problem tree.

---

## Design Philosophy: Problem-Driven

Traditional work logs follow a timeline — they answer *what* you did, but not *why*.

This skill uses a **problem-driven** structure:

```
initial problem → derived problems → solutions → solved → todos → lessons
```

Every AI collaboration session starts with a problem to solve, may spawn sub-problems along the way, and converges on solutions. The log captures this structure so readers (including your future self) can instantly see **what problem was being solved and why that solution was chosen** — no need to reconstruct context from a timeline.

## Features

- **One-shot trigger** — just say "write work log", no slash command needed
- **Problem tree format** — structured as: initial problem → derived problems → solutions → todos → lessons
- **Today only** — filters session messages to the current day
- **Multi-language output** — auto-detects Chinese or English from user messages
- **Incremental append** — re-triggering on the same day appends a `## Session 2` section instead of overwriting

## Compatibility

Works with most AI coding agents (Claude Code, Codex CLI, etc.). Tested on OpenCode only.

## Installation

```bash
git clone https://github.com/xumaximus/work-log.git
cp -r work-log/work-log ~/.config/opencode/skills/
```

> Tell your agent: "Install this skill: https://github.com/xumaximus/work-log"

## Usage

Say any of the following in an OpenCode session:

```
write work log
summarize today's work
generate daily log
写工作日志
总结今天工作
```

The skill then:

1. Gets the current date and time
2. Reads all messages from the current session
3. Filters to today's messages only
4. Extracts a structured problem-tree summary
5. Writes to `工作日志/YYYY-MM-DD topic.md`

## Output Format

```markdown
Topic: **[auto-generated]**
Updated: YYYY-MM-DD HH:MM

> [!info] Initial Problem: [problem]
> **Solution**:
> [solution]

> [!error] [derived problem]
> **Solution**:
> [solution]

> **Solved Today**:
> 1. [item] ✅

> [!example] **Remaining Tasks**
> 1. [task]

**Lessons**:
1. [lesson]
```

## File Structure

```
work-log/
├── SKILL.md      # Skill definition (entry point)
├── README.md     # Chinese documentation
└── README.en.md  # This file (English)
```

## How It Works

| Step | Tool Used | Description |
|------|-----------|-------------|
| Get time | `bash` | `Get-Date -Format 'yyyy-MM-dd HH:mm'` |
| Read session | `session_read` | Fetch current session message history |
| Date filter | — | Keep only today's messages |
| Content analysis | LLM reasoning | Extract problem tree, solutions, todos, lessons |
| Language detection | LLM reasoning | Choose Chinese or English output template |
| Write file | `write` | Output to `工作日志/` directory |

## Customization

Edit the template sections in `SKILL.md` to customize the output format. Two independent templates are provided for Chinese and English.

## Contributors

- **xumaximus** — Author & maintainer
- **[OpenCode](https://opencode.ai)** — AI coding agent platform where this skill was built and tested

## License

MIT © 2026

This skill is open-sourced under the MIT License. You are free to use, modify, and distribute it, including for commercial purposes. See [LICENSE](https://opensource.org/licenses/MIT) for details.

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
