# 拼磚塊專案開發與部署規範

## 分支與網址

- `main` 是正式分支，沿用 Cloudflare Pages 的正式部署與網址 `https://block-dqt.pages.dev/`。既有 GitHub Pages 網址 `https://ivan-1999code.github.io/block/` 同樣由 `main` 部署。
- `staging` 是長期保留的測試分支，從正式分支建立。推送 `staging` 後，由同一個 Cloudflare Pages 專案自動建立 Preview 部署。固定的 Branch Alias 是 `https://staging.block-dqt.pages.dev/`。
- 合併正式上線 PR 後必須保留 `staging`，也不得勾選刪除來源分支或使用 `gh pr merge --delete-branch`。

## 日常開發

1. 新功能、介面調整和 Bug 修正預設在 `staging` 進行。開始前確認工作分支與工作區狀態。
2. 依改動範圍執行測試。修改 JavaScript 時先用 `node --check` 檢查改動的檔案。修改遊戲或發音功能時，實際開啟受影響頁面並操作相關流程。
3. 測試通過後提交至 `staging`。每次 push 前先 `git fetch origin`，比對本機與對應的遠端分支，例如檢查 `git status --short --branch` 和 `git log HEAD..origin/staging`。若遠端有本機未包含的提交或差異，先停下來向 Ivan 列出變更並確認整合方式，不得直接 push 或 force push。首次建立 `staging` 時，須先確認遠端沒有同名分支，並比對 `origin/main`。
4. 推送至 `staging` 後，核對 Cloudflare Preview 部署成功且對應此次提交。把固定測試網址交給 Ivan，用手機和平板驗收。回報 push 結果時註明是否已確認遠端無額外改動。

## 正式上線

- 必須等 Ivan 確認測試完成，並明確要求正式上線，才能建立並合併由 `staging` 指向 `main` 的 PR。若待上線內容與已驗收版本有差異，先向 Ivan 確認。
- `main` 的變更一律經 PR 合併。`staging` 上線時使用 GitHub 的 **Create a merge commit**，以保留兩個長期分支的共同提交歷史。禁止直接 push 到 `main` 或擅自部署正式環境。
- 合併後驗證 Cloudflare 的正式部署與正式網址，並確認遠端 `staging` 仍存在。

## 資料與金鑰

- 目前網站是靜態前端。最高分、星等與發音偏好以瀏覽器的 `localStorage` 儲存，按網站來源隔離。
- 未來若加入 Supabase、API 或其他後端服務，應在啟用測試部署前分離正式與測試的專案、資料庫、端點和憑證。Cloudflare 的 Preview 環境只連接測試資源，且不得用正式資料測試寫入或刪除功能。
- 敏感金鑰應保存在對應環境的伺服器端密鑰管理功能，不得寫入前端程式碼、瀏覽器可取得的資源或 GitHub 儲存庫。
