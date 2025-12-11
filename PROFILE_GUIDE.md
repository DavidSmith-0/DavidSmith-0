Profile organization guide

Purpose
This guide describes a simple, repeatable structure to make your GitHub profile and repositories clean, discoverable, and employer-ready.

Naming conventions
- Use short hyphen-separated names with optional category prefix: ai-, infra-, web-, sec-, demo-
  Examples: ai-recommender, infra-secure-foundation, web-portfolio

Per-repo layout (recommended)
- README.md  — TL;DR, problem, solution, tech, quickstart, tests, contact
- src/       — production code
- infra/     — Terraform/CloudFormation/ARM templates
- docs/      — architecture, notes, diagrams
- notebooks/ — experimental notebooks (separate from src)
- tests/     — unit & integration
- .github/   — actions, issue templates, workflows

Essential files to add
- LICENSE (MIT recommended unless you prefer otherwise)
- CONTRIBUTING.md
- CODEOWNERS (at least for main repos)
- SECURITY.md (how to report vulnerabilities)
- ISSUE_TEMPLATEs

Topics & badges
- Add topics: AI, mlops, cloud, security, kubernetes, terraform, python
- Add badges for build status, license, coverage, latest release

Automation & security
- Enable Dependabot alerts & automated security updates
- Add basic CI: lint, unit tests, build
- Add SAST/secret scanning where available

Repo standardization PR checklist (use when creating PRs to standardize repos)
- [ ] Add/replace README.md with TL;DR and quickstart
- [ ] Add LICENSE
- [ ] Add CONTRIBUTING.md
- [ ] Add CODEOWNERS
- [ ] Create .github/ with ISSUE_TEMPLATE and workflows for CI
- [ ] Add topics to repository
- [ ] Enable Dependabot & basic security scanning

Quick PR template (use in PR description when standardizing a repo)
Summary
- What: Standardize README and add repo hygiene files
- Why: Improve discoverability and make this repo employer-ready

Changes
- Added/updated README.md with TL;DR, quickstart, and tech stack
- Added LICENSE (MIT)
- Added CONTRIBUTING.md and CODEOWNERS
- Added .github/ISSUE_TEMPLATEs and basic CI workflow
- Added topics: ai, mlops, cloud, security (adjust as appropriate)

Remaining manual actions (for repo owner)
- Update any project-specific links and add screenshots/demos
- Confirm CODEOWNERS and reviewers
- Pin the repo on your profile if it is a showcase project
