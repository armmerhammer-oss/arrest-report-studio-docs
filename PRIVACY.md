# Privacy Policy — Arrest Report Studio (ARS)

**Effective Date:** December 12, 2026  
**Publisher:** hammerpdf (`armmerhammer-oss`)  
**Product:** Arrest Report Studio (Store ID: `9NX1M8QTKQLW`)  
**Contact / Support:** `armmerhammer_2556@hotmail.com`

Arrest Report Studio ("ARS") is an offline-first Windows desktop productivity application for structured case-document extraction, multi-case link-analysis visualization, and privacy-safe image preparation. This Privacy Policy describes what data ARS accesses locally and what limited network communications occur.

---

## 1. Local Document & Image Processing (On-Device Only)

- **No upload of user documents or case files:** Reading `.docx` / `.pdf` files, Windows OCR fallback, structured summary generation, link-analysis graphing, and offline SeetaFace face-blurring run **exclusively on your local computer**. Case documents, suspect/case metadata, and images are never uploaded to the publisher's servers.
- **Local storage:** Application preferences, saved link-analysis JSON records, diagnostic logs (with automatic redaction of Thai National ID numbers and API tokens), and DPAPI-encrypted optional user settings are stored strictly under the user's local profile (`%LOCALAPPDATA%\ARS`) and user-selected folders.
- **No analytics or advertising SDKs:** ARS contains no behavioral telemetry, tracking cookies, or third-party ad networks.

---

## 2. Licensing & Activation Communication

To prevent unauthorized software redistribution, ARS computes a one-way cryptographic hardware identifier (`Machine Code`, derived from local system identifiers via SHA-256) stored only as a hexadecimal hash:

- **Device Check-in / License Activation:** When online and configured with an activation endpoint, ARS sends only the hashed Machine Code, device hostname/label, application version, and activation status over HTTPS to verify whether the device holds a Trial or approved License.
- **Minimal data:** No case documents, personal case text, or images are ever included in licensing requests.
- **Uninstall / Removal:** All local license files and settings under `%LOCALAPPDATA%\ARS` can be deleted directly by uninstalling the application or removing that folder.

---

## 3. Optional User-Initiated External Services

Certain features operate **only when explicitly triggered by the user**:

- **AI Poster Studio (Optional):** If the user explicitly provides their own OpenAI/Gemini API key or chooses to open ChatGPT/Gemini in the integrated studio browser, only the non-PII prompt/image explicitly selected by the user is sent to that third-party service under that provider's terms and privacy policy.
- **LINE PC Desktop Integration (Optional):** Sends messages/images strictly through local Windows clipboard/input to the user's locally running LINE Desktop chat window. Nothing is transmitted to publisher servers.

---

## 4. Updates (Microsoft Store Version)

When installed from Microsoft Store (MSIX package), Arrest Report Studio receives updates exclusively through Microsoft Store. External self-updating downloads are disabled in packaged Store builds.

---

## 5. Contact & Data Requests

For privacy inquiries, support, or removal of a device activation record, contact:  
- **Email:** `armmerhammer_2556@hotmail.com`

---

# นโยบายความเป็นส่วนตัว — Arrest Report Studio (ARS)

1. **การประมวลผลเอกสารและภาพทั้งหมดทำบนเครื่องของผู้ใช้ (Offline First):** การอ่านไฟล์ `.docx`/`.pdf` การสร้างรายงาน 10 ข้อ ผังความเชื่อมโยง และการเบลอใบหน้าแบบออฟไลน์ ประมวลผลภายในเครื่องของผู้ใช้เท่านั้น ไม่มีการส่งไฟล์คดีหรือภาพถ่ายไปยังเซิร์ฟเวอร์ของผู้พัฒนา
2. **ข้อมูลเพื่อการยืนยันสิทธิ์การใช้งาน (License):** โปรแกรมสร้างรหัสเครื่องแบบแฮชทางเดียว (`Machine Code`) พร้อมชื่อเครื่องและเลขเวอร์ชัน ส่งผ่าน HTTPS เพื่อตรวจสอบสถานะสิทธิ์การใช้งาน (Trial/License) เท่านั้น ไม่มีการส่งเนื้อหาเอกสารคดีใดๆ
3. **บริการภายนอกเสริม (เฉพาะเมื่อผู้ใช้สั่งงานเอง):** การใช้งาน AI ภายนอก (OpenAI/Gemini) หรือการส่งเข้า LINE PC บนเครื่อง จะทำงานเฉพาะเมื่อผู้ใช้กดสั่งเองเท่านั้น
4. **การอัปเดตเวอร์ชัน Microsoft Store:** เวอร์ชันที่ติดตั้งจาก Microsoft Store จะอัปเดตผ่านระบบ Microsoft Store โดยตรง
5. **ติดต่อสอบถาม / ขอลบข้อมูลรหัสเครื่อง:** `armmerhammer_2556@hotmail.com`
