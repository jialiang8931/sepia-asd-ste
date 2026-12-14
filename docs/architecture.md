# 架構參考與本 repo 的邊界

`sepia-asd-ste` 是跨代理寫作輔助技能與工程規範參考庫。下列是專案配置與開發參考，不授權在未經確認下自動改造既有目標專案。

## 實際專案的配置參考

預設根目錄只保留 `AGENTS.md`、`README.md`、`.gitignore`（僅在需要 repo 層級中繼檔如 `LICENSE`、`.gitattributes` 時才加入；若工具確實強制要求根目錄設定檔，先說明限制與替代方案並取得允許）。其他設定、依賴及鎖檔放在對應資料夾，目錄只在實際需要時建立：

```text
contracts/                 核准的 API、資料與架構契約
services/<service>/core/   純業務規則、不可變資料
services/<service>/shell/  邊界驗證、IO、外部整合
infra/docker/              容器與工具鏈設定
infra/terraform/           基礎設施宣告與版本鎖定
scripts/                   單一用途、無隱藏參數的入口
tests/                     核心、契約與整合測試
docs/                      需求、架構、操作、跨代理規則檔與設定指南
tools/                     必要時才加入的容器化工具
skills/                    明確選用的輔助技能
```

Terraform 的環境設定、provider 鎖檔及有真實重用需求的 modules 放在 `infra/terraform/`，不在根目錄建立設定，不為範例建立空環境。Terraform 只在 Docker 執行。Docker 與 Docker Compose 資源於開發、建置、測試或驗證完成後立即清理釋放，除非明確要求長期運行。

## 程式責任（FP + Imperative Shell + SOLID）

資料方向是外部輸入、shell 驗證、core 純計算、shell 執行必要 IO，最後輸出。相依方向為 `shell -> core`，並依語言慣用落實 SOLID，不為形式堆疊無用抽象。

既有 `services/sample/core/quantities.py` 對不可變 tuple 計算總數，負數是業務錯誤。外殼 `services/sample/shell/main.py` 處理 JSON、型別驗證、stdin、stdout、stderr 及 exit code。

輸入契約在 `contracts/sample-request.schema.json`，外殼的解析另拒絕布林及小數表示。這是示範，不是其他專案必用的業務邏輯。

目前檢查只覆蓋本 repo 的結構、腳本及 Python 範例，不能證明其他專案、其他語言或所有函數純度。

## 作用域與 Git 方向

所有檔案寫入與執行副作用限縮於當下專案資料夾（`./`）；`./` 以外最多唯讀，跨目錄操作須先取得明確放行。

採用 `master`、`release`、`develop` 三分支模型：日常開發於 `develop`，從 `develop` 開 `<type>/<具體目的>` 工作分支（例如 `feat/<new-feature>`），開發並驗證確認無誤、經核准後再 merge 回 `develop`。僅在明確授權發布或合併時才切換至 `master` 或 `release`。提交或推送授權不等於合併或發布授權。

Commit 格式為 `<type>(<file>): <中文描述>`，依實際行為使用 `feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`perf`、`style` 等前綴。不移動或重建既有版本標籤。
