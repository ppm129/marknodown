<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="180" />
</p>

# MarkNoDown

> **Offline-First Markdown, Plain Text & Multi-Engine Diagram Studio — with Integrated Notion Web Tabs**  
> **โปรแกรมดูและแก้ไขเอกสาร Markdown / TXT พร้อมเรนเดอร์แผนภาพครบวงจรแบบออฟไลน์ และเปิดหน้า Notion แบบหลายแท็บ**

**Latest Version / เวอร์ชันล่าสุด:** `v1.2.1` (`2026-12-24`)  
**Credit:** Mark NRM  
**Download / ดาวน์โหลด:** [Releases → Latest (`MarkNoDown-Setup-1.2.1.exe`)](https://github.com/ppm129/marknodown/releases/latest)

---

## English

### Overview
**MarkNoDown** is a modern, lightweight desktop Markdown & plain text viewer and editor built for reading, note-taking, technical documentation, and diagram authoring — **100% offline** for local documents with strict HTML sanitization, integrated **multi-tab Notion web viewer**, and automatic in-app updates.

> *Note:* This repository hosts official compiled releases and documentation only.

### What's New in `v1.2.1`
- **Independent Per-Type Zoom Memory (`60%`–`220%`)**:
  - Zoom levels are now tracked and persisted **separately for each tab type**: **Markdown (`.md`)**, **Plain Text (`.txt`)**, and **Notion Web Tabs**.
  - All tabs of the **same type** share the exact same zoom level (changing zoom on one `.md` tab updates every `.md` tab; changing zoom on a Notion tab updates every Notion tab — without affecting the other types).
  - Zoom changes via `Ctrl + Scroll`, `Ctrl++`/`Ctrl+-`/`Ctrl+0`, menu, or StatusBar apply only to the active tab type and persist across restarts in `session.json`.

### Key Features
- **Complete 17-Option Block Turn Into**: Convert any block (preserving text) across `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` from the 6-dot handle (`⋮⋮`), right-click Block menu, and right-click Text Selection menu.
- **Unlimited Multi-Tab Notion Web Viewer**: Sandbox-isolated `persist:notion` session (zero preload), direct `https://www.notion.so/login` default URL, OAuth/SSO popup support (Google, ChatGPT, Apple, Microsoft, SSO), and `Ctrl + Scroll` zoom shared across Notion tabs.
- **Plain Text (`.txt` / `.log` / `.csv` / `.tsv`) Support & Offline Converter**: Word Wrap, case transforms, trim, remove blank lines, sort, deduplicate, and one-click offline rule-based **TXT → Markdown** converter with dockable TXT toolbar.
- **Read-First Preview & Live Block Editing**: Preview default for existing `.md`, Preview Edit for new `.md`, `/` quick-insert (32 commands), `Enter` new-block everywhere, multi-level list hierarchy (`• → ◦ → ▪`, `1. → a. → i.`), drag-and-drop single/multi-block reorder (including inside & out of Toggles), and 3-mode right-click menu.
- **Adaptive Dockable Toolbars**: Show every button while space remains and collapse into `⋯` (`More`) only when genuinely out of space; dock **Top**, **Bottom**, **Right**, or **2-row Floating Palette**.
- **Offline Multi-Engine Diagrams**: Mermaid v11, Graphviz/DOT (WASM), Nomnoml UML, basic offline PlantUML, and sanitized SVG with inline zoom/pan and **Fullscreen Diagram Viewer** (`F` to fit, `Esc` to exit).
- **This PC File Explorer, Google Drive, Export & Bilingual UI**: Dual-pane sidebar explorer, Interactive HTML & PDF export, Find & Replace (`Ctrl+F`/`Ctrl+H`), Light/Dark themes, full **English / Thai** UI (default English), and **In-App Auto-Update** (SHA-512 verified via `latest.yml`).

### Installation
1. Download `MarkNoDown-Setup-1.2.1.exe` from the [Releases page](https://github.com/ppm129/marknodown/releases/latest).
2. Run the installer and follow the setup wizard (automatically associates `.md` and `.markdown` files).
3. If SmartScreen displays an unrecognized app notice (unsigned build), click **More info → Run anyway**.
4. **Already on `v1.1.0` / `v1.1.1` / `v1.2.0`?** Open **MarkNoDown → Logo Menu → Help → Check for Updates...** (or wait ~5 seconds after launch) to update automatically!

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
| `Ctrl + Scroll` / `Ctrl+0` | Zoom active tab type (`.md` / `.txt` / Notion) / Reset 100% |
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

### มีอะไรใหม่ใน `v1.2.1`
- **แยกการจำระดับย่อ/ขยาย (Zoom) อิสระตามประเภทแท็บ (`60%`–`220%`)**:
  - แยกระดับซูมชัดเจนระหว่าง **Markdown (`.md`)**, **Plain Text (`.txt`)** และ **Notion Web Tabs**
  - แท็บประเภทเดียวกันจะใช้ขนาดเท่ากันทุกแท็บ (ซูมในแท็บ `.md` จะปรับทุกแท็บ `.md`, ซูมในแท็บ Notion จะปรับทุกแท็บ Notion โดยไม่กระทบประเภทอื่น)
  - ปรับผ่าน `Ctrl + Scroll`, `Ctrl++` / `Ctrl+-` / `Ctrl+0`, เมนู หรือแถบสถานะ มีผลเฉพาะประเภทแท็บที่เปิดอยู่และบันทึกแยกประเภทไว้ข้ามการปิดเปิดโปรแกรม

### ความสามารถเด่น
- **เปลี่ยนรูปแบบบล็อก (Turn Into) ครบ 17 รูปแบบ** จากปุ่มจุด 6 จุด (`⋮⋮`), เมนูคลิกขวาบนบล็อก และเมนูคลิกขวาขณะคลุมข้อความ
- **แท็บ Notion ไม่จำกัด** ใช้เซสชัน `persist:notion` ร่วมกัน (sandbox เข้มงวด ไม่มี preload), เปิดหน้า `/login` อัตโนมัติ, รองรับ Google/ChatGPT/Apple/Microsoft/SSO Popup และย่อ/ขยาย `Ctrl + Scroll`
- **ไฟล์ `.txt` / `.log` / `.csv` / `.tsv` & แปลงเป็น `.md` แบบออฟไลน์** พร้อมแถบเครื่องมือเฉพาะชนิดแท็บและตัวแปลงกฎอัตโนมัติไม่ใช้ AI
- **แถบเครื่องมือแสดงปุ่มครบตามพื้นที่จริง** ตัดเข้าเมนู `⋯` เฉพาะเมื่อพื้นที่ไม่พอจริง ๆ ลากย้ายตำแหน่ง **บน / ล่าง / ขวา** หรือ **เมนูลอย 2 แถว**
- **แผนภาพออฟไลน์, This PC & Google Drive, Export HTML/PDF และอัปเดตอัตโนมัติ** รองรับ **EN / ไทย** และตรวจสอบ **SHA-512** ผ่าน `latest.yml`

### การติดตั้งและอัปเดต
1. ดาวน์โหลด `MarkNoDown-Setup-1.2.1.exe` จากหน้า [Releases ล่าสุด](https://github.com/ppm129/marknodown/releases/latest)
2. เปิดไฟล์ติดตั้งและทำตามขั้นตอน (ผูกนามสกุลไฟล์ `.md` และ `.markdown` ให้อัตโนมัติ)
3. หาก SmartScreen แจ้งเตือนไฟล์ที่ยังไม่ได้เซ็นใบรับรอง ให้กด **More info → Run anyway**
4. **กรณีติดตั้ง `v1.1.0` / `v1.1.1` / `v1.2.0` ไว้แล้ว:** เปิดโปรแกรมแล้วไปที่ **โลโก้ → Help → ตรวจสอบอัปเดต...** (หรือรอ ~5 วินาทีหลังเปิดแอป) เพื่อดาวน์โหลดและอัปเดตอัตโนมัติได้ทันที!

### เครดิต / Credit
**Mark NRM**
