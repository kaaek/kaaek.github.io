---
title: "Projects"
description: "Projects by Khalil El Kaaki: Active Directory and Linux CTF engagements, an offensive security tool suite, two-tier AWS infrastructure with Terraform, and quantum software testing, information-theoretic evaluation of Tor defenses, a data warehouse, vehicular research and code on GitHub."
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
BloodHound showed us the shortest path to Domain Admin, and that taught me a clear map beats guessing. A defender reads our report next, so it must help them fix each step.
{{< /reflection >}}

## Offensive Security Tool Suite
May 2026 · `Python` `Scapy` `Playwright` `Threading`

- Built **Loki**, a Scapy-based ARP/DNS spoofing man-in-the-middle tool that redirects victim traffic to attacker-controlled web servers. [Source](https://github.com/kaaek/Loki-DNS-Spoofer)
- Developed **Icepick**, a multithreaded content-discovery tool with configurable recursion depth and status-code filtering. [Source](https://github.com/kaaek/Icepick-Directory-Buster)
- Developed **Strix**, a remote keylogger that encrypts captured keystrokes with AES-256 and exfiltrates them by email at timed intervals. For educational purposes only, to be used on your own devices. [Source](https://github.com/kaaek/Strix-Keylogger)
- Built **Mimir**, a web vulnerability scanner for reflected, stored, and DOM-based XSS and SQL injection, with configurable crawling, Playwright-driven DOM analysis, and NVD CVE enrichment of findings. [Source](https://github.com/kaaek/Mimir-Vulnerability-Scanner)
- Authored a penetration testing methodology handbook consolidating coursework and CTF engagement experience. [Pentesting-Handbook](https://github.com/kaaek/Pentesting-Handbook)

{{< reflection >}}
Writing the tools taught me how attacks work at the packet and protocol level. Strix could harm a real user, so I state that it is for educational use on your own devices.
{{< /reflection >}}

## Linux Server CTF
Nov 2025 – Dec 2025 · `Web Exploitation` `Privilege Escalation` `Linux`

- Conducted a black-box penetration test of a Linux web server as part of a four-member team. Mapped the attack surface through service, vulnerability, and web-content enumeration, uncovering exposed credentials.
- Gained initial access via FTP and escalated to root by chaining missing input validation in a custom shell script with a Docker group misconfiguration, ending in a container escape.
- Authored a remediation report with CVSS-rated findings and prioritized mitigations for input validation, credential handling, and container hardening.

*No public repository.*

{{< reflection >}}
The exposed credentials, the unchecked script input and the Docker group each looked minor alone, and I learned to chain such weaknesses. Writing the remediation report showed me the defender's side.
{{< /reflection >}}

## Two-Tier AWS Infrastructure
Mar 2026 · `Terraform` `AWS` `Nginx` `Node.js`

- Provisioned isolated staging and production environments in AWS with Terraform: a VPC with public and private subnets across two Availability Zones, NAT gateways, Auto Scaling Groups, and a bastion host.
- Fronted private Node.js/Express microservices with a public ALB and Nginx reverse proxy, load-balancing the backend tier through an internal ALB.
- Enforced least-privilege access with security groups and IAM roles, and kept application secrets in AWS SSM Parameter Store.

[Source](https://github.com/kaaek/Terraform-Challenge)

{{< reflection >}}
I learned to keep two environments identical by using the same Terraform code. Least-privilege rules made setup slower, but they limit the damage of one stolen credential.
{{< /reflection >}}

## Mutation Testing of Quantum Circuits
Nov 2026 – Dec 2026 · `Python` `PennyLane` `Quantum Software Testing`

- With a partner, I studied mutants of quantum circuits. A mutant is a copy of a circuit with one gate changed. A test kills a mutant when it sees a difference.
- We built an exact classifier for 1,627 mutants of 10 circuits. It labels each mutant by the measurement settings that catch it. A setting picks X, Y or Z for each wire, which gives 540 settings in all.
- Z measurements missed 447 of the 1,223 mutants that change the circuit (36.5%). X and Y recovered 325 of them.
- 122 mutants looked like the original in Z, X and Y on every wire. Only mixed settings caught them, such as X on one wire and Y on another.
- The key finding: the mixed-basis setting matters more than the shots predictor. At 100 shots per setting, the best mixed setting of each mutant reached 98.1% of the killable mutants. Z alone reached 60.7%.
- We also predicted how many shots a test needs. The prediction was within a factor of two of the measured count in 98.9% of 32,691 cases.

{{< figure-row >}}
{{< figure-project src="quantum-mutant-classes.png" alt="Bar chart of mutants per circuit, split by the class of measurement that detects them" caption="Mutants per circuit, by the settings that catch them. The mixed-basis-only mutants sit in three circuits." >}}
{{< figure-project src="quantum-setting-grid.png" alt="Grid showing the share of the 95 cluster-circuit mutants killed by each of 81 measurement settings" caption="Share of the 95 mixed-basis-only mutants in the four-qubit cluster circuit that each of the 81 settings kills." >}}
{{< /figure-row >}}

All 122 mixed-basis-only mutants sit in three circuits: the cluster circuit (95), the GHZ circuit with a phase gate (18) and the Bell circuit with a phase gate (9). 120 of them come from the insert operator and 2 from the flip-angle operator. These counts only describe our data.

I added these three circuits because we expected such mutants. So 122 is a count, not a rate. We used ideal circuits with no noise.

The professor saw the mixed-basis result as the main finding. He asked us to extend the work toward a more qualitative study. It would ask which circuit types give mixed-basis mutants, and which mutation operators, such as insert and replace, make them appear. This is a future direction.

[Source](https://github.com/kaaek/qmutation-impl)

## Deep Fingerprinting in Bits: What an Eavesdropper Gains Beyond Accuracy
Nov 2026 – Dec 2026 · `Python` `PyTorch` `Information Theory` `Tor`

- I measured how much an eavesdropper learns from encrypted Tor traffic. The eavesdropper sees only packet directions. The attack is Deep Fingerprinting, a neural network that guesses the visited site.
- I argue that accuracy and precision are too optimistic for this question. They count exact hits, so they do not say how much information the trace gives away. I measure it in bits instead, with maximal leakage and Fano's inequality.
- With 100 sites, 6.64 bits is the most an attacker can learn. In the closed world, the bounds were 6.57, 6.61 and 6.64 bits.
- WTF-PAD hides almost nothing: the trace still gave at least 6.29 bits.
- Walkie-Talkie cut the attack's accuracy to 49.27%, yet the trace still gave at least 5.60 bits. Of the two defenses I tested, it was the best, and it hid at most 1.04 of 6.64 bits.
- In the open world, precision fell from 98.84% to 47.99% as unmonitored visits grew 100 times. Maximal leakage stayed at 6.64 bits.

{{< figure-project width="80%" src="tor-defended-leakage.png" alt="Bar chart of leakage bounds in bits for no defense, WTF-PAD, adaptive Walkie-Talkie and naive Walkie-Talkie, with a line at 6.64 bits" caption="Leakage bounds in bits for each defense. The Walkie-Talkie bars stay near 5.6 of 6.64 bits." >}}

I built both defenses myself as approximations on packet directions without timestamps. They are not the original tools, so these numbers do not prove anything about the real defenses. A stronger attacker could only raise the lower bounds.

[Source](https://github.com/kaaek/deep-fingerprinting-bits-of-accuracy)

## Space Mission Control Data Warehouse
Oct 2026 – Dec 2026 · `PostgreSQL` `SQL` `ETL` `Metabase` `pgAdmin`

- With a partner, I designed and built a data warehouse for a space-agency database. It is plain SQL: no ETL tool and no import wizard.
- The warehouse has two star schemas with 5 dimensions and 2 fact tables, for spacecraft telemetry and ground-station contact passes. Two data marts sit on top of it.
- The ETL uses stored procedures. It handles slowly changing dimensions (Type 2), data-quality checks, a refresh load and a log. It also loads public daily sunspot numbers from NOAA/SILSO.
- All 7 reconciliation checks matched between the source database and the warehouse.
- Each mart has a read-only role, and I wrote 13 OLAP queries with ROLLUP, CUBE and window functions.
- I built a Metabase dashboard on the operations mart and used pgAdmin to inspect and test the database.

{{< figure-row >}}
{{< figure-project src="dw-star-telemetry.png" alt="Star schema for telemetry readings with date, time of day, orbit and spacecraft dimensions" caption="Star schema for telemetry readings." >}}
{{< figure-project src="dw-star-contact.png" alt="Star schema for ground-station contact passes" caption="Star schema for contact passes." >}}
{{< /figure-row >}}

{{< figure-row >}}
{{< figure-project src="dw-mart-operations.png" alt="Data mart diagram with a daily telemetry fact table and spacecraft, date and orbit dimensions" caption="The operations data mart." >}}
{{< figure-project src="dw-mart-communications.png" alt="Data mart diagram with a contact-pass fact table and spacecraft, date, time of day and ground-station dimensions" caption="The communications data mart." >}}
{{< /figure-row >}}

{{< figure-row >}}
{{< figure-project src="dw-dashboard.jpg" alt="Dark-theme Metabase executive dashboard with number cards and charts" caption="Metabase dashboard on the operations mart." >}}
{{< figure-project src="dw-reconciliation.jpg" alt="pgAdmin result of the reconciliation view with seven rows, all marked MATCH" caption="Seven checks compare the source with the warehouse. All seven match once rejected rows are counted." >}}
{{< /figure-row >}}

[Source](https://github.com/kaaek/Space-Mission-Control-Data-Warehouse)

## Digital Twin Framework with RSU Failure Recovery in Vehicular Networks
June 2026 – Present · `Python` `Gymnasium` `Reinforcement Learning` `Imitation Learning` `Age of Information`

Research done as a Research Assistant at AUB (see [Experience](/experience/)). I am a co-author of a paper submitted to the 2027 IEEE Virtual Conference on Communications (VCC), Main Track.

- A roadside unit (RSU) can fail, and then the digital twin of its zone gets no updates. In our framework, a leader vehicle takes over the role of the failed RSU. It polls sensors on other vehicles, processes the data on board and uploads it to the next working RSU.
- We measure freshness with age of information. A mixed-integer linear program (MILP) gives the best schedule, but it needs future knowledge and takes minutes. We use it as a benchmark.
- A model predictive control (MPC) scheduler re-solves the problem over a short window. A neural network learns to imitate it and decides in about 12 ms.
- The learned scheduler stays within 1–3.5% of the MILP benchmark when samples are not scarce. It lowers the sum age of information by up to 47% against greedy baselines.
- My part: I built the simulator, the feasibility check and the first reinforcement-learning schedulers and baselines. These came before the final approach.

[Source](https://github.com/kaaek/Roadside-Digital-Twin-TD3-Sync)

## Flavors: Brand and Creator Marketplace
Oct 2026 – Dec 2026 · `Java` `Spring Boot` `React` `PostgreSQL` `RabbitMQ` `Kubernetes`

- Flavors is a web app where restaurants pay food creators to post about them, and see what they got back. An admin approves every creator. Brands search creators by food, city, followers, engagement, price and past ROI.
- The brand pays up front, and Flavors holds the money in escrow. The creator is paid only after the brand approves the proof of delivery.
- Each campaign comes with a follower offer. A diner claims a personal QR code, the cashier scans it, and the brand sees revenue, cost and ROI.
- In a team of six, I designed and led the move from one application to eight Spring Boot services behind an Nginx gateway. They talk over HTTP and RabbitMQ events.
- I designed the money flow for escrow, refunds, disputes and cancellation around a RabbitMQ transactional outbox and inbox.
- I specified login with short-lived JWT tokens and public keys, a test for package boundaries, and release-blocking race and contract tests.
- I reviewed and merged teammates' pull requests, ran sprints on Jira and led standups.

{{< figure-row >}}
{{< figure-project src="flavors-landing.png" alt="Flavors landing page" caption="The landing page." >}}
{{< figure-project src="flavors-creator-search.png" alt="Creator search page with filters and a list of verified creators" caption="A brand searches verified creators." >}}
{{< /figure-row >}}

{{< figure-row >}}
{{< figure-project src="flavors-campaign-escrow.png" alt="Campaign page showing the payment held in escrow" caption="The campaign page, with the payment held in escrow." >}}
{{< figure-project src="flavors-offer-qr-mobile.png" alt="Phone screen showing a diner's personal QR code for an offer" caption="A diner shows a personal QR code at the till." >}}
{{< /figure-row >}}

The screenshots show demo data with invented names, and payments use a demo gateway.

[Source](https://github.com/kaaek/Flavors)

## More on GitHub
Further public repositories, described as on their GitHub pages:

- **[xv6-extended](https://github.com/kaaek/xv6-extended)** (`C`): extending xv6's functionality for CMPS 240 - Operating Systems at the American University of Beirut.
- **[crnkey](https://github.com/kaaek/crnkey)** (`Python`): types course registration numbers (CRNs) with one keybind.
- **[Elementary-Number-Theory-Cheatsheet](https://github.com/kaaek/Elementary-Number-Theory-Cheatsheet)** (`TeX`): a six-page cheat sheet spanning divisibility and GCD, congruences, CRT, Hensel's lemma, quadratic reciprocity, the Legendre and Jacobi symbols, sums of squares, Gaussian integers, quaternions, groups, primitive roots, continued fractions, and the Pell equation.
