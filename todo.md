# todo — cicd-frontend-react-ts

Burndown backlog for the workflow-dispatcher frontend (React + TypeScript + Vite + Zustand).
Pick from the top of each section; move shipped items into the Burndown Log with the date + PR.

## High

- [ ] Add a test harness (Vitest + React Testing Library) and wire `npm test` into CI; start with `useGitHubStore` dispatch logic and `AuthSection` validation.
- [ ] Persist the PAT securely — currently held in Zustand state only; add opt-in `sessionStorage` persistence with a clear-on-logout control, and never log the token.
- [ ] Surface GitHub API rate-limit / 4xx errors in the UI (repo connect, workflow fetch, dispatch) instead of failing silently.
- [ ] Guard the parallel-dispatch path against partial failures — report per-workflow success/failure rather than an all-or-nothing result.

## Medium

- [ ] Extract the raw `fetch` calls in `useGitHubStore.ts` / `useRunsStore.ts` into a typed `githubClient` module with shared auth headers and error mapping.
- [x] Add a loading/disabled state to the Dispatch button while requests are in flight to prevent double-fires. — already shipped (`isDispatching` guard + "Triggering…" loader).
- [ ] Auto-refresh the Run history panel (poll or manual refresh button) so freshly dispatched runs appear without a full reload.
- [ ] Validate `owner/repo` input shape client-side before hitting the API to give faster feedback. (Partial: the git-ref is now validated client-side — see Burndown Log; `owner/repo` shape check still open.)

## Later

- [ ] Support `workflow_dispatch` typed inputs (choice/boolean/number) by reading each workflow's declared inputs instead of free-form key/value pairs.
- [ ] Add a dark-mode theme toggle backed by `prefers-color-scheme`.
- [ ] Cache connected-repo workflow lists to avoid refetching on every selection change.
- [ ] Add an E2E smoke test (Playwright) against a mock GitHub API for the connect → select → dispatch flow.

## Burndown Log

- 2026-07-26 — Sharper Dispatch UX: added a pure `isValidGitRef()` git-ref format check; the Dispatch button is now disabled (with a tooltip + inline hint) until the branch/tag/SHA is valid. Confirmed the in-flight disabled state was already present.
- 2026-06-30 — Release prep: added CI workflow, README status badges, and this backlog; cut release v0.1.1.
