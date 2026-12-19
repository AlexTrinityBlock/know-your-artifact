# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Removed
- Print & graphic design guide (`references/art/print-and-graphic/`): out of the maintainer's area of expertise.

### Changed
- Web UI guide: added the **Familiar** principle (Jakob's Law). Copying the interaction behavior of mainstream products the users already use is encouraged, cited from official help documentation, copying behavior but never visual identity (§1, §2.2, §2.3, §3, §4.2.1).
- Web UI guide: replaced the narrow allowed-literal list with the rule "visual design language → token; layout arithmetic → literal" (`fr`, percentages, ratios, `calc()` multipliers, structural integers, viewport extents). Line height and hairline borders stay tokens (§6.1).
- Web UI guide: added a rule that a lint-disable repeated three or more times means the config or token set has a gap (§6.2).

### Added
- Web UI guide §6.3: ratchet / baseline strategy for adopting tokens in an existing codebase (measure, baseline, block only new violations, burn down by value).
- Web UI guide §4.4: CJK and multilingual typography (`lang` tagging, per-locale font stacks and line heights as tokens, mixed-script spacing, line breaking, text expansion, font delivery).

## [0.1.0] - 2026-12-19

### Added
- Initial bilingual project skeleton (English primary, Traditional Chinese `README.zh-TW.md`).
- Claude Code plugin & marketplace manifests (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`).
- npm package manifest (`@alextrinityblock/know-your-artifact`) with `publishConfig.access: "public"`.
- Core `skills/know-your-artifact/SKILL.md` entry point with placeholder `references/` and `scripts/` directories.
- Crystal storybook banner illustration (`assets/banner.webp`).
- `CONTRIBUTING.md`, `CHANGELOG.md`, `.gitignore`, and GitHub Actions validation workflow (`.github/workflows/validate.yml`).
