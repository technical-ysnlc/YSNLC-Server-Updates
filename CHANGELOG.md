# 📦 Changelog – YSNLC Server

All notable server maintenance updates and infrastructure changes are documented in this file.

---

## [2026-01-08] – Major Maintenance & Infrastructure Overhaul

### 🚨 Incident Resolution
- Fixed CWP panel corruption caused by unsupported PHP 8.4 and MariaDB 11.5
- Restored system stability using CWP-supported software versions

### 💽 System Changes
- Full OS reinstallation (AlmaLinux 8.10)
- Migrated storage to **LVM (Logical Volume Manager)**
- Installed new **1TB NVMe (NVMe3)** storage device

### 🧹 Hardware Maintenance
- Complete server disassembly and cleaning
- Dust removal (fans, motherboard, chassis)
- RAM cleaning
- CPU thermal paste replacement

### 🔄 Data & Database
- Full data restoration (cloud, email, home directories)
- Database compatibility fixes for MariaDB 10.11
- Verified data integrity (100% intact)

### ⚙️ Software & Services
- CWP Panel restored and stabilized
- MariaDB downgraded to **10.11**
- PHP-FPM configured to **8.3**
- Docker services restored
- Roundcube Webmail restored
- Postfix & Dovecot email services restored
- All email accounts recovered
- Removed unused and suspicious PHP scripts
- Cleaned and validated cron jobs

### 🌐 Application Verification
- ysnlc.com
- quiz-panel.ysnlc.com
- quiz.ysnlc.com
- inventory.ysnlc.com
- dorm.ysnlc.com

All systems tested and confirmed operational.

---

## 🔮 Notes
- Future updates must strictly follow **CWP-supported versions**
- Storage expansion can now be done safely via LVM
- This maintenance establishes a stable baseline for future development
