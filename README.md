# my-portfolio

# 個人作品集網站（My Portfolio）

本專案為使用 HTML 與 CSS 建置的個人作品集網頁，並透過 Git 分支管理、Pull Request 合併與衝突解決、A/B 測試以及版本還原（`git revert`）完成完整開發流程。

## 線上預覽（GitHub Pages）
- 網址：`https://yyunien.github.io/my-portfolio/`

## 專案架構
- `index.html`：包含個人簡介（About）、技能展示（Skills）、專案經歷（Projects）與聯絡方式（Contact）。
- `README.md`：專案架構、版本控制流程與 A/B 測試紀錄說明。

## Git 版本控制與協作流程
1. **Feature Branch 與 Pull Request 流程**
   - 針對新功能建立獨立功能分支（如 `feature/skills-tag`、`feature/skills-bars`、`feature/timeline-projects`），完成修改後推送至 GitHub 並開啟 Pull Request，經檢視並解決合併衝突後再併入 `main` 分支。
2. **安全版本還原（`git revert`）**
   - 為保留完整且可追蹤的提交歷史，本專案避免使用會改寫歷史的 `git reset`，而是使用 `git revert` 產生新的還原提交紀錄（Commit `f2cb39a` 還原 `3f9469f`），確保團隊協作與遠端歷史紀錄的一致性。

## 技能展示區 A/B 測試與決策說明
為了找出最適合呈現個人技術能力的版面，本專案在技能區進行了兩個版本的 A/B 測試：
- **版本 A（`feature/skills-bars` — 進度條版）**：以百分比進度條呈現各項技能熟練度。
- **版本 B（`feature/skills-tag` — 標籤雲版，最終採用）**：以響應式標籤雲（Tag Cloud）分類呈現技術關鍵字。

**最終採用標籤雲版的原因：**
1. **響應式排版更佳**：在手機與桌面等不同螢幕寬度下，標籤雲能自動換行排列，整體視覺更清爽、資訊密度更易掃描。
2. **避免主觀量化偏差**：進度條容易讓人對「80% 與 90% 的實際差距」產生疑問；標籤雲能更客觀地展示技術廣度與相關工具組合。


## 技能展示區 A/B 測試與版本管理紀錄
- **A/B 測試決策**：比較「進度條版（`feature/skills-bars`）」與「標籤雲版（`feature/skills-tag`）」後，最終合併採用**標籤雲版**，原因在於響應式換行排版更清爽，且避免用主觀百分比量化技能熟練度。
- **安全版本還原（`git revert`）**：使用 `git revert` 產生新的還原提交紀錄（避免改寫歷史的 `git reset`），完整保留提交與還原軌跡。


---

## 版本控制與實驗紀錄

### 1. 版本回復練習（Git Revert）
我在這次作業中使用 `git revert` 回復某個 commit（例如：`style: change primary color to neon green`），原因是當時嘗試調整網站主色調後，發現與整體背景的對比度不足、影響文字閱讀性，因此決定透過 `git revert` 安全地還原該次樣式變更，同時保留完整的版本修改歷史記錄。

### 2. A/B 版本實驗說明（Skills 區塊設計）
本次針對「技能展示區（Skills）」進行了兩種版面的 A/B 測試，並分別建立 PR：
* **版本 A（`feature/skills-bars` - 進度條版）**：以百分比進度條呈現各技能熟練度。
* **版本 B（`feature/skills-tags` - 標籤雲版）**：以 Flex/Grid 標籤雲搭配 hover 放大動畫呈現技能項目。

**最終決策：採用版本 B（標籤雲版），未合併版本 A。**
* **採用原因**：標籤雲版面在視覺上更為簡潔清爽，在手機版窄螢幕（`< 600px`）下也能自動換行、不會產生水平擠壓，且結合 hover 微互動更能呈現現代網頁的設計感。
* **未採用原因**：進度條版面的「熟練度百分比」缺乏客觀量化標準，且技能數量增加時容易使版面顯得過於冗長。

