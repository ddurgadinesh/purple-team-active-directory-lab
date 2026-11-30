# Purple Team Active Directory Detection Lab

A hands-on Purple Team lab built in VirtualBox to understand Active Directory security, attack paths, Kerberos authentication, SPNs, and credential-based attacks.

## Overview

This project explores Active Directory security in a controlled virtual lab environment. It focuses on domain configuration, service account security, Kerberos authentication, and identifying potential security weaknesses.

## Lab Environment

* Windows Server 2022 – Domain Controller
* Kali Linux – Security Testing Machine
* VirtualBox
* Active Directory Domain: `purplelab.local`
* BloodHound
* Neo4j
* Impacket (if used in the lab)

## Activities Performed

* Configured a Windows Active Directory domain.
* Created domain users and service accounts.
* Configured a service account with an MSSQL SPN.
* Enumerated Active Directory relationships and explored potential attack paths using BloodHound.
* Performed Kerberos service account enumeration (if completed).
* Simulated Kerberoasting in the lab environment (if completed).
* Analyzed security weaknesses and potential attack paths.

## Key Concepts Learned

* Active Directory
* Kerberos Authentication
* Service Principal Names (SPNs)
* Kerberoasting
* BloodHound
* Attack Path Analysis
* Purple Team Methodology

## Screenshots

### Active Directory Configuration

![Active Directory](Screenshots/active%20directory.png)

### BloodHound Analysis

![BloodHound](Screenshots/bloodhound.png)

### SPN Configuration

![SPN](Screenshots/spn.png)

## Documentation

* [Lab Setup](Documentation/Lab-Setup.md)
* [Active Directory Configuration](Documentation/Active-Directory-Configuration.md)
* [Security Analysis](Documentation/Security-Analysis.md)

## Security Recommendations

* Follow the principle of least privilege.
* Use strong passwords for service accounts.
* Regularly review SPN configurations.
* Monitor suspicious authentication activities.
* Review Active Directory permissions.

## Learning Outcomes

* Understanding Active Directory administration.
* Learning Kerberos authentication concepts.
* Understanding SPN-related security risks.
* Exploring BloodHound for Active Directory security analysis.
* Identifying potential security misconfigurations.

## Tools Used

VirtualBox | Windows Server 2022 | Kali Linux | BloodHound | Neo4j

---

**Project Type:** Cybersecurity / Purple Team Lab

**Focus Areas:** Active Directory Security, Kerberos, SPN Analysis, Attack-Path Exploration
