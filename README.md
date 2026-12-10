# OmniConvert — Universal All-in-One Client-Side File Converter

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Privacy First](https://img.shields.io/badge/Privacy-100%25%20Client--Side-brightgreen.svg)](#privacy--security)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Mobile%20%7C%20Desktop-informational.svg)](#usage)

**OmniConvert** is a free, privacy-first, 100% browser-based universal file conversion suite. It processes **Images, PDFs, Spreadsheets & Data, Audio/Video, ZIP Archives, and Developer Encoding/Text utilities** directly inside the user's browser without uploading files to any external server.

---

## Author & Ownership

- **Project Owner & Creator:** `[ඔබේ නම / GitHub Username මෙතැනට ඇතුළත් කරන්න]`
- **Copyright Notice:** Copyright (c) 2026 `[ඔබේ නම / GitHub Username මෙතැනට ඇතුළත් කරන්න]`
- **Repository License:** **MIT License** (Added via GitHub *Add license* option)

> **Ownership Note:** This repository, its UI architecture, tool orchestration logic, and client-side workflows belong to the project owner listed above, distributed under the terms of the [MIT License](LICENSE). Third-party open-source libraries loaded via CDN retain their respective original licenses.

---

## Privacy & Security

- **Zero Server Uploads:** All file conversions run locally in your browser using HTML5 Canvas, Web Audio API, MediaRecorder, and client-side JavaScript/WebAssembly libraries.
- **Data Confidentiality:** Sensitive documents, personal photos, spreadsheets, and credentials never leave your device.
- **Responsive Design:** Built with a mobile-first layout, slide-out navigation drawer, desktop hover dropdowns, system/manual Light & Dark mode support, and ad slot placeholders for desktop and mobile viewports.

---

## Supported Conversion Categories & Tools

### 1. Image Conversions
- **Standard Formats:** Convert between `JPG`, `PNG`, `WEBP`, `BMP`, and `ICO` (64×64 favicon) with adjustable quality.
- **Modern & Apple Formats (HEIC/HEIF):** Convert iPhone `.heic` / `.heif` photos into `JPG`, `PNG`, or `WEBP` via `heic2any`.
- **Next-Gen Formats (AVIF):** Work with `AVIF` and standard raster formats.
- **Vector to Raster (SVG):** Convert `.svg` vector graphics to `PNG`, `JPG`, or `WEBP` at custom pixel dimensions (`width × height`).
- **Image Optimization:** Adjust compression quality, resize width while keeping aspect ratio, or apply a centered `1:1` square crop.

### 2. PDF & Document Operations
- **Images to PDF:** Combine multiple `JPG`, `PNG`, or `WEBP` files into a multi-page A4 PDF (Portrait/Landscape, configurable margins) via `jsPDF`.
- **PDF to Images:** Render PDF pages into individual `JPG` or `PNG` images at `1.5x` or `2.5x` scale via `PDF.js`.
- **Text / Web to PDF:** Convert Markdown (`.md`), HTML, or Plain Text into a downloadable PDF document.
- **PDF Manipulation:** Merge multiple PDFs, split/extract specific pages or ranges (e.g., `1-3, 5`), rotate pages `90°` clockwise, and add diagonal watermarks + page numbers via `PDF-Lib`.
- **OCR (Image / Scanned PDF to Text):** Extract editable text from images or scanned PDFs directly in the browser via `Tesseract.js`.

### 3. Data & Spreadsheet Conversions
- **Spreadsheets:** Convert between Excel (`XLSX`, `XLS`), `CSV`, and `TSV` via `SheetJS (xlsx)`.
- **Developer Data Formats:** Convert between `JSON` arrays and `CSV` or `Excel (XLSX)`.
- **Markup & Config Formats:** Convert between `JSON`, `YAML`, and `XML` (from file upload or direct text input) via `js-yaml` and browser DOM/JSON utilities.
- **Web Tables Generator:** Turn `CSV`, `JSON`, or `Excel` data into semantic HTML `<table>` markup.

### 4. Audio & Video Conversions
- **Video to Audio (Extract):** Extract audio tracks from video files into `MP3` (via `lamejs`) or uncompressed `WAV` using the Web Audio API.
- **Video Format Conversions:** Record/transcode video streams in-browser into `WEBM` or `MP4` containers.
- **Video to Animation (GIF):** Capture video frames and render animated `.gif` files (custom width and capture duration) via `gif.js`.
- **Audio Format Conversions:** Convert audio files between `MP3` and `WAV`.
- **Media Editing (Trim & Compress):** Trim start/end timestamps in seconds and adjust output bitrate.

### 5. Archive & Compression Files
- **Create ZIP Archive:** Bundle multiple files into a compressed `.zip` archive with configurable DEFLATE compression levels (`1–9`) via `JSZip`.
- **Extract Archive:** Unpack `.zip` archives and download extracted files individually or all together.
- **Archive Repackage & Recompress:** Re-pack archives into a clean standard `.zip` file.

### 6. Text, Code & Encoding
- **Base64 Encoding & Decoding:** Encode files/images to Base64 Data URIs, encode text to Base64, or decode Base64 strings back into text or downloadable files.
- **Web & Markdown Converter:** Convert Markdown to HTML (via `marked`) or convert basic HTML elements back into Markdown.
- **Developer Utilities:** Format (prettify) or minify `JSON`, `URL Encode/Decode`, and decode `JWT` headers and payloads.
- **QR Code Generator:** Generate customizable QR codes (`256×256` or `512×512`, custom foreground color) from text, URLs, or Wi-Fi strings and export as `PNG` or `SVG` via `QRCode.js`.

---

## Tech Stack & Dependencies

- **Frontend & Styling:** HTML5, Tailwind CSS (with `class`-based Dark Mode), Inter & JetBrains Mono fonts, Lucide Icons.
- **Client-Side Libraries (loaded via CDN):**
  - `heic2any` — HEIC/HEIF decoding
  - `pdf-lib`, `jspdf`, `pdf.js` — PDF creation, rendering, merging, splitting, watermarking
  - `tesseract.js` — Browser OCR
  - `xlsx` (SheetJS), `PapaParse`, `js-yaml` — Spreadsheets, CSV/TSV, JSON/YAML
  - `lamejs`, `gif.js` — MP3 encoding & animated GIF generation
  - `jszip` — ZIP archive creation & extraction
  - `marked`, `qrcodejs` — Markdown rendering & QR code generation

---

## Getting Started & Usage

1. **Clone or Download the Repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Open in a Browser:**
   Open the HTML file directly in any modern web browser (Chrome, Edge, Firefox, Safari) or serve it with any static web server (such as VS Code Live Server, `npx serve`, or GitHub Pages).
3. **Select a Tool & Convert:**
   - Choose a category and conversion tool from the top navigation bar, mobile drawer, quick selector dropdown, or category cards.
   - Drag and drop files or paste text/code, adjust options, and click **Convert Now**.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.
