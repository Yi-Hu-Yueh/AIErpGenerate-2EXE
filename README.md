# 白話需求，打造自己的 Web ERP

本儲存庫的 EXE，皆由 **AIErpGenerator-NoApiCall** 產生。透過 AI 理解白話需求，建立 Web ERP，並匯出獨立 Windows EXE。

- **不必寫程式**：以白話描述需求，建立自己的業務系統。
- **快速生成作業**：影片展示包含百項維護作業的 ERP。
- **彈性調整需求**：透過生成平台擴充作業與欄位，保留既有資料。
- **平台本身的修改，擴充容易、彈性十足。** 例如以下真實案例：
    - **a. 三層主從管理：** 平台完成後，新增主檔、次檔、次次檔。GPT 交給 Codex 兩次任務，共花 40 分鐘完成。
    - **b. 開窗多欄帶回：** 平台完成後，新增開窗選取、多個欄位一次帶回。GPT 交給 Codex 兩次任務，共花 40 分鐘完成。
    - **c. 雙清單關聯選取：** 平台完成後，新增「可選資料／已選資料」左右清單，可多筆移入、移出，並各自搜尋與分頁。
- **多圖片相簿管理**：同一筆資料可配置多個獨立相簿，支援縮圖瀏覽、點選放大及上一張／下一張切換，也可新增、調整順序或移除圖片。
- **條件式欄位自動切換**：依目前選項即時顯示適用欄位，並自動重新排列版面。例如切換車輛動力類型，即可顯示對應的燃油或充電欄位。
- **樹狀清單展開關聯**：依實際資料關聯逐層展開，清楚查看事業群、部門、員工等階層，支援全部展開／收合與唯讀明細。
- **甘特圖掌握進度**：依專案分組呈現任務起訖日期，支援日、週、月切換、今天標記與捲動瀏覽。
- **統計圖表分析**：自動計算、彙總，清楚掌握營運數據。
- **無額外 AI API 費用**，不需串接 AI API，每月只要大約幾十美金的費用，即可無限制開發。

下載不同產業的 EXE，以瀏覽器操作，資料保存在本機；實際功能依各 ERP 規格而定。

介紹影片:
https://youtu.be/Ms7e-Ej4fIA

## 版權聲明

© 2026 Yi-Hu-Yueh. All rights reserved. 版權所有，保留一切權利。

本專案之原創程式、文件及相關素材受著作權保護。除法律另有規定或另有明確授權外，未經權利人事先書面同意，不得重製、修改、散布、再授權或作商業利用。第三方元件仍依其各自授權條款辦理。

---

## 實際操作畫面

以下為實際生成 ERP 的操作截圖，每個項目以兩張圖片水平並排，點選圖片可查看原尺寸。實際功能依各 ERP 規格而定。

### 1. 多圖片相簿｜房屋物件與照片瀏覽

在「房屋物件維護」展開紀錄後，可分別管理「室內照片相簿」與「室外照片相簿」。每個相簿保留各自的圖片與排列順序，支援新增、前後移動及移除；點選縮圖即可放大檢視，以「上一張／下一張」逐張瀏覽，並顯示目前張數。

<table>
  <tr>
    <th width="50%">展開紀錄：室內、室外兩個獨立相簿</th>
    <th width="50%">點選放大：上一張／下一張與目前張數</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-image-album-grid.jpg"><img src="assets/screenshots/00-image-album-grid.jpg" alt="房屋物件維護：室內五張與室外三張照片分屬兩個獨立相簿，可新增、調整順序及移除圖片" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-image-album-viewer.jpg"><img src="assets/screenshots/00-image-album-viewer.jpg" alt="房屋相簿放大檢視：顯示第一張共五張，可使用上一張與下一張切換照片" width="100%"></a></td>
  </tr>
</table>

本例為虛構房屋資料；照片為公開授權的情境示意，並非該地址或同一實際房屋的實景。[圖片作者、授權及原始來源](assets/screenshots/IMAGE_CREDITS.md)。

### 2. 條件式欄位｜動力類型切換

在「車輛維護」切換「動力類型」，燃油車顯示排氣量及油箱容量；電動車改為顯示電池容量及充電規格。油電混合車則顯示排氣量、油箱容量與電池容量，版面隨選項即時調整。

<table>
  <tr>
    <th width="50%">燃油車：排氣量、油箱容量</th>
    <th width="50%">電動車：電池容量、充電規格</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screenshots/00-conditional-fuel.jpg"><img src="assets/screenshots/00-conditional-fuel.jpg" alt="條件式欄位燃油車：顯示排氣量與油箱容量，隱藏電池容量與充電規格" width="100%"></a></td>
    <td width="50%" valign="top"><a href="assets/screenshots/00-conditional-electric.jpg"><img src="assets/screenshots/00-conditional-electric.jpg" alt="條件式欄位電動車：顯示電池容量與充電規格，隱藏排氣量與油箱容量" width="100%"></a></td>
  </tr>
</table>

### 3. 樹狀清單與甘特圖｜關聯及進度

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

### 4. 雙清單與三層主從｜關聯資料管理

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

### 5. 開窗與統計圖表｜資料帶回及分析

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
