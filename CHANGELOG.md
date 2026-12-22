# Changelog / ประวัติการเปลี่ยนแปลง

## v1.1.0 (2026-12-22)

### English
- **Quick Insert `/` Menu (32 Markdown Commands)**: Headings (`H1–H4`, Normal), 4-size collapsible **Toggle Blocks** (`Normal`, `H1`, `H2`, `H3`), formatting marks, lists/checklists, tables, callouts, code/math blocks, local/URL image picker, links, and 8 diagram templates.
- **New Block Controls (`+ ⋮⋮`)**: Minimal `+` (insert clean blank line) and 6-dot handle opening the Block Actions menu (Turn into, Add below, Duplicate, Move up/down, Delete), plus direct `+` / Delete buttons on Diagram, Code, and Toggle cards.
- **Preview Edit UX**: Visible high-contrast blinking caret (`caret-color`) with auto-focus, clickable bottom padding to add a new line, and unified edit banner.
- **Full Session & Unsaved Draft Recovery**: Restores open tabs, unsaved drafts, view mode, zoom, theme, and sidebar state on reopen.
- **Native Unsaved Close Prompt**: 3-button confirmation dialog (**Yes** Save / **No** Discard / **Cancel**).
- **Dual-Pane "This PC" File Explorer & Google Drive**: Fast single-level browser with Google Drive quick-connect, Quick Access, local drives, Back/Up navigation, file sizes, and inline Create/Rename/Recycle Bin actions.
- **Logo App Menu & Collapsible Format Bar**: Clean headerless design with File/Edit/View/Language/Help inside the logo menu and collapsible Markdown toolbar.
- **In-App Auto-Update**: Integrated `electron-updater` linked to GitHub Releases (`ppm129/marknodown`) with automatic check, manual check, download progress banner, and **Restart & Update**.

### ภาษาไทย
- **เมนูคำสั่งด่วน `/` (32 คำสั่ง Markdown)**: หัวข้อ (`H1–H4`, ปกติ), **Toggle 4 ขนาด** (`Normal`, `H1`, `H2`, `H3`), จัดรูปแบบข้อความ, รายการ/Checklist, ตาราง, Callout, Code/Math, แนบรูปภาพจากเครื่องหรือ URL, ลิงก์ และแผนภาพ 8 รูปแบบ
- **ปุ่มจัดการบล็อก (`+ ⋮⋮`)**: ปุ่ม `+` เพิ่มบรรทัดเปล่าทันที และจุด 6 จุดเปิดเมนูจัดการบล็อก (เปลี่ยนรูปแบบ, เพิ่มด้านล่าง, ทำสำเนา, เลื่อนขึ้น/ลง, ลบ) พร้อมปุ่ม `+` / ลบ บนการ์ด Diagram, Code และ Toggle
- **ปรับปรุง UX โหมด Preview Edit**: แสดงเคอร์เซอร์กระพริบชัดเจน, Auto-focus, คลิกพื้นที่ด้านล่างเพื่อขึ้นบรรทัดใหม่ และรวมแถบคำแนะนำไว้ด้านบน
- **กู้คืนแท็บและงานที่ยังไม่บันทึก**: จดจำแท็บทั้งหมด, draft ที่ยังไม่เซฟ, มุมมอง, ซูม, ธีม และ Sidebar เมื่อปิดแล้วเปิดใหม่
- **ยืนยันก่อนปิดไฟล์ที่ยังไม่ Save**: กล่องข้อความ 3 ปุ่ม (**ใช่ (บันทึก) / ไม่ (ไม่บันทึก) / ยกเลิก**)
- **Sidebar แบบ This PC & Google Drive**: แถบซ้ายแสดง Google Drive / Quick Access / ไดรฟ์ในเครื่อง และฝั่งขวาแสดงโฟลเดอร์กับไฟล์ `.md` พร้อม Back/Up, ขนาดไฟล์ และสร้าง/เปลี่ยนชื่อ/ลบ
- **เมนูโลโก้ & ยุบ/ขยายแถบเครื่องมือ Markdown**: ซ่อนแถบเมนูระบบด้านบนแล้วย้ายเข้าใต้โลโก้ MarkNoDown พร้อมปุ่มยุบ/ขยายแถบเครื่องมือ
- **ระบบอัปเดตอัตโนมัติในตัวแอป**: เชื่อมต่อ GitHub Releases (`ppm129/marknodown`) รองรับตรวจอัตโนมัติ, กดตรวจเอง, แถบความคืบหน้า และปุ่มรีสตาร์ตเพื่ออัปเดต

---

## v1.0.2 (2026-12-21)
- Switched default language to English (`en`) with full `TH`/`EN` toggle.
- Opened `.md` files in read-only Preview mode by default.
- Refined About modal (version, release date, credit).
- Size optimization: installer **122.84 MB → 82.95 MB**, unpacked **485.81 MB → 256.18 MB**.
- RAM optimization: lazy-loaded diagram engines/editors/modals, bounded LRU diagram cache, Chromium/V8 memory tuning (**Private RAM -43.1%**).

## v1.0.0 (2026-12-21)
- Initial release of MarkNoDown with offline multi-engine diagrams, interactive HTML & PDF export, Find & Replace, Light/Dark themes, and zero-exposure issue/feature reporting.
