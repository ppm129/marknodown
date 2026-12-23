# Changelog / ประวัติการเปลี่ยนแปลง

## v1.2.2 (2026-12-24)

### English
- **Universal Multi-Tab Web Browser**:
  - Generalized Notion-only web tabs into universal HTTP/HTTPS web tabs supporting any website, `localhost` dev servers, and Google search queries.
  - Replaced Notion-only labels/badges (`N` / `N+`) with generic **Web** controls and globe icon, while preserving the existing sandboxed `persist:notion` session so logins and cookies stay intact.
  - Added a compact **single-row inline URL address bar** inside the top toolbar (`Ctrl+L` to focus/select, auto-focus on new blank tab) to preserve maximum workspace height.
  - Routes `target="_blank"` links directly into new Web tabs (`notion:open-new-tab`) while keeping OAuth/SSO popups working natively with zero preload.
- **Direct Native Download Save/Browse Dialog**:
  - Eliminated blank white popup windows during web downloads by keeping popup windows hidden until navigating to a non-`about:blank` page.
  - Wired `will-download` with `item.setSaveDialogOptions` so Windows immediately displays the native **Save As / Browse** dialog (defaulting to the Downloads folder) and destroys download-only popups when finished.
- **Real Website Favicons on Tabs**:
  - Captures each site's favicon via `page-favicon-updated`, refreshes cleanly on origin change, persists in `session.json`, and displays it in the tab bar with a `Globe` fallback on error.

### ภาษาไทย
- **แท็บเว็บไซต์เปิดได้ทุกเว็บไซต์**:
  - ปรับแท็บ Notion เดิมให้เปิดได้ทุกเว็บไซต์ `http://` / `https://` รวมถึง `localhost` และการค้นหา Google
  - นำเมนูเฉพาะ Notion (`N` / `N+`) ออก เปลี่ยนเป็น **เว็บ / Web** และไอคอนลูกโลก พร้อมคงเซสชัน `persist:notion` ไว้เพื่อให้การล็อกอินเดิมยังอยู่ครบ
  - เพิ่ม **ช่องใส่ URL ในแถบด้านบนแถวเดียว** (ไม่กินพื้นที่แสดงผล, กด `Ctrl+L` เพื่อโฟกัสช่อง URL และโฟกัสอัตโนมัติเมื่อเปิดแท็บเว็บใหม่)
  - ลิงก์ `target="_blank"` เปิดเป็นแท็บเว็บใหม่ภายในโปรแกรมอัตโนมัติ และ popup ล็อกอิน OAuth/SSO ยังคงทำงานได้สมบูรณ์โดยไม่มี `preload`
- **ดาวน์โหลดไฟล์ขึ้นหน้าต่าง Browse/Save ทันที**:
  - ซ่อนหน้าต่าง popup เริ่มต้นจนกว่าจะโหลดหน้าเว็บจริง (ไม่ใช่ `about:blank`) จึงไม่เด้งหน้าต่างขาวว่างเปล่ามาบังจอ
  - ผูก `will-download` + `item.setSaveDialogOptions` ให้ Windows เปิดหน้าต่าง **Save As / Browse** เลือกที่เก็บไฟล์ทันที และปิด popup ดาวน์โหลดอัตโนมัติเมื่อเสร็จ
- **แสดงไอคอนจริง (Favicon) ของเว็บไซต์บนแท็บ**:
  - ดึงไอคอนจริงจาก `page-favicon-updated`, ล้างค่าเก่าเมื่อเปลี่ยนโดเมน, บันทึก/กู้คืนใน `session.json` และแสดงบนแท็บพร้อมไอคอนลูกโลกสำรองกรณีโหลดไม่สำเร็จ

---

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
- **Enter Always Creates a New Block**, **International Multi-Level List Hierarchy** (`• → ◦ → ▪`, `1. → a. → i.`), **Multi-Block Selection & Free Drag-and-Drop**, **Enhanced Toggle Blocks** (auto-focus + drag out), **3-Mode Context-Aware Right-Click Menu**, **Tab Drag-to-Reorder & Context Menu**, and **Smart Single-Row Markdown Toolbar + Floating 2-Row Mode**.

### ภาษาไทย
- **กด `Enter` สร้าง Block ใหม่ทุกกรณี**, **Bullet & Number หลายระดับมาตรฐานสากล**, **เลือกและลากย้ายหลายบล็อกพร้อมกัน**, **Toggle Auto-Focus และลากออกจาก Toggle ได้อิสระ**, **เมนูคลิกขวาอัจฉริยะ 3 โหมด**, **ลากสลับแท็บ & เมนูคลิกขวาบนแท็บ** และ **Markdown Toolbar แถวเดียวไม่มี Scrollbar + เมนูลอย 2 แถว**

---

## v1.1.0 (2026-12-22)
- Quick Insert `/` Menu (32 commands), `+ ⋮⋮` block controls, Preview Edit visible caret, full session & draft recovery, native 3-button unsaved close prompt, dual-pane This PC + Google Drive explorer, logo menu, and in-app auto-update.

## v1.0.2 (2026-12-21)
- Default English locale, Preview mode default for `.md`, size optimization (82.95 MB installer), and RAM optimization (**Private RAM -43.1%**).

## v1.0.0 (2026-12-21)
- Initial release of MarkNoDown with offline multi-engine diagrams, interactive HTML & PDF export, Find & Replace, Light/Dark themes, and zero-exposure issue/feature reporting.
