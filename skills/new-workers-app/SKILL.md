---
name: new-workers-app
description: 用 workers-app-kit 範本（Cloudflare Workers＋D1＋Zod）開一個新的網頁 App 資料夾：clone、換成自己的 git 歷史、npm install、建 .dev.vars、跑 npm run check 確認能動，最後交代怎麼進資料夾開始做。觸發：「開一個新 App」「用 workers-app-kit 開新專案」「new workers app」「我想做一個 ○○ App（但目前不在 kit 資料夾裡）」。已經在 kit 資料夾裡（有 src/kit.ts 和 docs/model.json）就不用這支，直接照該資料夾的 AGENTS.md 做。
---

# new-workers-app

範本正本：https://github.com/leepoweii/workers-app-kit （公開）。做 App 的流程（app-idea → mock-pages → build-app → deploy）由範本自己的專案 skill 負責，這支只負責把資料夾開好。

## 步驟

1. **定名稱與位置**：從使用者的話取一個英文小寫加連字號的名稱（例：`club-signup`），沒給就問一句。預設位置 `~/Documents/Github/<名稱>`；目標已存在就停下來問，不要覆蓋。
2. **檢查環境**：`node -v` 要 24 以上、有 `git`。不符合就停，告訴使用者要裝什麼。
3. **開資料夾**（範本的 git 歷史不帶走，新 App 從自己的第一個 commit 開始）：
   ```bash
   git clone --depth 1 https://github.com/leepoweii/workers-app-kit.git "$DIR"
   rm -rf "$DIR/.git"
   git -C "$DIR" init -q -b main
   cp "$DIR/.dev.vars.example" "$DIR/.dev.vars"
   ```
4. **安裝並驗證**：`cd "$DIR" && npm install && npm run check`。check 不過就把錯誤原文給使用者，不要自己改範本。
5. **交代下一步**（用白話）：
   - 進資料夾開 Claude：`cd <路徑> && claude`（桌面版就在 Code 分頁打開這個資料夾）
   - 跟它說「我想做一個 ○○ App」，範本內建的 skill 會接手
   - `.dev.vars` 裡的 `ADMIN_PASSWORD` 預設是 `change-me`，正式上線前要改

## 注意

- 不要在目前的對話裡直接開始做 App：範本的專案 skill 和 AGENTS.md 只在那個資料夾開的 Claude 才會載入。
- 不要 commit、不要建 GitHub repo；那是範本 `save-progress` skill 的事。
