# LoLTrack Handoff

Date: 2026-06-22
Continuity: repo-state handoff. No owner thread was recovered for this pass.

## Current State

- Branch: `main`
- Remote/upstream: `origin/main` at `https://github.com/1kuna/LoL-CLI.git`
- Starting state for this handoff pass: aligned with upstream, but dirty only from `.DS_Store` files.
- Latest code commit before this handoff: `e027156 Updated leftover_spec.md`.
- Product shape from README: local FastAPI plus React web app for League of Legends match/live-client tracking and improvement scoring.

## Last Meaningful Work

Recent history shows:

- dashboard MVP implementation
- GIS calibration/gating and focus logic
- docs and leftover specification updates

The current README says the legacy CLI was removed and the web app/API are now the primary interface.

## Dirty Tree Cleanup

Before this handoff, the only dirty files were macOS `.DS_Store` artifacts:

- `.DS_Store`
- `backend/.DS_Store`
- `frontend/.DS_Store`

Those are local filesystem noise, not project state.

## What Is Not Verified In This Pass

No tests or app startup commands were run while writing this handoff. The README dev path is:

- macOS/Linux: `scripts/start.sh`
- Windows: `scripts\start.ps1`
- dev UI: `http://localhost:5173`
- backend/prod UI: `http://127.0.0.1:8787`

## Resume Steps

1. Read `leftover_spec.md`, `dashboard_spec.md`, and `generalized_improvement_score.md`.
2. Start the local dev stack and confirm Settings, Sync, Dashboard, and live panel behavior.
3. Run the backend/frontend tests before changing GIS or dashboard behavior.
4. If continuing product work, decide whether the next slice is Riot API reliability, live-client panel quality, or GIS explainability.

## Cautions

- The app stores user config outside the repo; do not infer live user setup from committed files.
- Riot API keys and Riot IDs must remain local config.
- This handoff is repo-state-only and should be superseded if historical project context is later recovered.
