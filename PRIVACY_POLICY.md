# Privacy Policy - Odysseia Discord Bots

**Effective Date:** November 25, 2025
**Last Updated:** November 25, 2025

---

## 1. Introduction

### 1.1 Scope
This Privacy Policy describes how Odysseia ("we," "us," "our") collects, uses, stores, and protects personal data through our Discord bots:

- **Xenia** - Welcome and onboarding bot
- **Dike** - Moderation and enforcement bot
- **Mnemosyne** - Logging and audit bot
- **Nike** - Leveling and engagement bot

By using any of these bots ("Bots"), you consent to the data practices described in this policy.

### 1.2 Definitions
- **"Personal Data"**: Information that can identify you, such as your Discord User ID, username, and messages.
- **"Processing"**: Any operation performed on data, including collection, storage, use, and deletion.
- **"User"**: Any individual who interacts with the Bots.
- **"Server Owner"**: The individual who invites a Bot to their Discord server.

### 1.3 Data Controller
Odysseia is the data controller responsible for your personal data collected through the Bots.

**Contact Information:**
**Email:** hbotlabs@pm.me
**Discord Server:** https://discord.gg/KwdKy8rJG6
**GitHub:** https://github.com/Hyperion-Bot-Labs

---

## 2. Data We Collect

### 2.1 Data Collected by Xenia (Welcome Bot)

**Purpose:** Greet new members and guide them through onboarding.

**Data Collected:**
- Discord User ID (unique identifier)
- Discord Username and Discriminator (e.g., User#1234)
- Server Join Date and Time
- Onboarding Progress (which steps completed)
- Role Assignments (if automated by Xenia)
- Direct Message Status (whether DMs are enabled/disabled)

**How Collected:**
- Automatically when a user joins a server with Xenia
- Through user interactions with onboarding commands

**Legal Basis:** Legitimate interest (providing onboarding functionality)

---

### 2.2 Data Collected by Dike (Moderation Bot)

**Purpose:** Enforce community standards and maintain server order.

**Data Collected:**
- Discord User ID
- Discord Username and Discriminator
- Infraction History:
  - Type of violation (e.g., spam, harassment)
  - Date and time of violation
  - Moderator who issued the action
  - Action taken (warning, timeout, ban)
  - Duration of punishment
  - Notes added by moderators
- Appeal History (if user appeals punishment)
- DM Delivery Status (whether moderation notices were sent via DM or channel)

**How Collected:**
- When moderators issue warnings, timeouts, or bans
- When users interact with moderation commands (e.g., appeal system)

**Legal Basis:** Legitimate interest (maintaining server safety and order)

---

### 2.3 Data Collected by Mnemosyne (Logging Bot)

**Purpose:** Provide audit logs for server staff to review activity and moderation.

**Data Collected:**
- **Message Logs:**
  - Message content (text, embeds, attachments)
  - Message author (User ID, username)
  - Channel where message was posted
  - Timestamp (when message was sent/edited/deleted)
  - Edited message history (original vs. edited content)
- **Member Activity Logs:**
  - User joins and leaves (User ID, username, timestamp)
  - Role changes (which roles were added/removed)
  - Nickname changes (old vs. new nickname)
- **Moderation Logs:**
  - All actions logged by Dike (warnings, timeouts, bans)
  - Moderator actions (who performed the action, when, why)
- **Server Changes:**
  - Channel creation, deletion, or modification
  - Role creation, deletion, or permission changes

**How Collected:**
- Automatically monitors all server activity in real-time
- Captures data when events occur (message sent, user joins, etc.)

**Legal Basis:** Legitimate interest (audit trail for accountability and transparency)

**Special Note:** Mnemosyne collects the most sensitive data (message content). Server owners must inform members that logging is active.

---

### 2.4 Data Collected by Nike (Leveling Bot)

**Purpose:** Track user activity, award XP, and provide pet interaction system.

**Data Collected:**
- Discord User ID
- Discord Username and Discriminator
- Activity Data:
  - XP (experience points) earned
  - Level achieved
  - Timestamps of activity (when messages/commands were used)
- Pet System Data:
  - Pet name (if user customizes)
  - Pet species/type
  - Pet level and XP
  - Pet interaction history (feeding, playing, etc.)
- Leaderboard Data:
  - Public rankings (username, level, XP)

**How Collected:**
- Automatically when users send messages in the server
- Through user interactions with Nike commands (e.g., `/pet feed`)

**Legal Basis:** Consent (users voluntarily participate in leveling system)

---

### 2.5 Data We Do NOT Collect

We do NOT collect:
- Email addresses or phone numbers
- Payment information (we do not process financial transactions)
- Location data or IP addresses
- Biometric data
- Data from private direct messages between users (Mnemosyne only logs server channels, not DMs)

---

## 3. How We Use Your Data

### 3.1 Primary Uses
We use your data to:

1. **Provide Bot Functionality**
   - Xenia: Welcome new members and guide onboarding
   - Dike: Enforce moderation actions and track infractions
   - Mnemosyne: Create audit logs for server staff
   - Nike: Track leveling progress and pet interactions

2. **Improve Bot Performance**
   - Analyze usage patterns to optimize features
   - Identify and fix bugs or errors
   - Develop new features based on user feedback

3. **Ensure Security and Compliance**
   - Detect and prevent abuse or violations of our Terms of Service
   - Comply with legal obligations (e.g., responding to law enforcement requests)

### 3.2 Data Sharing
We do NOT sell, rent, or trade your data to third parties.

**Limited Sharing:**
We may share data only in these circumstances:

1. **With Server Staff:** Server owners and moderators can access logs and moderation data relevant to their server.
2. **Legal Compliance:** If required by law (e.g., subpoena, court order) or to protect our rights.
3. **Service Providers:** With trusted third-party providers (e.g., hosting services) who help us operate the Bots. These providers are bound by confidentiality agreements.

### 3.3 Aggregated Data
We may create anonymized, aggregated data (e.g., "Total users leveled up this month: 1,000") for analytics. This data cannot identify individuals and is not subject to this Privacy Policy.

---

## 4. Data Storage and Security

### 4.1 Where Data is Stored
Data is stored on:
- **DigitalOcean servers** located in the **United States**
- **SQLite databases** on our cloud infrastructure

### 4.2 Security Measures
We implement industry-standard security practices:

1. **Encryption:**
   - Data in transit: Encrypted via HTTPS/TLS
   - Data at rest: Encrypted databases (where applicable)

2. **Access Controls:**
   - Only authorized staff can access data
   - Role-based permissions (least privilege principle)
   - Two-factor authentication for admin accounts

3. **Regular Audits:**
   - Security reviews and updates
   - Monitoring for unauthorized access

### 4.3 Limitations
No system is 100% secure. While we take reasonable precautions, we cannot guarantee absolute security against:
- Unauthorized access due to hacking or breaches
- Data loss due to technical failures
- Human error

**Your Responsibility:** Protect your Discord account with a strong password and two-factor authentication.

---

## 5. Data Retention

### 5.1 Retention Periods

| Bot | Data Type | Retention Period |
|-----|-----------|------------------|
| **Xenia** | Onboarding data | While user is in server |
| **Dike** | Moderation logs | 2 years from last infraction |
| **Mnemosyne** | Message logs | 90 days (default; configurable by server owner) |
| **Mnemosyne** | Member activity logs | 90 days |
| **Mnemosyne** | Moderation logs | 2 years |
| **Nike** | Leveling data | While user is in server |

### 5.2 Automatic Deletion
Data is automatically deleted after retention periods expire, unless:
- Legal obligations require longer retention
- Data is part of an ongoing investigation or dispute

### 5.3 Manual Deletion
Users may request data deletion before retention periods expire (see Section 7).

---

## 6. Your Rights

### 6.1 Right to Access
You may request a copy of all personal data we have collected about you.

**How to Request:**
- Contact us at **hbotlabs@pm.me**
- Provide your Discord User ID
- Specify which Bot(s) you want data from

**Response Time:** Within 30 days

---

### 6.2 Right to Deletion (Right to be Forgotten)
You may request deletion of your personal data.

**Limitations:**
We may retain data if:
- Required by law (e.g., moderation logs for legal investigations)
- Necessary to enforce our Terms of Service (e.g., ban records)
- Part of anonymized, aggregated data

**How to Request:**
- Contact us at **hbotlabs@pm.me**
- Provide your Discord User ID
- Specify which Bot(s) you want data deleted from

**Response Time:** Within 30 days

---

### 6.3 Right to Rectification
If your data is inaccurate or incomplete, you may request corrections.

**Note:** Most data (e.g., User ID, message logs) is pulled directly from Discord and cannot be "corrected" by us. Contact Discord for account-level changes.

---

### 6.4 Right to Object
You may object to certain data processing (e.g., inclusion in leaderboards).

**Limitations:**
- Some features require data processing (e.g., leveling requires tracking XP)
- If you object, you may not be able to use certain Bot features

---

### 6.5 Right to Data Portability
You may request your data in a portable format (e.g., JSON, CSV).

**How to Request:**
- Contact us at **hbotlabs@pm.me**
- Specify which Bot(s) you want data from

---

### 6.6 Right to Withdraw Consent
If data processing is based on consent (e.g., Nike leveling system), you may withdraw consent at any time.

**How to Withdraw:**
- Stop using the Bot features
- Request data deletion (see Section 6.2)

---

## 7. Children's Privacy

### 7.1 Age Restrictions
Our Bots are designed for users aged **13 and older** (in compliance with Discord's Terms of Service).

### 7.2 Parental Consent
If you are under 18, you should have parental or guardian consent before using the Bots.

### 7.3 No Intentional Collection
We do not knowingly collect data from children under 13. If we discover such data, we will delete it immediately.

**Parents:** If you believe your child under 13 has used our Bots, contact us at **hbotlabs@pm.me** for immediate deletion.

---

## 8. International Users

### 8.1 Data Transfers
Our servers are located in the **United States**. If you are located outside the US, your data will be transferred to and processed in the US.

### 8.2 GDPR Compliance (EU Users)
If you are in the European Union, you have additional rights under the **General Data Protection Regulation (GDPR)**:

- Right to access, rectification, deletion (see Section 6)
- Right to restrict processing
- Right to data portability
- Right to object to processing
- Right to lodge a complaint with a supervisory authority

### 8.3 Other Jurisdictions
We comply with applicable data protection laws in other regions (e.g., CCPA for California residents). Contact us for jurisdiction-specific inquiries.

---

## 9. Cookies and Tracking

### 9.1 No Cookies
Our Bots do not use cookies or browser-based tracking technologies.

### 9.2 Discord Analytics
Discord may collect its own analytics when you interact with Bots. See Discord's Privacy Policy for details.

---

## 10. Third-Party Services

### 10.1 Hosting
We use **DigitalOcean** to host our Bots and databases. DigitalOcean may collect server logs (IP addresses, request times) for infrastructure purposes. See [DigitalOcean's Privacy Policy](https://www.digitalocean.com/legal/privacy-policy).

### 10.2 Discord Platform
Our Bots operate on Discord's platform. Discord collects data independently (e.g., message metadata, user activity). See [Discord's Privacy Policy](https://discord.com/privacy).

### 10.3 No Other Third Parties
We do not integrate with other third-party services (e.g., analytics platforms, advertisers).

---

## 11. Data Breach Notification

### 11.1 Our Commitment
In the event of a data breach affecting your personal data, we will:

1. **Investigate immediately** to determine the scope and impact
2. **Notify affected users** within **72 hours** of discovery (where feasible)
3. **Report to authorities** if required by law (e.g., GDPR notification to supervisory authority)

### 11.2 What We'll Tell You
Breach notifications will include:
- Description of the breach
- Types of data affected
- Steps we're taking to address the breach
- Recommended actions for users (e.g., change passwords)

---

## 12. Changes to This Privacy Policy

### 12.1 Updates
We may update this Privacy Policy at any time. Changes will be effective:
- **Immediately** for new users
- **30 days after posting** for existing users

### 12.2 Notification
We will notify users of material changes via:
- Discord announcements in the Odysseia server
- Bot update notifications (where applicable)
- Updated "Last Updated" date at the top of this policy

### 12.3 Continued Use
Your continued use of the Bots after changes take effect constitutes acceptance of the updated Privacy Policy.

---

## 13. Contact Us

For questions, concerns, or requests regarding this Privacy Policy, contact us at:

**Email:** hbotlabs@pm.me
**Discord Server:** https://discord.gg/KwdKy8rJG6
**GitHub:** https://github.com/Hyperion-Bot-Labs

---

## 14. Acknowledgment

By using any of our Bots, you acknowledge that you have read, understood, and agree to this Privacy Policy.

**Thank you for trusting Odysseia with your data!**

---

*Last updated: November 25, 2025 (US Central)*
