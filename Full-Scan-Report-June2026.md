# Vulnerability Assessment Report
## Home Lab — Full Network Scan
**Analyst:** Tanay Shirsat
**Date:** June 2026
**Tools:** Nessus Essentials, OpenVAS, Nmap
**Classification:** Lab Exercise — Not Production Data

---

## 1. Executive Summary
A comprehensive assessment was conducted across 5 virtual hosts. 43 vulnerabilities were identified. 6 rated Critical and 12 High based on CVSS v3. After patch application, firewall hardening, and service disabling, critical risk surface was reduced by ~80%.

**Key Finding:** MS17-010 (EternalBlue) on the Windows Server host — CVSS 9.8 Critical, allows unauthenticated remote code execution, exploited by WannaCry and NotPetya ransomware.

---

## 2. Scan Scope

| Host | OS | IP (Lab) | Scan Type |
|------|-----|----------|-----------|
| HOST-01 | Windows Server 2019 | 192.168.56.10 | Authenticated |
| HOST-02 | Ubuntu 20.04 LTS | 192.168.56.11 | Authenticated |
| HOST-03 | Metasploitable 2 | 192.168.56.12 | Unauthenticated |
| HOST-04 | DVWA | 192.168.56.13 | Unauthenticated |
| HOST-05 | CentOS 7 | 192.168.56.14 | Authenticated |

---

## 3. Vulnerability Summary

| Severity | Count | % of Total |
|----------|-------|-----------|
| Critical | 6 | 14% |
| High | 12 | 28% |
| Medium | 18 | 42% |
| Low | 7 | 16% |
| **Total** | **43** | **100%** |

---

## 4. Critical Findings

### CVE-2017-0144 — EternalBlue MS17-010 (CVSS 9.8 — CRITICAL)
**Host:** HOST-01
**Description:** SMBv1 remote code execution. No authentication required. Exploited by WannaCry and NotPetya ransomware globally.
**Evidence:** Nessus Plugin 97737 confirmed vulnerable SMB on port 445.
**Remediation:** Apply KB4012212. Disable SMBv1: `Set-SmbServerConfiguration -EnableSMB1Protocol $false`
**Status:** Patched — verified by rescan.

---

### CVE-2021-44228 — Log4Shell (CVSS 10.0 — CRITICAL)
**Host:** HOST-02
**Description:** Remote code execution via JNDI injection in Apache Log4j 2. Attacker sends crafted string in any logged field to trigger outbound LDAP and execute code.
**Evidence:** Nessus Plugin 156032 flagged Log4j 2.14.1.
**Remediation:** Upgrade to Log4j 2.17.1+. Set `log4j2.formatMsgNoLookups=true` as interim fix.
**Status:** Patched.

---

### CVE-2019-0708 — BlueKeep RDP (CVSS 9.8 — CRITICAL)
**Host:** HOST-01
**Description:** Unauthenticated RDP remote code execution. Wormable — no user interaction required.
**Evidence:** Nessus Plugin 125313 confirmed unpatched RDP on port 3389.
**Remediation:** Apply KB4499175. Enable NLA. Restrict RDP to VPN only.
**Status:** Patched, NLA enabled.

---

### CVE-2014-6271 — Shellshock (CVSS 9.8 — CRITICAL)
**Host:** HOST-02, HOST-05
**Description:** Bash RCE via environment variable injection through CGI, DHCP, and SSH.
**Evidence:** OpenVAS confirmed Bash 4.3 on both hosts.
**Remediation:** `apt-get install --only-upgrade bash`
**Status:** Patched on both hosts.

---

### CVE-2011-2523 — vsftpd 2.3.4 Backdoor (CVSS 9.8 — CRITICAL)
**Host:** HOST-03
**Description:** Deliberate backdoor in vsftpd 2.3.4. Appending ":)" to username during FTP login opens a shell on port 6200.
**Evidence:** OpenVAS confirmed version 2.3.4 on port 21.
**Remediation:** Upgrade to vsftpd 3.0.5+. Restrict FTP at firewall.
**Status:** Service disabled.

---

## 5. Risk Register

| CVE | Severity | CVSS | Exploitability | Priority |
|-----|----------|------|----------------|----------|
| CVE-2021-44228 | Critical | 10.0 | Trivial — any log input | P1 |
| CVE-2017-0144 | Critical | 9.8 | High — public exploit exists | P1 |
| CVE-2019-0708 | Critical | 9.8 | High — wormable | P1 |
| CVE-2014-6271 | Critical | 9.8 | Medium — via web/env | P2 |
| CVE-2011-2523 | Critical | 9.8 | High — trivial FTP trigger | P2 |

---

## 6. Remediation Summary

| Action | CVEs Addressed | Risk Reduction |
|--------|---------------|---------------|
| Windows patches (KB4012212, KB4499175) | CVE-2017-0144, CVE-2019-0708 | Critical |
| Log4j upgraded to 2.17.1 | CVE-2021-44228 | Critical |
| Bash and sudo updated on Linux hosts | CVE-2014-6271 | High |
| SMBv1 disabled | CVE-2017-0144 | Critical |
| Firewall hardening — blocked ports 445, 3389, 21 | Multiple | High |

**Overall critical risk surface reduction after remediation: ~80%**

---

## 7. Recommendations — NIST SP 800-53

| Recommendation | NIST Control |
|---------------|-------------|
| Monthly patch cycle — prioritise CVSS 7.0+ | SI-2 |
| Network segmentation — isolate legacy hosts | SC-7 |
| Disable all unnecessary services and ports | CM-7 |
| Weekly automated vulnerability scanning | RA-5 |
| Apply CIS Benchmarks to all hosts | CM-6 |

---
*Report follows NIST SP 800-53 and CVSS v3 standards.*
*Analyst: Tanay Shirsat | June 2026*
