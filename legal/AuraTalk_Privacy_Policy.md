# AuraTalk — Privacy Policy

**Effective Date:** [INSERT DATE]  
**Last Updated:** [INSERT DATE]  
**Version:** 1.0

---

> **Legal Notice:** This Privacy Policy is drafted for compliance with the Digital Personal Data Protection Act, 2023 (India), Digital Personal Data Protection Rules, 2025, and the Information Technology Act, 2000. It must be reviewed by a qualified attorney before publication. Replace all [BRACKETED] placeholders before use.

> **भाषा / Language:** This Privacy Policy is available in English and Hindi (हिंदी). In case of conflict, the English version prevails unless required otherwise by law.  
> **हिंदी संस्करण:** [LINK TO HINDI VERSION]

---

## 1. Introduction

[COMPANY LEGAL NAME] Private Limited ("**AuraTalk**", "**we**", "**us**", "**our**") operates the AuraTalk mobile application and related services (the "**Service**").

We are committed to **privacy by design**. This Privacy Policy explains:

- What personal data we collect and why
- What we **do not** collect (including your private messages)
- How we use, store, and protect your information
- Your rights under applicable law
- How we respond to legal requests

**Data Fiduciary:** [COMPANY LEGAL NAME] Private Limited  
**Registered Address:** [FULL REGISTERED ADDRESS], India  
**Contact:** privacy@auratalk.app

---

## 2. Our Privacy Promise

```
┌─────────────────────────────────────────────────────────────┐
│  AURATALK PRIVACY GUARANTEE                                 │
│                                                             │
│  ✗ We do NOT read your private messages                     │
│  ✗ We do NOT sell your data to advertisers                  │
│  ✗ We do NOT use your chats to train AI                     │
│  ✗ We do NOT store encryption keys that can decrypt chats   │
│                                                             │
│  ✓ Your messages are end-to-end encrypted                   │
│  ✓ Your privacy settings are under YOUR control             │
│  ✓ We collect only what is necessary to run the Service    │
│  ✓ We comply with valid legal orders (metadata only)        │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Information We Collect

We follow the principle of **data minimization** — we collect only what is necessary to provide and secure the Service.

### 3.1 Information You Provide

| Data Field | Purpose | Storage | Encrypted? |
|------------|---------|---------|------------|
| **Mobile phone number** | Account registration, OTP verification, account recovery | Server (hashed after verification) | Hashed |
| **Display name** | Shown to your contacts | Server | No |
| **Profile photo** | Shown to your contacts | Server / Cloudinary | Optional E2EE |
| **Privacy Control Center settings** | Your privacy preferences | Server (encrypted blob) | Yes |
| **Support messages** | When you contact support@auratalk.app | Support system | No |

### 3.2 Information Generated Automatically

| Data Field | Purpose | Retention |
|------------|---------|-----------|
| **Device ID** | Session management, push notifications, security | Account lifetime |
| **Device type & OS version** | Compatibility, security | Account lifetime |
| **App version** | Compatibility, security updates | Account lifetime |
| **IP address (at registration)** | Security, fraud prevention, legal compliance | 180 days minimum (legal requirement) |
| **IP address (at login)** | Security, anomaly detection | 90 days |
| **Account creation date** | Service operation, legal compliance | Account lifetime + 1 year after deletion |
| **Last active date** | Service operation, inactive account policy | Account lifetime |
| **Push notification token** | Delivering notifications (no message content) | Until logout or token refresh |
| **Public encryption keys** | End-to-end encryption key exchange | Account lifetime |

### 3.3 Information We Do NOT Collect

| Data | Status |
|------|--------|
| **Content of private messages** | ❌ NOT collected — end-to-end encrypted on your device |
| **Content of private voice/video calls** | ❌ NOT collected — encrypted in transit |
| **Content of encrypted photos/files** | ❌ NOT collected — we store only encrypted blobs |
| **Your encryption private keys** | ❌ NOT collected — stored only on your device |
| **Contents of private groups** | ❌ NOT collected — end-to-end encrypted |
| **Your contacts list (raw)** | ❌ NOT collected — contact discovery uses hashed matching only |
| **Location data (GPS)** | ❌ NOT collected unless you explicitly share location in a message |
| **Browsing history outside app** | ❌ NOT collected |
| **Biometric data** | ❌ NOT collected |

---

## 4. How We Use Your Information

We process your personal data for the following **specific purposes**:

| Purpose | Legal Basis | Data Used |
|---------|-------------|-----------|
| Create and manage your account | Consent / Contract | Phone number, device ID |
| Deliver encrypted messages to recipients | Contract | Public keys, device ID, push token |
| Send OTP for login | Contract | Phone number |
| Deliver push notifications ("New message" — no content) | Consent | Push token |
| Operate Zones (public communities) | Contract | Zone metadata, membership |
| Process Premium payments | Contract | Payment info (via Razorpay/Play Store — we don't store card details) |
| Prevent fraud and abuse | Legitimate use / Legal obligation | IP, device ID, reports |
| Respond to legal orders | Legal obligation | All metadata we hold |
| Improve Service security and performance | Legitimate use | Aggregated, anonymized usage data |
| Comply with IT Rules 2021 grievance requirements | Legal obligation | Complaint records |

**We do not use your data for:**

- Targeted advertising
- Selling to data brokers
- Training machine learning models on your communications
- Profiling for commercial purposes

---

## 5. End-to-End Encryption

### 5.1 How It Works

AuraTalk uses the **Signal Protocol** for end-to-end encryption (E2EE):

1. Messages are encrypted on **your device** before transmission
2. Only the intended recipient's device can decrypt them
3. Our servers relay **encrypted data only** — we cannot read it
4. Encryption keys are generated and stored on **your device** (secure enclave / keystore)

### 5.2 What This Means for You

- AuraTalk employees **cannot** read your private messages
- Governments cannot compel us to provide message content **because we do not have it**
- If you lose your device without backup, encrypted messages **cannot be recovered** by us

### 5.3 Media Encryption

Photos, videos, and files are encrypted on your device before upload to Cloudinary. We store only the encrypted blob. The decryption key is sent inside an end-to-end encrypted message to the recipient. **Cloudinary cannot decrypt your files.**

---

## 6. Information Sharing

### 6.1 We Do Not Sell Your Data

We **never** sell, rent, or trade your personal data to third parties for marketing or advertising.

### 6.2 Service Providers (Processors)

We share limited data with trusted service providers who help us operate the Service:

| Provider | Purpose | Data Shared | Location |
|----------|---------|-------------|----------|
| **Cloudinary** | Encrypted media storage | Encrypted blobs only (no keys) | [US/EU — specify] |
| **Firebase (Google)** | Push notifications | Device push token, no message content | [Specify] |
| **MSG91 / SMS provider** | OTP delivery | Phone number | India |
| **Razorpay** | Payment processing | Payment details (we don't store cards) | India |
| **Hetzner / VPS host** | Server infrastructure | Encrypted server data | [EU — specify] |

All providers are bound by data processing agreements requiring them to protect your data and use it only for the specified purpose.

### 6.3 Legal & Government Requests

We may disclose information when required by applicable law, including:

| Situation | What We May Disclose |
|-----------|---------------------|
| Valid court order | Metadata listed in Section 3.2 |
| Section 69A IT Act blocking order | Account/Zone disable; we comply within 36 hours |
| Section 69 IT Act decryption order | Limited by technical capability — we cannot decrypt E2EE content |
| Law enforcement investigation | Registration date, phone number, IP, last active, reports |
| Imminent harm / emergency | Available metadata to prevent death or serious injury |
| CSAM reports | Account metadata + report to NCMEC/Indian authorities as required |

**We cannot disclose:**

- Private message content
- Decrypted media
- Encryption private keys

We publish **quarterly transparency reports** at auratalk.app/transparency describing the number and type of government requests received and our responses.

### 6.4 Business Transfers

If AuraTalk is acquired or merged, your data may be transferred to the successor entity. You will be notified before any transfer that changes this Privacy Policy.

---

## 7. Public Zones & Discoverable Content

| Content Type | Privacy Level | AuraTalk Access |
|--------------|---------------|-----------------|
| Private 1:1 chats | E2EE — maximum | ❌ Cannot read |
| Private groups | E2EE | ❌ Cannot read |
| Public Zone name, description | Public metadata | ✅ Visible to us |
| Public Zone member list | Metadata | ✅ Visible to us |
| Zone posts (if Public) | May be E2EE or server-assisted | Depends on Zone settings |
| Stories (audience-configured) | E2EE | ❌ Cannot read content |

Public Zones are subject to moderation based on reports and metadata. Private encrypted communications are not monitored.

---

## 8. Data Retention

| Data Type | Retention Period |
|-----------|-----------------|
| Account information | Until account deletion + 30 days |
| Message envelopes (encrypted, undelivered) | Until delivered or 30 days |
| Delivered message ciphertext on server | Until all recipients receive, then deleted (offline queue max 30 days) |
| IP logs | Minimum 180 days (IT Rules requirement) |
| Grievance/complaint records | 3 years |
| Legal order compliance records | 7 years or as required by order |
| Payment records | 7 years (tax law) |
| Transparency report data | Published quarterly, archived permanently |

When you delete your account:

- Your profile, keys, and metadata are deleted within **30 days**
- Encrypted messages on recipients' devices remain until they delete them
- Data we are legally required to retain (legal orders, tax records) is kept for the required period only

---

## 9. Data Security

We implement reasonable security safeguards as required under the DPDP Rules, 2025 (Rule 6):

| Measure | Implementation |
|---------|----------------|
| **Encryption in transit** | TLS 1.3 for all connections |
| **Encryption at rest** | Database encryption, encrypted media blobs |
| **End-to-end encryption** | Signal Protocol for messages and media keys |
| **Access controls** | Role-based access; production data access logged |
| **Key management** | Private keys on user device only (flutter_secure_storage) |
| **Logging & monitoring** | Access logs retained 1 year |
| **Incident response** | Documented breach response plan |
| **Employee access** | Need-to-know basis; no access to message content |

No system is 100% secure. We cannot guarantee absolute security.

---

## 10. Your Rights (Data Principal Rights)

Under the Digital Personal Data Protection Act, 2023 and applicable law, you have the following rights:

| Right | How to Exercise |
|-------|-----------------|
| **Right to access** | Settings → Privacy → Download My Data, or email privacy@auratalk.app |
| **Right to correction** | Edit profile in app, or email privacy@auratalk.app |
| **Right to erasure** | Settings → Account → Delete Account |
| **Right to withdraw consent** | Settings → Privacy → Manage Consent, or email privacy@auratalk.app |
| **Right to grievance redressal** | Email grievance@auratalk.app |
| **Right to nominate** | Settings → Privacy → Nominate Contact (in case of death/incapacity) |
| **Right to file complaint with Data Protection Board** | dpbi.gov.in (when operational) |

We will respond to rights requests within **30 days**.

**Note:** Erasure of your account does not delete messages already delivered to other users' devices — those are controlled by the recipients.

---

## 11. Consent

### 11.1 How We Obtain Consent

Before collecting your personal data, we present a clear, itemized notice (this Privacy Policy) and ask for your **explicit consent** via:

- Registration screen: "I agree to the Terms of Service and Privacy Policy" (unchecked by default)
- Separate consent for optional features (analytics, marketing emails if any)

### 11.2 Withdrawal of Consent

You may withdraw consent at any time with the **same ease** as giving it:

- Settings → Privacy → Manage Consent → Withdraw
- Email privacy@auratalk.app

Withdrawing consent for essential data processing (phone number, device ID) will require you to delete your account, as we cannot provide the Service without this data.

---

## 12. Children's Privacy

- The Service is not intended for children under **13 years of age**
- We do not knowingly collect data from children under 13
- Users aged 13–18 require parental consent where required by law
- We do not track, profile, or target advertisements at minors
- If we learn we have collected data from a child under 13, we will delete it promptly

Parents/guardians may contact privacy@auratalk.app to request deletion of a minor's account.

---

## 13. International Data Transfers

Your data may be processed in:

- **India** (primary servers)
- **[EU/US — specify Cloudinary/other provider locations]**

When data is transferred outside India, we ensure appropriate safeguards including:

- Standard contractual clauses
- Encryption in transit and at rest
- Data processing agreements with providers

---

## 14. Data Breach Notification

In the event of a personal data breach:

- We will notify the **Data Protection Board of India** as required by the DPDP Act
- We will notify **affected users without undue delay** via in-app notice or email
- There is **no minimum threshold** — even a single-record breach is reported
- Our notification will include: nature of breach, data affected, remedial steps, and contact information

Report security vulnerabilities to: security@auratalk.app

---

## 15. Cookies & Tracking

The AuraTalk mobile app does **not** use browser cookies. We do not use third-party advertising trackers. We do not participate in cross-app tracking.

Limited technical identifiers (device ID, session tokens) are used solely for Service operation and security.

---

## 16. Grievance Officer (India)

In accordance with the Information Technology (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021:

| Field | Details |
|-------|---------|
| **Name** | [GRIEVANCE OFFICER FULL NAME] |
| **Designation** | Grievance Officer |
| **Email** | grievance@auratalk.app |
| **Phone** | [PHONE NUMBER] |
| **Address** | [REGISTERED OFFICE ADDRESS, INDIA] |
| **Response Time** | Acknowledge within 24 hours; resolve within 15 days |

For law enforcement inquiries: nodal@auratalk.app  
For privacy-specific inquiries: privacy@auratalk.app

---

## 17. Changes to This Policy

We may update this Privacy Policy periodically. When we make material changes:

- We update the "Last Updated" date
- We notify you via in-app notice at least **30 days** before changes take effect
- We request fresh consent if required by law

Continued use after the effective date constitutes acceptance of the updated policy.

---

## 18. Contact Us

| Purpose | Email |
|---------|-------|
| Privacy inquiries | privacy@auratalk.app |
| Data rights requests | privacy@auratalk.app |
| Grievance Officer | grievance@auratalk.app |
| Security vulnerabilities | security@auratalk.app |
| Law enforcement | law@auratalk.app |

**Postal Address:**  
[COMPANY LEGAL NAME] Private Limited  
[FULL REGISTERED ADDRESS]  
[CITY, STATE, PIN CODE], India

---

## Appendix A: Itemized Data Notice (DPDP Rule 3 Compliance)

*This appendix fulfills the DPDP Rules 2025 requirement for itemized, plain-language notice.*

| # | Personal Data Collected | Specific Purpose | Retention | Shared With |
|---|------------------------|------------------|-----------|-------------|
| 1 | Mobile phone number | Account creation, OTP, identity | Account life + 1yr | SMS provider only |
| 2 | Display name | User identification for contacts | Account life | Other users you interact with |
| 3 | Profile photo | User identification | Account life | Other users you interact with |
| 4 | Device identifier | Security, sessions, push | Account life | Firebase (push only) |
| 5 | IP address | Security, legal compliance | 180 days min | None (stored by us) |
| 6 | Public encryption keys | E2EE message delivery | Account life | Other users' devices |
| 7 | Privacy settings (encrypted) | Your privacy preferences | Account life | None (encrypted blob) |
| 8 | Payment transaction ID | Premium subscription | 7 years | Razorpay/Play Store |
| 9 | Support correspondence | Resolve your inquiry | 3 years | None |
| 10 | Abuse reports you file | Safety enforcement | 3 years | None |

**Data NOT collected:** Message content, call content, encrypted media content, private keys, contact list (raw), location, browsing history.

---

**By using AuraTalk, you acknowledge that you have read and understood this Privacy Policy.**

---

*Draft v1.0 — Attorney review required before publication*
