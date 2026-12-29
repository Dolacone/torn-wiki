# Torn Wiki — Log

Append-only chronological record of all Ingest operations.

---

## [2026-06-27] migration | llm-wiki schema bootstrap

- Migrated AGENTS.md to llm-wiki three-layer schema (sources/wiki/schema).
- Added Ingest, Query, Lint workflow definitions.
- Created index.md cataloging 60 existing wiki pages across 15 directories.
- Created log.md as the append-only operation record.
- sources/ directory established for future raw source ingestion.

## [2026-06-28] ingest | 防具特效與屬性公式折算

- 讀取並整合了 Wiki 上的防具特殊加成 (Advanced Armor Bonuses) 與最低屬性數值。
- 驗證了防禦減傷與敏捷命中公式，並將其轉化為等效 EHP 傷害折算因子。
- 更新了 [[combat-mechanics]] 的 End Game (25% 暴擊) 傷害修正分析表，並附上詳細的算式與參數以利重現。

## [2026-07-08] ingest | Ignorance Is Bliss Guide

- 導入關於稀有書籍 Ignorance Is Bliss 使用策略的論壇指南。
- 新增專屬 Wiki 頁面 [[ignorance-is-bliss]]，詳細解析 Happy 提升與訓練策略。
- 更新 [[books-catalog]] 與 [[happy-jumping]] 中的交叉連結。

## [2026-07-11] edit | 戰鬥公式與防具特效修正

- 修正 [[combat-formulas]] 中的防禦減傷公式，細分屬性優勢與劣勢段的分段係數（14倍與32倍）。
- 檢驗並指出原有簡化命中率對數公式在中低倍數區間的低估誤差，補充更精準的中低倍數對數擬合與 Logistic 理論模型。
- 更新 [[combat-mechanics]]，基於對稱插值重新計算 Vanguard 套裝敏捷被動提升後的命中率與防護等效係數（從 0.9560 修正為 0.7255）。

## [2026-08-28] ingest | 淘汰賽活動指南 (Elimination Event Guide)

- 新增 [[elimination]]，彙整 Elimination 全服淘汰賽之核心機制、報名門檻、新手生存策略與商業機會。
- 更新 [[index]]，在 events 分類新增 elimination 導覽索引。

## [2026-09-24] ingest | Trick or Treat (wiki + Neat Trick or Treat Guide)

- 新增 [[trick-or-treat]] TLDR 指南：籃子取得、Treat 掉落、籃子等級、單一升級順序、Energy 準備與便宜 Scary 裝備。
- 升級順序以論壇作者順序為基礎，Mortal Coil 改為到 Horrifying 後立即購買。
- 開賣時間 12 TCT、每 5 分鐘補貨、升級給的 Treats 算入籃子升級，依使用者確認採用。

## [2026-09-24] edit | Cruise Line 10* travel capacity

- 修正 [[traveling]] 的 Cruise Line Agency 10星加成為 +3，與 [[income-trading]] 及 wiki.torn.com Cruise Line 頁面一致。

## [2026-09-27] ingest | Forum HTML formatting (Noteasy_na train ad + editor test)

- 新增 [[forum-html-formatting]]：`{}` Source Code 輸入方式、已驗證 CSS 屬性、配色、元件片段與 Train 廣告範本。
- 已驗證範圍為 Edit 模式預覽，正式送出後的渲染未驗證。

## [2026-09-29] ingest | Racing

- 新增 [[racing]]：賽事類型、Racing Points、Class 門檻與各 Class 車輛升級路線。
- 以論壇指南補全 Class C 的 Uprated Springs & Dampers (Hard) 名稱。
- 在 [[traveling]] 補上報名 Racing 後的飛行限制。

## [2026-09-29] ingest | Torn API docs

- 新增 [[torn-api]]：官方文件、v1/v2 認證方式、Access Level、額度與 cache 入口。
- 保存官方 API 說明與 OpenAPI spec 的節錄。

## [2026-10-06] ingest | Trick or Treat user notes

- 在 [[trick-or-treat]] 新增世界 Boss (M'aol) 一節：獎勵、階段一小 Boss 地區與 Relic、階段二 Boss 武器。
- 懶人包補上 Boss 優先、打弱目標、約第三年獲利、滿級後回報 2m-4m / 25e。
- 準備 Energy 補上 Energy Drink 只吃到 15e、Revitalize RW 滿級後才考慮且需 11% 以上。
- 新增賺錢機會一節：活動前賣出 Energy Drink、Candy、Business Class Ticket，活動後低價買入。
- 補上 faction 付錢請人顧 chain、Scary Clothing wiki 連結。

## [2026-10-15] ingest | Employee effectiveness (self-derived)

- 新增 [[employee-effectiveness]]：total 組成、working stats 公式、BUS2110 1.2 倍、每項各自 floor。
- 記錄 management 資料點與 4 條候選公式，working stats 40-70 區間待補資料。
- 在 [[overview]] 的 merits 問答連到新頁。

## [2026-10-17] ingest | Oil Rig specials and profit estimate (self-derived)

- 在 [[income-trading]] 的 Oil Rig 補上 1★-10★ special 表與每日 JP = 星級。
- 新增 10★ 收益試算：Fat Cat 扣 $1b 機會成本後 $1.635m/day，Oil Mogul $0.903m/day，淨合計 $2.538m/day。
- 補上 $2b 本金、5★ 公司、Embargo 出售的比較，以及來源連結。

## [2026-11-03] ingest | Torn Wiki Books list

- [[books-catalog]] 改為收錄 Torn Wiki 全部 44 本書（ID 744-787），每本加上 ID 與 Mission Credits 價格區間。
- 新增分類：讀完結算功能類、消耗品增益類、自然恢復增益類、公司與工作類；戰鬥類補上 4 本被動 +100% 書籍。
- 書名改為官方名稱：Gym Grunting - Shouting To Success、Self Defense In The Workplace、Speed 3 - The Rejected Script、The Hamburglar's Guide To Crime、Medical Degree Schmedical Degree。
- [[employee-effectiveness]] 的 total 組成表補上 book 欄位：Brown-nosing The Boss 期間 +50，持續 31 天。
- [[employee-effectiveness]] 的 management 段落改為不只跟 working_stats 有關：同 working_stats 對應不同值，book 計入 x（1 筆資料）。

## [2026-11-05] ingest | Torn Wiki World Diabetes Day

- 新增 [[world-diabetes-day]]：2026-11-13 自選 10:00-16:00 TCT 開始，持續 48 小時，Candy 提供 3x Happy。
- [[world-diabetes-day]] 加入 3 跳排程 (7 Xanax、3 Ecstasy、4 次 Refill)。
- 新增 [[gym-formula]]：Vladar 試算表的 gym 公式、50M 以上 stat 調整式與各 stat 常數。
- 依 [[gym-formula]] 修正 [[happy-jumping]] 的 Happy 翻倍收益與 [[training-strategy]] 的 50M 說明。
- 修正 [[happy-jumping]] 的「指數成長」用詞、[[training-strategy]] 的 gym dots 單位、[[ignorance-is-bliss]] 的 Refill 花費 (30 Points)、[[happy-mechanics]] 的 Candy 超過上限說明。

## [2026-12-13] ingest | Training ratio 1M Energy simulation (self-derived)

- [[training-ratios]] 新增 1,000,000 Energy 試算：起點 BSS 10000，比較 STR+SPD 1:1、Defense Whore (3:4:3:0)、Hank's、Baldr's 的 BS 與 BSS。
- 結果：BS 排名 STR+SPD 1:1 > Defense Whore > Hank's > Baldr's，BSS 排名相反。
- 試算中 Hank's 的 BS 比 Baldr's 高 1.5%，與同頁 Hank's Ratio 段落的約 5-7% 不一致。
- [[training-ratios]] 參考資料補上 Torn Wiki Gym 頁 (專項健身房的 25% 條件)。

## [2026-12-13] ingest | Forum CT Ultimate Snow Globe Guide(s)

- 新增 [[christmas-town]]：17 張 Snow Globe 故事地圖的地圖連結、地圖作者與攻略連結，2026-12-12 確認都能進入。
- 記錄原文缺漏：Holiday Terror 與 Legend of Torn 影片教學的連結失效，Christmas Town (Amonette) 與 Legend of Torn 共用同一個 mapID。
- [[se-cap-analysis]] 的 Christmas Town 改為 [[christmas-town]] 連結。

## [2026-12-13] ingest | Notion Christmas Town (12/19-12/31)

- [[christmas-town]] 改用 Notion 頁的結構：活動 A 撿垃圾、活動 B Christmas Town (Ornaments、每日任務、跑地圖撿東西、散步建議地點、活動兌換)。
- 論壇整理的 17 張故事地圖表移到 Ornaments 底下的「故事地圖與攻略」。
- 新增每日任務路線 (small map)、寶箱地圖座標 517,40、數字寶箱規則、4 間兌換商店建議。

## [2026-12-29] ingest | User notes Christmas Town

- [[christmas-town]] 新增賺錢機會一節：活動期間收購 Energy Drink，隔年 Caffeine Con (10/14 至 10/16) 之前賣掉。
