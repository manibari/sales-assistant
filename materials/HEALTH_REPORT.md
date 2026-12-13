---
generated: 2026-12-13
total_subsidies: 54
total_archived_subsidies: 47
total_case_studies: 2
total_solutions: 3
---

# Materials Health Report

> Generated: 2026-12-13 (via /sales-material-health)

## ⚠️ Scheduled automation has been down since 2026-11-15

上次成功的健檢是 2026-11-08。之後所有 headless 排程都在啟動時失敗，錯誤訊息相同：
`Failed to authenticate: OAuth session expired and could not be refreshed`。

| 排程 | 失敗次數 | 失敗日期 |
|------|---------|----------|
| `sales-material-health`（週日） | 4 | 11-15, 11-22, 11-29, 12-06 |
| `gov-subsidy-scraper`（週一／四） | 8 | 11-16, 11-19, 11-23, 11-26, 11-30, 12-03, 12-07, 12-10 |

影響：補助資料停在 2026-11-12，已經 31 天沒更新。這段期間的新公告、截止日延長都沒有被抓進來。
本報告是手動執行產生的，不代表排程已經恢復。

**修法：** 在排程用的帳號重新登入 Claude Code（互動模式跑一次 `claude` → `/login`），然後手動觸發一次 scraper 確認恢復。

## Summary

| Check | Status | Issues |
|-------|--------|--------|
| Case study frontmatter | ✅ pass | 0 issues（必填欄位齊全；內文 TODO 佔位另計） |
| Expired subsidies | ⚠️ warn | 1 to archive |
| Company info staleness | ⚠️ warn | 5 stale files（272 天），4 份仍是 TODO 佔位 |
| INDEX consistency | ✅ pass | 0 mismatches（補助 54/54、案例 2/2、方案 3/3） |
| Orphaned files | ✅ pass | 0 orphans（無死連結） |

## Details

### Case Studies

兩份的必填欄位（client / industry / solution_type / year / outcome）都齊全；`solution_type` 是陣列、`year` 是數字。

內容待補（不算 frontmatter 問題）：

- `chimei-foods_2025.md` — L16 `<!-- TODO: 填入客戶背景描述 -->`
- `example-tech_2025.md` — L16 同上；客戶「範例科技」是範例資料，不是真實案例

### Subsidies

**應歸檔（deadline < 2026-12-13）：** 1 件

| 檔案 | 截止日 |
|------|--------|
| `SBIR-企業跨域研發補助-116年度.md` | 2026-12-07（115/12/7 17:30 止） |

> 因為 scraper 停了，無法確認這件有沒有延長收件。修好 scraper 後，下一次執行會處理歸檔。

**狀態不一致：** 0 件（`programs/` 下 54 件都是 `status: active`）。

**沒有截止日（`deadline: ""`）：** 38 / 54 件，多半是常態受理，無法自動判斷是否過期，只列出供參考。

**60 天內截止：**

- 2026-12-20 — 服務業AI人才培育
- 2026-12-21 — 創育機構補助計畫（116年度）
- 2026-12-31 — 企業創新研發布局推動計畫、TAIWAN SELECT 食品品牌進軍海外、研發轉型支持計畫個案補助（115年度）、新創賦能中小企業升級轉型（115年度）、航港產業數位轉型成果獎勵方案（115年度）、補助中小用戶導入節能服務
- 2027-01-29 — 強化韌性計畫－多店升級

### Company Info

5 份檔案的最後修改日都是 2026-03-16（272 天，超過 90 天門檻）：

| 檔案 | 狀態 |
|------|------|
| `profile.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `team.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `methodology.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `differentiators.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `capabilities.md` | 超過 90 天未更新（無 TODO） |

> 這個問題已連續好幾週出現。所有提案都以公司基本資料為底，建議先補 profile 和 team（要分別寫正傑科技和詠鋐智能兩個身分）。

### INDEX Mismatches

- `case-studies/INDEX.md`：4 個連結指向 2 個檔案，目錄裡也是 2 件 ✅
- `solutions/INDEX.md`：列了 3 件，子目錄裡也是 3 件 ✅（沒有 `saas/` 目錄，INDEX 的 SaaS 區塊是「待新增」佔位）
- `subsidies/INDEX.md`：寫的是 54 件，有 54 個連結，`programs/*.md` 也是 54 件 ✅。`by-industry/*.md` 沒有死連結
  - 注意：INDEX 是 2026-11-12 產生的，⚠️ 標記裡還算著已過期的 SBIR 跨域研發；等 scraper 恢復後會重新產生

### Orphaned Files

無。每份案例和方案檔都有被 INDEX 引用，INDEX 裡也沒有指向不存在檔案的連結。
