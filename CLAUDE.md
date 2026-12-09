# agent-skills

This is the agent-skills project — a collection of production-grade engineering skills for AI coding agents.

> **Scope:** This file configures agents working on the [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) repository itself, not other projects. Don't copy it into another project or a global agent configuration; the reusable assets are the skills in `skills/`.

## Project Structure

```
skills/       → Core skills (SKILL.md per directory)
agents/       → Reusable agent personas (code-reviewer, test-engineer, security-auditor, web-performance-auditor)
hooks/        → Session lifecycle hooks
.claude/commands/ → Slash commands (/spec, /plan, /build, /test, /review, /code-simplify, /ship; plus /webperf specialist audit)
references/   → Supplementary checklists (testing, performance, security, accessibility, observability)
evals/        → Skill eval cases + framework (see evals/README.md)
docs/         → Setup guides for different tools
```

## Skills by Phase

**Define:** interview-me, idea-refine, spec-driven-development
**Plan:** planning-and-task-breakdown
**Build:** incremental-implementation, test-driven-development, context-engineering, source-driven-development, doubt-driven-development, frontend-ui-engineering, api-and-interface-design
**Verify:** browser-testing-with-devtools, debugging-and-error-recovery
**Review:** code-review-and-quality, code-simplification, security-and-hardening, performance-optimization
**Ship:** git-workflow-and-versioning, ci-cd-and-automation, deprecation-and-migration, documentation-and-adrs, observability-and-instrumentation, shipping-and-launch

## Conventions

- Every skill lives in `skills/<name>/SKILL.md`
- YAML frontmatter with `name` and `description` fields
- Description starts with what the skill does (third person), followed by trigger conditions ("Use when...")
- Every skill has: Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification
- Shared references are in the root `references/` directory; the emerging convention for self-contained, distributable skills keeps a skill's own references inside `skills/<name>/references/`
- Supporting files only created when content exceeds 100 lines

## Contributing

Before adding a new skill or significantly reworking an existing one, run the pre-flight checks in [CONTRIBUTING.md](CONTRIBUTING.md#before-proposing-a-new-skill): search the catalog, check open PRs, confirm the idea fits [docs/skill-anatomy.md](docs/skill-anatomy.md), and justify the gap. Prefer extending an existing skill over adding a near-duplicate. CONTRIBUTING.md is the single source of truth for this workflow; do not restate its checklist here or elsewhere, link to it.

## Commands

There is no `package.json` and no build step; everything runs on plain Node (CI uses Node 24, Node 22 also works). Run these from the repo root; they mirror `.github/workflows/test-plugin-install.yml`:

```bash
node scripts/validate-skills.js            # frontmatter, required sections, skill lint
node scripts/validate-versions.js          # plugin manifest versions agree
node scripts/validate-reference-links.js   # links from skills into references/
node scripts/validate-commands.js          # slash commands match across .claude/, .gemini/, commands/
node scripts/validate-artifact-paths.js    # spec/plan/build artifact paths agree
node scripts/run-evals.js --min-rank1 95   # trigger/routing evals (CI gate); --behavioral <skill> for graded runs
node --test scripts/lib/skill-lint-test.js scripts/*-test.js   # unit tests for the scripts
bash hooks/session-start-test.sh && bash hooks/sdd-cache-test.sh && bash hooks/simplify-ignore-test.sh
```

Plugin packaging is checked in CI with `claude plugin validate .`.

## Pull Requests

PRs target the upstream repository's default branch. In a typical fork setup the upstream remote is `upstream` and your fork is `origin`, but the exact remote names are not what matters here.

- Before opening a PR, search the upstream repository's open PRs and issues for work that touches the same files or rules. If any overlaps, coordinate (build on it, align your rules with it, or rebase after it merges) instead of opening a conflicting PR.
- Prefer small, focused PRs over large refactors of widely shared files (for example, files under `scripts/`), which are more likely to collide with in-flight work.

## Boundaries

- Always: Run the CONTRIBUTING.md pre-flight checks before creating a new skill directory
- Always: Follow the skill-anatomy.md format for new skills
- Always: Check the upstream repo's open PRs and issues for overlap before opening a new PR
- Never: Add skills that are vague advice instead of actionable processes
- Never: Duplicate content between skills — reference other skills instead

## Working in the navisrock fork

`navisrock/agent-skills` is a personal fork. Besides upstream contributions, it is the owner's workspace for installing third-party skills and building video projects. The rules above still apply to `skills/`; the notes below cover everything else.

### Language

- Reply to the owner in Vietnamese. Keep code, commit messages, and PR titles in English unless asked otherwise.
- Video content (captions, dialogue, voice) is usually Vietnamese; Vietnamese text in project scripts and comments is fine.

### Where things go

| Path | What it holds | Goes upstream? |
|------|---------------|----------------|
| `skills/<name>/` | This repo's own engineering skills | Yes, via the Contributing flow above |
| `.claude/skills/<name>/` | Third-party skills installed for this workspace (Spec Kit, Remotion, GSAP, Motion, three.js/R3F, Rive, Lottie, Graphify, …) | Never |
| `.specify/` | GitHub Spec Kit scripts, templates and `memory/constitution.md` | Never |
| `<project-name>/` at the root (for example `me-day-con-hoc/`) | A self-contained video project with its own `package.json` | Never |

- Never copy a third-party skill into `skills/`: the validators and evals would treat it as one of this repo's skills.
- PRs for fork-only work (installed skills, video projects, this section) target `navisrock/agent-skills` `main`, not upstream. Only changes to the upstream-owned files go upstream.

### Installing skills

- **Project scope (committed):** put the skill folder under `.claude/skills/<name>/SKILL.md` and commit it on a branch. Spec Kit was installed this way (`speckit-*` skills plus `.specify/`).
- **Global scope (per container):** `npx -y skills add <owner>/<repo> -g -y` installs into `~/.agents/skills/` and symlinks into `~/.claude/skills/`. It writes outside the repo, so ask the owner before running it. Global installs vanish with the cloud container unless they are in the environment setup script.
- **HyperFrames** (HTML-to-video, `heygen-com/hyperframes`): the owner's Default cloud environment setup script runs `npm install -g hyperframes@0.9.69` and `npx -y skills add heygen-com/hyperframes -g -y`. If `hyperframes` is missing, the session is on another environment or the script failed; run those two commands. `hyperframes doctor` checks FFmpeg/Chrome; `init`, `preview`, `render` are the main commands.

### Remotion video projects

Each video lives in its own root folder, scaffolded from the Remotion template. `me-day-con-hoc/` ("Mẹ dạy con học", 180 s, 1920×1080 at 30 fps, composition `MeDayConHoc`) is the reference project.

```bash
cd me-day-con-hoc
npm i --loglevel=error
npm run dev                                   # Remotion Studio
npm run lint                                  # eslint src && tsc
npx remotion render MeDayConHoc out/video.mp4
```

- Assets are generated offline by Python scripts in `scripts/` (needs `numpy`): `generate-voices.py` (Piper TTS with `vi_VN` voices), then `generate-lipsync.py`, plus `generate-music.py` for music and SFX. Regenerate rather than hand-edit `public/voice/`, `public/audio/`, or `src/lipsync-data.ts`.
- Code style: TypeScript + React function components, one component per file under `src/scenes/`, `src/characters/`, `src/elements/`; Prettier and `@remotion/eslint-config-flat` from the template. Animate with `useCurrentFrame()`/`interpolate`/`spring`, never CSS transitions or timers; load the `remotion-best-practices` skill before editing.
- Fonts are bundled locally (OFL), so renders do not need network access.

### Unmerged work on branches

Earlier sessions left work on branches that are not in `main`. Check them before redoing anything:

- `claude/busy-euler-gqacxa`: Spec Kit install (`.claude/skills/speckit-*`, `.specify/`).
- `claude/keen-brahmagupta-fy6jkz`: Remotion/GSAP/Motion/three.js/Rive/Lottie/Graphify skills under `.claude/skills/`, and the `me-day-con-hoc/` project.
