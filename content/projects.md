---
title: "Projects"
description: "Projects by Khalil El Kaaki: Active Directory and Linux CTF engagements, an offensive security tool suite, two-tier AWS infrastructure with Terraform, and coursework and research code on GitHub."
---

## No-Box Tool-Description Poisoning on MCP
Sept 2026 – Present · `MCP` `AI Agents` `Python` `Red Teaming`

- With two teammates and our advisor, we test whether a fixed tool description written on a shadow system can make an unseen AI agent call an attacker's MCP tool.
- We built Execution-Probability Optimization in the Shadow (EPOS), a method that refines descriptions, and a testbed with 240 tools. We ran 10,560 target episodes on two local models.

Details, results and limits are on the [FYP page](/fyp/). The project repositories are private for now.

## Active Directory CTF
Apr 2026 – May 2026 · `Active Directory` `Kerberoasting` `BloodHound`

- Conducted a black-box assessment of a Windows Active Directory domain and a standalone host as part of a four-member team, escalating from a single low-privilege domain user to Domain Admin and NT AUTHORITY\SYSTEM.
- Executed Kerberoasting, AS-REP roasting, and targeted credential attacks, and used BloodHound attack-path analysis to drive a DCSync-based domain compromise.
- Obtained SYSTEM on the standalone host by chaining Jenkins Script Console RCE, a scheduled task, and PrintSpoofer. Documented the full methodology, including failed attack paths, mapped to MITRE ATT&CK.

*No public repository.*

{{< reflection >}}
I learned that a clear map of the domain beats guessing. BloodHound showed us the shortest path to Domain Admin. The hardest part was the standalone host, where several attack paths failed first. The work applies my Ethical Hacking courses and uses MITRE ATT&CK as a professional standard. Working in a team of four meant we shared findings and notes. A defender reading our report is the other perspective: the report must help them fix each step.
{{< /reflection >}}

## Offensive Security Tool Suite
May 2026 · `Python` `Scapy` `Playwright` `Threading`

- Built **Loki**, a Scapy-based ARP/DNS spoofing man-in-the-middle tool that redirects victim traffic to attacker-controlled web servers. [Source](https://github.com/kaaek/Loki-DNS-Spoofer)
- Developed **Icepick**, a multithreaded content-discovery tool with configurable recursion depth and status-code filtering. [Source](https://github.com/kaaek/Icepick-Directory-Buster)
- Developed **Strix**, a remote keylogger that encrypts captured keystrokes with AES-256 and exfiltrates them by email at timed intervals. For educational purposes only, to be used on your own devices. [Source](https://github.com/kaaek/Strix-Keylogger)
- Built **Mimir**, a web vulnerability scanner for reflected, stored, and DOM-based XSS and SQL injection, with configurable crawling, Playwright-driven DOM analysis, and NVD CVE enrichment of findings. [Source](https://github.com/kaaek/Mimir-Vulnerability-Scanner)
- Authored a penetration testing methodology handbook consolidating coursework and CTF engagement experience. [Pentesting-Handbook](https://github.com/kaaek/Pentesting-Handbook)

{{< reflection >}}
Writing the tools taught me how attacks work at the packet and protocol level. This comes from my Ethical Hacking courses. Strix could harm a real user, so I state that it is for educational use on your own devices. The ethics of such a tool matter as much as the code.
{{< /reflection >}}

## Linux Server CTF
Nov 2025 – Dec 2025 · `Web Exploitation` `Privilege Escalation` `Linux`

- Conducted a black-box penetration test of a Linux web server as part of a four-member team. Mapped the attack surface through service, vulnerability, and web-content enumeration, uncovering exposed credentials.
- Gained initial access via FTP and escalated to root by chaining missing input validation in a custom shell script with a Docker group misconfiguration, ending in a container escape.
- Authored a remediation report with CVSS-rated findings and prioritized mitigations for input validation, credential handling, and container hardening.

*No public repository.*

{{< reflection >}}
I learned to chain small weaknesses into one full compromise. The exposed credentials, the unchecked script input and the Docker group each looked minor alone. Writing the remediation report showed me the defender's side. The report ties to CVSS, a professional scoring standard, and it helps the server owner decide what to fix first.
{{< /reflection >}}

## Two-Tier AWS Infrastructure
Mar 2026 · `Terraform` `AWS` `Nginx` `Node.js`

- Provisioned isolated staging and production environments in AWS with Terraform: a VPC with public and private subnets across two Availability Zones, NAT gateways, Auto Scaling Groups, and a bastion host.
- Fronted private Node.js/Express microservices with a public ALB and Nginx reverse proxy, load-balancing the backend tier through an internal ALB.
- Enforced least-privilege access with security groups and IAM roles, and kept application secrets in AWS SSM Parameter Store.

[Source](https://github.com/kaaek/Terraform-Challenge)

{{< reflection >}}
I learned how to keep two environments identical in structure with the same Terraform code. The work applies my DevSecOps & Infrastructure Automation course. Least-privilege rules made setup slower, but they reduce the damage of one stolen credential. The other perspective is the operator, who needs the staging and production setups to behave the same.
{{< /reflection >}}

## Vehicular Digital-Twin Research
June 2026 – Present · `Python` `Gymnasium` `TD3` `PPO`

Research done as a Research Assistant at AUB (see [Experience](/experience/)): a Python research codebase comparing reinforcement learning against heuristic baselines for vehicular digital-twin scheduling. [Source](https://github.com/kaaek/Roadside-Digital-Twin-TD3-Sync)

## More on GitHub
Further public repositories, described as on their GitHub pages:

- **[Flavors](https://github.com/kaaek/Flavors)** (`Java`): web app that connects F&B brands to food bloggers: offer collaborations to creators for marketing campaigns, pay via escrow, and measure ROI instead of guessing it.
- **[Space-Mission-Control-Data-Warehouse](https://github.com/kaaek/Space-Mission-Control-Data-Warehouse)** (`PL/pgSQL`): course project for Database Systems containing OLTP and OLAP databases for space agencies.
- **[FastMCP-demo-server](https://github.com/kaaek/FastMCP-demo-server)** (`Python`): MCP server Python project consisting of general tools with varying levels of access and agency: query APIs, manage a SQLite db, and network operations for network and security research.
- **[Card-Management-System](https://github.com/kaaek/Card-Management-System)** (`Java` `Spring Boot` `PostgreSQL`): backend-focused API-based Card Management System for a fin-tech company, managing Card, Account, and Transaction entities through a RESTful API.
- **[Library-Management-System](https://github.com/kaaek/Library-Management-System)** (`Java` `Spring Boot`): Spring Boot microservice for a library with CRUD operations for books, authors, borrowers, and borrowing transactions, using DTOs, logging, and validation.
- **[xv6-extended](https://github.com/kaaek/xv6-extended)** (`C`): extending xv6's functionality for CMPS 240 - Operating Systems at the American University of Beirut.
- **[crnkey](https://github.com/kaaek/crnkey)** (`Python`): types course registration numbers (CRNs) with one keybind.
- **[Elementary-Number-Theory-Cheatsheet](https://github.com/kaaek/Elementary-Number-Theory-Cheatsheet)** (`TeX`): a six-page cheat sheet spanning divisibility and GCD, congruences, CRT, Hensel's lemma, quadratic reciprocity, the Legendre and Jacobi symbols, sums of squares, Gaussian integers, quaternions, groups, primitive roots, continued fractions, and the Pell equation.
