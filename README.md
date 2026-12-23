<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="180" />
</p>

# MarkNoDown

> **Offline-First Markdown & Multi-Engine Diagram Studio**  
> **โปรแกรมดูและแก้ไขเอกสาร Markdown พร้อมระบบเรนเดอร์แผนภาพครบวงจรแบบออฟไลน์**

**Latest Version / เวอร์ชันล่าสุด:** `v1.1.1` (`2026-12-23`)  
**Credit:** Mark NRM  
**Download / ดาวน์โหลด:** [Releases → Latest (`MarkNoDown-Setup-1.1.1.exe`)](https://github.com/ppm129/marknodown/releases/latest)

---

## English

### Overview
**MarkNoDown** is a modern, lightweight desktop Markdown viewer and editor built for reading, note-taking, technical documentation, and diagram authoring — **100% offline** with strict HTML sanitization and automatic in-app updates.

> *Note:* This repository hosts official compiled releases and documentation only.

### Key Features
- **Read-First Preview & Live Block Editing**
  - Existing `.md` files open cleanly in **Preview** mode by default; newly created `.md` files open directly in **Preview Edit** mode with a visible blinking cursor.
  - **Every `Enter` Creates a New Block** — including paragraphs, headings, quotes, tables, code blocks, **bullets, numbered lists, checklists, and items inside Toggle blocks**.
  - **International Multi-Level List Hierarchy**:
    - Bullets: `•` → `◦` → `▪` (`disc` → `circle` → `square`)
    - Numbers: `1., 2., 3.` → `a., b., c.` → `i., ii., iii.` (`decimal` → `lower-alpha` → `lower-roman`)
    - `Tab` indents one level, `Shift+Tab` / `Backspace` at line start outdents one level, `Enter` keeps the same level, and automatic numbering preserves outer sequence.
  - **Free Drag & Drop + Multi-Block Move**: Drag the 6-dot handle (`⋮⋮`) to reorder single or multiple blocks (marquee drag-select, `Shift+Click`, or multi-block text selection) — including **moving blocks freely inside and out of Toggle blocks**.
  - **Toggle Auto-Focus**: Inserting a Toggle places the caret directly in the title line; `Enter` jumps into the Toggle body.
  - **Context-Aware Right-Click Menu**: Smart menu adapts to **text selection** (quick inline formatting + Cut/Copy/Paste/Clear), **multi-block selection** (Copy/Duplicate/Move/Clear/Delete), or **single block** (Turn Into, Copy/Paste, Add Below, Duplicate, Move Up/Down, Move out of Toggle, Delete).
  - **Quick Insert `/` Menu (32 commands)**: Headings, 4-size collapsible Toggle Blocks, inline formatting, lists/checklists, tables, callouts, code/math blocks, local/URL images, links, and 8 diagram templates.
- **Single-Row Smart Markdown Toolbar (No Scrollbar)**
  - Complete formatting set: `Undo/Redo`, `P / H1–H6`, `Bold/Italic/Underline/Strike/Highlight/Code/Superscript/Subscript/Clear`, lists/checklists, Quote, Callout, 4-size Toggles, Divider, Footnote, Link, Image, Table, Code Block, Inline Math, Math Block, 8 Diagrams, and Find.
  - Dynamically collapses overflowing tools into a **`⋯` (`More`)** popover instead of showing a scrollbar, with a direct **`X` Close** button on the bar.
  - **Drag Handle Docking**: Drag the toolbar handle to dock **Top**, **Bottom**, **Right**, or release mid-screen for a **2-row Floating Palette** — last position persists across restarts.
- **Tab Management**
  - **Drag to reorder tabs** freely.
  - **Right-click tab context menu**: Save, Save As, Rename File (inline dialog), Duplicate Tab, Copy File Path, Reveal in File Explorer, Close, Close Others, Close to the Right, and Close All (with unsaved prompts).
- **Offline Multi-Engine Diagrams**
  - Mermaid v11, Graphviz/DOT (WASM), Nomnoml UML, basic offline PlantUML, and sanitized SVG with inline zoom/pan and **Fullscreen Diagram Viewer** (`F` to fit, `Esc` to exit).
- **Built-in File Explorer & Google Drive Workspace**
  - Dual-pane **This PC** sidebar explorer with **Google Drive** quick-connect, Quick Access, local drives, Back/Up navigation, and inline Create/Rename/Recycle Bin actions.
- **Full Session Recovery, Export & Bilingual UI**
  - Restores all open tabs, unsaved drafts, view mode, zoom, theme, sidebar state, and toolbar position on reopen.
  - Export **Interactive HTML** and print-ready **PDF**, global Find & Replace (`Ctrl+F` / `Ctrl+H`), Light & Dark themes, Logo App Menu, and full **English / Thai** UI (default English).
- **In-App Auto-Update**
  - Checks GitHub Releases silently on launch and manually via **Logo Menu → Help → Check for Updates** or **About**.
  - Supports delta downloads (`.blockmap`) verified via **SHA-512** checksum and one-click **Restart & Update**.

### Installation
1. Download `MarkNoDown-Setup-1.1.1.exe` from the [Releases page](https://github.com/ppm129/marknodown/releases/latest).
2. Run the installer and follow the setup wizard (automatically associates `.md` and `.markdown` files).
3. If SmartScreen displays an unrecognized app notice (unsigned build), click **More info → Run anyway**.
4. **Already on `v1.1.0`?** Open **MarkNoDown → Logo Menu → Help → Check for Updates...** (or wait ~5 seconds after launch) to update automatically!

### Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | New / Open / Atomic Save |
| `Ctrl+Shift+S` / `Ctrl+W` | Save As / Close Tab |
| `Ctrl+F` / `Ctrl+H` | Find / Replace (all modes) |
| `Tab` / `Shift+Tab` | Indent / Outdent Bullet, Number, or Heading (`H1–H6`) |
| `Backspace` (line start) | Outdent list item / convert level 0 to paragraph |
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
- **โหมด Preview อ่านง่าย & แก้ไขสดแบบบล็อกอิสระ**
  - เปิดไฟล์ `.md` เดิมในโหมด **Preview** เป็นค่าเริ่มต้น และไฟล์ใหม่เปิดในโหมด **Preview Edit** พร้อมเคอร์เซอร์กระพริบชัดเจน
  - **กด `Enter` สร้าง Block ใหม่ทุกกรณี** ทั้งย่อหน้า, หัวข้อ, Quote, ตาราง, โค้ด, **Bullet, Number, Checklist และแถวภายใน Toggle**
  - **โครงสร้าง Bullet & Number หลายระดับมาตรฐานสากล:**
    - Bullet: `•` → `◦` → `▪` (`disc` → `circle` → `square`)
    - Number: `1., 2., 3.` → `a., b., c.` → `i., ii., iii.` (`decimal` → `lower-alpha` → `lower-roman`)
    - กด `Tab` เพื่อเพิ่มระดับย่อย, `Shift+Tab` หรือ `Backspace` หน้าสุดเพื่อลดระดับขึ้น, กด `Enter` ขึ้นบรรทัดใหม่ระดับเดิม และรันเลขลำดับอัตโนมัติ
  - **ลากย้ายอิสระและย้ายหลายบล็อกพร้อมกัน:** ลากปุ่ม 6 จุด (`⋮⋮`) เพื่อย้ายบล็อกเดี่ยวหรือหลายบล็อก (ลากคลุมพื้นที่ว่าง / `Shift+Click` / คลุมข้อความข้ามบล็อก) รวมถึง **ลากบล็อกออกจาก Toggle ได้อิสระ**
  - **Toggle Auto-Focus:** เมื่อเลือกสร้าง Toggle เคอร์เซอร์จะไปรอที่บรรทัดหัวข้อทันที พร้อมกด `Enter` ลงไปพิมพ์เนื้อหาด้านใน
  - **เมนูคลิกขวาอัจฉริยะ 3 โหมด:** ปรับเมนูตามบริบท — **คลุมข้อความ** (จัดรูปแบบด่วน/ตัด/คัดลอก/วาง/ล้างรูปแบบ), **เลือกหลายบล็อก** (คัดลอก/ทำสำเนา/เลื่อนขึ้นลง/ยกเลิกเลือก/ลบ) และ **บล็อกเดี่ยว** (เปลี่ยนรูปแบบ/คัดลอก/วาง/เพิ่ม/ทำสำเนา/เลื่อน/ย้ายออกจาก Toggle/ลบ)
- **แถบเครื่องมือ Markdown ครบชุด (แถวเดียว ไม่มี Scrollbar)**
  - ครบทุกเครื่องมือ: `Undo/Redo`, `P/H1–H6`, `ตัวหนา/เอียง/ขีดเส้นใต้/ขีดฆ่า/Highlight/Code/ตัวยก/ตัวห้อย/ล้างรูปแบบ`, รายการ/Checklist, Quote, Callout, Toggle 4 ขนาด, เส้นคั่น, Footnote, ลิงก์, รูปภาพ, ตาราง, Code Block, สมการในบรรทัด/บล็อก, แผนภาพ 8 รูปแบบ และค้นหา
  - เครื่องมือส่วนที่เกินพื้นที่จะรวมอยู่ในปุ่ม **`⋯` (`More`)** อัตโนมัติ (ไม่มี Scrollbar) พร้อมปุ่มปิด **`X`** บนแถบเครื่องมือโดยตรง
  - **ลากย้ายเปลี่ยนตำแหน่ง Dock:** ลากด้ามจับเพื่อวาง **บน / ล่าง / ขวา** หรือปล่อยกลางหน้าจอเป็น **เมนูลอย 2 แถว** พร้อมจำตำแหน่งล่าสุดอัตโนมัติ
- **จัดการแท็บไฟล์สะดวกยิ่งขึ้น**
  - ลากสลับตำแหน่งแท็บได้อย่างอิสระ
  - คลิกขวาบนแท็บ: บันทึก, บันทึกเป็น..., เปลี่ยนชื่อไฟล์, ทำสำเนาแท็บ, คัดลอกเส้นทางไฟล์, แสดงในโฟลเดอร์, ปิด, ปิดแท็บอื่น, ปิดด้านขวา และปิดทั้งหมด (พร้อมถามบันทึกก่อนปิด)
- **แผนภาพออฟไลน์, This PC & Google Drive, Export และอัปเดตอัตโนมัติ**
  - Mermaid v11, Graphviz/DOT (WASM), Nomnoml UML, PlantUML พื้นฐาน และ SVG พร้อมโหมดเต็มจอ (`F` พอดีจอ / `Esc` ออก)
  - Sidebar แบบ **This PC** สองฝั่งรองรับ **Google Drive**, กู้คืนแท็บและงานที่ยังไม่เซฟอัตโนมัติ, Export **HTML แบบ Interactive** และ **PDF**, รองรับ **EN / ไทย** (ค่าเริ่มต้น English)
  - ตรวจสอบและอัปเดตอัตโนมัติจาก GitHub Releases (`ppm129/marknodown`) พร้อมตรวจ **SHA-512** และกดรีสตาร์ตอัปเดตทันที

### การติดตั้งและอัปเดต
1. ดาวน์โหลด `MarkNoDown-Setup-1.1.1.exe` จากหน้า [Releases ล่าสุด](https://github.com/ppm129/marknodown/releases/latest)
2. เปิดไฟล์ติดตั้งและทำตามขั้นตอน (ผูกนามสกุลไฟล์ `.md` และ `.markdown` ให้อัตโนมัติ)
3. หาก SmartScreen แจ้งเตือนไฟล์ที่ยังไม่ได้เซ็นใบรับรอง ให้กด **More info → Run anyway**
4. **กรณีติดตั้ง `v1.1.0` ไว้แล้ว:** เปิดโปรแกรมแล้วไปที่ **โลโก้ → Help → ตรวจสอบอัปเดต...** (หรือรอ ~5 วินาทีหลังเปิดแอป) เพื่อดาวน์โหลดและอัปเดตอัตโนมัติได้ทันที!

### เครดิต / Credit
**Mark NRM**
