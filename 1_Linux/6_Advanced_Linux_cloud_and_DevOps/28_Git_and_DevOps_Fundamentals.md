# Module 28 — Git and DevOps Fundamentals

> **Level 7: Advanced Linux, Cloud and DevOps** | Intermediate | Theory, demonstrations and practical labs

![Git](https://img.shields.io/badge/Git-Version%20Control-F05032) ![DevOps](https://img.shields.io/badge/DevOps-CI%2FCD-2563eb) ![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)

## Overview

DevOps combines development and operations practices to deliver reliable software through collaboration, automation, feedback and continuous improvement. This module follows a change from a developer's workstation through version control, automated validation, infrastructure provisioning and deployment.

```mermaid
flowchart LR
 A[Developer] --> B[Git repository]
 B --> C[CI: build and test]
 C --> D[Versioned artifact]
 D --> E[CD: deploy]
 F[Terraform] --> G[Infrastructure]
 G --> E
 E --> H[Kubernetes]
 H --> I[Monitoring and feedback]
 I --> A
```

## Learning objectives

- Manage Git repositories, commits, branches and integration workflows.
- Collaborate using GitHub pull requests and repository controls.
- Explain and implement CI/CD with Jenkins and GitHub Actions.
- Provision reproducible infrastructure using Terraform.
- Deploy and operate a basic Kubernetes workload with verification and rollback.

## Prerequisites and lab environment

Linux shell, basic networking, YAML, containers (Module 27), a GitHub account if permitted, and a disposable Linux VM or local development environment. Git, Terraform, kubectl and a local Kubernetes cluster are used in separate labs. Jenkins is optional for its demonstration. Use official installation guides for platform-specific tooling. No paid cloud account is required. Keep credentials out of repositories and avoid running exercises against production systems.

## Table of contents

- [1. Git installation and configuration](#1-git-installation-and-configuration)
- [2. Repositories](#2-repositories)
- [3. Commits and branches](#3-commits-and-branches)
- [4. Merging and rebasing](#4-merging-and-rebasing)
- [5. GitHub fundamentals](#5-github-fundamentals)
- [6. CI/CD concepts](#6-cicd-concepts)
- [7. Jenkins fundamentals](#7-jenkins-fundamentals)
- [8. GitHub Actions](#8-github-actions)
- [9. Infrastructure as Code](#9-infrastructure-as-code)
- [10. Terraform fundamentals](#10-terraform-fundamentals)
- [11. Automated deployment](#11-automated-deployment)
- [12. Kubernetes fundamentals](#12-kubernetes-fundamentals)
- [Practical labs](#practical-labs)
- [Capstone project](#capstone-project)
- [Troubleshooting](#troubleshooting)
- [Interview preparation](#interview-preparation)
- [Presentation plan](#presentation-plan)
- [Revision checklist](#revision-checklist)
- [Official references](#official-references)

---

## 1. Git installation and configuration

Git is a distributed version control system: each ordinary clone contains repository history, allowing local commits and branching without a server. GitHub is a hosting and collaboration platform, not Git itself.

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install git
git --version
git config --global user.name "Lab Developer"
git config --global user.email "developer@example.invalid"
git config --global init.defaultBranch main
git config --list --show-origin
```

Use your own approved commit identity for real projects. The email is commit metadata, not authentication. Git configuration has system, global and repository-local scopes; more specific settings generally override broader ones. Use `git config --local` inside a repository for project-specific identity. For GitHub authentication, use an approved credential manager or SSH setup; never place tokens in remote URLs or scripts.

**DevOps relevance:** consistent identity and configuration improve traceability and auditability.

---

## 2. Repositories

A repository contains tracked files, history, references and configuration. A working tree holds editable files; the index (staging area) records the next proposed snapshot; the object database stores Git objects. A remote is a named reference to another repository location.

```mermaid
flowchart LR
 W[Working tree] -->|git add| S[Index]
 S -->|git commit| R[Local repository]
 R -->|git push| O[Remote repository]
 O -->|git fetch| R
```

```bash
mkdir devops-lab
cd devops-lab
git init -b main
printf '# DevOps Lab\n' > README.md
git status
git add README.md
git diff --cached
git commit -m "Initialize lab repository"
git log --oneline
```

`git clone URL` copies an existing repository. `git fetch` updates remote-tracking references without integrating changes into the current branch. `git pull` fetches and integrates according to configuration; `git pull --ff-only` refuses divergent history. `git push` publishes commits subject to server permissions.

A `.gitignore` excludes matching untracked files, not files already tracked. Ignore local secrets, generated artifacts and caches. Never treat `.gitignore` as a security boundary.

---

## 3. Commits and branches

A commit represents a snapshot with parent references, author/committer metadata and a message. A branch is a movable reference to a commit; HEAD normally identifies the current branch. Tags usually mark releases. Commit identifiers are content-derived hashes.

```bash
git switch -c feature/docs
printf '\nVersion control practice.\n' >> README.md
git diff
git add README.md
git commit -m "Document version control practice"
git switch main
git log --graph --oneline --all
```

| Command | Purpose |
|---|---|
| `git status` | Inspect staged and unstaged changes |
| `git diff` | Compare working tree with index |
| `git diff --cached` | Review staged changes |
| `git show HEAD` | Inspect latest commit |
| `git branch -v` | List local branches |
| `git revert COMMIT` | Create a new commit reversing a prior change |

Keep commits focused, meaningful and independently reviewable. Prefer short-lived feature branches and protect shared release branches. Revert is usually safer than rewriting published history.

---

## 4. Merging and rebasing

Merge integrates histories, preserving existing commit identities. A fast-forward moves a branch pointer when no divergence exists; a non-fast-forward merge can create a commit with multiple parents. Rebase replays commits on a new base, normally creating new commit identifiers.

```text
Before:   A---B---C  main
               \
                D---E  feature
Merge:    A---B---C---M  main
               \     /
                D---E
Rebase:   A---B---C---D'---E'  feature
```

```bash
git switch main
git merge --ff-only feature/docs
# Separate rebase exercise on a new local branch:
git switch -c feature/rebase
printf 'lab\n' > notes.txt
git add notes.txt && git commit -m "Add notes"
git switch main
printf 'main update\n' > changelog.txt
git add changelog.txt && git commit -m "Add changelog"
git switch feature/rebase
git rebase main
```

When a conflict occurs, inspect `git status`, edit conflict markers, stage the resolved files and run `git merge --continue` or `git rebase --continue` as appropriate. Use `git merge --abort` or `git rebase --abort` to abandon an in-progress operation. Avoid rebasing shared branches without coordination.

| Merge | Rebase |
|---|---|
| Preserves original history | Rewrites replayed commits |
| May create merge commit | Produces linear history |
| Suitable for shared integration | Useful for private feature branches |

---

## 5. GitHub fundamentals

GitHub hosts repositories and supports pull requests, issues, releases, Actions and access controls. A pull request proposes changes for review before integration. Forks are independent repository copies hosted under another owner.

```mermaid
flowchart LR
 A[Feature branch] --> B[Push]
 B --> C[Pull request]
 C --> D[Automated checks]
 C --> E[Peer review]
 D --> F[Merge]
 E --> F
```

Create an empty private practice repository through GitHub, then replace OWNER and REPO in these commands with your approved repository details:

```bash
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
git push -u origin feature/rebase
```

Open a pull request targeting main, review the diff and checks, and merge when approved. Repository rulesets or branch protection can require reviews and successful status checks, restrict direct pushes and prevent unwanted history rewriting. Availability varies by plan and repository visibility. Use least-privilege collaborator roles, MFA and secret scanning where available.

---

## 6. CI/CD concepts

Continuous integration (CI) validates frequent changes using automated builds, tests and checks. Continuous delivery keeps changes deployable and may require approval for production. Continuous deployment automatically releases changes that pass required gates.

```mermaid
flowchart LR
 A[Commit] --> B[Build]
 B --> C[Test]
 C --> D[Scan]
 D --> E[Publish artifact]
 E --> F[Staging]
 F --> G[Approval or policy]
 G --> H[Production]
 H --> I[Observe]
 I --> J[Rollback or fix forward]
```

| Stage | Evidence |
|---|---|
| Build | Reproducible artifact |
| Test | Unit and integration results |
| Security | Dependency and image scan results |
| Release | Version and provenance |
| Deploy | Health checks and rollout status |

Build once and promote the same immutable artifact through environments. Keep pipeline definitions in version control. Use isolated runners, narrowly scoped credentials, explicit gates and observable deployments. Measure change lead time, deployment frequency, failed changes and recovery time alongside reliability outcomes.

---

## 7. Jenkins fundamentals

Jenkins is an automation server. A controller coordinates jobs and agents execute tasks. Pipelines define stages as code in a Jenkinsfile. Declarative Pipeline offers a structured syntax; Scripted Pipeline offers more Groovy flexibility.

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Validate') {
            steps { sh 'test -s README.md' }
        }
        stage('Build') {
            steps { sh 'mkdir -p dist && cp README.md dist/' }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'dist/*', fingerprint: true }
        }
    }
}
```

Save as `Jenkinsfile`. Configure a Pipeline from SCM using a trusted practice repository and a Linux agent. The example assumes the Pipeline and Git plugins are installed. Inspect console output and archived artifacts. For real applications, replace the file check with meaningful tests and the copy step with a build.

Use Jenkins credentials bindings rather than embedded secrets, keep plugins updated, restrict administrative access and isolate untrusted builds from privileged agents. Do not expose a practice controller publicly.

---

## 8. GitHub Actions

GitHub Actions runs event-driven workflows defined in `.github/workflows/`. A workflow contains jobs, jobs run on runners, and steps execute commands or reusable actions. Jobs can depend on others through `needs`.

Save as `.github/workflows/ci.yml`:

```yaml
name: Documentation CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate documentation
        run: test -s README.md
      - name: Build artifact
        run: mkdir -p dist && cp README.md dist/
      - uses: actions/upload-artifact@v4
        with:
          name: documentation
          path: dist/
```

Commit and push the workflow, then inspect the Actions tab. This example uses illustrative major-version action tags; verify supported versions and pin reviewed full commit SHAs for stronger supply-chain integrity. Hosted runner images change over time. Avoid exposing secrets to untrusted pull requests; use minimal token permissions and environment approvals for deployments.

| Jenkins | GitHub Actions |
|---|---|
| Self-managed controller is common | Managed orchestration integrated with GitHub |
| Jenkinsfile (Groovy) | YAML workflows |
| Extensive plugin ecosystem | Reusable actions and workflows |
| Flexible agent management | Hosted or self-hosted runners |

---

## 9. Infrastructure as Code

Infrastructure as Code (IaC) defines infrastructure in version-controlled files rather than relying on manual configuration. Declarative tools describe desired state; imperative approaches specify operations. Idempotence means repeating an operation should converge on the same intended state where supported.

```mermaid
flowchart LR
 A[Infrastructure code] --> B[Review]
 B --> C[Plan changes]
 C --> D[Approved apply]
 D --> E[Infrastructure]
 E --> F[Drift detection]
 F --> B
```

| Tool | Typical role |
|---|---|
| Terraform | Provision and manage infrastructure resources |
| Ansible | Configure systems and automate tasks |
| CloudFormation | AWS-native infrastructure provisioning |
| Kubernetes manifests | Declare desired cluster workloads |

IaC enables reproducibility, review, auditability and disaster recovery. It does not eliminate drift or guarantee safe changes. Separate environments, review plans, protect state, use least-privilege identities and avoid manual changes that conflict with managed configuration.

---

## 10. Terraform fundamentals

Terraform uses HCL configuration, providers, resources, variables, outputs and state. Providers communicate with target systems. State maps resource addresses to managed objects and can contain sensitive information. A plan previews proposed changes but does not guarantee apply success.

Create a separate directory and save `main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
variable "environment" {
  type    = string
  default = "lab"
}
resource "local_file" "example" {
  filename = "${path.module}/environment.txt"
  content  = "Environment: ${var.environment}\n"
}
output "filename" {
  value = local_file.example.filename
}
```

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=lab.tfplan
terraform apply lab.tfplan
terraform output
cat environment.txt
terraform plan
# Cleanup: review the destruction plan before confirming
terraform destroy
```

This lab manages only a local file and needs internet access to install the provider. `init` prepares providers and backend; `plan` compares configuration and state with observed resources; `apply` performs changes. Commit `.terraform.lock.hcl` but exclude `.terraform/`, state files and saved plans. For teams, use a secured remote backend with appropriate locking support, encryption and access controls. Never publish state or plan files. Review destroy operations carefully.

---

## 11. Automated deployment

Automated deployment moves a tested artifact into a target environment through repeatable steps. Release and deployment are distinct: feature flags can separate code installation from feature exposure.

| Strategy | Trade-off |
|---|---|
| Recreate | Simple, may cause downtime |
| Rolling | Gradual replacement, needs compatibility |
| Blue-green | Fast traffic switch, extra capacity |
| Canary | Limited initial exposure, needs metrics and routing |

```mermaid
flowchart TD
 A[Approved artifact] --> B[Deploy to staging]
 B --> C{Health checks pass?}
 C -->|No| D[Stop and investigate]
 C -->|Yes| E[Promote to production]
 E --> F{Service healthy?}
 F -->|Yes| G[Record release]
 F -->|No| H[Rollback or fix forward]
```

Use immutable artifact digests, environment-specific configuration, short-lived credentials and deployment concurrency controls. A rollback must consider database schema compatibility, external side effects and data recovery; reverting an image alone may not restore the whole system.

The next section demonstrates a local rolling update and rollback. Production deployment should use a dedicated, authorized identity and reviewed environment gates rather than a developer's unrestricted kubeconfig.

---

## 12. Kubernetes fundamentals

Kubernetes orchestrates containerized workloads using declarative API objects and reconciliation loops. The control plane includes the API server, etcd, scheduler and controllers. Worker nodes run kubelet and a container runtime; networking components implement service and pod connectivity.

```mermaid
flowchart TD
 U[kubectl or CI] --> A[API server]
 A <--> E[etcd]
 S[Scheduler] <--> A
 C[Controllers] <--> A
 A <--> K[Kubelet on worker]
 K --> R[Container runtime]
 R --> P[Pods]
 V[Service] --> P
```

| Object | Role |
|---|---|
| Pod | Smallest deployable workload unit |
| Deployment | Manages replicated stateless pods and updates |
| Service | Stable access to selected pods |
| ConfigMap | Non-confidential configuration |
| Secret | Sensitive data object; requires appropriate protection |
| Namespace | Logical grouping and policy scope |
| StatefulSet | Stable identities for stateful workloads |
| PersistentVolumeClaim | Requests persistent storage |

Use a disposable local cluster (for example, kind or minikube) and verify `kubectl config current-context` before applying changes. Save as `k8s.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.28-alpine
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 200m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl create namespace devops-lab
kubectl -n devops-lab apply -f k8s.yaml
kubectl -n devops-lab rollout status deployment/web --timeout=120s
kubectl -n devops-lab get pods,svc
kubectl -n devops-lab port-forward svc/web 8080:80
```

In another terminal, run `curl http://localhost:8080`. Stop port forwarding with Ctrl+C. Practice a rollout and rollback:

```bash
kubectl -n devops-lab rollout restart deployment/web
kubectl -n devops-lab rollout status deployment/web --timeout=120s
kubectl -n devops-lab rollout history deployment/web
kubectl -n devops-lab rollout undo deployment/web
kubectl -n devops-lab rollout status deployment/web --timeout=120s
kubectl -n devops-lab delete -f k8s.yaml
kubectl delete namespace devops-lab
```

The restart creates a new pod template revision; undo restores the previous template. For a real release, update the manifest with a tested image digest. The example image tag is illustrative and not verified live. Kubernetes Secrets are not inherently encrypted merely because values are base64-encoded. Apply RBAC, network policies (with a supporting network plugin), pod security controls and appropriate encryption. The sample is a local learning workload, not a hardened production manifest.

---

## Practical labs

| Lab | Task | Success criteria |
|---|---|---|
| 1 | Configure Git and initialize a repository | Identity and initial commit visible |
| 2 | Create feature branch and commit changes | Graph shows both references |
| 3 | Merge and rebase local branches | History explains integration strategy |
| 4 | Open a GitHub pull request | Diff reviewed and checks visible |
| 5 | Run Jenkins pipeline | Validation succeeds and artifact archived |
| 6 | Run GitHub Actions | Workflow passes; artifact downloadable |
| 7 | Provision local file with Terraform | Second plan reports no changes |
| 8 | Deploy Kubernetes service | Two ready replicas and HTTP response |
| 9 | Perform rollout and rollback | Rollout history and healthy workload verified |

For each lab record commands, expected results, actual results and a short explanation. Clean up resources after practice. Do not include credentials or private configuration in screenshots.

## Capstone project

**Project: Version-controlled delivery of a containerized web service.**

Create a repository containing a README, a CI workflow, a Jenkinsfile, a local Terraform exercise and Kubernetes manifests. Use a prebuilt public web image for the local deployment; optionally extend CI to build and test your own application image using Module 27 knowledge.

```text
devops-capstone/
├── README.md
├── .gitignore
├── .github/workflows/ci.yml
├── Jenkinsfile
├── infra/main.tf
└── k8s/web.yaml
```

Demonstrate a feature branch, pull request, successful CI run, reviewed Terraform plan, local Kubernetes deployment, service verification and rollback. The basic project deliberately separates CI from local deployment; for an extension, implement a gated deployment job using a dedicated authorized lab runner with access to the disposable cluster. Do not expose the cluster to the internet simply to connect a hosted runner.

| Assessment criterion | Points |
|---|---:|
| Git workflow and documentation | 20 |
| CI validation and artifact evidence | 20 |
| Terraform configuration and plan | 20 |
| Kubernetes deployment and rollback | 25 |
| Security, cleanup and explanation | 15 |
| **Total** | **100** |

## Troubleshooting

| Symptom | Diagnostic | Resolution |
|---|---|---|
| Git commit identity missing | `git config --list --show-origin` | Set approved name and email |
| Push rejected | `git fetch`, `git status` | Integrate remote changes; check permissions |
| Merge conflict | `git status` | Resolve and stage files, then continue |
| Jenkins job queued | Agent status and labels | Ensure matching agent is online |
| Actions job fails | Job logs | Fix failing command or workflow permissions |
| Terraform provider error | `terraform init` output | Check connectivity and provider constraints |
| Terraform state locked | Backend status | Wait for active operation; coordinate recovery |
| Pod pending | `kubectl describe pod` | Inspect scheduling and resource constraints |
| ImagePullBackOff | Pod events | Check image reference and registry access |
| CrashLoopBackOff | `kubectl logs POD --previous` | Investigate application startup failure |
| Service unreachable | `kubectl get endpointslices` | Verify selectors, ports and readiness |
| Rollout stalled | `kubectl rollout status deployment/web` | Inspect events and readiness; recover safely |

Run Kubernetes diagnostics in the correct namespace and context. Never blindly force-push, force-unlock Terraform state or delete resources as a troubleshooting shortcut.

## Interview preparation

| Question | Answer |
|---|---|
| Git versus GitHub? | Git is version control; GitHub hosts repositories and collaboration tools. |
| What is the index? | The staging area defining the next commit snapshot. |
| Fetch versus pull? | Fetch updates remote-tracking references; pull also integrates changes. |
| What is HEAD? | A reference to the current checkout, usually through a branch. |
| Merge versus rebase? | Merge integrates histories; rebase replays commits on another base. |
| Why avoid rebasing shared history? | Replayed commits receive new identifiers, disrupting collaborators. |
| Revert versus reset? | Revert adds an inverse commit; reset moves a reference or changes index/working tree depending on mode. |
| What is a pull request? | A proposal to review and integrate changes. |
| CI versus CD? | CI validates changes; CD automates release readiness or deployment. |
| Delivery versus deployment? | Delivery may require approval; continuous deployment releases automatically. |
| Jenkins controller versus agent? | Controller coordinates; agents execute work. |
| GitHub Actions job versus step? | A job runs on a runner and contains ordered steps. |
| Why build once? | Promoting the same artifact reduces environment-specific build differences. |
| What is IaC? | Managing infrastructure through versioned definitions. |
| Why does Terraform need state? | To map configuration addresses to managed objects and track relevant attributes. |
| Plan versus apply? | Plan previews changes; apply executes them. |
| What is infrastructure drift? | A difference between desired and actual infrastructure. |
| Pod versus Deployment? | Pod runs containers; Deployment manages replicas and updates. |
| What does a Service do? | Provides stable network access to selected workloads. |
| Readiness versus liveness? | Readiness controls traffic eligibility; liveness can trigger container restart. |
| What is a canary release? | A gradual release to a limited subset before wider promotion. |
| Why is rollback not always sufficient? | Data migrations and external effects may not be reversible by restoring code. |

## Presentation plan

Suggested duration: **60 minutes**.

| Time | Topic | Demonstration |
|---|---|---|
| 0–5 min | DevOps lifecycle | End-to-end architecture diagram |
| 5–18 min | Git and GitHub | Commit, branch, merge, pull request |
| 18–30 min | CI/CD, Jenkins, Actions | Pipeline stages and job logs |
| 30–40 min | IaC and Terraform | Local plan and apply |
| 40–55 min | Deployment and Kubernetes | Pods, Service, rollout and rollback |
| 55–60 min | Review | Questions and key takeaways |

Prepare dependencies and a local cluster before presenting. Keep screenshots or recorded outputs as a fallback if internet access or runner availability interrupts a live demonstration.

## Revision checklist

- [ ] Explain Git's working tree, index and object database.
- [ ] Configure Git and create a repository.
- [ ] Create commits and integrate branches.
- [ ] Explain merge conflicts and rebase implications.
- [ ] Review a GitHub pull request.
- [ ] Distinguish CI, continuous delivery and continuous deployment.
- [ ] Explain Jenkins controller and agent roles.
- [ ] Write and inspect a GitHub Actions workflow.
- [ ] Explain declarative infrastructure and drift.
- [ ] Run Terraform init, validate, plan and apply.
- [ ] Compare deployment strategies and rollback limitations.
- [ ] Deploy and inspect a Kubernetes workload.
- [ ] Explain credential handling and least privilege.

## Official references

- [Git documentation](https://git-scm.com/docs) and [Pro Git](https://git-scm.com/book/en/v2)
- [GitHub documentation](https://docs.github.com/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Jenkins documentation](https://www.jenkins.io/doc/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [kind documentation](https://kind.sigs.k8s.io/)
- [DORA research](https://dora.dev/)

---

**Key takeaway:** Git provides traceability, CI/CD provides repeatable validation and delivery, IaC provides reproducible infrastructure, and Kubernetes provides workload orchestration. Together they support reliable software delivery when paired with security, review and operational feedback.

*Lab assumptions: Linux, local disposable resources, standard GitHub and Jenkins workflows. Commands, image tags, action versions and external links have not been live-tested. Verify tool compatibility before running examples.*
