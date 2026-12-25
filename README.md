<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="128" />
</p>

<h1 align="center">MarkNoDown</h1>

<p align="center">
  <strong>All-in-One Modern Document, Diagram, Data Table, PDF &amp; Web Studio for Windows</strong><br />
  โปรแกรมจัดการเอกสาร Markdown, Diagram, HTML, PDF, ตาราง CSV/TSV, ไฟล์ข้อความ และเว็บเบราว์เซอร์แบบหลายแท็บครบจบในแอปเดียว
</p>

<p align="center">
  <a href="https://github.com/ppm129/marknodown/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.2.3%20Latest-0ea5e9?style=for-the-badge&logo=windows" alt="Download Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Size-83.1%20MB-10b981?style=for-the-badge" alt="Installer Size" />
  <img src="https://img.shields.io/badge/Language-TH%20%7C%20EN-6366f1?style=for-the-badge" alt="Bilingual TH/EN" />
  <img src="https://img.shields.io/badge/Auto--Update-Enabled-f59e0b?style=for-the-badge" alt="Auto-Update Enabled" />
</p>

> **หมายเหตุ (Note):** คลังข้อมูล (Repository) นี้ใช้สำหรับแจกจ่ายไฟล์ติดตั้ง (`MarkNoDown-Setup-*.exe`), อัปเดตอัตโนมัติในตัวแอป (`latest.yml`, `.blockmap`) และเอกสารประกอบการใช้งานเท่านั้น **ไม่เปิดเผยซอร์สโค้ดของโปรแกรม**

---

## ดาวน์โหลดเวอร์ชันล่าสุด / Download Latest

- **Latest Release:** [`v1.2.3` (2026-12-25)](https://github.com/ppm129/marknodown/releases/tag/v1.2.3)
- **Installer:** `MarkNoDown-Setup-1.2.3.exe` (**83.12 MB** / `87,158,395 bytes`)
- **Auto-Update:** ผู้ที่ติดตั้งเวอร์ชันก่อนหน้า (`v1.1.0` – `v1.2.2`) สามารถกดอัปเดตเป็น `v1.2.3` ได้โดยตรงจากภายในโปรแกรมผ่าน **คลิกโลโก้ MarkNoDown → Help → Check for Updates...** หรือแถบแจ้งเตือนอัปเดตอัตโนมัติ (ตรวจสอบ SHA-512 ก่อนติดตั้ง)

---

## มีอะไรใหม่ในเวอร์ชัน 1.2.3 / What's New in v1.2.3

### ภาษาไทย
- **Split Tabs (รวม 2 แท็บดูพร้อมกันได้ทุกประเภทไฟล์):**
  - รวมแท็บใดก็ได้ 2 แท็บ (`.md`, `.html`, `.pdf`, `.csv`, `.tsv`, `.txt`, หรือเว็บไซต์) มาแสดงในหน้าแท็บเดียวกัน
  - สลับการแบ่งจอได้ทั้ง **ซ้าย-ขวา (Left-Right)** และ **บน-ล่าง (Top-Bottom)** พร้อมสลับฝั่ง ลากเส้นแบ่งกลางปรับขนาด (`20%`–`80%`) และแยกกลับเป็นแท็บเดี่ยวได้ทันที
- **รองรับไฟล์ HTML ครบวงจร (Preview แยกอิสระ + แก้ไขคง Diagram/รูปภาพ 100% + แปลง HTML ↔ Markdown):**
  - เปิดไฟล์ `.html` / `.htm` ในโหมด **Preview** เป็นค่าเริ่มต้นบนมุมมองแยกอิสระ (Sandbox `WebContentsView`) ทำให้ CSS, SVG, Mermaid, Chart และปุ่มย่อ/ขยาย **Zoom `+/-` และ Fullscreen ของ Diagram** ทำงานได้เหมือนเปิดในเบราว์เซอร์จริง
  - เมื่อกดปุ่ม **Edit** บนไฟล์ `.html` จะแก้ไขข้อความและจัดรูปแบบบนหน้าเอกสารเดิมโดยตรง **Diagram, รูปภาพ, SVG, `<style>`, `<script>` และ Object ทั้งหมดยังคงแสดงครบเหมือนเดิม** (ล็อก Object สำคัญอัตโนมัติและล้างแท็กแก้ไขชั่วคราวออกหมดเมื่อบันทึก)
  - แปลงไฟล์ **HTML → Markdown** (รักษา Diagram, ตาราง, โค้ด และโครงสร้างครบ) และ **Markdown → HTML** แบบออฟไลน์ในคลิกเดียว
- **ตัวอ่านไฟล์ PDF ในตัว + แก้ปัญหาคัดลอกภาษาไทยเพี้ยน + ออกจากเต็มจอได้สมบูรณ์:**
  - เปิดไฟล์ `.pdf` ในโปรแกรมได้เลย รองรับ Split Tabs ร่วมกับไฟล์ประเภทอื่น
  - **เมนูคลิกขวาบน PDF:** `Copy (Clean Text)`, `Copy Raw Text`, `Select All`, `Zoom In/Out/Reset`, `Print PDF...`, `Show in File Explorer`, `Open with Default App`, `Copy File Path`
  - **คัดลอกข้อความภาษาไทยแม่นยำขึ้น:** แก้รหัสฟอนต์ไทย PUA (`U+F700–U+F71A`), รวมสระอำที่แยก (`ํ` + `า` → `ำ`), แก้ `เเ` → `แ`, เรียงสระ/วรรณยุกต์ที่สลับ และซ่อมบั๊ก **Chromium/PDFium ที่ปล่อยกลุ่มอักษรไทยตัวหนาซ้ำพร้อมขึ้นบรรทัดใหม่ปลอม** (เช่น `สถาปัต / ปั / ยกรรมฐานข้อ / ข้ / มูลมู ระดับ / ดั` → `สถาปัตยกรรมฐานข้อมูลระดับ`) ทั้งตอนกด `Ctrl+C`, คลิกขวา และตอนวางใน Editor
  - **ออกจากโหมดเต็มจอได้ทุกกรณี:** รองรับ **`Esc`**, **`F11`**, และเมนูคลิกขวา **`Exit Fullscreen (Esc / F11)`** ครอบคลุมทั้ง PDF, HTML และแท็บเว็บไซต์
- **โหมดตาราง CSV / TSV แบบอินเทอร์แอคทีฟ (เปิด Preview ก่อน แล้วกด Edit เพื่อแก้ไข):**
  - เปิดไฟล์ `.csv` และ `.tsv` แสดงเป็นตารางที่อ่านง่ายทันที (แถวหัวตาราง Sticky, เลขลำดับแถว, ลากปรับความกว้างคอลัมน์, ไฮไลต์คำค้นหาจาก `Ctrl+F`)
  - กดปุ่ม **Edit** เพื่อแก้ไขข้อความทุกเซลล์ (รองรับหลายบรรทัด), เพิ่ม/ลบแถวและคอลัมน์, เรียงข้อมูล `A→Z` / `Z→A`, `Undo/Redo`, คีย์ลัด `Tab`/`Enter`/`Arrow` และเมนูคลิกขวาที่เซลล์ (พร้อมโหมด Editor/Split ดูโค้ดดิบได้ด้วย)
- **ตัวจัดการตาราง Markdown + เส้นตารางชัดเจน:**
  - ปรับขนาดคอลัมน์ เพิ่ม/ลบแถวและคอลัมน์ ผสาน/แยกเซลล์ สลับหัวตาราง และปรับความสูงแถว (`S/M/L`) พร้อมเส้นตารางชัดเจนทั้ง Light & Dark mode
- **UI สะอาด พื้นที่ทำงานมากขึ้น และป้ายประเภทไฟล์ครบทุกแท็บ:**
  - ปรับแถบด้านบนให้กระชับ: รวมปุ่มสร้างใหม่เป็น **`New ▾`** (สร้าง Markdown หรือ Website), ย้ายปุ่มที่ซ้ำซ้อนออกเพื่อเพิ่มพื้นที่แสดงผล
  - แถบเครื่องมือจัดรูปแบบ (Markdown, HTML, TXT) คำนวณพื้นที่ **ทีละปุ่ม (Per-Button Overflow)** แสดงปุ่มให้เต็มพื้นที่ก่อนเก็บเฉพาะปุ่มที่เหลือไว้ใน `⋯` / `⋮`
  - แสดง **ป้ายประเภทไฟล์หรือไอคอนเว็บไซต์ครบทุกแท็บ:** `MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG` และ Favicon จริงของเว็บไซต์
- **แก้ปัญหา Diagram ใน Markdown โหลดไม่ขึ้นหลังอัปเดต/build ใหม่:**
  - ปรับชื่อไฟล์ chunk แบบคงที่ (`mermaid.core.js`) ป้องกันข้อผิดพลาด `Failed to fetch dynamically imported module`
- **คลิกขวา `"Open with MarkNoDown"` จาก File Explorer ครบทั้ง 11 นามสกุล:**
  - รองรับ `.md`, `.markdown`, `.mdown`, `.mkd`, `.html`, `.htm`, `.pdf`, `.txt`, `.log`, `.csv`, `.tsv` (ลงทะเบียนแบบต่อผู้ใช้ `HKCU` ไม่ต้องใช้สิทธิ์ Admin)

### English
- **Split Tabs Across All File Types:**
  - Combine any two tabs (`.md`, `.html`, `.pdf`, `.csv`, `.tsv`, `.txt`, or Web) inside one tab with **Left-Right** or **Top-Bottom** layout, pane swap, draggable divider (`20%`–`80%`), and instant unsplit.
- **Full HTML Preview, Lossless In-Place Editing & HTML ↔ Markdown Conversion:**
  - Opens `.html` / `.htm` in **Preview** mode by default inside an isolated sandboxed `WebContentsView` so CSS, SVG, Mermaid, charts, and diagram **Zoom `+/-` & Fullscreen** controls work just like a standalone browser.
  - Clicking **Edit** edits text and formatting **in place inside the live `WebContentsView`**, keeping all diagrams, SVGs, images, `<style>`, and `<script>` intact (automatically locking complex objects and stripping temporary edit attributes on save).
  - Offline lossless **HTML → Markdown** (preserving diagrams, tables, code, and structure) and **Markdown → HTML** conversion.
- **Built-in PDF Viewer, Clean Thai/Unicode Copy & Reliable Fullscreen Exit:**
  - Native Chromium PDF viewer with Split Tabs support and a full right-click menu (`Copy (Clean Text)`, `Copy Raw Text`, `Select All`, `Zoom`, `Print`, `Show in File Explorer`, `Open with Default App`, `Copy File Path`).
  - Fixes garbled Thai PDF text copy: legacy PUA glyphs (`U+F700–U+F71A`), decomposed `SARA AM`, doubled `เเ` → `แ`, inverted vowel/tone ordering, and **Chromium/PDFium bold Thai duplicate-cluster & false line-break echoes** across both `Ctrl+C` (including the PDF viewer extension child) and editor paste.
  - Global **`Esc`**, **`F11`**, and right-click **`Exit Fullscreen (Esc / F11)`** support across PDF, HTML, and Web views.
- **Interactive CSV & TSV Table Viewer & Editor:**
  - Opens `.csv` / `.tsv` in read-only **Preview** table mode first (sticky header, row numbers, draggable column resize, search highlight).
  - Click **Edit** for full cell & table editing: Undo/Redo, insert/delete rows & columns, numeric/locale sort `A→Z` / `Z→A`, multiline cells, keyboard navigation (`Tab`/`Enter`/`Arrow`), and cell right-click menu (raw Editor/Split view also available).
- **Markdown Table Manager & Crisp Gridlines:**
  - Resizable columns, add/remove rows & columns, merge/split cells, toggle header, row density (`S/M/L`), and sharp borders in both Light & Dark modes.
- **Streamlined Toolbar, Per-Button Overflow & Complete Tab Badges:**
  - Compact **`New ▾`** dropdown (Markdown / Website), per-button dynamic overflow across Markdown/HTML/TXT format bars so maximum buttons remain visible, and clear badges on every tab (`MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG`, and website favicons).
- **Deterministic Lazy Chunk Loading:**
  - Eliminates stale-hash `Failed to fetch dynamically imported module: mermaid.core-*.js` errors while keeping lazy loading and low memory usage.
- **Windows File Explorer Right-Click Integration:**
  - Per-user (`HKCU`, no UAC required) `"Open with MarkNoDown"` context menu & file associations for all 11 supported extensions (`.md`, `.markdown`, `.mdown`, `.mkd`, `.html`, `.htm`, `.pdf`, `.txt`, `.log`, `.csv`, `.tsv`).

---

## ความสามารถทั้งหมดของโปรแกรม / All Features

| หมวดหมู่ / Category | รายละเอียดความสามารถ / Capabilities |
|:---|:---|
| **Markdown & Block Editing** | เปิดอ่านในโหมด **Preview** หรือแก้ไขแบบสดด้วย **Visual Preview Edit** และ **Source / Split Editor** (CodeMirror 6), คำสั่ง **`/`** (Slash Menu 32 คำสั่ง), บล็อก **Toggle** 4 ระดับ (`Normal`, `H1`, `H2`, `H3`), ลิสต์หลายระดับแบบสากล (`• → ◦ → ▪`, `1. → a. → i.`), ลากปุ่ม 6 จุดย้ายบล็อกเดี่ยว/หลายบล็อก, คลิกขวาเปลี่ยนรูปแบบบล็อกครบ 17 รูปแบบ, คีย์ลัดมาตรฐานครบครัน |
| **Diagrams & Math** | รองรับ **Mermaid v11** (Flowchart, Sequence, ER, Gantt, Mindmap, C4, Sankey, XY, Block ฯลฯ), **Graphviz (DOT/WASM)**, **Nomnoml**, **PlantUML**, สูตรคณิตศาสตร์ **KaTeX**, ย่อ/ขยายและดูเต็มจอได้ทั้งในโปรแกรมและในไฟล์ HTML ที่ Export ออกไป |
| **Tables & Data (MD / CSV / TSV)** | **Markdown Table Manager** (ปรับขนาดคอลัมน์, เพิ่ม/ลบแถว-คอลัมน์, ผสาน/แยกเซลล์) และโหมด **CSV / TSV Table Viewer & Editor** (RFC 4180, Preview ก่อน → กด Edit แก้ไข, เรียงลำดับ, คลิกขวาจัดการตาราง) |
| **HTML & PDF** | เปิด/แก้ไข `.html`/`.htm` โดยคง Diagram/รูปภาพ/สไตล์ครบ 100%, แปลง **HTML ↔ Markdown** ออฟไลน์, ตัวอ่าน **PDF** ในตัวพร้อมคัดลอกภาษาไทยสะอาด, พิมพ์, ซูม และออกเต็มจอด้วย `Esc`/`F11` |
| **Plain Text & Offline Converter** | เปิด `.txt`, `.log` พร้อม Word Wrap, เปลี่ยนตัวพิมพ์, ตัดช่องว่าง, ลบบรรทัดว่าง, เรียงลำดับ, ลบซ้ำ และแปลง `.txt` → `.md` แบบออฟไลน์ไม่ต้องใช้ AI |
| **Universal Web Browser** | เปิดได้ทุกเว็บไซต์ `http://` / `https://` และ `localhost` แบบหลายแท็บในตัว, ช่อง URL แถวเดียว (`Ctrl+L`), แสดง Favicon จริง, ลิงก์ `target="_blank"` เปิดแท็บใหม่, ดาวน์โหลดขึ้นหน้าต่าง Save/Browse ทันที, คงเซสชันล็อกอินข้ามแท็บและรองรับ OAuth/SSO popup |
| **Split Tabs & Workspace** | รวมดู 2 แท็บพร้อมกันได้ทุกประเภทไฟล์ (ซ้าย-ขวา / บน-ล่าง), ลากสลับตำแหน่งแท็บ, คลิกขวาจัดการไฟล์บนแท็บ, **Remember Session** กู้คืนแท็บและงานที่ยังไม่บันทึกอัตโนมัติ, แยกจำระดับ **Zoom** (`60%`–`220%`) อิสระตามประเภทไฟล์, **Autosave** และ **Atomic Crash-Safe Write** |
| **File Explorer & Google Drive** | แถบข้างสไตล์ **This PC / My Computer** สองฝั่ง (Quick Access, Drives, โฟลเดอร์ในเครื่อง และตรวจจับ **Google Drive** อัตโนมัติ) พร้อมสร้าง/เปลี่ยนชื่อ/ย้ายลงถังขยะ, ลากไฟล์มาวางเพื่อเปิด, **Outline TOC**, **Recent Files**, และคลิกขวา **Open with MarkNoDown** ใน Windows Explorer |
| **Toolbar, Search & Export** | แถบเครื่องมือ **Markdown / HTML / TXT** ลากย้ายตำแหน่งได้ 4 แบบ (**บน / ล่าง / ขวา / ลอย 2 แถว**), พับเก็บและจำตำแหน่งอัตโนมัติ, คำนวณพื้นที่ทีละปุ่ม, **Find & Replace** (`Ctrl+F` / `Ctrl+H` + Regex), Export **HTML** (Interactive Diagrams) และ **PDF** |
| **Design, i18n & Security** | รองรับ **2 ภาษาเต็มรูปแบบ (ไทย / English)**, ธีม **Light / Dark / System**, ออกแบบเพื่อ WCAG 2.2 AA Contrast, **DOMPurify + strict CSP**, Isolated Sandbox `WebContentsView` (ไม่มี `preload` บนเว็บ/HTML/PDF), บล็อก WebUSB/HID/Serial และไฟล์ติดตั้งขนาดเล็กกิน RAM ต่ำ |
| **Auto-Update & Feedback** | ตรวจสอบและอัปเดตอัตโนมัติในตัวแอปผ่าน GitHub Releases (`ppm129/marknodown`) พร้อมตรวจ SHA-512 และหน้าแจ้งปัญหา/ข้อเสนอแนะในเมนู **Help** |

---

## การอัปเดตและการติดตั้ง / Installation & Auto-Update

1. **ติดตั้งใหม่:** ดาวน์โหลด `MarkNoDown-Setup-1.2.3.exe` จาก [Releases (Latest)](https://github.com/ppm129/marknodown/releases/latest) แล้วดับเบิลคลิกติดตั้ง (ไม่ต้องใช้สิทธิ์ Administrator)
2. **อัปเดตจากเวอร์ชันเดิม:** เปิด MarkNoDown → รอแถบแจ้งเตือนอัปเดตอัตโนมัติ หรือกด **โลโก้ MarkNoDown → Help → Check for Updates...** → เมื่อดาวน์โหลดเสร็จกด **Restart & Update**

---

<p align="center">
  <strong>Credit:</strong> Mark NRM &nbsp;|&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">Security Policy</a>
</p>
