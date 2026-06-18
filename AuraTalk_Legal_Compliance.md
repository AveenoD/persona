# AuraTalk — Legal Compliance & Risk Mitigation Guide

> **Disclaimer:** Ye document legal research aur industry best practices par based hai. **Ye legal advice nahi hai.** Launch se pehle qualified Indian cyber-law attorney se review karwana mandatory hai.

> **Last updated:** June 2026  
> **Jurisdiction focus:** India (primary) + Global (GDPR-aware)

---

## Table of Contents

1. [Telegram NEET Case — Kya Hua Aur Aapke Liye Lesson](#1-telegram-neet-case)
2. [Aapke Features Legal Hain Ya Nahi](#2-features-legal-analysis)
3. [Developer/Founder Par Kya Case Ho Sakta Hai](#3-founder-liability)
4. [Safe Side Raho — Bina Feature Kaate](#4-safeguards-without-cutting-features)
5. [India Laws — Complete Checklist](#5-india-laws-checklist)
6. [DPDP Act 2023 + Rules 2025](#6-dpdp-compliance)
7. [IT Rules 2021 — SSMI & Traceability](#7-it-rules-ssmi)
8. [Terms of Service — Complete Framework](#8-terms-of-service)
9. [Privacy Policy — Required Sections](#9-privacy-policy)
10. [Acceptable Use Policy](#10-acceptable-use-policy)
11. [Law Enforcement Policy](#11-law-enforcement-policy)
12. [Zone-Specific Legal Design](#12-zone-legal-design)
13. [Company Structure & Insurance](#13-company-structure)
14. [Launch Legal Checklist](#14-launch-checklist)

---

## 1. Telegram NEET Case — Kya Hua Aur Aapke Liye Lesson

### Kya hua (June 2026 — recent)

| Event | Detail |
|-------|--------|
| Trigger | NEET-UG 2026 paper leak allegations |
| Action | Govt ne **Section 69A IT Act** ke under Telegram **temporarily block** kiya (till June 22) |
| Extra | Message **editing feature disable** order — purane messages edit karke fake leak evidence banaya ja raha tha |
| Reason cited | Platform ne fraud/illegal exam content **effectively curb nahi kiya** despite warnings |
| Telegram defense | 900+ NEET URLs proactively block kiye, 24x7 law enforcement channel, AI moderation |

**Source:** Indian Express, Economic Times, Delhi HC petitions (June 2026)

### Important: Telegram ko E2EE ke liye nahi banaya

Government order me **encryption** issue nahi tha. Issues the:

1. **Public channels** par exam fraud circulate ho raha tha
2. **Message edit** feature se post-exam fake "leak proof" fabricate ho raha tha
3. Blocked channels **dobara create** ho rahe the
4. Platform-wide ban = **emergency exam security** measure (temporary)
5. Govt ko laga Telegram ne **cooperation adequately nahi di**

### Aapke liye 5 Critical Lessons

| # | Lesson | AuraTalk action |
|---|--------|-----------------|
| 1 | Public broadcast features = highest legal risk | Zone public content par extra moderation |
| 2 | Message editing in channels = weaponizable | **Channel/Zone posts me edit disable** (or edit history visible) |
| 3 | Govt URL-specific block order → hours me comply | Automated takedown pipeline for reported URLs |
| 4 | "We can't read messages" ≠ "We do nothing" | Metadata cooperation + account bans + public zone moderation |
| 5 | Platform-wide ban = last resort | Proactive compliance se specific blocks pe limit karo |

---

## 2. Features Legal Hain Ya Nahi

### ✅ Fully Legal (India + Most Countries)

| Feature | Legal status | Notes |
|---------|-------------|-------|
| E2EE 1:1 chat (Signal Protocol) | ✅ Legal | WhatsApp, Signal India me legal operate karte hain |
| Encrypted file/photo sharing | ✅ Legal | Client-side encryption lawful |
| Screenshot block (FLAG_SECURE) | ✅ Legal | User privacy protection |
| Screenshot detect + notify | ✅ Legal | User consent based |
| Chat blur | ✅ Legal | UI feature only |
| Download disable | ✅ Legal | Sender rights |
| Privacy toggles | ✅ Legal | User control |
| Voice/video calls (E2EE transport) | ✅ Legal | Standard WebRTC |
| OTP phone login | ✅ Legal | DLT registration required for SMS |
| Self-destructing messages | ✅ Legal | Telegram/Signal me hai |
| Stories (E2EE) | ✅ Legal | Snapchat/Instagram model |

### ⚠️ Legal But High Regulatory Attention

| Feature | Risk | Mitigation |
|---------|------|------------|
| **Public Zones** (broadcast) | Exam fraud, scams, illegal trade promotion | Moderation, reporting, no message edit, ToS enforcement |
| **Anonymous Zone entry** | Criminal misuse | Optional; admin approval; audit metadata |
| **Large groups (500+)** | Mob violence coordination (WhatsApp lynching cases) | Forward limits, report, group admin tools |
| **Zero-knowledge architecture** | Govt traceability demand at 5M+ users | Legal strategy (Section below) |
| **Encrypted Zones** | CSAM, terrorism content undetectable | Client-side hash check + metadata bans |

### ❌ Never Implement (Illegal / Criminal Liability)

| Feature | Why |
|---------|-----|
| "Delete for everyone" without audit trail for law orders | Obstruction risk |
| Auto-delete all server logs including legal compliance data | IT Act violation |
| Marketing as "police-proof" or "crime-safe" app | Criminal facilitation appearance |
| No age verification for 18+ content zones | POCSO/IT Act child safety |
| Ignoring court/govt takedown orders | Section 69A, loss of safe harbor |

---

## 3. Developer/Founder Par Kya Case Ho Sakta Hai

### Section 79 Safe Harbor — Core Protection

**IT Act Section 79:** Agar aap "intermediary" ho aur **due diligence** follow karo, to user ke illegal content ke liye **aap personally liable nahi** ho.

**Safe harbor LOST ho jata hai agar:**
- Aap actively illegal content host/promote karo
- Court/govt order ke baad 36 hours me content remove na karo (jo aap access kar sakte ho)
- Due diligence obligations ignore karo (grievance officer, ToS, etc.)
- 5M+ users par traceability enable na karo (SSMI messaging apps)

**Source:** IT Act Section 79; IT Rules 2021; The Wire analysis; Tufts Digital Planet report

### Criminal liability scenarios (realistic)

| Scenario | Founder risk | Kab hota hai |
|----------|-------------|------------|
| User ne chat me drugs deal kiya | ❌ Low (if compliant intermediary) | Normal case — safe harbor |
| Aapne illegal Zone promote kiya | ✅ High | Active facilitation |
| Govt order aaya, aapne ignore kiya | ✅ High | Section 69A violation |
| Public Zone me exam paper leak, aapne report ignore kiya | ⚠️ Medium-High | Telegram jaisa situation |
| 5M+ users, traceability nahi kiya | ⚠️ Medium | SSMI non-compliance |
| CSAM reported, kuch nahi kiya | ✅ Very High | POCSO + IT Act |
| App market kiya "smuggling ke liye safe" | ✅ Very High | Criminal conspiracy appearance |

### Key principle

> **Aap tool banate ho, crime nahi.**  
> Crime tab lagta hai jab aap **knowingly facilitate + ignore orders + no moderation on public features**.

---

## 4. Safe Side Raho — Bina Feature Kaate

Privacy features **mat hatao**. Instead ye **4-layer defense** implement karo:

### Layer 1: Architecture (Technical)

```
PRIVATE CHATS (E2EE)          PUBLIC ZONES (Higher risk)
─────────────────────         ─────────────────────────
• Full Signal Protocol        • Zone owner = moderator
• Zero server plaintext       • Member reports → metadata review
• Screenshot controls         • Public Zone discovery moderated
• Developer can't read        • NO message editing after publish
                              • Edit history if edit allowed
                              • Account ban (not content read)
```

**Critical design decision — Telegram ka mistake avoid karo:**

```
❌ Telegram: Channel admin purana message edit karke fake leak bana sakta tha
✅ AuraTalk: Zone posts = IMMUTABLE after publish (or signed edit history)
```

**CSAM protection (without breaking E2EE for normal messages):**
- Client-side: Photo upload se pehle known CSAM hash check (PhotoDNA-style)
- Match → upload block + account flag
- WhatsApp/Meta ye approach use karta hai — industry standard
- Messages text E2EE rehta hai

### Layer 2: Legal Documents (Day 1)

- Terms of Service (illegal use prohibited)
- Privacy Policy (DPDP compliant)
- Acceptable Use Policy
- Community Guidelines (Zone-specific)
- Law Enforcement Guidelines (public page — Signal model)
- Grievance redressal page

### Layer 3: Operational (Ongoing)

| System | Detail |
|--------|--------|
| **Grievance Officer** | India resident, email + form, 24hr ack / 15 day resolve |
| **Law Enforcement Contact** | law@auratalk.app — 24x7 monitored |
| **Report button** | Har chat, Zone, profile par |
| **URL/Zone takedown** | Govt order → automated disable within 6 hours |
| **Account suspension** | Metadata-based (phone hash, reports) — content read nahi |
| **Transparency report** | Quarterly — orders received, accounts actioned |
| **Exam season protocol** | May-June: extra monitoring on education keywords in public Zones |

### Layer 4: Corporate (Protect Yourself)

- **Private Limited Company** register karo — personal assets separate
- **Director & Officer (D&O) insurance** — when revenue allows
- **Cyber law attorney** on retainer — ₹15-25K/year minimum consult
- **Never** personally host illegal content or ignore legal notices

---

## 5. India Laws — Complete Checklist

### Primary Laws Applicable

| Law | Applies to AuraTalk | Key obligation |
|-----|---------------------|----------------|
| **IT Act 2000** | ✅ | Intermediary liability, Section 69A blocking, Section 69 decryption orders |
| **IT Rules 2021** | ✅ | Due diligence, grievance, SSMI obligations at 5M users |
| **DPDP Act 2023** | ✅ | Data protection, consent, breach notification (by May 2027) |
| **DPDP Rules 2025** | ✅ | Detailed compliance rules |
| **IPC/BNS 2023** | Indirect | User crimes not your liability if intermediary compliant |
| **POCSO Act** | ✅ | Child sexual content — mandatory action |
| **Telegraph Act / TRAI** | ✅ | OTP SMS — DLT registration |

### Intermediary Due Diligence (IT Rules Rule 3) — ALL Platforms

- [ ] Publish Terms of Use + Privacy Policy
- [ ] Grievance Officer appointed (name, contact on website/app)
- [ ] Acknowledge complaints within **24 hours**
- [ ] Resolve within **15 days**
- [ ] Remove unlawful content within **36 hours** of court/govt order (for content you can access)
- [ ] Retain records **180 days** minimum
- [ ] Prohibit users from posting: defamatory, obscene, pedophilic, threatening, sovereignty-threatening content (Rule 3(1)(b))
- [ ] Report cyber security incidents to CERT-In

### SSMI Additional (When 5 Million+ Registered Users in India)

- [ ] Chief Compliance Officer (India resident, senior employee)
- [ ] Nodal Contact Person (24x7 law enforcement coordination)
- [ ] Resident Grievance Officer
- [ ] Physical contact address in India published
- [ ] **Traceability:** Enable first originator identification on court order (Rule 4(2))
- [ ] Voluntary user verification mechanism
- [ ] Proactive CSAM detection (best effort)
- [ ] Monthly compliance report

**Traceability + E2EE conflict:** WhatsApp Delhi HC me challenge kar raha hai. Options:
1. **Signal model:** Refuse traceability, fight in court, accept SSMI status risk
2. **WhatsApp model:** Embedded originator metadata (privacy purists criticize)
3. **Hybrid:** Implement at 5M users — 2-3 years away for you; monitor court outcomes

**Recommendation for AuraTalk:** 5M users tak Signal model. Us point par attorney + technical architect se traceability solution design karo based on court precedent.

---

## 6. DPDP Compliance

**Deadline: May 13, 2027** (full compliance)

### What AuraTalk Collects (Be Honest in Notice)

| Data | Purpose | E2EE impact |
|------|---------|-------------|
| Phone number (hash) | Authentication | Stored hashed |
| Device ID | Session, push notifications | Metadata |
| Public key bundle | E2EE key exchange | Not personal content |
| Profile name, avatar | User display | User choice |
| IP at registration | Security, legal compliance | Retained per law |
| Payment info | Premium subscription | Razorpay/Play handles |
| **Message content** | **NOT collected** | **E2EE — not on server** |

### DPDP Requirements Checklist

- [ ] **Notice (Rule 3):** Itemized list — har data field alag se listed, Hindi + English
- [ ] **Consent:** Explicit opt-in, no pre-ticked boxes, separate from ToS
- [ ] **Withdrawal:** Consent withdraw as easy as giving — one tap in app
- [ ] **Grievance:** Link to exercise rights (access, correction, erasure)
- [ ] **Children:** No tracking/profiling under 18; parental consent if allowing minors
- [ ] **Security (Rule 6):** Encryption at rest + transit, access controls, logs 1 year
- [ ] **Breach (Rule 7):** Report to Data Protection Board + affected users — **every breach, no threshold**
- [ ] **Retention:** Delete data when purpose over; notify user 48hr before deletion
- [ ] **Data Principal rights portal:** In-app + web

### AuraTalk Advantage for DPDP

Zero-knowledge = **minimal data collection** = easiest DPDP compliance. Marketing angle bhi hai.

---

## 7. IT Rules — SSMI & Traceability

### Threshold Timeline

```
0 – 5M users:     Regular intermediary rules (Rule 3)
5M+ users:        SSMI rules (Rule 4) — traceability mandatory
```

**AuraTalk launch:** SSMI rules **abhi apply nahi** hote. Focus on Rule 3 due diligence.

### Traceability Technical Options (Future — when needed)

| Approach | Privacy impact | Legal acceptance |
|----------|---------------|------------------|
| Signal: No traceability | Maximum privacy | Court fight ongoing |
| WhatsApp: Origin metadata in message | Weakens E2EE claim | Govt preferred |
| Store sender ID per message envelope | Metadata only | Possible compromise |
| Full plaintext logging | Destroys E2EE | Unacceptable for brand |

---

## 8. Terms of Service — Complete Framework

> **Ye draft framework hai — attorney se finalize karwana hai.**

### Structure (14 Sections)

---

#### SECTION 1: ACCEPTANCE

```
By creating an account or using AuraTalk ("Service"), you agree to these Terms of Service 
("Terms"), our Privacy Policy, and Community Guidelines. If you do not agree, do not use 
the Service.

You must be at least 13 years of age (or 18 for certain Zone features). Users under 18 
require parental consent where required by law.
```

---

#### SECTION 2: SERVICE DESCRIPTION

```
AuraTalk provides end-to-end encrypted messaging, voice/video calling, media sharing, 
Stories, and community Zones. Message content is encrypted on your device and cannot 
be read by AuraTalk, its employees, or third parties.

We act as a technology intermediary under the Information Technology Act, 2000 (India). 
We provide the platform; users are responsible for content they create and share.
```

---

#### SECTION 3: ACCEPTABLE USE — PROHIBITED ACTIVITIES

```
You agree to use AuraTalk only for lawful purposes. You MUST NOT use the Service to:

(a) Violate any applicable law, including but not limited to:
    - Indian Penal Code / Bharatiya Nyaya Sanhita provisions
    - Information Technology Act, 2000
    - Narcotic Drugs and Psychotropic Substances Act
    - Prevention of Money Laundering Act
    - Unlawful Activities (Prevention) Act
    - POCSO Act (child sexual abuse material)
    - Copyright Act (pirated content distribution)
    - Examination and academic fraud laws

(b) Share, distribute, or facilitate:
    - Stolen examination papers or academic fraud
    - Illegal drugs, weapons, or contraband
    - Child sexual abuse material (CSAM) — zero tolerance
    - Terrorism-related content or coordination
    - Non-consensual intimate images (NCII)
    - Fraud, scams, phishing, or financial crimes
    - Human trafficking or exploitation

(c) Harass, threaten, stalk, or intimidate other users

(d) Impersonate any person or entity

(e) Distribute malware or conduct cyberattacks

(f) Use automated systems (bots, scrapers) without authorization

(g) Circumvent privacy or security features of other users

(h) Use the Service in any manner that could damage AuraTalk's reputation or legal standing
```

---

#### SECTION 4: USER RESPONSIBILITY

```
You are solely responsible for:
- Content you send, share, or post in chats, groups, Zones, and Stories
- Ensuring your use complies with applicable laws in your jurisdiction
- Obtaining consent before sharing others' personal information or media
- Managing privacy settings for your account and content

AuraTalk does not monitor encrypted private communications. We cannot and do not 
guarantee that users will comply with these Terms.
```

---

#### SECTION 5: ZONES & PUBLIC CONTENT

```
Zones may be public or private. Zone owners and administrators are responsible for 
moderating their Zones and ensuring compliance with these Terms and Community Guidelines.

Public Zones are subject to:
- Reporting and review based on user reports and metadata
- Removal from discovery if violating Terms
- Account suspension of owners who repeatedly violate Terms

Zone posts are IMMUTABLE after publication. Edits, if permitted, will display 
edit history visible to all members.

AuraTalk may restrict or remove Public Zones from discovery without accessing 
encrypted content, based on reports, legal orders, or violation patterns.
```

---

#### SECTION 6: PRIVACY & ENCRYPTION

```
AuraTalk uses end-to-end encryption for private messages and media. We do not have 
access to your message content, encryption keys, or decrypted media.

We collect minimal metadata necessary to operate the Service, as described in our 
Privacy Policy. We will comply with valid legal orders to the extent technically 
possible with the data we hold.

Privacy features (blur, screenshot prevention, download controls) are provided as 
user tools. They do not guarantee absolute prevention of capture on all devices 
or platforms.
```

---

#### SECTION 7: LAW ENFORCEMENT COOPERATION

```
AuraTalk complies with valid legal orders from courts and authorized government 
agencies under applicable law, including:

- Section 69A IT Act (blocking of information)
- Section 69 IT Act (decryption orders — limited by technical capability)
- Section 91 CrPC (production of documents)
- DPDP Act data requests

Due to our encryption architecture, we cannot provide message content. We may provide:
- Account registration date and time
- Last connection date
- Phone number (as stored)
- Device information
- IP address at registration
- Information about Public Zones (metadata)

We publish transparency reports describing government requests received and our responses.
```

---

#### SECTION 8: CONTENT REMOVAL & ACCOUNT SUSPENSION

```
AuraTalk may suspend or terminate your account if:
- You violate these Terms or Community Guidelines
- We receive a valid legal order requiring account action
- Your account is associated with illegal activity based on reports and metadata
- You create accounts to evade previous bans

We will provide notice where legally permitted. Emergency removals (CSAM, imminent 
harm) may occur without prior notice.

Users may appeal account actions through our Grievance Officer within 30 days.
```

---

#### SECTION 9: INTELLECTUAL PROPERTY

```
AuraTalk retains all rights to the Service, software, and branding. You retain rights 
to content you create. By posting in Public Zones, you grant AuraTalk a limited license 
to display and distribute within the Service.
```

---

#### SECTION 10: DISCLAIMERS

```
THE SERVICE IS PROVIDED "AS IS" WITHOUT WARRANTIES. AURATALK DOES NOT WARRANT THAT:
- The Service will be uninterrupted or error-free
- Encryption will prevent all unauthorized access
- Privacy features will work on all devices or operating systems
- Other users will comply with these Terms

AURATALK IS NOT RESPONSIBLE FOR USER-GENERATED CONTENT OR CONDUCT OF USERS.
```

---

#### SECTION 11: LIMITATION OF LIABILITY

```
To the maximum extent permitted by law, AuraTalk shall not be liable for indirect, 
incidental, or consequential damages. Total liability shall not exceed the amount 
paid by you in the 12 months preceding the claim, or ₹1,000, whichever is greater.

This limitation does not apply where prohibited by law.
```

---

#### SECTION 12: INDEMNIFICATION

```
You agree to indemnify AuraTalk against claims arising from your use of the Service, 
your content, or your violation of these Terms or applicable law.
```

---

#### SECTION 13: GOVERNING LAW & DISPUTES

```
These Terms are governed by the laws of India. Courts in [City, State] shall have 
exclusive jurisdiction. Users outside India may have additional rights under local law.

Grievance redressal: grievance@auratalk.app (acknowledge 24hr, resolve 15 days)
```

---

#### SECTION 14: CHANGES

```
We may update these Terms. Material changes will be notified via in-app notice or email 
30 days before effect. Continued use constitutes acceptance.
```

---

## 9. Privacy Policy — Required Sections

### Must Include (DPDP + IT Rules)

1. **Data Fiduciary identity** — Company name, address, contact
2. **Itemized data collected** — field by field (NOT "we may collect various data")
3. **Purpose per data field** — specific, not vague
4. **What we DO NOT collect** — message content, encryption keys (bold, prominent)
5. **Legal basis** — consent, legitimate use
6. **Data retention periods** — per category
7. **Third parties** — Cloudinary (encrypted blobs), FCM, MSG91, Razorpay
8. **Cross-border transfer** — if servers outside India
9. **User rights** — access, correction, erasure, grievance, consent withdrawal
10. **Children's privacy** — under 13/18 policy
11. **Security measures** — E2EE, encryption at rest, access controls
12. **Breach notification** — how users will be informed
13. **Grievance Officer** — name, email, phone
14. **Languages** — English + Hindi minimum

### "What We Cannot Access" Section (Your Trust Builder)

```
AuraTalk Privacy Guarantee — Technical Facts

We CANNOT access:
✗ Your private message text
✗ Your photos/videos (stored encrypted — we hold only encrypted blobs)
✗ Your encryption private keys (stored only on your device)
✗ Your voice/video call content
✗ Your Privacy Control Center settings (encrypted sync)

We CAN access (metadata only):
✓ Phone number (stored as hash)
✓ Account creation date
✓ Last online timestamp
✓ Device type and app version
✓ Public Zone metadata (name, member count — not message content)
✓ Reports you submit about other users
```

---

## 10. Acceptable Use Policy — Zone-Specific Rules

### Public Zone Additional Rules

```
Public Zone owners and members must NOT:

1. EXAMINATION FRAUD
   - Share, sell, or distribute examination papers before, during, or after exams
   - Facilitate cheating services or impersonation in examinations
   - Create fake "leak" content (edited posts presenting false pre-exam circulation)

2. FINANCIAL FRAUD
   - Run investment scams, crypto pump-and-dump, or Ponzi schemes
   - Impersonate banks, government agencies, or brands

3. ILLEGAL TRADE
   - Promote sale of illegal drugs, weapons, counterfeit goods
   - Facilitate human trafficking or exploitation

4. ZONE INTEGRITY
   - Zone posts cannot be silently edited to change meaning (edit history required)
   - Fake member counts or engagement prohibited
   - Zones evading ban by renaming/recreation will be permanently banned

VIOLATION: Zone removal → Owner account ban → Legal report if required
```

### Exam Season Protocol (May–June annually)

```
During national examination periods (NEET, JEE, UPSC, CBSE board exams):
- Enhanced keyword monitoring on Public Zone discovery (metadata)
- Rapid response team on standby for govt/legal orders (6-hour SLA)
- Temporary restriction on new Public Zone creation in education category
- User reporting banner: "Report exam fraud — ₹reward for verified reports"
```

---

## 11. Law Enforcement Policy

### Signal Model — Adapted for AuraTalk

Publish at: `auratalk.app/transparency` and `auratalk.app/law-enforcement`

```
AURATALK LAW ENFORCEMENT GUIDELINES

What we can provide (with valid legal order):
• Account registration date
• Last active date  
• Phone number associated with account
• Device information
• IP address at time of registration
• Public Zone membership (metadata)
• User reports filed by or against account

What we CANNOT provide:
• Message content (end-to-end encrypted)
• Decrypted media files
• Encryption keys
• Private group/Zone message content
• Contents of encrypted vault

How to submit requests:
Email: law@auratalk.app
Include: Legal order copy, specific account/URL, officer contact, urgency level
Response time: 24-72 hours for valid orders

Emergency (imminent harm/CSAM): law-emergency@auratalk.app — 6 hour response target

We publish quarterly transparency reports at auratalk.app/transparency
```

---

## 12. Zone Legal Design — Signature Without Legal Risk

### Discord Features → Privacy-Safe Adaptation

| Discord Feature | AuraTalk Zone Version | Legal safeguard |
|-----------------|----------------------|---------------|
| Server roles | Trust Tiers (3 levels) | Admin liability in ToS |
| Stage channels | Privacy Stages (E2EE audio) | No recording; report button |
| Forum channels | Topic Rooms | Immutable posts |
| Announcement channels | Whisper Channels | Admin-only post; no edit |
| Server discovery | Zone discovery (moderated) | Human review before listing |
| Message edit | **DISABLED in Zones** OR signed edit history | **Anti-Telegram-fabrication** |
| Anonymous members | Optional pseudonym | Admin approval required |

### Your Signature: "Shield Zones"

```
Shield Level 0 (Open):    Standard E2EE, normal moderation
Shield Level 1 (Guarded): Screenshot block encouraged, download off default
Shield Level 2 (Fortress): Mandatory screenshot block + download off + join approval

Legal benefit: Shows proactive harm prevention — not "anything goes" platform
Marketing benefit: "The only community app with enforceable privacy levels"
```

---

## 13. Company Structure & Insurance

### Before Launch

| Step | Cost (approx) | Why |
|------|---------------|-----|
| Register **Pvt Ltd** (India) | ₹8-15K one-time | Personal asset protection |
| GST registration | ₹0-5K | If revenue > threshold |
| Trademark "AuraTalk" | ₹10-15K | Brand protection |
| Cyber law attorney consult | ₹15-30K | ToS/Privacy review |
| DLT registration (SMS OTP) | ₹5-10K | Legal OTP in India |
| **libsignal AGPL-3.0 review** | Attorney time | Flutter libsignal = AGPL — commercial use obligations |

### libsignal AGPL Warning

`libsignal` package (Flutter) is **AGPL-3.0 licensed**. This means:
- If you use it in production, you may need to **open-source your app code** OR
- Obtain commercial license from Signal Foundation OR
- Use alternative implementation with compatible license

**Action:** Attorney + Signal Foundation se AGPL compliance clarify karo before launch.

### Insurance (When Revenue Starts)

- Cyber liability insurance
- Director & Officer (D&O) insurance
- Professional indemnity

---

## 14. Launch Legal Checklist

### Before Beta (Week 1)

- [ ] Pvt Ltd company registered
- [ ] Terms of Service drafted (attorney reviewed)
- [ ] Privacy Policy drafted (DPDP compliant, Hindi + English)
- [ ] Community Guidelines published
- [ ] Grievance Officer appointed (can be founder initially)
- [ ] grievance@auratalk.app active
- [ ] law@auratalk.app active
- [ ] Report button in app UI
- [ ] Zone posts immutable (no silent edit)

### Before Public Launch

- [ ] DLT registration for OTP SMS
- [ ] CERT-In incident reporting process documented
- [ ] CSAM hash check on media upload (client-side)
- [ ] Account ban system (metadata-based)
- [ ] Govt order response playbook (6-hour SLA)
- [ ] Transparency report template ready
- [ ] Exam season protocol documented
- [ ] libsignal AGPL compliance resolved
- [ ] Play Store / App Store data safety form completed accurately

### Before 5M Users (Future)

- [ ] Chief Compliance Officer hired (India resident)
- [ ] Nodal Contact Person appointed
- [ ] Physical India office address
- [ ] Traceability architecture (attorney + engineer)
- [ ] Proactive CSAM detection (best effort)
- [ ] Monthly compliance reports to govt

---

## Summary: Aap Safe Kaise Raho

| Fear | Reality | Your action |
|------|---------|-------------|
| "User ne smuggling ki chat ki" | Intermediary safe harbor protects you | Strong ToS + don't facilitate |
| "Paper leak hoga jaise Telegram" | Public Zones = risk; private chat = low risk | Immutable Zone posts + exam protocol + fast URL takedown |
| "Govt mujhe arrest karegi" | Only if you ignore orders or actively facilitate | Law enforcement channel + 6hr compliance |
| "E2EE illegal hai" | ❌ False — WhatsApp/Signal legal hain | Comply with metadata orders |
| "Privacy features illegal" | ❌ False — all client-side features legal | Keep all features |
| "Developer padh sakta hai case" | Only if you built backdoor or lied in policy | Zero-knowledge architecture + honest privacy policy |

### Golden Rule

```
PRIVATE CHATS  →  Maximum encryption, minimum server data, user responsibility
PUBLIC ZONES   →  Maximum moderation tools, fast takedown, immutable posts, no silent edit
YOU (founder)  →  Strong legal docs, fast govt cooperation, company structure, never ignore orders
```

**Features mat kato. Architecture + legal ops + public zone moderation add karo.**

---

## Legal Counsel Recommendation

India me ye firms/areas specialize karte hain (research — not endorsement):
- Cyber law / IT Act specialists
- Ikigai Law, Khaitan, IndusLaw (cyber practice)
- Local district cyber cell rapport (proactive, not suspicious)

**Budget:** ₹30-50K initial legal setup = cheapest insurance you'll buy.

---

*Document version 1.0 — June 2026*  
*Sources: IT Act 2000, IT Rules 2021, DPDP Act 2023, DPDP Rules 2025, Indian Express (Telegram NEET 2026), Delhi HC filings, Signal.org transparency, EFF India traceability analysis, Internet Society traceability report, CUTS encryption survey, PRS Legislative Research*
