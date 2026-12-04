# Module 29 — Cloud Linux Administration

**Level 7: Advanced Linux, Cloud and DevOps**

![Level](https://img.shields.io/badge/Level-Advanced-334155) ![Platform](https://img.shields.io/badge/Platform-Linux-2563eb) ![Focus](https://img.shields.io/badge/Focus-Cloud%20Administration-047857)

> A vendor-neutral guide to operating secure, reliable, observable and cost-conscious Linux infrastructure in the cloud.

## Learning objectives

By the end of this module, you should be able to explain cloud service models, design a private network, provision and bootstrap Linux instances, apply least-privilege access, distribute traffic, interpret monitoring data, plan recovery and estimate operational costs.

**Prerequisites:** Linux administration, TCP/IP, SSH, systemd, Git and basic containers. Use a disposable Linux VM for local exercises. Cloud resources may incur charges; use an authorized sandbox and review pricing before provisioning anything.

## Table of contents

1. [Cloud computing fundamentals](#01-cloud-computing-fundamentals)
2. [AWS, Azure and Google Cloud](#02-aws-azure-and-google-cloud)
3. [Linux cloud instances](#03-linux-cloud-instances)
4. [Virtual private networks](#04-virtual-private-networks)
5. [Security groups](#05-security-groups)
6. [Cloud storage](#06-cloud-storage)
7. [Cloud-init](#07-cloud-init)
8. [SSH access](#08-ssh-access)
9. [Identity and access management](#09-identity-and-access-management)
10. [Load balancing](#10-load-balancing)
11. [Auto-scaling](#11-auto-scaling)
12. [Prometheus monitoring](#12-prometheus-monitoring)
13. [Grafana dashboards](#13-grafana-dashboards)
14. [Cloud backup and recovery](#14-cloud-backup-and-recovery)
15. [Cloud cost management](#15-cloud-cost-management)
16. [Practical labs](#practical-labs)
17. [Troubleshooting](#troubleshooting)
18. [Capstone project](#capstone-project)
19. [Interview preparation](#interview-preparation)
20. [Presentation plan](#presentation-plan)
21. [Revision checklist](#revision-checklist)
22. [Official references](#official-references)

## 01. Cloud computing fundamentals

Cloud computing delivers computing resources on demand through APIs and managed services. Virtualization abstracts hardware; automation makes resources repeatable; metering connects consumption to cost.

| Model | Provider manages | Customer manages | Example |
|---|---|---|---|
| IaaS | Physical infrastructure and virtualization | Guest OS, applications, data | Linux VM |
| PaaS | Infrastructure and application platform | Application and data | Managed application runtime |
| SaaS | Application and underlying platform | Access, configuration and appropriate data use | Hosted collaboration software |

Public cloud uses provider-operated infrastructure; private cloud serves a dedicated organization; hybrid cloud integrates private and public environments. Multi-cloud uses more than one provider. A region is a geographic deployment area; availability zones are separate failure domains within a region (specific guarantees vary). Multi-zone architecture reduces exposure to a single-zone failure but does not replace backups.

**Shared responsibility:** Providers secure underlying infrastructure; customers remain responsible for their workloads, identities, data and configuration according to the service model.

```mermaid
flowchart TD
  U[Users] --> L[Load balancer]
  L --> A[Linux VM - zone A]
  L --> B[Linux VM - zone B]
  A --> D[(Data service)]
  B --> D
  A --> M[Monitoring]
  B --> M
  D --> R[Backup storage]
```

## 02. AWS, Azure and Google Cloud

| Capability | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines | Compute Engine |
| Private networking | VPC | Virtual Network | VPC |
| Instance traffic filtering | Security groups | Network security groups | VPC firewall rules |
| Block storage | EBS | Managed Disks | Persistent Disk / Hyperdisk |
| Object storage | S3 | Blob Storage | Cloud Storage |
| File storage | EFS | Azure Files | Filestore |
| Identity | IAM | Microsoft Entra ID and Azure RBAC | Cloud IAM |
| Load balancing | Elastic Load Balancing | Load Balancer / Application Gateway | Cloud Load Balancing |
| Scaling | EC2 Auto Scaling | Virtual Machine Scale Sets | Managed instance groups |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |
| Backup | AWS Backup | Azure Backup | Backup and DR Service |

These are functional counterparts, not exact equivalents. For example, Google Cloud VPC networks are global with regional subnets, while AWS VPCs and Azure VNets are regional. Compare service limits, region availability, pricing and operational requirements before selecting a platform.

## 03. Linux cloud instances

An instance combines a machine image, virtual CPU, RAM, disks, network interfaces and identity. Select an image from a trusted publisher, choose a size based on measured demand, and prefer supported distributions with security updates.

Lifecycle: provision → boot → configure → operate → stop or replace → decommission. Stopping a VM may leave billable disks, addresses or other resources. Deletion behavior for attached disks depends on configuration.

```bash
cat /etc/os-release
uname -r
lscpu
free -h
lsblk -f
df -h
ip -br address
ip route
systemctl --failed
journalctl -b -p warning --no-pager
```

These commands inspect the guest, not the provider's billing or control plane. Compare guest metrics with cloud metrics when diagnosing resource limits. Keep application data outside ephemeral instance storage and document replacement procedures.

## 04. Virtual private networks

A VPC/VNet is a logically isolated cloud network. A VPN is an encrypted tunnel connecting networks or clients; the terms are related but not interchangeable. CIDR defines address ranges, subnets divide them, route tables select paths, and gateways connect networks.

| Example network | CIDR | Purpose |
|---|---|---|
| VPC | `10.20.0.0/16` | Overall address space |
| Public subnet | `10.20.1.0/24` | Public-facing load balancer |
| Private application subnet | `10.20.2.0/24` | Linux workloads |
| Private data subnet | `10.20.3.0/24` | Data services |

```mermaid
flowchart TD
  I[Internet] --> L[Public load balancer]
  subgraph V[Private cloud network]
    L --> A[Private application subnet]
    A --> D[Private data subnet]
    A --> N[Controlled outbound gateway]
  end
  N --> I
  O[Authorized administrator] --> P[Private access or VPN]
  P --> A
```

A public route alone does not guarantee public reachability: addressing, firewall policy and service configuration also matter. NAT can provide outbound connectivity without permitting unsolicited inbound connections. Private endpoints can avoid public paths to supported services. Plan non-overlapping CIDRs for future peering and VPN connectivity.

```bash
ip route
ip route get 10.20.2.10
getent hosts localhost
ss -lnt
```

## 05. Security groups

Cloud traffic filters enforce network policy around resources. AWS security groups are stateful allow-only filters; Azure NSGs and Google Cloud firewall rules have different rule models and priorities. Stateful filtering tracks connections and generally permits matching return traffic automatically.

| Destination | Port | Allowed source |
|---|---|---|
| Public load balancer | TCP 443 | Intended clients |
| Application | TCP 8080 | Load balancer only |
| Database | TCP 5432 | Application tier only |
| SSH | TCP 22 | Authorized private management path |
| Metrics exporter | TCP 9100 | Monitoring service only |

Apply least privilege to inbound and outbound traffic. Avoid public SSH, database and monitoring ports. Cloud rules and guest firewalls are complementary; a connection must pass both where applicable. Network filtering does not replace application authentication or TLS.

## 06. Cloud storage

| Type | Interface | Typical use |
|---|---|---|
| Block | Virtual disk | Filesystems, databases, boot disks |
| File | Shared filesystem protocol | Shared application files |
| Object | API and object keys | Backups, logs, static assets |

Block storage performance depends on IOPS, throughput and latency. Object storage is not generally a POSIX filesystem. File storage offers shared access but permissions and protocol behavior matter. Durability describes protection against data loss; availability describes accessibility.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
findmnt
df -hT
df -i
```

Use encryption at rest and in transit, restricted access, lifecycle policies and tested backups. Snapshots are point-in-time copies and may require application coordination for consistency. Never format an unidentified disk; persistent mounts should use stable identifiers and be tested before reboot.

## 07. Cloud-init

Cloud-init performs early instance configuration using a datasource and user data. Typical stages include detection, local initialization, networking, configuration and final scripts. Many modules run once per instance, while others run on each boot.

Example user data for a disposable Ubuntu instance:

```yaml
#cloud-config
package_update: true
packages:
  - nginx
write_files:
  - path: /var/www/html/index.html
    permissions: '0644'
    content: |
      Module 29: Cloud Linux Administration
runcmd:
  - [systemctl, enable, --now, nginx]
```

```bash
cloud-init status --long
sudo journalctl -u cloud-final --no-pager
sudo tail -n 50 /var/log/cloud-init-output.log
curl -I http://localhost
```

Use a trusted image with cloud-init installed. Package installation requires repository connectivity. Do not embed passwords, tokens or private keys in user data: it can be retained in logs and metadata. Prefer workload identities and managed secret services. Use image building or configuration management for repeatable production configuration.

## 08. SSH access

SSH encrypts remote administration traffic and authenticates the server and client. A public key can be installed on the server; the private key remains protected on the client.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/module29_ed25519
ssh -i ~/.ssh/module29_ed25519 admin@PRIVATE_HOST
```

Replace `admin` and `PRIVATE_HOST` with the authorized instance account and reachable private address. Use a passphrase and verify the server host-key fingerprint through a trusted channel. Never disable host-key checking to bypass an unexpected change.

```bash
ssh -v -i ~/.ssh/module29_ed25519 admin@PRIVATE_HOST
```

Prefer provider-managed session access or private VPN access. Restrict administrator privileges, use MFA where supported, rotate access when staff roles change and retain audit records. Test a second session before modifying SSH settings to avoid lockout.

## 09. Identity and access management

IAM answers who can perform which action on which resource under what conditions. Authentication establishes identity; authorization evaluates permission. A role groups permissions or provides an assumable identity, depending on the provider.

```mermaid
flowchart LR
  P[Human or workload] --> A[Authentication]
  A --> E[Policy evaluation]
  E -->|Allowed| R[Resource]
  E -->|Denied| X[Access denied]
  E --> L[Audit logs]
```

Use federation and MFA for humans, short-lived workload credentials for applications, narrowly scoped permissions and periodic access reviews. Avoid shared administrator accounts and long-lived access keys. Separate deployment, runtime and backup identities. An application that reads one storage bucket does not need permission to delete buckets or administer users.

## 10. Load balancing

A load balancer distributes requests across healthy backends. Layer 4 operates on transport-level connections; Layer 7 understands application protocols such as HTTP and can route by host or path.

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| Routing basis | IP and port | HTTP host/path and other supported attributes |
| Typical use | TCP services | Web applications and APIs |
| TLS | Pass-through or termination, depending on product | Commonly terminates TLS |

Health checks determine backend eligibility. A readiness endpoint should indicate whether the service can accept traffic. Connection draining allows existing requests to finish before a backend is removed. Keep sessions external or use deliberate session affinity when necessary.

```mermaid
flowchart LR
  C[Client] --> L[HTTPS load balancer]
  L --> A[Healthy backend A]
  L --> B[Healthy backend B]
  L -. Health probe .-> F[Unhealthy backend excluded]
```

## 11. Auto-scaling

Horizontal scaling changes instance count; vertical scaling changes instance capacity. Auto-scaling uses policies, metrics and health signals to maintain desired capacity within minimum and maximum limits.

Example policy: minimum 2, desired 2, maximum 6 instances; target average CPU utilization 60%. This is illustrative, not a universal production threshold. Queue depth or request rate may better represent demand. Warm-up periods, stabilization and cooldown mechanisms reduce oscillation.

```mermaid
flowchart LR
  M[Metrics] --> P[Scaling policy]
  P --> G[Instance group]
  G --> L[Load balancer]
  G --> M
```

Design stateless, replaceable instances with repeatable bootstrap, graceful shutdown and external durable data. Scaling is not instantaneous and cannot solve every database or dependency bottleneck. Set capacity and budget guardrails.

## 12. Prometheus monitoring

Prometheus collects time-series metrics, commonly by scraping HTTP endpoints. Exporters expose metrics; PromQL queries them; alerting rules evaluate conditions and Alertmanager handles notification routing.

```mermaid
flowchart LR
  E[Node exporter] -->|Scraped metrics| P[Prometheus]
  P --> G[Grafana]
  P --> A[Alertmanager]
  A --> O[Operations team]
```

Example `prometheus.yml` for Prometheus and node exporter running on the same local host:

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: linux
    static_configs:
      - targets: ['127.0.0.1:9100']
```

| Metric type | Meaning | Example |
|---|---|---|
| Counter | Increasing total, may reset | CPU seconds |
| Gauge | Value that rises or falls | Available memory |
| Histogram | Bucketed observations | Request latency |
| Summary | Count, sum and optional client quantiles | Observed duration |

Useful PromQL queries:

```promql
up{job="linux"}
100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
```

`up` measures scrape success, not complete application health. Use `rate()` for counters and avoid high-cardinality labels such as request IDs. Protect metrics endpoints and configure retention according to capacity and requirements.

## 13. Grafana dashboards

Grafana visualizes data from Prometheus and other sources. Configure a Prometheus data source, create a dashboard, add panels using PromQL, set units and define meaningful thresholds. If both services run on the same host, the data source may be `http://127.0.0.1:9090`; separate containers require a reachable service address.

| Panel | Visualization | Operational question |
|---|---|---|
| Target availability | Stat | Is scraping working? |
| CPU utilization | Time series | Is compute saturated? |
| Memory utilization | Time series | Is memory pressure increasing? |
| Root filesystem usage | Gauge | Is capacity running low? |
| Request latency | Time series | Are users experiencing delays? |

Organize dashboards around service health and the four golden signals: latency, traffic, errors and saturation. Define alerts with a duration, severity, owner and runbook. Restrict dashboard access and avoid exposing secrets in labels or annotations.

## 14. Cloud backup and recovery

**RPO** (recovery point objective) is the maximum tolerable data loss measured in time. **RTO** (recovery time objective) is the target time to restore service. A 15-minute RPO and one-hour RTO require a design and tests that can meet both objectives; backup frequency alone is not proof.

| Method | Purpose | Limitation |
|---|---|---|
| Disk snapshot | Point-in-time volume recovery | May be crash-consistent only |
| Application backup | Logical or application-consistent restore | Requires application-aware procedures |
| Replication | Reduce interruption and data loss | Can replicate accidental changes |
| Immutable backup | Protect retained recovery points | Requires retention and access planning |

```mermaid
flowchart LR
  D[Production data] --> B[Scheduled backup]
  B --> V[Protected backup vault]
  V --> T[Isolated restore test]
  T --> C[Integrity and recovery validation]
```

Keep independent recovery copies, restrict deletion permissions, encrypt backups and test restoration regularly. Document dependencies, DNS changes, secrets recovery, application validation and recovery ownership. High availability is not disaster recovery; replication is not a substitute for backups.

## 15. Cloud cost management

Cloud costs include compute time, disks, snapshots, requests, data transfer, load balancers, gateways, logs and support. Pricing varies by region, service and date.

Illustrative monthly estimate in USD (not current provider pricing):

| Resource | Calculation | Cost |
|---|---|---:|
| Two VMs | 2 × 730 hours × $0.04 | $58.40 |
| Block storage | 100 GB × $0.10 | $10.00 |
| Outbound data | 50 GB × $0.09 | $4.50 |
| **Illustrative subtotal** | | **$72.90** |

This excludes taxes, load balancing, monitoring, backups and other fees. Use provider calculators for actual estimates. Budgets and alerts typically notify rather than impose a hard spending cap. Tag resources by project, environment and owner; remove unused resources after verifying dependencies; right-size based on metrics; apply storage lifecycle policies. Commitments may reduce unit cost but create contractual obligations. Spot/preemptible capacity suits interruption-tolerant workloads.

## Practical labs

Perform these exercises on an authorized disposable VM. The local exercises require no paid cloud account. Record commands, observations and screenshots with sensitive details removed.

### Lab 1 — Inventory a Linux instance

Run the inspection commands in section 03. Record distribution, kernel, CPU, memory, filesystem capacity, interfaces and failed services. **Success:** produce a one-page inventory and distinguish guest information from provider information.

### Lab 2 — Design a private network

Draw the CIDR layout from section 04 with two availability zones, private application subnets and a public load balancer. Create a traffic matrix using section 05. **Success:** explain every allowed connection and verify that application and data ports are not publicly exposed.

### Lab 3 — Bootstrap a web service

Save the section 07 configuration as `cloud-config.yaml`. On a machine with cloud-init installed, validate it:

```bash
cloud-init schema --config-file cloud-config.yaml
```

Use the configuration as user data when creating a disposable cloud-init-enabled VM. Check cloud-init status and request the local web page. **Success:** configuration completes and the page returns HTTP 200.

### Lab 4 — SSH administration

Generate a dedicated key using section 08, install only the public key through the authorized VM provisioning mechanism, verify the host fingerprint and connect over a private network. **Success:** authenticate without sharing the private key and identify the remote hostname with `hostnamectl`.

### Lab 5 — IAM policy design

Create a paper policy for a workload that reads objects from a single bucket. Specify principal, resource, permitted action and denied actions. **Success:** explain why deletion and account administration are unnecessary.

### Lab 6 — Local monitoring

On a disposable Debian/Ubuntu VM with package repositories available, install distribution packages:

```bash
sudo apt update
sudo apt install prometheus prometheus-node-exporter
systemctl status prometheus prometheus-node-exporter --no-pager
curl -fsS http://127.0.0.1:9100/metrics | head
```

Keep the VM isolated; package defaults may listen on all interfaces. Add the scrape job from section 12 to the existing Prometheus configuration without duplicating top-level keys. Validate with `promtool check config /etc/prometheus/prometheus.yml` and restart Prometheus. Query `up{job="linux"}` in the local UI at port 9090. **Success:** the target reports 1.

### Lab 7 — Dashboard design

Install Grafana using its official distribution-specific instructions in the isolated lab. Add the Prometheus data source and build the four infrastructure panels from sections 12–13. Change the time range and explain the difference between an instantaneous reading and a trend. **Success:** each panel has a title, unit and interpretable query.

### Lab 8 — Backup and restore

```bash
mkdir -p ~/module29-lab/{source,restore}
printf 'Cloud recovery exercise\n' > ~/module29-lab/source/report.txt
cd ~/module29-lab
tar -czf backup.tar.gz -C source .
tar -xzf backup.tar.gz -C restore
sha256sum source/report.txt restore/report.txt
cmp source/report.txt restore/report.txt
```

**Success:** matching checksums and a successful comparison. Record elapsed restore time. This demonstrates file restoration, not a complete cloud disaster recovery system.

### Lab 9 — Cost and scaling exercise

Calculate the compute cost in section 15 for two baseline instances and two additional instances running 100 hours each. Answer: $58.40 + $8.00 = $66.40 in illustrative compute charges. Add estimates for storage, transfer and monitoring. **Success:** document assumptions and explain the impact of maximum scaling capacity.

## Troubleshooting

| Symptom | Investigate | Corrective approach |
|---|---|---|
| SSH timeout | Routes, private access, cloud rules, guest firewall | Restore authorized connectivity |
| SSH permission denied | Username, key selection, authorized keys | Correct account and key configuration |
| Bootstrap incomplete | `cloud-init status --long`, cloud-final logs | Fix configuration or repository access |
| Backend unhealthy | Health path, service listener, firewall | Align health probe with service readiness |
| Disk full | `df -h`, `df -i`, `lsblk` | Identify capacity or inode pressure; plan expansion |
| High CPU | `top`, CPU metrics, request rate | Identify bottleneck before scaling |
| IAM access denied | Identity, resource, policy, audit logs | Grant only necessary permission |
| Prometheus target down | Target address, service status, connectivity | Restore scrape path |
| Grafana no data | Data source, query, time range | Verify Prometheus directly first |
| Backup restore failure | Permissions, integrity, dependencies | Test alternate recovery point and document cause |
| Unexpected bill | Cost breakdown, tags, usage history | Identify charge source and review unused resources |

## Capstone project

Design a highly available Linux web application with a public HTTPS load balancer, private Linux instances across two zones, restricted workload identities, cloud-init bootstrap, protected data storage, monitoring, recovery and cost controls. Implement the web service, monitoring and file recovery locally; cloud deployment is optional and requires an authorized budgeted sandbox.

Deliverables: architecture diagram, network and IAM matrices, cloud-init configuration, dashboard screenshots, recovery test report, monthly cost estimate and operational runbook.

| Assessment | Points |
|---|---:|
| Architecture and network design | 20 |
| Linux configuration and repeatability | 15 |
| Security and identity | 20 |
| Monitoring and troubleshooting | 20 |
| Recovery validation | 15 |
| Cost estimate and documentation | 10 |
| **Total** | **100** |

## Interview preparation

| Question | Model answer |
|---|---|
| What is IaaS? | On-demand infrastructure where the customer manages the guest OS and workloads. |
| Region vs availability zone? | A region is a deployment geography; zones are distinct failure domains within it. |
| VPC vs VPN? | A VPC is a logical network; a VPN is an encrypted connection. |
| Why use private subnets? | To limit direct public reachability and centralize access controls. |
| What is stateful filtering? | Tracking connections so matching return traffic can be allowed automatically. |
| Block vs object storage? | Block storage exposes disk blocks; object storage exposes objects through APIs. |
| What does cloud-init do? | Bootstraps instance configuration from supported datasources and user data. |
| Why verify SSH host keys? | To authenticate the server and detect unexpected identity changes. |
| What is least privilege? | Grant only permissions required for a defined task. |
| Why use workload identity? | To avoid distributing long-lived credentials to applications. |
| L4 vs L7 load balancing? | Transport-level routing versus application-aware routing. |
| What is horizontal scaling? | Increasing or decreasing the number of instances. |
| Why use scaling warm-up? | To allow new capacity to become useful before further decisions. |
| What is a Prometheus exporter? | A component exposing metrics in a scrape-compatible format. |
| What does `up` mean? | Whether the most recent scrape succeeded. |
| Why use `rate()`? | To estimate per-second counter growth while accounting for resets. |
| Prometheus vs Grafana? | Metrics collection/querying versus visualization and dashboarding. |
| RPO vs RTO? | Tolerable data loss in time versus target restoration time. |
| Is replication a backup? | No; unwanted changes can replicate as well. |
| Does a cloud budget stop spending? | Usually not; budgets generally alert unless additional controls are configured. |

## Presentation plan

Suggested duration: 60 minutes. Use the Mermaid diagrams as visual anchors and demonstrate only prepared local resources.

| Minutes | Topic | Presentation activity |
|---|---|---|
| 0–8 | Cloud fundamentals and providers | Explain shared responsibility and service mapping |
| 8–18 | Instances, networking and security groups | Walk through private network architecture |
| 18–28 | Storage, cloud-init, SSH and IAM | Demonstrate bootstrap and guest inspection |
| 28–36 | Load balancing and scaling | Explain health checks and scaling feedback |
| 36–48 | Prometheus and Grafana | Demonstrate metrics and dashboard queries |
| 48–55 | Recovery and costs | Show restore verification and cost estimate |
| 55–60 | Review | Discuss capstone and interview questions |

## Revision checklist

- [ ] Explain IaaS, PaaS, SaaS and shared responsibility.
- [ ] Map core services across AWS, Azure and Google Cloud.
- [ ] Inspect a Linux instance and its storage.
- [ ] Design a private network and least-privilege traffic rules.
- [ ] Validate cloud-init and explain secure SSH access.
- [ ] Distinguish authentication from authorization.
- [ ] Explain load balancing and scaling behavior.
- [ ] Configure a Prometheus scrape target and interpret PromQL.
- [ ] Design a Grafana dashboard with meaningful units.
- [ ] Verify a restore and explain RPO/RTO.
- [ ] Estimate costs and identify budget limitations.
- [ ] Complete the capstone documentation.

## Official references

- [AWS documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure documentation](https://learn.microsoft.com/en-us/azure/)
- [Google Cloud documentation](https://cloud.google.com/docs)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/)
- [OpenSSH manuals](https://www.openssh.com/manual.html)
- [Prometheus documentation](https://prometheus.io/docs/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [AWS pricing calculator](https://calculator.aws/)
- [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Google Cloud pricing calculator](https://cloud.google.com/products/calculator)

---

**Scope and validation:** Examples assume a modern Linux environment, with Debian/Ubuntu used for package installation. Provider behavior, package availability and pricing vary. Commands and links have not been live-tested. Mermaid diagrams render on supported Markdown viewers such as GitHub. All cost figures are hypothetical and exercises are educational rather than production-ready configurations.

**Previous module:** Module 28 — Git and DevOps Fundamentals.
