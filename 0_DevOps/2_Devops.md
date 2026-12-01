# DevOps Fundamentals — Learning Notes

A beginner-friendly guide to DevOps, the Software Development Life Cycle (SDLC), and project management in software engineering.

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Topic](https://img.shields.io/badge/Topic-DevOps-0969da) ![Format](https://img.shields.io/badge/Format-Learning%20Notes-green)

## Table of Contents

- [Day 01 — DevOps Fundamentals](#day-01--devops-fundamentals)
- [Day 02 — Software Development Life Cycle](#day-02--software-development-life-cycle)
- [Module 03 — Project Management](#module-03--project-management)
- [Interview Preparation](#interview-preparation)
- [Key Takeaways](#key-takeaways)

---

## Day 01 — DevOps Fundamentals

### 1. What is DevOps?

DevOps combines **Development (Dev)** and **Operations (Ops)**. It is a culture and set of practices focused on improving application delivery through collaboration, automation, quality assurance, continuous testing, and continuous monitoring.

The objective is to deliver software changes faster and more reliably to customers.

| Principle | Purpose |
| --- | --- |
| Automation | Reduce repetitive manual work and deployment errors. |
| Quality | Improve the reliability of software releases. |
| Continuous testing | Identify defects throughout development and delivery. |
| Continuous monitoring | Observe application health and identify operational issues. |
| Collaboration | Improve coordination between development and operations teams. |

### 2. Why DevOps?

In a traditional delivery model, developers, system administrators, server administrators, and build and release engineers may work separately. Code is stored in a central repository, built, deployed to a server, tested, and eventually released to production. Manual handoffs can introduce delays and inconsistencies.

```mermaid
flowchart TD
    A[Developers] --> B[Central source code repository]
    B --> C[Manual build and deployment]
    C --> D[Test environment]
    D --> E[Pre-production]
    E --> F[Production]
    F --> G[Customers]
```

DevOps improves this process by automating repeatable steps and encouraging shared responsibility for delivery.

| Traditional delivery | DevOps-oriented delivery |
| --- | --- |
| Manual builds and deployments | Automated pipelines |
| Separate team handoffs | Cross-functional collaboration |
| Testing often concentrated near release | Continuous testing |
| Slower feedback | Earlier and continuous feedback |
| Manual operational checks | Continuous monitoring and alerts |

**Illustrative example from the lecture:** An e-commerce website might take 10 days to move from version 1 to version 2 using a manual process. With improved automation, the same type of release might take hours or one to two days. These figures are examples, not guaranteed performance improvements.

### 3. CI/CD

CI/CD is an important practice within DevOps, rather than a synonym for DevOps itself.

- **Continuous Integration (CI):** Frequently integrate code changes into a shared repository and automatically build and test them.
- **Continuous Delivery (CD):** Keep validated changes ready for production release, potentially with manual approval.
- **Continuous Deployment (CD):** Automatically release validated changes to production when required checks pass.

```mermaid
flowchart LR
    A[Code] --> B[Git repository]
    B --> C[Build]
    C --> D[Automated tests]
    D --> E[Deploy]
    E --> F[Monitor]
    F -->|Feedback| A
```

### 4. DevOps engineer — day-to-day activities

The lecture introduces this interview topic. The following is a supplementary example of typical responsibilities; actual duties vary by organization.

- Review pipeline failures and investigate build or deployment issues.
- Maintain CI/CD workflows and automate repetitive tasks.
- Manage development, testing, staging, and production environments.
- Collaborate with developers, QA engineers, and operations teams.
- Monitor application health, logs, and infrastructure alerts.
- Track work in Jira and document changes or incidents.

### 5. Tools and skills

| Tool or skill | Purpose |
| --- | --- |
| Git | Version control and source code management. |
| SVN / CVS | Older version control systems mentioned in the lecture. |
| Docker | Package applications and dependencies into containers. |
| Kubernetes | Orchestrate containerized applications. |
| Python / Java | Programming languages relevant to software development and automation. |
| VMware / OpenStack / Xen | Virtualization or infrastructure technologies. |
| Jira | Project management and issue tracking. |

These tools serve different purposes. Learning a tool alone does not establish a DevOps culture.

---

## Day 02 — Software Development Life Cycle

### 1. What is SDLC?

The **Software Development Life Cycle (SDLC)** is a structured approach to planning, defining, designing, developing, testing, deploying, and maintaining high-quality software.

```mermaid
flowchart TD
    A[Planning] --> B[Defining requirements]
    B --> C[Designing]
    C --> D[Building]
    D --> E[Testing]
    E --> F[Deployment]
    F --> G[Maintenance and feedback]
    G --> A
```

### 2. SDLC phases — e-commerce example

Consider a fictional online store, `example.com`, selling products for men, women, and children.

| Phase | Description | Example |
| --- | --- | --- |
| Planning | Identify business goals and scope. | Decide which product categories to launch. |
| Defining | Gather and document requirements. | Specify search, cart, checkout, and payment requirements. |
| Designing | Prepare the technical and interface designs. | Design the storefront, APIs, and database. |
| Building | Implement the application. | Developers write code and commit changes to Git. |
| Testing | Validate functionality and quality. | Test product search, checkout, and payment flows. |
| Deployment | Release the validated application. | Publish the website to production. |
| Maintenance | Monitor and improve the released application. | Fix defects and improve performance. |

### 3. Design documents

| Document | Meaning | Focus |
| --- | --- | --- |
| HLD | High-Level Design | Overall architecture, components, and interactions. |
| LLD | Low-Level Design | Detailed implementation of individual components. |

### 4. Building, testing, and deployment

```mermaid
flowchart TD
    A[Developer writes code] --> B[Git source code repository]
    B --> C[Build application]
    C --> D[Deploy to test server]
    D --> E[QA / QE validation]
    E --> F{Checks passed?}
    F -->|No| A
    F -->|Yes| G[Production deployment]
    G --> H[Customers]
```

DevOps supports these stages through automated builds, testing, environment management, deployment, and monitoring.

### 5. Application environments

| Environment | Purpose |
| --- | --- |
| Development | Develop and validate code changes. |
| Testing / QA | Verify functionality and quality. |
| Pre-production / staging | Validate releases in a production-like environment. |
| Production | Serve real customers. |

---

## Module 03 — Project Management

### 1. Roles and responsibilities in a software company

| Role | Responsibility |
| --- | --- |
| Business Analyst (BA) | Gather and document customer and business requirements. |
| Product Manager (PM) | Define product vision, goals, and priorities. |
| Product Owner (PO) | Manage the product backlog and translate goals into actionable work. |
| UI/UX Designer | Design user interfaces and user experiences. |
| Software Architect | Define technical architecture and system design. |
| Developer | Implement application features, interfaces, and APIs. |
| Database Administrator (DBA) | Manage database availability, performance, and administration. |
| Security Engineer | Help protect the application and infrastructure. |
| QA / QE Engineer | Validate software quality and performance. |
| DevOps Engineer | Build delivery pipelines and manage environments and automation. |
| Release Manager | Coordinate and plan releases where this role exists. |
| Site Reliability Engineer (SRE) | Improve service reliability, availability, and performance. |
| Technical Writer | Prepare documentation for users and technical teams. |

### 2. How teams collaborate

```mermaid
flowchart TD
    A[Customer requirements] --> B[Business Analyst]
    B --> C[Product Manager]
    C --> D[Product Owner]
    D --> E[Software Architect]
    E --> F[Cross-functional engineering team]
    F --> G[Developers]
    F --> H[QA / QE]
    F --> I[DevOps]
    G --> J[Software release]
    H --> J
    I --> J
    J --> K[Customer feedback]
    K --> A
```

This is a simplified representation of the lecture's workflow. Real teams often collaborate in parallel rather than following a strict hierarchy.

### 3. Project management with Jira

Jira helps teams organize work, track progress, and coordinate delivery. The lecture introduces installation/setup, project creation, and task management.

A supplementary practice exercise:

1. Open an authorized Jira workspace or learning environment.
2. Create a project named `E-commerce Application`.
3. Create an epic for the checkout feature.
4. Add a story for customers to complete checkout.
5. Create tasks for implementation, testing, and CI/CD setup.
6. Assign tasks and update their status as work progresses.

| Work item | Example |
| --- | --- |
| Epic | Checkout system |
| Story | As a customer, I want to complete checkout. |
| Task | Configure the build pipeline. |
| Bug | Checkout fails when the cart is empty. |

Example workflow: **To Do → In Progress → Review → Done**. Jira workflows can be customized.

### 4. Common terminology

| Term | Meaning |
| --- | --- |
| BRD | Business Requirements Document |
| BRE | Build and Release Engineer |
| QA | Quality Assurance |
| QE | Quality Engineering / Quality Engineer |
| Repo | Repository |
| Backlog | Prioritized list of work items |
| Scrum | A framework for iterative product development |

---

## Interview Preparation

### Q1. What is DevOps?

DevOps is a culture and set of practices that improve application delivery by bringing development and operations together through automation, continuous testing, quality assurance, and monitoring.

### Q2. Why do organizations use DevOps?

To reduce manual work, improve collaboration, shorten feedback cycles, and deliver software changes more reliably.

### Q3. What is CI/CD?

CI automatically integrates, builds, and tests code changes. Continuous Delivery keeps software ready for release, while Continuous Deployment automatically releases changes that pass the required checks.

### Q4. What is SDLC?

SDLC is a structured process for developing and maintaining software, from planning and requirements through design, implementation, testing, deployment, and maintenance.

### Q5. What are the daily responsibilities of a DevOps engineer?

Typical responsibilities include maintaining pipelines, automating deployments, managing environments, monitoring applications, troubleshooting failures, and collaborating with engineering teams.

### Q6. How do you introduce yourself as a beginner?

> Hello, my name is [Your Name]. I am currently learning DevOps fundamentals, including the software development life cycle, version control, CI/CD, automation, and monitoring. I am building my understanding of how development and operations teams collaborate to deliver reliable software. My goal is to develop practical skills through hands-on projects and continuous learning.

Adapt this introduction to your actual education, projects, and experience. Do not claim tools or professional experience you have not acquired.

### Q7. What is the difference between pre-production and production?

Pre-production is used to validate releases before they reach customers. Production is the live environment serving actual users.

### Q8. What is the difference between DevOps and SRE?

DevOps focuses on collaboration and improving software delivery. SRE applies engineering practices to service reliability and operations. Their responsibilities often overlap.

---

## Key Takeaways

- DevOps is a culture and set of practices, not just a collection of tools.
- Automation, quality, continuous testing, and monitoring improve application delivery.
- SDLC provides structure for building and maintaining software.
- CI/CD connects code changes to repeatable build, test, and release processes.
- Effective delivery requires collaboration across business, development, quality, security, and operations teams.

## Learning Checklist

- [ ] Explain what DevOps is and why it is needed.
- [ ] Describe traditional delivery and automated delivery.
- [ ] Explain CI, Continuous Delivery, and Continuous Deployment.
- [ ] Identify the phases of SDLC.
- [ ] Understand development, testing, staging, and production environments.
- [ ] Identify software company roles and responsibilities.
- [ ] Practice creating and tracking work items in Jira.
- [ ] Prepare an accurate beginner-level self-introduction.

---

## Source and scope

Based on the supplied Day 01, Day 02, and project-management lecture screenshots. Repeated screenshots have been consolidated. Workflow diagrams are reconstructed for clarity. Definitions, interview answers, typical daily activities, and the Jira exercise include supplementary beginner-level explanations where the screenshots only list a topic. Release timings are illustrative. The project-management material is labeled Module 03 because the screenshots do not establish a day number.
