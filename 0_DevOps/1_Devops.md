# DevOps Learning Journey

> A structured learning guide to DevOps, software delivery, SDLC and project management.

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Focus](https://img.shields.io/badge/Focus-DevOps-0969da) ![Format](https://img.shields.io/badge/Format-Study%20Notes-lightgrey)

## Table of contents

- [Day 01 — DevOps fundamentals](#day-01--devops-fundamentals)
- [Day 02 — Software Development Life Cycle](#day-02--software-development-life-cycle)
- [Project management and company roles](#project-management-and-company-roles)
- [Agile and Scrum](#agile-and-scrum)
- [Jira practical exercise](#jira-practical-exercise)
- [Interview preparation](#interview-preparation)
- [Learning checklist](#learning-checklist)
- [References and scope](#references-and-scope)

## Day 01 — DevOps fundamentals

### 1. What is DevOps?

DevOps is a culture and collection of practices that improve application delivery by bringing development and operations together. Its purpose is to deliver changes faster while maintaining quality and reliability.

- **Development (Dev):** Design, write and maintain application code.
- **Operations (Ops):** Deploy, operate and maintain applications and infrastructure.

The lecture emphasizes four pillars of improved delivery:

```mermaid
flowchart TD
    A[DevOps culture] --> B[Improved application delivery]
    B --> C[Automation]
    B --> D[Quality]
    B --> E[Continuous monitoring]
    B --> F[Continuous testing]
```

| Pillar | Purpose | Example |
|---|---|---|
| Automation | Reduce repetitive manual work | Automated builds and deployments |
| Quality | Improve reliability of releases | Code reviews and quality checks |
| Continuous monitoring | Detect problems and gather feedback | Application health and error alerts |
| Continuous testing | Validate changes throughout delivery | Automated regression tests |

### 2. Why DevOps?

In the traditional delivery model discussed in the lecture, developers, testers, system administrators, build and release engineers (BRE), and server administrators often handled separate stages. Manual handoffs and configuration could delay releases.

#### Traditional delivery workflow

```mermaid
flowchart LR
    A[Developer] --> B[Central source repository]
    B --> C[Build and application server]
    C --> D[Testing team]
    D --> E[Build and release engineer]
    E --> F[Pre-production]
    F --> G[Production]
    G --> H[Customer]
    I[System and server administrators] --> C
```

The lecture mentions SVN and CVS as source control examples and VMware, OpenStack and Xen in the infrastructure context. These technologies are not inherently incompatible with DevOps; the distinction is primarily how teams collaborate and automate delivery.

| Traditional responsibility | Typical activity |
|---|---|
| System administrator | Configure and maintain operating systems |
| Server administrator | Maintain application servers and infrastructure |
| Build and release engineer | Build, package and coordinate releases |
| Testing team | Verify application functionality and quality |
| Developer | Implement application changes |

#### DevOps delivery workflow

```mermaid
flowchart LR
    A[Developer] --> B[Git repository]
    B --> C[Automated build]
    C --> D[Automated tests]
    D --> E[Release readiness]
    E --> F[Deployment]
    F --> G[Production]
    G --> H[Monitoring and feedback]
    H --> A
```

| Traditional delivery example | DevOps-oriented delivery |
|---|---|
| Separate teams and handoffs | Shared ownership and collaboration |
| Repeated manual work | Automated, repeatable workflows |
| Testing concentrated late in delivery | Continuous testing |
| Manual release coordination | CI/CD with appropriate approvals |
| Delayed feedback | Continuous monitoring and feedback |

#### Example: upgrading an e-commerce website

Suppose `example.com` needs to upgrade from version 1 to version 2. The lecture illustrates a manual release taking 10 days and an improved workflow taking hours or 1–2 days. Another illustration compares two weeks with one week.

These are teaching examples, not guaranteed performance improvements. Actual delivery time depends on complexity, testing, approvals and infrastructure.

### 3. CI/CD

CI/CD is a key practice supporting the DevOps culture, rather than a synonym for DevOps itself.

| Term | Explanation |
|---|---|
| Continuous Integration (CI) | Frequently integrate code changes and automatically validate them through builds and tests. |
| Continuous Delivery | Keep validated changes ready for release; production deployment may require approval. |
| Continuous Deployment | Automatically release changes to production after required checks pass. |

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C[Test]
    C --> D{Checks pass?}
    D -->|Yes| E[Ready for release]
    D -->|No| F[Fix and retry]
    F --> A
    E --> G[Deploy]
    G --> H[Monitor]
```

### 4. How to introduce yourself

The lecture connects DevOps with backgrounds in system administration, build and release engineering, server administration and software development, including Java and Python. It also mentions Git and Kubernetes in the context of skills.

**Fresher interview template**

> Good morning. My name is [Name], and I am currently pursuing or have completed [Qualification]. I am learning DevOps with a focus on application delivery, automation, continuous integration, testing and monitoring. I am developing practical skills in [tools actually learned] through [actual project or exercise]. My goal is to build reliable, repeatable software delivery workflows and grow as a DevOps engineer.

**Experienced candidate template**

> I have [actual years] of experience in [actual role]. My work involves [actual responsibilities], including relevant automation, CI/CD, infrastructure management or monitoring activities. In my project, I used [tools actually used] to address [specific problem], resulting in [verified outcome].

Do not claim experience, tools or achievements that you cannot explain or demonstrate.

### 5. Day-to-day activities of a DevOps engineer

The screenshots list this as a Day 01 topic but do not provide a complete daily schedule. The following is an illustrative expansion of the responsibilities discussed.

| Activity | Typical work |
|---|---|
| Health checks | Review application availability, infrastructure and alerts |
| Stand-up | Discuss progress, next tasks and blockers |
| Task management | Review assigned Jira issues and update status |
| CI/CD | Maintain pipelines and investigate failed builds or tests |
| Infrastructure | Configure environments and automate provisioning |
| Deployment | Coordinate releases, validate changes and support rollback |
| Troubleshooting | Investigate logs, failures and resource issues |
| Documentation | Record changes, procedures and incident resolutions |

---

## Day 02 — Software Development Life Cycle

### What is SDLC?

The Software Development Life Cycle (SDLC) is a structured process for designing, developing, testing, delivering and maintaining high-quality software.

The lecture's e-commerce example uses six stages: planning, defining, designing, building, testing and deployment. A separate lifecycle illustration also includes maintenance; it is shown here as a continuing stage after release.

```mermaid
flowchart LR
    A[Planning] --> B[Defining requirements]
    B --> C[Designing]
    C --> D[Building]
    D --> E[Testing]
    E --> F[Deployment]
    F --> G[Maintenance and feedback]
    G --> A
```

### E-commerce case study: adding a kids category

Imagine `example.com` already sells products for men and women. The business wants to introduce a kids category.

| Stage | Application to the case study | Typical output |
|---|---|---|
| Planning | Identify the need for a kids category and its scope | Initial plan |
| Defining | Document age groups, catalog and feature requirements | Requirements document |
| Designing | Design the interface, services and data structure | HLD and LLD |
| Building | Implement the feature and commit source code to Git | Application code and build artifact |
| Testing | Verify category navigation, filtering and functionality | Test results |
| Deployment | Release the validated feature to production | Customer-accessible feature |
| Maintenance | Monitor behavior and fix issues after release | Feedback and improvements |

### Design documents

- **HLD (High-Level Design):** Overall architecture, components and interactions.
- **LLD (Low-Level Design):** Detailed implementation, interfaces and component behavior.

### Where DevOps fits into SDLC

The lecture particularly highlights building, testing and deployment as opportunities to make delivery faster and more automated. DevOps can also support planning, design and maintenance through collaboration and feedback.

```mermaid
flowchart TD
    A[Developer writes code] --> B[Git source repository]
    B --> C[Build and package]
    C --> D[Test environment]
    D --> E[QA or QE validation]
    E --> F[Production deployment]
    F --> G[Customer]
    F --> H[Monitoring]
    H --> A
```

| Environment | Purpose |
|---|---|
| Development | Implement and integrate changes |
| Testing | Validate functionality and quality |
| Pre-production / Staging | Validate release readiness in a production-like environment |
| Production | Serve actual customers |

---

## Project management and company roles

Software delivery involves multiple roles. The exact responsibilities and reporting structure vary across organizations.

| Role | Responsibility |
|---|---|
| Business Analyst (BA) | Gather and document customer requirements |
| Product Manager (PM) | Define product vision, goals and priorities |
| Product Owner (PO) | Manage the backlog and translate goals into actionable work |
| UI/UX Designer | Design the interface and user experience |
| Software Architect | Design system architecture and technical frameworks |
| Developer | Implement UI, APIs and application functionality |
| Quality Assurance / Quality Engineer (QA/QE) | Validate quality, functionality and performance |
| Database Administrator (DBA) | Design, maintain and manage databases |
| Security Engineer | Protect applications and infrastructure |
| DevOps Engineer | Build CI/CD workflows and manage environments |
| Release Manager (optional) | Plan and coordinate releases |
| Site Reliability Engineer (SRE) | Improve service reliability, availability and performance |
| Technical Writer | Prepare documentation for users and engineers |

### From customer requirement to delivery

```mermaid
flowchart TD
    A[Customer requirement] --> B[Business Analyst]
    B --> C[Business requirements document]
    C --> D[Product Manager: priorities]
    D --> E[Product Owner: backlog]
    E --> F[Software Architect: HLD and LLD]
    F --> G[Cross-functional delivery team]
    G --> H[Developers]
    G --> I[QA and QE]
    G --> J[DevOps]
    G --> K[DBA and Security]
    H --> L[Validated release]
    I --> L
    J --> L
    K --> L
    L --> M[Customer feedback]
    M --> E
```

This is a simplified illustration of collaboration, not a mandatory organizational hierarchy.

### Project management terminology

| Term | Meaning |
|---|---|
| BRD | Business Requirements Document |
| Epic | Large body of work that can be divided into smaller items |
| User story | Requirement expressed from a user's perspective |
| Task | Specific piece of work |
| Bug | Defect that needs investigation or correction |
| Backlog | Ordered collection of work to be considered or completed |

---

## Agile and Scrum

The lecture introduces Agile, Scrum, sprints and sprint retrospectives. The definitions below expand those headings for revision.

**Agile** is an approach to software development emphasizing incremental delivery, collaboration, feedback and adaptation.

**Scrum** is a framework for managing complex work in short, fixed-length iterations called sprints. The lecture illustrates a 2–3 week sprint; Scrum permits sprints of one month or less.

```mermaid
flowchart LR
    A[Product backlog] --> B[Sprint planning]
    B --> C[Sprint backlog]
    C --> D[Sprint work and Daily Scrum]
    D --> E[Sprint review]
    E --> F[Sprint retrospective]
    F --> A
```

| Scrum event | Purpose |
|---|---|
| Sprint planning | Establish a sprint goal and plan work |
| Daily Scrum | Inspect progress and adapt the plan |
| Sprint review | Inspect the outcome with stakeholders and gather feedback |
| Sprint retrospective | Identify improvements to the team's working practices |

Scrum defines three accountabilities: Product Owner, Scrum Master and Developers. DevOps, QA and other specialists can participate in the cross-functional team.

The screenshot includes an unexplained `40%` beside the retrospective note. Its meaning is not established, so it is not treated as a Scrum rule or metric.

---

## Jira practical exercise

Jira is a project and issue management tool. The lecture introduces installation/setup, project creation and task management. The following exercise is an added hands-on example; Jira Cloud can be used in a browser without local installation.

1. Open [Jira](https://www.atlassian.com/software/jira) using an authorized account or practice environment.
2. Create a Scrum project named `E-Commerce DevOps Practice`.
3. Create an epic for the kids category.
4. Add a user story and implementation tasks.
5. Create a sprint, add the relevant work and update issue statuses as work progresses.
6. Review the completed work and identify improvements.

### Sample backlog

| Issue type | Summary | Suggested owner |
|---|---|---|
| Epic | Introduce kids category | Product Owner |
| Story | Browse kids products by age group | Delivery team |
| Task | Design category page | UI/UX Designer |
| Task | Implement catalog API | Developer |
| Task | Configure build and test pipeline | DevOps Engineer |
| Task | Validate filters and navigation | QA Engineer |
| Task | Deploy to staging and validate | DevOps Engineer |

Example user story: As a shopper, I want to filter kids products by age group so that I can find relevant items.

Example acceptance criteria: the category is accessible, supported age filters return matching products, and an empty result is handled clearly.

```mermaid
flowchart LR
    A[To Do] --> B[In Progress]
    B --> C[Review or Testing]
    C --> D[Done]
    C -->|Changes required| B
```

---

## Interview preparation

<details>
<summary><strong>1. What is DevOps?</strong></summary>

DevOps is a culture and set of practices that improve application delivery through collaboration, automation, quality, continuous testing and monitoring.

</details>

<details>
<summary><strong>2. Why do we need DevOps?</strong></summary>

It reduces manual handoffs and repetitive work, improves feedback and helps teams deliver reliable software faster.

</details>

<details>
<summary><strong>3. Is DevOps a tool?</strong></summary>

No. DevOps is a culture supported by practices and tools such as Git, CI/CD systems and monitoring platforms.

</details>

<details>
<summary><strong>4. What is CI/CD?</strong></summary>

CI integrates and validates code changes frequently. Continuous Delivery keeps changes ready for release, while Continuous Deployment automatically releases validated changes to production.

</details>

<details>
<summary><strong>5. What is SDLC?</strong></summary>

SDLC is a structured process for planning, defining, designing, building, testing, deploying and maintaining software.

</details>

<details>
<summary><strong>6. How does DevOps improve SDLC?</strong></summary>

DevOps improves collaboration and automates activities such as builds, testing and deployment while providing continuous feedback.

</details>

<details>
<summary><strong>7. What is the difference between HLD and LLD?</strong></summary>

HLD describes the overall architecture. LLD describes detailed component design and implementation.

</details>

<details>
<summary><strong>8. What is the role of a DevOps engineer?</strong></summary>

Typical responsibilities include maintaining CI/CD pipelines, managing environments, automating infrastructure, monitoring applications and troubleshooting delivery issues.

</details>

<details>
<summary><strong>9. What is a sprint?</strong></summary>

A sprint is a fixed-length Scrum iteration of one month or less in which the team works toward a sprint goal.

</details>

<details>
<summary><strong>10. What is the difference between a sprint review and retrospective?</strong></summary>

The review focuses on the product outcome and feedback. The retrospective focuses on improving the team's working practices.

</details>

<details>
<summary><strong>11. What is Jira used for?</strong></summary>

Jira helps teams organize work, manage backlogs and sprints, track issues and communicate progress.

</details>

<details>
<summary><strong>12. How do you describe your daily activities in an interview?</strong></summary>

Describe your actual work or practice projects. For example, a learner can explain how they review tasks, maintain a practice repository, test changes and document results. Do not present hypothetical production work as experience.

</details>

## Learning checklist

### Day 01

- [ ] Explain DevOps and its four delivery improvement pillars.
- [ ] Compare traditional and DevOps delivery workflows.
- [ ] Explain CI, Continuous Delivery and Continuous Deployment.
- [ ] Prepare a truthful self-introduction.
- [ ] Describe typical DevOps responsibilities.

### Day 02

- [ ] Explain each SDLC stage using the e-commerce example.
- [ ] Differentiate HLD and LLD.
- [ ] Identify development, testing, staging and production environments.
- [ ] Explain how DevOps supports SDLC.

### Project management

- [ ] Identify company roles and responsibilities.
- [ ] Understand epics, stories, tasks and backlogs.
- [ ] Explain Agile, Scrum and sprint events.
- [ ] Create a practice Jira project and backlog.
- [ ] Revise interview questions.

## References and scope

**Primary learning material:** The 17 supplied lecture screenshots covering Day 01, Day 02 and project management. Repeated illustrations have been consolidated and redrawn as Mermaid workflows. Interview templates, detailed definitions, sample Jira tasks and checklists are supplementary learning material, not verbatim lecture transcripts. Ambiguous annotations are not used as factual claims.

Suggested further reading (not consulted for this README):

- [AWS — What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)
- [Git documentation](https://git-scm.com/doc)
- [Scrum Guide](https://scrumguides.org/)
- [Atlassian Jira documentation](https://support.atlassian.com/jira-software-cloud/)
- [Mermaid documentation](https://mermaid.js.org/)

---

**Learning focus:** Understand the software delivery process before moving into individual DevOps tools.
