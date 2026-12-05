# Development agent instructions

Task SG-WF-001: establish a reversible workflow and validate the existing catalogs.

- Preserve all existing source and assets; branch from main and never merge without owner approval.
- Read docs/ARCHITECTURE.md, docs/CONTRIBUTING.md and docs/ROADMAP.md before changes.
- Run `python tools/validate_catalogs.py` before proposing integration. Test changed engine builds separately; report untested runtime behavior.
- Record objective, baseline SHA, affected files, acceptance criteria, test output and blockers in the pull request.
- Do not commit secrets or unlicensed assets, delete unique files, deploy publicly or incur charges without approval.
- Codex handoff is manual until direct dispatch is verified.

Acceptance for SG-WF-001: isolated branch, readable instructions, successful catalog validation, and a reviewable PR with main unchanged.
