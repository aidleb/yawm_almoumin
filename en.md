---
layout: default
title: Privacy Policy — يوم المؤمن (Yawm Al-Mumin)
---

**Language:** [🇫🇷 Français](./) | 🇬🇧 English | [🇸🇦 العربية](./ar.html)

# Privacy Policy — يوم المؤمن (Yawm Al-Mumin)

*Last updated: 09/12/2026*

This Privacy Policy describes how the mobile application **يوم المؤمن (Yawm Al-Mumin)** (hereinafter "the Application"), published by **smart.apps365**, collects, uses, stores, and protects your personal information, in compliance with the General Data Protection Regulation (GDPR) and Google Play requirements.

---

## 1. Two Usage Modes

The Application gives you the free choice between two modes of operation:

- **Guest Mode (Local Storage Only):** No identity data and no personal habit tracking data are sent to our servers or to Firebase. Your worship logs, reading preferences, bookmarks, and reminders remain stored exclusively on your device.
  *Note regarding the Mushaf:* When you open a Quran page or a Tafsir for the first time, the Application downloads the certified Quranic text from read-only public APIs (strictly anonymously, without any personal identifier) and caches it locally for future offline reading.
- **Signed-In Mode (Cloud Backup with Google):** If you voluntarily choose to enable Cloud backup via your Google account, your **explicit consent** (dedicated, unchecked checkbox, in accordance with Article 9 of the GDPR regarding data related to religious beliefs) is required before any sign-in or synchronization. If you switch from Guest Mode to Signed-In Mode, your local data is securely migrated to your private Cloud space.

---

## 2. Data Processed

### A. Account Information (Signed-In Mode Only)
Via **Google Sign-In (Jetpack Credential Manager)** and **Firebase Authentication**:
- Unique technical identifier (`UID`), display name, and Google email address.
- This information is used solely to authenticate you, secure isolated access to your data, and display your profile in the Application.

### B. Worship and Personal Tracking Data Entered by the User
Stored locally on the device in Guest Mode, and synchronized on **Google Cloud Firestore** in Signed-In Mode:
- **Prayers:** Daily status of the 5 obligatory prayers and voluntary prayers (Rawatib, Duha, Qiyam Al-Layl, Witr).
- **Quran (Wird, Memorization, and Revision):** Daily goals, pages read, memorization progress and personal notes, consecutive streaks, and revision list.
- **Supplications and Tasbih:** Progress of Adhkar (waking up, morning, after prayers, evening, sleep) and Tasbih counters.

### C. Mushaf Preferences, Reminders, and Technical Metadata
- **Mushaf Preferences:** Choice of recitation (*riwaya*: **Hafs 'an 'Asim** or **Warsh 'an Nafi'**), display theme (cream paper, day, night), font size, last viewed surah/page (1 to 604), and single bookmark.
- **Local Daily Reminders:** Activation, chosen times (morning, evening, sleep Adhkar, and Quran wird), and smart skip option for already completed reminders.
- **Compliance and Synchronization Metadata:** Onboarding completion status, timestamp of your explicit GDPR consent (`gdprConsentGiven`, `gdprConsentTimestamp`), last activity date (`lastActiveAt`), and update timestamp (`updatedAt`).

---

## 3. Third-Party Services and Public APIs Used

The Application relies solely on the following services:

1. **Google Firebase (Authentication and Cloud Firestore) — Signed-In Mode Only:**
   Secure hosting and synchronization of your account and personal data, subject to the [Google Privacy Policy](https://policies.google.com/privacy).
2. **Public Quranic APIs (Read-Only, Anonymous Requests):**
   - **AlQuran.cloud (`api.alquran.cloud`):** Retrieval of the certified Mushaf text (*Hafs 'an 'Asim* recitation, 604 pages), surah index, and *Tafsir Al-Muyassar*.
   - **jsDelivr CDN / fawazahmed0 Quran API (`cdn.jsdelivr.net`, certified King Fahd Complex edition `ara-quranwarsh`):** Retrieval of the certified text according to the *Warsh 'an Nafi'* recitation.
   - **Privacy Protection:** No personal data (name, email, UID, prayer history, or habits) is ever transmitted to these APIs. As with any standard HTTPS connection, these services may technically process the request's IP address according to their own privacy policy. Downloaded texts are cached locally (local SQLite/Room database separated by *riwaya*) to avoid repeated calls and enable offline reading.

**Zero Advertising and Zero Tracking:**
- The Application contains **no advertisements** and integrates **no ad-tracking or behavioral analytics SDKs**.
- Your data is **never sold, rented, or shared** with third parties for commercial or marketing purposes.

---

## 4. Device Permissions (Android)

The Application follows the principle of permission minimization and only uses:

- **`INTERNET` and `ACCESS_NETWORK_STATE`:** Required for Google authentication, Cloud synchronization (in Signed-In Mode), and anonymous downloading of Mushaf pages and Tafsir.
- **`POST_NOTIFICATIONS` (Optional — Android 13+):** Requested only if you enable daily reminders in the settings. Notifications are scheduled and triggered **100% locally** on your device, with no remote push notification server.
- **`RECEIVE_BOOT_COMPLETED`:** Allows your local reminders to be automatically rescheduled after a device reboot, an Application update, or a time zone change.

The Application **never accesses** your GPS location, camera, microphone, contacts, SMS, photos, or general external storage.

---

## 5. Data Security

- All network communications (Firebase and public Quranic APIs) are encrypted in transit via **HTTPS/TLS**.
- Data stored on **Google Cloud Firestore** is encrypted at rest and protected by strict security rules guaranteeing complete user isolation: only your authenticated account can read, modify, or delete its own documents.
- Exporting your data uses secure temporary sharing (`FileProvider`) without requesting device storage access permissions.

---

## 6. Data Retention and Your Rights (GDPR: Access, Export, and Deletion)

You retain full control over your data at all times:

- **Right of Access and Portability (JSON Export):** From the Application (*الإعدادات ← الخصوصية والبيانات ← تصدير بياناتي*), you can export and save a complete, readable copy of your data in JSON format (in both Guest Mode and Signed-In Mode).
- **Right to Immediate Erasure Within the Application:**
  - *In Guest Mode:* You can instantly erase all your local data from *الإعدادات ← الخصوصية والبيانات*, by clearing the Application's data in Android settings, or by uninstalling the Application.
  - *In Signed-In Mode:* You can immediately and permanently delete your account along with all your Cloud (Firestore + Firebase Authentication) and local data from *الإعدادات ← الخصوصية والبيانات ← حذف الحساب والبيانات نهائياً*.
- **Deletion Request by Email (Outside the App):** You can also request the complete and permanent deletion of your account and all associated data by writing to [smart.apps365.contact@gmail.com](mailto:smart.apps365.contact@gmail.com) from the email address linked to your Google account. Your request will be processed within a maximum of **30 days**.
- **Retention Period:** Your local data is retained as long as you do not delete it; your Cloud data is retained only as long as your account remains active and is irreversibly erased upon account deletion.

---

## 7. Children's Privacy

The Application is intended for a general audience and does not knowingly collect personal data from children under 13 (or the applicable minimum legal age in your country) without the consent of a parent or legal guardian. If you believe a child has provided us with personal information, please contact us so that we can immediately delete it.

---

## 8. Changes to This Policy

This Privacy Policy may be updated to reflect changes in the Application's features or legal requirements. Any changes will be posted on this page with an updated revision date.

---

## 9. Contact

For any questions regarding this Privacy Policy or to exercise your rights (access, rectification, portability, withdrawal of consent, or deletion), you can contact the publisher:

- **Publisher:** smart.apps365
- **Email:** [smart.apps365.contact@gmail.com](mailto:smart.apps365.contact@gmail.com)
- **Online Page:** [https://aidleb.github.io/yawm_almoumin/](https://aidleb.github.io/yawm_almoumin/)
