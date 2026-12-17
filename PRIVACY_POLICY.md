# Privacy Policy — Taxi Time Tracker

**Effective Date:** December 16, 2026  
**Developer:** Nordwave Studios  
**Contact:** support@nordwavestudios.com  
**Intended Audience:** Adult licensed professional drivers (**18 years and older**)

Taxi Time Tracker ("the App") is designed for professional taxi drivers to log their work shifts, distances, stops, and routes while protecting driver and passenger privacy in accordance with the European Union General Data Protection Regulation (**GDPR — Regulation (EU) 2016/679**) and Google Play policies.

---

## 1. Zero-Server Architecture & Data Controller Role (GDPR Art. 4(7))

- **Nordwave Studios operates no backend servers** and never receives, collects, accesses, or stores your shift logs, GPS locations, or backup files.
- All shift data is stored **exclusively on your own device** and, only if you explicitly enable Google Drive Sync, in **your own personal Google Drive account**.
- Accordingly, **you (the driver or taxi operator)** act as the independent **Data Controller** for all shift records stored on your device or in your personal Google Drive account.

---

## 2. Age Requirement (18+ Only — GDPR Art. 8)

- The App is intended **exclusively for licensed adult drivers aged 18 and older**.
- We do not knowingly collect data from children or anyone under 18 years of age.

---

## 3. Data Processed by the App & Purposes (GDPR Art. 5(1)(b)–(c))

### A. Precise Location Data (GPS)
- **When collected:** Strictly while you have an **active work shift running** that you manually started inside the App, accompanied at all times by a visible persistent foreground notification.
- **No background tracking outside active shifts:** The App does **not** declare or request `ACCESS_BACKGROUND_LOCATION` and never collects location when no shift is active.
- **Purpose:** Calculating shift and customer distances, detecting stops, resolving street addresses, and displaying your route map and shift reports.

### B. Optional Shift & Vehicle Metadata
- Optional fields you choose to enter before a shift (company name, driver name, license number, route/region, car type, registration, vehicle condition, notes) are stored solely in the App's private database on your device (and in your own personal Google Drive if you enable Sync).

### C. Passenger Privacy & Free-Text Notes Safeguard
- The App **never** asks for, collects, or stores passenger names, phone numbers, email addresses, or payment details. Passengers are logged strictly as anonymous sequential numbers (`#1`, `#2`, `#3`, ...).
- **Important Driver Responsibility:** Because pickup/dropoff addresses and timestamps can constitute indirect personal data under GDPR if combined with external booking records, **do not enter passenger names, phone numbers, or other personally identifiable information in the optional `Notes` field**.

### D. Local Device Health Telemetry (Device Only)
- Optional battery level and temperature readings may be stored strictly locally in a size-capped table to protect your device from overheating and reduce GPS power consumption when battery is low.
- **Device telemetry is never uploaded to Google Drive or any external server.**

---

## 4. Lawful Basis for Processing (GDPR Art. 6(1))

- **Consent (`Art. 6(1)(a)`):** Runtime Android location and notification permissions, optional Google Drive Sign-In/Sync, and optional local device telemetry.
- **Performance of User-Requested Functionality (`Art. 6(1)(b)`):** Processing GPS fixes and shift events on your device to deliver the shift-logging, distance, and reporting features you invoke.

---

## 5. Storage, Personal Google Drive Backups & Third-Party Services (GDPR Art. 13 & Chapter V)

- **No Third-Party Sharing, Ads, or Analytics:** Nordwave Studios does **not** sell, rent, or share your data with any third parties. The App contains **zero advertising SDKs** and **zero third-party analytics or crash-tracking SDKs**.
- **Local Device Storage:** Stored privately inside your Android app sandbox. Android Auto Backup is explicitly disabled (`allowBackup="false"`) so your local database and encryption preferences are never silently copied to external backup servers.
- **Personal Google Drive Backups (Opt-In):** If you sign in with your Google Account and enable Sync, finished shifts are uploaded **exclusively to your own personal Google Drive** (`TaxiTimeTracker Backup/Shifts`) using the restricted `drive.file` scope (the App can access only files it created itself). These files belong to your personal Google Account under Google's Terms of Service and Privacy Policy and are never shared with Nordwave Studios.
- **Optional Client-Side End-to-End Encryption (Recommended for Maximum Privacy):** You can enable **AES-256-GCM password encryption** (PBKDF2-HMAC-SHA256, 120,000 iterations) in Sync Settings. When enabled, shift files are encrypted **on your device before upload**, so neither Google nor any other party without your password can read or inspect the contents of those backup files. If you choose to save your password locally, it is stored in your device's hardware-backed Android Keystore and never leaves your device.
- **Google Maps SDK & Android Geocoder (International Transfers — Chapter V):** Displaying route maps uses the **Google Maps SDK for Android**, and resolving street addresses uses Android's **Geocoder** service. Coordinates sent to these Google LLC services are used solely to render map tiles and return street names, and may be processed by Google outside the European Economic Area (EEA) under Google's GDPR safeguards (such as the EU-US Data Privacy Framework and Standard Contractual Clauses).

---

## 6. Data Retention, Google Drive Trash & Deletion (GDPR Art. 5(1)(e) & Art. 17)

- **Configurable Retention:** You control automatic retention periods in Settings for both local shifts (default 60 days, minimum 7 days) and Google Drive backups (default 180 days, minimum 7 days).
- **Google Drive Trash (30-Day Recovery Safety):** When you delete shifts from Google Drive through the App (or when automatic Drive retention removes expired backups), files are moved to your **Google Drive Trash** rather than permanently erased immediately. Google retains trashed files for up to **30 days** before permanent deletion unless you empty your Google Drive Trash manually.
- **Complete User Control:** At any time, you can delete individual shifts (locally and/or to Drive Trash), run bulk cleanup, **Wipe All Local Data**, **Delete All Cloud Backups**, or **Sign Out** (which revokes the App's Google Drive OAuth access via `revokeAccess()`).

---

## 7. Security Measures (GDPR Art. 32)

- Private Android sandbox with `allowBackup="false"` and explicit backup exclusion rules.
- All network communication (Google Drive API, Google Maps, Geocoder) is encrypted in transit via **HTTPS/TLS**.
- Optional client-side **AES-256-GCM** backup encryption with device-local Android Keystore.
- Zero sensitive personal data, tokens, passwords, coordinates, or addresses written to application logs.

---

## 8. Your Rights Under EU GDPR (Arts. 15–22 & Art. 77)

Because your data resides under your direct control on your device and personal Google Drive, you can exercise your GDPR rights directly inside the App at any time:
- **Right of Access (`Art. 15`):** View all stored shifts, events, stops, and routes inside the App.
- **Right to Rectification (`Art. 16`):** Edit shift details or delete inaccurate shifts.
- **Right to Erasure (`Art. 17`):** Delete individual shifts, wipe all local data, or move all cloud backups to Google Drive Trash (and empty Drive Trash for immediate permanent erasure).
- **Right to Data Portability (`Art. 20`):** Export shifts to your own Google Drive in standard, human-readable **JSON-in-ZIP** format.
- **Right to Restrict / Object & Withdraw Consent (`Arts. 7(3), 18, 21`):** Revoke location or notification permissions in Android Settings, disable telemetry, or Sign Out / revoke Google Drive access at any time without affecting prior lawful processing.
- **Right to Lodge a Complaint (`Art. 77`):** You have the right to lodge a complaint with your local EU Data Protection Supervisory Authority (for example, **Integritetsskyddsmyndigheten — IMY** in Sweden, [imy.se](https://www.imy.se)).

---

## 9. User Responsibility, Lawful Use & Disclaimer

- **Independent Logging Tool:** Taxi Time Tracker is a neutral, offline-first personal productivity tool designed solely to help licensed drivers record their own work shifts, distances, and time. Nordwave Studios operates no backend servers, does not act as a taxi operator, employer, tax advisor, or legal advisor, and has no control over how users record, store, export, or share their shift data.
- **Compliance with Local Laws:** Each user (driver or operator) is solely responsible for ensuring that their use of the App — including data retention, exporting or sharing shift reports, and compliance with applicable local privacy, labor, transport, and tax regulations — conforms to the laws of their country or jurisdiction.
- **Prohibited Use:** The App must not be used for unlawful surveillance, covert tracking of any individual without a lawful basis, or recording sensitive personal information of passengers.
- **Road Safety:** Drivers are solely responsible for obeying all local traffic and hands-free device laws and must never interact with the App in an unsafe manner while operating a vehicle.
- **Limitation of Liability:** To the maximum extent permitted by applicable law, Nordwave Studios is not liable for any misuse of the App, user non-compliance with local laws, or decisions made based on shift records. Nothing in this policy limits mandatory statutory rights under applicable EU or local consumer and data-protection laws.

---

## 10. Changes to This Policy & Contact

We may update this Privacy Policy when app features or legal requirements change; the effective date at the top will be updated accordingly.

If you have any questions about this Privacy Policy or your privacy rights, contact:  
**Nordwave Studios**  
**Email:** support@nordwavestudios.com
