# Daily Connect Ideas

A living repository of daily AI + Amazon Connect use-case ideas, architectures, and implementation blueprints.

## Structure

```
.
├── ideas/
│   └── YYYY-MM-DD/
│       ├── README.md          # Day's overview
│       └── idea-name.md       # Individual idea write-up
├── templates/
│   └── idea-template.md       # Reusable markdown template
├── backlog/
│   └── raw-seeds.md           # Raw use-case seeds
├── .gitignore
└── README.md                  # This file
```

## How to Navigate

- **Browse by date:** Every day gets a folder under `/ideas/YYYY-MM-DD/`. Open any folder to see what was explored that day.
- **Use the template:** Copy `/templates/idea-template.md` when adding a new idea to ensure consistent structure.
- **Backlog:** Drop raw, half-formed seeds in `/backlog/raw-seeds.md`. Promote them to full ideas when they mature.
- **Search:** Use GitHub's repo search (or `grep -r`) to find ideas by channel, tool, or use-case keyword.

## Tags & Channels

Common tags you'll find in idea files:
- **Channel:** `inbound`, `outbound`, `SMS`, `WhatsApp`, `email`, `chat`
- **AI Agent:** `Lex`, `Bedrock`, `self-service`, `agent-assist`, `post-call`
- **Tool Stack:** `Amazon Connect`, `Amazon Lex`, `Amazon Bedrock`, `Amazon SNS`, `Amazon SQS`, `AWS Lambda`, `CloudWatch`, `Step Functions`

## Contributing a Daily Idea

1. Create a new folder: `ideas/YYYY-MM-DD/`
2. Copy `templates/idea-template.md` into the folder
3. Fill in each section — especially the Architecture Diagram and Think Big scaling note
4. Update `ideas/YYYY-MM-DD/README.md` with the day's index
5. Commit and push

---

*Last updated: 2026-05-28*
