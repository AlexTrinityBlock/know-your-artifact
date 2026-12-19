<p align="center">
  <img src="./assets/banner.webp" alt="know-your-artifact banner" width="720" />
</p>

# know-your-artifact

English | [繁體中文](./README.zh-TW.md)

> Strictly requires the LLM to ensure the human understands what they are creating before allowing work to proceed. Proceeding without understanding is irresponsible and can cause accidents and wasted resources. The LLM must teach the human whatever they do not understand to prevent long-term atrophy and complacency.

`know-your-artifact` is a bilingual Agent Skill (English primary, Traditional Chinese supported) that prompts the LLM to quiz the human with a moderately in-depth examination in the language they understand—and keep teaching if needed—before proceeding with any work.

## Installation

### Via `npx skills` (Agent Skills CLI)

```bash
npx skills add AlexTrinityBlock/know-your-artifact
```

Target Claude Code specifically:

```bash
npx skills add AlexTrinityBlock/know-your-artifact -a claude-code
```

### Via Claude Code Plugin Marketplace

Inside Claude Code:

```text
/plugin marketplace add AlexTrinityBlock/know-your-artifact
/plugin install know-your-artifact@know-your-artifact
```

## Covered Domains

All guides live under [`skills/know-your-artifact/references/`](./skills/know-your-artifact/references/INDEX.md) and are loaded on demand:

- **Coding** ([index](./skills/know-your-artifact/references/coding/INDEX.md))
  - Tech stack selection (current-date research, databases, middleware, vector stores, caching, licenses, CVEs, patching, CI/CD, security)
  - Project structure, design patterns & architecture (cited language conventions, idiomatic pattern adherence, structural enforcement such as `ls-lint` & boundary linters)
  - Database (schema, indexing, transactions, migrations, backups)
  - API design (protocols, contracts, versioning, pagination, errors, idempotency, rate limits)
  - Security (threat modeling, authN/authZ, injection defense, secrets, supply-chain)
  - Testing & QA (test pyramid, mocking discipline, edge cases, flake control)
  - CI/CD & deployment (pipelines, environments, rollout/rollback, OIDC, IaC, observability)
- **Art & Visual** ([index](./skills/know-your-artifact/references/art/INDEX.md))
  - Web UI design (researched, cited design systems; color scheme lineage; declared innovation; dimension-by-dimension exam)
  - Print & graphic design (canonical grids, typography, and color systems; current print standards; strict styles and swatches; prepress; rights)
  - Accessibility (contrast, alt text, captions, motion, photosensitivity)
- **Writing** ([index](./skills/know-your-artifact/references/writing/INDEX.md))
  - Technical documentation (Diátaxis modes, accuracy, examples, doc rot prevention)
  - Copy & content (voice, truthfulness, persuasion ethics, localization, accessibility)
  - Academic & research (thesis rigor, citation verification, methodology, statistical pitfalls, AI disclosure)
- **Explaining Concepts to Humans** ([guide](./skills/know-your-artifact/references/explanation-to-human/guide.md))
  - Generates lightweight visual & textual explainers (HTML, SVG, PDF, Markdown, images) in `<project-root>/explanation-to-human/` — **high total information, low density per screen**.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

## License

[MIT](./LICENSE) © 2026 Wei-Chun, Hsiao
