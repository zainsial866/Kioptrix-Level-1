# 🛡️ Kioptrix Level 1 — Full Walkthrough

> A technical walkthrough documenting my approach to solving the Kioptrix Level 1 vulnerable machine in a controlled lab environment.

---

## 📖 Introduction

Kioptrix Level 1 is one of the most popular beginner-friendly vulnerable machines used to learn penetration testing. Despite its age, it provides an excellent opportunity to practice the complete penetration testing lifecycle — from reconnaissance and enumeration to vulnerability assessment and privilege escalation.

This write-up focuses on the methodology used throughout the assessment, the reasoning behind each phase, and the lessons learned along the way — not just the commands that got me to root.

> **⚠️ Disclaimer**
> This walkthrough was completed in an isolated lab environment on an intentionally vulnerable virtual machine. It is shared for educational and defensive learning purposes only.

---

## 🖥️ Lab Environment

| Component | Description |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Kioptrix Level 1 |
| Virtualization | VMware Workstation |
| Network | Private Virtual Network |

---

## 🎯 Objectives

- Discover the target host
- Enumerate exposed services
- Identify vulnerable software
- Research publicly known vulnerabilities
- Obtain initial access
- Escalate privileges
- Document findings professionally

---

## 🗺️ Assessment Flow

```text
┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│  Reconnaissance │──▶│   Enumeration   │──▶│  Vuln Research  │──▶│ Initial Access  │──▶│ Privilege Esc.  │
└────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘
```

---

## 🔍 Phase 1 — Reconnaissance

Every penetration test begins with reconnaissance.

The first step was discovering the target on the local network before identifying which services it exposed.

Network scanning identified multiple open ports, including SSH, HTTP, HTTPS, RPC, and Samba. Version detection also revealed the web server was running legacy software — the kind that's well documented across historical penetration testing labs.

**Key findings:**
- Target successfully discovered
- Multiple network services exposed
- Legacy Apache web server detected
- Legacy OpenSSL implementation identified
- Samba available for further enumeration

---

## 🧩 Phase 2 — Enumeration

Enumeration is where raw scan results become useful intelligence.

Additional enumeration was used to gather details on:

- SMB configuration
- Workgroup information
- Available shares
- Web directories
- Service versions

Combining findings across multiple tools built a far clearer picture of the attack surface than any single scan could provide on its own.

> **Why it matters:** Successful exploitation depends far more on accurate enumeration than on exploit sophistication. Knowing exact versions, protocols, and configurations is often more valuable than jumping straight to exploitation.

---

## 🛠️ Phase 3 — Vulnerability Assessment

With service information collected, the next step was researching publicly documented vulnerabilities affecting the identified software.

Rather than trying every available exploit, I focused on the ones matching the confirmed software versions — evidence-driven, not trial-and-error.

> **Principle:** Exploit selection should always be driven by evidence gathered during enumeration, not by what looks flashiest in a search result.

---

## 🚪 Phase 4 — Initial Access

Using the intel gathered from recon and vulnerability research, I obtained initial access to the target system.

The resulting session ran with restricted privileges, not full administrative access — successful exploitation, but not yet full compromise. That meant there was still work to do.

---

## ⚠️ Phase 5 — Troubleshooting

This ended up being one of the most valuable parts of the whole lab.

Several unexpected issues came up mid-assessment:

- Legacy external resources referenced by exploit code that no longer existed
- Missing software/tooling on the target machine
- Local service conflicts
- Source code formatting issues that broke compilation

Each one needed independent investigation before I could move forward.

> **Reinforced lesson:** Real penetration testing rarely follows a perfect walkthrough. Adaptability matters as much as technical knowledge — arguably more, on legacy systems.

---

## 🔑 Phase 6 — Privilege Escalation

With limited access secured, the last objective was determining whether the OS had further weaknesses to exploit for full compromise.

Research into the target's kernel version turned up a publicly documented local privilege escalation vulnerability affecting this legacy environment.

Successfully validating it demonstrated how multiple outdated components — one exposed service, one unpatched kernel — combine into complete system compromise.

---

## 🧠 Skills Practiced

- Network Reconnaissance
- Service Enumeration
- SMB Enumeration
- Web Enumeration
- Vulnerability Research
- Exploit Selection
- Linux Privilege Escalation
- Troubleshooting Legacy Systems
- Technical Documentation

---

## 📚 Lessons Learned

**Enumeration is everything.**
Good reconnaissance simplifies every later phase of an assessment.

**Don't blindly trust exploit code.**
Older exploits frequently reference outdated dependencies or dead resources. Understanding *what* an exploit does matters more than just running it.

**Troubleshooting is a core pentesting skill.**
Working through unexpected problems taught me more than any predefined guide could.

**Documentation matters.**
Recording observations, decisions, and findings builds a repeatable methodology — and produces reports other people can actually follow.

---

## 💭 Conclusion

Kioptrix Level 1 remains an excellent starting point for anyone beginning a penetration testing journey.

Beyond the technical exploitation, this lab reinforces structured methodology, careful enumeration, critical thinking, and persistence — the traits that actually separate a good assessment from a lucky one.

Completing it reinforced that penetration testing is a systematic process, not just running tools until something works.

---

## 🔗 References

- Nmap
- Exploit Database
- Searchsploit
- enum4linux
- Dirb
- VMware Workstation
- Kali Linux
- Kioptrix Level 1 Documentation

---

## 👤 Author

**Zain Sial**
Cybersecurity Student
🔗 GitHub: [github.com/zainsial866](https://github.com/zainsial866)


---

If you found this walkthrough helpful, consider giving the repo a ⭐.