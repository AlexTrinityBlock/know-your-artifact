# Contributing to know-your-artifact

Thank you for your interest in contributing!

## Language Convention

- **English** is the primary language of this repository (`SKILL.md`, `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`).
- **Traditional Chinese** (`README.zh-TW.md`) is maintained alongside `README.md`. When updating `README.md`, please keep `README.zh-TW.md` in sync.

## Local Validation

Before opening a pull request, run the same checks used by CI:

1. Validate JSON manifests:
   ```bash
   node -e "for (const f of ['package.json', '.claude-plugin/plugin.json', '.claude-plugin/marketplace.json']) { JSON.parse(require('fs').readFileSync(f, 'utf8')); console.log('OK:', f); }"
   ```
2. Validate `SKILL.md` YAML frontmatter:
   ```bash
   node -e "const c = require('fs').readFileSync('skills/know-your-artifact/SKILL.md', 'utf8'); const m = c.match(/^---\r?\n([\s\S]*?)\r?\n---/); if (!m || !/^name:\s*\S+/m.test(m[1]) || !/^description:\s*\S+/m.test(m[1])) throw new Error('Invalid SKILL.md frontmatter'); console.log('OK: SKILL.md');"
   ```
3. Preview npm package contents:
   ```bash
   npm pack --dry-run
   ```

## Pull Request Workflow

1. Create a feature branch from `develop`.
2. Make focused, well-described changes.
3. Ensure all validation checks pass.
4. Open a pull request targeting `develop`.
