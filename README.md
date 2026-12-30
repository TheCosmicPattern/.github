# Contributing across TheCosmicPattern

A hand calculation is enough to start. In the repository where you found a result, open **Issues** and choose a form. Include a link to the passage, the input and what you expected. For a general question, the [workshop atlas](https://github.com/TheCosmicPattern/TheCosmicPattern/blob/main/ATLAS.md) can help locate the work.

## What a contributor sees

[Bug or counterexample](.github/ISSUE_TEMPLATE/bug_report.yml) · [Mathematical question](.github/ISSUE_TEMPLATE/mathematical_question.yml) · [Pull request](.github/PULL_REQUEST_TEMPLATE.md) · [Contributing](CONTRIBUTING.md) · [Conduct](CODE_OF_CONDUCT.md) · [Report a security concern privately](SECURITY.md)

GitHub supplies a [default](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) where the receiving repository has no local version. A local issue template or its configuration replaces the entire menu. A download includes only the files shipped by that project. Consult its own license and notices.

## What a maintainer can reuse

A workflow runs when a project [calls it](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows). Pin the reviewed commit and use only trusted commands from the caller's workflow.

- [Standard-library Python](.github/workflows/reusable-python-verify.yml) runs the caller’s `test_command` on Linux and macOS with bytecode disabled and warnings treated as errors. Pass `python_versions` as a JSON list of strings. Linux runs 3.9 in its own container. Use `linux_only: true` for a Linux suite. The [working example](.github/workflows/verify.yml) compares the interpreter actually running with `REQUESTED_PYTHON`.
- [TeX](.github/workflows/reusable-tex-parity.yml) runs two passes per file in `tex`. A caller can specify `tex_directory` and `compile_command`.
- For a paper with a Lean library and claim map, the same TeX workflow takes a `paper` toolchain instead. It checks the caller's archive, programs, proofs, PDF and diagram. The caller retains its publication permissions. The paper's `FOR_REVIEWERS.md` names the calculations a reviewer needs. Removing both copies of a program can leave byte comparisons intact while breaking a worked example.

To challenge a change, run the paper's `./verify_all.sh` and `python3 -B tools/check_tex_parity.py --site`. Check a passage through the resulting `_site/index.html` and follow a claim in both directions. A successful build cannot judge the proof.
