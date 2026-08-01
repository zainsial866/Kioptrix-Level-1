# 🛡️ Kioptrix Level 1

> A complete penetration testing walkthrough of the Kioptrix Level 1 vulnerable machine — covering reconnaissance, enumeration, vulnerability assessment, exploitation methodology, troubleshooting, and privilege escalation in a controlled lab environment.

---

## 📖 Overview

Kioptrix Level 1 is a classic intentionally vulnerable Linux machine used to build penetration testing fundamentals from the ground up.

This repository documents my approach to solving the lab — with an emphasis on methodology, enumeration discipline, troubleshooting, and reporting, rather than just listing commands that worked.

> **⚠️ Disclaimer**
> This repository is intended for educational purposes only. All activities were performed in an isolated, controlled lab environment against an intentionally vulnerable machine. None of this content targets live or production systems.

---

## 🗺️ Attack Flow

```text
┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  Reconnaissance │ ──▶ │   Enumeration   │ ──▶ │  Exploitation   │ ──▶ │ Privilege Esc.  │
│  (nmap, arp)     │     │ (smb, dirb)     │     │ (searchsploit)  │     │  (kernel exploit)│
└────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘
```

---

## 🎯 Objectives

- Perform network reconnaissance
- Enumerate exposed services
- Identify vulnerable software versions
- Research publicly known vulnerabilities (CVE mapping)
- Obtain initial access
- Escalate privileges to root
- Document findings professionally

---

## 🛠️ Tools Used

| Category | Tools |
|---|---|
| Recon | Nmap, arp-scan |
| Enumeration | enum4linux, Dirb |
| Exploit Research | Searchsploit |
| Exploitation | GCC, wget, Python HTTP Server |
| Environment | Kali Linux, VMware Workstation |

---

## 📂 Repository Structure

```text
.
├── README.md
├── BLOG.md
├── REFERENCES.md
├── LICENSE
├── docs/
│   ├── report.md
│   ├── findings.md
│   ├── screenshots/
│   └── images/
└── assets/
```

---

## 🧠 Skills Practiced

- Network Reconnaissance
- Service Enumeration
- SMB Enumeration
- Directory Brute Forcing
- Vulnerability Research
- Linux Privilege Escalation
- Troubleshooting Legacy Systems
- Penetration Testing Methodology
- Technical Documentation

---

## 📚 Documentation

| File | Description |
|---|---|
| `BLOG.md` | Long-form technical walkthrough |
| `docs/report.md` | Formal penetration testing report |
| `docs/findings.md` | Summary of findings and observations |
| `REFERENCES.md` | External resources used during the assessment |

---

## ⭐ Key Takeaways

- Enumeration is the foundation of successful penetration testing.
- Accurate vulnerability research improves exploit selection.
- Troubleshooting is an essential skill in real-world assessments.
- Clear documentation is just as important as technical execution.

---

## 👤 Author

**Zain Sial**
Cybersecurity Student
🔗 GitHub: [github.com/zainsial866](https://github.com/zainsial866)
🌐 Portfolio: [zainsial.com](https://zainsial.com)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).