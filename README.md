# Joblumi MCP: German CV and job tools for AI assistants

Free MCP server for job hunting in Germany. Connect Claude, ChatGPT, Cursor, VS Code or any MCP client and get a German ATS CV score, a German CV and DIN 5008 cover letter as Word or A4 PDF, job ad checks and English-friendly jobs from company career pages.

- **Address:** `https://joblumi.com/api/mcp` (Streamable HTTP)
- **No account, no API key, no login**
- **No AI on our side:** your assistant writes, Joblumi checks, scores and formats with fixed rules for the German job market
- Listed in the official MCP Registry as `com.joblumi/career-mcp`

Website and live demo: [joblumi.com/mcp](https://joblumi.com/mcp/?utm_source=github&utm_medium=readme)

## Connect in one minute

**Claude (claude.ai, Desktop, mobile)**
Settings → Connectors → Add custom connector → name it `Joblumi` → paste `https://joblumi.com/api/mcp`. On Team and Enterprise plans an owner may need to allow custom connectors.

**Claude Code**

```sh
claude mcp add --transport http joblumi https://joblumi.com/api/mcp
```

**ChatGPT**
Settings → Connectors → add a custom MCP server and paste the address. On some plans, turn on developer mode under Advanced settings first.

**Cursor** (`.cursor/mcp.json`), see [examples/cursor-mcp.json](examples/cursor-mcp.json)

```json
{ "mcpServers": { "joblumi": { "url": "https://joblumi.com/api/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`), see [examples/vscode-mcp.json](examples/vscode-mcp.json)

**Clients that only speak stdio**, see [examples/claude-desktop-config.json](examples/claude-desktop-config.json) (uses `mcp-remote`)

## Tools

| Tool | What it does |
|---|---|
| `list_cv_templates` | The 10 ATS-tested German CV designs with fonts and styling guidance |
| `grade_german_cv` | German ATS score 0 to 100, band A to D, top fixes, mixed-language check |
| `build_german_cv` | German CV as Word file and A4 PDF behind one private link |
| `check_job_ad` | Hidden German language level with verbatim quote, contract type, visa and relocation signals |
| `match_cv_to_job` | Match score, found and missing keywords, German knockouts |
| `tailor_checklist` | Honest, field-by-field plan to tailor a CV to a job ad |
| `lint_cover_letter` | Checks clichés, AI phrases, one-page DIN 5008 fit and claims not backed by the CV |
| `build_cover_letter` | DIN 5008 Form A cover letter as Word file and A4 PDF |
| `find_matching_jobs_for_cv` | Up to 6 English-friendly jobs from company career pages in Germany |
| `job_alert_link` | Ready job alert link for a city or English-only roles |
| `market_briefing` | Job count, top employers, salary benchmark and ghost-job risk for a city and role |

## Try these prompts

- "Grade my CV with Joblumi for Germany, then fix the top three points with me."
- "Use Joblumi to turn my CV below into a German CV in English and give me the Word file."
- "Find English-friendly data analyst jobs in Berlin for my CV."
- "Use Joblumi to build a DIN 5008 cover letter in English for this job from my CV below. Ask me for anything that is missing instead of guessing."

## Privacy

- No sign-up and no API key.
- Documents open behind a private link that expires after 60 minutes.
- Joblumi flags details that are not expected in German applications (photo, birth date, marital status, religion, health) and asks before removing them.
- Full details: [joblumi.com/privacy](https://joblumi.com/privacy/)

## About this repository

This repository holds the documentation, client configs and the registry entry ([server.json](server.json)). The server itself is hosted by Joblumi; its source code and scoring rules are not part of this repository. The MIT license covers the docs and configs in this repository only; it does not cover the hosted Joblumi server or its scoring rules.

Questions or problems: write to us via [joblumi.com](https://joblumi.com/?utm_source=github&utm_medium=readme).

Made in Frankfurt for people who look for work in Germany.
