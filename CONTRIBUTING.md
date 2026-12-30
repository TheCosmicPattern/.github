# Contributing to TheCosmicPattern

[Open research](https://github.com/users/TheCosmicPattern/projects/2) · [Workshop atlas](https://github.com/TheCosmicPattern/TheCosmicPattern/blob/main/ATLAS.md)

Start with a question, example or counterexample. Choose the relevant project's issue form. A quotation and the step where you got a different result can be enough. You can also report an explanation you couldn’t follow, a figure that loses information in print or a link that reaches the right page but the wrong argument. For security concerns follow the [private reporting instructions](https://github.com/TheCosmicPattern/.github/blob/main/SECURITY.md).

## Show why the change matters

Suppose a paper and a program agree on a total. Exchange two entries while keeping that total fixed. Can you still draw the same conclusion? Give the smallest example that shows what changes, including the assumptions, units and the observations available together. A close case in which the conclusion still holds helps locate the boundary.

- For a proof, identify the step and its hypotheses. Distinguish a finite check from a general argument. Record a confirmed correction in the project's errata.
- For an implementation, keep an independent reference calculation and demonstrate a failure it catches. Use exact integers, fractions or a formal proof where applicable. For a numerical estimate retain the precision, error and method. A green run with the relevant case missing leaves the question open.
- For a release, check the delivered version with the files and tools a recipient actually has. Keep the core standard-library programs usable with `python3 -B -W error` on supported Python versions, including 3.9 where promised. Check the local guide for additional requirements such as Lean, C99, Octave, TeX and numerical libraries.

Follow the receiving repository's contribution terms and license. Credit the source of examples, claims and corrections. Include only information intended for public use.
