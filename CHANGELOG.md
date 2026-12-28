# Changelog

All notable changes to this project. Format based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Every merged roadmap
item adds a line under **Unreleased** in the same PR.

## [Unreleased]

### Added
- Project constitution in `specs/` (mission, tech stack, roadmap, process,
  feature templates), `CLAUDE.md` for coding agents and the `sdd-feature`
  project skill.
- Seven vetted Claude Code skills in `.claude/skills/` (TDD, debugging,
  verification, code review, branch finishing, Playwright testing, OWASP incl.
  LLM Top 10). (#2)
- Evaluation harness `evals/`: 50 labelled tasks, metrics, subscription-backed
  runner with replayable reports, and a committed baseline (Spearman 0.93,
  band accuracy 72%, 36% prompt-rule violations). (002, #5)
- UptimeRobot as a second keep-alive and uptime monitor (backend every 5 min,
  plus the frontend), next to cron-job.org. README explains the setup and the
  24 Dec 2026 outage that led to it.
- `tasks_v2`: 50 more labelled tasks in 8 new workflows (German input, prompt
  injection, terse and compound tasks, physical work), edge-case and
  malformed-output reporting, and a 100-task baseline. (010)
- Eval trust checks: `evals.canary` (proves breakage is detected), `evals.compare`
  (paired-bootstrap intervals), dev/holdout split, and a blind label-review sheet
  with agreement report `evals.review`. (011)

### Fixed
- Label review: the "who decides" column was easy to read the wrong way round; it now
  asks how much human judgement is needed, and `evals.review import` stops when a
  score contradicts that answer. Replaying a run on Windows no longer claims the
  dataset changed because of line endings. 011 docs corrected. (011)
- Scheduled jobs no longer fail on Render cold starts: keep-alive and the
  quick-win digest moved from cron-job.org (30s timeout vs ~70s of 503s while
  Render boots) to `.github/workflows/cron-jobs.yml`, which waits for
  `/health` before calling. The digest now covers leads 3–10 days old, so a
  missed run is caught up instead of silently dropping that day's leads.
  The GitHub workflow is disabled for now (Actions blocked by an account
  billing lock); cron-job.org stays the live keep-alive, now every 10 min.
- Pre-commit secret scanner decodes staged files as UTF-8. On Windows it used
  cp1252, failed on some UTF-8 characters and skipped those files without
  blocking the commit. Regression tests added. (001, #4)
