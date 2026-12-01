# MultiModelAI

[![Next.js](https://img.shields.io/badge/Next.js-16--App%20Router-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind--4-Emerald-064e3b?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)

A web app that sends one prompt to OpenAI, Anthropic, and Google models and shows the responses side by side, with word-level diffs and time-to-first-token (TTFT) measurements.

## Live demo

Live deployment: [multi-model-ai-ganesh.vercel.app](https://multi-model-ai-ganesh.vercel.app/)

![Walkthrough of the comparison grid and the engine configuration panel](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Comparison grid | Engine configuration |
| :---: | :---: |
| ![Prompt editor above OpenAI, Anthropic, and Google response columns](docs/media/screenshot-desktop.png) | ![Expanded configuration panel with one API key field per provider](docs/media/screenshot-interactive.png) |

## Workflow

```mermaid
graph TD
    A[Define System Protocol] --> B(Select Engines)
    B --> C(Tune Hyperparameters)
    C --> D[Execute & Monitor Stream]
    D --> E{Visual Diff Engine}
    E --> F(Analyze Word-Level Differences)
    F --> G[Save to Chronicle & Refine]
```

## Directory structure

```text
/
├── app/               # Next.js App Router & Server Components
├── components/        # Metrics display, Diff views, Editor UI
├── lib/               # Diffing engine, SDK integration, Benchmarking logic
├── public/            # Static Assets & Screenshots
└── package.json       # Dependencies & Scripts
```

## Metrics

The app records TTFT during each run and uses the `diff` package to show word-level differences between outputs.

## Features

- Side-by-side comparison of text outputs.
- Synchronized scrolling across columns.
- Per-column settings for temperature, top-p, and max tokens.
- Run history saved to `localStorage`.

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js 16 |
| UI | React 19 |
| Styling | Tailwind CSS 4 |
| AI SDK | Vercel AI SDK 7 with OpenAI, Anthropic, and Google providers |

## Getting started

```bash
git clone https://github.com/GaneshArwan/MultiModelAI.git
cd MultiModelAI
npm install
npm run dev
```

## API keys

Each user supplies their own API keys, which are stored locally in the browser.

## License

MIT License © 2026 GaneshArwan
