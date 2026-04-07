# 📄 Instant Doc Viewer

A lightweight, browser-based document previewer for `.docx` and `.pdf` files. No installation, no login, no backend — just drag and drop.

🔗 **Live Site:** [instant-doc-viewer.netlify.app](https://instant-doc-viewer.netlify.app/)

---

## ✨ Features

* Drag and drop any `.docx` or `.pdf` file to preview instantly
* Drop a new file anytime to reload — no refresh needed
* Works entirely in the browser — files never leave your device
* PDF: full native preview with zoom, scroll, and page navigation
* DOCX: renders fonts, tables, headings, bold, italic, and spacing
* Zero dependencies to install — single `index.html` file
* Clean minimal UI with green icon in browser tab

---

## 🚀 How to Use

1. Open the site
2. Drag your `.docx` or `.pdf` file into the drop zone
3. Preview appears instantly
4. When a new version is downloaded → drag again → updates automatically

---

## 🛠 Tech Used

* Plain HTML, CSS, JavaScript — no frameworks
* [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) — renders `.docx` files with Word-like formatting
* [JSZip](https://stuk.github.io/jszip) — required by docx-preview to unzip `.docx` files
* Native browser PDF viewer via `iframe` + `createObjectURL`
* Hosted on [Netlify](https://netlify.com/)

---

## 📁 Project Structure

```
instant-doc-viewer/
│
├── index.html      # Entire app — one file, no build step
└── README.md       # This file
```

---

## 🔧 Run Locally

No setup needed — just open `index.html` in any browser:

```bash
git clone https://github.com/janakirao4701/instant-doc-viewer.git
cd instant-doc-viewer
# double click index.html or open in browser
```

---

## ⚠️ Known Limitation

DOCX files without explicit page breaks render as one continuous page. For best results with multi-page documents, export your Word file as PDF before dropping — PDF always shows correct pages with full formatting.

---

## 📌 Why This Exists

When generating multiple versions of a resume or document, you normally have to close the file in Word or LibreOffice, download the new version, and reopen it every time. This tool solves that — just drag the new file in and it updates instantly. No closing, no permissions, no friction.

---

## 📄 License

MIT — free to use, modify, and share.
