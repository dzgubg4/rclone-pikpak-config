# 支援 rclone 的雲端硬碟有哪些？完整清單、設定教學與最強選擇——PikPak 為什麼值得放在你的首選清單？（附免費會員體驗、套餐價格全比較）

---

好，先說一件讓很多人頭疼的事。

你在 NAS 上跑了 rclone，想把雲端硬碟掛成本地磁碟，或者把檔案從 A 雲搬到 B 雲，結果一打開 rclone 的設定清單——70 多個選項跳出來，眼睛都花了。

Google Drive？有，但 API 有流量上限，超了就被掐斷。  
OneDrive？可以，但商業帳號才穩，個人版偶爾抽風。  
MEGA？免費空間不小，但限速限到你懷疑人生。  
Dropbox？好用是好用，就是貴。  

然後你搜到了 PikPak，發現它不只能用 rclone，還可以在雲端幫你把磁力鏈接、BT 種子直接下好再放進去……等等，這東西真的存在？

存在。而且它是 rclone 官方支援的 Tier 1 後端（從 rclone v1.62 開始正式內建），不是什麼第三方 hack。

這篇文章就是要從「支援 rclone 的雲端硬碟」這個話題出發，幫你整理清楚到底有哪些選擇、各有什麼差異，然後重點介紹 PikPak 為什麼在這個清單裡特別值得關注。

---

## **rclone 到底支援哪些雲端硬碟？**

rclone 是一個開源的命令列工具，最核心的能力就是讓你用統一的語法操作各種不同的雲端儲存服務。你可以用它來：

- **同步**：把本地資料夾和雲端保持一致
- **複製**：把檔案從一個雲端搬到另一個雲端，不需要先下載到本地
- **掛載**：把雲端硬碟掛成本地磁碟（類似 FUSE 掛載）
- **加密**：在傳輸或存放時對檔案加密

目前 rclone 支援超過 70 種後端，大致可以分成幾大類：

**主流消費級雲端硬碟：**
- Google Drive（最多人用，免費 15GB，但 API 有流量配額）
- Microsoft OneDrive（個人版 5GB 免費，M365 方案 1TB）
- Dropbox（免費 2GB，付費方案較貴）
- iCloud Drive（透過 rclone 支援，需要 Apple ID 授權）
- MEGA（免費 20GB，限速激進）
- pCloud（歐洲品牌，隱私導向，有終身方案）
- Box（企業向，個人免費 10GB）

**物件儲存（適合備份、大量資料）：**
- Amazon S3 及相容服務（Wasabi、Backblaze B2、Cloudflare R2 等）
- Google Cloud Storage
- Azure Blob Storage
- Digital Ocean Spaces

**特殊協定支援：**
- FTP / SFTP
- WebDAV
- SMB / CIFS（Samba）
- HTTP（靜態網頁）

**新興網盤（包含 PikPak）：**
- PikPak（Tier 1 官方支援，v1.62 起內建）
- Koofr
- Filen
- Internxt

現在你大概知道這個清單有多長了。每一種都有自己的甜蜜點和雷區，沒有一個「通吃」的完美選擇——但 PikPak 在某些使用情境下，確實比其他選項多了一個關鍵優勢。

---

## **為什麼 PikPak 在「支援 rclone 的雲端硬碟」清單裡特別值得關注？**

一般的雲端硬碟，你存進去的東西只能是你自己上傳的。  
PikPak 不一樣——它支援**離線下載**。

你把一個磁力鏈接、BT 種子、HTTP 直鏈丟給 PikPak，PikPak 的伺服器會幫你把東西抓回來，存進你的雲端空間。整個過程在雲端完成，你的本地網路頻寬幾乎不消耗。

然後——關鍵來了——你可以用 rclone 把這些已經在雲端的檔案，搬去 Google Drive、搬去 NAS，或者直接掛載瀏覽。

這個組合對於用 NAS 做家庭媒體中心的人、或者需要用自動化腳本處理大量遠端資源的人，是相當有用的工作流程。

👉 [免費用邀請碼體驗 PikPak Premium](https://bit.ly/PIkpak)

---

## **PikPak 完整功能介紹**

在進入 rclone 設定之前，先把 PikPak 的全貌搞清楚，這樣你才知道自己在用的是什麼工具。

### **核心能力**

**閃電式離線下載**  
PikPak 的伺服器會用企業級頻寬幫你下載，超過 80% 的任務可以在幾秒內完成「秒存」。磁力鏈接、BT 種子、HTTP 直鏈，全部支援。下載過程完全在雲端，ISP 看不到你在傳什麼。

**10TB 雲端空間**（Premium 方案）  
免費版只有 6GB，但升級後直接跳到 10TB，幾乎不用擔心空間不夠的問題。

**4K 原畫質在線播放**  
不需要下載到本地，直接在 PikPak 的播放器裡串流 4K 影片，支援多種解析度自動切換。

**多平台支援**  
Android、iOS、Windows、macOS（M1 晶片以上）、Android TV，外加網頁版，不管你在哪個裝置都能存取。

**WebDAV 存取**（會員限定）  
除了 rclone，你也可以直接用 WebDAV 協定連接 PikPak，讓支援 WebDAV 的播放器（例如 Infuse、nPlayer）直接串流雲端內的影片。目前 WebDAV 僅支援讀取，不支援寫入。

**Telegram Bot 整合**  
把 BT 任務丟給 Telegram Bot，就能直接加入下載佇列，對重度使用者來說相當方便。

---

## **PikPak rclone 設定步驟（完整教學）**

PikPak 是 rclone 官方 Tier 1 支援的後端，設定過程非常直覺。確保你的 rclone 版本在 v1.62 以上，然後按以下步驟操作。

### **第一步：執行 rclone config**

bash
rclone config


### **第二步：建立新遠端**


No remotes found, make a new one?
n) New remote
n/s/q> n


### **第三步：輸入遠端名稱**


Enter name for new remote.
name> pikpak


### **第四步：選擇 PikPak 後端**

在儲存類型清單裡找到 `pikpak`，輸入對應的數字（版本不同，數字會有差異）：


Storage> pikpak


### **第五步：輸入帳號與密碼**


Option user.
user> your@email.com

Option pass.
y) Yes, type in my own password
y/g> y
Enter the password:
password:


密碼輸入後 rclone 會自動加密儲存，不會以明文保存。

### **第六步：進階設定（可略過）**


Edit advanced config?
y/n> n


除非你有特殊需求（例如指定特定資料夾 ID、自訂 User Agent），直接按 Enter 跳過即可。

### **第七步：確認設定**


y) Yes this is OK (default)
y/e/d> y


---

### **常用 rclone 指令**

設定完成後，你可以用這些指令開始操作：

**列出雲端硬碟內容：**
bash
rclone ls pikpak:


**把本地資料夾同步到 PikPak：**
bash
rclone sync /local/folder pikpak:backup-folder


**把 PikPak 的檔案複製到 Google Drive：**
bash
rclone copy pikpak:my-downloads gdrive:pikpak-backup


**把 PikPak 掛載成本地磁碟（需要 FUSE）：**
bash
rclone mount pikpak: /mnt/pikpak --vfs-cache-mode full


**透過 rclone 後端指令新增離線下載任務：**
bash
rclone backend addurl pikpak:My\ Pack "magnet:?xt=urn:btih:..."


這個 `addurl` 後端指令是 PikPak 的獨家功能，讓你直接透過 rclone 觸發 PikPak 的離線下載，不需要開瀏覽器。

---

### **PikPak rclone 的已知限制**

使用前有幾個事項要了解，不是壞事，只是現實：

- **每日同步上限**：免費帳戶每天大約可同步 3,000 個檔案，超過會暫停。Premium 帳戶有更高的配額。
- **MD5 雜湊值可能為空**：PikPak 支援 MD5，但針對使用者上傳的檔案，有時會回傳空值，這在做資料完整性驗證時需要留意。
- **刪除後檔案仍可見**：使用 `--pikpak-trashed-only` 時，已清空垃圾桶的檔案仍可能短暫顯示，幾天後才會消失。
- **WebDAV 只讀**：透過 WebDAV 協定存取 PikPak 目前只支援讀取，不支援寫入、複製或移動。

---

## **PikPak 免費版 vs Premium：差在哪裡？**

很多人第一次聽到 PikPak 都會問：免費版夠不夠用？

直接說：**2024 年下半年後，免費版的限制越來越明顯，如果你要認真用，基本上需要 Premium。**

| 功能項目 | 免費版 | Premium |
|------|------|------|
| 儲存空間 | 6 GB | 10 TB |
| 下載速度 | 限速（約 400KB/s） | 區域：8MB/s / 全球：20MB/s |
| 離線下載次數 | 每日有限次數 | 無限次 |
| 線上播放 | 有限制 | 原畫 4K，無限制 |
| WebDAV 存取 | ❌ | ✅（讀取） |
| rclone 同步 | 可用，但有限制 | 更高配額 |
| Telegram Bot | ✅ | ✅ |
| 空間擴充 | ❌ | 可另購額外空間 |

---

## **PikPak 全部套餐價格對比（官網最新資訊）**

PikPak 分成**區域會員**和**全球會員**兩種類別：

- **全球會員**：適用於美國、加拿大、日本、韓國、英國、德國、澳洲等 33 個發達國家，下載速度上限 20MB/s，不受地區限制
- **區域會員**：適用於其他國家或地區（包含台灣），價格更低，下載速度 8MB/s，若人在發達國家則速度受限

> **台灣用戶注意**：台灣被 PikPak 歸類為「區域會員」地區，所以你看到的方案通常是區域價格。用邀請碼 `74098243` 註冊，有機會獲得免費 Premium 試用！

以下是官網目前展示的所有套餐（以網頁版美元定價為準，台灣 App Store NT$ 定價另列）：

| 套餐名稱 | 儲存空間 | 速度上限 | 適用地區 | 月付價格 | 年付價格 | 購買連結 |
|------|------|------|------|------|------|------|
| 免費版 | 6 GB | 低速限制 | 全球 | $0 | $0 |  [免費註冊](https://bit.ly/PIkpak) |
| 區域 Premium（月付）| 10 TB | 8 MB/s | 台灣等非發達國家 | US$5.79/月 | — |  [立即訂閱](https://bit.ly/PIkpak) |
| 區域 Premium（另方案月付）| 10 TB | 8 MB/s | 台灣等非發達國家 | US$8.09/月 | — |  [立即訂閱](https://bit.ly/PIkpak) |
| 區域 Premium（年付）| 10 TB | 8 MB/s | 台灣等非發達國家 | 約US$4.8/月 | US$57.59/年 |  [立即訂閱](https://bit.ly/PIkpak) |
| 全球 Premium（月付）| 10 TB | 20 MB/s | 發達國家 | US$9.49/月 | — |  [立即訂閱](https://bit.ly/PIkpak) |
| 全球 Premium（年付）| 10 TB | 20 MB/s | 發達國家 | 約US$5.3/月 | US$63.99/年 |  [立即訂閱](https://bit.ly/PIkpak) |

**台灣 App Store 定價參考：**
- 區域 Premium 月付：NT$150/月
- 全球 Premium 月付：NT$290/月
- 區域 Premium 年付：NT$1,490/年

> 💡 支援信用卡、PayPal、加密貨幣、支付寶、銀聯付款，選擇相當多元。  
> 若想省錢，年付方案比月付便宜許多，以區域年付 US$57.59 換算下來，每月只要約 US$4.8。

---

## **PikPak 適合哪些人用？**

說了這麼多，整理成一個清單給你：

**非常適合：**
- 有 NAS（Synology、QNAP 等）想搭配 rclone 做自動化工作流程的人
- 重度 BT / 磁力鏈接使用者，想把下載任務搬到雲端處理
- 需要跨雲端遷移大量資料的人（PikPak → Google Drive / S3 等）
- 想在多個裝置串流高畫質影片，不想每次都下載
- 對網路隱私有要求，不想讓 ISP 看到傳輸記錄的人

**需要考慮一下：**
- 如果你只是要備份照片，Google Photos 或 iCloud 可能更直覺
- 如果你的主要需求是文件協作，Google Drive / OneDrive 的整合生態更完整
- 免費版真的很受限，想充分使用需要訂閱 Premium

---

## **用邀請碼免費試用 PikPak Premium**

如果你還在猶豫要不要試試，PikPak 提供了邀請碼機制——用邀請碼 `74098243` 完成註冊，有機會獲得免費的 Premium 體驗期，讓你親身感受一下 10TB 空間加上無限速下載是什麼感覺。

👉 [點這裡用邀請碼 74098243 免費試用 PikPak](https://bit.ly/PIkpak)

試用期間你可以：
- 測試 rclone 的設定流程是否符合你的工作流
- 感受一下磁力鏈接秒存的速度
- 用 WebDAV 讓 Infuse 或 nPlayer 直接串流
- 確認速度和穩定度是否符合你的需求

然後再決定要不要長期訂閱。

---

## **最後總結：支援 rclone 的雲端硬碟，怎麼選？**

回到最一開始的問題——支援 rclone 的雲端硬碟那麼多，到底怎麼選？

沒有標準答案，但有幾個判斷框架：

- **主要需求是文件同步和備份**：Google Drive + rclone 是最成熟的組合，API 穩定、生態豐富
- **主要需求是大容量低成本備份**：Backblaze B2 或 Cloudflare R2 的物件儲存方案，便宜到嚇人
- **主要需求是抓取遠端資源 + 雲端管理**：PikPak 是目前市場上幾乎唯一一個把「離線下載」做進主流雲端硬碟的服務，加上 rclone Tier 1 官方支援，組合起來的工作流難以被複製
- **主要需求是隱私加密**：pCloud 加 rclone 加密層，或者自建 Nextcloud

PikPak 的定位很特別：它不是要取代 Google Drive 做文件協作，而是在「資源抓取、雲端暫存、跨雲遷移」這條路上，把體驗做得相當順暢。

如果你的使用場景和這個描述有重疊，它值得認真試試。

👉 [立即免費試用 PikPak（使用邀請碼 74098243 解鎖 Premium 體驗）](https://bit.ly/PIkpak)
