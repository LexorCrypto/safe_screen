# CLAUDE.md — Safe Screen

Project-specific rules for agents (Claude Code, Codex, gstack skills). Sits on top
of the global **Lexor Workspace** rules (effort MAX default, confirm-gate on
shared-state mutations, anti-fabrication, LightRAG-first).

Safe Screen is a native **macOS app (SwiftPM)** that protects a MacBook Pro OLED
screen from static burn-in with a dark Matrix-stream overlay after local inactivity.

---

## 🧠 Working Principles

1. **Verify before claim done.** "Done" = ran end-to-end and observed — not "it builds".
2. **Boring + working > clever + half-built.**
3. **No premature abstraction.** Wait for the second use site.
4. **LightRAG-first.** Query the central LightRAG graph (namespace `safe-screen`) before
   plans / broad searches.

---

## 🛠️ Lexor Workspace Skills & Lifecycle

Global skills, loaded **if available**:

- **git-sync-start** — session-start GitHub sync (Workflow step 1): git fetch, ff-only
  pull when safe, report-only otherwise, then surface the pinned 📌 CONTEXT + 🔄 STATE
  singletons. Pure git+gh; identical on Mac and infra-VPS.
- **close-session** — capability-aware close-out; gates on a Codex audit of every session
  commit; maintains `STATUS.md` (the backlog — `task_mode=local_status`); session reports
  under `docs/operations/sessions/`; LightRAG/Supabase sync.
- **lexor-memory** — LightRAG (namespace `safe-screen`) + Supabase `knowledge` registry.
- **fusion-audit** — tri-arbiter consensus for high-stakes changes (opt-in; the default
  gate is a single Codex audit).

### 🔄 Workflow

1. **Sync from GitHub (session start).** *Before anything else* — the same repo is now
   driven from both the Mac and the infra-VPS (Telegram → Hermes), and GitHub is the
   single source of truth. Run `git fetch origin`; **on the default branch with a clean
   tree** → `git pull --ff-only`. In **any** other case — dirty tree, feature branch,
   detached HEAD, no upstream, shallow clone, linked worktree, submodule/LFS, or an
   untracked-file conflict — **report** the ahead/behind + working state and do **not**
   auto-merge. The **git-sync-start** skill performs exactly this and also surfaces the
   pinned singletons; run it (or the equivalent above) at every start. Fetch again
   before pushing; never force onto a shared branch.
2. **Context**: query **LightRAG** (`safe-screen`); read `CLAUDE.md` + `STATUS.md`.
3. **Implement**: branch from `origin/main`; scoped changes.
4. **Local gates**: `swift build` + `swift test`.
5. **Codex audit gate**: read-only `codex exec "<prompt>" </dev/null` until `VERDICT: SHIP`.
6. **Ship**: PR → `main`, CI green, squash-merge; release (codesign + DMG) via `scripts/`
   and the `.github/` workflows; bump `VERSION` + `CHANGELOG.md`.
7. **Close-out**: invoke **close-session**.

### close-session policy

```text
# STATUS.md (root) is the hand-maintained backlog; GitHub Issues are not the task tracker.
close_session.task_mode      = local_status
close_session.commit_policy  = auto       # after audit + secret scan
close_session.push_policy    = ask
close_session.issue_language = ru
```

---

## 🔌 Router (Skill Manager)

Registered in the Skill Manager router catalog (`LexorCrypto/skill-manager-router` →
`repos.json`) with **`accepts_router_issues: false`** (`local_status`): the router does not
create GitHub Issues here — routed work is handed off to `STATUS.md`. Router posture is MVP
(trusted machine + GitHub login; the ADR-0027 secured layer was descoped).

---

## 💻 Tech Stack & Commands

- **Language**: Swift
- **Runtime**: native macOS app, SwiftPM (`Package.swift`, `Sources/`, `Tests/`)
- **Build**: `swift build`
- **Test**: `swift test`
- **Release**: codesign + DMG via `scripts/` and `.github/` workflows; bump `VERSION` +
  `CHANGELOG.md`. Public repo.
