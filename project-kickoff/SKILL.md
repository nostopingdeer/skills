---
name: project-kickoff
description: Use when starting a new task in an unfamiliar project, when the user gives a vague goal without context, or when implementing on hardware/embedded/specialized platforms the agent may not know well
---

# Project Kickoff

## Overview

Before writing any code on an unfamiliar project, **collect enough context to avoid guessing APIs or fabricating solutions**. Most "AI gives bad solutions" problems are actually "AI lacks context" problems.

The cost of asking 5 questions upfront is much smaller than 30 minutes of wrong-direction code that has to be thrown away.

## When to Use

**Use when:**
- User starts a session with a vague goal ("帮我写一下..." / "优化一下...")
- Project involves hardware, embedded, or niche platforms (STM32, K230, MicroPython, RTOS, FPGA, etc.)
- User mentions errors without showing the error
- The agent is tempted to write code based on assumptions about API/version/platform
- No `AGENTS.md` or platform docs are visible in the workspace

**Do NOT use when:**
- User has already provided full context (files, errors, target)
- Task is a trivial edit on familiar code (rename, format, add comment)
- User explicitly says "just do it, don't ask"

## Core Pattern: Ask Before Coding

Before touching any file, ask in **one consolidated message** (not one question at a time).

### Two Hard Rules

**Rule 1: Explore before asking.**
If a question can be answered by reading the workspace, do that instead of asking. Check `package.json`, `*.uvprojx`, `requirements.txt`, open files, recent edits, file structure. Never ask the user what version/framework/file they're using if it's discoverable.

**Rule 2: Always provide a recommended answer.**
With every question, include your best guess based on what you've seen. Format: `问题？(推测: ...)`. This turns the user's job from "answering" into "reviewing" — much faster, and surfaces your assumptions so wrong ones get caught immediately.

### 1. Platform & Constraints
- 硬件 / 平台 / 语言版本（例：STM32F407 + 标准库 / K230 CanMV MicroPython 0.4 / Node 20）
- 时钟频率、内存、外设约束（嵌入式必问）
- 工具链（Keil / arm-gcc / IDF / 浏览器版本）

### 2. Goal & Symptoms
- 想达到什么效果（具体数字优先：FPS、延迟、精度）
- 当前实际表现是什么（不要让用户描述"原因"，描述"现象"）
- 怎么判断算成功（验证方式）

### 3. Known Constraints
- 已经踩过的坑 / 已知不能用的方案
- 已经验证可用的代码片段（例程、官方 API）
- 不能改的部分（硬件接线、协议、上位机）

### 4. Files & Scope
- 应该改哪些文件 / 不能动哪些文件
- 相关参考文件（贴 `@filepath`）
- 是否需要保留旧实现作对比

### 5. Communication Preference
- 想要先方案对比再动手，还是直接改
- 验证方式（能不能上设备 / 只能编译过 / 有没有仿真）

## Output Format

Ask the questions as a numbered checklist, **labeled by category**, with a **recommended answer in parentheses** after each question. The user can quickly confirm or correct.

```
我先看了一下 workspace（列出已确认的事实，比如 "看到 .uvprojx 是 STM32F407 工程"）。

开始前还需要确认几件事，避免写偏方向（括号里是我的推测，对就回 OK）：

【平台】
1. 主频和外设时钟？(推测: 168MHz / TIM9 prescaler 168-1，根据 system_stm32f4xx.c)
2. 工具链？(推测: Keil MDK + 标准库)

【目标】
3. 当前 FPS / 期望 FPS？(推测: 当前 7，目标 ≥20)
4. 怎么验证改完算成功？(推测: VOFA 输出 FPS 字段连续 5 秒 ≥20)

【约束】
5. 有踩过的坑或可用例程吗？(推测: 见 视觉/通讯协议说明.md)
6. 哪些文件不能改？(推测: 通讯协议、硬件接线、上位机)

【范围】
7. 主要改哪些文件？(推测: 测试/test_3f_circles.py)
```

如果某项已经能从代码确认，就**不要写成问题**，直接陈述：
```
已确认（无需回答）：
- 平台：K230 CanMV MicroPython 0.4（从工程名+main.py imports 看出）
- 串口：UART3 9600 8N1（视觉/main.py:5）
```

## After Collecting Info

Once user answers:
1. **Echo back** what you understood in 3-5 lines (catches misunderstandings early)
2. **Propose 2-3 approaches** with tradeoffs, let user pick
3. **Then** start writing code

## Common Mistakes

- **Asking questions one at a time** — wastes round trips. Batch them.
- **Asking what user already told you** — read the open files and recent messages first.
- **Asking about things you can verify yourself** — Rule 1 violation. Check `package.json` / `*.uvprojx` / file structure before asking version questions.
- **Asking without recommended answers** — Rule 2 violation. Forces user to think from scratch. Always include your best guess.
- **Skipping straight to code when context is thin** — hallucinated APIs cost more time than 1 minute of asking.
- **Assuming common platform = known platform** — STM32F407 with 8MHz crystal ≠ default 25MHz config; K230 CanMV ≠ standard MicroPython. Always ask version & quirks.
- **Asking too many questions** — if you can recommend a default for everything, just propose the full plan and ask "OK?" instead of a 10-question form.

## Anti-Pattern Example

❌ **Bad** (jumps to code):
> 用户："帧率太低优化一下"
> AI: *直接开始改 `sensor.set_framesize()` 等编造的 API*

✅ **Good** (gathers context first):
> 用户："帧率太低优化一下"
> AI: "动手前需要确认：1) 平台（K230 CanMV？）2) 当前/目标 FPS 3) 瓶颈是颜色还是圆检测？4) 主文件是哪个？5) 有官方 sensor API 文档吗？"

## Real-World Impact

This skill is designed for the engineering competition project where:
- STM32F407 has 8MHz crystal (not default 25MHz) — wrong PLL silently halves clock
- K230 CanMV `UART` requires keyword args (positional swaps parity/stop)
- `sensor.set_auto_exposure` doesn't exist on K230 (warns at runtime)

Without upfront context gathering, the agent hallucinated standard MicroPython/STM32 APIs and wasted hours.
