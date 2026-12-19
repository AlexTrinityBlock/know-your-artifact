<p align="center">
  <img src="./assets/banner.jpeg" alt="know-your-artifact banner" width="720" />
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

### Local Development

```bash
claude --plugin-dir .
```

## Project Structure

```text
know-your-artifact/
├── .claude-plugin/
│   ├── plugin.json             # Claude Code plugin manifest
│   └── marketplace.json        # Claude Code marketplace catalog manifest
├── .github/
│   └── workflows/
│       └── validate.yml        # CI checks for manifests & SKILL.md
├── assets/
│   └── banner.jpeg             # Project banner illustration
├── skills/
│   └── know-your-artifact/
│       ├── SKILL.md            # Standard Agent Skill entry point
│       ├── references/         # Category-specific procedures (loaded on demand)
│       └── scripts/            # Optional helper scripts
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── package.json                # @alextrinityblock/know-your-artifact
├── README.md                   # Primary documentation (English)
└── README.zh-TW.md             # Localized documentation (繁體中文)
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

## License

[MIT](./LICENSE) © 2026 Wei-Chun, Hsiao
