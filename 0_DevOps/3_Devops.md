# DevOps Fundamentals | Learning Guide

> A structured, beginner-friendly guide to DevOps, software delivery, SDLC, Agile, Scrum, Jira and interview preparation.

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Focus](https://img.shields.io/badge/Focus-DevOps-0969da) ![Format](https://img.shields.io/badge/Format-Study%20Guide-green)

## Learning objectives

Understand the software delivery lifecycle, explain CI/CD, identify the responsibilities of a DevOps engineer, and apply project management concepts through a sample Jira exercise.

## Table of contents

- [01. DevOps fundamentals](#01-devops-fundamentals)
- [02. DevOps engineer responsibilities and tools](#02-devops-engineer-responsibilities-and-tools)
- [03. Software Development Life Cycle](#03-software-development-life-cycle)
- [04. Project management and company roles](#04-project-management-and-company-roles)
- [05. Agile and Scrum](#05-agile-and-scrum)
- [06. Jira practical exercise](#06-jira-practical-exercise)
- [07. DevOps glossary](#07-devops-glossary)
- [08. Interview self-introduction](#08-interview-self-introduction)
- [09. Interview questions and answers](#09-interview-questions-and-answers)
- [10. Study plan and learning checklist](#10-study-plan-and-learning-checklist)
- [11. Key takeaways and resources](#11-key-takeaways-and-resources)

---

## 01. DevOps fundamentals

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

#### DevOps Lifecycle

```mermaid
flowchart TD
    A[Plan] --> B[Code]
    B --> C[Build]
    C --> D[Test]
    D --> E[Release]
    E --> F[Deploy]
    F --> G[Operate]
    G --> H[Monitor]
    H --> A
```

#### DevOps Lifecycle Stages and Tools

| Stage | Description | Tools |
|-------|-------------|-------|
| Plan | Plan application requirements | Jira |
| Code | Write and manage source code | Git, GitHub |
| Build | Build the application | Maven, Gradle |
| Test | Test application functionality | Selenium, JUnit |
| Release | Prepare software for deployment | Jenkins |
| Deploy | Deploy the application | Docker, Kubernetes |
| Operate | Manage application infrastructure | AWS, Terraform |
| Monitor | Monitor application performance | Prometheus, Grafana |

#### Real-Time Example

Consider an e-commerce application introducing a new payment feature.

1. The developer writes the application code.
2. The developer pushes the code to GitHub.
3. Jenkins triggers the CI/CD pipeline.
4. Maven builds the application.
5. Automated tests verify the application.
6. Docker creates a container image.
7. Kubernetes deploys the application after required approvals.
8. Prometheus and Grafana monitor the application.

This process can be automated using DevOps practices.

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

### 4. Benefits of DevOps

| Advantage | Explanation |
|-----------|-------------|
| Faster Delivery | Release new features quickly |
| Automation | Reduce repetitive manual tasks |
| Collaboration | Improve communication between teams |
| Reliability | Reduce deployment failures |
| Scalability | Manage growing infrastructure |
| Monitoring | Identify application issues early |
| Faster Recovery | Restore services after failures |
| Cost Efficiency | Reduce unnecessary resource usage |
| Consistency | Maintain consistent environments |
| Productivity | Improve team efficiency |

---

## 02. DevOps engineer responsibilities and tools

A DevOps engineer is responsible for automation, infrastructure management, application deployment, troubleshooting and monitoring.

Actual responsibilities depend on the organization, project and experience level.

### Illustrative daily work schedule

| Time | Activity | Description |
|------|----------|-------------|
| 09:00 AM | Health Checks | Check servers, applications and monitoring alerts |
| 09:30 AM | Stand-up Meeting | Discuss tasks, progress and blockers |
| 10:00 AM | Jira Tickets | Review assigned tasks and incidents |
| 11:00 AM | CI/CD Pipelines | Manage pipelines and troubleshoot failures |
| 12:00 PM | Infrastructure | Manage cloud resources |
| 01:00 PM | Lunch Break | Take a break |
| 02:00 PM | Deployment | Deploy applications to different environments |
| 03:00 PM | Troubleshooting | Resolve application and infrastructure issues |
| 04:00 PM | Automation | Write scripts and improve pipelines |
| 05:00 PM | Documentation | Update tickets and document changes |

### 1. Application and Infrastructure Health Checks

- Check server availability.
- Monitor CPU utilization.
- Monitor memory utilization.
- Check disk space.
- Check application availability.
- Review monitoring alerts.
- Check container and pod status.
- Review application logs.

#### Tools

- Linux
- Prometheus
- Grafana
- AWS CloudWatch
- Kubernetes

### 2. Daily Stand-up Meeting

A daily stand-up meeting usually covers three questions:

1. What did you complete yesterday?
2. What are you planning to do today?
3. Do you have any blockers?

#### Example

Yesterday, I resolved a Jenkins pipeline failure.

Today, I am planning to automate the application deployment process.

Currently, I do not have any blockers.

### 3. Jira Ticket Management

- Review assigned tickets.
- Understand task requirements.
- Prioritize incidents and tasks.
- Update ticket status.
- Communicate with team members.
- Document completed work.

### Typical Jira Workflow

```mermaid
flowchart LR
    A[To Do] --> B[In Progress]
    B --> C[Review]
    C --> D[Done]
```

### 4. CI/CD Pipeline Management

- Create and maintain CI/CD pipelines.
- Configure automated builds.
- Configure automated testing.
- Troubleshoot pipeline failures.
- Manage build artifacts.
- Automate application deployments.
- Improve pipeline performance.

#### Tools

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure DevOps

### 5. Infrastructure Management

- Create and manage cloud infrastructure.
- Manage virtual machines.
- Configure networking.
- Manage storage resources.
- Maintain infrastructure security.
- Automate infrastructure provisioning.
- Optimize cloud resource usage.

#### Tools

- AWS
- Azure
- Google Cloud Platform
- Terraform
- Ansible

### 6. Application Deployment

Deploy applications across different environments.

```mermaid
flowchart LR
    A[Development] --> B[Testing]
    B --> C[Staging]
    C --> D[Production]
```

#### Responsibilities

- Build application artifacts.
- Create Docker images.
- Push images to container registries.
- Deploy applications to Kubernetes.
- Verify application health.
- Perform rollbacks when required.
- Follow deployment approval procedures.

#### Tools

- Docker
- Kubernetes
- Jenkins
- Helm
- Argo CD

### 7. Troubleshooting

Common issues handled by DevOps engineers:

- Build failures.
- Deployment failures.
- Application downtime.
- Container failures.
- Kubernetes pod issues.
- Server resource utilization issues.
- Network connectivity issues.
- Configuration errors.
- Infrastructure failures.

### 8. Automation

DevOps engineers automate repetitive tasks using scripts and automation tools.

#### Examples

- Server configuration.
- Application deployment.
- Infrastructure provisioning.
- Log management.
- Backup processes.
- Monitoring configuration.
- CI/CD workflows.

#### Tools

- Bash
- Python
- Ansible
- Terraform
- Jenkins

### 9. Monitoring and Logging

Monitoring helps identify issues before they significantly affect users.

#### Responsibilities

- Monitor application performance.
- Monitor server resources.
- Configure alerts.
- Analyze application logs.
- Investigate incidents.
- Improve system reliability.

#### Tools

- Prometheus
- Grafana
- ELK Stack
- AWS CloudWatch

### 10. Documentation

- Update Jira tickets.
- Document infrastructure changes.
- Maintain deployment procedures.
- Create troubleshooting guides.
- Document incident resolutions.
- Share knowledge with team members.

### Tool reference by responsibility

| Responsibility | Tools |
|----------------|-------|
| Operating System | Linux |
| Source Code Management | Git, GitHub, GitLab |
| Build Automation | Maven, Gradle |
| CI/CD | Jenkins, GitHub Actions |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Cloud Infrastructure | AWS, Azure, GCP |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Monitoring | Prometheus, Grafana |
| Log Management | ELK Stack |
| Task Management | Jira |
| Scripting | Bash, Python |
| Package Management | Helm |
| GitOps | Argo CD |

Additional technologies mentioned in the notes: SVN and CVS (version control), VMware, OpenStack and Xen (infrastructure and virtualization), and Java (application development).

---

## 03. Software Development Life Cycle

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

## 04. Project management and company roles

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

## 05. Agile and Scrum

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

## 06. Jira practical exercise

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

## 07. DevOps glossary

| Term | Meaning |
|---|---|
| API | Application Programming Interface |
| Artifact | Output generated during a build process |
| Automation | Performing tasks with minimal manual intervention |
| AWS | Amazon Web Services |
| Backlog | Prioritized list of work items |
| BRD | Business Requirements Document |
| BRE | Build and Release Engineer |
| Bug | Defect that needs investigation or correction |
| Build | Converting source code into a usable artifact |
| CD | Continuous Delivery or Continuous Deployment |
| CI | Continuous Integration |
| CLI | Command Line Interface |
| Container | Isolated environment for running an application |
| Deployment | Making an application available in an environment |
| DevOps | Development and Operations |
| DNS | Domain Name System |
| Epic | Large body of work that can be divided into smaller items |
| GCP | Google Cloud Platform |
| GUI | Graphical User Interface |
| IaC | Infrastructure as Code |
| Infrastructure | Servers, networks, storage and computing resources |
| Monitoring | Tracking application and infrastructure health |
| Pipeline | Automated sequence of software delivery tasks |
| Production | Live environment used by actual users |
| QA | Quality Assurance |
| QE | Quality Engineering / Quality Engineer |
| Repo | Repository |
| Repository | Storage location for source code |
| Rollback | Returning to a previous stable version |
| SCM | Source Code Management |
| Scrum | A framework for iterative product development |
| SDLC | Software Development Life Cycle |
| SSH | Secure Shell |
| Task | Specific piece of work |
| User story | Requirement expressed from a user's perspective |
| VCS | Version Control System |
| VM | Virtual Machine |
| YAML | YAML Ain't Markup Language |

---

## 08. Interview self-introduction

### Structure

Greeting → Education → Experience (if applicable) → Skills → Projects → Strengths → Career objective → Thank you.

**Fresher interview template**

> Good morning. My name is [Name], and I am currently pursuing or have completed [Qualification]. I am learning DevOps with a focus on application delivery, automation, continuous integration, testing and monitoring. I am developing practical skills in [tools actually learned] through [actual project or exercise]. My goal is to build reliable, repeatable software delivery workflows and grow as a DevOps engineer.

**Experienced candidate template**

> I have [actual years] of experience in [actual role]. My work involves [actual responsibilities], including relevant automation, CI/CD, infrastructure management or monitoring activities. In my project, I used [tools actually used] to address [specific problem], resulting in [verified outcome].

Do not claim experience, tools or achievements that you cannot explain or demonstrate.

### Important Self-Introduction Tips

- Keep your introduction between 60 and 120 seconds.
- Speak clearly and confidently.
- Mention only relevant technical skills.
- Explain your actual project experience.
- Do not mention tools you have never used or learned.
- Prepare for follow-up questions.
- Do not provide false experience.
- Practise your introduction regularly.

---

## 09. Interview questions and answers

Expand a question to reveal its answer.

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

<details>
<summary><strong>13. What is the difference between development and operations?</strong></summary>

Development focuses on designing, coding and testing applications.

Operations focuses on deploying, maintaining, monitoring and managing applications and infrastructure.

</details>

<details>
<summary><strong>14. What is a CI/CD pipeline?</strong></summary>

A CI/CD pipeline is an automated workflow that integrates, builds, tests and delivers or deploys application code.

</details>

<details>
<summary><strong>15. What is a rollback?</strong></summary>

Rollback is the process of restoring an application or system to a previous stable version after a problematic change.

</details>

<details>
<summary><strong>16. What are the stages of the DevOps lifecycle?</strong></summary>

- Plan
- Code
- Build
- Test
- Release
- Deploy
- Operate
- Monitor

</details>

<details>
<summary><strong>17. What is Infrastructure as Code?</strong></summary>

Infrastructure as Code (IaC) is the practice of provisioning and managing infrastructure using machine-readable configuration files instead of manually configuring resources.

Example: Terraform.

</details>

<details>
<summary><strong>18. What is Continuous Integration?</strong></summary>

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically building and testing the changes.

</details>

<details>
<summary><strong>19. What is Continuous Delivery?</strong></summary>

Continuous Delivery ensures that application changes are automatically built, tested and prepared for release. Production deployment may require manual approval.

</details>

<details>
<summary><strong>20. What is Continuous Deployment?</strong></summary>

Continuous Deployment automatically deploys changes to production after they pass all required automated checks.

</details>

<details>
<summary><strong>21. What are the commonly used DevOps tools?</strong></summary>

- Linux
- Git
- GitHub
- Maven
- Jenkins
- Docker
- Kubernetes
- Terraform
- Ansible
- AWS
- Prometheus
- Grafana

</details>

<details>
<summary><strong>22. What is the difference between pre-production and production?</strong></summary>

Pre-production is used to validate releases before they reach customers. Production is the live environment serving actual users.

</details>

<details>
<summary><strong>23. What is the difference between DevOps and SRE?</strong></summary>

DevOps focuses on collaboration and improving software delivery. SRE applies engineering practices to service reliability and operations. Their responsibilities often overlap.

</details>

---

## 10. Study plan and learning checklist

### Day 01 study timetable

| Duration | Topic |
|----------|-------|
| 30 Minutes | What is DevOps? |
| 30 Minutes | Why DevOps? |
| 30 Minutes | DevOps Lifecycle and Tools |
| 30 Minutes | Self-Introduction Practice |
| 30 Minutes | Day-to-Day Activities |
| 30 Minutes | Interview Questions and Revision |
| **3 Hours** | **Total Study Time** |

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

---

## 11. Key takeaways and resources

DevOps is a culture and set of practices, not just a collection of tools.
- Automation, quality, continuous testing, and monitoring improve application delivery.
- SDLC provides structure for building and maintaining software.
- CI/CD connects code changes to repeatable build, test, and release processes.
- Effective delivery requires collaboration across business, development, quality, security, and operations teams.

### Further reading

- [AWS — What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)
- [Git documentation](https://git-scm.com/doc)
- [Scrum Guide](https://scrumguides.org/)
- [Atlassian Jira documentation](https://support.atlassian.com/jira-software-cloud/)
- [Mermaid documentation](https://mermaid.js.org/)
- [DevOps Roadmap](https://roadmap.sh/devops)
- [AWS DevOps](https://aws.amazon.com/devops/)
- [GitHub Skills](https://skills.github.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)

### Source and scope

Consolidated from `README (1).md`, `README(2).md` and `0_Devops.md`. The source notes include lecture-derived material and supplementary examples. Workflows, release timings, daily schedules and Jira exercises are illustrative, not universal requirements. The original lecture screenshots and linked resources were not independently reviewed. The unexplained 40% annotation is not interpreted as a Scrum metric.
