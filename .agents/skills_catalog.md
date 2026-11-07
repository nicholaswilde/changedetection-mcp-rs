# Skills Catalog

| Skill | Description | Task / Command |
|---|---|---|
| [`build-fix`](skills/build-fix/SKILL.md) | Builds the project for specified architecture, fixes compilation issues, and runs tests. | `/build-fix <architecture>` |
| [`live-test`](skills/live-test/SKILL.md) | Runs live CI suite against a real ChangeDetection.io instance using credentials from `.env`. | `/live-test` or `task test:live` |
| [`release`](skills/release/SKILL.md) | Automates versioning, tagging, and deployment for the project. | `/release` |
| [`release-summary`](skills/release-summary/SKILL.md) | Generates clean GitHub release summary based on git logs. | `/release-summary [range]` |
| [`test-fix`](skills/test-fix/SKILL.md) | Runs full CI test suite (fmt, lint, clippy, cargo tests) and autonomously fixes failures. | `/test-fix` or `task test:ci` |
