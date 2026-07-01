# 科技系統與會員數據 v1.0

*建立：2026-06-15　|　善用創辦人 AI/數據優勢*

## 1. POS 系統
| 系統 | 月費 | 適合 |
|------|------|------|
| iCHEF | 1,950 起 | 想要長期 AI 數據中台（春嬌 AI） |
| **微碧 Weiby** | 方案多元 | **飲料/果昔店最對口（台中起家、外送串接）** |
| Eats365 | 800–1,950 | 多店/自助點餐（含 AI 銷售預測） |
| Ocard/你訂 | 洽詢 | 純外帶 LINE 會員點餐（可替代 POS） |
> 建議：主力微碧或 iCHEF；預算有限主打 LINE → Ocard 線上點 + LINE OA。

## 2. 線上點餐/預點自取（解現打等待）
- **路線 A（起點）**：LINE OA 外掛（Ocard/你訂/快一點/微碧）— 加好友→選配方→填取餐時間→付款，無需 App。費用 LINE OA 1,600/月 + 模組 300–800/月
- 路線 B：POS 後台線上點餐連結（QR）
- 路線 C：自有 App（≥3 店或訂閱制才值得，開發 50 萬起）
- 預點介面選蛋白比例/甜度/加料/排除食材 → 進 CRM 成健康檔案

## 3. 會員/CRM
架構：LINE OA（主）→ Ocard CRM（集點/分級/推播）→ POS（消費同步）→ **顧客健康檔案（目標/飲食限制/偏好）**
- 訂閱制結合目標：「增肌 20 杯/月 2,200」「減脂 1,800」；優先取餐 + 配方鎖定 + 新品試喝
- LINE OA 費：中用量 1,600/月（25,000 則）；500 會員內可控

## 4. AI 個人化（創辦人差異化資產）
- **階段一（即可，不需AI）**：規則式推薦矩陣（目標×限制×偏好 → 配方）
- **階段二（3–6月）**：LLM 推薦引擎（Claude API/GPT），輸入健康目標+消費史+新品 → 個人化推薦文（LINE 推播）
- **階段三（差異化 flagship）**：Garmin/Apple Health 串接（OAuth，開發 15–30 萬）— 同步當日消耗 → 推薦配方（「今日跑步 400kcal，建議補電解質」）。短期可手動填訓練替代
- ⚠️ 合規：果昔屬一般食品，推薦文**不得涉療效**（燃脂/降血糖/排毒禁用），AI 文案須過合規初篩

## 5. 數據驅動營運（OpEx/GMP 移植）
| GMP 邏輯 | 餐飲對應 |
|---------|---------|
| Batch Record | 出杯紀錄×品項×時段 |
| Yield 分析 | 食材耗用 vs 理論用量（算浪費） |
| CAPA | 熱銷缺料 → 調安全庫存 |
- 菜單四象限：高銷高毛利=Stars 主推 / 低銷高毛利=Puzzles 加推 / 高銷低毛利=控成本 / 低銷低毛利=下架
- 工具：POS 報表 + Google Sheets/Looker Studio 自建週報

## 6. 數位成本
- 開業期月費 **約 4,500–5,500**（POS 1,950 + LINE OA 1,600 + 點餐模組 500–1,000 + CRM）
- 一次性：iPad 1.5–2 萬、LINE 認證 4,000/年
- 中期：LLM API 2,000–5,000/月、Garmin 串接 15–30 萬一次
- 補助：經濟部中小署 AI 工具補助 30–50%，上線後可申請

## 優先序
POS（微碧/iCHEF）→ LINE OA + Ocard 線上點（解等待）→ CRM 健康標籤（AI 地基）→ LLM 推薦（自建低成本）→ Garmin 串接（差異化 flagship）

## 來源
[POS比較微碧](https://blog.weiby.tw/catering-ipad-pos-system-501/)、[iCHEF定價](https://www.ichefpos.com/zh-tw/pricing)、[Ocard點餐](https://blog.ocard.co/knowhow/order-ocrad-online-order-system/)、[LINE OA費用](https://blog.cresclab.com/zh-tw/line-oa-price-2023)、[Garmin Health](https://www.garmin.com.tw/news/newscenter/news-2025-oct-garmin-health-summit/)
