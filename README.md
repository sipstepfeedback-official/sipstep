# SipStep 官網

一頁靜態網頁（`index.html` ＋ `img/`），放在 GitHub Pages。安裝檔不放進 repo，放在 GitHub Releases（Windows 版 zip 超過 repo 單檔 100 MB 上限）。

## 第一次上線

1. 在 GitHub 建一個公開 repo `sipstep`，把這個資料夾的檔案推上去（原始碼不用放）。
2. repo 的 Settings › Pages：Source 選 `main` 分支、根目錄 `/`。網址會是 `https://<帳號>.github.io/sipstep/`。
3. Releases › Draft a new release：tag 填 `v1.0.2`，附上 `SipStep-1.0.2.dmg` 和 `SipStep-Windows-1.0.2.zip`。
4. 把 `index.html` 裡的 `GITHUB_USER` 換成 GitHub 帳號名稱（下載按鈕的網址）。repo 不叫 `sipstep` 的話，網址裡的 `sipstep` 也要一起換。

## 出新版時

1. 重拍截圖：在 `~/APP-macOS-SipStep` 執行 `swift build && .build/debug/SipStep --snapshot <資料夾>`，把 `menu-*`、`toasts-*`、`settings-stats-*` 複製到 `img/`；`break.png` 轉成 1920 寬的 `img/break.jpg`：
   `sips -s format jpeg -s formatOptions 80 --resampleWidth 1920 break.png --out img/break.jpg`
2. 在 GitHub 建新的 release（tag `v<版本>`），上傳新的 DMG 和 Windows zip。
3. 更新 `index.html`：版本號、下載網址裡的 tag 和檔名、檔案大小、SHA-256（`shasum -a 256 <檔案>`）。
