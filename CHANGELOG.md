# Changelog / ประวัติการเปลี่ยนแปลง

## v1.2.1 (2026-12-24)

### English
- **Independent Per-Type Zoom Memory (`60%`–`220%`)**:
  - Zoom levels are now tracked and persisted separately per tab type (`markdown`, `text`, and `notion`) via `zoomByKind` in `session.json` (with safe backward-compatible fallback for legacy sessions).
  - All tabs of the **same type** share the exact same zoom level without affecting tabs of other types.
  - `Ctrl + Scroll`, `Ctrl++` / `Ctrl+-` / `Ctrl+0`, menu Zoom controls, and StatusBar zoom reset apply strictly to the active tab type (`contentZoom = zoomByKind[activeTabKind]`).

### ภาษาไทย
- **แยกการจำระดับย่อ/ขยาย (Zoom) อิสระตามประเภทแท็บ (`60%`–`220%`)**:
  - บันทึกและกู้คืนระดับซูมแยกตามประเภทแท็บ (`markdown`, `text` และ `notion`) ผ่าน `zoomByKind` ใน `session.json` (รองรับไฟล์ session รุ่นเดิมอัตโนมัติ)
  - แท็บ **ประเภทเดียวกัน** จะแสดงขนาดเท่ากันทุกแท็บ โดยไม่ไปเปลี่ยนขนาดของแท็บประเภทอื่น
  - การปรับซูมผ่าน `Ctrl + Scroll`, `Ctrl++` / `Ctrl+-` / `Ctrl+0`, เมนูซูม และการรีเซ็ตบนแถบสถานะจะมีผลเฉพาะประเภทแท็บที่เปิดใช้งานอยู่เท่านั้น

---

## v1.2.0 (2026-12-23)

### English
- **Complete 17-Option Block Turn Into**: Added `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` conversions (preserving text) across the 6-dot block handle (`⋮⋮`), right-click Block menu, and right-click Text Selection menu.
- **Unlimited Multi-Tab Notion Web Viewer**:
  - Added Electron `WebContentsView` Notion tabs sharing one persistent sandboxed session (`persist:notion`, zero preload, no local filesystem access).
  - Defaults new Notion tabs to `https://www.notion.so/login` (goes straight to login when signed out or directly into the logged-in workspace when signed in).
  - Fixed OAuth/SSO popup blocking by natively allowing `WindowProxy`/`window.opener` handshakes with clean desktop Chrome User-Agent for Google, ChatGPT, Apple, Microsoft, and enterprise SSO.
  - Added **`Ctrl + Scroll`**, `Ctrl++`/`Ctrl+-`/`Ctrl+0` zoom (`60%`–`220%`) synchronized across Notion, `.md`, and `.txt` tabs and persisted across navigations.
- **Plain Text (`.txt`/`.log`/`.csv`/`.tsv`) Support & Offline Converter**:
  - Added full plain text editing with Word Wrap, case transforms, trim trailing spaces, remove blank lines, sort lines, and deduplicate lines.
  - Added pure offline rule-based **TXT → Markdown** converter (headings, lists, checklists, tables, dividers, key-values, URLs, SQL/JSON code blocks).
  - Added dockable **TXT Toolbar** and context-sensitive bar visibility (`.md` → Markdown bar, `.txt` → TXT bar, Notion → zero format bars with inline Back/Forward/Reload/Home in the top toolbar).
- **Adaptive Toolbar Overflow**: Removed permanently hardcoded `⋯` on the TXT bar (moving `Remove blank lines` directly onto the rail) and refined Markdown bar size estimates so tools collapse into `⋯` **only** when out of space.

### ภาษาไทย
- **เปลี่ยนรูปแบบบล็อก (Turn Into) ครบ 17 รูปแบบ**: เพิ่มการแปลงเป็น `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` (รักษาข้อความเดิมครบถ้วน) ทั้งจากปุ่มจุด 6 จุด (`⋮⋮`), เมนูคลิกขวาบนบล็อก และเมนูคลิกขวาขณะคลุมข้อความ
- **เปิดหน้าเว็บไซต์ Notion ได้ไม่จำกัดแท็บ**:
  - รองรับแท็บ Notion แบบ `WebContentsView` ใช้เซสชันร่วมกัน (`persist:notion`, sandbox เข้มงวด ไม่มี preload) ล็อกอินครั้งเดียวใช้งานได้ทุกแท็บ
  - ตั้งค่าเริ่มต้นเป็น `https://www.notion.so/login` เพื่อให้เปิดหน้า Login เมื่อยังไม่ได้เข้าสู่ระบบ และพาเข้าหน้า Workspace ที่ล็อกอินอยู่ทันทีเมื่อมีเซสชันแล้ว
  - แก้ปัญหาบล็อก Popup ระหว่างล็อกอินด้วย Google, ChatGPT, Apple, Microsoft และ SSO ให้ใช้งานได้ตามปกติ
  - รองรับการย่อ/ขยาย **`Ctrl + Scroll`** และคีย์ลัด `Ctrl++` / `Ctrl+-` / `Ctrl+0` (`60%`–`220%`) ซิงก์ร่วมกับไฟล์ `.md` และ `.txt` พร้อมจำค่าข้ามการเปลี่ยนหน้า
- **รองรับไฟล์ `.txt`/`.log`/`.csv`/`.tsv` & แปลงเป็น `.md` แบบออฟไลน์**:
  - รองรับ Word Wrap, แปลงตัวพิมพ์, ตัดช่องว่างท้ายบรรทัด, ลบบรรทัดว่าง, เรียงบรรทัด และลบบรรทัดซ้ำ
  - แปลง `.txt` เป็นแท็บ `.md` อัตโนมัติแบบไม่ต้องใช้ AI (หัวข้อ, รายการ, Checklist, ตาราง, เส้นคั่น, key-value, ลิงก์, SQL/JSON)
  - แถบเครื่องมือปรับตามประเภทแท็บ (`.md` → แถบ Markdown, `.txt` → แถบ TXT, Notion → ซ่อนแถบเครื่องมือเพิ่มพื้นที่ทำงาน)
- **แถบเครื่องมือแสดงปุ่มครบตามพื้นที่จริง**: นำปุ่ม `⋯` แบบตายตัวออกจากแถบ TXT (ย้าย `ลบบรรทัดว่าง` ขึ้นมาบนแถบ) และปรับการคำนวณพื้นที่แถบ Markdown ให้ตัดเข้า `⋯` **เฉพาะเมื่อพื้นที่ไม่พอจริง ๆ** เท่านั้น

---

## v1.1.1 (2026-12-23)

### English
- **Enter Always Creates a New Block**: Every `Enter` creates an independent block — including paragraphs, headings, quotes, tables, code blocks, **bullets, numbered lists, checklists, and items inside Toggle blocks**.
- **International Multi-Level List Hierarchy**:
  - Bullets: `•` → `◦` → `▪` (`disc` → `circle` → `square`)
  - Numbers: `1., 2., 3.` → `a., b., c.` → `i., ii., iii.` (`decimal` → `lower-alpha` → `lower-roman`)
  - `Tab` indents one level, `Shift+Tab` / `Backspace` at line start outdents one level, `Enter` creates a new block at the same level, and auto-numbering preserves outer sequence (matching in Preview Edit, Preview, and HTML/PDF export).
- **Multi-Block Selection & Free Drag-and-Drop**: Drag the 6-dot handle (`⋮⋮`) to reorder single or multiple blocks (marquee drag-select, `Shift+Click`, or multi-block text selection) with moving-count badge.
- **Enhanced Toggle Blocks**: Auto-focuses the Toggle title immediately when inserted; every inner line is an independent block that can be dragged inside or **dragged directly out of the Toggle** (plus a 1-click **Move out of Toggle** action).
- **Context-Aware Right-Click Menu (3 Modes)**: Adapts automatically for **text selection** (quick inline format strip + Cut/Copy/Paste/Clear), **multi-block selection** (Copy/Duplicate/Move/Clear/Delete), and **single block** (Turn Into grid, Copy/Paste, Add Below, Duplicate, Move Up/Down, Move out of Toggle, Delete).
- **Tab Drag-to-Reorder & Context Menu**: Drag tabs freely to reorder; right-click tabs for Save, Save As, Rename (inline modal), Duplicate, Copy Path, Reveal in File Explorer, Close, Close Others, Close to the Right, and Close All.
- **Smart Single-Row Markdown Toolbar (No Scrollbar) & Floating 2-Row Mode**: Complete formatting tools (`H1–H6`, `Underline`, `Highlight`, `Superscript`, `Subscript`, `Clear Format`, `Toggle` dropdown, `Footnote`, `Inline Math`, `Math Block`, 8 Diagrams). Overflow moves automatically into a **`⋯` (`More`)** popover instead of scrolling, with a direct **`X` Close** button and drag-handle docking to **Top**, **Bottom**, **Right**, or a **2-row Floating Palette** (position persisted across restarts).

### ภาษาไทย
- **กด `Enter` สร้าง Block ใหม่ทุกกรณี**: รองรับทั้งย่อหน้า, หัวข้อ, Quote, ตาราง, โค้ด, **Bullet, Number, Checklist และแถวภายใน Toggle**
- **โครงสร้าง Bullet & Number หลายระดับมาตรฐานสากล**:
  - Bullet: `•` → `◦` → `▪` (`disc` → `circle` → `square`)
  - Number: `1., 2., 3.` → `a., b., c.` → `i., ii., iii.` (`decimal` → `lower-alpha` → `lower-roman`)
  - กด `Tab` เพิ่มระดับย่อย, `Shift+Tab` หรือ `Backspace` หน้าสุดเพื่อลดระดับขึ้น, `Enter` สร้างบล็อกใหม่ระดับเดิม และรันเลขลำดับอัตโนมัติ (แสดงผลตรงกันทั้ง Preview Edit, Preview และไฟล์ Export HTML/PDF)
- **เลือกและลากย้ายหลายบล็อกพร้อมกัน**: ลากปุ่ม 6 จุด (`⋮⋮`) ย้ายได้ทั้งบล็อกเดี่ยวและหลายบล็อก (ลากคลุมพื้นที่ว่าง / `Shift+Click` / คลุมข้อความข้ามบล็อก) พร้อมป้ายแสดงจำนวนบล็อกที่กำลังย้าย
- **ปรับปรุง Toggle Blocks**: โฟกัสที่บรรทัดหัวข้อทันทีเมื่อแทรก, ทุกแถวด้านในเป็นบล็อกอิสระ ลากสลับหรือ **ลากออกจาก Toggle ได้อิสระ** พร้อมปุ่มลัด **ย้ายออกจาก Toggle**
- **เมนูคลิกขวาอัจฉริยะ 3 โหมด**: ปรับตามบริบท — **คลุมข้อความ** (แถบจัดรูปแบบด่วน/ตัด/คัดลอก/วาง/ล้างรูปแบบ), **เลือกหลายบล็อก** (คัดลอก/ทำสำเนา/เลื่อน/ยกเลิกเลือก/ลบ) และ **บล็อกเดี่ยว** (เปลี่ยนรูปแบบ/คัดลอก/วาง/เพิ่ม/ทำสำเนา/เลื่อน/ย้ายออกจาก Toggle/ลบ)
- **ลากสลับแท็บ & เมนูคลิกขวาบนแท็บ**: ลากแท็บเรียงลำดับอิสระ และคลิกขวาเพื่อบันทึก, บันทึกเป็น..., เปลี่ยนชื่อไฟล์, ทำสำเนา, คัดลอกเส้นทาง, แสดงในโฟลเดอร์, ปิด, ปิดแท็บอื่น, ปิดด้านขวา และปิดทั้งหมด
- **Markdown Toolbar ครบชุด (แถวเดียว ไม่มี Scrollbar) & เมนูลอย 2 แถว**: เพิ่มเครื่องมือครบถ้วน (`H1–H6`, `Underline`, `Highlight`, `Superscript`, `Subscript`, `Clear Format`, `Toggle`, `Footnote`, `Inline Math`, 8 Diagrams) รวมเครื่องมือที่เกินเข้าเมนู **`⋯` (`More`)** แทนการ Scroll, เพิ่มปุ่มปิด **`X`** บนแถบ และลากด้ามจับเพื่อวาง **บน / ล่าง / ขวา** หรือ **ลอย 2 แถว** พร้อมจำตำแหน่งล่าสุด

---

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
