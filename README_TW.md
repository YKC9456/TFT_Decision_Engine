# 聯盟戰棋決策助手 TDE — 台服繁體中文版

呢個係 [Nekodake/TFT_Decision_Engine](https://github.com/Nekodake/TFT_Decision_Engine)
（commit `4a982e1`）嘅本地改版，目標係俾台灣伺服器《聯盟戰棋》（Teamfight Tactics）
玩家開箱即用繁體中文同台服官方譯名。呢個 fork 以 MIT License 開源發布，保留原作者版權同授權聲明。

## 改咗咩

原專案本身已經內置台服繁中支援（`tft_assistant/i18n.py` +
`tft_assistant/assets/zh_TW.json`，譯名來自 Riot Data Dragon 官方 zh_TW 資料，
season 19 / patch 19.2 / Data Dragon 16.24.1），但預設語言係簡體中文。
今次改版做咗：

1. **預設語言改為 zh_TW**（`tft_assistant/i18n.py` 嘅 `get_language()`）。
   第一次開啟就係繁體中文；主視窗右上角仍然有「简体 / 繁體」切換掣，
   切換後會記住（寫入 `data/config/overlay.json` 嘅 `language`）。
   環境變數 `TDE_TW` / `TDE_LANG` 仍然可以覆寫預設。
2. **補上繞過翻譯嘅介面文字**：懸浮窗同快速查詢視窗標題、檔案選擇對話框、
   設定頁分頁名、右鍵選單、增幅裝置清單項目，全部改經 `ui_text()` 轉換。
3. **擴充台服 UI 術語表**（`_UI_TW_TERMS`）：加入常用介面詞
   （選擇、推薦、賽季、遊戲、截圖、陣容、搜尋、辨識等），
   減少只靠 Windows 簡繁轉換時漏網嘅簡體字。

冇改：遊戲邏輯、陣容資料、OCR 辨識邏輯、內部 ID、存檔格式。

### 譯名覆蓋率（對照內置賽季資料包 catalog）

| 類別 | 台服譯名 | 資料包實體 | 缺漏 |
| --- | --- | --- | --- |
| 英雄 champions | 94 | 94 | 0 |
| 裝備 items | 170 | 170 | 0 |
| 特性 traits | 50 | 50 | 0 |
| 增幅裝置 augments | 346 | 346 | 0 |

增幅裝置說明文字（augment_text）另有 346 條。部分名稱台服同國服寫法相同
（例如同字），嗰啲唔係缺漏。

## Windows 運行步驟

需要 Windows 10 / 11（64 位）同 Python 3.10 或以上（建議 3.11–3.13）。

1. 下載呢個 repo（Code → Download ZIP）解壓去任意資料夾（路徑最好唔好有中文，免得個別套件出問題），或者用 git clone。
2. 雙擊 `install.cmd`：會建立 `.venv` 並安裝 `requirements.txt`
   （PySide6、RapidOCR、OpenCV、onnxruntime 等），需要網絡，第一次要等幾分鐘。
3. 雙擊 `start.cmd` 啟動。第一次開啟應該已經係繁體中文介面。
4. 遊戲顯示設定用**無邊框視窗化**（borderless），懸浮窗同畫面擷取先穩定。
5. 入到遊戲後，用主視窗嘅校準工具（設定入面嘅畫面座標校準）對一次辨識框位，
   尤其係你嘅解析度 / DPI 縮放同預設唔同時。

快捷鍵（原版預設）：`F7` 顯示/隱藏建議懸浮窗，`F8` 掃描目前盤面，
可以喺設定入面改。

## 誠實限制（必讀）

- **未喺 Windows / 台服客戶端實測過。** 改版喺 Linux 環境完成，
  只驗證咗預設語言、譯名轉換同程式碼語法；**唔保證入到台服遊戲入面
  OCR 真係辨識到**。原專案嘅 OCR 模板、字體同座標係為國服客戶端調校，
  台服客戶端字體、介面文字長度唔同，辨識率可能下降，要靠校準工具微調，
  甚至可能有啲位置辨識唔到。
- 一般介面文字嘅簡繁轉換喺 Windows 上靠系統 `LCMapStringW`；
  遊戲術語（英雄/裝備/特性/增幅裝置）用官方 zh_TW 譯名表。
  個別字詞仍可能出現簡體或非台服慣用寫法。
- 陣容同數據來自 MetaTFT / TFT Academy 等公開榜單，每日自動更新；
  賽季或版本大改之後，譯名表可能要重跑 `scripts/build_tw.py` 更新。
- **封號風險**：懸浮窗輔助工具屬 Riot 條款灰色地帶。原作者聲稱純本地視覺辨識、
  唔讀記憶體、唔模擬操作，但呢個唔等於 Riot 官方認可。
  用唔用、用邊個帳號用，自己衡量，唔建議用主帳號試。
- 呢個工具唔會自動買牌、D 牌或做任何操作，只係顯示建議。

## 授權同出處

原專案以 MIT License 發布，Copyright (c) 2026 TFT Decision Engine (TDE) Contributors。
完整授權文字見 `LICENSE` 檔案，改版保留原版權同授權聲明。
TDE 係非官方社群工具，唔係 Riot Games 或 Tencent 認可產品；
Teamfight Tactics、League of Legends 同相關資產商標屬 Riot Games, Inc. 所有。
原版說明文件見 `README.md` 同 `USER_GUIDE.md`（簡體中文）。
