<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Fish Log Book agent operations

- **Campaign / Operation:** `ocean-tech-and-academy` / `flying-fish` (`projects.json` in `Etdev2/synergy`, name `Fish Log Book`).
- **New teammates:** Start with [TOUR.md](TOUR.md).
- Shared team rules, model routing (`.synergy/routing.md`), house rules (`.synergy/house-rules.md`), language lanes (`.synergy/strict-lanes.md`), the 5 core roles (`.claude/agents/`, `.codex/agents/`), and pinned skills (`.claude/skills/`) are synced from [Synergy](https://github.com/Etdev2/synergy) via `scripts/sync.sh`. Do not hand-edit Synergy-managed copies here.
- No time cards or worklogs are required. Merge authority stays with `@Etdev2`.

Before significant work, read `.synergy/house-rules.md` and `.synergy/routing.md`. Before choosing, spawning,
or delegating to a specialist, use the matching adapter for the active runtime.

Use the lowest-capability configured agent that can reliably finish the task. Delegate
only bounded work that benefits from separate context or safe parallelism; the existence
of a role is not a reason to spawn it. Give a child only the task, constraints, relevant
paths, expected artifact, and done criteria. Start LOW, then MEDIUM, then HIGH.

Project-scoped Codex agents and model/reasoning settings live under `.codex/`. Claude
Code agents live under `.claude/agents/`. They are equal adapters for the same named
employees; no vendor owns the role. In Codex, spawn the `.codex` specialist. If the user
requests another runtime that is not actually callable, leave a precise repository
handoff rather than pretending it was launched. Future vendors add adapters and native
LOW/MEDIUM/HIGH mappings; they do not create a duplicate team. Do not duplicate work
across runtimes. Each initiative has one coordinating COO and exclusive write lanes;
follow the assignment protocol in `docs/team/AI-OPERATING-SYSTEM.md`. Never touch,
stage, commit, revert, or push another lane's work.
