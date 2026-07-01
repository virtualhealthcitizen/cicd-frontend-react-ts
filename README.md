# cicd-frontend-react-ts

[![CI](https://github.com/virtualhealthcitizen/cicd-frontend-react-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/virtualhealthcitizen/cicd-frontend-react-ts/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/virtualhealthcitizen/cicd-frontend-react-ts?sort=semver)](https://github.com/virtualhealthcitizen/cicd-frontend-react-ts/releases/latest)

A React + TypeScript + Vite frontend for dispatching GitHub Actions `workflow_dispatch` events. Browse repositories and their workflows, configure a git ref and optional input parameters, then fire runs — sequentially or in parallel — without pushing a commit or navigating GitHub's UI.

Ported from a plain HTML/CSS/JS prototype to a typed Vite/React stack with [Zustand](https://github.com/pmndrs/zustand) for state management.

![Demo](docs/img/03_workflow-dispatcher-demo_01.gif)

## Features

- **Multi-repo support** — add any number of `owner/repo` targets; each is validated against the GitHub API on connect
- **Workflow browser** — fetches all workflows for connected repos; select one or many to dispatch
- **Flexible ref targeting** — dispatch to a branch, tag, or exact commit SHA
- **Workflow inputs** — add arbitrary key/value pairs passed as `inputs` in the dispatch payload
- **Sequential or parallel dispatch** — run selected workflows one after another, or fire them all at once
- **Run history panel** — view recent workflow runs across all connected repos with status, conclusion, actor, and a link back to GitHub

## Project structure

```
src/
├── main.tsx               # React entry point
├── App.tsx                # top-level layout + section composition
├── components/            # one file per UI section
│   ├── AuthSection.tsx        # add/validate owner/repo targets + PAT
│   ├── WorkflowList.tsx       # browse & select workflows
│   ├── TriggerConfig.tsx      # ref type/value + sequential|parallel mode
│   ├── WorkflowInputs.tsx     # arbitrary inputs key/value pairs
│   ├── DispatchSection.tsx    # fire dispatches + per-run results
│   ├── WorkflowRuns.tsx       # recent-runs history panel
│   └── Nav.tsx
├── state/                 # Zustand stores
│   ├── useGitHubStore.ts      # repos, workflows, selection, dispatch
│   └── useRunsStore.ts        # run-history fetching + filters
└── types/                 # all shared domain types
    ├── index.ts               # repos, workflows, dispatch, run results
    └── runs.ts                # run-history view types
```

## Prerequisites

- Node.js 18+
- A GitHub [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) with `repo` and `workflow` scopes

## Setup

```bash
npm install
```

## Development

```bash
npm run dev
```

Opens at `http://localhost:5173` by default.

## Build

```bash
npm run build
```

Output is written to `dist/`. Preview the production build with:

```bash
npm run preview
```

## Lint

```bash
npm run lint
```
