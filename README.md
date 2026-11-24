# Jodus複迴歸互動實驗室

以「外送平台：等太久和運費太貴，哪個比較影響滿意度？」為情境的複迴歸互動教學網頁。30 筆訂單記錄外送時間、運費與滿意度，學生可以在散布圖上新增、拖曳、刪除訂單，也能在 3D 立體圖中旋轉迴歸平面、從不同方向觀察偏迴歸係數。網頁會即時算出偏迴歸係數、R² 與調整後 R²、F 與 t 檢定和 VIF，最後學會把結果用 APA 格式寫進論文。

🔗 **線上使用：** https://jodusocnncwiy.github.io/multiple-regression-lab/

## 適用對象

- 研究所多變量分析：複迴歸、共線性單元
- 大學部統計學：學完簡單迴歸後的延伸；各頁的「研究所延伸」區塊預設收起
- 先備知識：簡單線性迴歸，可先使用 [Jodus迴歸分析互動實驗室](https://jodusocnncwiy.github.io/regression-lab/)

## 單元內容（8 頁）

| 頁次 | 主題 | 重點 |
|---|---|---|
| 1 | 先猜一猜 | 放進運費後，外送時間的係數會怎麼變？點依運費上色，看出兩個自變數的關聯；研究所延伸：遺漏變數偏誤 |
| 2 | 迴歸平面 | 3D 迴歸平面與殘差；「沿運費方向看」平面變成一條線，斜率就是 b₁；研究所延伸：矩陣形式 |
| 3 | 偏迴歸係數 | 「控制其他變數」的意義；偏迴歸圖（扣掉另一變數後的殘差對殘差）；變異拆成四塊；研究所延伸：Frisch–Waugh 定理、半淨相關、抑制效果 |
| 4 | R²與調整R² | 逐一加入 10 個無關變數，看 R² 只升不降、調整後 R² 下降；研究所延伸：階層迴歸 ΔR² 檢定 |
| 5 | F與t檢定 | 整體 F 檢定與個別 t 檢定回答不同的問題；F 分配與係數信賴區間圖；研究所延伸：虛擬變數 |
| 6 | 共線性 | 用滑桿調整兩個自變數的相關，看標準誤、VIF 膨脹，以及「F 顯著、兩個 t 都不顯著」的經典現象；VIF 門檻的限制 |
| 7 | 論文怎麼寫 | APA 第七版複迴歸結果表（*B*、*SE*、β、*t*、*p*、95% CI、VIF）與結果段落（隨資料即時改寫）、找錯練習、*B* 與 β 的差別 |
| 8 | 自我檢測 | 6 題選擇題，作答後立即顯示解析 |

## 操作方式

**散布圖（第 1、3 頁）**

- **點空白處**：新增訂單（運費取目前平均值）
- **拖曳**：移動資料點
- **點兩下**：刪除資料點；觸控裝置可以改用「刪除模式」
- **第 3 頁**：切換「看外送時間／看運費」與「原始散布圖／扣掉另一個變數後」

**立體圖（第 2 頁）**

- **拖曳空白處**：旋轉視角
- **拖曳資料點**：上下改變滿意度，平面即時跟著傾斜
- **視角按鈕**：斜上方、正面、沿運費方向（看到 b₁）、沿時間方向（看到 b₂）、俯視
- 可切換是否顯示殘差與迴歸平面

**其他頁面**

- **第 4 頁**：加入或移除無關變數、重來
- **第 6 頁**：拉動相關係數滑桿（0～.98），依同樣的真實效果重新產生 30 筆模擬訂單
- **第 7 頁**：點表格或段落中的任何數字，可以看到它的出處頁次並一鍵前往；「先猜一猜」在一段結果敘述中找出 4 句寫錯的地方
- **資料表**（第 1、2 頁）：可以直接修改數字或新增一筆

**預設資料（每頁下方）**：正常（30 筆訂單）、高度共線、抑制效果、運費無關、毫無關係

**全螢幕**：按 F 鍵或右上角的按鈕。網頁以 16:9 投影畫面設計，會依視窗大小自動縮放；在手機或直式螢幕上會改成上下排列。

## 技術說明

- 單一 HTML 檔（`index.html`），使用原生 JavaScript 與 SVG，不需要安裝或建置；3D 立體圖以 SVG 自行投影繪製，不使用外部 3D 函式庫
- 外部資源：Google Fonts（Noto Sans TC）、KaTeX（公式排版，透過 CDN 載入）
- 所有統計量都在瀏覽器端即時計算（最小平方法矩陣解），包括係數、標準誤、t、p 值、信賴區間、R²、調整後 R²、F、VIF、標準化係數與半淨相關平方
- 離線使用：下載 `index.html` 後用瀏覽器開啟即可；沒有網路時，字型與公式排版會改用系統預設

## 資料說明

外送平台 30 筆訂單的外送時間、運費與滿意度為**教學用虛構資料，僅供課堂示範**。資料以固定亂數種子產生，每次開啟都相同。

## 參考文獻

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000

Jones, L. V., Barnett, A. G., & Vagenas, D. (2025). Linear regression reporting practices for health researchers, a cross-sectional meta-research study. *PLOS ONE, 20*(3), Article e0305150. https://doi.org/10.1371/journal.pone.0305150

Kalnins, A., & Praitis Hill, K. (2025a). Additional caution regarding rules of thumb for variance inflation factors: Extending O’Brien to the context of specification error. *Quality & Quantity, 59*(Suppl. 1), S291–S314. https://doi.org/10.1007/s11135-024-01980-0

Kalnins, A., & Praitis Hill, K. (2025b). The VIF score. What is it good for? Absolutely nothing. *Organizational Research Methods, 28*(1), 58–75. https://doi.org/10.1177/10944281231216381

O’Brien, R. M. (2007). A caution regarding rules of thumb for variance inflation factors. *Quality & Quantity, 41*(5), 673–690. https://doi.org/10.1007/s11135-006-9018-6

## 版本紀錄

- **v02**：首次上線（8 頁）

## 製作

Jodus｜Jodus 互動實驗室系列
