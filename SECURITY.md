# Security Policy / นโยบายความปลอดภัย

## English
- **Offline-First & Zero Telemetry**: MarkNoDown operates locally on your computer. Documents are never uploaded to external servers unless you save them into a synced folder such as Google Drive for Desktop.
- **Strict XSS & CSP Defense**: All rendered Markdown, inline HTML, and diagrams (Mermaid, Graphviz, Nomnoml, PlantUML, raw SVG) are sanitized via **DOMPurify** under a strict **Content Security Policy (CSP)** (`connect-src 'none'` in the renderer process).
- **Sandboxed Renderer & Safe Filesystem**: Electron `BrowserWindow` runs with `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`. All file saves use atomic write transactions to prevent data corruption.
- **Update Integrity**: Automatic updates fetched from `https://github.com/ppm129/marknodown/releases` are verified against **SHA-512** checksums inside `latest.yml` before installation. *(Note: current builds are unsigned; Windows SmartScreen may prompt on first manual install.)*
- **Reporting Issues**: Use the built-in **Feedback** button inside MarkNoDown or open an issue on this repository.

## ภาษาไทย
- **ทำงานแบบออฟไลน์และไม่เก็บข้อมูลการใช้งาน**: MarkNoDown ประมวลผลไฟล์บนเครื่องของคุณเท่านั้น ไม่ส่งเอกสารออกไปเซิร์ฟเวอร์ภายนอก (ยกเว้นกรณีผู้ใช้เลือกบันทึกไว้ในโฟลเดอร์ที่ซิงก์เอง เช่น Google Drive for Desktop)
- **ป้องกัน XSS และ CSP เข้มงวด**: ผลลัพธ์ Markdown, HTML และ Diagram ทุกชนิดผ่านการกรองด้วย **DOMPurify** ภายใต้ **Content Security Policy (CSP)** ที่บล็อกการเชื่อมต่อเครือข่ายจากหน้าเอกสาร (`connect-src 'none'`)
- **Renderer Sandbox & Atomic Save**: ปิด `nodeIntegration`, เปิด `contextIsolation` และ `sandbox` ทุกหน้าต่าง และบันทึกไฟล์แบบ Atomic Write เพื่อป้องกันไฟล์เสียหาย
- **ตรวจสอบความถูกต้องของไฟล์อัปเดต**: ไฟล์อัปเดตจาก GitHub Releases จะถูกตรวจสอบด้วย **SHA-512 Checksum** ใน `latest.yml` ก่อนติดตั้งเสมอ *(รุ่นปัจจุบันยังไม่ได้เซ็น Code Signing Certificate จึงอาจมีคำเตือน SmartScreen ในการติดตั้งครั้งแรก)*
