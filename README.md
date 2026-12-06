# new-workers-app

一支 Claude Code skill：在任何地方說「開一個新 App」，就用 [workers-app-kit](https://github.com/leepoweii/workers-app-kit) 範本（Cloudflare Workers＋D1＋Zod）幫你開好資料夾、裝好套件、跑過檢查，再告訴你怎麼開始做。

## 安裝

在 Claude Code 裡輸入：

```
/plugin marketplace add leepoweii/new-workers-app
/plugin install new-workers-app@new-workers-app
```

或者不用 plugin，直接把 skill 放到使用者層：

```bash
git clone https://github.com/leepoweii/new-workers-app.git
cp -r new-workers-app/skills/new-workers-app ~/.claude/skills/
```

## 使用

跟 Claude 說：

> 開一個新 App，叫 club-signup

它會：

1. 檢查 Node.js 24 以上和 Git
2. 把範本 clone 到 `~/Documents/Github/club-signup`，換成新的 git 歷史
3. 執行 `npm install` 和 `npm run check`
4. 告訴你進資料夾開 Claude，說「我想做一個 ○○ App」，之後由範本內建的 skill 帶你做

## 授權

MIT
