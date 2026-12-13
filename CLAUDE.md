# CLAUDE.md

NSD（Numerical Software Development，NYCU 2026 春）課程作業，自學。GitHub 帳號是 shigon255，這個 repo 是 `yungyuc/nsdhw_26sp` 的 fork。

本檔在工作目錄裡保持 untracked（列在 `.git/info/exclude`），不要 commit 到作業分支或 master。備份與跨機器同步放在 fork 的獨立 orphan 分支 `claude-config`（只含本檔）：
- 取得：`git show origin/claude-config:CLAUDE.md > CLAUDE.md`
- 修改後同步（不用切分支）：`blob=$(git hash-object -w CLAUDE.md); tree=$(printf '100644 blob %s\tCLAUDE.md\n' "$blob" | git mktree); c=$(git commit-tree "$tree" -p origin/claude-config -m "Update CLAUDE.md"); git push origin "$c":refs/heads/claude-config`（push 前先問我）

## Remote 與分支
- `origin` = `shigon255/nsdhw_26sp`（我的 fork）；`upstream` = `yungyuc/nsdhw_26sp`（老師的 repo，只能讀）
- 作業分支：從 `hw#` 開出 `shigon255-hw#`（名稱裡要有 hw#，CI 才會觸發）
- 作業放在 `hw#/shigon255/`

## 規則
- 只修改 `hw#/shigon255/`；不要動 `validate.sh`、`validate.py`、`.github/` 和其他人的資料夾
- 完成的標準：在 `hw#/shigon255/` 裡執行 `../validate.sh`（或 `validate.py`）並通過
- PR 只能開在自己的 fork：`gh pr create --repo shigon255/nsdhw_26sp --base hw#`，**絕對不要開到 yungyuc/nsdhw_26sp**
- push 和開 PR 之前先問我

## 協作方式
1. 先讀 `hw#/README.rst`，用簡短的中文說明作業要求和評分標準
2. 由我來想怎麼拆階段、怎麼解；Claude 不要主動提議階段或解法（那等於提示），只跟我討論：回答我的問題、對我的想法給回饋。說明作業要求時也只講題目和評分，不要推導解法
3. 一次只做一個階段；語法細節由 Claude 寫，但階段結束時，我要能用自己的話說明做了什麼，我說懂了才往下；每個階段一個 commit
4. 完成後開 PR，Claude 在 PR 上逐行 review（`gh pr review` 或留言）；我修改後自己 merge
- 用中文講，術語保留英文。我熟 C、懂基本 C++ 但很久沒寫，遇到 C++ 語法時給簡短的複習就好
- 原文沒提但重要又常用的做法，可以主動補充，並標明「補充」

## 學習背景
- 課程筆記：`/home/shigon/Obsidian/02 Project/NSD 數值軟體開發/`（唯讀，不要修改；要記筆記時，請我回 vault 的 session 處理）
- 原文快照：`/home/shigon/Obsidian/06 Source/NSD 數值軟體開發 26sp/`
- 遇到課程概念時，先查筆記；我已經學過的內容，簡短複習就好
