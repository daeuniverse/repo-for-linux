---
editLink: false
lastUpdated: false
---

<div v-pre lang="zh-TW">

# 按任務尋找頁面 {#features}

在下表查找 doona 標準版功能及使用條件。首次設定請從[快速入門](quick-start.md)和[首次連線教學](tutorial.md)開始；精簡介面請參閱 [doona lite](lite.md)。

請在真實 LAN 用戶端上使用可用節點驗證路由，測試直連和代理的 TCP、UDP 及 DNS。`honk-core is running`、`dae0` 鏈路存在或 API 可存取，都不能證明流量實際通過。


## 頁面 {#pages}

| 頁面 | 可以完成的任務 | 使用條件 |
| --- | --- | --- |
| [活動](observe.md#activity) | 在儀表板查看流量、記憶體、連線和節點健康狀態。 | [即時指標](feature-requirements.md#req-runtime-status)、[歷史資料](feature-requirements.md#req-traffic-history) |
| [系統狀態](observe.md#overview) | 檢查引擎、資料路徑和功能受限的原因。 | [運作狀態](feature-requirements.md#req-runtime-status) |
| [連線](observe.md#connections) | 查看即時連線的路由和流量；依裝置分組、關閉連線或開啟其符合的規則。 | [連線操作](feature-requirements.md#req-connections) |
| [分流](observe.md#flows) | 查看已記錄的流量紀錄和路由圖，了解每個群組選擇成員的原因。 | [流量記錄](feature-requirements.md#req-flows) |
| [DNS](observe.md#dns) | 查詢網域，檢查回答和快取項目，查看解析日誌，編輯上游伺服器，或查看 honk 的計數器。 | [查詢](feature-requirements.md#req-dns-query)、[計數器與伺服器](feature-requirements.md#req-dns-counters)、[快取](feature-requirements.md#req-dns-cache)、[日誌](feature-requirements.md#req-dns-log) |
| [節點](routing.md#nodes) | 新增訂閱、節點連結或 WireGuard 節點，預覽貼上的連結，更新來源，測試節點，並複製節點的分享連結。 | [節點管理](feature-requirements.md#req-nodes)、[分享連結](feature-requirements.md#req-node-share-links)、[WireGuard 節點](feature-requirements.md#req-wireguard-nodes)、[訂閱更新](feature-requirements.md#req-subscription-refresh)、[探測](feature-requirements.md#req-probes) |
| [策略](routing.md#policies) | 選擇群組成員，或編輯群組的選擇方式和成員範圍。 | [成員選擇](feature-requirements.md#req-group-selection)、[編輯群組](feature-requirements.md#req-group-edit) |
| [規則](routing.md#rules) | 套用路由範本，設定裝置代理範圍，編輯路由或 DNS 規則，模擬路由結果。 | [規則與範本](feature-requirements.md#req-rules)、[追蹤](feature-requirements.md#req-routing-trace) |
| [組態](config-and-settings.md#config-page) | 開啟組態模組，編輯檔案或全域設定，儲存、命名和切換備份，並匯出或匯入組態。 | [編輯](feature-requirements.md#req-config-edit)、[驗證](feature-requirements.md#req-validation)、[備份](feature-requirements.md#req-revisions) |
| [事件](observe.md#events) | 查看後端事件。 | [事件串流](feature-requirements.md#req-events) |
| [日誌](observe.md#logs) | 查看、篩選、暫停顯示和匯出引擎日誌。 | [日誌記錄](feature-requirements.md#req-logs) |
| [設定](config-and-settings.md#settings-page) | 管理後端連線設定檔、暫時覆寫、地理資料、探測偏好和外觀。 | 無後端也能開啟此頁。各項控制項的條件見[執行期覆寫](feature-requirements.md#req-runtime-options)、[地理資料](feature-requirements.md#req-geodata)和[瀏覽器設定](feature-requirements.md#req-browser-settings)。 |


## 頁面或操作無法使用時 {#still-missing}

後端無法提供資料的頁面仍會保留在導覽中。缺少資料的頁面或卡片會指出缺少的功能和原因，並提供**開啟方法**或連結。開啟**系統狀態**可查看全部限制，停用操作旁也有說明。DNS、分流、規則、備份或全域設定上的常駐提示可以關閉；原因改變後會再次出現。修改後端前，先閱讀表中對應的使用條件。

編輯遭拒時，參閱[唯讀來源](troubleshooting.md#read-only)；登入失敗時，參閱[登入疑難排解](troubleshooting.md#sign-in)。


## 儀表板與浮動面板 {#widgets}

活動頁與浮動面板共用小工具庫，可選擇流量、記憶體與 CPU、節點可用性、DNS 延遲、用量或訂閱等卡片。許多卡片可選多種**顯示形式**和**大小**。儀表板操作見[活動頁指南](observe.md#activity)，浮動面板排列方式見[面板指南](tour.md#panels)。

### 檢視用量、配額和資源 {#檢視用量配額和資源}

**訂閱**列出每個來源及其狀態、訂閱的配額和到期時間，並在所有訂閱都回報額度時顯示剩餘流量。**綜合**版面和小工具庫中都有。

**今日用量**、**每日用量**和**用量時段**依本地日期和小時顯示 honk 統計的流量。它們需要 honk v0.1.0-beta.8 或更新版本。

**資源**顯示 **CPU 使用率**、記憶體、cgroup 用量與上限，以及 OOM 終止次數。預設使用**鍵值清單**，在儀表板上也可顯示為圖表或表格。

### 選擇尺寸 {#選擇尺寸}

儀表板寬度從四分之一到全寬。累計流量、DNS 查詢結果和最快節點最多佔半寬；節點延遲和用量時段至少佔半寬；快速切換群組和 DNS 延遲最多佔三分之二；節點可用性最多佔三分之一。已儲存但不支援的尺寸會調整為最接近的可用尺寸。面板的指標組件不提供內容重複的大尺寸。

較大的卡片顯示更多細節：圖表和寬指標清單在三分之二寬時顯示峰值及平均值，至少四列的寬清單分為兩欄，節點延遲在半寬時增加範圍。大環形圖擴大圓環並縮窄圖例，大尺寸面板環形圖顯示全部項目。窄圖例保留名稱、數值和占比。小尺寸面板通知占整列，小尺寸節點延遲顯示名稱及數值。

長名稱會換行，通知高度隨內容增長，DNS 和連線分布顯示全部類別。窄面積圖隱藏重疊的時間標籤。迷你圖在第二個樣本到達前顯示基線。

<a id="主題與配色"></a>


## 瀏覽器中儲存的設定 {#theme-gallery}

查看[配色圖集](/doona/screenshots/palettes.webp)，再調整[外觀設定](config-and-settings.md#appearance)。

語言、外觀、日期與時間格式、啟動頁面和探測偏好都在[設定](config-and-settings.md#settings-page)中調整。瀏覽器偏好、已儲存組態和後端暫時變更的區別見[變更的儲存位置](what-doona-can-change.md)。

本站的 `localStorage` 儲存連線設定檔、權杖、偏好、版面配置、裝置名稱和已關閉的提示。清除瀏覽器資料會移除這些瀏覽器內的值，不會刪除 honk 組態。`sessionStorage` 儲存每個分頁的狀態，例如各分區最後開啟的頁面。權杖透過 `Authorization` 請求標頭傳送；doona 載入時會從網址列移除配對權杖。本站的分頁共用密碼工作階段。

透過 HTTPS 或 localhost 存取時，service worker 會快取應用程式介面、字型和圖示，供離線開啟介面及安裝為應用程式。API 回應不會快取。已儲存的主題和語言在首次繪製前生效。驗證前不會下載其他頁面，安裝更新會重用頁面已有的檔案。

安全漏洞回報方式見 [SECURITY.md](https://github.com/Zakkaus/doona/blob/main/.github/SECURITY.md)。

</div>
