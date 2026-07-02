# Hi, I'm Go Geon

Business student building practical AI safety, developer, and data-driven research tools with Python and TypeScript.

## Start Here

| Project | Best first look | Why it is worth opening |
| --- | --- | --- |
| [VibeProof](https://github.com/gogun-rgb/vibeproof) | AI repository preflight scanner | Clear security boundary, CLI-first workflow, monorepo structure, tests, and a web UI. |
| [Repo Health Inspector](https://github.com/gogun-rgb/repo-health-inspector) | Portfolio-readiness CLI | Small Python package with explicit scoring rules, reports, tests, and packaging metadata. |
| [MCP Permission Checklist Generator](https://github.com/gogun-rgb/mcp-permission-checklist-generator) | Permission-risk UX | Beginner-friendly security checklist with deterministic scoring and optional AI explanation. |
| [AlphaTalk Lab](https://github.com/gogun-rgb/alpha-talk-lab) | Data-driven research app | FastAPI and Next.js project that turns investment questions into testable hypotheses. |

What I want reviewers to notice first:

- Each project should run without paid AI services whenever the core workflow can be deterministic.
- READMEs call out setup, test, fallback, and security boundaries instead of only listing features.
- I prefer small, inspectable systems over broad demos with unclear execution paths.

## About Me

- I am a Business Administration student at Jeonnam National University, exploring how practical software can make AI-assisted work safer, more transparent, and easier to use.
- My background is not computer science, so I try to learn by building small tools that actually run, can be tested, and can be explained clearly.
- I am interested in trustworthy AI automation, agent permission tools, developer tools, local-first applications, and data-driven research workflows.
- I use Python and TypeScript together, with attention to tests, CI, documentation, reproducible results, and maintainable project structure.
- I prefer user convenience and stable execution before adding unnecessary internal complexity.
- I try to keep AI-assisted work auditable by separating deterministic logic, validation, and user-facing explanations.
- Most of my projects are written as learning artifacts: the README, tests, Issues, Pull Requests, and Releases are part of the work.

## What I Build Around

- AI safety and trustworthy automation
- AI agent permission and policy tools
- Developer tools that make review and maintenance easier
- Data-driven research tools with transparent assumptions
- Practical local-first applications that can run without unnecessary services
- Python and TypeScript projects with visible setup, test, and CI paths

## Featured Projects

### [VibeProof](https://github.com/gogun-rgb/vibeproof)

A static preflight scanner for public GitHub repositories and local folders.
It flags risky install hooks, agent instructions, MCP permissions, container settings, direct dependency risk, and secret-like text before an AI coding tool runs repository code.

`TypeScript monorepo` | `CLI and web app` | `static scanner rules` | `evidence-backed findings` | `Vitest/Playwright` | `CI`

### [AlphaTalk Lab](https://github.com/gogun-rgb/alpha-talk-lab)

A research tool that turns natural-language investment questions into transparent comparisons using real market data, news metadata, calculated indicators, and testable hypotheses.
It separates data, observations, hypotheses, counterarguments, and validation methods instead of presenting results as investment advice.

`Next.js` | `FastAPI` | `Pandas/NumPy/yfinance` | `Recharts` | `frontend and backend CI`

### [MCP Permission Checklist Generator](https://github.com/gogun-rgb/mcp-permission-checklist-generator)

A rule-based security tool that reviews MCP permissions and recommends least-privilege alternatives, approval steps, and audit logs.
The core checklist works without an API key; optional OpenAI explanation is server-side, masked, and kept separate from the deterministic risk engine.

Live demo: [mcp-permission-checklist-generator.onrender.com](https://mcp-permission-checklist-generator.onrender.com)

`React` | `Express` | `deterministic risk engine` | `secret masking` | `Docker deployment path` | `CI checks`

### [AI Shorts Edit Inspector](https://github.com/gogun-rgb/ai-shorts-edit-inspector)

A local-first short-form video review tool using FFmpeg, Whisper, and PySceneDetect to identify silence, long scenes, rapid cuts, and subtitle gaps.
It keeps review tied to real media timestamps with an interactive findings timeline, video seeking, and JSON/CSV exports.

`Python` | `FastAPI` | `FFmpeg/Whisper/PySceneDetect` | `frontend and backend tests` | `GitHub Actions CI`

### [AI Hype Radar](https://github.com/gogun-rgb/ai-hype-radar)

A repository analysis tool that combines GitHub and optional Reddit signals to estimate hype, practical readiness, risk, confidence, and data coverage.
It uses deterministic scoring, missing-data weight normalization, optional OpenAI summaries, API fallback behavior, and Demo Mode.

`Next.js` | `TypeScript` | `GitHub/Reddit signals` | `Vitest/Playwright` | `coverage and CI`

### [Repo Health Inspector](https://github.com/gogun-rgb/repo-health-inspector)

A Python CLI that evaluates repository documentation, testing, structure, security signals, and maintenance readiness.
It supports local and remote repository analysis, transparent rule-based scoring, and Markdown/JSON reports for review or automation.

`Python CLI` | `GitHub API` | `Markdown/JSON reports` | `Python 3.11-3.13 CI` | `package build validation`

## Other Projects

- [AI Permission Policy Simulator](https://github.com/gogun-rgb/ai-permission-policy-simulator): A safe simulation environment for testing AI agent permission policies and dangerous tool actions.
- [AI Work Rollback Logbook](https://github.com/gogun-rgb/ai-work-rollback-logbook): A local-first tool for reviewing, recording, and safely rolling back changes made by AI coding agents.

## Technical Focus

- **Languages:** Python, TypeScript
- **Frontend:** React, Next.js, Tailwind CSS, Recharts
- **Backend:** FastAPI, Express
- **Data:** Pandas, NumPy, SQLite, Prisma, yfinance
- **Testing:** pytest, Vitest, Playwright
- **Tools:** Docker, GitHub Actions, FFmpeg

## Current Focus

- Improving a small number of representative projects instead of continuously creating unfinished demos
- Making projects easier to install, run, and understand
- Adding real user feedback and deployment experience
- Learning Python packaging, testing, CI, application security, and data analysis
- Keeping user-facing features complete while reducing unnecessary internal complexity
- Documenting development through Issues, Pull Requests, CI, and Releases

## Repository Habits

- Keep setup, run, and test instructions close to the project root
- Add CI once the local workflow is stable enough to repeat
- Prefer rule-based fallback paths when a feature should work without a paid API
- Avoid screenshots, GIFs, and demo links until the real files or deployments are confirmed
- Use small, reviewable changes instead of hiding project direction inside large rewrites

## Development Principles

I prioritize user convenience, complete functionality, and reliable execution.
Once those are secured, I prefer the simplest implementation that remains easy to understand, test, and maintain.
Clear behavior matters more to me than broad claims.

I also try to keep project claims verifiable: if a deployment, screenshot, release, or CI workflow is not confirmed, I would rather leave it out than overstate it.
