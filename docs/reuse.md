# 按需重用輔助內容

優先取用 `skills/sepia-ste/`、`docs/agent-rules/` 或需要的參考文件，不必複製整個 repo、重排專案或安裝驗證工具。跨代理（Antigravity、Codex、Claude Code）的省 token 安裝步驟見 `docs/agent-setup.md`。

目標專案自己的需求、契約與 `AGENTS.md` 若與本規範衝突，先指出衝突並交由使用者裁決，不靜默覆寫。FP + Imperative Shell + SOLID、極簡根目錄、完全 Docker 沙盒（含用完即清）、Terraform in Docker、AWS 及 scripts 規範可作為全域工程守則或按專案明確採用。GitHub 的 Use this template 只是取得完整內容的可選方式，不是預設步驟。

本 repo 的驗證只檢查自身結構與既有 Python 示範，不是所有專案的開發閘門，也不證明其他語言符合架構。不要為使用輔助工具而新增測試階段或部署流程。

本機允許安裝 Docker、AWS CLI、Git。其他開發工具與 Terraform 透過容器執行，且 Docker／Docker Compose 資源於開發、測試或驗證完成後立即釋放（除非明確要求長期運行）。全域技能安裝或 `~/.gemini/config/rules/`、`~/.codex/AGENTS.md`、`~/.claude/CLAUDE.md` 修改皆屬 `./` 以外的操作，須各自明確授權，不自動覆寫既有內容。

GitHub Actions 維持停用，不提供 CI/CD。由此建立的新 repo 不保證繼承 GitHub 設定；不得因複製文件就假設 Actions 已停用，也不擅自新增自動化。

維護本 repo 時採 `master`、`release`、`develop` 三分支模型：從 `develop` 開 `<type>/<具體目的>` 分支，確認無誤且經核准後 merge 回 `develop`。Commit 使用 `<type>(<file>): <中文描述>`。合併 `master`／`release` 與移動標籤皆須各自取得授權。

`0.0.0`、`latest` 保留歷史版本，仍含初始 workflow。不移動或重建標籤，也不把標籤當作部署成功。

ASD-STE100 完整標準及字典未包含或重新授權。Sepia v0.14.0 摘要來源及上游位址記錄於 `skills/sepia-ste/cache/sources.json`。長文、繁中專欄、小說或 Persona 需求可另行安裝官方 [Nanako0129/sepia](https://github.com/Nanako0129/sepia) 外掛按需呼叫。技能摘要只在明確要求更新時刷新，不在一般使用時自動抓取來源。
