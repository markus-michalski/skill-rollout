# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Nothing yet

### Changed
- Skills name their model by alias (`opus`, `sonnet`, `haiku`) instead of a fixed version, so they follow the current Claude generation. Short lookup and data-entry skills use `inherit` and stay on the session model, which avoids re-reading the conversation without cache. A smoke test rejects fixed model IDs in skill frontmatter

### Deprecated
- Nothing yet

### Removed
- Nothing yet

### Fixed
- Nothing yet

### Security
- Nothing yet

## [1.4.6] - 2026-08-05

### Fixed
- treat annotated permanent BLOCKED as done in Select phase (#68)

## [1.4.5] - 2026-08-01

### Fixed
- verify branch advance, guard pre-push, and live-check batch selection (#66)

## [1.4.4] - 2026-07-30

### Changed
- require a global-singleton audit before building testdata skills (#62)

### Fixed
- migrate FastMCP to MCPServer, pin SDK (#60)

## [1.4.3] - 2026-07-28

### Fixed
- rescue dirty stale worktrees instead of force-removing them (#58)

## [1.4.2] - 2026-07-27

### Fixed
- try both known reviewer agentType names, close null-result gap (#56)

## [1.4.1] - 2026-07-27

### Fixed
- correct Stage B reviewer agentType to resolvable name (#54)

## [1.4.0] - 2026-07-26

### Fixed
- guard null agent() results and pre-flight MCP connectivity (#53)
- add "Workflow" permission to the list

## [1.3.1] - 2026-07-25

### Fixed
- stop Stage C flagging its PR-creation bypass as needsHumanReview (#50)

## [1.3.0] - 2026-07-25

### Added
- triage needsHumanReview entries against filed issues/PRs (#49)

### Fixed
- make batch-digest.md append order structurally correct (#48)
- never raw-copy SKILL.md into the operator's dev checkout (#47)

## [1.2.1] - 2026-07-25

### Added
- add batch-start log for every rollout run (#43) (#43)

## [1.2.0] - 2026-07-24

### Added
- add chat heartbeats for batch phase transitions (#39) (#41)

### Fixed
- write batch-digest header during first-ever onboarding run (#42)

## [1.1.1] - 2026-07-24

### Added
- provision sandbox for real after guard verification (#37) (#38)

## [1.1.0] - 2026-07-24

### Added
- replace sandbox-conversation gate with testdata skills (#36)
- add shared-mutable-per-entity scope category (#34)
- add per-plugin MCP Surface Register (#26, #27) (#30)
- define fixed PR/commit/issue title convention for target-repo work (#29)
- add 🟩 READ-ONLY tier to bypass sandbox gate for read-only skills (#25)

### Changed
- document Auto Mode requirement for unattended batches (#32)
- track .claude/settings.json permission allowlist (#31)

### Fixed
- reconcile keep/discard mechanics with Stage A's no-commit boundary (#23)

## [1.0.3] - 2026-07-23

### Fixed
- mandate scoped commit + safe push-retry for skill-evals writes (#21)

## [1.0.2] - 2026-07-23

### Fixed
- live-verify PR merge state instead of trusting stale prose (#19)

## [1.0.1] - 2026-07-23

### Added
- restructure per-skill rollout as sibling pipeline stages (#17)

### Fixed
- prohibit subagent-spawn in generated live-tier Prompt 3 (#15) (#16)
- replace unavailable Task/Agent reviewer with manual review criteria (#12) (#14)
- write loop-log.md per iteration during Prompt 2, not only at skill-end (#11)

## [1.0.0] - 2026-07-22

### Added
- migrate generic docs into the plugin (reference/) (#5)
- add setup, configure, status, and help skills (#4)
- add the run skill (batch rollout entry point) (#3)
- bring the batch workflow in-plugin (#2)

### Changed
- add Unreleased comparison link to CHANGELOG
- colocate per-plugin playbook with its eval state (#7)
- add smoke-test suite and CI matrix (#1)
- Initial plugin scaffold

### Fixed
- actually invoke code-reviewer subagent in autonomous mode (#9)
- bind referenceDir/skillEvalsDir for target-repo Onboard agent (#8)
- remove private-doc dependency, make onboarding self-contained (#6)

[1.0.0]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.0.0
[1.0.1]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.0.1
[1.0.2]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.0.2
[1.0.3]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.0.3
[1.1.0]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.1.0
[1.1.1]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.1.1
[1.2.0]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.2.0
[1.2.1]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.2.1
[1.3.0]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.3.0
[1.3.1]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.3.1
[1.4.0]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.0
[1.4.1]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.1
[1.4.2]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.2
[1.4.3]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.3
[1.4.4]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.4
[1.4.5]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.5
[1.4.6]: https://github.com/markus-michalski/skill-rollout/releases/tag/v1.4.6
