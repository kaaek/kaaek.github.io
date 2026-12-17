---
title: "Experience"
description: "Experience of Khalil El Kaaki: teaching assistant for Ethical Hacking II and computer networks, vehicular communications research, Cryptography Club secretary, internships at Murex and areeba, and the SkillSaff project."
---

## Teaching Assistant, Ethical Hacking II
**American University of Beirut** · Spring 2027 (upcoming)

## Vehicular Communications Research Assistant
**American University of Beirut** · June 2026 – Present

- I co-authored a paper, "Digital Twin Framework with RSU Failure Recovery in Vehicular Networks", submitted to the 2027 IEEE Virtual Conference on Communications (VCC), Main Track. See [Projects](/projects/#digital-twin-framework-with-rsu-failure-recovery-in-vehicular-networks).
- I designed a framework that keeps a roadside digital twin up to date after a roadside unit (RSU) fails. A leader vehicle collects the sensor data and uploads it to the next working RSU.
- I built a mixed-integer linear program (MILP) as the benchmark, and a model predictive controller (MPC). I trained a neural scheduler to imitate the MPC.
- The neural scheduler stayed within 1–3.5% of the MILP benchmark when samples are not scarce. It cut the average sum age of information by up to 47% against greedy baselines.

Code: [Roadside-Digital-Twin-TD3-Sync](https://github.com/kaaek/Roadside-Digital-Twin-TD3-Sync) on GitHub.

`Python` `Gymnasium` `MILP` `Model Predictive Control` `Imitation Learning`

{{< reflection >}}
I learned that a model is only useful if its results hold when the inputs change. The hardest part was the number of interacting variables in one model.
{{< /reflection >}}

## Teaching Assistant, Computer Networks
**Maroun Semaan Faculty of Engineering and Architecture, American University of Beirut** · Sept 2026 – Dec 2026

- I explained network captures, Wireshark use and the OSI model in lab settings through active learning.
- I helped correct assignments and course projects, and I proctored exams.

{{< reflection >}}
This job lets me review the networking basics that my security work uses. I now see the material from the students' side, which shows me which topics are hard to learn.
{{< /reflection >}}

## Software Engineering Intern, Murex
**Murex** · June 2026 – Aug 2026

- I shipped 1,495 unit and architecture tests across 76 backend .NET services with MSTest and NetArchTest.Rules. The tests checked regressions and architecture rules.
- I isolated application logic from external APIs, SDKs and persistence layers with Moq and in-memory Entity Framework DbContext substitutes. The tests stayed deterministic.
- I diagnosed and fixed production defects. I integrated the test suite into Jenkins CI/CD pipelines for regression testing.

`.NET` `C#` `MSTest` `NetArchTest.Rules` `Moq` `Entity Framework` `Jenkins`

{{< reflection >}}
I learned how to test code that depends on outside systems, using mocks and in-memory databases. Keeping tests deterministic across 76 services was the main challenge.
{{< /reflection >}}

## Software Engineering Intern, areeba
**areeba** · Aug 2025 – Sept 2025

- I delivered three Java Spring Boot microservices: card and account management, a book-lending service with borrowing and billing workflows, and event-driven email notifications on borrow and return.
- I introduced patch DTOs in a production microservice. Boilerplate fell by 30% and partial updates became simpler.
- I implemented OpenFeign clients for synchronous inter-service communication between the payment and inventory services.

`Java` `Spring Boot` `OpenFeign` `Microservices`

{{< reflection >}}
This one-month internship was my first software engineering experience. I learned how services call each other and how an API change affects its callers.
{{< /reflection >}}

## Secretary and Linux 101 Instructor, AUB Cryptography Club
**American University of Beirut** · Sept 2026 – Present

- I wrote the course material and handouts for Linux 101 and taught all five sessions alone.
- I covered Linux history, installing an Ubuntu virtual machine in VMware, the shell, GNU text tools, file and folder management, users, groups and ownership, process management with `ps`, and `/etc/passwd` and `/etc/shadow`.
- I averaged 15 students per session, with a peak of about 30.

{{< reflection >}}
The club puts me next to students who share my interest in security. The Chat Control panel showed me that security choices also affect privacy and society.
{{< /reflection >}}

{{< gallery >}}
{{< photo src="crypto-club-security-talk.jpg" alt="Group photo after a security talk hosted by the AUB Cryptography Club" >}}
{{< photo src="crypto-club-fair.jpg" alt="AUB Cryptography Club members at the club fair" >}}
{{< /gallery >}}

## Human-Centered Design Project Lead, SkillSaff
**Extracurricular** · August 2022 – June 2023

- I led a community initiative that delivered college counseling, exam preparation and Microsoft Office training to marginalized public-school students.
- I interviewed stakeholders and turned their needs into structured deliverables. I built the initiative's website.
- I earned the social entrepreneurship diploma from the Ali Ghandour Center for Leadership, Diversity, and Civic Engagement (AGC) for this project. See [Education](/education/).

{{< reflection >}}
I learned to start from the needs of the students, not from my own ideas. Interviews with stakeholders shaped what we built.
{{< /reflection >}}
