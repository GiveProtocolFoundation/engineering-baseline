# engineering-baseline

The reference engineering baseline for [Give Protocol Foundation](https://github.com/GiveProtocolFoundation) projects.

This repository establishes the smallest credible scaffolding any new public-goods project from the Foundation should start from: license, governance docs, contribution flow, CI, and security defaults. New repositories should clone the structure here unless they have a documented reason to diverge.

It is intentionally **stack-agnostic today**. Language-specific lint/format/test tooling is wired in when a project picks its stack — see [Choosing a stack](#choosing-a-stack).

## Status

`v0` — usable as a template, ready to accept outside contributions to the baseline itself. A v0 product wedge is being chosen separately ([GIV-3 in our task tracker](#related-internal-work)).

## What's in here

| File | Purpose |
| --- | --- |
| [`LICENSE`](./LICENSE) | Apache License 2.0 — see [License](#license). |
| [`README.md`](./README.md) | This file. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | How to clone, run, and submit a PR. |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Contributor Covenant v2.1. |
| [`SECURITY.md`](./SECURITY.md) | How to report vulnerabilities. |
| [`docs/branch-protection.md`](./docs/branch-protection.md) | Review conventions and protected-branch rules. |
| [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) | The pipeline every PR must pass. |
| [`.github/dependabot.yml`](./.github/dependabot.yml) | Dependency update config. |
| [`.github/pull_request_template.md`](./.github/pull_request_template.md) | PR checklist. |
| [`.editorconfig`](./.editorconfig) | Editor defaults. |
| [`.gitignore`](./.gitignore) | Common ignores. |

## Quickstart

```bash
git clone https://github.com/GiveProtocolFoundation/engineering-baseline.git
cd engineering-baseline
./scripts/hello.sh
```

The hello script is the project's "hello world" — it prints a banner and runs the same checks CI runs locally. If it passes, your environment is ready to contribute.

```bash
./scripts/check.sh   # run all baseline checks (same as CI)
```

Required tooling: a POSIX shell, `git`, and the standard build tools your distribution provides. Nothing else for the baseline itself.

## Submitting a change

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the full flow. The short version:

1. Fork the repo.
2. Create a branch off `main`.
3. Make your change. Run `./scripts/check.sh` locally.
4. Open a PR against `main`. Fill in the PR template.
5. Wait for CI to pass and a maintainer review.

Issues, bugs, and proposals: use [GitHub Issues](https://github.com/GiveProtocolFoundation/engineering-baseline/issues). Security reports go through [`SECURITY.md`](./SECURITY.md), not the public tracker.

## Choosing a stack

This repo deliberately avoids prescribing a language. When a downstream project chooses its stack, add the matching language-specific jobs to [`ci.yml`](./.github/workflows/ci.yml) — examples are commented inline. Suggested defaults the Foundation has converged on across past projects:

- **TypeScript / Node** — `pnpm`, `eslint`, `prettier`, `vitest`.
- **Python** — `uv`, `ruff` (lint + format), `pytest`.
- **Solidity** — `foundry` (`forge fmt`, `forge test`).

Pick one, document it in your project's README, and wire the matching CI jobs.

## License

This project is licensed under the **Apache License 2.0** — see [`LICENSE`](./LICENSE).

Apache-2.0 is the Foundation's default for code repositories. Rationale:

- OSI-approved permissive license; aligns with the broadest set of public-goods adopters.
- Includes an **explicit patent grant** — important for a foundation shipping novel infrastructure.
- Industry standard for foundation-stewarded code (Apache Software Foundation, CNCF, Linux Foundation default).
- Compatible with code under MIT, BSD, and ISC.

Projects with a deliberate reason to use a copyleft license (AGPL-3.0, GPL-3.0) or a more permissive one (MIT, BSD-3-Clause) should document the rationale in their own README and link back here.

## Related internal work

- Foundation hiring plan and roadmap: tracked in our internal Paperclip board.
- Stack and v0 wedge selection: tracked separately; this repo will be updated once the wedge is chosen.

## Maintainers

- [@drigobl](https://github.com/drigobl) — initial maintainer.

We accept maintainership PRs once a contributor has shipped multiple non-trivial changes; see [`CONTRIBUTING.md`](./CONTRIBUTING.md#becoming-a-maintainer).
