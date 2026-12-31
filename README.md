<div align="center">
  <img src="./assets/brand-logo.png" alt="Aetheris Logo" width="84" />

  <h1>Aetheris v4.0 — Local-First AI Automation Control Plane</h1>

  <p>
    <strong>A private, local-first AI workspace uniting 77 specialized agents, 328 workflow skills, 99 slash commands, 22 rule sets, a live prompt workbench, an interactive playground, and one-click client bundle exports.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/aetheris/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Faetheris-10B981?style=for-the-badge&labelColor=0F172A" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/aetheris">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Faetheris-F59E0B?style=for-the-badge&labelColor=0F172A" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Node.js-%3E%3D%2018-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=10B981" alt="Node.js" />
    <img src="https://img.shields.io/badge/Local--First-127.0.0.1%3A4820-10B981?style=for-the-badge&labelColor=0F172A" alt="Local-First" />
    <img src="https://img.shields.io/badge/Models-Ollama%20%7C%20OpenAI%20%7C%20Claude-F59E0B?style=for-the-badge&labelColor=0F172A" alt="Multi-Provider" />
    <img src="https://img.shields.io/badge/Zero%20Docker-Instant%20Start-0F172A?style=for-the-badge&logoColor=FFFFFF" alt="Zero Docker" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/aetheris/">
    <img src="./assets/aetheris-demo.gif" alt="Aetheris v4.0 live workspace walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live Control Plane preview — <a href="https://annorisfdez.github.io/aetheris/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**Aetheris v4.0** is a local-first AI command center that organizes **77 specialized AI agents**, **328 workflow skills**, **99 slash commands**, and **22 rule sets** inside a fast browser interface running on `http://127.0.0.1:4820`. It provides a command palette (`Cmd+K`), an interactive prompt workbench with token and line metrics, a live agent playground supporting local **Ollama**, **Anthropic**, **OpenAI**, and offline **Dry-Run** inspection, plus a client bundle builder for exporting portable `.aetheris.json` configurations.

---

## What Problem It Solves

Agencies, engineering teams, and small businesses waste hours hunting for system prompts across scattered notes, docs, and chat threads—while cloud dashboards introduce recurring seat fees and external telemetry. **Aetheris** centralizes reusable AI prompts, workflows, and validation rules into one structured, searchable, Git-native local interface with zero Docker containers and zero background tracking.

---

## Who It's For

- **Small and medium businesses (SMBs)** automating customer support, lead qualification, operations, and content workflows.
- **AI agencies and consultants** packaging repeatable sets of agents, skills, and rule sets into portable client bundles.
- **Software engineers and prompt designers** reviewing code, running security audits, tuning prompts, and testing models locally.

---

## Key Features

- **Command Hero & 3D Companion Avatar:** Quick launch buttons for **Open Playground**, **`+ New Agent`**, and **Build Bundle**, paired with an interactive 60 FPS cursor-tracking mascot.
- **Searchable 77-Agent Catalog:** Filter by category (`Design`, `Reviewers`, `Architects`, `Build`, `Security`), search instantly with `Cmd+K`, pin favorites, inspect model tiers (`opus`, `sonnet`, `haiku`), and copy prompts in one click.
- **Prompt Workbench & Validation:** Inspect live token, line, and character counts, inject objective and business context variables, and validate prompt schemas cleanly.
- **Built-in Live Agent Playground:** Auto-detects local **Ollama (`127.0.0.1:11434`)**, **Anthropic**, or **OpenAI** providers, with a deterministic **Offline Dry-Run Inspector** for zero-cost testing.
- **1-Click Bundle Builder:** Select specific agents, skills, and rule sets for a clinic, agency, e-commerce brand, or software repo and export them as a portable `.aetheris.json` bundle.
- **Zero-Docker Local Execution:** Starts in seconds with `Node.js >= 18` and zero external requests in preview mode.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Runtime** | Node.js `>= 18` (zero Docker, zero database setup) |
| **Local Control Plane** | Lightweight HTTP server on `http://127.0.0.1:4820` |
| **Frontend UI** | Static HTML5, CSS3 Bento layout, and interactive Vanilla JS |
| **Prompt Assets** | Git-native Markdown & JSON (agents, skills, commands, rules) |
| **Model Providers** | Ollama (local), OpenAI, Anthropic, and Offline Dry-Run Inspector |
| **Hosting** | GitHub Pages (`main` branch static preview) |

---

## Live Demo

Explore the live interactive workspace here: **[https://annorisfdez.github.io/aetheris/](https://annorisfdez.github.io/aetheris/)**

**What to try:**
1. Press **`Cmd+K`** (or use the filter tabs) to browse the **77 specialized AI agents** across Design, Security, Architecture, and Review roles.
2. Open any agent in the **Prompt Workbench** to inspect live token counts and test context injection.
3. Switch to the **Agent Playground** and **Bundle Builder** to preview dry-run execution and assemble a custom `.aetheris.json` setup.

---

## How to Install & Run Locally

```bash
git clone https://github.com/annorisfdez/aetheris.git
cd aetheris
npm start
```

Open **`http://127.0.0.1:4820`** in your browser. Press **`Cmd+K`** for the Command Palette, **`1`–`7`** to switch views, or **`?`** to view keyboard shortcuts.

> **Note:** The public repository runs in preview mode (`AETHERIS_EDITION=preview`) with zero external requests and zero API keys required.

---

## Key Screenshots

### Command Hero & Agent Catalog

| Command Hero & 3D Companion Avatar | 77 Specialized AI Agents Grid |
| :---: | :---: |
| <img src="./assets/screenshots/01-hero-3d-avatar.png" alt="Aetheris Command Hero and 3D Companion Avatar" width="420" /> | <img src="./assets/screenshots/02-agents-grid.png" alt="Aetheris 77 Specialized AI Agents Grid" width="420" /> |

### Prompt Workbench, Playground & Bundle Builder

| Live Prompt Workbench | Built-in Agent Playground |
| :---: | :---: |
| <img src="./assets/screenshots/03-prompt-workbench.png" alt="Aetheris Live Prompt Workbench" width="420" /> | <img src="./assets/screenshots/04-agent-playground.png" alt="Aetheris Live Agent Playground" width="420" /> |

<div align="center">
  <p><strong>1-Click Project &amp; Client Bundle Builder</strong></p>
  <img src="./assets/screenshots/05-bundle-builder.png" alt="Aetheris Bundle Builder" width="680" />
</div>

---

## What I Learned Building It

- **Designing local-first developer UX:** Keeping startup under three seconds with native `Node.js` and plain Markdown/JSON files makes browsing and editing prompts noticeably faster than cloud dashboards.
- **Building a safe preview boundary:** Supporting both an interactive GitHub Pages static preview and a local server preview mode cleanly demonstrates every panel without requiring user credentials.
- **Token-aware prompt inspection:** Displaying real-time character, line, and estimated token counts inside the workbench helps keep multi-agent system prompts disciplined and cost-effective.
- **Keyboard-first productivity:** Adding `Cmd+K` search, numeric tab shortcuts, and card-level quick copy turns a large prompt library into a daily command tool.

---

## Project Status & Future Improvements

**Current status:** v4.0 is live on GitHub Pages and runnable locally on `http://127.0.0.1:4820` with the full interactive UI, 77-agent catalog preview, workbench, playground, and bundle builder.

**Planned improvements:**
- Side-by-side **prompt diffing** inside the Live Agent Playground.
- Saved **multi-agent preset chains** for recurring agency and SMB workflows.
- One-click **`.aetheris.json` bundle import validation** and schema reporting.
- Local **evaluation scorecards** for benchmarking agent output consistency across models.
