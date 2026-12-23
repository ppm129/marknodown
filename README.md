<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="180" />
</p>

# MarkNoDown

> **Offline-First Markdown, Plain Text & Multi-Engine Diagram Studio — with Integrated Notion Web Tabs**  
> **โปรแกรมดูและแก้ไขเอกสาร Markdown / TXT พร้อมเรนเดอร์แผนภาพครบวงจรแบบออฟไลน์ และเปิดหน้า Notion แบบหลายแท็บ**

**Latest Version / เวอร์ชันล่าสุด:** `v1.2.0` (`2026-12-23`)  
**Credit:** Mark NRM  
**Download / ดาวน์โหลด:** [Releases → Latest (`MarkNoDown-Setup-1.2.0.exe`)](https://github.com/ppm129/marknodown/releases/latest)

---

## English

### Overview
**MarkNoDown** is a modern, lightweight desktop Markdown & plain text viewer and editor built for reading, note-taking, technical documentation, and diagram authoring — **100% offline** for local documents with strict HTML sanitization, integrated **multi-tab Notion web viewer**, and automatic in-app updates.

> *Note:* This repository hosts official compiled releases and documentation only.

### What's New in `v1.2.0`
- **Complete 17-Option Block Turn Into**: Convert any block (preserving text) across `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` from the 6-dot handle (`⋮⋮`), right-click Block menu, and right-click Text Selection menu.
- **Unlimited Multi-Tab Notion Web Viewer**:
  - Open unlimited Notion tabs side by side sharing a single sandboxed `persist:notion` session (no preload; zero local filesystem exposure).
  - Opens directly to `https://www.notion.so/login` (redirects straight into your workspace when already signed in).
  - Fixed OAuth/SSO login popups for Google, ChatGPT, Apple, Microsoft, and enterprise SSO.
  - Full **`Ctrl + Scroll`** and `Ctrl++` / `Ctrl+-` / `Ctrl+0` zoom synchronized across Notion, `.md`, and `.txt` tabs (`60%`–`220%`).
- **Plain Text (`.txt` / `.log` / `.csv` / `.tsv`) Support & Offline Converter**:
  - Open and edit plain text files with Word Wrap, case transforms, trim, remove blank lines, sort, and deduplicate.
  - One-click **offline, rule-based TXT → Markdown converter** (headings, lists, checklists, tables, dividers, key-values, URLs, SQL/JSON code blocks).
  - Dockable, context-sensitive **TXT Toolbar** (Markdown bar for `.md`, TXT bar for `.txt`, clean distraction-free top bar for Notion).
- **Adaptive Toolbar Overflow**: Both Markdown and TXT toolbars now show every button directly while space remains and collapse into the `⋯` (`More`) popover only when genuinely out of space.

### Key Features
- **Read-First Preview & Live Block Editing**: Existing `.md` files open in **Preview** mode; new `.md` files open in **Preview Edit** mode with a visible blinking cursor, `/` quick-insert menu (32 commands), `Enter` new-block creation everywhere, multi-level list hierarchy (`• → ◦ → ▪`, `1. → a. → i.`), drag-and-drop single/multi-block reorder (including inside & out of Toggles), and 3-mode right-click menu.
- **Tab Management & Dockable Toolbars**: Drag tabs to reorder, right-click tab file actions, and drag-dock toolbars to **Top**, **Bottom**, **Right**, or **2-row Floating Palette**.
- **Offline Multi-Engine Diagrams**: Mermaid v11, Graphviz/DOT (WASM), Nomnoml UML, basic offline PlantUML, and sanitized SVG with inline zoom/pan and **Fullscreen Diagram Viewer** (`F` to fit, `Esc` to exit).
- **Built-in File Explorer & Google Drive Workspace**: Dual-pane **This PC** sidebar with **Google Drive** quick-connect, Quick Access, local drives, and inline Create/Rename/Recycle Bin actions.
- **Full Session Recovery, Export & Bilingual UI**: Restores tabs, unsaved drafts, zoom, theme, sidebar, and toolbar position on reopen; Interactive HTML & print-ready PDF export; global Find & Replace (`Ctrl+F` / `Ctrl+H`); Light/Dark themes; full **English / Thai** UI (default English).
- **In-App Auto-Update**: Checks GitHub Releases (`ppm129/marknodown`) silently on launch and manually via **Logo Menu → Help → Check for Updates** or **About**, with delta `.blockmap` downloads verified via **SHA-512**.

### Installation
1. Download `MarkNoDown-Setup-1.2.0.exe` from the [Releases page](https://github.com/ppm129/marknodown/releases/latest).
2. Run the installer and follow the setup wizard (automatically associates `.md` and `.markdown` files).
3. If SmartScreen displays an unrecognized app notice (unsigned build), click **More info → Run anyway**.
4. **Already on `v1.1.0` or `v1.1.1`?** Open **MarkNoDown → Logo Menu → Help → Check for Updates...** (or wait ~5 seconds after launch) to update automatically!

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
| `Ctrl + Scroll` / `Ctrl+0` | Zoom `.md` / `.txt` / Notion / Reset 100% |
| `F11` | Toggle Fullscreen |
| `F` / `Esc` (Diagram Viewer) | Fit Diagram / Exit Fullscreen |

### Privacy & Security
- Works completely offline for local `.md`/`.txt` documents — no telemetry, no analytics, and no document uploads.
- Notion web tabs run inside a strict sandboxed session with **zero preload** and no access to local filesystem APIs.
- Rendered HTML and SVGs are sanitized via **DOMPurify** under a strict **Content Security Policy (CSP)**.
- See [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md) for details.

---

## ภาษาไทย

### ภาพรวม
**MarkNoDown** คือโปรแกรมดูและแก้ไขไฟล์ Markdown และไฟล์ข้อความ (`.txt`) บนเดสก์ท็อป พร้อมระบบเรนเดอร์แผนภาพครบวงจร **ทำงานแบบออฟไลน์ 100%** สำหรับเอกสารในเครื่อง รองรับการเปิดหน้า **Notion แบบหลายแท็บ** และระบบอัปเดตอัตโนมัติในตัวโปรแกรม

> *หมายเหตุ:* Repository นี้ใช้สำหรับเผยแพร่ไฟล์ติดตั้งอย่างเป็นทางการและเอกสารประกอบเท่านั้น

### มีอะไรใหม่ใน `v1.2.0`
- **เปลี่ยนรูปแบบบล็อก (Turn Into) ครบ 17 รูปแบบ**: แปลงบล็อกพร้อมรักษาข้อความเดิมได้ทั้ง `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` จากปุ่มจุด 6 จุด (`⋮⋮`), เมนูคลิกขวาบนบล็อก และเมนูคลิกขวาขณะคลุมข้อความ
- **เปิดหน้าเว็บไซต์ Notion ได้ไม่จำกัดแท็บ**:
  - ใช้เซสชันร่วมกัน (`persist:notion` แบบ sandbox เข้มงวด ไม่มี preload และไม่สามารถเข้าถึงไฟล์ในเครื่องได้) ล็อกอินครั้งเดียวใช้งานได้ทุกแท็บ
  - เปิดตรงไปยัง `https://www.notion.so/login` เมื่อยังไม่ได้ล็อกอิน และเข้าสู่หน้าหลักที่ล็อกอินอยู่ทันทีเมื่อมีเซสชันแล้ว
  - แก้ไขปัญหาหน้าต่าง Popup สำหรับล็อกอินด้วย Google, ChatGPT, Apple, Microsoft และ SSO ให้ใช้งานได้สมบูรณ์
  - รองรับการย่อ/ขยาย **`Ctrl + Scroll`** และคีย์ลัด `Ctrl++` / `Ctrl+-` / `Ctrl+0` ซิงก์ระดับซูม (`60%`–`220%`) แบบเดียวกับไฟล์ `.md` และ `.txt`
- **รองรับไฟล์ `.txt` / `.log` / `.csv` / `.tsv` & แปลงเป็น `.md` แบบออฟไลน์**:
  - เปิด/แก้ไขไฟล์ข้อความ พร้อมตัดบรรทัดอัตโนมัติ (Word Wrap), แปลงตัวพิมพ์, ตัดช่องว่างท้ายบรรทัด, ลบบรรทัดว่าง, เรียงบรรทัด และลบบรรทัดซ้ำ
  - แปลง `.txt` เป็นแท็บ `.md` อัตโนมัติแบบไม่ต้องใช้ AI (หัวข้อ, รายการ, Checklist, ตาราง, เส้นคั่น, key-value, ลิงก์ และบล็อกโค้ด SQL/JSON)
  - แถบเครื่องมือปรับตามชนิดแท็บอัตโนมัติ (`.md` แสดงแถบ Markdown, `.txt` แสดงแถบ TXT, Notion ซ่อนแถบเครื่องมือเพื่อเพิ่มพื้นที่ใช้งาน)
- **แถบเครื่องมือแสดงปุ่มครบตามพื้นที่จริง**: ทั้งแถบ Markdown และ TXT จะแสดงเครื่องมือทั้งหมดตราบใดที่ยังมีพื้นที่ว่าง และย้ายลงเมนู `⋯` (`More`) เฉพาะเมื่อพื้นที่ไม่พอจริง ๆ เท่านั้น

### การติดตั้งและอัปเดต
1. ดาวน์โหลด `MarkNoDown-Setup-1.2.0.exe` จากหน้า [Releases ล่าสุด](https://github.com/ppm129/marknodown/releases/latest)
2. เปิดไฟล์ติดตั้งและทำตามขั้นตอน (ผูกนามสกุลไฟล์ `.md` และ `.markdown` ให้อัตโนมัติ)
3. หาก SmartScreen แจ้งเตือนไฟล์ที่ยังไม่ได้เซ็นใบรับรอง ให้กด **More info → Run anyway**
4. **กรณีติดตั้ง `v1.1.0` หรือ `v1.1.1` ไว้แล้ว:** เปิดโปรแกรมแล้วไปที่ **โลโก้ → Help → ตรวจสอบอัปเดต...** (หรือรอ ~5 วินาทีหลังเปิดแอป) เพื่อดาวน์โหลดและอัปเดตอัตโนมัติได้ทันที!

### เครดิต / Credit
**Mark NRM**
