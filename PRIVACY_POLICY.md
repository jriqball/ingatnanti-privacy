# Privacy Policy for IngatNanti

**Last updated:** November 29, 2026

IngatNanti ("we", "our", or "the app") is committed to protecting your privacy. This Privacy Policy explains how our application operates regarding data collection, storage, and processing.

---

### 1. 100% Offline & Local Storage (Zero Cloud Upload)
IngatNanti is architected from the ground up as a **"Calm Local Vault"**.
- All your document photos, notes, categories, metadata, and reminder schedules are stored exclusively on your device's internal private app storage using an encrypted local SQLite database.
- We do not operate external cloud servers, databases, or accounts.
- Your personal documents and data are **never** transmitted over the internet or shared with third parties.

---

### 2. Permissions Used & Purpose
The app requests only minimal, essential Android permissions to deliver core functionality:
- **Camera (`android.permission.CAMERA`):** Used solely to capture physical photos of documents, bills, tickets, or receipts when you actively tap the camera button inside the app.
- **Photos / Media Storage (`android.permission.READ_MEDIA_IMAGES` / `android.permission.READ_EXTERNAL_STORAGE`):** Used solely to allow you to select existing document pictures from your gallery.
- **Notifications & Alarms (`android.permission.POST_NOTIFICATIONS`, `android.permission.SCHEDULE_EXACT_ALARM`, `android.permission.USE_EXACT_ALARM`):** Used solely to trigger timely alerts and exact alarms on your device for upcoming document deadlines.
- **Boot Completed (`android.permission.RECEIVE_BOOT_COMPLETED`):** Used solely to reschedule your existing local alarms after the device restarts.

*Note:* IngatNanti **does not** declare or request `android.permission.INTERNET`. The app is completely offline.

---

### 3. On-Device Text Recognition (OCR)
Document scanning and text extraction are performed entirely on your device using local Google ML Kit Vision models. No image, text snippet, or metadata is ever uploaded to any cloud server for processing.

---

### 4. Human-in-the-Loop Control
The application operates on a strict human-in-the-loop principle:
- Extracted dates and document summaries are presented as suggestions only.
- Reminders are created only after you have reviewed, edited (if desired), and confirmed them on the Extraction Review screen.

---

### 5. No Third-Party Tracking or Ads
IngatNanti contains:
- **NO** advertising SDKs.
- **NO** analytics or behavioral telemetry trackers.
- **NO** third-party data sharing libraries.

---

### 6. Encrypted Local Backups
You may export a local backup of your vault at any time. When using the encrypted backup option, the archive is secured using industry-standard **AES-256-GCM** encryption with a PBKDF2-derived key (100,000 iterations) from your personal passphrase. You retain full control over where backup archives are stored and transferred.

---

### 7. Data Deletion & Retention
You have full autonomy over your data:
- You can delete any individual document or reminder at any time.
- You can wipe all app data permanently via **Settings > Hapus Semua Data**.
- Uninstalling the application completely erases all databases and cached document images from the device.

---

### 8. Contact
If you have any questions or feedback regarding this Privacy Policy, please open an issue on our GitHub repository:
- **Repository:** [https://github.com/jriqball/ingatnanti-privacy](https://github.com/jriqball/ingatnanti-privacy)
- **Developer:** Iqbal (jriqball)
