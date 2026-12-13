# QR 錯誤更正實驗室：Reed–Solomon 損壞復原（qr-error-correction）

互動式教學網站：以真實 GF(256) Reed–Solomon 編碼／解碼示範 QR code 為何能容忍損壞。單一 `index.html`、無任何外部相依，全部在本機運算。

## 功能
- 輸入短訊息（支援中文 UTF-8），以 L/M/Q/H 四種錯誤更正等級編碼（固定 n=40 bytes，nsym=6/12/20/24），附等級比較表（真實 QR 約略容忍百分比、本模型可修錯誤／抹除數）
- 25×25 QR-like 模組網格（簡化教學版面，明確標示非可掃描 QR）：筆刷抹除／翻轉／修復模組（1×1–5×5），或隨機損壞百分比
- 即時解碼：校驗子顯示、e／s 統計與 2e+s ≤ nsym 容量量表、復原成功／解碼失敗／誤校正三種結果誠實區分
- 碼字 hex 表（資料 vs ECC、抹除／錯誤／已修正著色）、生成多項式係數、GF(256) 與解碼步驟數學速覽

## 使用方式
直接用瀏覽器開啟 `index.html` 即可（或部署到 GitHub Pages）。

## 技術筆記
- GF(256)：本原多項式 0x11D、本原元 α=2（QR 規格參數），對數／指數表運算
- 編碼：生成多項式 g(x)=∏(x−α^i)，系統式編碼（資料 + 餘式 ECC）
- 解碼：校驗子 → 抹除定位多項式求 modified syndromes → Berlekamp–Massey 求錯誤定位多項式 → Chien 搜尋 → Vandermonde 線性系統求錯誤幅度 → 校驗子複驗
- 更正條件 2e+s ≤ nsym = d−1；超過容量可能失敗或誤校正，頁面有明確示範與說明
- 與真實 QR 的差異（頁面已標示）：簡化版面與遮罩、無格式資訊、單一區塊無交錯、定位圖案不可破壞
- `window.__app` 暴露 `gfMul/gfPow/rsEncode/rsDecode/rsSyndromes/encodeMessage/readCodeword` 等核心函數供測試

## 免責聲明
本網站為教育與學習用途的互動示範，網格為簡化教學模型、不是可掃描的 QR code，請勿用於產生正式 QR 碼；正式應用請使用經完整測試的 QR / Reed–Solomon 函式庫。所有運算皆在瀏覽器本機執行，不蒐集、不上傳任何資料。
