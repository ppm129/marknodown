<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="180" />
</p>

# MarkNoDown

> **Offline-First Markdown & Multi-Engine Diagram Studio**  
> **โปรแกรมดูและแก้ไขเอกสาร Markdown พร้อมระบบเรนเดอร์แผนภาพครบวงจรแบบออฟไลน์**

**Latest Version / เวอร์ชันล่าสุด:** `v1.1.0` (`2026-12-22`)  
**Credit:** Mark NRM  
**Download / ดาวน์โหลด:** [Releases → Latest (`MarkNoDown Setup 1.1.0.exe`)](https://github.com/ppm129/marknodown/releases/latest)

---

## English

### Overview
**MarkNoDown** is a modern, lightweight desktop Markdown viewer and editor built for reading, note-taking, technical documentation, and diagram authoring — **100% offline** with strict HTML sanitization and automatic in-app updates.

> *Note:* This repository hosts official compiled releases and documentation only.

### Key Features
- **Read-First Preview & Live Editing**
  - Existing `.md` files open cleanly in **Preview** mode by default.
  - Newly created `.md` files open directly in **Preview Edit** mode with a visible blinking cursor and one-click switch back to read-only Preview.
  - **Quick Insert `/` Menu (32 commands)**: Headings (`H1–H4`, Normal), **4-size Collapsible Toggle Blocks** (`Normal`, `H1`, `H2`, `H3`), Bold/Italic/Strikethrough/Inline Code, Bullet/Numbered/Task Lists, Tables, Quotes, Callouts, Code Blocks, Dividers, KaTeX Math, Local/URL Images, Links, and 8 Diagram Templates.
  - **Minimal Block Handle (`+ ⋮⋮`)**: Click `+` to add a clean blank line below; click the 6-dot handle to Turn Into, Add Below, Duplicate, Move Up/Down, or Delete any block (including Diagram, Code, and Toggle cards).
- **Offline Multi-Engine Diagrams**
  - Mermaid v11 (Flowchart, Sequence, ER, Gantt, Mindmap, etc.), Graphviz/DOT (WASM), Nomnoml UML, basic offline PlantUML, and sanitized SVG.
  - Auto-fitted inline diagrams with inline zoom/pan and **Fullscreen Diagram Viewer** (`F` to fit, `Esc` to exit).
- **Built-in File Explorer & Google Drive Workspace**
  - Dual-pane **This PC** sidebar explorer with **Google Drive** quick-connect (when Drive for Desktop is mounted), Quick Access, local drives, Back/Up navigation, and inline Create/Rename/Recycle Bin actions.
- **Full Session & Draft Recovery**
  - Automatically restores all open tabs, unsaved drafts, view mode, zoom, theme, and sidebar state on reopen.
  - Native 3-button unsaved close prompt (**Yes** Save / **No** Discard / **Cancel**).
- **Export, Search & Bilingual UI**
  - Export self-contained **Interactive HTML** (with inline zoom, fullscreen diagram modal, and theme toggle) and print-ready **PDF**.
  - Global Find & Replace (`Ctrl+F` / `Ctrl+H`), Light & Dark themes, Logo App Menu (clean borderless header), collapsible Markdown toolbar, and full **English / Thai** UI (`TH`/`EN` toggle, default English).
- **In-App Auto-Update**
  - Checks GitHub Releases silently on launch and manually via **Logo Menu → Help → Check for Updates** or **About**.
  - Supports delta downloads (`.blockmap`) verified via **SHA-512** checksum and one-click **Restart & Update**.

### Installation
1. Download `MarkNoDown Setup 1.1.0.exe` from the [Releases page](https://github.com/ppm129/marknodown/releases/latest).
2. Run the installer and follow the setup wizard (automatically associates `.md` and `.markdown` files).
3. If SmartScreen displays an unrecognized app notice (unsigned build), click **More info → Run anyway**.

### Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | New / Open / Atomic Save |
| `Ctrl+Shift+S` / `Ctrl+W` | Save As / Close Tab |
| `Ctrl+F` / `Ctrl+H` | Find / Replace (all modes) |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Editor / Split / Preview |
| `Ctrl+\` | Toggle Sidebar Explorer |
| `Ctrl + Scroll` / `Ctrl+0` | Zoom content / Reset 100% |
| `F11` | Toggle Fullscreen |
| `F` / `Esc` (Diagram Viewer) | Fit Diagram / Exit Fullscreen |

### Privacy & Security
- Works completely offline — no telemetry, no analytics, and no document uploads.
- Rendered HTML and SVGs are strictly sanitized via **DOMPurify** under a strict **Content Security Policy (CSP)**.
- See [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md) for details.

---

## ภาษาไทย

### ภาพรวม
**MarkNoDown** คือโปรแกรมดูและแก้ไขไฟล์ Markdown บนเดสก์ท็อปที่ออกแบบมาเพื่อการอ่าน จดบันทึก จัดทำเอกสารเทคนิค และออกแบบแผนภาพได้ครบวงจร **ทำงานแบบออฟไลน์ 100%** พร้อมระบบป้องกัน XSS และระบบอัปเดตอัตโนมัติในตัวโปรแกรม

> *หมายเหตุ:* Repository นี้ใช้สำหรับเผยแพร่ไฟล์ติดตั้งอย่างเป็นทางการและเอกสารประกอบเท่านั้น

### ความสามารถเด่น
- **โหมด Preview อ่านง่าย & แก้ไขสดบนหน้า Preview**
  - เปิดไฟล์ `.md` เดิมในโหมด **Preview** เป็นค่าเริ่มต้น
  - เมื่อสร้างไฟล์ `.md` ใหม่ จะเปิดในโหมด **Preview Edit** พร้อมเคอร์เซอร์กระพริบชัดเจน และสลับกลับโหมดอ่านอย่างเดียวได้ในคลิกเดียว
  - **เมนูคำสั่งด่วน `/` (32 คำสั่ง)**: หัวข้อ (`H1–H4`, ปกติ), **กล่องพับเก็บ Toggle 4 ขนาด** (`Normal`, `H1`, `H2`, `H3`), ตัวหนา/เอียง/ขีดฆ่า/โค้ดในบรรทัด, รายการจุด/ตัวเลข/Checklist, ตาราง, Quote, Callout, Code Block, เส้นคั่น, สมการ KaTeX, **แนบรูปภาพจากเครื่องหรือ URL**, ลิงก์ และแผนภาพ 8 รูปแบบ
  - **ปุ่มจัดการบล็อก (`+ ⋮⋮`)**: กด `+` เพื่อขึ้นบรรทัดเปล่าใหม่ทันที และกดจุด 6 จุดเพื่อเปลี่ยนรูปแบบ, เพิ่มบล็อกด้านล่าง, ทำสำเนา, เลื่อนขึ้น/ลง หรือลบบล็อก (รวมถึงลบการ์ด Diagram, Code และ Toggle ได้ทันที)
- **เรนเดอร์แผนภาพครบวงจรแบบออฟไลน์**
  - Mermaid v11 (Flowchart, Sequence, ER, Gantt, Mindmap ฯลฯ), Graphviz/DOT (WASM), Nomnoml UML, PlantUML พื้นฐาน และ SVG ที่ผ่านการกรองความปลอดภัย
  - แสดงแผนภาพพอดีกรอบอัตโนมัติ ย่อ/ขยายและลากเลื่อนได้ทั้งใน Preview และโหมดเต็มจอ (`F` เต็ม Diagram / `Esc` ออก)
- **ตัวจัดการไฟล์แบบ This PC & รองรับ Google Drive**
  - แท็บ **Files** แบบสองฝั่ง แสดง **Google Drive** (เมื่อติดตั้ง Drive for Desktop), Quick Access และไดรฟ์ทั้งหมดในเครื่อง พร้อมปุ่ม Back/Up, แสดงขนาดไฟล์ และสร้าง/เปลี่ยนชื่อ/ย้ายไปถังขยะได้ทันที
- **จดจำงานที่เปิดค้างไว้และปกป้องไฟล์**
  - เมื่อปิดและเปิดโปรแกรมใหม่ จะกู้คืนแท็บที่เปิดค้างไว้ทั้งหมด รวมถึงงานที่ยังไม่ได้บันทึก (Draft Recovery)
  - เมื่อปิดไฟล์ที่ยังไม่ได้บันทึกจะมีกล่องยืนยัน **ใช่ (บันทึก) / ไม่ (ไม่บันทึก) / ยกเลิก**
- **Export, ค้นหา และรองรับ 2 ภาษา (EN / ไทย)**
  - Export เป็น **HTML แบบ Interactive** (ซูม/เต็มจอ Diagram และสลับ Light/Dark ได้) และ **PDF** พร้อมพิมพ์
  - Find & Replace ทุกโหมด (`Ctrl+F` / `Ctrl+H`), เมนูโปรแกรมซ่อนใต้โลโก้, ยุบ/ขยายแถบเครื่องมือ Markdown และสลับภาษา **EN / TH** ได้ทั้งแอป (ค่าเริ่มต้น English)
- **อัปเดตอัตโนมัติจากในตัวโปรแกรม**
  - ตรวจสอบเวอร์ชันใหม่จาก GitHub Releases อัตโนมัติหลังเปิดแอป และกดตรวจเองได้จาก **โลโก้ → Help → ตรวจสอบอัปเดต...** หรือในหน้า **About**
  - ดาวน์โหลดเฉพาะส่วนต่าง (`.blockmap`) พร้อมตรวจสอบ **SHA-512** และกด **รีสตาร์ตและอัปเดต** ได้ทันที

### การติดตั้ง
1. ดาวน์โหลด `MarkNoDown Setup 1.1.0.exe` จากหน้า [Releases ล่าสุด](https://github.com/ppm129/marknodown/releases/latest)
2. เปิดไฟล์ติดตั้งและทำตามขั้นตอน (ผูกนามสกุลไฟล์ `.md` และ `.markdown` ให้อัตโนมัติ)
3. หาก SmartScreen แจ้งเตือนไฟล์ที่ยังไม่ได้เซ็นใบรับรอง ให้กด **More info → Run anyway**

### เครดิต / Credit
**Mark NRM**
