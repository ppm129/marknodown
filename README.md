<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="128" />
</p>

<h1 align="center">MarkNoDown</h1>

<p align="center">
  <strong>All-in-One Modern Document, Diagram, Data Table, PDF &amp; Web Studio</strong>
</p>

<p align="center">
  <a href="https://github.com/ppm129/marknodown/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.2.3%20Latest-0ea5e9?style=for-the-badge&logo=windows" alt="Download Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Size-83.1%20MB-10b981?style=for-the-badge" alt="Installer Size" />
  <img src="https://img.shields.io/badge/Language-EN%20%7C%20TH-6366f1?style=for-the-badge" alt="Bilingual EN/TH" />
  <img src="https://img.shields.io/badge/Auto--Update-Enabled-f59e0b?style=for-the-badge" alt="Auto-Update Enabled" />
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp; <a href="#ภาษาไทย"><strong>ภาษาไทย</strong></a>
</p>

---

# English

> **Note:** This repository distributes installer packages (`MarkNoDown-Setup-*.exe`), in-app auto-update metadata (`latest.yml`, `.blockmap`), and documentation only. **No application source code is published here.**

## Download Latest

- **Latest Release:** [`v1.2.3` (2026-12-25)](https://github.com/ppm129/marknodown/releases/tag/v1.2.3)
- **Installer:** `MarkNoDown-Setup-1.2.3.exe` (**83.12 MB** / `87,158,395 bytes`)
- **Auto-Update:** Existing installations (`v1.1.0` – `v1.2.2`) can update directly to `v1.2.3` from inside the app via **MarkNoDown Logo → Help → Check for Updates...** or the automatic update banner (verified with SHA-512).

## What's New in v1.2.3

- **Split Tabs Across All File Types:**
  - Combine any two tabs (`.md`, `.html`, `.pdf`, `.csv`, `.tsv`, `.txt`, or Web) inside a single tab.
  - Switch between **Left-Right** and **Top-Bottom** layouts, swap panes, drag the center divider (`20%`–`80%`), and unsplit back to individual tabs instantly.
- **Full HTML Support (Isolated Preview, Lossless In-Place Editing & HTML ↔ Markdown Conversion):**
  - Opens `.html` / `.htm` files in **Preview** mode by default inside an isolated sandboxed `WebContentsView`, so CSS, SVG, Mermaid, charts, and diagram **Zoom `+/-` & Fullscreen** controls work just like a standalone browser.
  - Clicking **Edit** edits text and formatting **in place inside the live document**, keeping all diagrams, SVGs, images, `<style>`, `<script>`, and embedded objects intact (complex objects are automatically locked and temporary edit attributes are stripped on save).
  - Includes offline lossless **HTML → Markdown** (preserving diagrams, tables, code, and structure) and **Markdown → HTML** conversion.
- **Built-in PDF Reader, Clean Thai/Unicode Copy & Reliable Fullscreen Exit:**
  - Native Chromium PDF viewer with Split Tabs support and a right-click context menu: `Copy (Clean Text)`, `Copy Raw Text`, `Select All`, `Zoom In/Out/Reset`, `Print PDF...`, `Show in File Explorer`, `Open with Default App`, and `Copy File Path`.
  - Fixes garbled Thai PDF text copy: legacy PUA font glyphs (`U+F700–U+F71A`), decomposed `SARA AM`, doubled `เเ` → `แ`, inverted vowel/tone ordering, and **Chromium/PDFium bold Thai duplicate-cluster & false line-break echoes** across both `Ctrl+C` (including the PDF viewer extension child) and editor paste.
  - Reliable fullscreen exit using **`Esc`**, **`F11`**, or right-click **`Exit Fullscreen (Esc / F11)`** across PDF, HTML, and Web views.
- **Interactive CSV & TSV Table Viewer & Editor:**
  - Opens `.csv` and `.tsv` files in read-only **Preview** table mode first (sticky header row, row numbers, draggable column resize, and `Ctrl+F` search highlight).
  - Click **Edit** for full cell and table editing: Undo/Redo, insert/delete rows & columns, numeric/locale sort `A→Z` / `Z→A`, multiline cell editing, keyboard navigation (`Tab`/`Shift+Tab`/`Enter`/`Arrow`), and a cell right-click menu (raw Editor/Split mode is also available).
- **Markdown Table Manager & Crisp Gridlines:**
  - Resizable columns, add/remove rows & columns, merge/split cells, header toggle, row density (`S/M/L`), and sharp borders in both Light & Dark modes.
- **Streamlined Toolbar, Per-Button Overflow & Complete Tab Badges:**
  - Compact **`New ▾`** dropdown (Markdown or Website) removes redundant buttons to maximize workspace area.
  - Format bars (Markdown, HTML, TXT) calculate available space **per individual button**, keeping the maximum number of tools visible before collapsing only the remaining ones into `⋯` / `⋮`.
  - Every tab displays its file-type badge or website icon: **`MD`**, **`HTML`**, **`PDF`**, **`CSV`**, **`TSV`**, **`TXT`**, **`LOG`**, and live website favicons.
- **Deterministic Lazy Chunk Loading:**
  - Uses deterministic filenames (`mermaid.core.js`) to prevent stale-hash `Failed to fetch dynamically imported module` errors while keeping lazy loading and low memory usage.
- **Windows File Explorer Right-Click Integration:**
  - Per-user (`HKCU`, no Administrator UAC required) `"Open with MarkNoDown"` context menu & file associations for all 11 supported extensions (`.md`, `.markdown`, `.mdown`, `.mkd`, `.html`, `.htm`, `.pdf`, `.txt`, `.log`, `.csv`, `.tsv`).

## All Features

| Category | Capabilities |
|:---|:---|
| **Markdown & Block Editing** | Opens in **Preview** mode with live **Visual Preview Edit** and **Source / Split Editor** (CodeMirror 6), **`/` Slash Menu** (32 commands), 4-size **Toggle** blocks (`Normal`, `H1`, `H2`, `H3`), international multi-level lists (`• → ◦ → ▪`, `1. → a. → i.`), drag 6-dot handles to reorder single or multiple blocks, 17-option **Turn Into** menu, and full keyboard shortcuts. |
| **Diagrams & Math** | Supports **Mermaid v11** (Flowchart, Sequence, ER, Gantt, Mindmap, C4, Sankey, XY, Block, etc.), **Graphviz (DOT/WASM)**, **Nomnoml**, **PlantUML**, and **KaTeX** math, with inline Zoom `+/-` and Fullscreen viewing both inside the app and in exported HTML files. |
| **Tables & Data (MD / CSV / TSV)** | **Markdown Table Manager** (resizable columns, insert/delete rows & columns, merge/split cells, row density) and interactive **CSV / TSV Table Viewer & Editor** (RFC 4180, Preview first → click Edit, sorting, column resize, Undo/Redo, right-click menu). |
| **HTML & PDF** | Open and edit `.html`/`.htm` files while keeping diagrams, images, SVGs, and styles intact; lossless offline **HTML ↔ Markdown** conversion; built-in **PDF Reader** with clean Thai/Unicode copy, print, zoom, right-click menu, and `Esc`/`F11` fullscreen exit. |
| **Plain Text & Offline Converter** | Open `.txt` and `.log` files with Word Wrap, case changes, trim whitespace, remove blank lines, sort/dedupe lines, and offline rule-based `.txt` → `.md` conversion (no AI required). |
| **Universal Web Browser** | Open any `http://` / `https://` website or `localhost` server in multiple tabs, compact single-row URL bar (`Ctrl+L`), real website favicons, `target="_blank"` new-tab handling, immediate native Save/Browse download dialogs (no blank popups), shared login session across tabs, and native OAuth/SSO popups. |
| **Split Tabs & Workspace** | Combine any 2 tabs across all file types (Left-Right / Top-Bottom), drag to reorder tabs, right-click tab file management, **Session Restore** (reopens tabs and unsaved drafts after restart), independent **Zoom Memory** (`60%`–`220%`) per file type, **Autosave**, and **Atomic Crash-Safe Save**. |
| **File Explorer & Google Drive** | Dual-pane **This PC / My Computer** sidebar (Quick Access, Drives, local folders, and automatic **Google Drive** detection) with create/rename/move-to-Recycle-Bin, drag-and-drop to open, **Outline TOC**, **Recent Files**, and `"Open with MarkNoDown"` in File Explorer. |
| **Toolbar, Search & Export** | Dockable **Markdown / HTML / TXT** toolbars in 4 positions (**Top / Bottom / Right / 2-Row Floating**) with per-button overflow and collapse memory, **Find & Replace** (`Ctrl+F` / `Ctrl+H` + Regex), and **HTML** (interactive diagrams) / **PDF** export. |
| **Design, Language & Privacy** | Full bilingual **English / Thai** UI, **Light / Dark / System** themes tuned for WCAG 2.2 AA contrast, **DOMPurify + strict CSP**, isolated sandboxed `WebContentsView` (zero `preload` on Web/HTML/PDF), blocked WebUSB/HID/Serial access, small installer size, and low RAM footprint. |
| **Auto-Update & Feedback** | In-app auto-updater via GitHub Releases (`ppm129/marknodown`) with SHA-512 verification and built-in issue/feature request form under **Help**. |

## Installation & Auto-Update

1. **Fresh Install:** Download `MarkNoDown-Setup-1.2.3.exe` from [Releases (Latest)](https://github.com/ppm129/marknodown/releases/latest) and run the installer (no Administrator rights required).
2. **Update Existing Copy:** Open MarkNoDown → wait for the update banner or click **MarkNoDown Logo → Help → Check for Updates...** → click **Restart & Update** once the download finishes.

## Security & Privacy

- All documents are processed locally on your device unless you choose to open a website or submit feedback.
- Embedded Web, HTML Preview, and PDF views run in isolated sandboxes with no access to local filesystem APIs (`preload` disabled).
- Auto-updates verify SHA-512 checksums from `latest.yml` before installation. See [SECURITY.md](SECURITY.md) for details.

<p align="center">
  <strong>Credit:</strong> Mark NRM &nbsp;|&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">Security Policy</a>
</p>

---

# ภาษาไทย

> **หมายเหตุ:** คลังข้อมูล (Repository) นี้ใช้สำหรับแจกจ่ายไฟล์ติดตั้ง (`MarkNoDown-Setup-*.exe`), ข้อมูลสำหรับระบบอัปเดตอัตโนมัติในตัวแอป (`latest.yml`, `.blockmap`) และเอกสารประกอบการใช้งานเท่านั้น **ไม่มีการเผยแพร่ซอร์สโค้ดของโปรแกรมไว้ในที่นี้**

## ดาวน์โหลดเวอร์ชันล่าสุด

- **เวอร์ชันล่าสุด:** [`v1.2.3` (2026-12-25)](https://github.com/ppm129/marknodown/releases/tag/v1.2.3)
- **ไฟล์ติดตั้ง:** `MarkNoDown-Setup-1.2.3.exe` (**83.12 MB** / `87,158,395 bytes`)
- **การอัปเดตอัตโนมัติ:** ผู้ที่ติดตั้งเวอร์ชันก่อนหน้า (`v1.1.0` – `v1.2.2`) สามารถอัปเดตเป็น `v1.2.3` ได้โดยตรงจากภายในโปรแกรมผ่าน **โลโก้ MarkNoDown → Help → Check for Updates...** หรือแถบแจ้งเตือนอัปเดตอัตโนมัติ (ตรวจสอบ SHA-512 ก่อนติดตั้ง)

## มีอะไรใหม่ในเวอร์ชัน 1.2.3

- **Split Tabs รวมดู 2 แท็บพร้อมกันได้ทุกประเภทไฟล์:**
  - รวมแท็บใดก็ได้ 2 แท็บ (`.md`, `.html`, `.pdf`, `.csv`, `.tsv`, `.txt` หรือเว็บไซต์) มาแสดงในหน้าแท็บเดียวกัน
  - สลับการแบ่งจอได้ทั้งแบบ **ซ้าย-ขวา (Left-Right)** และ **บน-ล่าง (Top-Bottom)** สลับฝั่ง ลากเส้นแบ่งกลางปรับขนาด (`20%`–`80%`) และแยกกลับเป็นแท็บเดี่ยวได้ทันที
- **รองรับไฟล์ HTML ครบวงจร (Preview แยกอิสระ + แก้ไขคง Diagram/รูปภาพ 100% + แปลง HTML ↔ Markdown):**
  - เปิดไฟล์ `.html` / `.htm` ในโหมด **Preview** เป็นค่าเริ่มต้นบน `WebContentsView` แบบ Sandbox แยกอิสระ ทำให้ CSS, SVG, Mermaid, กราฟ และปุ่มย่อ/ขยาย **Zoom `+/-` และ Fullscreen ของ Diagram** ทำงานได้เหมือนเปิดในเบราว์เซอร์จริง
  - เมื่อกดปุ่ม **Edit** จะแก้ไขข้อความและจัดรูปแบบ**บนหน้าเอกสารเดิมโดยตรง** ทำให้ Diagram, SVG, รูปภาพ, `<style>`, `<script>` และ Object ทั้งหมดยังคงแสดงครบเหมือนเดิม (ล็อก Object สำคัญอัตโนมัติและล้างแอตทริบิวต์แก้ไขชั่วคราวออกหมดเมื่อบันทึก)
  - รองรับการแปลง **HTML → Markdown** (รักษา Diagram, ตาราง, โค้ด และโครงสร้างครบถ้วน) และ **Markdown → HTML** แบบออฟไลน์ในคลิกเดียว
- **ตัวอ่านไฟล์ PDF ในตัว + คัดลอกภาษาไทยสะอาด + ออกจากเต็มจอได้สมบูรณ์:**
  - ตัวอ่าน PDF ในตัวที่รองรับ Split Tabs ร่วมกับไฟล์ประเภทอื่น พร้อมเมนูคลิกขวาครบครัน: `Copy (Clean Text)`, `Copy Raw Text`, `Select All`, `Zoom In/Out/Reset`, `Print PDF...`, `Show in File Explorer`, `Open with Default App` และ `Copy File Path`
  - แก้ปัญหาคัดลอกข้อความภาษาไทยจาก PDF แล้วเพี้ยน: แก้รหัสฟอนต์ไทย PUA (`U+F700–U+F71A`), รวมสระอำที่แยก (`ํ` + `า` → `ำ`), แก้ `เเ` → `แ`, เรียงสระ/วรรณยุกต์ที่สลับ และแก้บั๊ก **Chromium/PDFium ที่ปล่อยกลุ่มอักษรไทยตัวหนาซ้ำพร้อมขึ้นบรรทัดใหม่ปลอม** ทั้งตอนกด `Ctrl+C` (รวมถึงภายในตัวอ่าน PDF extension) และตอนวางใน Editor
  - ออกจากโหมดเต็มจอได้ทุกกรณีด้วย **`Esc`**, **`F11`**, หรือเมนูคลิกขวา **`Exit Fullscreen (Esc / F11)`** ครอบคลุมทั้ง PDF, HTML และแท็บเว็บไซต์
- **โหมดตาราง CSV และ TSV แบบอินเทอร์แอคทีฟ:**
  - เปิดไฟล์ `.csv` และ `.tsv` ในโหมด **Preview** เป็นตารางอ่านง่ายก่อนเสมอ (แถวหัวตาราง Sticky, เลขลำดับแถว, ลากปรับความกว้างคอลัมน์ และไฮไลต์คำค้นหาจาก `Ctrl+F`)
  - กดปุ่ม **Edit** เพื่อแก้ไขข้อความทุกเซลล์ (รองรับหลายบรรทัด), Undo/Redo, แทรก/ลบแถวและคอลัมน์, เรียงข้อมูล `A→Z` / `Z→A`, คีย์ลัด `Tab`/`Shift+Tab`/`Enter`/`Arrow` และเมนูคลิกขวาจัดการเซลล์ (ยังคงสลับไปดู/แก้โค้ดดิบในโหมด Editor/Split ได้)
- **ตัวจัดการตาราง Markdown + เส้นตารางชัดเจน:**
  - ปรับความกว้างคอลัมน์ เพิ่ม/ลบแถวและคอลัมน์ ผสาน/แยกเซลล์ สลับหัวตาราง ปรับความสูงแถว (`S/M/L`) และแสดงเส้นตารางชัดเจนทั้ง Light & Dark mode
- **UI สะอาด แถบเครื่องมือเติมเต็มพื้นที่ & ป้ายประเภทไฟล์ครบทุกแท็บ:**
  - รวมปุ่มสร้างใหม่เป็นเมนู **`New ▾`** (สร้าง Markdown หรือ Website) เพื่อลดปุ่มซ้ำซ้อนและเพิ่มพื้นที่ทำงาน
  - แถบเครื่องมือจัดรูปแบบ (Markdown, HTML, TXT) คำนวณพื้นที่**ทีละปุ่ม** แสดงปุ่มให้เต็มพื้นที่ก่อนเก็บเฉพาะปุ่มที่พื้นที่ไม่พอไว้ใน `⋯` / `⋮`
  - แสดงป้ายประเภทไฟล์หรือไอคอนเว็บไซต์ชัดเจนครบทุกแท็บ: **`MD`**, **`HTML`**, **`PDF`**, **`CSV`**, **`TSV`**, **`TXT`**, **`LOG`** และ Favicon จริงของเว็บไซต์
- **แก้ปัญหา Diagram ใน Markdown โหลดไม่ขึ้น:**
  - ตั้งชื่อไฟล์ chunk แบบคงที่ (`mermaid.core.js`) ป้องกันข้อผิดพลาด `Failed to fetch dynamically imported module` โดยยังคงการโหลดแบบ lazy และประหยัด RAM เหมือนเดิม
- **เมนูคลิกขวา `"Open with MarkNoDown"` จาก File Explorer:**
  - ลงทะเบียนแบบต่อผู้ใช้ (`HKCU` ไม่ต้องใช้สิทธิ์ Admin) ครบทั้ง 11 นามสกุลที่รองรับ (`.md`, `.markdown`, `.mdown`, `.mkd`, `.html`, `.htm`, `.pdf`, `.txt`, `.log`, `.csv`, `.tsv`)

## ความสามารถทั้งหมดของโปรแกรม

| หมวดหมู่ | รายละเอียดความสามารถ |
|:---|:---|
| **Markdown & Block Editing** | เปิดอ่านในโหมด **Preview** พร้อมแก้ไขแบบสดด้วย **Visual Preview Edit** และ **Source / Split Editor** (CodeMirror 6), เมนูคำสั่ง **`/`** (32 คำสั่ง), บล็อก **Toggle** 4 ระดับ (`Normal`, `H1`, `H2`, `H3`), ลิสต์หลายระดับแบบสากล (`• → ◦ → ▪`, `1. → a. → i.`), ลากปุ่ม 6 จุดย้ายบล็อกเดี่ยวหรือหลายบล็อก, เปลี่ยนรูปแบบบล็อกครบ 17 รูปแบบ และคีย์ลัดมาตรฐานครบครัน |
| **Diagrams & Math** | รองรับ **Mermaid v11** (Flowchart, Sequence, ER, Gantt, Mindmap, C4, Sankey, XY, Block ฯลฯ), **Graphviz (DOT/WASM)**, **Nomnoml**, **PlantUML** และสูตรคณิตศาสตร์ **KaTeX** พร้อมย่อ/ขยาย `+/-` และดูเต็มจอได้ทั้งในโปรแกรมและในไฟล์ HTML ที่ Export ออกไป |
| **Tables & Data (MD / CSV / TSV)** | **Markdown Table Manager** (ปรับขนาดคอลัมน์, แทรก/ลบแถวและคอลัมน์, ผสาน/แยกเซลล์, ปรับความสูงแถว) และโหมด **CSV / TSV Table Viewer & Editor** (RFC 4180, เปิด Preview ก่อน → กด Edit แก้ไข, เรียงลำดับ, ปรับความกว้างคอลัมน์, Undo/Redo, คลิกขวาจัดการตาราง) |
| **HTML & PDF** | เปิดและแก้ไขไฟล์ `.html`/`.htm` โดยคง Diagram, รูปภาพ, SVG และสไตล์ครบ 100%, แปลง **HTML ↔ Markdown** ออฟไลน์, ตัวอ่าน **PDF** ในตัวพร้อมคัดลอกภาษาไทยสะอาด, พิมพ์, ซูม, เมนูคลิกขวา และออกจากเต็มจอด้วย `Esc`/`F11` |
| **Plain Text & Offline Converter** | เปิดไฟล์ `.txt` และ `.log` พร้อม Word Wrap, เปลี่ยนตัวพิมพ์, ตัดช่องว่าง, ลบบรรทัดว่าง, เรียงลำดับ, ลบบรรทัดซ้ำ และแปลง `.txt` → `.md` แบบออฟไลน์ไม่ต้องใช้ AI |
| **Universal Web Browser** | เปิดได้ทุกเว็บไซต์ `http://` / `https://` และ `localhost` แบบหลายแท็บในตัว, ช่อง URL แถวเดียว (`Ctrl+L`), แสดง Favicon จริง, เปิดลิงก์ `target="_blank"` เป็นแท็บใหม่, ดาวน์โหลดขึ้นหน้าต่าง Save/Browse ทันที (ไม่เด้งหน้าต่างขาวว่างเปล่า), คงเซสชันล็อกอินข้ามแท็บ และรองรับ popup OAuth/SSO |
| **Split Tabs & Workspace** | รวมดู 2 แท็บพร้อมกันได้ทุกประเภทไฟล์ (ซ้าย-ขวา / บน-ล่าง), ลากสลับตำแหน่งแท็บ, คลิกขวาจัดการไฟล์บนแท็บ, **Session Restore** (กู้คืนแท็บและงานที่ยังไม่บันทึกเมื่อเปิดใหม่), แยกจำระดับ **Zoom** (`60%`–`220%`) อิสระตามประเภทไฟล์, **Autosave** และบันทึกแบบ **Atomic Crash-Safe** |
| **File Explorer & Google Drive** | แถบข้างสไตล์ **This PC / My Computer** สองฝั่ง (Quick Access, Drives, โฟลเดอร์ในเครื่อง และตรวจจับ **Google Drive** อัตโนมัติ) พร้อมสร้าง/เปลี่ยนชื่อ/ย้ายลงถังขยะ, ลากไฟล์มาวางเพื่อเปิด, **Outline TOC**, **Recent Files** และเมนูคลิกขวา `"Open with MarkNoDown"` ใน File Explorer |
| **Toolbar, Search & Export** | แถบเครื่องมือ **Markdown / HTML / TXT** ลากย้ายตำแหน่งได้ 4 แบบ (**บน / ล่าง / ขวา / ลอย 2 แถว**) คำนวณพื้นที่ทีละปุ่มและจำสถานะพับเก็บ, **Find & Replace** (`Ctrl+F` / `Ctrl+H` + Regex), Export เป็น **HTML** (Interactive Diagrams) และ **PDF** |
| **Design, Language & Privacy** | รองรับ **2 ภาษาเต็มรูปแบบ (English / ไทย)**, ธีม **Light / Dark / System** ตามมาตรฐาน WCAG 2.2 AA Contrast, **DOMPurify + strict CSP**, Sandbox `WebContentsView` แยกอิสระ (ไม่มี `preload` บน Web/HTML/PDF), บล็อก WebUSB/HID/Serial, ไฟล์ติดตั้งขนาดเล็กและกิน RAM ต่ำ |
| **Auto-Update & Feedback** | ระบบอัปเดตอัตโนมัติในตัวแอปผ่าน GitHub Releases (`ppm129/marknodown`) พร้อมตรวจสอบ SHA-512 และหน้าแจ้งปัญหา/ความต้องการเพิ่มเติมในเมนู **Help** |

## การติดตั้งและการอัปเดต

1. **ติดตั้งใหม่:** ดาวน์โหลด `MarkNoDown-Setup-1.2.3.exe` จาก [Releases (Latest)](https://github.com/ppm129/marknodown/releases/latest) แล้วดับเบิลคลิกติดตั้ง (ไม่ต้องใช้สิทธิ์ Administrator)
2. **อัปเดตจากเวอร์ชันเดิม:** เปิด MarkNoDown → รอแถบแจ้งเตือนอัปเดต หรือกด **โลโก้ MarkNoDown → Help → Check for Updates...** → เมื่อดาวน์โหลดเสร็จกด **Restart & Update**

## ความปลอดภัยและความเป็นส่วนตัว

- เอกสารทั้งหมดประมวลผลภายในเครื่องของคุณ ยกเว้นเมื่อคุณเลือกเปิดเว็บไซต์หรือส่งข้อเสนอแนะ
- หน้าต่างเว็บ, HTML Preview และตัวอ่าน PDF ทำงานใน Sandbox แยกอิสระโดยไม่สามารถเข้าถึง API ไฟล์ในเครื่อง (`preload` ถูกปิด)
- ระบบอัปเดตอัตโนมัติตรวจสอบค่าแฮช SHA-512 จากไฟล์ `latest.yml` ก่อนติดตั้งทุกครั้ง อ่านเพิ่มเติมได้ที่ [SECURITY.md](SECURITY.md)

<p align="center">
  <strong>Credit:</strong> Mark NRM &nbsp;|&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">Security Policy</a>
</p>
