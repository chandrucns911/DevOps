# DevOps Day 01 – Fundamentals and Interview Preparation

## Table of Contents

1. What is DevOps?
2. Why DevOps?
3. How to Introduce Yourself?
4. Day-to-Day Activities of a DevOps Engineer
5. Important DevOps Terminology
6. Interview Questions and Answers
7. Study Timetable
8. Day 01 Completion Checklist

---

# 1. What is DevOps?

DevOps is a combination of two words:

- **Dev – Development:** Developing, coding and testing applications.
- **Ops – Operations:** Deploying, managing and monitoring applications.

DevOps is a combination of culture, practices and tools that brings development and operations teams together to deliver software faster, reliably and efficiently through collaboration and automation.

## Objectives of DevOps

- Faster software delivery.
- Continuous integration and continuous delivery.
- Improved collaboration between teams.
- Infrastructure automation.
- Reduced manual intervention.
- Improved application reliability.
- Continuous monitoring and feedback.
- Faster identification and resolution of issues.

## DevOps Lifecycle

```mermaid
flowchart LR
    A[Plan] --> B[Code]
    B --> C[Build]
    C --> D[Test]
    D --> E[Release]
    E --> F[Deploy]
    F --> G[Operate]
    G --> H[Monitor]
    H --> A
```

## DevOps Lifecycle Stages and Tools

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

## Real-Time Example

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

## Interview Answer

> DevOps is a combination of development and operations that focuses on collaboration, automation and continuous improvement. The main objective of DevOps is to reduce software delivery time and deliver high-quality applications faster and more reliably using CI/CD, infrastructure automation and monitoring.

---

# 2. Why DevOps?

Before DevOps, development and operations teams often worked separately.

This could create several challenges:

- Communication gaps.
- Manual deployments.
- Configuration issues.
- Deployment failures.
- Delayed software releases.
- Increased human errors.
- Slow troubleshooting.
- Environment inconsistencies.

DevOps helps overcome these challenges through automation, collaboration and continuous feedback.

## Traditional Approach

```mermaid
flowchart TD
    A[Developer] --> B[Manual Build]
    B --> C[Manual Testing]
    C --> D[Operations Team]
    D --> E[Manual Deployment]
    E --> F[Production]
```

## DevOps Approach

```mermaid
flowchart TD
    A[Developer] --> B[Git Repository]
    B --> C[Automated Build]
    C --> D[Automated Testing]
    D --> E[CI/CD Pipeline]
    E --> F[Automated Deployment]
    F --> G[Production]
    G --> H[Continuous Monitoring]
    H --> A
```

## Traditional Approach vs DevOps

| Traditional Approach | DevOps Approach |
|----------------------|-----------------|
| Separate teams | Collaborative teams |
| Manual builds | Automated builds |
| Manual testing | Automated testing |
| Manual deployment | Automated deployment |
| Slow releases | Faster releases |
| More manual errors | Reduced manual errors |
| Limited feedback | Continuous feedback |
| Slow recovery | Faster recovery |
| Manual infrastructure | Infrastructure as Code |
| Inconsistent environments | Consistent environments |

## Advantages of DevOps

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

## Interview Answer

> DevOps is required to overcome the challenges of traditional software development and deployment processes. It improves collaboration between development and operations teams, automates manual tasks, reduces deployment time, minimizes human errors and improves application reliability. Using DevOps, organizations can deliver software faster and maintain stable production environments.

---

# 3. How to Introduce Yourself?

Self-introduction is one of the most common questions in DevOps interviews.

## Self-Introduction Structure

1. Greeting.
2. Name and educational background.
3. Professional experience, if applicable.
4. Technical skills.
5. DevOps tools.
6. Projects and responsibilities.
7. Strengths.
8. Career objective.
9. Thank you.

## Self-Introduction for a Fresher

Good morning, and thank you for giving me this opportunity to introduce myself.

My name is [Your Name]. I am currently pursuing/have completed my education in [Your Qualification].

I am interested in cloud computing and DevOps. I am currently developing my knowledge of Linux, Git, GitHub, Jenkins, Docker, Kubernetes, Terraform and AWS.

I am also learning about CI/CD pipelines, infrastructure automation, application deployment and monitoring.

I enjoy learning new technologies, solving technical problems and improving my practical skills through hands-on projects.

My career objective is to become a skilled DevOps engineer and contribute to building reliable, scalable and automated software delivery systems.

Thank you.

## Self-Introduction for an Experienced DevOps Engineer

Good morning, and thank you for giving me this opportunity.

My name is [Your Name]. I have [X] years of experience in the IT industry, including [X] years of experience in DevOps.

My primary responsibilities include managing CI/CD pipelines, automating infrastructure, deploying applications and monitoring production environments.

I have hands-on experience with Linux, Git, Jenkins, Docker, Kubernetes, Terraform, Ansible and AWS.

In my current project, I work closely with development, testing and operations teams to automate build and deployment processes, troubleshoot application issues and improve system reliability.

My goal is to continuously improve automation, deployment efficiency and infrastructure reliability.

Thank you.

## Important Self-Introduction Tips

- Keep your introduction between 60 and 120 seconds.
- Speak clearly and confidently.
- Mention only relevant technical skills.
- Explain your actual project experience.
- Do not mention tools you have never used or learned.
- Prepare for follow-up questions.
- Do not provide false experience.
- Practise your introduction regularly.

---

# 4. Day-to-Day Activities of a DevOps Engineer

A DevOps engineer is responsible for automation, infrastructure management, application deployment, troubleshooting and monitoring.

Actual responsibilities depend on the organization, project and experience level.

## Daily Work Schedule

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

## 4.1 Application and Infrastructure Health Checks

- Check server availability.
- Monitor CPU utilization.
- Monitor memory utilization.
- Check disk space.
- Check application availability.
- Review monitoring alerts.
- Check container and pod status.
- Review application logs.

### Tools

- Linux
- Prometheus
- Grafana
- AWS CloudWatch
- Kubernetes

## 4.2 Daily Stand-up Meeting

A daily stand-up meeting usually covers three questions:

1. What did you complete yesterday?
2. What are you planning to do today?
3. Do you have any blockers?

### Example

Yesterday, I resolved a Jenkins pipeline failure.

Today, I am planning to automate the application deployment process.

Currently, I do not have any blockers.

## 4.3 Jira Ticket Management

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

## 4.4 CI/CD Pipeline Management

- Create and maintain CI/CD pipelines.
- Configure automated builds.
- Configure automated testing.
- Troubleshoot pipeline failures.
- Manage build artifacts.
- Automate application deployments.
- Improve pipeline performance.

### Tools

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure DevOps

## 4.5 Infrastructure Management

- Create and manage cloud infrastructure.
- Manage virtual machines.
- Configure networking.
- Manage storage resources.
- Maintain infrastructure security.
- Automate infrastructure provisioning.
- Optimize cloud resource usage.

### Tools

- AWS
- Azure
- Google Cloud Platform
- Terraform
- Ansible

## 4.6 Application Deployment

Deploy applications across different environments.

```mermaid
flowchart LR
    A[Development] --> B[Testing]
    B --> C[Staging]
    C --> D[Production]
```

### Responsibilities

- Build application artifacts.
- Create Docker images.
- Push images to container registries.
- Deploy applications to Kubernetes.
- Verify application health.
- Perform rollbacks when required.
- Follow deployment approval procedures.

### Tools

- Docker
- Kubernetes
- Jenkins
- Helm
- Argo CD

## 4.7 Troubleshooting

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

## 4.8 Automation

DevOps engineers automate repetitive tasks using scripts and automation tools.

### Examples

- Server configuration.
- Application deployment.
- Infrastructure provisioning.
- Log management.
- Backup processes.
- Monitoring configuration.
- CI/CD workflows.

### Tools

- Bash
- Python
- Ansible
- Terraform
- Jenkins

## 4.9 Monitoring and Logging

Monitoring helps identify issues before they significantly affect users.

### Responsibilities

- Monitor application performance.
- Monitor server resources.
- Configure alerts.
- Analyze application logs.
- Investigate incidents.
- Improve system reliability.

### Tools

- Prometheus
- Grafana
- ELK Stack
- AWS CloudWatch

## 4.10 Documentation

- Update Jira tickets.
- Document infrastructure changes.
- Maintain deployment procedures.
- Create troubleshooting guides.
- Document incident resolutions.
- Share knowledge with team members.

## Day-to-Day Responsibilities and Tools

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

## Interview Answer

> As a DevOps engineer, my day starts with checking application health, infrastructure status and monitoring alerts. After that, I attend the daily stand-up meeting and review my assigned Jira tickets.
>
> My major responsibilities include managing CI/CD pipelines, troubleshooting build and deployment failures, managing cloud infrastructure, automating repetitive tasks and deploying applications across different environments.
>
> I also collaborate with development and testing teams, monitor application performance, troubleshoot production issues and maintain technical documentation.

Note: Use this answer only as a reference. Describe your actual responsibilities during interviews.

---

# 5. Important DevOps Terminology

| Term | Full Form / Meaning |
|------|---------------------|
| DevOps | Development and Operations |
| SDLC | Software Development Life Cycle |
| CI | Continuous Integration |
| CD | Continuous Delivery or Continuous Deployment |
| SCM | Source Code Management |
| VCS | Version Control System |
| IaC | Infrastructure as Code |
| VM | Virtual Machine |
| AWS | Amazon Web Services |
| GCP | Google Cloud Platform |
| YAML | YAML Ain't Markup Language |
| API | Application Programming Interface |
| CLI | Command Line Interface |
| GUI | Graphical User Interface |
| DNS | Domain Name System |
| SSH | Secure Shell |
| Build | Converting source code into a usable artifact |
| Artifact | Output generated during a build process |
| Deployment | Making an application available in an environment |
| Automation | Performing tasks with minimal manual intervention |
| Infrastructure | Servers, networks, storage and computing resources |
| Production | Live environment used by actual users |
| Rollback | Returning to a previous stable version |
| Monitoring | Tracking application and infrastructure health |
| Container | Isolated environment for running an application |
| Pipeline | Automated sequence of software delivery tasks |
| Repository | Storage location for source code |

---

# 6. Interview Questions and Answers

<details>
<summary><strong>1. What is DevOps?</strong></summary>

DevOps is a combination of culture, practices and tools that integrates development and operations teams to automate and improve software delivery.

</details>

<details>
<summary><strong>2. Why do we need DevOps?</strong></summary>

DevOps improves collaboration, automates repetitive tasks, accelerates software releases and improves application reliability.

</details>

<details>
<summary><strong>3. Is DevOps a tool or a methodology?</strong></summary>

DevOps is a culture and a set of practices supported by various tools. It is not a single tool.

</details>

<details>
<summary><strong>4. What is CI/CD?</strong></summary>

CI stands for Continuous Integration.

CD stands for Continuous Delivery or Continuous Deployment.

CI/CD helps automate code integration, building, testing and software delivery.

</details>

<details>
<summary><strong>5. What is the difference between development and operations?</strong></summary>

Development focuses on designing, coding and testing applications.

Operations focuses on deploying, maintaining, monitoring and managing applications and infrastructure.

</details>

<details>
<summary><strong>6. What is the role of a DevOps engineer?</strong></summary>

A DevOps engineer automates software delivery, manages infrastructure, maintains CI/CD pipelines, monitors applications and troubleshoots issues.

</details>

<details>
<summary><strong>7. What is a CI/CD pipeline?</strong></summary>

A CI/CD pipeline is an automated workflow that integrates, builds, tests and delivers or deploys application code.

</details>

<details>
<summary><strong>8. What is a rollback?</strong></summary>

Rollback is the process of restoring an application or system to a previous stable version after a problematic change.

</details>

<details>
<summary><strong>9. What are the stages of the DevOps lifecycle?</strong></summary>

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
<summary><strong>10. What is Infrastructure as Code?</strong></summary>

Infrastructure as Code (IaC) is the practice of provisioning and managing infrastructure using machine-readable configuration files instead of manually configuring resources.

Example: Terraform.

</details>

<details>
<summary><strong>11. What is Continuous Integration?</strong></summary>

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically building and testing the changes.

</details>

<details>
<summary><strong>12. What is Continuous Delivery?</strong></summary>

Continuous Delivery ensures that application changes are automatically built, tested and prepared for release. Production deployment may require manual approval.

</details>

<details>
<summary><strong>13. What is Continuous Deployment?</strong></summary>

Continuous Deployment automatically deploys changes to production after they pass all required automated checks.

</details>

<details>
<summary><strong>14. What are your day-to-day activities as a DevOps engineer?</strong></summary>

Typical responsibilities include:

- Application health checks.
- Daily stand-up meetings.
- Jira ticket management.
- CI/CD pipeline management.
- Infrastructure automation.
- Application deployment.
- Monitoring and troubleshooting.
- Documentation.

</details>

<details>
<summary><strong>15. What are the commonly used DevOps tools?</strong></summary>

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

---

# 7. Day 01 Study Timetable

| Duration | Topic |
|----------|-------|
| 30 Minutes | What is DevOps? |
| 30 Minutes | Why DevOps? |
| 30 Minutes | DevOps Lifecycle and Tools |
| 30 Minutes | Self-Introduction Practice |
| 30 Minutes | Day-to-Day Activities |
| 30 Minutes | Interview Questions and Revision |
| **3 Hours** | **Total Study Time** |

---

# 8. Day 01 Completion Checklist

- [ ] Understand what DevOps is.
- [ ] Understand why DevOps is required.
- [ ] Understand the DevOps lifecycle.
- [ ] Understand traditional vs DevOps approaches.
- [ ] Learn the advantages of DevOps.
- [ ] Understand basic CI/CD concepts.
- [ ] Learn commonly used DevOps tools.
- [ ] Prepare a self-introduction.
- [ ] Practise self-introduction.
- [ ] Understand day-to-day activities.
- [ ] Learn important DevOps terminology.
- [ ] Practise interview questions.
- [ ] Revise all Day 01 topics.

---

## Learning Resources

- [DevOps Roadmap](https://roadmap.sh/devops)
- [AWS DevOps](https://aws.amazon.com/devops/)
- [GitHub Skills](https://skills.github.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)

---

## Day 01 Learning Outcome

After completing Day 01, you should be able to:

- Explain what DevOps is.
- Explain why organizations use DevOps.
- Describe the DevOps lifecycle.
- Understand the purpose of commonly used DevOps tools.
- Introduce yourself confidently.
- Explain the responsibilities of a DevOps engineer.
- Answer basic DevOps interview questions.

---