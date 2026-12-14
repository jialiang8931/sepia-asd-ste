# sepia-asd-ste

跨代理（Antigravity／Codex／Claude Code）省 Token Sepia／STE 寫作輔助技能與工程規範參考庫，供個人按需取用，不是主導專案開發的強制框架。

## 輔助用途與跨代理配置

主要寫作技能在 `skills/sepia-ste/`，跨代理分層全域規則檔在 `docs/agent-rules/`，Antigravity（`agy`）、Codex 與 Claude Code 的配置方式見 `docs/agent-setup.md`。

- **一般寫作與日常回覆**：常駐精簡 Sepia 基準（吸收 [Nanako0129/sepia](https://github.com/Nanako0129/sepia) v0.14.0 重點：不可信資料防線、繁中精煉與台灣標點、refactor 刪除／還原雙測試、recreate 承諾強度鎖定）。
- **技術與操作文件**：按需疊加 STE 原則；嚴格 ASD-STE100 僅在明確要求時啟用（摘要不是完整標準或字典，不宣稱合規）。
- **長文、繁中專欄、小說或 Persona**：按需呼叫另行安裝的官方 `Nanako0129/sepia` 完整外掛／技能，平時不載入以節省 token。

FP + Imperative Shell + SOLID、極簡根目錄、完全 Docker 沙盒（含用完即清）、Terraform in Docker、AWS 與單一用途 scripts 規範供開發與全域守則取用。使用寫作技能不代表強制改造既有專案；與既有專案契約或 `AGENTS.md` 衝突時，先指出衝突再由使用者裁決。

## 內容配置

預設根目錄只保留 `AGENTS.md`、`README.md`、`.gitignore` 三個檔案，其餘內容放在職責明確的資料夾：

```text
AGENTS.md
README.md
.gitignore
contracts/
services/sample/
  core/
  shell/
infra/
  docker/
    Dockerfile
    Dockerfile.dockerignore
  terraform/
    README.md
  deployments/production/
    README.md
scripts/
  validate.sh
  test.sh
tests/
tools/
docs/
  agent-rules/
    sepia-response-style.md
    engineering-standards.md
    ste-principles.md
    strict-ste.md
  agent-setup.md
skills/sepia-ste/
```

`services/sample/` 是既有 Python 示範，不是應用程式必備骨架。`infra/terraform/` 目前只有存取及執行邊界說明，沒有資源、工具映像或 plan/apply 入口。部署文件不是後續開發計畫。

實際專案的架構配置與 Git 規範參考 `docs/architecture.md`；不為湊齊架構建立空目錄或新增功能。

## 本機驗證

單純閱讀文件或使用寫作技能，不需要執行本 repo 的驗證。維護本 repo 時，可明確執行：

```sh
./scripts/validate.sh
```

既有入口先在 Docker 使用鎖定的 Gitleaks 映像掃描，再檢查本 repo 的結構、腳本與 Python 範例，最後執行測試。它不是其他專案的開發閘門。只執行既有測試：

```sh
./scripts/test.sh
```

兩個入口都不接受參數，第一次執行需要 Docker 映像下載權限。本機允許安裝 Docker、AWS CLI、Git；其他開發工具走容器，不要求主機安裝 Python、Terraform 或 Gitleaks。驗證或開發結束後，立即清理臨時 Docker／Docker Compose 容器、網路、volume 與暫存映像，避免持續佔用儲存空間（除非明確要求長期運行）。這兩個入口不需要 AWS 身份，不讀取或掛載 `~/.aws`。

GitHub Actions 維持停用，沒有 workflow。不自動串接驗證、commit、push、tag 或部署，未經明確核准不新增 CI/CD。

## 開發與重用

採用 `master`、`release`、`develop` 三分支模型：日常開發於 `develop`，從 `develop` 建立 `<type>/<具體目的>` 工作分支（例如 `feat/<new-feature>`），開發並驗證確認無誤且經核准後 merge 回 `develop`。僅在明確授權發布或合併時才切換操作 `master` 或 `release`。

Commit 使用 `<type>(<file>): <中文描述>`，例如 `docs(AGENTS.md): 補充分支與提交規範`。詳見 `AGENTS.md`。

優先按需取用技能、規則檔與文件，不必複製整個 repo 或重排既有專案。詳見 `docs/reuse.md` 與 `docs/agent-setup.md`。

`0.0.0`、`latest` 保留歷史版本，仍包含最初的 workflow。標籤不移動、不重建，也不代表部署完成。
