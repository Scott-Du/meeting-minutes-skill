# meeting-minutes · 会议纪要整理

![GitHub stars](https://img.shields.io/github/stars/Scott-Du/meeting-minutes-skill?style=flat-square)
![License](https://img.shields.io/github/license/Scott-Du/meeting-minutes-skill?style=flat-square)
![Skill](https://img.shields.io/badge/Skill-Codex-111111?style=flat-square)
![Output](https://img.shields.io/badge/Output-DOCX-2B579A?style=flat-square)
![Markdown First](https://img.shields.io/badge/Markdown--First-Minutes-0A7CFF?style=flat-square)

> English: [README.en.md](./README.en.md) · 如果你是 AI Agent，请阅读：[README.agent.md](./README.agent.md)

`meeting-minutes` 是一个面向 Codex 的会议纪要整理 Skill。它把会议转写稿、访谈记录、讨论材料整理成正式、清晰、可存档的会议纪要。

核心取舍很简单：**先确认 Markdown，再生成 Word 正式版**。这适合需要先校对事实、统一措辞、确认行动项，再交付 `.docx` 归档文件的会议材料。

## 快速开始

如果你是人类，直接在 Codex 里说：

```text
帮我安装 meeting-minutes。请从 https://github.com/Scott-Du/meeting-minutes-skill 安装到我的 Codex skills 目录的 meeting-minutes 文件夹，安装后检查 SKILL.md 和 assets/meeting-minutes-template.docx 是否存在。
```

已经安装过的话，可以说：

```text
帮我更新 meeting-minutes。请进入 meeting-minutes skill 目录执行 git pull，然后告诉我当前最新 commit。
```

安装后触发：

```text
使用 meeting-minutes 整理我上传的会议转写稿，先输出 Markdown 确认版。
用 meeting-minutes 把这份客户沟通记录整理成正式会议纪要。
基于刚确认的 Markdown，用默认模板生成 Word 正式版。
```

如果你是 AI Agent，请阅读：[README.agent.md](./README.agent.md)。

## 适用场景

适合：

- 会议录音转写稿、内部会议记录、访谈纪要
- 客户沟通、产品需求讨论、项目复盘
- 需要先确认内容，再生成正式 `.docx` 的纪要工作

不适合：

- 未经用户授权的敏感会议材料处理
- 不需要事实核对、只想即时生成最终文档的场景
- 需要逐字保留完整口语稿的转写归档

## 工作流

1. 阅读用户上传或粘贴的会议材料。
2. 提炼会议主题、时间、参与方、关键结论、讨论要点、行动项和待确认事项。
3. 先输出 Markdown 确认版，并用 `【待确认】` 标出影响正式纪要的信息缺口。
4. 根据用户反馈修订 Markdown。
5. 用户确认后，复制 `assets/meeting-minutes-template.docx` 并填入正式内容。
6. 生成文件名包含会议主题和日期的 Word 正式版。

正式生成 Word 时，Skill 会优先复用模板中的封面结构、页眉、页脚、标题、正文和表格样式。

## 产物

一次任务通常包含：

```text
会议纪要标题-YYYYMMDD/
├── 会议纪要标题-YYYYMMDD.md
└── 会议纪要标题-YYYYMMDD.docx
```

仓库结构：

```text
meeting-minutes-skill/
├── SKILL.md
├── README.md
├── README.en.md
├── README.agent.md
├── LICENSE
├── CONTRIBUTING.md
├── agents/
│   └── openai.yaml
└── assets/
    └── meeting-minutes-template.docx
```

## 隐私与脱敏

公开仓库中的 Word 模板包含公开公司署名和虚构会议示例，用于展示版式与成文效果；不包含真实客户材料、账号、密钥或个人联系方式。

使用时请不要把真实转写稿、客户纪要、生成的 `.docx` 成品或其他敏感材料提交到仓库。

## License

MIT
