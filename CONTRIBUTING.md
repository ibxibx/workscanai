# Contributing to WorkScanAI

Thanks for looking. The most helpful things you can do are run a scan on
[workscanai.vercel.app](https://workscanai.vercel.app), tell us where the
results felt wrong, and report what broke.

## Getting help

- **Bugs:** GitHub issues, using the bug template.
- **Ideas:** GitHub issues, using the feature template. Open an issue before
  starting larger work so we can agree on the approach.
- **Security:** never in public issues; see [SECURITY.md](SECURITY.md).

## How the project is built

WorkScanAI is built spec-first. Before changing code, read
[`specs/README.md`](specs/README.md), then `specs/mission.md`,
`specs/tech-stack.md` and `specs/roadmap.md`. Each change works on one
roadmap item, on its own branch, with a spec folder in
`specs/features/NNN-slug/`. Architecture and deployment are in
[ARCHITECTURE.md](ARCHITECTURE.md).

## Pull requests

- Keep each PR to one change, on a branch named like `feat/NNN-slug`,
  `fix/slug` or `docs/slug`.
- Frontend: `npx tsc --noEmit` and `npx eslint` must pass.
- Backend: `py_compile` and an import smoke test must pass.
- Enable the secret-scanning hook once: `git config core.hooksPath .githooks`.
  Never commit secrets, personal data or real user reports.
- Treat LLM output as untrusted: validate it before storing, rendering or
  acting on it.
- No force-pushes.

## Evaluation labels

If you contribute eval data, follow [`evals/LABELING.md`](evals/LABELING.md).

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
