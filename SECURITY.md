# Security Policy

## Scope & Execution Model

Repositories across [`TheCosmicPattern`](https://github.com/TheCosmicPattern) provide deterministic mathematical proofs (Lean 4, LaTeX), standalone standard-library Python verifiers, and local C99/Octave numerical kernels operating in memory without network services, remote code execution, or untrusted deserialization.

## Reporting a Vulnerability

If you discover a security vulnerability (such as an algorithmic complexity DoS, parser or identifier-sanitization bypass, or CI workflow misconfiguration) in any `TheCosmicPattern` repository:

1. Report it privately through **GitHub Private Vulnerability Reporting** (`Security` → `Report a vulnerability`) on the affected repository rather than opening a public issue.
2. Include a minimal reproduction input and your runtime environment (`python3 --version`, compiler, or OS).
3. Reports are reviewed promptly, and verified fixes ship with regression tests.
