# 八點灰燈蛾：為什麼叫「八點」？｜3D 互動網頁

互動展示科技應用 W18 期末報告｜余品陞（1411235031）

- 線上版：https://pinshengyu.github.io/lanyu-moth-3d/
- 改版前 v1：https://pinshengyu.github.io/lanyu-moth-3d/v1.html

## 資料夾內容

| 路徑 | 說明 |
|---|---|
| `blender/moth.blend` | Blender 5.3.1 原始專案（含本人手動調整的黑點位置） |
| `blender/moth.glb` | 由 moth.blend 匯出的模型（glTF 2.0，含自訂屬性 label_zh） |
| `blender/moth.py` | 建模腳本（AI 協助撰寫，本人在 Blender 執行後再手動修改） |
| `web/index.html` | 互動網頁 v2（起始視角改為斜上方約 65°） |
| `web/v1.html` | 改版前 v1（起始視角為斜側面） |
| `web/*.js` | three.js r170 與 GLTFLoader、OrbitControls（MIT 授權，見 THREE_LICENSE.txt） |

## 如何啟動網頁

網頁需要用網址開啟（直接雙擊 index.html 時，瀏覽器會擋下模型檔載入）。

1. 安裝 Python 3。
2. 在 `web` 資料夾開啟終端機，執行：`python -m http.server 8000`
3. 用 Chrome 或 Edge 開啟 http://localhost:8000/

不需要 npm 或網路；所有程式庫都已放在 `web` 資料夾內。

## 如何重建模型

1. 用 Blender 開啟 `blender/moth.blend` 即可編修。
2. 或在 Blender「命令稿」工作區開啟 `moth.py` 執行，會在桌面 `CLAUDE\互動展示科技應用_W18\blender` 產生新的 moth.blend 與 moth.glb（腳本版本，不含本人之後的手動調整）。
3. 匯出 glTF 時請勾選「包括 → 自訂屬性」，網頁靠 `label_zh` 顯示部位名稱。

## 操作方式

1. 第一段：轉動模型（可按「正上方俯視」），點選左右前翅上的黑點，找出全部 8 枚。
2. 第二段：用「每片前翅 4 枚黑點排成矩形」的線索，從三張前翅卡中選出八點灰燈蛾。
3. 無法顯示 3D 時，展開「部位清單」可用按鈕或鍵盤完成同樣任務。

本專案不含任何金鑰、密碼或個資。
