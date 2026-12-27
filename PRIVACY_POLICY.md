# Privacy Policy for SpendFlow

*Last updated: December 27, 2026*

Welcome to **SpendFlow** (referred to as "we", "our", or "the application"), developed by **FVision**. We are committed to protecting your privacy with the highest industry standards. This Privacy Policy explains our practices regarding your information when you use our mobile application.

---

### 1. Fundamental Principle: 100% On-Device Privacy

SpendFlow is designed from the ground up to be an **entirely offline, local-first application**. 

* **Zero Internet Access:** The application **does not declare or use the `android.permission.INTERNET` permission** (and explicitly strips any transitive network permissions at compile time). It is technically and physically impossible for the app to transmit, send, or upload any of your information to external servers, cloud databases, or third-party networks.
* **No Account Required:** You do not need to register, create an account, provide an email address, or log in with any social or financial credentials.
* **No Telemetry or Tracking:** SpendFlow contains no analytics SDKs, advertising frameworks, or crash-reporting services that send data off-device.
* **Optional In-App Purchases (Google Play Billing):** SpendFlow is 100% free forever with all features unlocked and no trial limits. Optional voluntary Supporter Packs (`tip_coffee`, `tip_lunch`, `tip_patron`) are processed exclusively by the official Google Play Store application on your device via local system IPC (`com.android.vending.BILLING`). Donations unlock no extra features and we never access, process, or store any credit card or billing details.

---

### 2. Information We Process on Your Device

All data processed by SpendFlow is stored solely within the application's private, encrypted sandbox storage on your physical device:

1. **Transaction Data:** Amounts, currencies, merchant names, categories, learned merchant-to-category rules, payment methods, and timestamps you record or that are extracted from your payment confirmations.
2. **Receipt Images & Custom Icons:** Receipts you choose to import, capture, or share with the app, along with optional custom category icons or wallet logos, are stored in the app's local private internal directory.
3. **User Preferences:** Your chosen display name, bank aliases, primary currency, theme mode, language selection, and optional biometric lock settings.
4. **Sanitized Local Diagnostic Log (Optional Export Only):** To help diagnose parsing or backup failures offline, the app maintains a bounded circular local audit log (capped at 256 KB across two rotating files) that strips payment card sequences, long account numbers, and currency amounts before writing to private storage. It is never uploaded anywhere and is only read if you explicitly tap "Export Diagnostics (.TXT)" and choose where to share it.

---

### 3. Permissions Used and Why

SpendFlow requests only permissions strictly necessary for local functionality:

* **Notifications (`POST_NOTIFICATIONS`):** Used solely to display local system notifications to you when a payment receipt or debit is detected locally.
* **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`):** When voluntarily enabled by you in Android Settings, allows the app to parse incoming notification texts locally on your device to recognize transaction alerts from banking and wallet apps. No notification content ever leaves your device.
* **Photo Access (`READ_MEDIA_IMAGES`, `READ_MEDIA_VISUAL_USER_SELECTED`, and `READ_EXTERNAL_STORAGE` on Android 12 and below):** When the optional background screenshot monitor is enabled by you, allows the app to detect newly saved screenshot files in your device storage and perform local Optical Character Recognition (OCR) using Google ML Kit on-device. On Android 14+ (API 34+), `READ_MEDIA_VISUAL_USER_SELECTED` allows compatibility with Android's selective "Allow limited access" photo picker choice, alongside manual receipt import from the system document picker. No images are ever uploaded or transmitted.
* **Foreground Service (`FOREGROUND_SERVICE_SPECIAL_USE`):** Used to maintain the optional screenshot observer service active in the background when enabled by the user.
* **Biometric Sensors (`USE_BIOMETRIC`):** Used exclusively to invoke Android's standard system BiometricPrompt to unlock the app using your fingerprint or Face Unlock. Biometric data is managed entirely by Android's hardware keystore; SpendFlow never accesses or stores your raw biometric data.

---

### 4. Third-Party Sharing

We do not sell, rent, trade, share, or disclose any of your information to any third party under any circumstances, as we have no access to your data.

---

### 5. Data Retention and Deletion

Because your data is stored exclusively on your device:
* You have complete control over your data at all times.
* You can edit or delete individual expenses or categories directly in the app.
* You can export all your records to a standard CSV file or create a complete local `.ZIP` backup (with optional password-based AES-256-GCM encryption via PBKDF2WithHmacSHA256 derived solely on-device; backup passwords are cleared from memory and never stored or transmitted).
* If you enable encrypted backups, you alone hold the password — there is no cloud server or key recovery service.
* Uninstalling the application or clearing its app data in Android Settings immediately and permanently deletes all records, receipts, custom icons, local logs, and configurations from your device.

---

### 6. Children's Privacy

SpendFlow does not knowingly collect or solicit any personal information from children under the age of 13.

---

### 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted within the application and in this repository.

---

### 8. Contact

If you have any questions or feedback regarding this Privacy Policy, please contact the developer via the official repository or directly via email at **spendflow.support@gmail.com**.
