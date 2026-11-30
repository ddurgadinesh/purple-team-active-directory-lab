# Security Analysis

## Overview

This section documents the security concepts explored in the Purple Team Active Directory lab.

## 1. Service Account Security

The `svc_sql` account was configured with a Service Principal Name (SPN).

Security considerations:

* Service accounts can be attractive targets for attackers.
* Weak service account passwords can increase security risks.
* Passwords that never expire can create long-term exposure.

## 2. Kerberos Authentication

Explored the role of Kerberos authentication in Active Directory.

Topics studied:

* Kerberos authentication process
* Service Principal Names (SPNs)
* Kerberoasting and its associated risks

## 3. BloodHound Analysis

Used BloodHound to explore Active Directory relationships and potential attack paths.

The tool helps security analysts understand how user permissions and relationships can create security risks.

## 4. Security Recommendations

* Use strong, unique passwords for service accounts.
* Apply least-privilege access.
* Review service account configurations regularly.
* Avoid unnecessary password-never-expire settings.
* Monitor suspicious authentication activity.
* Regularly review Active Directory permissions and relationships.

## 5. Learning Outcomes

Through this lab, I explored:

* Active Directory security configuration.
* Service account management.
* SPN security considerations.
* Kerberos authentication concepts.
* BloodHound-based attack-path exploration.

## Conclusion

This project provided practical exposure to Active Directory security concepts and helped me understand how misconfigurations and excessive permissions can introduce security risks.
