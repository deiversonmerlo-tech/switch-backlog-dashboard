# 🎮 Nintendo Switch Backlog Catalog & Dashboard

A **Local-First**, zero-dependency web dashboard built to catalog, filter, and manage a Nintendo Switch game backlog directly from a local directory—requiring no backend server, cloud storage, or software installation.

🔗 **[Access the Live Dashboard here](https://github.io)**

![Dashboard Preview](preview.png)

---

## 🎯 Business Context & Architectural Decisions

### The Problem
Managing a growing local library of game files (`.nsp`, `.nsz`, `.xci`) along with key decision-making metadata—such as genre, estimated completion time (HowLongToBeat), and playthrough status—without relying on manual spreadsheets that quickly become outdated or paid cloud services.

### The Technical Pivot (Trade-offs)
1. **Initial Approach (Discarded):** Local PowerShell script integrated with a Google Apps Script / Google Sheets webhook. This introduced network latency, external dependencies, corporate proxy friction, and unnecessary exposure of local file metadata.
2. **Adopted Solution (Current):** A **Single-File Web Application** (`HTML5` + `CSS3` + `Vanilla JS`) running natively in the browser, leveraging the **File System Access API** for direct directory scanning and **LocalStorage** for instant client-side persistence.

### Key Architectural Benefits
* **Privacy by Design:** Zero file names, directory paths, or usage data ever leave the user's machine.
* **Zero Infrastructure Cost:** 100% static, serverless, client-side architecture.
* **High Portability:** Runs offline on any modern machine with a Chromium-based browser.

---

## ✨ Key Features

* **Direct Directory Sync:** Automated scanning of local files and nested subdirectories via `window.showDirectoryPicker()`, using Regular Expressions (Regex) to sanitize file names by stripping technical tags (`[NSZ]`, `[NSP]`, etc.).
* **Recursive Metadata Extraction:** Automatically captures the file's real creation/addition timestamp (`lastModified`), safely skipping hidden OS system files (`desktop.ini`, `Thumbs.db`).
* **Multi-Select Dynamic Filtering:** Dynamically parses registered genres into interactive filter tags (`chips`), organized inside a collapsible sidebar with independent scrolling for clean UX.
* **Smart Bi-Directional Sorting:** Clickable column headers (`▲` / `▼`) supporting alphabetical sorting, chronological date sorting, and numeric parsing for estimated playtime hours.
* **Automated "New" Indicator:** Dynamically highlights titles added within the last 15 days with a `NEW` badge.
* **Inline Editing & Data Export:** Instant status updates (*Pending, Playing, Completed, Dropped*) and one-click `.csv` export compatible with Excel and BI tools.

---

## 🛠️ Tech Stack

* **Core:** HTML5, CSS3 (CSS Grid, Flexbox, Custom Scrollbars, native `<details>` accordions), JavaScript (ES6+).
* **Browser Native APIs:** `File System Access API`, `Web Storage API (localStorage)`, `Blob API`.

---

## 🚀 How to Run

1. Open the [live version via GitHub Pages](https://github.io) or download `index.html`.
2. Launch it in any Chromium-based browser (**Google Chrome**, **Microsoft Edge**, or **Brave**).
3. Click **📂 Sincronizar Pasta** (*Sync Folder*), select your local directory, and grant read permission.

---

## 🗺️ Roadmap

* [ ] Executive KPI header panel (Total backlog hours remaining, completion rate %, and status breakdown).
* [ ] Full state backup & restore functionality via `.json` export/import.
* [ ] Optional integration with public gaming APIs (e.g., RAWG) for automated metadata enrichment on newly added titles.

---

## 👨‍💻 Author

Developed by **Deiverson Merlo** — Technical Project Manager  
🔗 [GitHub](https://github.com) | 💼 [LinkedIn](https://www.linkedin.com/in/deiverson-merlo/)
