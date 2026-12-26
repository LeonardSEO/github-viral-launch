# Changelog

## 0.2.0 — 2026-12-26

- **License change:** this release is under MITNC-1.0. Version 0.1.0 was released under MIT. See [LICENSE](LICENSE).
- Added a repository blueprint: targets for the name, description, topics, and visuals, a README template, and the evidence behind each number.
- Check 1 now asks for visual proof of the result. A GIF is optional, and a logo or decorative banner does not count.
- The launch playbook now concentrates attention on one day, tests the quick start with real people first, and explains the conflicting evidence on posting times.
- Added tested Windows installation steps and a Windows CI job (#1).
- Added a worked audit of a documentation-only repository (#2).
- The bug form now has optional fields for the agent, operating system, and installer version (#3).
- Fixed `scripts/check.py`, which crashed on Windows because it did not read files as UTF-8. It also no longer treats links inside code blocks as real links.

Thanks to @Aaditya1305 for the pull requests on #1, #2, and #3.

## 0.1.0 — 2026-11-02

- Initial public release with a fixed 16-point repository launch audit.
- Evidence-aware PASS, FAIL, UNKNOWN, and NOT APPLICABLE outcomes.
- Local improvement workflow, organic distribution playbook, and day-1/7/30 measurement guidance.
- Compliant Show HN author brief, contribution templates, and launch media.
