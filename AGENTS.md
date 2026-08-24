# AGENTS.md — Beaver Buddy

Entry point for coding agents (Codex, Kimi Code, and others). The project
guardrails live in [`CLAUDE.md`](CLAUDE.md) — read it first, every session. It
covers the locked stack, Electron hardening invariants, security/privacy rules,
code style, the definition of done, and the git/PR workflow.

The product source of truth is [`PRD.md`](PRD.md); contributions are governed by
[`CONTRIBUTING.md`](CONTRIBUTING.md).

Hard-won gotchas — skim before touching the sprite pipeline, the grab/parachute
interaction, or generating animation art:
[`docs/dev-guardrails.md`](docs/dev-guardrails.md).

For animation authoring, see [`docs/animation-authoring.md`](docs/animation-authoring.md)
and load the PixiJS routing skill at `.agents/skills/pixijs/SKILL.md` first.

## Project planning docs — `.planning/` (committed)

**In this project, the planning/tracking docs live in `.planning/`, NOT in a
Flightplan directory.** Read these first when working on planned features:

- `.planning/KICKOFF.md` — team onboarding (Zyklus 1, roles, conventions) — **start here**
- `.planning/STATE.md` — current status (Now/Next/Blockers)
- `.planning/ROADMAP.md` — milestones M1–M6, phases, dependency overview
- `.planning/Planning/Milestone-N/...` — milestone/phase/wave detail (each phase has
  `Accountable`, `Blocked by:`, waves)
- `.planning/Planning/Milestone-4/Phase-2/XP-LEVEL-MODEL.md` — XP/level spec
- `.planning/Meetings/`, `.planning/Reference/`, `.planning/Archive/` — sources & item specs

Rules: one accountable owner per phase (see ROADMAP team matrix); check a phase's
`Blocked by:` before starting; never edit `.planning/` planning state yourself —
updates flow through Rodgi (the local Flightplan master `.flightplan/` is gitignored
and synced into `.planning/` by him).

## Asset generation & editing — TOOLING RULE

**All ComfyUI asset work (generating new sprite strips AND editing/cleaning
existing generated frames) is done by Claude Code**, because only Claude Code
has the Comfy Cloud MCP server configured (`https://cloud.comfy.org/mcp`).
The pi agent has no MCP support by design — it owns runtime/logic work and
delegates every asset task to a Claude Code session via the Flightplan
handoff (`.flightplan/HANDOFF.md` + the active phase's `WAVE-X.md` carry the
concrete asset brief). If the Comfy Cloud connection is missing in Claude
Code, reconnect: `claude mcp add --transport http comfy-cloud
https://cloud.comfy.org/mcp`, then `/mcp` → Authenticate.

## Dependencies — HARD RULE

**No new dependencies without explicit prior approval from the maintainer.**

- Never add a new package to `package.json` (runtime or dev) on your own.
- Never work around this by vendoring/copying third-party code instead.
- If a task seems to require a new dependency: STOP, explain why it is needed,
  propose alternatives with the existing stack, and wait for approval.
- This applies to all agents (Codex, Kimi Code, etc.) and all subagents.
  No exceptions.

## Cursor Cloud specific instructions

Beaver Buddy is a self-contained hardened Electron app — **no backend, database,
or external service** is needed to build, test, or run it. Standard commands live
in `package.json` / `README.md` (`npm run typecheck`, `npm run lint`, `npm test`,
`npm run build`, `npm start`); reference those rather than reinventing them.

Non-obvious gotchas for the cloud VM (dependencies are already installed by the
startup update script — do not reinstall unless something is broken):

- **Node 24 is required** (`engines: 24.x`). The VM's default runtime
  (`/exec-daemon/node`) is Node 22 and wins on `PATH`, so `~/.bashrc` prepends
  nvm's Node 24 — new login shells already run Node 24 (`node -v` → v24.x). If a
  shell ever shows Node 22, run `nvm use 24` (installed via nvm).
- **Electron's binary is fetched separately.** npm 11's allow-scripts default
  blocks Electron's `postinstall`, so `npm ci` alone leaves
  `node_modules/electron/dist` empty. The update script fixes this by running
  `node node_modules/electron/install.js`; if you re-run `npm ci` by hand, run
  that install script afterward or `electron .` will fail.
- **Running the GUI headlessly:** start a virtual display and launch Electron with
  `--no-sandbox` (non-root container):
  `Xvfb :99 -screen 0 1280x800x24 &` then
  `DISPLAY=:99 ./node_modules/electron/dist/electron . --no-sandbox`.
  The `dbus` / GPU `command_buffer` errors on stderr are harmless in this VM.
- **Scriptable QA flags** (in `src/main/flags.ts`, shipped intentionally):
  `--smoke` prints a one-line JSON structural check then exits;
  `--reset-hatch` replays the first-run hatch; `--inject-xp=N` accrues N XP once
  at launch (stage anchors in `src/main/xp/curve.ts`: teen at 1500 XP, adult at
  3100); `--quip <trigger>` fires a named quip; `--remote-debugging-port=<p>`
  enables CDP so `scripts/cdp-screenshot.mjs <p> <out.png> [delayMs] --target=beaver`
  can screenshot the renderer.
- **Capturing the overlay:** the window is transparent/click-through. CDP capture
  (above) grabs exactly what the renderer paints; `ffmpeg -f x11grab -i :99` also
  works and composites the beaver over the black root even without a compositor.
- Persisted app state lives in `~/.config/beaver-buddy/`
  (`onboarding-state.json`, `xp-state.json`). Delete `xp-state.json` to reset the
  pet to baby; delete `onboarding-state.json` (or use `--reset-hatch`) to replay
  the hatch.
- Windows packaging (`electron-builder --win`) and the Windows/HiDPI visual
  design gate cannot run on this Linux VM — the build/typecheck/lint/test loop is
  fully cross-platform and does run here.
