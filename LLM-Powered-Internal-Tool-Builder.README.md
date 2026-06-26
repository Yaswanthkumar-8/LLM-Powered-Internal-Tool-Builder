# LLM-Powered Internal Tool Builder

> Typed, versioned prompt chains with Zod-validated structured outputs for real workflows.

[![Author](https://img.shields.io/badge/built%20by-Yaswanthkumar--8-ff2bd6?style=flat-square)](https://github.com/Yaswanthkumar-8)
[![Status](https://img.shields.io/badge/status-active-00f0ff?style=flat-square)](#)
![License](https://img.shields.io/badge/license-MIT-fff200?style=flat-square)

## ✨ Features

- Library of typed prompt chains with Zod schemas validated on every call
- Prompt registry with versions, change notes, and per-chain held-out evals
- Reusable building blocks for Notion-, Slack-, and Sheets-facing tools
- Observability: latency, token cost, refusal rate, schema-failure rate per chain

## 🧱 Tech Stack

`TypeScript` · `Claude API` · `OpenAI API` · `Zod` · `React` · `Notion API`

## 🚀 Quick start

```bash
git clone https://github.com/Yaswanthkumar-8/LLM-Powered-Internal-Tool-Builder.git
cd LLM-Powered-Internal-Tool-Builder
cp .env.example .env   # fill in the values below
# install + run
pnpm install && pnpm dev
```

### Required environment variables

| Variable | Purpose |
| --- | --- |
| `ANTHROPIC_API_KEY` | required |
| `OPENAI_API_KEY` | required |
| `NOTION_TOKEN` | required |

## 📸 Screenshots

> Drop screenshots into `docs/screenshots/` and link them here.

| Overview | Architecture | Result |
| --- | --- | --- |
| ![overview](docs/screenshots/overview.png) | ![architecture](docs/screenshots/architecture.png) | ![result](docs/screenshots/result.png) |

## 🧭 Architecture

```text
[ Input ] → [ Orchestrator ] → [ Specialist tools ] → [ Output / artifact ]
```

See the case study on the portfolio for the full system diagram and decisions.

## 🗺 Roadmap

- [ ] Public demo deployment (Vercel / GitHub Pages)
- [ ] CI: lint, typecheck, smoke tests on PR
- [ ] Example dataset / project fixtures
- [ ] Walkthrough video in `docs/`

## 📄 License

MIT — see [`LICENSE`](LICENSE).

## 🙋 Author

**Yaswanth Kumar Saragadam** — AI/ML engineer & agentic systems builder
- GitHub: [@Yaswanthkumar-8](https://github.com/Yaswanthkumar-8)
- LinkedIn: [yaswanth-kumar-yk](https://linkedin.com/in/yaswanth-kumar-yk)
- Portfolio: https://yaswanthkumarsaragadam.lovable.app
