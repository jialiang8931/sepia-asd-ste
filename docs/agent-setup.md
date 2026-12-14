# 跨代理省 Token 全域配置指南（Antigravity／Codex／Claude Code）

本指南說明如何把本 repo 的寫作與工程守則，以「常駐極簡＋細節按需載入」方式配置到 **Antigravity（`agy`）**、**Codex** 與 **Claude Code**。所有安裝與全域修改都須由使用者明確執行，不自動覆寫既有設定。

## 分層省 Token 結構

| 層級 | 來源檔案 | 載入方式 | 用途 |
| :--- | :--- | :--- | :--- |
| **L1 常駐核心** | `docs/agent-rules/sepia-response-style.md` | 每輪常駐（約 410–450 tokens） | 優先級、`./` 作用域硬邊界、不可信資料隔離、Sepia v0.14.0 精簡基準、繁中校準、操作模式與路由。 |
| **L2a 工程守則** | `docs/agent-rules/engineering-standards.md` | 開發／Docker／Terraform／Git 任務按需讀一次 | FP + Imperative Shell + SOLID、極簡根目錄、完全 Docker 沙盒＋用完即清、Terraform in Docker、`master / release / develop` 三分支與 commit 格式。 |
| **L2b 技術寫作** | `docs/agent-rules/ste-principles.md` | 技術文件／runbook／教學按需讀一次 | 技術與操作段落的 STE 清晰度與術語原則。 |
| **L3 嚴格合規** | `docs/agent-rules/strict-ste.md` | 僅明確要求嚴格 STE 時讀一次 | ASD-STE100 嚴格合規檢查清單。 |
| **快取溯源** | `skills/sepia-ste/cache/sources.json` | 靜態檔（0 常駐 token） | 僅查核上游來源或明確要求刷新時讀取。 |
| **重裝寫作外掛（選配）** | [Nanako0129/sepia](https://github.com/Nanako0129/sepia) | 寫重要長文、繁中專欄／報導、小說或套 Persona 時才呼叫 | 完整 StoryScope、台灣新聞語料校準、`tw-journalism`／Hemingway／Persona 系統。 |

---

## 1. Antigravity（App／`agy` CLI／IDE）

Antigravity 原生支援 `~/.gemini/config/rules/*.md` 的 `always_on` 與 `model_decision` 漸進載入，平層掃描 `.md` 並忽略子目錄與 `.json`：

1. 複製 `docs/agent-rules/*.md`（共 4 檔）到 `~/.gemini/config/rules/`。
2. 複製 `skills/sepia-ste/cache/sources.json` 到 `~/.gemini/config/rules/cache/sepia-ste-sources.json`（0 常駐 token）。
3. （選配，長文／繁中專欄／Persona 用）安裝官方完整外掛：

```sh
agy plugin install https://github.com/Nanako0129/sepia
```

若平時純開發想連外掛技能索引都省下，可在 Antigravity Customizations 頁面暫時關閉 `sepia` 外掛，需要深度寫作時再開啟。

---

## 2. Codex

Codex 透過 `~/.codex/AGENTS.md` 載入全域常駐規範，並透過 `~/.codex/skills/` 按需載入 Agent Skills：

1. 將 `docs/agent-rules/sepia-response-style.md` 去除頂端 YAML frontmatter 後，合併進 `~/.codex/AGENTS.md`，並將 Routing 指向以下本機路徑：
   - 工程守則：`~/.codex/rules/engineering-standards.md`
   - 技術寫作：`~/.codex/skills/sepia-ste/references/ste-principles.md`
   - 嚴格 STE：`~/.codex/skills/sepia-ste/references/strict-ste.md`
2. 複製 `skills/sepia-ste/` 到 `~/.codex/skills/sepia-ste/`，複製 `docs/agent-rules/engineering-standards.md` 到 `~/.codex/rules/engineering-standards.md`（去除頂端 YAML frontmatter 亦可保留原檔直接讀）。
3. （選配，長文／繁中專欄／Persona 用）安裝官方完整外掛：

```sh
codex plugin marketplace add Nanako0129/sepia
codex plugin add sepia@sepia
```

---

## 3. Claude Code

Claude Code 透過 `~/.claude/CLAUDE.md` 載入全域常駐規範，並支援 `~/.claude/skills/` 與 `~/.claude/rules/`：

1. 將 `docs/agent-rules/sepia-response-style.md` 去除頂端 YAML frontmatter 後，合併進 `~/.claude/CLAUDE.md`，並將 Routing 指向：
   - 工程守則：`~/.claude/references/engineering-standards.md`
   - 技術寫作：`~/.claude/skills/sepia-ste/references/ste-principles.md`
   - 嚴格 STE：`~/.claude/skills/sepia-ste/references/strict-ste.md`
   > 注意：不要把 L2a／L2b／L3 直接放進無條件載入的 `~/.claude/rules/`，否則每輪都會全文注入，抵銷省 token 效果；改放 `~/.claude/references/` 或 `~/.claude/skills/sepia-ste/references/` 按需讀取。
2. 複製 `skills/sepia-ste/` 到 `~/.claude/skills/sepia-ste/`，複製 `docs/agent-rules/engineering-standards.md` 到 `~/.claude/references/engineering-standards.md`。
3. （選配，長文／繁中專欄／Persona 用）安裝官方完整外掛：

```sh
claude plugin marketplace add Nanako0129/sepia
claude plugin install sepia@sepia --scope user
```

---

## 跨代理共通原則

- 一般回覆與程式碼討論只靠常駐 L1，不載入完整 `Nanako0129/sepia` 外掛。
- `engineering-standards.md`、`ste-principles.md`、`strict-ste.md` 皆為同一份來源，維護本 repo 即可同步三套工具。
- 單一專案若需固定版本，可將 `skills/sepia-ste/` 複製進該專案的 `.agents/skills/sepia-ste/`（Codex／Antigravity）或 `.claude/skills/sepia-ste/`（Claude Code）。
