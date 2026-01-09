# 🛠️ YSNLC Server – CWP Maintenance & Infrastructure Overhaul

**Prepared by:** Technical Department – YSNLC  
**Audience:** Supervisor / Management  
**Maintenance Period:** January 5–8, 2026  
**Reference Incident Start:** December 29, 2025  

---

## 📌 Overview

This repository documents **server maintenance updates, corrective actions, and infrastructure improvements** performed on the **YSNLC production server** running **CWP (Control Web Panel)** on **AlmaLinux 8.10**.

The primary focus of this update was a **full system recovery and overhaul** following a critical panel corruption caused by unsupported software upgrades.

---

## 🚨 Incident Summary

On **December 29, 2025**, the server experienced **CWP panel corruption** due to the installation of **unsupported software versions**:

- PHP **8.4** (not supported by CWP)
- MariaDB **11.5** (incompatible with CWP on AlmaLinux 8.10)

This resulted in:
- Panel instability
- Service errors
- Database incompatibilities

A **full system intervention** was required.

---

## 🧰 Scope of Work

### ✅ Pre-Maintenance
- Full server backup (cloud files, email, home directories)
- Backup integrity verification
- Physical inspection and preparation

⏱ **Total backup time:** ~2 days (large data volume)

---

### 🔧 Physical Server Maintenance
- Complete server shutdown and disassembly
- Dust removal (chassis, fans, motherboard)
- RAM module cleaning
- CPU thermal paste replacement
- Installation of **new 1TB NVMe (NVMe3)**

---

### 💽 System Reinstallation & Storage
- Full OS reinstallation to remove corruption
- Migration to **LVM (Logical Volume Manager)**

**Benefits of LVM:**
- Safer future storage expansion
- No OS reinstall for upgrades
- Better scalability and manageability

⏱ **Repartitioning time:** ~2 hours

---

### 🔄 Data & Database Restoration
- Full data restoration (≈1 day)
- No data corruption detected
- Databases corrected for **MariaDB 10.11 compatibility**

---

## ⚙️ Services Restored & Configured

- CWP Panel (stable)
- MariaDB **10.11** (CWP-supported)
