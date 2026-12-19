<p align="center">
  <img src="./assets/banner.jpeg" alt="know-your-artifact banner" width="720" />
</p>

# know-your-artifact

[English](./README.md) | 繁體中文

> 強制要求 LLM 在推進工作前，確保人類徹底理解自己正在建立的產物。在不理解的情況下盲目推進是不負責任的，可能導致事故與資源浪費；LLM 必須教會人類不懂的地方，以防止長期能力退化與自滿。

`know-your-artifact` 是一個雙語 Agent Skill（英語為主專案，支援繁體中文）。它要求 LLM 在動手前以使用者熟悉的語言進行**深度中等的考試**，若使用者不懂，則先評估程度並持續教學，直到確認學會為止。

## 安裝方式

### 透過 `npx skills`（Agent Skills CLI）

```bash
npx skills add AlexTrinityBlock/know-your-artifact
```

指定安裝至 Claude Code：

```bash
npx skills add AlexTrinityBlock/know-your-artifact -a claude-code
```

### 透過 Claude Code 原生外掛市集

在 Claude Code 中輸入：

```text
/plugin marketplace add AlexTrinityBlock/know-your-artifact
/plugin install know-your-artifact@know-your-artifact
```

### 本地開發測試

```bash
claude --plugin-dir .
```

## 專案結構

```text
know-your-artifact/
├── .claude-plugin/
│   ├── plugin.json             # Claude Code 外掛清單
│   └── marketplace.json        # Claude Code 市集目錄清單
├── .github/
│   └── workflows/
│       └── validate.yml        # 自動檢查 JSON 與 SKILL.md 格式的 CI
├── assets/
│   └── banner.jpeg             # 專案主視覺插畫
├── skills/
│   └── know-your-artifact/
│       ├── SKILL.md            # 標準 Agent Skill 入口檔
│       ├── references/         # 依造物類別載入的操作指引（按需讀取）
│       └── scripts/            # 選用輔助腳本
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── package.json                # @alextrinityblock/know-your-artifact
├── README.md                   # 主說明文件（英文）
└── README.zh-TW.md             # 繁體中文說明文件
```

## 參與貢獻

歡迎參與貢獻！發送 Pull Request 前請先閱讀 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 授權條款

[MIT](./LICENSE) © 2026 Wei-Chun, Hsiao
