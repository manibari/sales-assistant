---
generated: 2026-12-20
total_subsidies: 55
total_archived_subsidies: 49
total_case_studies: 2
total_solutions: 3
---

# Materials Health Report

> Generated: 2026-12-20 09:00 (scheduled run, `com.sk.agent.sales.sales-material-health`)

## ✅ Scheduled automation recovered

上週報告記錄的 OAuth 失效（2026-11-15 起）已恢復：

- 本次健檢由排程自動執行成功（`health-stderr-2026-12-20.log` 為空）
- `gov-subsidy-scraper` 2026-12-14、12-17 兩次執行 stderr 皆為空，INDEX 已於 12-17 重新產生
- 上週待歸檔的 `SBIR-企業跨域研發補助-116年度.md` 已被 scraper 歸檔（封存數 47 → 49）

## Summary

| Check | Status | Issues |
|-------|--------|--------|
| Case study frontmatter | ✅ pass | 0 issues（必填欄位齊全；內文 TODO 佔位另計） |
| Expired subsidies | ✅ pass | 0 to archive |
| Company info staleness | ⚠️ warn | 5 stale files（279 天），4 份仍是 TODO 佔位 |
| INDEX consistency | ✅ pass | 0 mismatches（補助 55/55、案例 2/2、方案 3/3） |
| Orphaned files | ✅ pass | 0 orphans（無死連結） |

## Details

### Case Studies

兩份的必填欄位（client / industry / solution_type / year / outcome）都齊全；`solution_type` 是陣列、`year` 是數字。

內容待補（不算 frontmatter 問題）：

- `chimei-foods_2025.md` — L16 `<!-- TODO: 填入客戶背景描述 -->`
- `example-tech_2025.md` — L16 同上；客戶「範例科技」是範例資料，不是真實案例

### Subsidies

**應歸檔（deadline < 2026-12-20）：** 0 件

**狀態不一致：** 0 件（`programs/` 下 55 件都是 `status: active`）。

**沒有截止日（`deadline: ""`）：** 38 / 55 件，多半是常態受理，無法自動判斷是否過期，只列出供參考。

**60 天內截止（11 件）：**

- 2026-12-20（**今天**）— 服務業AI人才培育
- 2026-12-21 — 116年度創育機構補助計畫
- 2026-12-31 — 115年度航港產業數位轉型成果獎勵方案、企業創新研發布局推動計畫、協助食品業以TAIWAN SELECT共同品牌進軍海外市場、提升產業競爭力研發轉型支持－產業聯盟（115年度）、新創賦能中小企業升級轉型計畫（115年度）、補助中小用戶導入節能服務
- 2027-01-22 — 協助傳統產業技術開發計畫 (CITD) — 116年度
- 2027-01-27 — 服務業創新研發計畫 (SIIR) — 116年度
- 2027-01-29 — 提升商業服務業營運效能強化韌性計畫 — 個案補助-多店升級

**資料品質（scraper 解析問題）：** `INDEX.md` 中「協助食品業以TAIWAN SELECT共同品牌進軍海外市場」的「主辦機關」欄混入了聯絡窗口、電話與「懶人包下載」字樣，應只填「經濟部國際貿易署」。

### Company Info

5 份檔案的最後修改日都是 2026-03-16（279 天，超過 90 天門檻）：

| 檔案 | 狀態 |
|------|------|
| `profile.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `team.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `methodology.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `differentiators.md` | 超過 90 天未更新 + 尚未填入（L3 TODO） |
| `capabilities.md` | 超過 90 天未更新（無 TODO） |

> 這 4 份 TODO 自 2026-03 建立以來從未填寫，`sales-material` 組裝提案時會拿不到公司介紹內容。需人工填寫（正傑科技／詠鋐智能兩家公司的資料）。

### INDEX Mismatches

無。

- `case-studies/INDEX.md` 列出 2/2 份案例
- `solutions/INDEX.md` 列出 3/3 份方案（ai-data ×2、consulting ×1），無死連結
- `subsidies/INDEX.md` 標示 55 件，連結 55 條，與 `programs/*.md` 55 件一一對應，無死連結
