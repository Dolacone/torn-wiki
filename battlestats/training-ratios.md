# 訓練比例指南 (Training Ratios Analysis)

本指南介紹如何透過特定屬性比例來最大化專項健身房 (Specialized Gyms) 的效益。屬性分配的數學基礎見 [[battlestats/combat-formulas]]，長期策略規劃見 [[battlestats/training-strategy]]。

## 健身房加成基礎 (Gym Gain Basics)

- George's Gym：非專項健身房中最強者。每次訓練消耗 10 Energy (e)，加成為 7.3 dots。
- Specialized Gyms：加成更高，分別為 25e (7.5 dots) 與 50e (8.0 dots)。
- 比例訓練的核心目標：盡可能讓更多屬性在 7.5 或 8.0 dots 的專項健身房內訓練，而非留在 7.3 dots 的 George's。

## 三專項模式 (Hank's Ratio)

此比例允許你使用兩個專項健身房來訓練「三項」屬性，第四項屬性則留在 George's Gym。

### 比例構成 (Ratio Composition)
- Strength：約 27.78%
- Defense：約 34.72% (最高點)
- Speed：約 27.78%
- Dexterity：約 9.72% (最低點)

### 健身房配置 (Gym Configuration)
- Defense：Mr. Isoyamas (50e)
- Strength & Speed：Frontline Fitness (25e)
- Dexterity：George's (10e)

### 特點與評價 (Pros, Cons & Evaluation)
- 優點：長期總屬性略高。起點 BSS 10000、Happy 5000 時，1,000,000 Energy 後比 Baldr's 高 1.5%，3,000,000 Energy 後高 3.5%。
    - 差距隨 Energy 量變動：100,000 Energy 後高 5.1%，300,000 Energy 後低 0.7%。
- 缺點：極度不平衡。其中一項防禦屬性 (Defense 或 Dex) 必須保持在總額 10% 以下，成為防守上的巨大漏洞。
- 限制：若某一屬性過高，將會失去 25e 健身房的進入權限。

## 雙專項模式 (Baldr's Ratio)

此比例使用兩個專項健身房訓練「兩項」屬性，另外兩項屬性在 George's Gym 訓練。

### 比例構成 (Ratio Composition)
- Strength：約 30.86% (最高點)
- Speed：約 24.69% (次高點)
- Defense：約 22.22%
- Dexterity：約 22.22%

### 健身房配置 (Gym Configuration)
- Strength：Gym 3,000 (50e)
- Speed：Frontline Fitness (25e)
- Defense & Dexterity：George's (10e)

### 特點與評價 (Pros, Cons & Evaluation)
- 優點：更均衡的屬性配置。最低屬性仍能維持在 22% 左右，沒有明顯致命傷。
- 缺點：長期總增益略低於 Hank's Ratio。
- 推薦：對於大多數非專業數據玩家，這是最理想的通用流派。

## 配置建議表 (Configuration Table)

| 高點屬性 | 健身房 (50e) | 次要/平衡屬性 | 健身房 (25e) | 其餘屬性訓練地 |
| --- | --- | --- | --- | --- |
| Strength (Baldr) | Gym 3,000 | Speed | Frontline Fitness | George's |
| Speed (Baldr) | Total Rebound | Strength | Frontline Fitness | George's |
| Defense (Baldr/Hank) | Mr. Isoyamas | Dexterity/Others | Balboas/Frontline | George's |
| Dexterity (Baldr/Hank) | Elites | Defense/Others | Balboas/Frontline | George's |

## 1,000,000 Energy 試算 (2026-12-13)

試算前提：四種流派起點 BSS 都是 10000，各自照比例訓練 1,000,000 Energy。BSS 定義見 [[combat-formulas]]，訓練公式見 [[gym-formula]]。

### 起點 (BSS 10000)

| 流派 | 比例 (STR:DEF:SPD:DEX) | STR | DEF | SPD | DEX | BS |
| --- | --- | --- | --- | --- | --- | --- |
| STR+SPD 1:1 | 1:0:1:0 | 25.00m | 0 | 25.00m | 0 | 50.00m |
| Defense Whore | 3:4:3:0 | 10.05m | 13.40m | 10.05m | 0 | 33.49m |
| Hank's | 27.78:34.72:27.78:9.72 | 7.27m | 9.08m | 7.27m | 2.54m | 26.16m |
| Baldr's | 30.86:22.22:24.69:22.22 | 7.75m | 5.58m | 6.20m | 5.58m | 25.12m |

- BS = (BSS / Σ sqrt(p_i))²，p_i 是各 stat 佔 BS 的比例。

### 訓練 1,000,000 Energy 後

| 流派 | STR | DEF | SPD | DEX | BS | BSS |
| --- | --- | --- | --- | --- | --- | --- |
| STR+SPD 1:1 | 1.326b | 0 | 1.326b | 0 | 2.651b | 72,818 |
| Defense Whore | 0.740b | 0.987b | 0.740b | 0 | 2.467b | 85,831 |
| Hank's | 0.620b | 0.775b | 0.620b | 0.217b | 2.233b | 92,385 |
| Baldr's | 0.679b | 0.489b | 0.543b | 0.489b | 2.199b | 93,568 |

- BS 排名：STR+SPD 1:1 > Defense Whore > Hank's > Baldr's。
- BSS 排名與 BS 相反。
- STR+SPD 1:1 對 Baldr's 的 BS 倍數從起點 1.99 倍縮到 1.21 倍。
  - stat 超過 50M 後 S_adj 增加很慢：1.3b 代入得 65.6m，500m 代入得 55.9m。
  - 每次訓練的增加量主要由 gym dots 決定，起點 BS 的差距被攤平。
- Hank's 的 BS 比 Baldr's 高 1.5%。
- Happy 改為 99,999 時排名不變，各流派 BS 多 22-24%。

### 試算假設

- Happy 固定 5000，Mult = 1。
- 隨機項取 B，不計 C 的範圍。
- 每一 train 給離目標比例最遠的 stat。
- 各流派全程維持健身房使用權：

| 流派 | STR | DEF | SPD | DEX |
| --- | --- | --- | --- | --- |
| STR+SPD 1:1 | Frontline Fitness | - | Frontline Fitness | - |
| Defense Whore | Frontline Fitness | Mr. Isoyamas | Frontline Fitness | - |
| Hank's | Frontline Fitness | Mr. Isoyamas | Frontline Fitness | George's |
| Baldr's | Gym 3,000 | George's | Frontline Fitness | George's |

- Gym dots：George's 7.3、Frontline Fitness 7.5、Gym 3,000 與 Mr. Isoyamas 8.0。
- STR+SPD 1:1 不符合 Gym 3,000 與 Total Rebound 的條件：該 stat 需比第二高的 stat 高 25%。

## 總結與考量 (Summary & Considerations)

- 戰鬥力 vs 總額：Hank's Ratio 追求最高的屬性總額，但在戰鬥中由於一項屬性極低，面對同等級對手時常處於劣勢。
- 未來發展：使用 SE (Stat Enhancers) 會隨屬性飆升而迅速導致原本的 25e 專項健身房失效，僅剩該屬性的 50e 健身房可用。SE 效益臨界點分析見 [[battlestats/se-cap-analysis]]。
- 推薦路徑：
  - 如果你是計畫性的數據型玩家且致力於極大化增益：Hank's Ratio。
  - 如果你希望在變強的同時保持穩定的戰鬥表現：Baldr's Ratio。

## 參考資料 (References)

- [Hank's Ratio / Baldr's Ratio Guide by Baldr](https://www.torn.com/forums.php#/p=threads&f=61&t=16132234&b=0&a=0)
- [Torn Wiki Gym](https://wiki.torn.com/wiki/Gym)
