# Slip — 英文請假訊息產生器 (PWA)

A self-contained Progressive Web App. After first load, it works fully offline.

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 主程式（HTML + CSS + JS） |
| `manifest.webmanifest` | PWA 設定（名稱、icon、顏色） |
| `sw.js` | Service Worker（離線快取） |
| `icon-192.png` | 192×192 Android / 桌面 icon |
| `icon-512.png` | 512×512 高解析度 icon |
| `icon-maskable-512.png` | Android 自適應 icon（含安全留白） |
| `apple-touch-icon.png` | 180×180 iOS 主畫面 icon |
| `favicon-32.png` | 瀏覽器分頁圖示 |

## 部署（必須是 HTTPS 才能裝成 PWA）

Service Worker 只在 HTTPS 或 `localhost` 環境下能執行。把整個資料夾上傳到任何一種靜態網站托管：

**最簡單：Netlify Drop**
1. 打開 https://app.netlify.com/drop
2. 把整個資料夾拖進去
3. 拿到一個 `xxx.netlify.app` 網址

**GitHub Pages**
1. 建一個 repo（例如 `slip`），把所有檔案 push 上去
2. Settings → Pages → Source = main branch root
3. 等幾分鐘，從 `https://<user>.github.io/slip/` 開啟

**Cloudflare Pages / Vercel** 同樣支援拖拉部署。

## 安裝到手機（裝完就像 App）

**iPhone（Safari）：**
1. 用 Safari 開啟網址
2. 點底部「分享」按鈕
3. 選「加入主畫面」
4. 確認名稱「Slip」→ 加入

從此可從主畫面打開，沒網路也能用。

**Android（Chrome）：**
1. 用 Chrome 開啟網址
2. Chrome 通常會自動跳出「安裝應用程式」提示
3. 或在右上角選單選「加入主畫面」/ Install app

## 本地測試（不部署也想試）

Service Worker 在 `file://` 不能用，但可以用一行 Python 起一個本地伺服器：

```bash
cd 這個資料夾
python3 -m http.server 8000
```

打開 http://localhost:8000 即可。在 localhost 下 SW 也能正常工作。

## 更新版本

改了內容之後，把 `sw.js` 裡的 `CACHE_VERSION` 字串改一下（例如 `slip-v1` → `slip-v2`），瀏覽器下次開啟時就會自動清掉舊快取、抓新版。
