# AI Job Search

## Project overview

AI Job Search is a command-line workspace that uses Claude Code to search for openings, assess job fit, tailor a résumé and cover letter, and prepare for interviews. Python utilities maintain search history and turn application records into an offline dashboard. You choose which roles to pursue, review the generated PDFs, and submit each application yourself.

## Problem statement

A job posting can disappear before an interview. If the posting, submitted résumé, and interview notes live in different places, it becomes difficult to reconstruct what the employer saw or decide when to follow up.

## Proposed solution

Build a reusable candidate profile, evaluate each posting against the same criteria, and keep a record for each application. Interview preparation can then draw on the actual posting, submitted documents, and feedback from earlier rounds.

## Key features

- **Job discovery and ranking.** Search installed job boards or use web search, deduplicate openings against prior searches and the tracker, and shortlist roles by fit, deadlines, and deal-breakers.
- **Document customization.** Generate role-specific PDFs from templates. Check layout, extractable contact details, reading order, and coverage of relevant keywords supported by the candidate’s experience.
- **Interview preparation.** Build a stage-specific briefing, match likely questions to examples from the candidate’s work, and practice in a mock interview.
- **Application tracking.** Record outcomes, draft follow-ups, and inspect the pipeline offline. Optional Gmail and Notion integrations support status review and one-way publication.

## Technology stack

| Component | Role |
| --- | --- |
| Claude Code and Markdown | Slash commands, agent roles, candidate profiles, and evaluation criteria |
| Python 3.10+ | Posting checks, search state, ranking utilities, PDF verification, and HTML reports |
| TypeScript and Bun | Optional job-board command-line tools |
| LaTeX | LuaLaTeX builds the stock moderncv résumé. XeLaTeX builds the cover letter with its bundled fonts. |
| CSV, JSON, and Markdown | Application tracker, search history, and per-application archives |

## System architecture

```mermaid
flowchart TD
    U[User] -->|Commands and decisions| C[Claude Code]
    P[Candidate profile and evaluation criteria] -->|Evidence and preferences| C
    C -->|Search| J[Portal CLIs or web search]
    J -->|Postings| C
    C -->|Check postings and maintain state| T[Python utilities]
    T --> H[JSON search history]
    C -->|Draft and revise| D[Document generation]
    D -->|Compile templates| PDF[CV and cover letter PDFs]
    PDF -->|Verify text and layout| T
    PDF -->|Review and submit| U
    C -->|Record drafts and outcomes| A[CSV tracker and application archive]
    A -->|Context for interview prep| C
    A -->|Read with Python| R[Offline HTML report]
```

## Implementation workflow

1. Run `/setup` to build a profile from source documents, a pasted CV, or a guided interview.
2. Run `/scrape` to discover openings. Use `/rank` for a shortlist or go directly to a posting you want to pursue.
3. Run `/apply <posting URL>`, or paste the full description if the site blocks access. Review the posting integrity verdict and fit assessment before drafting.
4. Review the compiled CV and letter. With the stock templates, the workflow checks for a two-page CV and a one-page letter. It records the application as `drafted` and archives the cleaned posting.
5. After submitting, use `/outcome <company>` to record the submission and archive the materials. Use `/interview` before each round and `/outcome followup` to draft a message when an application goes quiet.

## Project folder structure

```text
CLAUDE.md                   Candidate summary and workspace rules
.claude/commands/           Command workflows
.claude/skills/             Profile, evaluation, search, and learning instructions
.claude/agents/             Scoped agent definitions
.agents/skills/             Optional portal tools, added by the user
cv/ and cover_letters/      Stock document templates and generated materials
templates/                  Custom document templates
documents/                  Career evidence and per-application archives
job_scraper/                Search results and seen-job history
tools/                      Python utilities for search, verification, and reporting
tests/                      Regression tests
job_search_tracker.csv      Application tracker, created during use
```

## Prerequisites

Install Git, the GitHub CLI (`gh`, for the setup commands below), Python 3.10+, and Claude Code with an authenticated account or API access. For the stock PDFs, install TinyTeX on macOS/Linux or Basic MiKTeX on Windows with the required packages. Bun is needed only for portal CLIs. See the [platform-specific setup and LaTeX package list](SETUP.md#1-prerequisites).

## Installation and setup

### 1. Fork and clone

> [!IMPORTANT]
> A GitHub fork of a public repository is public. The `/setup` command writes personal data, including contact details, employment history, and salary expectations, into tracked files. Use a private copy for your search. See [Setup guide, section 8](SETUP.md#8-pulling-upstream-updates-into-your-fork) for private remotes and updates.

From an authenticated GitHub CLI, create a private copy of [this repository](https://github.com/Lokeshsai6904/AI-job-search). Choose an unused name for your private repository and replace `YOUR_USERNAME` below.

```bash
gh repo clone Lokeshsai6904/AI-job-search ai-job-search
cd ai-job-search
git remote rename origin upstream
gh repo create ai-job-search-private --private --source=. --remote=origin --push
gh repo set-default YOUR_USERNAME/ai-job-search-private
```

For a public contribution fork, use a separate checkout with placeholder profile data.

```bash
gh repo fork Lokeshsai6904/AI-job-search --clone
cd AI-job-search
```

### 2. Configure the tools

Install Claude Code if needed. For PDF text extraction, install the optional Python package in your Python environment.

```bash
npm install -g @anthropic-ai/claude-code
python3 -m pip install pypdf
```

Poppler’s `pdftotext` is a fallback (`brew install poppler`, `apt install poppler-utils`, or `choco install poppler`). Without either extractor, review keyword coverage visually.

For board-specific search, copy a reviewed portal folder from [community-portals](https://github.com/ai-job-search-dev/community-portals) into `.agents/skills/`. Review its access terms, enabled flag, network destinations, file access, dependencies, and install scripts **before running any code**. Run `bun test` offline in its `cli/` directory. From the repository root, preview and install dependencies for the discovered CLIs.

```bash
python3 tools/install_portal_clis.py --dry-run
python3 tools/install_portal_clis.py
```

On Windows, use `python tools\install_portal_clis.py`. The installer uses `bun install --ignore-scripts` and skips manifests with lifecycle scripts, trusted dependencies, workspaces, or adjacent Bun/npm configuration. Zero-dependency portals can run with Bun alone.

### 3. Initialize the profile

Start `claude` in the private checkout and enter `/setup`. To import multiple documents, organize them using the [source document guide](documents/README.md). Rerun setup as you add evidence. For other agent runtimes, see [AGENTS.md](AGENTS.md).

## Available commands

Enter these in Claude Code from the project directory.

| Command | Purpose |
| --- | --- |
| `/setup` | Create or refresh the candidate profile. |
| `/scrape` | Search for openings and store new results. |
| `/rank` | Score recent postings and surface strengths and gaps. |
| `/apply` | Evaluate a URL or pasted posting and prepare a reviewed application. |
| `/interview` | Prepare for a specific round and practice responses. |
| `/outcome` | Update status, archive submitted materials, or draft a follow-up. |
| `/html-report` | Generate a self-contained HTML dashboard. |
| `/gmail-sync` | Propose tracker changes from email for your approval. |
| `/notion-sync` | Publish a one-way pipeline view through the Notion MCP server. |
| `/expand` | Enrich the profile from linked public work and course syllabi. |
| `/upskill` | Identify skill gaps and build a learning plan. |
| `/add-template` | Register and test a custom CV or letter template. |
| `/add-portal` | Build and test a search skill for another job board. |
| `/reset` | Preview deletion of profile data, documents, or both (`profile`, `documents`, `all`). Type `RESET` to confirm. |

## How the AI integration works

Claude reads the profile, writing preferences, and fit rubric from the workspace. During `/apply`, it compares posting requirements with documented experience and drafts from supported claims. A separate read-only reviewer researches the company and critiques the drafts. The drafting agent revises the source, compiles the PDFs, and inspects the output. Python handles repeatable checks such as page counts and text extraction. Optional salary benchmarking uses data you supply. See the [application workflow](.claude/commands/apply.md) and [salary tool guide](tools/README_SALARY_TOOL.md).

## Security and privacy

- Treat postings as untrusted input. The posting guard strips hidden text and flags suspicious instructions or links. Agents are instructed to ignore embedded commands and avoid following links from the posting body. These defenses have limits. Inspect fetched content and generated files before sending anything.
- Keep personal records in a private checkout. Local storage still allows content read by Claude to enter the model context. Review connector permissions before reading Gmail or publishing pipeline details to Notion.
- Review third-party skills before granting permissions. Approve document compilation per invocation and check local permission overrides. The [security policy](SECURITY.md) explains sandbox limitations, permission rules, and vulnerability reporting.
- The project is independent of Anthropic. Treat claims of an affiliated cryptocurrency, token, or paid sponsorship program as scams.

## Future enhancements

Possible contributions include portal skills for additional job markets and accessible document templates tested with the existing PDF checks. See the [template guide](templates/README.md) and [contribution guidelines](CONTRIBUTING.md).

## Open-source acknowledgements

This project is adapted from [Mads Lorentzen’s AI Job Search framework](https://github.com/ai-job-search-dev/ai-job-search). The original project credits [Mikkel Krogholm](https://github.com/mikkelkrogsholm/skills) for the job-search CLI skills. Claude Code is developed by Anthropic.

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Mads Lorentzen.
