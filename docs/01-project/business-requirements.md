# Business Requirements — AMK Technologies

## 1. Simulated Organisation Profile
**AMK Technologies** is modeled as a medium-sized organisation requiring structured internal IT operations, role-based access, network isolation, centralized visibility, and documented security validation across departments such as **IT**, **Human Resources**, **Finance**, **Operations**, and **Management**.

## 2. Core Business & Operational Requirements
- **BR-01 — Controlled Connectivity & Isolation:** Separate administrative, workstation, server, DMZ/edge, monitoring, and security-testing traffic so a compromise or misconfiguration in one zone does not freely expose the rest of the environment or the home network (`192.168.1.0/24`).
- **BR-02 — Centralized Identity & Policy Enforcement:** Manage user/computer accounts, departmental structures, group memberships, and baseline security policies centrally via Active Directory Domain Services (AD DS) and Group Policy Objects (GPOs).
- **BR-03 — Internal Business & Data Services:** Provide core internal services (file sharing, web/application hosting, secure remote access/transfer, and relational data storage in MariaDB under `amk_corporate`) with least-privilege access.
- **BR-04 — Visibility, Auditing & Incident Investigation:** Capture meaningful firewall, operating system, service, and authentication logs—and deploy Wazuh where hardware headroom permits—to investigate suspicious activity and support remediation.
- **BR-05 — Controlled Security Testing & Remediation:** Validate security posture through scoped, authorized testing from Kali Linux against isolated targets, linking findings to root causes, logs, fixes, and retests.
- **BR-06 — Resilience & Recoverability:** Protect lab progress using clean VM snapshots alongside independent backups and tested restoration procedures.
- **BR-07 — Auditability & Portfolio Documentation:** Maintain accurate, secret-free Markdown documentation, diagrams, change records, and test evidence in GitHub (`amk-enterprise-cybersecurity-lab`) published with MkDocs Material.

## 3. Hardware & Operational Constraints
All requirements are bound by a single laptop running Oracle VirtualBox on an **Intel Core i3-1005G1**, **12 GB RAM**, **Intel UHD** graphics, and a **~500 GB SSD**. Services and VMs are staged rather than run all at once.
