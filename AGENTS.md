# Codex 功能樹狀圖

## 專案定位
- 這是一個單頁互動心智圖網站，用來展示 Codex Agent 可協助博士研究生完成的研究、資料整理、寫作、簡報、多媒體、自動化、教學與行政管理工作。
- 主要入口是 `index.html`。
- 本機預覽使用 `npm run dev`，預設開在 `http://localhost:4173`。
- 語法檢查使用 `npm run check`。

## 工作邊界
- 修改互動功能或畫面時，優先維持單頁靜態網站架構，不新增框架，除非使用者明確要求重構。
- 不要提交 `.codex/`、`.claude/`、`.env`、金鑰、憑證或 `node_modules/`。
- 若要部署，先確認 Vercel 專案與 GitHub repo 目標，因目前 git remote 仍指向舊的 `classroom-tools-workflow`。

## Obsidian 第二大腦
- 主要 Obsidian Vault：`/Users/craig/Library/Mobile Documents/com~apple~CloudDocs/CRAIG圖書館`
- Codex 使用、安裝、指令整理、專案進度、踩坑與收工紀錄，統一寫入 `Codex 使用記錄/`。
- 本專案初始化與進度紀錄：`Codex 使用記錄/01-每日工作進度/2026-05-06-Codex功能樹狀圖專案初始化.md`

## 注意事項
- 回應使用繁體中文，涉及中文內容時優先使用台灣常用語氣與用詞。
- 若後續要建立 GitHub repo 或改 remote，必須先確認 repo 名稱、可見性與是否需要 GitHub Pages。

## 開工同步

當使用者說「開工」、「開始工作」、「接續專案」或要求恢復本專案脈絡時，請啟用全域 `startup-sync` 流程，並依序執行：

1. 先讀取本 `AGENTS.md`，確認專案定位、工作邊界、常用指令與安全規則。
2. 若本檔或 Obsidian 規則指定專案駕駛艙、Codex 使用記錄或進度筆記，優先讀取對應 Obsidian 筆記，掌握上次進度、下一步與踩坑。
3. 檢查 `git status --short` 與目前 branch，回報未提交變更，但不要自動 pull、commit 或 push。
4. 回報「目前狀態 / 建議下一步 / 需要使用者確認的事項」，再等待使用者指示。

除非使用者明確要求，開工同步不得建立新 Obsidian vault、改動既有 Obsidian 資料夾結構、覆蓋既有筆記、改寫專案規則或執行具有外部副作用的部署/推送。
