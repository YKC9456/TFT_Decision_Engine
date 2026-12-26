# TFT Decision Engine — 台服繁體中文版 Release 說明

## 呢個版本係咩

[Nekodake/TFT_Decision_Engine](https://github.com/Nekodake/TFT_Decision_Engine) 嘅 fork，預設台服繁體中文，俾台灣伺服器《聯盟戰棋》玩家使用。MIT License，保留原作者版權。

## 改動

- 預設語言 zh_TW，第一次開啟即繁體中文（主視窗仍可切換簡／繁）
- 英雄 94／裝備 170／特性 50／增幅裝置 346，台服官方 zh_TW 譯名零缺漏（Riot Data Dragon，season 19 / patch 19.2）
- 補上懸浮窗、快速查詢、設定、右鍵選單等繞過翻譯嘅介面文字
- 新增 README_TW.md 繁中安裝同校準說明

## 下載同運行（Windows）

暫時未有打包好嘅 exe，請用源碼版：

1. Code → Download ZIP，解壓（路徑避免中文）
2. 雙擊 `install.cmd`（需要 Python 3.10+，建議 3.11–3.13，會自動建 venv 裝依賴）
3. 雙擊 `start.cmd` 啟動
4. 遊戲用無邊框視窗化，入 game 後用設定入面嘅校準工具對一次辨識框

想自己打包 exe：裝 PyInstaller 後跑 `build_release.cmd`，產物喺 `dist/`。

## 已知限制

- 未喺 Windows／台服客戶端實測，OCR 模板為國服調校，台服辨識率要靠校準，唔保證全部位置認到
- 個別介面字詞仍可能漏網簡體
- 懸浮窗輔助屬 Riot 條款灰色地帶，唔係官方認可，有封號風險，唔建議主帳號試
