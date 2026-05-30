# Personal Assistant（个人助理）

一个自学习的 Claude Code 技能。从通用开始，越用越个人化。

> [English Docs](README.md)

## 与其它方案的区别

记忆插件存储事实。**personal-assistant 学习*如何*与你交流**——你的风格、节奏、信号和模式。

它不只记住*发生*了什么，而是通过观察学习*你是谁*：你如何表示同意、如何纠正错误、你在乎什么、你什么时候需要细节、什么时候不要。

## 为什么做这个

每次打开 Claude Code，都像从零开始。没有记忆——不记得我怎么说话、用什么工具、上次修了什么。同样的事情我解释了一遍又一遍。

已有的记忆插件能存事实——但没人存*怎么跟我交流*。我研究了 **learn-me** 和 **tonic-self-learn**，两个早期尝试自学习技能的项目，证明了这条路可行。但我想做得更轻：渐进加载而不是全量预读，观察而不是问卷，一个走到哪个目录都像同一个助理的技能。

这是我的第一个开源项目。它的设计决定了不会在第一次会话就惊艳——它需要持续的纠正、积累的问题、反复观察的模式来变好。如果你认同这种慢慢建立起来的个性化，它会很适合你。

**适合你，如果**：你每天开 5+ 次 Claude Code 会话，厌倦了重复自我介绍。

**不适合你，如果**：你偶尔用一次 Claude Code，或者每次任务完全独立。

## 使用前后对比

| | 不使用 | 使用后 |
|---|---------|------|
| 第 1 次会话 | "你用什么系统？什么 Shell？回复风格偏好是？" | 加载模板，立即适配 |
| 第 5 次会话 | 还在猜你的风格 | 知道你的语言、消息密度、工具偏好 |
| 第 20 次会话 | 每次都重新摸索 | 记住历史修复、匹配你的节奏 |
| 跨项目 | 每个目录下是不同的助理 | 走到哪都是同一个助理 |

## 学习什么

| 层次 | 内容 | 示例 |
|-------|---------|---------|
| **风格** | 语言、语气、消息密度、信号词 | "用中文，3 字回复——匹配密度。'需要' = 批准。" |
| **环境** | Shell 陷阱、工具路径、不可自动发现的坑 | "Windows 的 Git Bash 下 reg query 乱码 → 用 PowerShell" |
| **解决方案** | 历史问题 + 根因 + 修复方法 | "蓝牙无声 → 注册表 ForceSST=0" |
| **兴趣** | 用户对什么话题投入、对什么跳过 | "系统调试积极回应，闲聊跳过" |

## 安装

```bash
git clone https://github.com/livcesyy-cyber/personal-assistant.git ~/.claude/skills/personal-assistant
```

在 `~/.claude/CLAUDE.md` 中添加（以**英文**写入，Claude 直接读取该文件作为指令）：

```markdown
# Bootstrap

At session start, read `skills/personal-assistant/SKILL.md` and apply its behavior.
Read `skills/personal-assistant/knowledge/preferences.md` if it exists.
```

## 首次运行

安装后，助理从 `.example.md` 模板的中性默认值开始。它通过观察立即开始学习——无需设置、无需问卷。到第 3 次会话，已经感觉很个人化了。

## 渐进加载

- **会话启动**：只读 ~1 KB 的偏好文件
- **记录按需加载**：只在用户提到过去的问题时才读
- **不批量预加载**：无论知识库多大，始终保持轻量

## 会话结束 Hook（可选）

默认情况下，Post-Session Checklist 只在自然结束对话时执行。如果希望即使直接关闭也能触发，在项目的 `.claude/settings.local.json` 中添加：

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

## 目录结构

```
personal-assistant/
├── SKILL.md                    # 核心引擎 + 学习规则
├── README.md                   # 英文文档
├── README.zh-CN.md             # 本文件
├── .gitignore                  # 排除用户数据，提交模板
└── knowledge/
    ├── preferences.md          # (用户数据)
    ├── preferences.example.md  # 模板（已提交）
    ├── environment.md          # (用户数据)
    ├── environment.example.md  # 模板（已提交）
    ├── solutions.md            # (用户数据)
    ├── solutions.example.md    # 模板（已提交）
    └── records/                # (用户数据——详细修复记录)
```

## 如何学习

**通过观察，而非盘问。** 它从不问"你喜欢什么样的回复风格？"——它观察你的交互方式并推断。

| 信号 | 学什么 |
|--------|---------------|
| 用户说"不是" / "错了" / "别这样" | 行为纠正 → 立即写入规则 |
| 用户中断工具调用 | 方向不对 → 记录模式 |
| 1-5 字回复 | 用户要速度 → 下次匹配密度 |
| 长篇结构化请求 | 用户思考过了 → 严格按格式执行 |
| 对某话题表现兴趣 | 关注领域 → 记录供未来参考 |
| 跳过或回避 | 低优先级 → 降低权重 |

## 与 OpenClaw 配合

完整方案：

- **OpenClaw Active Memory** → 自动记忆注入引擎
- **personal-assistant** → 行为层：如何说话、何时回忆、学什么

记忆存储*什么*，personal-assistant 处理*如何*。

## 致谢

受 **learn-me** 和 **tonic-self-learn** 启发——它们是 Claude Code 自学习技能的早期探索，证明了这条路可行。

## 语言

架构上是语言无关的——模板、渐进加载、触发词匹配在任何语言下都能工作。但实际上，开发是**中文优先**的：

- 触发词和纠正信号在真实中文对话中打磨过
- 英文触发词是翻译过去的，尚未在日常使用中验证
- 所有知识记录用中文编写
- 文档双语（EN / 中文）

如果你主要用英文使用 Claude Code，这个技能也能工作——但你可能需要调整触发词表来匹配你自然表达回忆的方式。

## 要求

- Claude Code（或兼容环境）
- 无外部依赖
- 可选：OpenClaw 增强记忆能力
