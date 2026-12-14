# Our Little Winter｜我們的小冬天

把你和角色裝進水晶球裡：挑水晶球、背景、放照片和裝飾，搖一搖下雪，存成圖片或錄成短片。

## 放上 GitHub Pages

### 用電腦（最簡單）
1. 登入 GitHub，右上角「＋」→ New repository。名稱例如 `our-little-winter`，選 **Public**，按 Create repository。
2. 在新倉庫頁面按「uploading an existing file」。
3. 把這個資料夾裡的**全部內容**（`index.html`、`assets` 資料夾、`.nojekyll`、`README.md`）一起拖進去，按 Commit changes。
   - 要拖的是資料夾「裡面」的東西，不是外層資料夾本身。
4. 到 Settings → Pages：Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等 1–2 分鐘，同一頁上方會出現網址，例如 `https://你的帳號.github.io/our-little-winter/`。

### 只有手機的話
iPhone 上傳不了整個資料夾，要分兩次：
1. 建好倉庫後，按「Add file → Create new file」，檔名打 `assets/a.txt`，內容隨便打一個字，Commit。這樣就有 `assets` 資料夾。
2. 回到倉庫首頁，「Add file → Upload files」，上傳 `index.html` 和 `.nojekyll`。
3. 點進 `assets` 資料夾，「Add file → Upload files」，選取 assets 裡全部的圖片上傳。
4. 照上面第 4、5 步開啟 Pages。

## 跟 Claude 版的差別
- 沒有「只限組織成員下載」的限制，任何人都能存檔。
- 支援的手機會出現「存到相簿 / 分享」按鈕，可以直接把影片或圖片存進相簿；不支援時會改成一般下載。
- 倉庫是公開的，網站用到的所有素材圖別人都看得到、拿得到。

## 之後要更新
改好的 `index.html` 或新圖片，用同樣的「Upload files」上傳、覆蓋舊檔即可，幾分鐘後網站會自動更新。
