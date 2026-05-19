# meeting-minutes · Formal Meeting Minutes

![GitHub stars](https://img.shields.io/github/stars/Scott-Du/meeting-minutes-skill?style=flat-square)
![License](https://img.shields.io/github/license/Scott-Du/meeting-minutes-skill?style=flat-square)
![Skill](https://img.shields.io/badge/Skill-Codex-111111?style=flat-square)
![Output](https://img.shields.io/badge/Output-DOCX-2B579A?style=flat-square)
![Markdown First](https://img.shields.io/badge/Markdown--First-Minutes-0A7CFF?style=flat-square)

> 中文版: [README.md](./README.md) · If you are an AI Agent, read: [README.agent.md](./README.agent.md)

`meeting-minutes` is a Codex skill for turning meeting transcripts, interview notes, and discussion materials into formal meeting minutes.

The key tradeoff is simple: **confirm Markdown first, then generate the final Word document**. This works well when the user needs to review facts, wording, action items, and open questions before producing an archival `.docx`.

## Quick Start

If you are a human, ask Codex directly:

```text
Install meeting-minutes for me. Install it from https://github.com/Scott-Du/meeting-minutes-skill into the meeting-minutes folder under my Codex skills directory, then verify that SKILL.md and assets/meeting-minutes-template.docx exist.
```

If it is already installed:

```text
Update meeting-minutes for me. Go to the meeting-minutes skill directory, run git pull, and tell me the latest commit.
```

Then trigger it with:

```text
Use meeting-minutes to organize my meeting transcript. Start with a Markdown confirmation draft.
Turn this customer discussion record into formal meeting minutes with meeting-minutes.
Based on the confirmed Markdown draft, generate the final Word document with the default template.
```

If you are an AI Agent, read: [README.agent.md](./README.agent.md).

## When To Use It

Use it for:

- Meeting transcripts, internal meeting notes, and interview records
- Customer discussions, product requirement reviews, and project retrospectives
- Workflows that need confirmation before generating the final `.docx`

Avoid it for:

- Sensitive meeting materials that the user has not authorized for processing
- Cases where no fact-checking or confirmation pass is needed
- Verbatim transcript archiving where every spoken word must be preserved

## Workflow

1. Read the user's uploaded or pasted meeting material.
2. Extract the meeting topic, time, participants, key conclusions, discussion points, action items, and open questions.
3. Produce a Markdown confirmation draft first, marking important gaps with `【待确认】`.
4. Revise the Markdown draft based on user feedback.
5. After confirmation, copy `assets/meeting-minutes-template.docx` and fill in the final content.
6. Generate a Word file whose name includes the meeting topic and date.

When generating Word output, the skill reuses the template's cover, header, footer, heading, body, and table styles.

## Artifacts

A run usually creates:

```text
MeetingTitle-YYYYMMDD/
├── MeetingTitle-YYYYMMDD.md
└── MeetingTitle-YYYYMMDD.docx
```

Repository structure:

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

## Privacy

The public Word template includes public company attribution and fictional sample minutes to demonstrate the layout and writing style. It does not include real customer materials, login credentials, private authentication material, or personal contact details.

Do not commit real transcripts, customer meeting minutes, generated `.docx` outputs, or other sensitive material to this repository.

## License

MIT
