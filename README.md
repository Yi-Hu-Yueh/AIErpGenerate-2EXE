# 白話需求，打造自己的 Web ERP

本儲存庫的 EXE，皆由 **AIErpGenerator-NoApiCall** 產生。透過 AI 理解白話需求，建立 Web ERP，並匯出獨立 Windows EXE。

- **不必寫程式**：以白話描述需求，建立自己的業務系統。
- **快速生成作業**：影片展示包含百項維護作業的 ERP。
- **彈性調整需求**：透過生成平台擴充作業與欄位，保留既有資料。
- **平台本身的修改，擴充容易、彈性十足。** 以下皆為平台本身新增或擴充的功能：
    - **a. 三層主從管理：** 平台完成後，新增主檔、次檔、次次檔。GPT 交給 Codex 兩次任務，共花 40 分鐘完成。
    - **b. 開窗多欄帶回：** 平台完成後，新增開窗選取、多個欄位一次帶回。GPT 交給 Codex 兩次任務，共花 40 分鐘完成。
    - **c. 雙清單關聯選取：** 平台完成後，新增「可選資料／已選資料」左右清單，可多筆移入、移出，並各自搜尋與分頁。
    - **d. 多圖片相簿管理：** 同一筆資料可配置多個獨立相簿，支援縮圖瀏覽、點選放大及上一張／下一張切換，也可新增、調整順序或移除圖片。
    - **e. 條件式欄位自動切換：** 依目前選項即時顯示適用欄位，並自動重新排列版面。例如切換車輛動力類型，即可顯示對應的燃油或充電欄位。
    - **f. 樹狀清單展開關聯：** 依實際資料關聯逐層展開，清楚查看事業群、部門、員工等階層，支援全部展開／收合與唯讀明細。
    - **g. 甘特圖掌握進度：** 依專案分組呈現任務起訖日期，支援日、週、月切換、今天標記與捲動瀏覽。
    - **h. 統計圖表分析：** 自動計算、彙總，清楚掌握營運數據。
    - **i. 互動看板（Kanban）：** 依狀態分欄呈現案件，拖曳卡片即可更新紀錄狀態與欄位張數，點選卡片可展開案件明細。
    - **j. 行事曆安排預約：** 以月曆查看預約時間與業務資料，依預約狀態區分顏色，支援月份切換、今天標記及點選紀錄。
    - **k. 卡片式清單：** 支援圖片卡片與純文字卡片，可用單張圖片或相簿封面搭配資料欄位，並切換傳統清單／卡片清單，保留查詢、排序與分頁；點選卡片即可開啟同一筆紀錄。
- **無額外 AI API 費用**，不需串接 AI API，每月只要大約幾十美金的費用，即可無限制開發。

下載不同產業的 EXE，以瀏覽器操作，資料保存在本機；實際功能依各 ERP 規格而定。

介紹影片:
https://youtu.be/Ms7e-Ej4fIA

## 版權聲明

© 2026 Yi-Hu-Yueh. All rights reserved. 版權所有，保留一切權利。

本專案之原創程式、文件及相關素材受著作權保護。除法律另有規定或另有明確授權外，未經權利人事先書面同意，不得重製、修改、散布、再授權或作商業利用。第三方元件仍依其各自授權條款辦理。

---

## 實際操作畫面

以下以實際生成的 ERP 展示**平台本身新增或擴充的功能**，每個項目包含兩種不同的 UI 元件，各用一張圖片示範並水平並排，點選圖片可查看原尺寸。實際功能依各 ERP 規格而定。

### 1. 圖片卡片清單與看板｜圖像及狀態管理

**圖片卡片清單：** 以攝影器材商品示範，將圖片、商品名稱、編號、品牌、型號、售價與庫存等資料整合在卡片上。可使用單張圖片或相簿第一張圖片作為封面，向下捲動瀏覽其他商品；點選卡片可開啟同一筆紀錄，並依權限檢視或編輯。

**看板（Kanban）：** 廣告設計案件依「待處理、設計中、客戶審稿、修改中、已完成、已取消」分欄顯示。將卡片從「客戶審稿」拖至「修改中」，即可更新同一筆案件的狀態與兩欄張數；點選卡片可展開案件明細，也可使用卡片上的狀態選單與「移動」按鈕。

<table>
  <tr>
    <th width="50%">圖片卡片清單：封面與商品資料一起呈現</th>
    <th width="50%">看板：拖曳卡片改變案件狀態</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-card-list-image.jpg"><img src="assets/screenshots/00-card-list-image.jpg" alt="圖片卡片清單：攝影鏡頭、補光燈與腳架的相簿封面及商品欄位" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-kanban.jpg"><img src="assets/screenshots/00-kanban.jpg" alt="廣告設計案件看板：ADV013 已從客戶審稿移至修改中，兩欄張數同步更新為五筆與七筆" width="100%"></a></td>
  </tr>
</table>

### 2. 純文字卡片清單與行事曆｜資料及日期管理

**純文字卡片清單：** 未設定圖片時，直接以標題與欄位呈現卡片，不保留空白圖片區。與圖片卡片共用查詢、排序及分頁，可切換「傳統清單／卡片清單」，向下捲動查看其他紀錄。

**行事曆：** 美容美髮預約依日期顯示時間、服務、客戶、設計師與預約狀態，並以不同顏色區分狀態。可切換上個月／下個月、回到今天，同日預約較多時，可先查看當日全部紀錄，再點選預約開啟同筆紀錄；修改日期並儲存後，月曆會依新日期更新顯示。

<table>
  <tr>
    <th width="50%">純文字卡片清單：集中查看商品欄位</th>
    <th width="50%">行事曆：查看預約並調整日期</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-card-list-text.jpg"><img src="assets/screenshots/00-card-list-text.jpg" alt="純文字卡片清單：相機與鏡頭的商品名稱、編號、品牌、型號、售價與庫存，不保留空白圖片區" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-calendar.jpg"><img src="assets/screenshots/00-calendar.jpg" alt="美容美髮預約行事曆：依日期與預約狀態區分顏色，提供今天及月份切換" width="100%"></a></td>
  </tr>
</table>

上述商品、案件與預約均為虛構示範資料；商品圖片為本機原創合成示意。畫面及可用操作依各 ERP 的規格與權限呈現。

### 3. 多圖片相簿與條件式欄位｜圖片及欄位管理

**多圖片相簿：** 在「房屋物件維護」展開紀錄後，可分別管理「室內照片相簿」與「室外照片相簿」，新增圖片、調整順序或移除圖片。點選縮圖可放大檢視，並以「上一張／下一張」逐張瀏覽。

**條件式欄位：** 在「車輛維護」切換「動力類型」，燃油車顯示排氣量及油箱容量；電動車顯示電池容量及充電規格；油電混合車顯示排氣量、油箱容量與電池容量，版面隨選項即時調整。

<table>
  <tr>
    <th width="50%">多圖片相簿：室內、室外照片管理</th>
    <th width="50%">條件式欄位：依動力類型顯示適用欄位</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-image-album-grid.jpg"><img src="assets/screenshots/00-image-album-grid.jpg" alt="多圖片相簿：房屋物件的室內與室外兩個獨立相簿，可新增、調整順序及移除圖片" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-conditional-electric.jpg"><img src="assets/screenshots/00-conditional-electric.jpg" alt="條件式欄位：電動車顯示電池容量與充電規格，隱藏排氣量與油箱容量" width="100%"></a></td>
  </tr>
</table>

房屋範例為虛構資料；照片為公開授權的情境示意，並非該地址或同一實際房屋的實景。[圖片作者、授權及原始來源](assets/screenshots/IMAGE_CREDITS.md)。

### 4. 樹狀清單與甘特圖｜關聯及進度

**樹狀清單：** 以企業組織示範，將「事業群 → 部門 → 員工」的實際隸屬關係逐層展開。可個別展開／收合，或使用「全部展開／全部收合」，點選節點查看資料明細。

**甘特圖：** 營造工程示範包含 3 個專案、24 筆施工任務，依專案分組呈現預計施工期間。可切換「日／週／月」，搭配今天標記及捲動瀏覽，掌握任務安排；點選任務可查看詳細資料。

樹狀清單與甘特圖均提供唯讀檢視，資料仍透過原有維護作業新增或修改。上述組織及工程資料為虛構示範資料。

<table>
  <tr>
    <th width="50%">樹狀清單：展開多層資料關聯</th>
    <th width="50%">甘特圖：查看施工期間與進度</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-tree.jpg"><img src="assets/screenshots/00-tree.jpg" alt="樹狀清單：事業群、部門與員工的多層資料關聯，可逐層展開及收合" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-gantt.jpg"><img src="assets/screenshots/00-gantt.jpg" alt="甘特圖工程進度：依專案分組顯示施工任務，支援日、週、月切換及今天標記" width="100%"></a></td>
  </tr>
</table>

### 5. 雙清單與三層主從｜關聯資料管理

**雙清單：** 透過「可選資料／已選資料」左右清單，多筆移入、移出關聯資料，並可分別搜尋與分頁。

**三層主從：** 空拍工程委託單 → 空拍任務 → 飛行執行紀錄，在同一個作業畫面依序查看三層資料。

<table>
  <tr>
    <th width="50%">雙清單：選取及移入、移出資料</th>
    <th width="50%">三層主從：依序查看單據與明細</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-dual-list.jpg"><img src="assets/screenshots/00-dual-list.jpg" alt="雙清單關聯選取：設備與適用零件的可選資料及已選資料" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/01-three-level.jpg"><img src="assets/screenshots/01-three-level.jpg" alt="三層主從單據：空拍工程委託單、空拍任務與飛行執行紀錄" width="100%"></a></td>
  </tr>
</table>

### 6. 開窗與統計圖表｜資料帶回及分析

**開窗多欄帶回：** 選取無人機設備，一次帶回品牌、型號、飛行規格與實際每小時收費。

**統計圖表：** 依業務資料彙總銷售金額，以長條圖與圓餅圖呈現排名及占比。

<table>
  <tr>
    <th width="50%">開窗選取：多個欄位一次帶回</th>
    <th width="50%">統計圖表：呈現排名及占比</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/02-lookup.jpg"><img src="assets/screenshots/02-lookup.jpg" alt="開窗多欄帶回：選取無人機設備並確認帶回" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/03-statistics.jpg"><img src="assets/screenshots/03-statistics.jpg" alt="自動生成的統計圖表：樂器銷售金額排名與占比" width="100%"></a></td>
  </tr>
</table>
