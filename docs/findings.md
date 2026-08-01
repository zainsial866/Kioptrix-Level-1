# 🚨 Security Findings

This document summarizes the key findings identified during the penetration testing assessment of the Kioptrix Level 1 vulnerable machine.

---

## Finding 1 — Outdated Apache HTTP Server
**Severity:** 🟠 High

**Description**
The target was running an outdated version of Apache HTTP Server. Legacy web server software increases the attack surface by exposing publicly documented vulnerabilities that are no longer supported by security updates.

**Evidence**
- Apache HTTP Server identified during service enumeration.
- Legacy software version detected.

**Impact**
An attacker may leverage known vulnerabilities to gain unauthorized access or compromise the web service.

**Recommendation**
- Upgrade Apache to a supported version.
- Remove unnecessary modules.
- Apply vendor security updates.

---

## Finding 2 — Deprecated OpenSSL Version
**Severity:** 🔴 Critical

**Description**
The HTTPS service used an outdated version of OpenSSL that supports deprecated protocols and contains publicly documented security vulnerabilities.

**Evidence**
- Legacy OpenSSL version identified.
- SSLv2 support detected during service enumeration.

**Impact**
Deprecated cryptographic implementations significantly increase the likelihood of successful attacks against encrypted services.

**Recommendation**
- Upgrade OpenSSL.
- Disable SSLv2 and other deprecated protocols.
- Use modern TLS configurations.

---

## Finding 3 — Legacy Linux Kernel
**Severity:** 🔴 Critical

**Description**
The operating system was running an outdated Linux kernel with publicly documented privilege management weaknesses.

**Evidence**
- Legacy kernel version identified during enumeration.

**Impact**
An attacker with limited system access may be able to obtain administrative privileges.

**Recommendation**
- Upgrade the operating system.
- Apply current kernel security patches.
- Regularly perform vulnerability assessments.

---

## Finding 4 — Exposed Legacy Services
**Severity:** 🟡 Medium

**Description**
Several legacy services were exposed to the network, increasing the overall attack surface.

**Evidence**
Services identified during reconnaissance included:
- SSH
- HTTP
- HTTPS
- RPC
- Samba

**Impact**
Each exposed service represents an additional entry point that should be assessed and secured.

**Recommendation**
- Disable unnecessary services.
- Restrict network exposure.
- Apply the principle of least privilege.

---

## 📊 Risk Summary

| Finding | Severity |
|---|---|
| Outdated Apache HTTP Server | 🟠 High |
| Deprecated OpenSSL | 🔴 Critical |
| Legacy Linux Kernel | 🔴 Critical |
| Exposed Legacy Services | 🟡 Medium |

---

## 💭 Overall Assessment

The Kioptrix Level 1 machine intentionally contains multiple legacy technologies to simulate common security weaknesses found in older systems.

The assessment demonstrates how outdated software, insecure configurations, and unsupported operating systems can combine to significantly increase organizational risk.

---

## ⭐ Key Takeaways

- Maintain regular patch management.
- Remove deprecated protocols.
- Minimize exposed services.
- Perform routine security assessments.
- Document findings for future remediation efforts.

---

## 👤 Author

**Zain Sial**
Cybersecurity Student
🔗 GitHub: [github.com/zainsial866](https://github.com/zainsial866)
🌐 Portfolio: [zainsial.com](https://zainsial.com)