# agent-rdq

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

全域技能 `rdq` 的正本（`skills/rdq/`）：RDQ Method（需求探索四象限法）需求訪談技能，Claude Code、Codex、OpenCode、AntiGravity 四家共用同一份內容。

## 待辦

- [ ] 在四家 Agent 實測：明確觸發、模糊任務的同意閘門、訪談、規格卡確認、小修改不觸發

## 專案專屬規則

- 修改前先確認計畫，優先保留原有的 RDQ 方法論、題庫與資料結構。
- 跨 Agent 共用邏輯只維護一份，不複製成四份。技能本體不寫死特定 Agent 的工具名稱，平台差異寫成「使用目前 Agent 可用的能力，不可用時的退路」。
- `skills/rdq/` 是唯一的配送邊界，裡面只放執行時要用的檔；專案文件與腳本放在它外面。安裝副本看不到 `README.md`，技能本體不可引用它。
- 改動技能後跑 `pwsh scripts/validate-skill.ps1`，通過後說「同步技能」，由 `skill-sync` 更新四家的安裝副本。未經使用者明確要求，不改動安裝副本。
- 前向測試（驗證技能會不會主動提議）的測試提示不可寫「Use RDQ」之類的字眼，那會被當成明確啟用，結果沒有意義。
- repo 是公開的，不得加入金鑰、個資或未公開素材。

## 工作約定

- 同步：GitHub `changyiwu/agent-rdq`（公開）；Obsidian 筆記 `agent-rdq/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
