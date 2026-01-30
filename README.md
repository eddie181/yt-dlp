# yt-dlp UI 界面

## 前置作業
1. 下載 yt-dlp、ffmpeg（使用 檔名有 auto_update 的版本可用 pip 自動安裝）
2. 下載 yt-dlp_auto_update.py（本專案）
3. 啓動終端機，進入到 yt-dlp_auto_update.py 所在資料夾
4. 輸入 python3 yt-dlp_auto_update.py 啓動程式

## 開始下載
1. 啓動程式自動檢查 yt-dlp、ffmpeg 是否安裝成功。
2. 輸入影片網址
3. 選擇輸出爲 mp3 或 mp4 檔案
4. 若選擇 mp4 檔案，則選擇使用什麼方式編碼（H.264、H265、VP9、AV1）
   如果該影片沒有提供你選擇的編碼，則會改用 yt-dlp 預設編碼。另外，H.264 在 Youtube 上最多只支援 1080p。

---

### 跟原版差在哪裡？

就每次啟動會先用 pip 自動安裝和更新 yt-dlp 和 ffmpeg

### 為什麼要用 pip？

你安裝 Python 的時候就會一起把 pip 裝進去了啊，不用 pip 不然要用什麼？

### 為什麼每次執行前要先更新？

YouTube 會用各種手段封鎖舊版 yt-dlp 連線，因此原作者會常常發更新。如果沒更新的話，可能檔案下載到一半就被 YouTube 發現然後斷線了。