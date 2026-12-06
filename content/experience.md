---
title: "Experience"
description: "Experience of Khalil El Kaaki: teaching assistant for computer networks, vehicular communications research, Cryptography Club secretary, internships at Murex and areeba, and PSAT tutoring."
---

## Teaching and research

### Teaching Assistant, Computer Networks
**Maroun Semaan Faculty of Engineering and Architecture, American University of Beirut** · Sept 2026 – Present · Part-time

- I assist in the computer networks course. I started after I left my Murex internship.

#### Reflection
This job lets me review the networking basics that my security work uses. It connects to my Computer Network Modelling & Optimization course, and to the network attacks I built in Ethical Hacking. I now see the material from the side of the students, which shows me which topics are hard to learn.

### Vehicular Communications Research Assistant
**American University of Beirut** · June 2026 – Present

- Formulated a leader-assisted vehicular digital-twin synchronization model for roadside-unit (RSU) failure scenarios, jointly modeling age of information, scheduling, Shannon-capacity wireless links, CPU backlog, and accuracy constraints.
- Built a Gymnasium-based simulator and reinforcement-learning training suite for TD3 and PPO continuous-control policies over an 80-dimensional observation space and 7-dimensional action space.
- Designed a Monte Carlo evaluation protocol with multi-parameter sensitivity sweeps (vehicle count, bandwidth, task-arrival rate) to produce statistically defensible, generalizable results.

Code: [Roadside-Digital-Twin-TD3-Sync](https://github.com/kaaek/Roadside-Digital-Twin-TD3-Sync) on GitHub, a Python research codebase comparing reinforcement learning against heuristic baselines for vehicular digital-twin scheduling.

`Python` `Gymnasium` `Reinforcement Learning` `TD3` `PPO`

#### Reflection
I learned that a model is only useful if its results hold when the inputs change. This is why I ran sweeps over vehicle count, bandwidth and task-arrival rate. The hardest part was the number of interacting variables in one model. The work draws on my Computer Network Modelling & Optimization course. A reader of the results needs to trust them, so I designed the evaluation for that reader.

### Secretary, AUB Cryptography Club
**American University of Beirut** · Sept 2026 – Present

- I serve as secretary of the club. Its recent events include a Linux 101 workshop, a talk on modern security topics by Dr. Ibrahim Issa, a cryptocurrency workshop, and a panel on Chat Control.

#### Reflection
The club puts me next to students who share my interest in security. The events cover both practice and policy. The Chat Control panel showed me that security choices also affect privacy and society.

{{< gallery >}}
{{< photo src="crypto-club-security-talk.jpg" alt="Group photo after a security talk hosted by the AUB Cryptography Club" >}}
{{< photo src="crypto-club-fair.jpg" alt="AUB Cryptography Club members at the club fair" >}}
{{< photo src="crypto-club-linux-101-a.jpg" alt="Speaker teaching the Linux 101 workshop to a full classroom" >}}
{{< photo src="crypto-club-linux-101-b.jpg" alt="Students following the Linux 101 workshop on their laptops" >}}
{{< /gallery >}}

## Internships

### Software Engineering Intern, Murex
**Murex** · June 2026 – Sept 2026

- Shipped 1,495 unit and architecture tests across 76 backend .NET services using MSTest and NetArchTest.Rules, strengthening regression coverage ahead of release and enforcing architectural constraints.
- Isolated application logic from external APIs, SDKs, and persistence layers using Moq and in-memory Entity Framework DbContext substitutes, keeping tests deterministic and fast.
- Diagnosed and fixed production defects, and integrated the test suite into Jenkins CI/CD pipelines to gate merges on repeatable regression checks.

`.NET` `C#` `MSTest` `NetArchTest.Rules` `Moq` `Entity Framework` `Jenkins`

#### Reflection
I learned how to test code that depends on outside systems. Mocks and in-memory databases made the tests fast and repeatable. Keeping tests deterministic across 76 services was the main challenge. The work applies my Software Engineering course. Other developers rely on these tests, since they gate merges in the pipeline.

### Software Engineering Intern, areeba
**areeba** · Aug 2025 – Sept 2025

- Delivered three Java Spring Boot microservices: card and account management, a book-lending service with borrowing and billing workflows, and event-driven email notifications on borrow and return.
- Introduced patch DTOs in a production microservice, cutting boilerplate by 30% and simplifying partial updates.
- Implemented OpenFeign clients for synchronous inter-service communication between the payment and inventory services.

`Java` `Spring Boot` `OpenFeign` `Microservices`

#### Reflection
This internship lasted one month. It was my first software engineering experience ever, two years before my software engineering course at university. Learning Spring Boot directly in industry was an illuminating experience. I learned how services call each other and how an API change affects its callers. The OpenFeign work showed me that one service depends on the contract of another.

## Tutoring and community

### PSAT Tutor, Test Prep Institute
**Test Prep Institute** · Nov 2024 – Aug 2025 · Part-time

- Lectured Pre-SAT material to ninth graders at Sagesse Ain Saadeh and Wellspring Learning Community: 4 classrooms of about 20 students each.
- Proctored mock PSAT exams.

#### Reflection
I learned to explain a topic at the level of a ninth grader. Teaching four classrooms showed me that students learn at different speeds. This skill now helps me in my teaching assistant role.

### Human-Centered Design Project Lead, SkillSaff
**Extracurricular** · August 2022 – June 2023

- Led a community initiative that delivered college counseling, exam preparation, and Microsoft Office training to marginalized public-school students.
- Interviewed stakeholders, translated their needs into structured deliverables, and built the initiative's website.
- Earned the social entrepreneurship diploma from the Ali Ghandour Center for Leadership, Diversity, and Civic Engagement (AGC) for this project. See [Education](/education/).

#### Reflection
I learned to start from the needs of the students, not from my own ideas. Interviews with stakeholders shaped what we built. The students we served were the main perspective that mattered.

{{< gallery >}}
{{< photo src="skillsaff-career-day-group.jpg" alt="SkillSaff team and public-school students at Career Day 2024" >}}
{{< photo src="skillsaff-career-day-audience.jpg" alt="Students in the audience at SkillSaff Career Day 2024" >}}
{{< photo src="skillsaff-induction-presentation.jpg" alt="SkillSaff induction presentation in a school classroom" >}}
{{< photo src="skillsaff-induction-team.jpg" alt="SkillSaff team members at a school during induction week" >}}
{{< /gallery >}}
