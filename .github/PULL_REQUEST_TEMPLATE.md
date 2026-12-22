## Summary

Describe the theorem, verifier, benchmark, or bug fix and link any related issue.

## Verification Checklist

- [ ] Exact reference check (`int`, `fractions.Fraction`, or Lean 4 `0 sorry`) included
- [ ] Failing control included (`check` fails when the hypothesis, carry, or order is broken)
- [ ] Explicit scope and non-claims preserved; confirmed prior defects logged in `ERRATA.md` if applicable
- [ ] Repository test and CI verification suite passes cleanly (`python3 -B -W error` / `lake build` / `make test`)
