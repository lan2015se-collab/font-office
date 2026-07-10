# 字體魔法師 Font Styler

> Chrome / Edge 擴充功能 — 自訂所有網站的字體、大小、顏色

---

## 安裝方式

1. 下載最新的 `font-customizer.zip`
2. 解壓縮
3. 開啟 Chrome，網址列輸入 `chrome://extensions`
4. 右上角開啟「**開發人員模式**」
5. 點「**載入未封裝項目**」，選擇解壓縮的資料夾

---

## 功能

- 🔤 15 種字體選擇（含 Google Sans、Noto Sans TC 等中文字體）
- 📏 字體大小、行高、字距、粗細調整
- 🎨 自訂文字顏色與背景顏色
- 📦 備份／匯入代碼（一串代碼還原所有設定）
- 🔄 自動更新提示（偵測 GitHub 新版本）

---

## 備份代碼格式

```
FONT=1|SIZE=16|LH=16|LS=0|FW=4|TC=#222222|BC=#ffffff|TCE=0|BCE=0|EN=1
```

| 代碼 | 說明 |
|------|------|
| `FONT` | 字體編號（0–15） |
| `SIZE` | 字體大小（px） |
| `LH` | 行高（÷10，16 = 1.6） |
| `LS` | 字距（px） |
| `FW` | 粗細（×100，4 = 400） |
| `TC` | 文字顏色 |
| `BC` | 背景顏色 |
| `TCE` | 文字顏色開關（0/1） |
| `BCE` | 背景顏色開關（0/1） |
| `EN` | 啟用（0/1） |

---

## 發布新版本（給開發者）

1. 修改 `version.json` 的版本號
2. 更新 `manifest.json` 的版本號（需一致）
3. 打包成 zip 上傳到 Releases
4. 用戶下次開啟擴充功能時會自動收到提示

---

## 字體編號對照

| 編號 | 字體 |
|------|------|
| 0 | 不變更 |
| 1 | Google Sans |
| 2 | Roboto |
| 3 | Open Sans |
| 4 | Noto Sans TC |
| 5 | Noto Serif TC |
| 6 | 微軟正黑體 |
| 7 | PingFang TC |
| 8 | Lato |
| 9 | Montserrat |
| 10 | Merriweather |
| 11 | Source Code Pro |
| 12 | Georgia |
| 13 | Arial |
| 14 | Times New Roman |
| 15 | Courier New |

## Download
[按我下載](https://bagjvppdforssrhgqkpn.supabase.co/storage/v1/object/sign/illurl-files/86443/0a67918f-2da9-498a-b579-7e3356ab972e.zip?token=eyJraWQiOiJzdG9yYWdlLXVybC1zaWduaW5nLWtleV80NWI0YzQ0ZC0yNzZjLTQ5NGYtOWU2ZC0xNmM5OTI3ZGZhZDEiLCJhbGciOiJIUzI1NiJ9.eyJ1cmwiOiJpbGx1cmwtZmlsZXMvODY0NDMvMGE2NzkxOGYtMmRhOS00OThhLWI1NzktN2UzMzU2YWI5NzJlLnppcCIsInNjb3BlIjoiZG93bmxvYWQiLCJpYXQiOjE3ODM2NTE5OTQsImV4cCI6MTc4MzczODM5NH0.PWuKAT7FLlqvLwv_JNNSAk52VO4Lb--MbzSjP_Mh9WM)
