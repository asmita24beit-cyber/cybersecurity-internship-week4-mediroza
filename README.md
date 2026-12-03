# Mediroza General Hospital — Penetration Testing Project

**Program:** Networkwalks Cybersecurity Internship | Batch B084
**Pentester:** Asmita Devkar
**Target:** https://medirozahospital.com
**Status:** Completed — Week 4 (Exploitation, Data Extraction & Critical Data Exposure)

## 📋 Overview

This repository contains the full penetration testing report for a black-box security assessment of the Mediroza General Hospital patient portal, carried out as part of the Networkwalks Cybersecurity Internship program. The engagement covers reconnaissance, authentication bypass via SQL injection, password cracking, and discovery of a critical data exposure through metadata analysis.

## 🎯 Scope

- **Target:** Mediroza General Hospital patient portal (`medirozahospital.com`)
- **Authorization:** Written permission secured via Networkwalks for this engagement
- **Type:** Black-box penetration test

## 🔍 Methodology

The assessment progressed through four milestones:

1. **Reconnaissance & Footprinting** — WHOIS, WhatWeb, Nslookup, DNSRecon, wafw00f, Nmap
2. **Initial Access** — SQL injection authentication bypass on the patient login portal
3. **Data Extraction** — Cracking password-protected patient PDF reports
4. **Critical Data Exposure** — Metadata analysis leading to discovery of an exposed database backup

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Kali Linux | Primary testing OS |
| WHOIS | Domain registration lookup |
| WhatWeb | Web technology fingerprinting |
| Nslookup / DNSRecon | DNS resolution and enumeration |
| Nmap | Port and service enumeration |
| wafw00f | WAF detection |
| cURL | Manual HTTP requests / SQLi payload delivery |
| Gobuster / dirb / ffuf | Directory and file enumeration |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker / John the Ripper | Dictionary attacks |
| qpdf | PDF decryption |
| ExifTool | Metadata extraction |

## 🚨 Key Findings

| # | Vulnerability | Risk |
|---|---------------|------|
| 1 | SQL injection — authentication bypass | Critical |
| 2 | Broken access control — directory listing enabled | High |
| 3 | Weak, guessable PDF document passwords | High |
| 4 | Sensitive information disclosed via document metadata | Medium |
| 5 | Unauthenticated historical database backup exposed | Critical |

## 📁 Repository Contents

```
├── Mediroza_Pentest_Report_AsmitaDevkar.pdf   # Full penetration testing report
└── README.md                                   # This file
```


## ⚠️ Disclaimer

All activities documented in this report were performed only on systems and targets where written permission was secured, as provided by Networkwalks for this engagement. All materials are for education and research purposes only. Do not use any techniques described here against systems you do not have explicit written authorization to test. Unauthorized access is a crime in most jurisdictions, even when no damage occurs.

## 👤 Author

**Asmita Devkar**
Cybersecurity Professional — Networkwalks Internship
Pillai College of Engineering, New Panvel
