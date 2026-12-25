<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="128" />
</p>

<h1 align="center">MarkNoDown</h1>

<p align="center">
  <strong>All-in-One Modern Document, Diagram, Data Table, PDF &amp; Web Studio</strong>
</p>

<p align="center">
  <a href="https://github.com/ppm129/marknodown/releases/latest">
    <img src="https://img.shields.io/badge/Download-v1.2.4%20Latest-0ea5e9?style=for-the-badge&logo=windows" alt="Download Latest Release" />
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

- **Latest Release:** [`v1.2.4` (2026-12-25)](https://github.com/ppm129/marknodown/releases/tag/v1.2.4)
- **Installer:** `MarkNoDown-Setup-1.2.4.exe` (**83.12 MB** / `87,160,127 bytes`)
- **Auto-Update:** Existing installations (`v1.1.0` – `v1.2.3`) can update directly to `v1.2.4` from inside the app via **MarkNoDown Logo → Help → Check for Updates...** or the automatic update banner (verified with SHA-512).

## What's New in v1.2.4

- **Identical Fit-to-Frame Diagrams in Markdown Edit Mode:**
  - Diagrams inside Markdown **Preview Edit Mode** now fit the entire diagram within the exact same frame width as read-only Preview mode (no cropping or oversized overflow).
  - Added inline **`-` / `Fit` (`%`) / `+`** zoom buttons, **`Ctrl + Scroll`** inline zooming, and drag-to-pan directly inside Edit Mode while keeping **Show/Hide Code**, **Fullscreen**, **Add Block Below**, **Delete**, and live editing completely intact.
- **Reliable PDF Opening from File Explorer:**
  - Fixed the intermittent blank PDF tab race condition between view creation and bounds synchronization when launching or reopening `.pdf` files from File Explorer (or third-party file managers).
  - Persists requested bounds and ensures both newly opened and existing PDF tabs always display immediately.
- **Includes All Recent v1.2.3 Enhancements:**
  - Split Tabs across all file types, isolated HTML preview with lossless in-place editing & HTML ↔ Markdown conversion, built-in PDF viewer with clean Thai/Unicode copy (PUA + Chromium/PDFium duplicate-cluster fix) & `Esc`/`F11` fullscreen exit, interactive CSV/TSV table viewer & editor, Markdown Table Manager, per-button toolbar overflow, complete tab badges (`MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG`, live favicons), deterministic lazy chunk loading (`mermaid.core.js`), and per-user File Explorer right-click `"Open with MarkNoDown"` for all 11 extensions.

## All Features

| Category | Capabilities |
|:---|:---|
| **Markdown & Block Editing** | Opens in **Preview** mode with live **Visual Preview Edit** and **Source / Split Editor** (CodeMirror 6), **`/` Slash Menu** (32 commands), 4-size **Toggle** blocks (`Normal`, `H1`, `H2`, `H3`), international multi-level lists (`• → ◦ → ▪`, `1. → a. → i.`), drag 6-dot handles to reorder single or multiple blocks, 17-option **Turn Into** menu, and full keyboard shortcuts. |
| **Diagrams & Math** | Supports **Mermaid v11** (Flowchart, Sequence, ER, Gantt, Mindmap, C4, Sankey, XY, Block, etc.), **Graphviz (DOT/WASM)**, **Nomnoml**, **PlantUML**, and **KaTeX** math, with identical fit-to-frame inline Zoom **`-` / `Fit` / `+`**, **`Ctrl + Scroll`**, drag-to-pan, and Fullscreen viewing in Preview, Edit Mode, and exported HTML files. |
| **Tables & Data (MD / CSV / TSV)** | **Markdown Table Manager** (resizable columns, insert/delete rows & columns, merge/split cells, row density) and interactive **CSV / TSV Table Viewer & Editor** (RFC 4180, Preview first → click Edit, sorting, column resize, Undo/Redo, right-click menu). |
| **HTML & PDF** | Open and edit `.html`/`.htm` files while keeping diagrams, images, SVGs, and styles intact; lossless offline **HTML ↔ Markdown** conversion; built-in **PDF Reader** with reliable File Explorer launch, clean Thai/Unicode copy, print, zoom, right-click menu, and `Esc`/`F11` fullscreen exit. |
| **Plain Text & Offline Converter** | Open `.txt` and `.log` files with Word Wrap, case changes, trim whitespace, remove blank lines, sort/dedupe lines, and offline rule-based `.txt` → `.md` conversion (no AI required). |
| **Universal Web Browser** | Open any `http://` / `https://` website or `localhost` server in multiple tabs, compact single-row URL bar (`Ctrl+L`), real website favicons, `target="_blank"` new-tab handling, immediate native Save/Browse download dialogs (no blank popups), shared login session across tabs, and native OAuth/SSO popups. |
| **Split Tabs & Workspace** | Combine any 2 tabs across all file types (Left-Right / Top-Bottom), drag to reorder tabs, right-click tab file management, complete tab file-type badges (`MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG`), **Session Restore** (reopens tabs and unsaved drafts after restart), independent **Zoom Memory** (`60%`–`220%`) per file type, **Autosave**, and **Atomic Crash-Safe Save**. |
| **File Explorer & Google Drive** | Dual-pane **This PC / My Computer** sidebar (Quick Access, Drives, local folders, and automatic **Google Drive** detection) with create/rename/move-to-Recycle-Bin, drag-and-drop to open, **Outline TOC**, **Recent Files**, and `"Open with MarkNoDown"` right-click menu in File Explorer for all 11 extensions. |
| **Toolbar, Search & Export** | Dockable **Markdown / HTML / TXT** toolbars in 4 positions (**Top / Bottom / Right / 2-Row Floating**) with per-button overflow and collapse memory, **Find & Replace** (`Ctrl+F` / `Ctrl+H` + Regex), and **HTML** (interactive diagrams) / **PDF** export. |
| **Design, Language & Privacy** | Full bilingual **English / Thai** UI, **Light / Dark / System** themes tuned for WCAG 2.2 AA contrast, **DOMPurify + strict CSP**, isolated sandboxed `WebContentsView` (zero `preload` on Web/HTML/PDF), blocked WebUSB/HID/Serial access, small installer size, and low RAM footprint. |
| **Auto-Update & Feedback** | In-app auto-updater via GitHub Releases (`ppm129/marknodown`) with SHA-512 verification and built-in issue/feature request form under **Help**. |

## Installation & Auto-Update

1. **Fresh Install:** Download `MarkNoDown-Setup-1.2.4.exe` from [Releases (Latest)](https://github.com/ppm129/marknodown/releases/latest) and run the installer (no Administrator rights required).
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

- **เวอร์ชันล่าสุด:** [`v1.2.4` (2026-12-25)](https://github.com/ppm129/marknodown/releases/tag/v1.2.4)
- **ไฟล์ติดตั้ง:** `MarkNoDown-Setup-1.2.4.exe` (**83.12 MB** / `87,160,127 bytes`)
- **การอัปเดตอัตโนมัติ:** ผู้ที่ติดตั้งเวอร์ชันก่อนหน้า (`v1.1.0` – `v1.2.3`) สามารถอัปเดตเป็น `v1.2.4` ได้โดยตรงจากภายในโปรแกรมผ่าน **โลโก้ MarkNoDown → Help → Check for Updates...** หรือแถบแจ้งเตือนอัปเดตอัตโนมัติ (ตรวจสอบ SHA-512 ก่อนติดตั้ง)

## มีอะไรใหม่ในเวอร์ชัน 1.2.4

- **Diagram ในโหมดแก้ไข Markdown แสดงเต็มและขนาดกรอบเท่าโหมด Preview 100%:**
  - ปรับให้ Diagram ในโหมด **Preview Edit** ย่อพอดีกรอบแสดงเห็นครบทั้งแผนภาพ ด้วยขนาดกรอบเดียวกับโหมด Preview อ่านอย่างเดียว (ไม่โดนตัดขอบหรือล้นกรอบ)
  - เพิ่มปุ่มย่อ/ขยาย **`-` / `Fit` (`%`) / `+`**, รองรับ **`Ctrl + Scroll`** และลากเลื่อนดูเมื่อขยายซูมได้ในโหมดแก้ไขโดยตรง โดยยังคงความสามารถเดิมครบถ้วน (**Show/Hide Code**, **Fullscreen**, **เพิ่มบล็อกด้านล่าง**, **ลบ** และแก้ไขโค้ดสด)
- **แก้ปัญหาเปิดไฟล์ PDF จาก File Explorer แล้วบางครั้งแท็บว่างเปล่า:**
  - แก้จังหวะการแข่งขัน (race condition) ระหว่างคำสั่งสร้างมุมมอง PDF กับการกำหนดตำแหน่ง/การแสดงผลหน้าจอเมื่อเปิดหรือเปิดซ้ำไฟล์ `.pdf` จาก File Explorer หรือโปรแกรมจัดการไฟล์อื่น
  - จำขนาดพื้นที่ที่ต้องการแสดงผลไว้เสมอ ทำให้แท็บ PDF ทั้งที่เปิดใหม่และที่เปิดอยู่แล้วแสดงไฟล์ PDF ได้สมบูรณ์ทันทีทุกครั้ง
- **รวมความสามารถล่าสุดจาก v1.2.3 ครบถ้วน:**
  - Split Tabs รวมดู 2 แท็บได้ทุกประเภทไฟล์, เปิดและแก้ไขไฟล์ HTML แบบคง Diagram/รูปภาพ/สไตล์ครบ 100% พร้อมแปลง HTML ↔ Markdown, ตัวอ่าน PDF ในตัวพร้อมคัดลอกภาษาไทยสะอาด (แก้ PUA และอักษรซ้ำ/ขึ้นบรรทัดใหม่ปลอมจาก Chromium/PDFium) และออกเต็มจอด้วย `Esc`/`F11`, โหมดตาราง CSV/TSV (Preview → Edit), ตัวจัดการตาราง Markdown, แถบเครื่องมือคำนวณพื้นที่ทีละปุ่ม, ป้ายประเภทไฟล์ครบทุกแท็บ (`MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG`, Favicon), โหลด Diagram แบบชื่อ chunk คงที่ (`mermaid.core.js`) และเมนูคลิกขวา `"Open with MarkNoDown"` ครบ 11 นามสกุล

## ความสามารถทั้งหมดของโปรแกรม

| หมวดหมู่ | รายละเอียดความสามารถ |
|:---|:---|
| **Markdown & Block Editing** | เปิดอ่านในโหมด **Preview** พร้อมแก้ไขแบบสดด้วย **Visual Preview Edit** และ **Source / Split Editor** (CodeMirror 6), เมนูคำสั่ง **`/`** (32 คำสั่ง), บล็อก **Toggle** 4 ระดับ (`Normal`, `H1`, `H2`, `H3`), ลิสต์หลายระดับแบบสากล (`• → ◦ → ▪`, `1. → a. → i.`), ลากปุ่ม 6 จุดย้ายบล็อกเดี่ยวหรือหลายบล็อก, เปลี่ยนรูปแบบบล็อกครบ 17 รูปแบบ และคีย์ลัดมาตรฐานครบครัน |
| **Diagrams & Math** | รองรับ **Mermaid v11** (Flowchart, Sequence, ER, Gantt, Mindmap, C4, Sankey, XY, Block ฯลฯ), **Graphviz (DOT/WASM)**, **Nomnoml**, **PlantUML** และสูตรคณิตศาสตร์ **KaTeX** แสดงเต็มพอดีกรอบพร้อมปุ่มซูม **`-` / `Fit` / `+`**, **`Ctrl + Scroll`**, ลากเลื่อนดู และดูเต็มจอได้ทั้งในโหมด Preview, โหมด Edit และในไฟล์ HTML ที่ Export ออกไป |
| **Tables & Data (MD / CSV / TSV)** | **Markdown Table Manager** (ปรับขนาดคอลัมน์, แทรก/ลบแถวและคอลัมน์, ผสาน/แยกเซลล์, ปรับความสูงแถว) และโหมด **CSV / TSV Table Viewer & Editor** (RFC 4180, เปิด Preview ก่อน → กด Edit แก้ไข, เรียงลำดับ, ปรับความกว้างคอลัมน์, Undo/Redo, คลิกขวาจัดการตาราง) |
| **HTML & PDF** | เปิดและแก้ไขไฟล์ `.html`/`.htm` โดยคง Diagram, รูปภาพ, SVG และสไตล์ครบ 100%, แปลง **HTML ↔ Markdown** ออฟไลน์, ตัวอ่าน **PDF** ในตัวที่เปิดจาก File Explorer ได้สมบูรณ์ทุกครั้ง พร้อมคัดลอกภาษาไทยสะอาด, พิมพ์, ซูม, เมนูคลิกขวา และออกจากเต็มจอด้วย `Esc`/`F11` |
| **Plain Text & Offline Converter** | เปิดไฟล์ `.txt` และ `.log` พร้อม Word Wrap, เปลี่ยนตัวพิมพ์, ตัดช่องว่าง, ลบบรรทัดว่าง, เรียงลำดับ, ลบบรรทัดซ้ำ และแปลง `.txt` → `.md` แบบออฟไลน์ไม่ต้องใช้ AI |
| **Universal Web Browser** | เปิดได้ทุกเว็บไซต์ `http://` / `https://` และ `localhost` แบบหลายแท็บในตัว, ช่อง URL แถวเดียว (`Ctrl+L`), แสดง Favicon จริง, เปิดลิงก์ `target="_blank"` เป็นแท็บใหม่, ดาวน์โหลดขึ้นหน้าต่าง Save/Browse ทันที (ไม่เด้งหน้าต่างขาวว่างเปล่า), คงเซสชันล็อกอินข้ามแท็บ และรองรับ popup OAuth/SSO |
| **Split Tabs & Workspace** | รวมดู 2 แท็บพร้อมกันได้ทุกประเภทไฟล์ (ซ้าย-ขวา / บน-ล่าง), ลากสลับตำแหน่งแท็บ, คลิกขวาจัดการไฟล์บนแท็บ, แสดงป้ายประเภทไฟล์ครบทุกแท็บ (`MD`, `HTML`, `PDF`, `CSV`, `TSV`, `TXT`, `LOG`), **Session Restore** (กู้คืนแท็บและงานที่ยังไม่บันทึกเมื่อเปิดใหม่), แยกจำระดับ **Zoom** (`60%`–`220%`) อิสระตามประเภทไฟล์, **Autosave** และบันทึกแบบ **Atomic Crash-Safe** |
| **File Explorer & Google Drive** | แถบข้างสไตล์ **This PC / My Computer** สองฝั่ง (Quick Access, Drives, โฟลเดอร์ในเครื่อง และตรวจจับ **Google Drive** อัตโนมัติ) พร้อมสร้าง/เปลี่ยนชื่อ/ย้ายลงถังขยะ, ลากไฟล์มาวางเพื่อเปิด, **Outline TOC**, **Recent Files** และเมนูคลิกขวา `"Open with MarkNoDown"` ใน File Explorer ครบ 11 นามสกุล |
| **Toolbar, Search & Export** | แถบเครื่องมือ **Markdown / HTML / TXT** ลากย้ายตำแหน่งได้ 4 แบบ (**บน / ล่าง / ขวา / ลอย 2 แถว**) คำนวณพื้นที่ทีละปุ่มและจำสถานะพับเก็บ, **Find & Replace** (`Ctrl+F` / `Ctrl+H` + Regex), Export เป็น **HTML** (Interactive Diagrams) และ **PDF** |
| **Design, Language & Privacy** | รองรับ **2 ภาษาเต็มรูปแบบ (English / ไทย)**, ธีม **Light / Dark / System** ตามมาตรฐาน WCAG 2.2 AA Contrast, **DOMPurify + strict CSP**, Sandbox `WebContentsView` แยกอิสระ (ไม่มี `preload` บน Web/HTML/PDF), บล็อก WebUSB/HID/Serial, ไฟล์ติดตั้งขนาดเล็กและกิน RAM ต่ำ |
| **Auto-Update & Feedback** | ระบบอัปเดตอัตโนมัติในตัวแอปผ่าน GitHub Releases (`ppm129/marknodown`) พร้อมตรวจสอบ SHA-512 และหน้าแจ้งปัญหา/ความต้องการเพิ่มเติมในเมนู **Help** |

## การติดตั้งและการอัปเดต

1. **ติดตั้งใหม่:** ดาวน์โหลด `MarkNoDown-Setup-1.2.4.exe` จาก [Releases (Latest)](https://github.com/ppm129/marknodown/releases/latest) แล้วดับเบิลคลิกติดตั้ง (ไม่ต้องใช้สิทธิ์ Administrator)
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
