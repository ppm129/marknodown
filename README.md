<p align="center">
  <img src="assets/MND_Logo01.png" alt="MarkNoDown Logo" width="180" />
</p>

# MarkNoDown

> **Offline-First Markdown, Plain Text & Multi-Engine Diagram Studio — with Integrated Multi-Tab Web Browser**  
> **โปรแกรมดูและแก้ไขเอกสาร Markdown / TXT พร้อมเรนเดอร์แผนภาพครบวงจรแบบออฟไลน์ และเปิดหน้าเว็บไซต์ได้ทุกเว็บแบบหลายแท็บ**

**Latest Version / เวอร์ชันล่าสุด:** `v1.2.2` (`2026-12-24`)  
**Credit:** Mark NRM  
**Download / ดาวน์โหลด:** [Releases → Latest (`MarkNoDown-Setup-1.2.2.exe`)](https://github.com/ppm129/marknodown/releases/latest)

---

## English

### Overview
**MarkNoDown** is a modern, lightweight desktop Markdown & plain text viewer and editor built for reading, note-taking, technical documentation, and diagram authoring — **100% offline** for local documents with strict HTML sanitization, an integrated **multi-tab Web Browser**, and automatic in-app updates.

> *Note:* This repository hosts official compiled releases and documentation only.

### What's New in `v1.2.2`
- **Universal Multi-Tab Web Browser (Any `http://` / `https://` Website)**:
  - Open any website directly inside MarkNoDown (Notion, Gemini, GitHub, docs, localhost dev servers, or Google search queries).
  - Removed Notion-only menus/labels (`N` / `N+`) in favor of a clean generic **Web** tab button and globe icon.
  - **Compact Single-Row Inline URL Bar**: Embedded directly in the top toolbar (zero extra rows, maximizing workspace height) with `Ctrl+L` focus/select and auto-focus when opening a new blank tab.
  - Preserves existing user logins/cookies inside the sandboxed session (zero preload; no access to local files) and opens `target="_blank"` links directly in new Web tabs.
- **Direct Native Download Save/Browse Dialog**:
  - Eliminated blank white popup windows when downloading files from web tabs.
  - Downloads immediately open the native Windows **Save As / Browse** dialog (`Downloads` default folder) and automatically clean up any download-only popup windows.
- **Real Website Favicons on Tabs**:
  - Displays each site's actual favicon inside its tab (persisted across restarts and refreshed cleanly on domain change, with globe icon fallback).

### Key Features
- **Independent Per-Type Zoom Memory (`60%`–`220%`)**: Separate zoom levels for **Markdown (`.md`)**, **Plain Text (`.txt`)**, and **Web Tabs** — tabs of the same type stay identical and persist across restarts.
- **Complete 17-Option Block Turn Into**: Convert any block (preserving text) across `T`, `H1–H6`, `•`, `1.`, `☑`, `“”`, `💡`, `<>`, `▸T`, `▸1–3` from the 6-dot handle (`⋮⋮`), right-click Block menu, and right-click Text Selection menu.
- **Plain Text (`.txt` / `.log` / `.csv` / `.tsv`) Support & Offline Converter**: Word Wrap, case transforms, trim, remove blank lines, sort, deduplicate, and one-click offline rule-based **TXT → Markdown** converter with dockable TXT toolbar.
- **Read-First Preview & Live Block Editing**: Preview default for existing `.md`, Preview Edit for new `.md`, `/` quick-insert (32 commands), `Enter` new-block everywhere, multi-level list hierarchy (`• → ◦ → ▪`, `1. → a. → i.`), drag-and-drop single/multi-block reorder (including inside & out of Toggles), and 3-mode right-click menu.
- **Adaptive Dockable Toolbars**: Show every button while space remains and collapse into `⋯` (`More`) only when genuinely out of space; dock **Top**, **Bottom**, **Right**, or **2-row Floating Palette**.
- **Offline Multi-Engine Diagrams**: Mermaid v11, Graphviz/DOT (WASM), Nomnoml UML, basic offline PlantUML, and sanitized SVG with inline zoom/pan and **Fullscreen Diagram Viewer** (`F` to fit, `Esc` to exit).
- **This PC File Explorer, Google Drive, Export & Bilingual UI**: Dual-pane sidebar explorer, Interactive HTML & PDF export, Find & Replace (`Ctrl+F`/`Ctrl+H`), Light/Dark themes, full **English / Thai** UI (default English), and **In-App Auto-Update** (SHA-512 verified via `latest.yml`).

### Installation & Auto-Update
1. Download `MarkNoDown-Setup-1.2.2.exe` from the [Releases page](https://github.com/ppm129/marknodown/releases/latest).
2. Run the installer and follow the setup wizard (automatically associates `.md` and `.markdown` files).
3. If SmartScreen displays an unrecognized app notice (unsigned build), click **More info → Run anyway**.
4. **Already on ANY earlier version (`v1.1.0` – `v1.2.1`)?** Open **MarkNoDown → Logo Menu → Help → Check for Updates...** (or wait ~5 seconds after launch) to update straight to **`v1.2.2`**!

### Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | New / Open / Atomic Save |
| `Ctrl+Shift+S` / `Ctrl+W` | Save As / Close Tab |
| `Ctrl+L` (Web Tab) | Focus & select URL bar |
| `Ctrl+F` / `Ctrl+H` | Find / Replace (all modes) |
| `Tab` / `Shift+Tab` | Indent / Outdent Bullet, Number, or Heading (`H1–H6`) |
| `Backspace` (line start) | Outdent list item / convert level 0 to paragraph |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Editor / Split / Preview |
| `Ctrl+\` | Toggle Sidebar Explorer |
| `Ctrl + Scroll` / `Ctrl+0` | Zoom active tab type (`.md` / `.txt` / Web) / Reset 100% |
| `F11` | Toggle Fullscreen |
| `F` / `Esc` (Diagram Viewer) | Fit Diagram / Exit Fullscreen |

### Privacy & Security
- Works completely offline for local `.md`/`.txt` documents — no telemetry, no analytics, and no document uploads.
- Web tabs run inside a strict sandboxed session with **zero preload** and no access to local filesystem APIs.
- Rendered HTML and SVGs are sanitized via **DOMPurify** under a strict **Content Security Policy (CSP)**.
- See [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md) for details.

---

## ภาษาไทย

### ภาพรวม
**MarkNoDown** คือโปรแกรมดูและแก้ไขไฟล์ Markdown และไฟล์ข้อความ (`.txt`) บนเดสก์ท็อป พร้อมระบบเรนเดอร์แผนภาพครบวงจร **ทำงานแบบออฟไลน์ 100%** สำหรับเอกสารในเครื่อง รองรับการเปิด **หน้าเว็บไซต์ได้ทุกเว็บแบบหลายแท็บ** และระบบอัปเดตอัตโนมัติในตัวโปรแกรม

> *หมายเหตุ:* Repository นี้ใช้สำหรับเผยแพร่ไฟล์ติดตั้งอย่างเป็นทางการและเอกสารประกอบเท่านั้น

### มีอะไรใหม่ใน `v1.2.2`
- **แท็บเว็บไซต์เปิดได้ทุกเว็บไซต์ (`http://` / `https://`)**:
  - เปิดเว็บใดก็ได้ภายในโปรแกรม (เช่น Notion, Gemini, GitHub, เอกสารออนไลน์, `localhost` หรือพิมพ์คำค้นหา Google)
  - นำเมนูเฉพาะ Notion ออก (`N` / `N+`) เปลี่ยนเป็นปุ่ม **เว็บ / Web** และไอคอนลูกโลก
  - **ช่องใส่ URL ในแถบด้านบนแถวเดียว**: ไม่เพิ่มแถบซ้อน เพื่อรักษาพื้นที่ทำงานสูงสุด กด `Ctrl+L` เพื่อโฟกัสช่อง URL และโฟกัสอัตโนมัติเมื่อเปิดแท็บเว็บใหม่
  - คง cookie/login เดิมไว้ครบ (sandbox เข้มงวด ไม่มี preload ไม่เข้าถึงไฟล์ในเครื่อง) และลิงก์ `target="_blank"` เปิดเป็นแท็บเว็บใหม่อัตโนมัติ
- **ดาวน์โหลดไฟล์ขึ้นหน้าต่าง Browse/Save ทันที**:
  - ไม่แสดงหน้าต่างสีขาวว่างเปล่าขณะดาวน์โหลดอีกต่อไป
  - เปิดหน้าต่าง **Save As / Browse** ของ Windows ให้เลือกที่เก็บไฟล์ได้ทันที พร้อมซ่อน/ปิด popup ดาวน์โหลดอัตโนมัติ
- **แสดงไอคอนจริง (Favicon) ของเว็บไซต์บนแท็บ**:
  - ดึงไอคอนจริงของแต่ละเว็บไซต์มาแสดงบนแท็บ พร้อมบันทึกข้ามการปิดเปิดโปรแกรม และสลับกลับเป็นไอคอนลูกโลกหากโหลดไม่สำเร็จ

### ความสามารถเด่น
- **แยกการจำระดับซูม (`60%`–`220%`) อิสระตามประเภทแท็บ** (`markdown`, `text`, แท็บเว็บ) ประเภทเดียวกันขนาดเท่ากันทุกแท็บ
- **เปลี่ยนรูปแบบบล็อก (Turn Into) ครบ 17 รูปแบบ**, **รองรับ `.txt` + แปลงเป็น `.md` ออฟไลน์**, **แถบเครื่องมือลาก Dock ได้และตัดเข้า `⋯` เฉพาะเมื่อพื้นที่ไม่พอจริง ๆ**
- **แผนภาพออฟไลน์, This PC & Google Drive, Export HTML/PDF และอัปเดตอัตโนมัติ** รองรับ **EN / ไทย** และตรวจ **SHA-512** ผ่าน `latest.yml`

### การติดตั้งและอัปเดต
1. ดาวน์โหลด `MarkNoDown-Setup-1.2.2.exe` จากหน้า [Releases ล่าสุด](https://github.com/ppm129/marknodown/releases/latest)
2. เปิดไฟล์ติดตั้งและทำตามขั้นตอน (ผูกนามสกุลไฟล์ `.md` และ `.markdown` ให้อัตโนมัติ)
3. หาก SmartScreen แจ้งเตือนไฟล์ที่ยังไม่ได้เซ็นใบรับรอง ให้กด **More info → Run anyway**
4. **ไม่ว่าจะติดตั้งเวอร์ชันใดอยู่ (`v1.1.0` – `v1.2.1`):** เปิดโปรแกรมแล้วไปที่ **โลโก้ MarkNoDown → Help → ตรวจสอบอัปเดต...** (หรือรอ ~5 วินาทีหลังเปิดแอป) เพื่ออัปเดตเป็น **`v1.2.2`** ได้ทันที!

### เครดิต / Credit
**Mark NRM**
