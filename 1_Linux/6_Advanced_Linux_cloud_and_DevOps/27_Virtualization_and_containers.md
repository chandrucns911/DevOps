# Module 27 — Virtualization and Containers

**Level 7: Advanced Linux, Cloud and DevOps**

![Level](https://img.shields.io/badge/Level-7-334155) ![Platform](https://img.shields.io/badge/Platform-Linux-2563eb) ![Focus](https://img.shields.io/badge/Focus-Virtualization%20%26%20Containers-0f766e)

> Understand how modern infrastructure isolates workloads, manages virtual machines, packages applications and delivers reproducible services.

## Table of contents

- [Learning objectives](#learning-objectives)
- [Environment and prerequisites](#environment-and-prerequisites)
- [01. Hypervisors](#01-hypervisors)
- [02. KVM and QEMU](#02-kvm-and-qemu)
- [03. Libvirt and Virsh](#03-libvirt-and-virsh)
- [04. Virtual machine management](#04-virtual-machine-management)
- [05. Container architecture](#05-container-architecture)
- [06. Docker and Podman](#06-docker-and-podman)
- [07. Container images](#07-container-images)
- [08. Dockerfiles](#08-dockerfiles)
- [09. Container networking](#09-container-networking)
- [10. Container volumes](#10-container-volumes)
- [11. Docker Compose](#11-docker-compose)
- [12. Container registries](#12-container-registries)
- [13. Container security](#13-container-security)
- [Practical labs](#practical-labs)
- [Capstone project](#capstone-project)
- [Troubleshooting guide](#troubleshooting-guide)
- [Interview questions](#interview-questions)
- [Presentation plan](#presentation-plan)
- [Revision checklist](#revision-checklist)
- [Official references](#official-references)

## Learning objectives

By the end of this module, learners should be able to:

- Differentiate hardware virtualization, emulation and OS-level virtualization.
- Explain the relationship between KVM, QEMU, libvirt and virsh.
- Inspect virtual machine resources and lifecycle states.
- Explain how namespaces, cgroups and OCI runtimes support containers.
- Build, run and inspect images using Docker or Podman.
- Configure container networking, persistent storage and multi-service applications.
- Explain registry workflows and apply least-privilege container security practices.

## Environment and prerequisites

| Requirement | Recommendation |
|---|---|
| Operating system | Modern Linux, such as Ubuntu 24.04 LTS or Fedora |
| Knowledge | Linux shell, permissions, processes, networking, namespaces and cgroups |
| Hardware | Hardware virtualization support for KVM; sufficient RAM and disk space |
| Software | QEMU/KVM, libvirt, virsh, Docker Engine with Compose v2, or Podman |
| Lab environment | Dedicated test machine or disposable Linux VM; nested virtualization if required |

Commands assume the relevant software is already installed and configured. Package names, service names, permissions and runtime behavior vary by distribution. Use an authorized lab environment; do not change production hosts. Docker examples assume access to a configured Docker daemon. Access to a conventional rootful Docker socket is effectively administrative access to the host.

```bash
uname -r
lscpu
ls -l /dev/kvm
virsh --version
docker version
docker compose version
podman --version
```

A missing command or `/dev/kvm` indicates a prerequisite may not be available. Docker and Podman are alternatives for most basic exercises; both are not required.

---

## 01. Hypervisors

A **hypervisor** provides virtual hardware and coordinates the execution of guest operating systems. Each virtual machine (VM) has its own kernel, memory allocation, virtual CPUs and virtual devices.

```mermaid
flowchart TB
    A[Guest OS A and applications] --> H[Hypervisor]
    B[Guest OS B and applications] --> H
    H --> P[Physical CPU, RAM, storage and network]
```

| Feature | Type 1 | Type 2 |
|---|---|---|
| Architecture | Virtualization integrated at the hardware or host-kernel layer | Virtualization hosted by a general-purpose OS |
| Examples | KVM-based platforms, ESXi, Hyper-V | VirtualBox, VMware Workstation |
| Common use | Servers, private cloud | Desktop development and testing |

KVM is commonly classified as Type 1 because virtualization is implemented in the Linux kernel, although its architecture also relies on Linux host services and user-space components. The classification is a useful simplification rather than a complete description.

### Core concepts

- **vCPU:** a virtual processor scheduled onto host CPU resources.
- **Hardware-assisted virtualization:** CPU features such as Intel VT-x and AMD-V allow guest code to execute efficiently.
- **Second-level address translation:** EPT or NPT helps translate guest memory addresses to host physical memory.
- **Paravirtualization:** guest-aware interfaces such as virtio reduce device emulation overhead.
- **Overcommit:** allocating more virtual resources than physical capacity; requires monitoring and careful capacity planning.

**DevOps relevance:** cloud compute instances, isolated CI workers, legacy application hosting and reproducible test environments.

## 02. KVM and QEMU

**KVM (Kernel-based Virtual Machine)** exposes hardware-assisted virtualization through the Linux kernel. **QEMU (Quick Emulator)** provides a user-space virtual machine monitor, device models and CPU emulation when needed.

```mermaid
flowchart TB
    G[Guest applications and guest kernel] --> Q[QEMU process and virtual devices]
    Q --> K[KVM kernel interface]
    K --> C[CPU virtualization extensions]
    Q --> S[Host storage and network]
```

| Component | Responsibility |
|---|---|
| KVM | Guest CPU execution and virtualization interfaces |
| QEMU | VM process, device emulation and machine configuration |
| virtio | Efficient guest storage and network interfaces |
| qcow2 | Disk image format supporting sparse allocation and snapshots |
| raw | Simple disk image format with minimal format overhead |

```bash
lsmod | grep -E '^kvm'
qemu-system-x86_64 --version
qemu-system-x86_64 -accel help
qemu-img --version
```

KVM accelerates compatible guest architectures. QEMU can emulate a different CPU architecture using software translation, typically with lower performance. A QEMU process can use multiple host threads, including vCPU threads.

### Disk image demonstration

In a new lab directory, create an empty virtual disk (not a bootable operating system):

```bash
mkdir -p ~/module27-lab
cd ~/module27-lab
qemu-img create -f qcow2 demo-disk.qcow2 2G
qemu-img info demo-disk.qcow2
ls -lh demo-disk.qcow2
du -h demo-disk.qcow2
```

The virtual capacity is 2 GiB, while actual allocated storage can initially be much smaller. Sparse files can grow as data is written; monitor host disk space.

## 03. Libvirt and Virsh

**libvirt** is a management API and supporting services for virtualization platforms. **virsh** is a command-line client for libvirt. They provide a consistent way to inspect and manage domains (VMs), storage pools and networks.

```mermaid
flowchart LR
    U[Administrator or automation] --> V[virsh or virt-manager]
    V --> L[libvirt API and services]
    L --> Q[QEMU and KVM]
    Q --> G[Virtual machines]
```

```bash
virsh uri
virsh list --all
virsh nodeinfo
virsh net-list --all
virsh pool-list --all
```

Two common connection URIs are `qemu:///system` for system-managed VMs and `qemu:///session` for user-session VMs. Permissions and networking capabilities differ. Use the same connection URI consistently when inspecting a VM.

| Command | Purpose |
|---|---|
| `virsh dominfo NAME` | VM state and resource information |
| `virsh dumpxml NAME` | VM configuration in XML |
| `virsh domblklist NAME` | Virtual disk devices |
| `virsh domiflist NAME` | Virtual network interfaces |
| `virsh domstats NAME` | Runtime statistics |

Replace `NAME` with an existing lab VM. Modern distributions may use modular libvirt daemons instead of a single `libvirtd` service.

## 04. Virtual machine management

A VM lifecycle includes provisioning, booting, monitoring, graceful shutdown, maintenance and eventual retirement.

```mermaid
stateDiagram-v2
    [*] --> Defined
    Defined --> Running: start
    Running --> Paused: suspend
    Paused --> Running: resume
    Running --> Defined: graceful shutdown
    Defined --> Running: restart later
```

For an existing disposable VM named `demo-vm`:

```bash
virsh dominfo demo-vm
virsh start demo-vm
virsh domstate demo-vm
virsh domstats demo-vm
virsh shutdown demo-vm
```

Only start a VM that is stopped and shut down a VM you own. Shutdown is asynchronous and depends on guest cooperation. A VM's configuration can persist after it stops.

### Operational considerations

| Area | Key practice |
|---|---|
| Provisioning | Use trusted OS images, templates and cloud-init where appropriate |
| CPU and memory | Monitor utilization and avoid uncontrolled overcommit |
| Storage | Track disk growth, latency and available host capacity |
| Snapshots | Understand disk-only versus memory-inclusive snapshots and consistency |
| Backups | Keep independent, tested backups; snapshots are not substitutes |
| Migration | Verify CPU compatibility, storage access, network and destination capacity |
| Networking | Select NAT, bridge or isolated networking according to requirements |

## 05. Container architecture

A container is an isolated process or group of processes running with a configured filesystem, resource limits and security policy. Linux containers share the kernel of their Linux host (or the Linux VM hosting the engine).

```mermaid
flowchart TB
    subgraph VM[Virtual machines]
        A[App A] --> GA[Guest kernel A]
        B[App B] --> GB[Guest kernel B]
        GA --> H[Hypervisor]
        GB --> H
    end
    subgraph CT[Containers]
        C[App A and libraries] --> R[Container runtime]
        D[App B and libraries] --> R
        R --> K[Shared Linux kernel]
    end
```

| Mechanism | Role |
|---|---|
| PID namespace | Isolates process ID visibility |
| Mount namespace | Provides a separate mount view |
| Network namespace | Provides separate network interfaces and routing |
| User namespace | Maps user and group IDs between container and host |
| cgroups | Account for and control resource usage |
| Capabilities | Divide traditional root privileges into smaller permissions |
| Seccomp | Filters system calls |
| SELinux / AppArmor | Enforce mandatory access policies |
| Layered filesystem | Shares image layers and provides a writable container layer |

The Open Container Initiative (OCI) defines image, runtime and distribution specifications. A low-level runtime such as runc or crun creates the container process according to its configuration.

| Dimension | Virtual machine | Container |
|---|---|---|
| Kernel | Separate guest kernel | Shared host kernel |
| Startup | Often seconds to minutes | Often milliseconds to seconds |
| Footprint | Usually larger | Usually smaller |
| OS flexibility | Can run different guest OS kernels | Must be compatible with host kernel |
| Isolation | Hardware virtualization boundary | Kernel-enforced process isolation |

Containers are not automatically secure simply because they are isolated. VMs and containers are frequently used together in cloud infrastructure.

## 06. Docker and Podman

Docker and Podman manage OCI-compatible images and containers. Docker Engine normally uses a daemon; Podman can run containers without a central daemon and supports rootless operation.

```mermaid
flowchart LR
    D[Docker CLI] --> E[Docker daemon]
    E --> C[containerd]
    C --> R[OCI runtime]
    P[Podman CLI] --> O[OCI runtime via Podman stack]
    R --> K[Linux kernel]
    O --> K
```

| Feature | Docker | Podman |
|---|---|---|
| Architecture | Client/server engine | Daemonless CLI model; optional API service |
| Rootless mode | Supported | Supported and commonly used |
| Compose | Docker Compose v2 plugin | External Compose provider via `podman compose` |
| Pods | Not a native Docker Engine workload abstraction | Native pod support |
| Service integration | Restart policies and ecosystem tooling | Quadlet/systemd integration |

### First container

```bash
docker run --rm docker.io/library/hello-world
podman run --rm docker.io/library/hello-world
```

Run either command. The engine retrieves the image if necessary, creates a container, executes its default command and removes the stopped container because of `--rm`.

```bash
docker ps -a
docker image ls
docker info
```

A container is a runtime instance; an image is the reusable packaged filesystem and metadata. Multiple containers can be created from one image.

## 07. Container images

An image consists of content-addressed filesystem layers, configuration metadata and a manifest. A multi-platform image index can reference manifests for multiple operating system and CPU combinations.

```mermaid
flowchart TB
    I[Image manifest] --> M[Configuration metadata]
    I --> L1[Base filesystem layer]
    I --> L2[Dependency layer]
    I --> L3[Application layer]
    L3 --> W[Writable container layer at runtime]
```

```bash
docker pull docker.io/library/alpine:3.22
docker image inspect docker.io/library/alpine:3.22
docker image history docker.io/library/alpine:3.22
docker run --rm docker.io/library/alpine:3.22 cat /etc/os-release
```

| Term | Meaning |
|---|---|
| Repository | Named collection of related images |
| Tag | Human-readable, potentially mutable reference |
| Digest | Content-addressed identifier, commonly SHA-256 |
| Manifest | References image configuration and layers |
| Image index | References platform-specific manifests |
| Build cache | Reuses eligible previous build results |

Use explicit versions for learning and reviewed digests for reproducible production deployments. Digest pinning must be paired with an update process to receive security fixes. Tags in this module are illustrative and are not guarantees of current patch status.

## 08. Dockerfiles

A Dockerfile defines how to build an image. The following example packages a small static website using a non-root process and an unprivileged port.

Create a fresh directory named `module27-web` with these files:

```text
module27-web/
├── Dockerfile
├── .dockerignore
└── index.html
```

**index.html**

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Module 27</title></head>
<body><h1>Virtualization and Containers</h1><p>Container lab is running.</p></body>
</html>
```

**Dockerfile**

```dockerfile
FROM docker.io/library/python:3.13-slim
WORKDIR /app
COPY --chown=10001:10001 index.html /app/index.html
USER 10001:10001
EXPOSE 8080
CMD ["python", "-m", "http.server", "8080", "--bind", "0.0.0.0"]
```

**.dockerignore**

```text
.git
.env
*.pem
__pycache__/
```

```bash
docker build -t module27-web:1.0 .
docker run --rm -d --name module27-web -p 127.0.0.1:8080:8080 module27-web:1.0
curl http://127.0.0.1:8080/
docker logs module27-web
docker stop module27-web
```

Python's HTTP server is used for demonstration only, not as a production web server.

| Instruction | Purpose |
|---|---|
| FROM | Select base image or begin build stage |
| RUN | Execute a build-time command |
| COPY | Copy files from build context or another stage |
| WORKDIR | Set working directory |
| ENV | Set environment variables; not suitable for secrets |
| USER | Set runtime user and group |
| EXPOSE | Document intended listening port; does not publish it |
| ENTRYPOINT | Define primary executable |
| CMD | Provide default command or arguments |
| HEALTHCHECK | Define a container health probe |

**Build practices:** keep the context small, use trusted minimal base images, place stable dependency steps before frequently changing application code, use multi-stage builds to omit build tools, and never copy credentials into image layers. Use supported build-secret mechanisms for confidential build inputs.

## 09. Container networking

Container networking connects isolated workloads to each other and, when needed, to external networks. In a typical rootful Linux Docker bridge setup, virtual Ethernet pairs connect container network namespaces to a host bridge.

```mermaid
flowchart LR
    U[Local client] --> P[Host port 8080]
    P --> B[Container bridge]
    B --> W[Web container port 8080]
    B --> A[Another container]
```

| Mode | Use |
|---|---|
| Bridge | Isolated single-host application networks |
| Host | Shares host network namespace on native Linux; reduced isolation |
| None | No ordinary external network connectivity |
| Overlay | Multi-host networking in supported orchestrators |
| Macvlan | Gives containers distinct MAC addresses on a suitable physical network |

Rootless Docker and Podman may implement networking differently using user-space networking. Do not assume all bridge implementation details apply to rootless environments.

### User-defined network

```bash
docker network create module27-net
docker run -d --rm --name lab-web --network module27-net module27-web:1.0
docker run --rm --network module27-net docker.io/library/alpine:3.22 wget -qO- http://lab-web:8080/
docker network inspect module27-net
docker stop lab-web
docker network rm module27-net
```

User-defined Docker bridge networks provide DNS-based discovery by container name. The web service is not published to the host in this exercise. For local demos, prefer `-p 127.0.0.1:8080:8080` rather than exposing ports on all interfaces. Network reachability also depends on host and engine configuration.

## 10. Container volumes

The writable container layer is tied to the container lifecycle. Persistent application data should use an appropriate external storage mechanism.

| Storage | Characteristics | Use |
|---|---|---|
| Named volume | Engine-managed persistent storage | Application state and databases |
| Bind mount | Maps a specific host path | Development files and configuration |
| tmpfs | Memory-backed temporary storage on Linux | Ephemeral runtime data |

```mermaid
flowchart LR
    I[Read-only image layers] --> C[Container writable layer]
    C --> V[(Named volume)]
    C --> B[Host bind-mounted path]
```

```bash
docker volume create module27-data
docker run --rm -v module27-data:/data docker.io/library/alpine:3.22 sh -c 'echo persistent > /data/message.txt'
docker run --rm -v module27-data:/data:ro docker.io/library/alpine:3.22 cat /data/message.txt
docker volume inspect module27-data
```

The second container reads data written by the first, even though the first container was removed. Named volumes survive normal container removal. Bind mounts depend on host paths and permissions; use read-only mounts where possible. Back up persistent data using application-consistent procedures and test restores.

## 11. Docker Compose

Compose defines multi-container applications declaratively using YAML. A project groups services, networks and volumes. Compose v2 uses `docker compose`; the legacy standalone `docker-compose` command is not assumed.

Create `compose.yaml` in the website directory from Section 08:

```yaml
services:
  web:
    build: .
    image: module27-web:1.0
    ports:
      - "127.0.0.1:8080:8080"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/', timeout=2).close()"]
      interval: 10s
      timeout: 3s
      retries: 3
  cache:
    image: docker.io/library/redis:7-alpine
    volumes:
      - cache-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
volumes:
  cache-data:
```

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail=30
docker compose exec cache redis-cli SET module27 hello
docker compose exec cache redis-cli GET module27
curl http://127.0.0.1:8080/
docker compose down
```

The web and cache services demonstrate a multi-service deployment; the static website does not use Redis. Redis is not published to the host and has no configured authentication in this isolated teaching example. Do not deploy this configuration as a production application. `docker compose down` normally preserves named volumes. Health checks report readiness-like status but do not automatically restart unhealthy containers. Startup ordering alone does not guarantee application readiness; use health-based dependencies and application retries where needed.

## 12. Container registries

A registry stores and distributes container images. Examples include Docker Hub, GitHub Container Registry, Harbor, Amazon ECR, Azure Container Registry and Google Artifact Registry.

```mermaid
flowchart LR
    S[Source repository] --> B[CI build and tests]
    B --> Q[Scan and policy checks]
    Q --> R[Container registry]
    R --> D[Deployment environment]
```

An image reference follows the general form `registry/namespace/repository:tag` or uses `@sha256:...` for a digest reference.

### Local tagging demonstration

```bash
docker tag module27-web:1.0 module27-web:release-1
docker image ls module27-web
docker image inspect module27-web:release-1
```

For an authorized registry workflow, authenticate using the registry's documented credential mechanism, tag the image with your assigned repository name, push it, and record the resulting digest. A deployment can then pull the reviewed digest. Publishing is intentionally not required for this local lab.

**Registry practices:** use TLS, private repositories when needed, scoped credentials, retention policies, immutable release tags where supported, vulnerability scanning, artifact signing and provenance verification. Never commit tokens or place them in Dockerfiles.

## 13. Container security

Container security is a layered discipline spanning source code, build systems, images, registries, runtime configuration and the host kernel.

| Risk | Defensive control |
|---|---|
| Vulnerable dependencies | Scan images, patch and rebuild regularly |
| Excessive privileges | Non-root users, rootless engines, minimal capabilities |
| Unnecessary system calls | Default seccomp policy or reviewed restrictive profiles |
| Host filesystem exposure | Minimal, read-only mounts; avoid sensitive host paths |
| Resource exhaustion | Memory, CPU and PID limits |
| Secret leakage | Runtime secret injection and scoped credentials |
| Untrusted images | Approved sources, signatures and provenance |
| Network exposure | Publish only necessary ports and segment workloads |

### Hardened local web demonstration

```bash
docker run --rm -d --name module27-secure \
  --user 10001:10001 \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --memory 128m --cpus 0.5 --pids-limit 64 \
  -e PYTHONDONTWRITEBYTECODE=1 \
  -p 127.0.0.1:8080:8080 \
  module27-web:1.0
curl http://127.0.0.1:8080/
docker inspect --format '{{.Config.User}} {{.HostConfig.ReadonlyRootfs}}' module27-secure
docker stats --no-stream module27-secure
docker stop module27-secure
```

Resource limits depend on runtime and cgroup support, particularly in rootless mode. Tune limits to measured application requirements. Keep default security profiles enabled. Avoid privileged containers, mounting the engine socket into applications and disabling security controls to solve ordinary configuration issues.

---

## Practical labs

Complete in sequence using the examples above. Stop earlier web containers before reusing port 8080.

| Lab | Task | Evidence of completion |
|---|---|---|
| 1 | Inspect virtualization support | CPU features, KVM device and version output |
| 2 | Create and inspect a qcow2 disk | Explain virtual versus allocated size |
| 3 | Inspect a lab VM with virsh | State, disk and network inventory |
| 4 | Run an OCI container | Successful hello-world output |
| 5 | Inspect an image | Identify layers, architecture and configuration |
| 6 | Build a website image | HTTP response from localhost |
| 7 | Connect containers on a bridge | Successful name-based HTTP request |
| 8 | Verify persistent storage | Read the same data from a second container |
| 9 | Deploy a Compose project | Service status, health and Redis response |
| 10 | Apply runtime hardening | Successful HTTP response with restricted settings |

For every lab, record the command, actual output, interpretation and any errors. Do not report a successful result until you observe it.

## Capstone project

### Reproducible and secure local container deployment

Build a small infrastructure demonstration that combines VM inspection, image creation, networking, storage and Compose.

```mermaid
flowchart TB
    H[Linux lab host or VM] --> E[Container engine]
    E --> N[Compose project network]
    N --> W[Non-root web service]
    N --> R[Redis demonstration service]
    R --> V[(Persistent named volume)]
    U[Local browser or curl] --> W
```

**Deliverables**

- `Dockerfile`, `.dockerignore`, `index.html` and `compose.yaml`.
- Architecture diagram and a short explanation of VM versus container isolation.
- Build, deployment, verification and cleanup instructions.
- Evidence of persistent storage and service health.
- Security review covering privileges, network exposure, image trust and secrets.

| Assessment criterion | Points |
|---|---:|
| Architecture and conceptual accuracy | 20 |
| Reproducible image build | 20 |
| Networking and persistence | 20 |
| Compose deployment and verification | 20 |
| Security and documentation | 20 |
| **Total** | **100** |

## Troubleshooting guide

Start with observation rather than changing configuration. Check the correct engine, connection URI, project directory and workload name.

| Symptom | Possible cause | Diagnostic action |
|---|---|---|
| KVM unavailable | CPU feature unavailable, nested virtualization disabled or permissions | `lscpu`, `ls -l /dev/kvm` |
| VM missing from virsh | Wrong libvirt connection | `virsh uri`, `virsh list --all` |
| VM slow | Host resource contention or software emulation | `virsh domstats NAME`, host metrics |
| Container exits | Main process ended or failed | `docker ps -a`, `docker logs NAME` |
| Port already in use | Another process owns host port | `ss -ltn`, `docker ps` |
| Name resolution fails | Services on different networks | `docker network inspect NETWORK` |
| Data missing | Wrong volume or mount path | `docker inspect NAME`, `docker volume ls` |
| Permission denied | UID mapping, file mode or security policy | Inspect runtime user, mount ownership and policy logs |
| Image pull fails | Wrong reference, network or authorization | Verify reference, connectivity and registry access |
| Container OOM | Memory limit or host pressure | Inspect `.State.OOMKilled`, review metrics |
| Compose unhealthy | Probe failure or service not ready | `docker compose ps`, `docker compose logs` |

For stopped containers, inspect their state before removing them. Containers created with `--rm` disappear on exit, so use a named non-auto-removed test container if post-exit inspection is required.

## Interview questions

1. **What is a hypervisor?** A virtualization layer that provides and manages virtual hardware for guest operating systems.
2. **How do KVM and QEMU differ?** KVM provides kernel virtualization support; QEMU supplies the user-space VM process and device models.
3. **What is virtio?** A family of efficient paravirtualized device interfaces.
4. **What does libvirt provide?** A management API and services for domains, networks and storage.
5. **How do containers differ from VMs?** Containers share a host kernel; VMs have separate guest kernels.
6. **What is the difference between namespaces and cgroups?** Namespaces isolate views of resources; cgroups account for and control resource consumption.
7. **Why does a container stop?** Its main process exits; a container is not inherently a persistent virtual machine.
8. **What is an OCI image?** A standardized package of filesystem layers and configuration referenced by a manifest.
9. **What is the difference between a tag and digest?** A tag is a mutable name unless restricted by policy; a digest identifies specific content.
10. **What is a multi-stage build?** A build using multiple stages so the final image can omit compilation tools and intermediate files.
11. **Does EXPOSE publish a port?** No. Publishing requires runtime configuration such as `-p`.
12. **Why use a user-defined bridge?** It supports workload isolation and built-in name resolution in Docker.
13. **How do volumes differ from bind mounts?** Volumes are managed by the engine; bind mounts map a specified host path.
14. **What is Compose?** A declarative tool for defining and running multi-container applications.
15. **What is a registry?** A service that stores and distributes container image artifacts.
16. **What is rootless operation?** Running an engine or containers without requiring host root privileges for ordinary operation.
17. **Why avoid privileged containers?** They remove important isolation restrictions and expand potential host impact.
18. **Are snapshots backups?** Not necessarily; independent, tested backups are needed for recovery.
19. **What does a health check do?** It periodically tests a workload and reports health status.
20. **How can image supply-chain risk be reduced?** Use approved sources, scan, verify signatures and provenance, pin reviewed versions and update regularly.

## Presentation plan

Suggested duration: **60 minutes**. Use the diagrams as slide visuals and demonstrate only the commands that fit the audience's environment.

| Time | Topic | Presentation activity |
|---|---|---|
| 0–5 min | Why virtualization matters | Explain workload isolation |
| 5–15 min | Hypervisors, KVM, QEMU, libvirt | Walk through VM architecture and virsh inspection |
| 15–25 min | Containers, Docker and Podman | Compare kernels and run hello-world |
| 25–35 min | Images and Dockerfiles | Build and inspect the website |
| 35–45 min | Networking and volumes | Demonstrate name resolution and persistence |
| 45–53 min | Compose and registries | Deploy services and explain CI artifact flow |
| 53–58 min | Security | Demonstrate non-root restricted execution |
| 58–60 min | Recap | Ask VM/container and tag/digest questions |

**Opening question:** Why can a container start without booting an entire guest OS?

**Closing takeaway:** VMs virtualize hardware; containers isolate processes. Images package workloads, registries distribute them, and runtime policies govern how they execute.

## Revision checklist

- [ ] Explain Type 1 and Type 2 hypervisors and their limitations as a classification.
- [ ] Describe KVM, QEMU, virtio and qcow2.
- [ ] Inspect VM state, resources and network interfaces using virsh.
- [ ] Explain namespaces, cgroups and OCI runtimes.
- [ ] Compare Docker and Podman.
- [ ] Distinguish images, containers, tags and digests.
- [ ] Write and build a non-root Dockerfile.
- [ ] Explain container DNS, bridge networks and port publishing.
- [ ] Demonstrate named volume persistence.
- [ ] Deploy and inspect a Compose project.
- [ ] Describe a registry-based CI/CD workflow.
- [ ] Apply least privilege and explain image supply-chain controls.

## Official references

| Resource | Documentation |
|---|---|
| Linux KVM | <https://docs.kernel.org/virt/kvm/index.html> |
| QEMU | <https://www.qemu.org/docs/master/> |
| libvirt | <https://libvirt.org/docs.html> |
| virsh | <https://www.libvirt.org/manpages/virsh.html> |
| Docker | <https://docs.docker.com/> |
| Dockerfile | <https://docs.docker.com/reference/dockerfile/> |
| Compose | <https://docs.docker.com/compose/> |
| Podman | <https://docs.podman.io/> |
| OCI | <https://opencontainers.org/> |
| Linux cgroups v2 | <https://docs.kernel.org/admin-guide/cgroup-v2.html> |

---

**Module 27 complete when:** you can explain the architecture, demonstrate a reproducible local deployment, verify persistence and connectivity, and justify its security configuration.

*Lab commands are illustrative and have not been executed as part of preparing this document. External links and image tags have not been live-verified. Review distribution-specific requirements and current security updates before use.*
