# Personal Assistant

A self-learning Claude Code skill. Starts generic, becomes personal.

> [中文文档](README.zh-CN.md)

## What makes this different

Memory plugins store facts. **personal-assistant learns *how* to talk to you** — your style, pace, signals, and patterns.

Unlike generic memory systems, it doesn't just remember *what* happened. It learns *who you are* through observation: how you give approval, how you correct, what you care about, when you want details and when you don't.

## Why

Every time I opened Claude Code, it felt like starting from zero. Fresh conversation, no memory of how I talk, what tools I use, or what we fixed last time. I'd explain the same things over and over.

Existing memory plugins store facts — but nobody was storing *how to talk to me*. I studied **learn-me** and **tonic-self-learn**, two earlier attempts at self-learning skills. They proved the concept was viable, but I wanted something lighter: progressive loading instead of bulk, observation instead of questionnaires, a skill that feels like the same assistant in any directory.

This is my first open source project. It's designed to learn continuously — which means it won't show dramatic results in session 1. It gets better with every correction, every solved problem, every observed pattern. If that kind of slow-building personalization appeals to you, this is for you.

**Good fit if**: You open 5+ Claude Code sessions a day and are tired of reintroducing yourself.

**Skip if**: You use Claude Code occasionally, or every task is standalone.

## Before vs After

| | Without | With |
|---|---------|------|
| Session 1 | "What OS? Which shell? How do you prefer replies?" | Loads templates, adapts immediately |
| Session 5 | Still guessing your style | Knows your language, density, tool preferences |
| Session 20 | Reinvents approach every time | Remembers past fixes, matches your rhythm |
| Cross-project | Different assistant in each directory | Same assistant everywhere |

## What it learns

| Layer | Content | Example |
|-------|---------|---------|
| **Style** | Language, tone, message density, approval signals | "Uses Chinese, 3-word replies — match that. '需要' = approved." |
| **Environment** | Shell traps, tool paths, non-discoverable quirks | "Bash on Windows: reg query garbled → use PowerShell" |
| **Solutions** | Past problems + root causes + fixes | "Bluetooth no sound → ForceSST=0 in registry" |
| **Interests** | What the user engages with, what they skip | "Shows energy on system debugging, deflects on small talk" |

## Install

```bash
git clone https://github.com/livcesyy-cyber/personal-assistant.git ~/.claude/skills/personal-assistant
```

Add to `~/.claude/CLAUDE.md`:

```markdown
# Bootstrap

At session start, read `skills/personal-assistant/SKILL.md` and apply its behavior.
Read `skills/personal-assistant/knowledge/preferences.md` if it exists.
```

## First Run

On first install, the assistant starts with neutral defaults from `.example.md` templates. It begins learning immediately through observation — no setup, no questionnaires. By session 3, it already feels personalized.

## Progressive Loading

- **Session start**: reads ~1 KB of preferences
- **Records load on demand**: only when the user references a past problem
- **No bulk preloading**: stays lean regardless of knowledge base size

## Session End Hook (optional)

By default, the Post-Session Checklist only runs if you end the conversation naturally. To guarantee it fires even when you close abruptly, add this to your project's `.claude/settings.local.json`:

```json
{
  "hooks": {
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[personal-assistant] Post-Session Checklist: 1. Corrections? → update preferences.md  2. Problem solved? → solutions.md + records/  3. Pattern repeated? → preferences.md  4. Temp files? → clean up'"
          }
        ]
      }
    ]
  }
}
```

## Structure

```
personal-assistant/
├── SKILL.md                    # Core engine + learning rules
├── README.md                   # This file
├── README.zh-CN.md             # 中文文档
├── .gitignore                  # Excludes user data, commits templates
└── knowledge/
    ├── preferences.md          # (user data)
    ├── preferences.example.md  # Template (committed)
    ├── environment.md          # (user data)
    ├── environment.example.md  # Template (committed)
    ├── solutions.md            # (user data)
    ├── solutions.example.md    # Template (committed)
    └── records/                # (user data — detailed fixes)
```

## How it learns

**By observing, not interrogating.** It never asks "what's your preference for X?" — it watches how you interact and infers.

| Signal | What it learns |
|--------|---------------|
| User says "不是" / "Actually..." / "Stop doing X" | Behavioral correction → writes rule immediately |
| User interrupts a tool call | Wrong approach → records the pattern |
| 1-5 character reply | User wants speed → matches density next time |
| Long structured request | User thought it through → follows format precisely |
| Shows energy on a topic | Interest area → notes for future context |
| Deflects or skips | Low priority → deprioritizes |

## Pair with OpenClaw

For the full stack:
- **OpenClaw Active Memory** → automatic memory injection engine
- **personal-assistant** → behavioral layer: how to talk, when to recall, what to learn

Memory stores the *what*. Personal-assistant handles the *how*.

## Acknowledgments

Inspired by **learn-me** and **tonic-self-learn** — early explorations in self-learning Claude Code skills that proved the concept.

## Language

Architecturally language-agnostic — templates, progressive loading, and trigger-word matching work in any language. In practice, development has been **Chinese-first**:

- Trigger words and correction signals are battle-tested in real Chinese conversations
- English trigger words are translated equivalents, not yet validated in daily use
- All knowledge records are written in Chinese
- Documentation is bilingual (EN / 中文)

If you use Claude Code primarily in English, the skill will work — but you may want to tune the trigger-word table to match how you naturally ask for recall.

## Requirements

- Claude Code (or compatible harness)
- No external dependencies
- Optional: OpenClaw for enhanced memory capabilities
