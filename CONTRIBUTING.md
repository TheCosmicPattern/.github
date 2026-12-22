# Contributing to `TheCosmicPattern`

[Open research board](https://github.com/users/TheCosmicPattern/projects/2) · [Scene Atlas](https://github.com/TheCosmicPattern/TheCosmicPattern/blob/main/ATLAS.md)

An explicit worked example or counterexample is enough to start. Use **Bug or Counterexample Report** when a stated theorem, table, or calculation disagrees with an input or run; use **Mathematical question or proposal** for a proof step, hypothesis check, benchmark comparison, or integration.

## Core Standards

1. **Exact Reference Verification & Failing Controls**:
   - Pair numerical, floating-point, or bit-packed fast paths with exact `int`, `fractions.Fraction`, or Lean 4 (`0 sorry`) verification.
   - Include a failing control (dropped term, swapped evaluation order, or out-of-domain input) demonstrating that the check rejects the defective variant.
2. **Explicit Domain & Scope Guards**:
   - State finite carrier bounds, assumptions, and non-claims directly alongside every theorem or benchmark.
   - Record confirmed mathematical or computational corrections in the affected repository's `ERRATA.md`.
3. **Minimal Runtime Dependencies**:
   - Keep core Python verifiers compatible with standard-library CPython `3.9+` (`python3 -B -W error`) unless a repository explicitly declares specialized build toolchains (Lean 4, C99, Octave, or TeX).
4. **Licensing**:
   - Contributions to a repository are submitted under that repository's root `LICENSE`.
