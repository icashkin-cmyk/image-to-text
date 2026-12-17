# 逐字人工校對工作台

這是 Manus 託管模式的候選版前端，用於對照 10 張原始工程照片，逐字檢視五路 OCR 候選，並保存人工修正與證據狀態。

## 啟動預覽

WebDev 目前使用 Session 預覽埠 `5173`，由 `runtime/dev-commands` 管理：

```bash
python3 -m http.server 5173 --bind 127.0.0.1
```

網站入口為 `/`；頁面資料使用 `data/review-data.json`，照片使用 `photos/`，路由宣告使用 `manus-routes.json`。

## 人工校對行為

- 原始 OCR 候選只讀，不會被人工值覆蓋。
- 每個字元可選候選字、手動輸入、標記照片看不清、標記照片未出現或保留待確認。
- 草稿保存在瀏覽器 `localStorage`，可匯出新的 JSON 證據檔。
- 人工資料的 key 包含照片檔名、欄位與字元位置，並保存更新時間、原始投票字及各路候選。

## 治理界線

目前狀態固定為 `CONTENT_GATE_FAIL`／`BLOCKED`；真實字元錯誤率為 `UNKNOWN`。多路 OCR 一致不等於人工真值，人工 Gate 完成前不得正式查驗、正式採用或公開發布。

本專案為候選版，尚未接正式 OCR API、資料庫或正式查驗流程。
