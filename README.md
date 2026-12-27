# AI Marketing Director

**A reusable, project aware marketing workspace for founders, developers, and AI coding assistants.** It combines a project profile, modular marketing frameworks, and practical playbooks to help turn context into focused marketing work.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## What is included

- `AGENTS.md` — operating instructions for AI coding assistants.
- `config/project-profile.template.md` — explained template for your product, audience, market, and goals.
- `brains/` — reusable frameworks for positioning, copywriting, growth, offers, and storytelling.
- `playbooks/` — practical workflows for launches, content calendars, ad creatives, and retention.
- `outputs/` — local space for generated work; private deliverables are ignored by Git.

## Quick start

### 1. Clone

```sh
git clone https://github.com/mehdy19/ai-marketing-director.git {{PROJECT_DIRECTORY}}
cd {{PROJECT_DIRECTORY}}
```

Replace `{{PROJECT_DIRECTORY}}` with a folder name for your project.

### 2. Create your project profile

```sh
cp config/project-profile.template.md config/project-profile.md
```

On Windows PowerShell:

```powershell
Copy-Item config/project-profile.template.md config/project-profile.md
```

Replace the placeholders with verified details. Use `Unknown` for missing facts and label assumptions. The local profile is ignored by Git so your project details do not get published with your fork.

### 3. Set up environment variables if needed

Copy `.env.example` to `.env` only when a tool or integration you choose requires environment variables. Add the variable names and values documented by that tool. Keep real credentials in `.env` or a secret manager; `.env` is ignored by Git. This template assumes no particular provider or payment service.

### 4. Run a first dry run

In your AI coding assistant, ask:

> Read `AGENTS.md`, `config/project-profile.md`, the relevant files in `brains/`, and one relevant playbook. Based on my profile, draft a practical marketing plan. Label assumptions and unknowns. This is a dry run: do not publish, send messages, spend money, or change external systems.

Review the draft for accuracy and fit. Ask for revisions before treating it as final.

### 5. Save finalized work

Save approved campaigns, calendars, and copy decks to `outputs/YYYY-MM-DD-topic.md`. These files stay local unless you intentionally change the ignore rules.

## Customize for your project

Start with the project profile and select the relevant frameworks and playbooks. Add only evidence you can support, and adapt market, language, currency, channels, and constraints to your project. Do not put credentials or personal customer data in tracked files.

## Repository layout

```text
.
├── AGENTS.md
├── README.md
├── LICENSE
├── .env.example
├── .gitignore
├── brains/
├── config/
│   ├── project-profile.template.md
│   └── project-profile.md       # local only; ignored by Git
├── playbooks/
└── outputs/                     # ignored except .gitkeep and sample files
```

## Contributing

Improvements to the reusable frameworks, playbooks, and documentation are welcome. Keep examples generic, avoid real credentials or private customer information, and explain the intended use of changes in your pull request.

## License

Released under the [MIT License](LICENSE).
