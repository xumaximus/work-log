---
name: work-log
description: 当用户要求写工作日志、总结今天工作、记录今日进展、生成工作日志、写日报时使用。Also triggered when user says "write work log", "summarize today's work", "generate daily log", "create work report".
compatibility: opencode
metadata:
  output: markdown
---

# Work Log Writer

## What I Do

Read current session messages, summarize today's work into a structured daily log file following the problem-tree template.

## Output Path

`E:\cc\工作日志\YYYY-MM-DD 主题.md`

## Language Rule

- If user's messages in this session are primarily **Chinese** → output log in Chinese
- If user's messages are primarily **English** → output log in English
- If mixed, follow the language of the last user message

## Template (Chinese)

```markdown
主题：**[auto-generated topic]**
更新时间：YYYY-MM-DD HH:MM

> [!info] 初始问题：[initial problem extracted from session]
> **解决方案**：
> [solution]

>[!error] [derived problem 1]
>**解决方案**：
>[solution 1]

> **今日解决问题**：
> 1. [solved item] ✅

>[!example] **待办**
>1. [todo item]

**经验**：
1. [lesson]
```

## Template (English)

```markdown
Topic: **[auto-generated topic]**
Updated: YYYY-MM-DD HH:MM

> [!info] Initial Problem: [initial problem]
> **Solution**:
> [solution]

> [!error] [derived problem 1]
> **Solution**:
> [solution 1]

> **Solved Today**:
> 1. [solved item] ✅

> [!example] **Remaining Tasks**
> 1. [todo item]

**Lessons**:
1. [lesson]
```

## Steps

1. **Get current datetime** — use bash: `Get-Date -Format 'yyyy-MM-dd HH:mm'`
2. **Get session messages** — use `session_read` on current session. Get ALL messages (no limit).
3. **Filter to today** — only include messages whose timestamp matches today's date. Discard previous days.
4. **Analyze content** — identify:
   - Initial problem / goal (from first user message)
   - Derived sub-problems that arose during work
   - Solutions that were found
   - Solved items (checkmarked status)
   - Remaining todos
   - Lessons learned
   - Project name / topic (auto-generate from session content)
5. **Determine output format** — Chinese or English based on Language Rule
6. **Write file** — use `write` tool to create `E:\cc\工作日志\YYYY-MM-DD 主题.md`
   - Topic must be concise (5-15 chars) and auto-generated from session main theme
   - If file already exists for today, append a `## Session 2` section instead of overwriting

## Rules

- Keep the problem-tree structure exactly as shown. Do not add time-lines, progress sections, or other formats.
- "今日解决问题" / "Solved Today" items should end with ✅
- Do not include tool-call noise or system messages in the summary — only meaningful user-assistant exchanges
- Do NOT write files outside `E:\cc\工作日志\`
- If session has no meaningful content (only greetings), report "No work content found in this session" and stop
