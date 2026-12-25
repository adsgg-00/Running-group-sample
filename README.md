# R - 跑者智慧助理（Running Training Dashboard）

一個串接 **Garmin 穿戴裝置資料**與**大型語言模型（LLM）**的全端跑步訓練儀表板。
系統自動同步跑步活動與每日恢復數據，呈現訓練負荷與身體狀態，並由 AI 教練產生每日建議與個人化課表，再把課表**同步回 Garmin 手錶**。

> 本專案目前實際用於田徑隊訓練。

<!-- 建議在這裡放 1～2 張儀表板截圖，例如：
![儀表板總覽](image/screenshot-dashboard.png)
-->

---

## 功能

| 功能 | 說明 |
| --- | --- |
| **Garmin 資料同步** | 透過 intervals.icu API 同步跑步活動與每日恢復數據（靜息心率、睡眠等）；第一次同步抓取過去一年資料，之後抓最近 30 天 |
| **訓練總覽** | 本週訓練、近 7 天跑量、訓練負荷、體能與疲勞狀態 |
| **活動紀錄** | 活動列表與單筆詳細資料；支援手動新增與 Garmin CSV 匯入 |
| **每圈與間歇分析** | 讀取手錶原始 FIT 檔的計圈，自動辨識間歇，列出每趟配速、心率、步頻與休息 |
| **複製給 Claude** | 將當天訓練、近況與課表整理成文字，貼到 Claude 討論 |
| **貼上 Claude 課表** | 把和 Claude 討論好的課表貼回網站，檢查、預覽後套用，再傳到手錶 |
| **每日感受紀錄** | 記錄當天主觀狀態，作為 AI 判斷依據 |
| **AI 每日教練** | 綜合近期訓練、恢復數據與主觀感受，產生今日訓練建議 |
| **AI 課表生成** | 依近 4 週跑量與恢復狀況，產生個人化訓練課表 |
| **我的課表** | 手動輸入或保存 AI 課表 |
| **傳到手錶** | 將課表同步到 intervals.icu 與 Garmin 手錶 |

## 系統架構

```
Garmin 手錶 → Garmin Connect → intervals.icu ⇄ Flask 後端（app.py）⇄ 儀表板網頁
                                                      │        ▲
                                                      ▼        │
                                                SQLite 資料庫   │
                                                      │        │
                                                      └─→ Groq LLM（教練建議、課表）
```

- **前端**：HTML／CSS／JavaScript（`index.html`、`challenge.html`）
- **後端**：Python Flask，提供網頁與 RESTful API
- **資料庫**：SQLite（`running.db`，啟動時自動建立）
- **外部服務**：intervals.icu API（Garmin 資料讀取與課表回寫）、Groq API（大型語言模型）

### 設計重點

- **金鑰集中由後端管理**：所有 API 金鑰存放於 `.env`，前端不接觸任何金鑰；`.env` 已列入 `.gitignore`。
- **LLM 備援機制**：指定模型被下架時，自動改用備用模型。
- **雙向串接**：不只讀取 Garmin 資料，也能將 AI 課表寫回手錶，完成「資料讀取 → AI 分析 → 回寫裝置」的自動化流程。

## 使用技術

`Python` `Flask` `SQLite` `RESTful API` `JavaScript` `HTML/CSS` `intervals.icu API` `Groq API (LLM)` `Git`

## 主要 API

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| POST | `/api/sync` | 從 intervals.icu 同步活動與恢復數據 |
| POST | `/api/import/garmin-csv` | 匯入 Garmin CSV |
| GET／POST | `/api/workouts` | 取得／新增活動紀錄 |
| GET | `/api/workouts/<id>/detail` | 單筆活動詳細資料與每圈資料 |
| GET | `/api/claude/context?date=` | 給 Claude 的訓練摘要文字 |
| GET | `/api/stats` | 訓練統計與身體狀態 |
| POST | `/api/checkin` | 儲存每日感受 |
| POST | `/api/coach/today` | AI 每日教練建議 |
| POST | `/api/generate-plan` | AI 產生訓練課表 |
| GET／POST | `/api/plan`、`/api/plan/workouts` | 查詢／新增課表 |
| POST | `/api/plan/parse` | 檢查貼上的課表並回傳預覽（不儲存） |
| POST | `/api/plan/sync` | 將課表同步到手錶 |
| GET | `/api/health` | 系統狀態檢查 |

## 安裝與執行

需要 Python 3。

```bash
# 1. 建立虛擬環境並安裝套件
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. 建立設定檔，填入自己的金鑰
Copy-Item env.example .env

# 3. 啟動後端（看到 Running on http://127.0.0.1:5000 即成功）
.\venv\Scripts\python.exe app.py
```

接著用瀏覽器開啟 `http://127.0.0.1:5000`（不要直接雙擊 HTML 檔），按「前往儀表板」，再到「活動紀錄」按「同步 Garmin」。

### `.env` 設定

| 項目 | 說明 |
| --- | --- |
| `GROQ_API_KEY` | 必填，AI 教練與課表使用，到 Groq 申請 |
| `INTERVALS_API_KEY` | 必填，intervals.icu → Settings → Developer Settings 產生 |
| `INTERVALS_ATHLETE_ID` | 填 `0` 代表金鑰本人 |
| `GROQ_MODEL` | 選填，預設 `openai/gpt-oss-120b` |

> intervals.icu 請**直接連接 Garmin**；透過 Strava 匯入的活動受 Strava 條款限制，無法被讀取。

更完整的操作說明請見 [`使用指南.txt`](使用指南.txt)。

## 目前限制與未來規劃

- 後端在本機執行，目前只能在執行後端的電腦上使用；未來規劃部署到雲端，讓手機也能使用。
- 目前為單一跑者使用；未來規劃支援多位隊員與教練檢視。

## 作者

**商逢育**｜國立中央大學 資訊管理學系
