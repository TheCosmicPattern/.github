# `TheCosmicPattern/.github` — Shared Community Health Defaults & Reusable Workflows

Default community health files and reusable GitHub Actions workflows (`workflow_call`) for [`TheCosmicPattern`](https://github.com/TheCosmicPattern) repositories that do not define repository-specific overrides.

- **Profile overview & cross-repository Scene Atlas:** [`TheCosmicPattern/TheCosmicPattern`](https://github.com/TheCosmicPattern/TheCosmicPattern) ([`ATLAS.md`](https://github.com/TheCosmicPattern/TheCosmicPattern/blob/main/ATLAS.md))
- **Per-repository licensing:** Each repository carries its own `LICENSE` and `NOTICE` at its root so repository-specific terms are never shadowed here.

## Contents

- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — Contributor Covenant 2.1 community standards
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Mathematical verification, zero-dependency, and failing-control contribution guidelines
- [`SECURITY.md`](SECURITY.md) — Threat model and GitHub Private Vulnerability Reporting guidelines
- [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) — Structured forms for bug/counterexample reports and mathematical questions
- [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) — Verification and scope checklist
- [`.github/workflows/reusable-python-verify.yml`](.github/workflows/reusable-python-verify.yml) — Reusable `workflow_call` matrix verifier for pure standard-library Python `3.9+` suites (`-B -W error`)
- [`.github/workflows/reusable-tex-parity.yml`](.github/workflows/reusable-tex-parity.yml) — Reusable `workflow_call` LaTeX compilation check (`latexmk` / `pdflatex`)
