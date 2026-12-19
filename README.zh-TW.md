<p align="center">
  <img src="./assets/banner.webp" alt="know-your-artifact banner" width="720" />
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

## 當前涵蓋領域

所有指引皆位於 [`skills/know-your-artifact/references/`](./skills/know-your-artifact/references/INDEX.md)，會依任務按需載入：

- **程式開發（Coding）**（[索引](./skills/know-your-artifact/references/coding/INDEX.md)）
  - 技術選型（依當前系統日期搜尋最新與主流方案，涵蓋資料庫、中間件、向量資料庫、快取、License、CVE、修補與 EOL、CI/CD、安全機制）
  - 專案結構、設計模式與架構（搜尋並引用該語言已知專案結構、驗證慣用設計模式遵守度、以 `ls-lint` 與邊界檢查等工具或替代方案維持結構強健）
  - 資料庫（Schema、索引、交易隔離、Migration、備份復原）
  - API 設計（協定、契約、版本管理、分頁、錯誤語意、冪等、限流）
  - 安全性（威脅建模、AuthN/AuthZ、注入防禦、機密管理、供應鏈安全）
  - 測試與 QA（測試金字塔、Mock 紀律、邊界條件、不穩定測試控制）
  - CI/CD 與部署（Pipeline、環境一致、部署與回滾策略、OIDC、IaC、可觀測性）
- **藝術與視覺（Art & Visual）**（[索引](./skills/know-your-artifact/references/art/INDEX.md)）
  - 網頁 UI 設計（上網搜尋、引用知名設計系統；色彩來源可追溯；創新需明列；逐維度考試）
  - 平面與印刷設計（經典網格、字體排印與色彩系統；最新印刷標準；嚴格使用樣式與色票；印前檢查；授權）
  - 無障礙（對比、替代文字、字幕、動態、光敏感）
- **文本與寫作（Writing）**（[索引](./skills/know-your-artifact/references/writing/INDEX.md)）
  - 技術文件（Diátaxis 分類、準確性、範例、防止文件腐化）
  - 文案與內容（語氣、真實性、說服倫理、在地化、無障礙）
  - 學術與研究（論點嚴謹度、引用查核、研究方法、統計陷阱、AI 揭露）
- **向人類解釋概念（Explanation to Humans）**（[指引](./skills/know-your-artifact/references/explanation-to-human/guide.md)）
  - 在 `<專案目錄>/explanation-to-human/` 產出輕量圖文解說（HTML、SVG、PDF、Markdown、圖片等），遵循**總資訊量高、每頁每畫面資訊密度低**的原則。

## 參與貢獻

歡迎參與貢獻！發送 Pull Request 前請先閱讀 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 授權條款

[MIT](./LICENSE) © 2026 Wei-Chun, Hsiao
