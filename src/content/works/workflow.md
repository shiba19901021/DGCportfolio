---
title: 工作流程改善與自動化
category: project
order: 4
featured: true
home:
  order: 4
  question: 明明是同一筆資料，為什麼要填好幾次？
  judgement: 重整資料來源與取用關係，減少重複維護，保留必要文件輸出。
  visual: data
  mediaLabel: 資訊與流程
visibility: public
detail: true
topics:
  - 資訊設計
  - 資料重用
  - 工具整合
  - AI 協作
problems:
  - flow
summary: 先整理資料從哪裡產生、由哪些工作取用，再用公式與跨表連動減少重複維護，保留必要的文件輸出。
challenge: 業務紀錄、統計、工作日誌與文件使用相同資訊，卻分散維護並反覆核對。
decision: 重新設計來源與取用關係，運用公式及跨表連動，同時保留同事熟悉的輸入方式，以及需要的文件與列印格式。
delivered: "完成四個階段的改善，新版行政管理系統已上線；資料能跨流程重複使用，產生報表、圖表與查詢資訊；其中一項業務統計由數小時縮短至約一小時內（依實際作業概略估計）。"
boundary: 管理網站的程式主要由 AI 協作撰寫，不代表所有系統全自動同步；不公開原始內部表單或真實業務資料。
inUse: "辦公室約五位同事使用相關業務表單，新版管理網站於 2026 年 12 月上線，由我維護，並依實際使用持續調整。"
role: 主動發現工作流程中的重複作業，設計資料連動與文件處理方式，決定系統功能與統計規則，並透過 AI 協作製作管理網站，分階段測試、驗收與調整。
related: []
contexts: {}
blocks:
  - type: narrative
    id: repeated-records
    title: "同一筆業務資料，為什麼要整理好幾次？"
    markdown: |-
      同一場課程的資料，會出現在業務紀錄、工作日誌、統計與報告裡。早期各份檔案沒有連動，改一項資訊，可能得跟著修改五、六個位置；漏掉一處，數字就對不起來。
  - type: narrative
    id: reusable-records
    title: "先讓資料填一次，就能接著用"
    markdown: |-
      我從原有的 Excel 開始，用公式讓工作表引用已經填過的資料；後來轉到 Google Sheets，再加入跨表連動，讓日誌與統計直接取用業務紀錄。
  - type: gallery
    id: excel-records-image
    layout: pair
    images:
      - src: /images/workflow/excel-records.png
        approved: true
        preview: false
        alt: 第一階段 Excel 業務執行紀錄的匿名化重製示意，呈現課程、服務與費用等欄位
        caption: 第一階段介面匿名化重製示意：業務紀錄以 Excel 工作表整理。
        ratio: natural
        fit: contain
      - src: /images/workflow/sheets-records.png
        approved: true
        preview: false
        alt: 第二階段 Google Sheets 業務紀錄的匿名化重製示意，呈現分類欄位與不同用途的工作表
        caption: 第二階段介面匿名化重製示意：以 Google Sheets 整理業務欄位，供不同工作取用。
        ratio: natural
        fit: contain
  - type: narrative
    id: keep-familiar-input
    title: "不強迫換工具，讓資料往下一步走"
    markdown: |-
      我用 AI 協助製作管理網站，原本希望同事直接在網站輸入。但負責紀錄的同事更習慣 Google Sheets，所以我保留原本的輸入方式，由網站接手查詢、統計與圖表。

      依實際作業概略估算，報告所需的統計整理，由數小時縮短至約一小時內。
  - type: gallery
    id: management-interface-image
    layout: single
    images:
      - src: /images/workflow/management-interface.png
        approved: true
        preview: false
        alt: 第三階段管理網站的匿名化重製示意，呈現業務紀錄查詢、分類與管理導覽
        caption: 第三階段介面匿名化重製示意：管理網站提供業務紀錄查詢與資訊整理。
        ratio: natural
        fit: contain
  - type: narrative
    id: rebuild-system
    title: "從我能用，到同事也能維護"
    markdown: |-
      舊版功能是陸續加上去的，小小的調整也常得由我處理。因此我重新整理需求，做出第四階段的行政管理系統，2026 年 12 月上線。人員、選項與信件範本都能在網站上調整，並附有使用說明與每週自動備份。

      程式主要由 AI 撰寫；我負責釐清流程、決定功能與統計規則，再分階段測試與驗收。
  - type: gallery
    id: system-home-image
    layout: single
    images:
      - src: /images/workflow/system-home.webp
        approved: true
        preview: false
        alt: "第四階段行政管理系統的首頁示意，以手帳風格呈現各項功能入口與本週行程"
        caption: "第四階段介面，以示範資料呈現，單位名稱與標誌已替換：首頁整理各項工作入口與本週行程。"
        ratio: natural
        fit: contain
  - type: narrative
    id: connected-week
    title: "預約填一次，用在一整週的工作"
    markdown: |-
      同一份預約清單，接著用在週會紀錄、團隊日曆、行前通知與每月行事曆。寄信與更新日曆仍由人確認後才執行。
  - type: gallery
    id: system-meeting-image
    layout: single
    images:
      - src: /images/workflow/system-weekly-meeting.webp
        approved: true
        preview: false
        alt: "第四階段週會紀錄頁示意，呈現任務指派與課程預約清單"
        caption: "第四階段介面，以示範資料呈現：週會紀錄集中任務指派與課程預約，人名與單位皆為虛構。"
        ratio: natural
        fit: contain
  - type: narrative
    id: trusted-numbers
    title: "統計要能回頭查，數字才放心用"
    markdown: |-
      同事照常填寫 Google Sheets，網站按一次更新就能讀取，不必再每月下載、上傳。主要數字可以點開，查看由哪些場次加總而來，圖表也能直接放進報告。
  - type: gallery
    id: system-statistics-image
    layout: single
    images:
      - src: /images/workflow/system-statistics.webp
        approved: true
        preview: false
        alt: "第四階段數據統計頁示意，呈現年度目標達成率圖表與各類服務統計表"
        caption: "第四階段介面，數字皆為虛構：年度達成率圖表可直接取用到報告，表格數字可查看來源場次。"
        ratio: natural
        fit: contain
  - type: narrative
    id: leave-documents
    title: "假單仍然要交，但不用逐張重填"
    markdown: |-
      請假資料集中在 Excel 管理，核對代理人與日期後，以 Word 合併列印批次產生假單，保留正式格式與人工檢查。
  - type: gallery
    id: leave-mail-merge
    layout: single
    images:
      - src: /images/workflow/leave-mail-merge.webp
        approved: true
        preview: false
        alt: 請假單匿名化範例，保留姓名、請假事由、假別及起訖時間等合併列印欄位，不含真實個人資料。
        caption: 假單合併列印欄位的匿名化範例：保留正式表單格式，姓名、事由與起訖時間等欄位由整理好的資料帶入。
        ratio: natural
        fit: contain
detailIntro:
  title: 工作流程改善與自動化
  subtitle: 從重複填寫紀錄，到讓資料接著用在日誌與報告
  introduction: 同一筆資料，過去要在紀錄、日誌與報告裡重複填寫。我從試算表連動開始，一步步做到行政管理系統，讓資料填一次就能接著用，同時保留同事熟悉的輸入方式。
---
