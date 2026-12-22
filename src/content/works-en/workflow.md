---
title: Workflow Improvement and Automation
category: project
order: 4
featured: true
visibility: public
detail: true
topics:
  - Information design
  - Data reuse
  - Tool integration
  - Working with AI
problems:
  - flow
summary: First mapped where data comes from and which tasks use it. Then used formulas and linked sheets to reduce repeated upkeep, while keeping the document output that is needed.
challenge: Business records, statistics, work logs, and documents use the same information, but it was kept in many places and checked again and again.
decision: Redesigned how data is sourced and used, with formulas and linked sheets, while keeping the input method colleagues know and the documents and print formats they need.
delivered: "Completed four stages of improvement, and the new administration system is live. Data can be reused across workflows to produce reports, charts, and search information. One business statistics task went from several hours to about one hour or less (a rough estimate from actual work)."
boundary: The code of the management website was mainly written with AI. This does not mean every system syncs automatically. The original internal forms and real business data are not shown.
inUse: "About five colleagues in the office use the related business forms. The new management website went live in December 2026. I maintain it and keep adjusting it based on real use."
role: I noticed repeated work in the workflow, designed how data is linked and how documents are handled, and decided the system functions and statistics rules. I built the management website with AI, and tested, accepted, and adjusted it in stages.
related: []
contexts: {}
blocks:
  - type: narrative
    id: repeated-records
    title: "Why was the same business record organized again and again?"
    markdown: |-
      The data for one course appears in business records, work logs, statistics, and reports. At first these files were not linked. When one item changed, I might have to edit five or six places. If I missed one, the numbers did not match.
  - type: narrative
    id: reusable-records
    title: "Fill in the data once, then keep using it"
    markdown: |-
      I started from the existing Excel files and used formulas so that sheets could refer to data already filled in. Later I moved to Google Sheets and added cross-sheet links, so work logs and statistics could use the business records directly.
  - type: gallery
    id: excel-records-image
    layout: pair
    images:
      - src: /images/workflow/excel-records.png
        approved: true
        preview: false
        alt: Anonymized remake of the first-stage Excel business execution record, showing columns such as course, service, and fee. The text in the image is in Chinese.
        caption: "First-stage interface, anonymized remake for illustration: business records organized in Excel sheets. The text in the image is in Chinese."
        ratio: natural
        fit: contain
      - src: /images/workflow/sheets-records.png
        approved: true
        preview: false
        alt: Anonymized remake of the second-stage Google Sheets business records, showing category columns and sheets for different uses. The text in the image is in Chinese.
        caption: "Second-stage interface, anonymized remake for illustration: business columns organized in Google Sheets, so that different tasks can use them. The text in the image is in Chinese."
        ratio: natural
        fit: contain
  - type: narrative
    id: keep-familiar-input
    title: "No forced change of tools. Let the data move to the next step"
    markdown: |-
      I built a management website with AI help, and at first I wanted my colleague to enter records there. But the colleague who keeps the records was more used to Google Sheets. So I kept that way of entering data, and let the website handle search, statistics, and charts.

      Based on a rough estimate from actual work, preparing statistics for reports went from several hours to about one hour or less.
  - type: gallery
    id: management-interface-image
    layout: single
    images:
      - src: /images/workflow/management-interface.png
        approved: true
        preview: false
        alt: Anonymized remake of the third-stage management website, showing business record search, categories, and navigation. The interface text in the image is in Chinese.
        caption: "Third-stage interface, anonymized remake for illustration: the management website offers search and organized information for business records. The interface text in the image is in Chinese."
        ratio: natural
        fit: contain
  - type: narrative
    id: rebuild-system
    title: "From something I could run, to something colleagues can maintain"
    markdown: |-
      The functions of the old version were added one by one, and even small changes often had to come to me. So I organized the needs again and built a fourth-stage administration system, which went live in December 2026. Staff, options, and email templates can be changed on the website, and it includes a user guide and a weekly automatic backup.

      The code was mainly written by AI. I worked out the workflow, decided the functions and statistics rules, and tested and accepted the work in stages.
  - type: gallery
    id: system-home-image
    layout: single
    images:
      - src: /images/workflow/system-home.webp
        approved: true
        preview: false
        alt: "Home page of the fourth-stage administration system in a notebook style, showing links to each function and this week's schedule. The interface text in the image is in Chinese."
        caption: "Fourth-stage interface, shown with demo data and with the organization name and logo replaced: the home page brings together the work links and this week's schedule. The interface text in the image is in Chinese."
        ratio: natural
        fit: contain
  - type: narrative
    id: connected-week
    title: "Enter a booking once, use it through the whole week"
    markdown: |-
      The same booking list is used for weekly meeting notes, the team calendar, pre-visit notices, and the monthly calendar. A person still confirms before any email is sent or the calendar is updated.
  - type: gallery
    id: system-meeting-image
    layout: single
    images:
      - src: /images/workflow/system-weekly-meeting.webp
        approved: true
        preview: false
        alt: "Weekly meeting page of the fourth-stage system, showing task assignments and the course booking list. The interface text in the image is in Chinese."
        caption: "Fourth-stage interface, shown with demo data: the weekly meeting page keeps task assignments and course bookings together. The names of people and groups are made up. The interface text in the image is in Chinese."
        ratio: natural
        fit: contain
  - type: narrative
    id: trusted-numbers
    title: "Numbers are easier to trust when you can trace them"
    markdown: |-
      Colleagues fill in Google Sheets as before, and the website reads the data with one update button. There is no more monthly download and upload. The main numbers can be opened to see which sessions they come from, and the charts can go straight into reports.
  - type: gallery
    id: system-statistics-image
    layout: single
    images:
      - src: /images/workflow/system-statistics.webp
        approved: true
        preview: false
        alt: "Statistics page of the fourth-stage system, showing charts of yearly target progress and a table of services by type. The interface text in the image is in Chinese."
        caption: "Fourth-stage interface, all numbers are made up: the yearly progress charts can be used directly in reports, and the numbers in the table can be traced to their sessions. The interface text in the image is in Chinese."
        ratio: natural
        fit: contain
  - type: narrative
    id: leave-documents
    title: "Leave forms are still required, but no need to refill each one"
    markdown: |-
      Leave data is kept in one place in Excel. After the substitute and dates are checked, Word mail merge produces the forms in a batch, keeping the formal format and the manual checks.
  - type: gallery
    id: leave-mail-merge
    layout: single
    images:
      - src: /images/workflow/leave-mail-merge.webp
        approved: true
        preview: false
        alt: Anonymized example of a leave form. It keeps merge fields such as name, reason, type of leave, and start and end time, and it contains no real personal data. The form text is in Chinese.
        caption: "Anonymized example of the merge fields in a leave form: the formal form format is kept, and fields such as name, reason, and start and end time are filled in from the organized data. The form text in the image is in Chinese."
        ratio: natural
        fit: contain
detailIntro:
  title: Workflow Improvement and Automation
  subtitle: From filling in the same records again and again, to letting the data feed work logs and reports
  introduction: The same data used to be filled in again for records, logs, and reports. I started with linked spreadsheets and worked step by step toward an administration system, so data entered once can keep being used, while colleagues keep the input method they know.
---
