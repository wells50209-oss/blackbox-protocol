# 黑箱協議 BLACKBOX PROTOCOL

6 人心理戰策略遊戲：在資訊不完整、其他玩家可能欺騙、系統估計也可能出錯的情況下，靠交易、承諾、背叛、攻擊與情報爭取最高 VP。

- 1 名玩家對上 5 名 AI，共 8 回合，每回合 3 AP
- 18 種隱藏目標，每局抽 6 種；可選「隨機模式」或「選擇模式」
- 風險星級、行為異常、三色情報、本回合攻擊預測

## 線上遊玩

部署到 GitHub Pages 後，網址會是：

```
https://<你的帳號>.github.io/<儲存庫名稱>/
```

## 安裝到桌面或主畫面（像 App 一樣玩）

**遊戲會自動提示：** 玩家玩完一局、按「再玩一局」時，會跳出「要不要安裝」的視窗。

- Chrome、Edge（電腦與 Android）：按「安裝」就會出現瀏覽器的安裝視窗。
- iPhone／iPad、Mac 的 Safari：瀏覽器不允許網頁直接安裝，視窗會改成顯示操作步驟。
- 按「稍後再說」：再玩 5 局後才會再問一次；按「不再提示」：之後不會自動跳出。
- 模式選擇頁右下角的「安裝」按鈕可以隨時手動開啟。已經安裝的玩家不會看到提示和按鈕。

想調整提示的時機，改 `index.html` 裡的這一行（第幾局後開始提示／按稍後再說後隔幾局再問）：

```js
const INSTALL_AFTER=1,INSTALL_AGAIN=5;
```

**手動安裝的做法**（用 GitHub Pages 的網址開啟後）：

- **Windows／Mac 的 Chrome 或 Edge：** 點網址列右邊的「安裝」圖示 →「安裝」，桌面會出現「黑箱協議」圖示
- **Mac 的 Safari：** 選單列「檔案」→「加入 Dock」
- **iPhone／iPad：** 用 Safari 開啟 → 分享按鈕 →「加入主畫面」
- **Android：** 用 Chrome 開啟 → 右上角選單 →「安裝應用程式」或「加到主畫面」

之後從圖示開啟會全螢幕、沒有瀏覽器框；第一次開啟後，沒有網路也能玩。

> 直接雙擊本機的 `index.html` 只能在瀏覽器裡玩，無法安裝到主畫面；安裝功能需要 `https://` 網址（例如 GitHub Pages）。

## 成就與歷史紀錄

- **成就：** 共 17 個，例如「大富豪」（最終資源 30 以上並拿到第一名）。在模式選擇頁的「成就與紀錄」查看。
- **歷史紀錄：** 保留最近 20 局的排名，以及每回合所有玩家（包含 AI）做了哪些行動。
- **行動紀錄：** 結算畫面的「行動紀錄」分頁可以看到剛結束那一局所有人的行動；遊戲進行中不會公開。

這些資料存在玩家自己裝置的瀏覽器裡（localStorage），不會上傳，換裝置或清除瀏覽器資料後會消失。成就門檻在 `index.html` 的 `ACH`、`TYCOON_RES`、`HIGH_VP`。

## 接收玩家回饋（Google 表單）

遊戲結算畫面有「給作者回饋」按鈕，玩家可以給 1～5 星、寫意見，並選擇附上本局摘要。回饋會送進你的 Google 表單，你在表單的「回覆」分頁查看，也可以連到 Google 試算表，或開啟「新回覆時寄電子郵件給我」。

設定方式：

1. 到 Google 表單建立新表單，**依序**建立三個題目：
   1. 「評分」：簡答
   2. 「意見」：段落
   3. 「本局摘要」：段落
   題目都不要設成「必填」。
2. 右上角「⋮」→「取得預先填入的連結」，三題分別填 `1`、`2`、`3`，按「取得連結」→「複製連結」。
3. 打開 `index.html`，找到這一行，把連結貼進引號裡：

   ```js
   const FEEDBACK_PREFILL_LINK = '';
   ```

4. 把 `sw.js` 第一行的 `VERSION` 改成新的版本號，重新上傳 `index.html` 和 `sw.js` 到 GitHub。

沒有設定時，玩家按送出會看到「作者尚未設定回饋表單」。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 網頁版遊戲（單一檔案，不需要安裝任何東西） |
| `python/blackbox_protocol.py` | Python 版：平衡模擬、圖表、PDF 報告與文字介面遊玩 |
| `manifest.webmanifest` | 主畫面安裝設定（名稱、圖示、全螢幕） |
| `sw.js` | 離線快取：第一次開啟後沒有網路也能玩 |
| `icon-*.png`、`apple-touch-icon.png`、`favicon-32.png` | 主畫面、桌面與瀏覽器分頁圖示（放在最外層，和 index.html 同一層） |
| `cover.jpg` | 分享到 LINE、Facebook 時的預覽圖 |
| `sitemap.xml` | 給 Google 的網站地圖 |
| `google54a2c16fba54508e.html` | Google Search Console 驗證檔（不要刪） |
| `.nojekyll` | 讓 GitHub Pages 直接提供檔案，不經過 Jekyll 處理 |

## 本機遊玩

直接用瀏覽器開啟 `index.html` 即可，不需要網路伺服器。沒有網路時標題字型會改用系統字型，遊戲功能不受影響。

## Python 版

需要 Python 3.10 以上；圖表與 PDF 報告需要 matplotlib。

```bash
pip install matplotlib

# 自動模擬（預設 1000 局），輸出報告 PDF 並跳出圖表
python python/blackbox_protocol.py 10000 --seed 42

# 文字介面手動遊玩
python python/blackbox_protocol.py --play
```

常用參數：`--seed 42` 固定亂數、`--noplot` 不畫圖、`--nostrat` 略過單一策略測試、`--noexport` 不輸出 PDF、`--svg` 另存 SVG。

## 調整規則

所有規則數值都在 `blackbox_protocol.py` 開頭的常數區（例如 `GOAL_VP`、`ATK_GAIN`、`DEFEND_BONUS`）。網頁版的數值在 `index.html` 裡的 `const K=`、`GV=`、`GL=` 三段，改規則時兩邊要一起改。

更新網頁版後，請把 `sw.js` 第一行的 `VERSION`（例如 `blackbox-v1` → `blackbox-v2`）改掉，已安裝到主畫面的玩家下次開啟才會換成新版。
