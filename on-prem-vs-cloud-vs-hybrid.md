# On-Premises, Cloud and Hybrid Infrastructure

> A technical learning guide exploring how enterprise infrastructure is designed, connected, secured, operated and evaluated.

## Table of contents

- [1. Infrastructure fundamentals](#1-infrastructure-fundamentals)
- [2. On-premises architecture](#2-on-premises-architecture)
- [3. Cloud architecture](#3-cloud-architecture)
- [4. Hybrid architecture](#4-hybrid-architecture)
- [5. Networking and connectivity](#5-networking-and-connectivity)
- [6. Security and access management](#6-security-and-access-management)
- [7. Availability and disaster recovery](#7-availability-and-disaster-recovery)
- [8. Cost and operational responsibilities](#8-cost-and-operational-responsibilities)
- [9. DevOps and observability](#9-devops-and-observability)
- [10. Practical architecture scenario](#10-practical-architecture-scenario)
- [11. Hands-on learning roadmap](#11-hands-on-learning-roadmap)
- [12. Key takeaways and further reading](#12-key-takeaways-and-further-reading)
- [13. Real-world company case studies](#13-real-world-company-case-studies)
- [14. Which industries may prefer which setup?](#14-which-industries-may-prefer-which-setup)
- [15. How to choose: workload placement framework](#15-how-to-choose-workload-placement-framework)

## 1. Infrastructure fundamentals

Infrastructure provides the compute, storage, networking and supporting services required to run applications.

| Model | Description | Typical use case |
| --- | --- | --- |
| On-premises | Infrastructure operated in facilities controlled by the organization | Local processing, specialized hardware, predictable workloads |
| Public cloud | Resources and services provisioned through a cloud provider | Variable demand, rapid provisioning, managed services |
| Hybrid cloud | Integrated on-premises and cloud environments | Gradual migration, workload placement, local data processing |

Virtualization and containers can be used in any of these models. Cloud is not simply virtualization: it generally adds on-demand self-service, resource pooling, elasticity and metered usage. A private cloud can also be built on premises.

## 2. On-premises architecture

An organization manages physical servers, networking, storage, power, cooling and the software stack, either directly or through service partners.

```mermaid
flowchart TD
    U[Users] --> F[Firewall]
    F --> L[Load balancer]
    subgraph DC[On-premises data center]
        L --> A[Application server / VM 1]
        L --> B[Application server / VM 2]
        A --> D[(Database)]
        B --> D
        D --> S[Backup storage]
    end
```

Core components:

- **Compute:** physical servers, hypervisors and virtual machines.
- **Storage:** direct-attached storage, NAS, SAN or distributed storage.
- **Networking:** routers, switches, VLANs, firewalls and load balancers.
- **Supporting services:** DNS, directory services, monitoring and backup systems.

Advantages include direct hardware control, customization and local connectivity. Challenges include capacity planning, procurement lead times, hardware lifecycle management and responsibility for physical resilience.

Scaling may be vertical (adding CPU or memory) or horizontal (adding nodes). Both depend on available capacity and application design.

## 3. Cloud architecture

Public cloud platforms offer infrastructure and managed services through APIs and consoles. Examples include AWS, Microsoft Azure and Google Cloud.

```mermaid
flowchart TD
    U[Users] --> DNS[DNS]
    DNS --> LB[Public load balancer]
    subgraph VPC[Virtual network across availability zones]
        LB --> A[Private application tier A]
        LB --> B[Private application tier B]
        A --> D[(Private database)]
        B --> D
    end
    D --> BK[Backup service]
```

| Capability | AWS example | Azure example | Google Cloud example |
| --- | --- | --- | --- |
| Compute | EC2 | Virtual Machines | Compute Engine |
| Virtual network | VPC | Virtual Network | VPC |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Managed relational database | RDS | Azure SQL Database | Cloud SQL |
| Managed Kubernetes | EKS | AKS | GKE |

These services are broadly comparable by capability, not identical in configuration or features.

Service models:

- **IaaS:** the provider manages physical infrastructure; the customer manages items such as guest OS and applications.
- **PaaS:** the provider also manages more of the runtime/platform, reducing operational burden.
- **SaaS:** the provider operates the application; customers still manage their access, data and configurations as applicable.

Cloud enables elastic provisioning, but applications must be designed for scaling. Managed services reduce some maintenance rather than eliminating operations entirely.

## 4. Hybrid architecture

Hybrid infrastructure integrates local systems and cloud resources to satisfy different workload requirements.

```mermaid
flowchart LR
    U[Users] --> LB[Cloud load balancer]
    subgraph C[Cloud network]
        LB --> APP[Application tier]
        APP --> CG[Cloud VPN gateway]
    end
    CG <-->|Encrypted site-to-site VPN| OG
    subgraph O[On-premises network]
        OG[VPN gateway / firewall] --> API[Internal API]
        API --> DB[(Local database)]
    end
```

This is a conceptual topology, not a production deployment blueprint. A production design would also address redundant gateways, routing, identity, monitoring, capacity and failure modes.

Common use cases include gradual cloud migration, local processing, extending capacity and disaster recovery. Hybrid setups introduce additional connectivity dependencies, cross-environment identity management, troubleshooting and governance requirements.

## 5. Networking and connectivity

| Concept | Role |
| --- | --- |
| IP addressing and CIDR | Define non-overlapping network ranges and subnet boundaries |
| VLAN / subnet | Separate network segments; these concepts operate at different layers |
| Routing | Determine paths between networks |
| Firewall / security group | Restrict permitted traffic |
| DNS | Resolve service names across environments |
| Load balancer | Distribute traffic across healthy service instances |
| NAT | Translate addresses, commonly for outbound connectivity |
| VPN | Encrypt traffic between networks over an underlying connection |
| Private connectivity | Establish dedicated or private network paths, subject to provider and circuit design |

Example addressing plan (illustrative):

| Network | CIDR |
| --- | --- |
| On-premises | `10.10.0.0/16` |
| Cloud | `10.20.0.0/16` |
| Cloud public tier | `10.20.1.0/24` |
| Cloud application tier | `10.20.2.0/24` |
| Cloud data tier | `10.20.3.0/24` |

A site-to-site VPN can connect the networks. Dedicated connectivity options include AWS Direct Connect, Azure ExpressRoute and Google Cloud Interconnect. Private connectivity is not automatically end-to-end encrypted; evaluate encryption separately.

For successful connectivity, check address overlap, forward and return routes, firewall rules, DNS resolution, tunnel availability and network latency. Do not expose databases publicly just to simplify integration.

## 6. Security and access management

Security is a shared responsibility in the cloud, with the exact split depending on the service and provider. On premises, organizations generally retain broader operational responsibility.

Important controls in all environments:

- Least-privilege identity and access management (IAM), MFA and role-based access.
- Network segmentation and narrowly scoped traffic rules.
- Encryption in transit and at rest, with appropriate key management.
- Secrets management instead of credentials in source code or configuration repositories.
- Vulnerability management, patching and centralized audit logs.
- Data classification, retention and residency requirements.
- Tested incident response and recovery procedures.

Direct ownership of infrastructure does not automatically make it more secure. The effectiveness of security depends on architecture, configuration, monitoring and operational practices.

## 7. Availability and disaster recovery

High availability (HA) minimizes interruptions during component failures. Disaster recovery (DR) restores services after a significant disruption. Backups are a recovery mechanism, not a complete HA or DR strategy.

| Term | Meaning |
| --- | --- |
| RTO | Target maximum time to restore a service |
| RPO | Target maximum acceptable data loss, measured in time |
| Redundancy | Duplicate components to reduce single points of failure |
| Failover | Switch to a healthy system when the primary system fails |

For example, a service with an RTO of one hour and an RPO of 15 minutes should be designed and tested to recover within an hour with no more than 15 minutes of lost data under the defined disaster scenario.

On premises, consider independent power, network paths, clustering and off-site recovery. In cloud environments, consider multiple availability zones, backups, and cross-region recovery where the risk and requirements justify it. Hybrid designs can combine these approaches.

Test restores and failover regularly. Replication alone does not protect against every failure, including accidental deletion or corruption.

## 8. Cost and operational responsibilities

| Dimension | On-premises | Public cloud | Hybrid |
| --- | --- | --- | --- |
| Financial model | Often capital investment plus recurring operating costs | Often operating costs, with usage and commitments | Combination |
| Provisioning | Depends on installed capacity and procurement | Often API-driven and rapid | Depends on integration and capacity |
| Scaling | Physical capacity and automation | Quotas, service limits and application architecture | Both sets of constraints |
| Physical maintenance | Organization or contracted operator | Provider | Split |
| Cost risks | Idle capacity, refresh cycles, staffing | Idle resources, data transfer, usage growth | Duplicate tooling and cross-environment costs |

Compare total cost of ownership (TCO) over the same period and service requirements:

- On-premises: hardware, licenses, facilities, energy, staffing, support, networking, refresh and recovery.
- Cloud: compute, storage, requests, data transfer, support, licenses, staffing and recovery.
- Hybrid: costs from both environments plus integration, connectivity and operational overhead.

Cloud is not automatically cheaper, and on-premises is not automatically more economical for steady demand. The answer depends on utilization, service levels, staffing, commitments and lifecycle assumptions.

## 9. DevOps and observability

Consistent engineering practices can simplify operations across environments:

| Practice | Examples |
| --- | --- |
| Infrastructure as Code | Terraform, OpenTofu, provider-native templates |
| Configuration management | Ansible |
| Containers and orchestration | Docker, Kubernetes |
| CI/CD | GitHub Actions, Jenkins |
| Monitoring and logging | Prometheus, Grafana, OpenTelemetry, provider-native services |

These are example tools, not required components. Use version-controlled configuration, reviewed infrastructure changes, secure CI/CD credentials, alerting and documented rollback procedures. Protect infrastructure state files because they may contain sensitive information.

## 10. Practical architecture scenario

Consider a hypothetical enterprise with a local database, a customer-facing application and variable web traffic. Assume the database must remain local due to a documented organizational requirement, while the application can run in the cloud.

A possible hybrid design:

1. Host a horizontally scalable application in private cloud subnets behind a load balancer.
2. Connect cloud and on-premises networks through a redundant private or encrypted connection.
3. Expose a restricted internal API for data access instead of broadly opening database connectivity.
4. Apply least-privilege access, TLS, audit logging and centralized monitoring.
5. Define and test backup, restore, connectivity failure and application recovery procedures.

Trade-offs: cloud scaling does not remove the bottleneck of a local database or network link. Cross-environment calls may increase latency. A connectivity outage could interrupt the application even if all cloud instances are healthy.

Evaluate caching where permitted, request timeouts, back-pressure, failure isolation, capacity tests and alternatives such as moving the application closer to its data. If the locality requirement changes, revisit the workload placement decision.

## 11. Hands-on learning roadmap

The following labs are proposed exercises, not claims of completed work.

- [ ] Create two local virtual machines or containers and document their network configuration.
- [ ] Deploy a small test application behind a reverse proxy.
- [ ] Build a cloud virtual network with public and private subnets.
- [ ] Deploy a test workload and restrict inbound access.
- [ ] Model or implement a site-to-site VPN in an authorized lab environment.
- [ ] Verify private connectivity, routing and DNS; record troubleshooting observations.
- [ ] Automate a small deployment using Infrastructure as Code.
- [ ] Configure metrics and logs; test an alert and a backup restore.
- [ ] Compare measured latency, estimated costs and operational effort.
- [ ] Record architecture diagrams, configurations with secrets removed, results and lessons learned.

Use a sandbox environment, set cloud budgets/alerts, check service charges and remove resources when finished. Budget alerts may not stop spending automatically. Never commit credentials, private keys, production data or employer-specific infrastructure details to a public repository.

## 12. Key takeaways and further reading

Infrastructure decisions should start with workload requirements: security, data locality, performance, availability, recovery objectives, cost, operational skills and growth expectations. Choose the simplest architecture that meets those requirements, and reassess when they change.

Discussion question: If an enterprise has steady database workloads but unpredictable application demand, how would you decide whether to use on-premises, cloud or hybrid infrastructure?

### Official documentation for further learning

- [NIST definition of cloud computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [Google Cloud Architecture Center](https://cloud.google.com/architecture)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)

## 13. Real-world company case studies

These examples describe publicly documented workloads, not an inventory of every system each company operates. Infrastructure strategies can change over time. Sources include company disclosures and vendor case studies; vendor-reported outcomes should not be treated as independent benchmarks.

| Company | Documented approach | Business and technical rationale |
| --- | --- | --- |
| Netflix | AWS application infrastructure and dedicated Open Connect CDN | Elastic compute, global capacity and efficient video delivery near viewers |
| 37signals (Basecamp and HEY) | Self-managed servers in colocation facilities | Long-term cost efficiency for established workloads and an experienced operations team |
| Dropbox | Custom-built storage infrastructure plus public cloud | Storage efficiency at very large scale, hardware customization and selective use of cloud services |
| BMW Group | Public cloud migration for selected workloads | Global data access, scaling and reliability for data analytics and connected vehicle services |
| JPMorgan Chase | Private data centers, colocation and public cloud | Diverse workload requirements and a diversified infrastructure portfolio |
| Siemens Electronics Factory Erlangen | Cloud-to-edge machine learning workflow | Cloud model training combined with local shop-floor inference and operations |

### Netflix: cloud elasticity and dedicated content delivery

Netflix announced the completion of its cloud migration in 2016. Its application platform uses AWS for compute, storage and networking, while video delivery relies on the dedicated Open Connect CDN. Appliances deployed in ISP networks and interconnection facilities place content closer to viewers.

**Lesson:** A cloud-led business can still benefit from specialized physical infrastructure for a workload with different performance and network requirements.

Sources: [Netflix cloud migration](https://about.netflix.com/en/news/completing-the-netflix-cloud-migration), [Netflix cloud efficiency](https://netflixtechblog.com/cloud-efficiency-at-netflix-f2a142955f83), [Open Connect appliances](https://openconnect.netflix.com/en/appliances).

### 37signals: cloud repatriation

37signals moved Basecamp, HEY and other applications onto its own hardware beginning in 2023. Its servers are hosted in colocation facilities rather than necessarily being located in its own office or buildings. The company reported that its workload profile and existing operational expertise made self-managed hardware financially attractive.

**Lesson:** Compare multi-year cost and operational effort before assuming that consumption-based pricing is always cheaper. The economics of this company cannot automatically be applied to another organization.

Sources: [37signals cloud exit](https://basecamp.com/cloud-exit), [Company discussion of cloud costs](https://37signals.com/podcast/leaving-the-cloud-part-2/), [Trust center](https://37signals.com/trust).

### Dropbox: hybrid at storage scale

Dropbox developed Magic Pocket to support its storage requirements and operates custom servers in colocation facilities. Its infrastructure also uses AWS for selected storage and service needs. Custom infrastructure gives it opportunities to tune hardware for its own workload, while cloud services support other engineering requirements.

**Lesson:** Workload placement can differ inside one organization. The benefits of specialized storage hardware are not necessarily transferable to smaller companies.

Sources: [Magic Pocket](https://dropbox.tech/infrastructure/magic-pocket-infrastructure), [Infrastructure efficiency](https://dropbox.tech/infrastructure/improving-infrastructure-efficiency-for-growing-demand-in-the-age-of-ai), [Dropbox SEC filing](https://investors.dropbox.com/node/14466/html).

### BMW: selected cloud migrations

BMW migrated its data lake to AWS and decided in 2019 to move its ConnectedDrive backend to AWS. Published AWS customer stories describe scalability, performance and reliability as goals. These examples do not establish that all BMW factory or enterprise workloads run in public cloud.

**Lesson:** Modernize individual systems according to their requirements rather than treating migration as an all-or-nothing decision.

Sources: [BMW on AWS](https://aws.amazon.com/solutions/case-studies/bmw/), [ConnectedDrive migration case study](https://aws.amazon.com/solutions/case-studies/bmw-group-migration/). These are vendor-published case studies.

### JPMorgan Chase: diversified enterprise infrastructure

A 2021 interview with its global CIO described an architecture combining on-premises and multiple public clouds. Subsequent reporting in 2025 described private data centers, colocation facilities and hyperscaler deployments. This does not imply that banking workloads must remain on premises or that any particular sensitive dataset is hosted in a specific environment.

**Lesson:** Large regulated businesses may need different deployment models for different systems. Evaluate applicable jurisdiction, outsourcing requirements, resilience, auditability and data handling for each workload.

Sources: [CIO interview](https://www.thestack.technology/lori-beer-global-cio-jpmorgan-interview/), [Infrastructure strategy reporting](https://www.ciodive.com/news/jpmorgan-chase-infrastructure-cio-ai-compute-strategy/738662/).

### Siemens: industrial cloud and edge

A published factory case study describes training machine learning models with AWS and deploying them locally with Siemens Industrial Edge. A related architecture pattern uses local preprocessing and buffering before sending industrial data to the cloud.

**Lesson:** Local execution can support time-sensitive or connectivity-dependent operations, while cloud services support centralized model development and analytics. Safety-critical control should be designed around its validated timing and safety requirements, not assumed safe merely because it runs locally.

Sources: [Factory case study](https://aws.amazon.com.cdn.amazon.com/partners/success/siemens-electronics-factory-erlangen-siemens/), [Siemens OT-to-IT architecture](https://www.siemens.com/en-us/content/architecture-hub/aws-ot-it-integration/).

## 14. Which industries may prefer which setup?

The following are illustrative workload patterns, not claims that all companies in an industry follow a particular strategy.

| Organization or workload | Candidate architecture | Why / caveat |
| --- | --- | --- |
| Early-stage SaaS startup | Cloud-first | Quick launch, limited infrastructure staffing, uncertain demand; revisit unit economics as usage grows |
| E-commerce platform | Cloud or hybrid | Seasonal peaks and elastic web tiers; database capacity and dependency limits still matter |
| Established SaaS with steady usage | Cloud or self-managed | Compare sustained utilization, staffing, availability and multi-year cost |
| Banks and insurers | Hybrid, cloud or private infrastructure | Regulatory and risk requirements differ by workload and jurisdiction |
| Hospitals and clinics | Hybrid or approved cloud | Local availability of critical services, privacy and integration; cloud may also meet requirements |
| Manufacturing plants | Local/edge plus cloud | Local response and outage tolerance, with centralized analytics and fleet management |
| Research and AI workloads | Cloud, dedicated hardware or hybrid | GPU availability, utilization, data movement, queue times and time to results |
| Government and defense | Approved cloud, private infrastructure or hybrid | Accreditation, classification and sovereignty requirements; some workloads may have isolation mandates |

## 15. How to choose: workload placement framework

### Start with hard constraints

- What data residency, contractual, regulatory and security requirements apply? Can the candidate environment demonstrate compliance?
- What are the maximum acceptable latency, jitter and outage duration? Must the service operate without internet connectivity?
- Is specialized hardware or an existing system required? What dependencies must remain close together?

Remove options that cannot satisfy mandatory requirements. A private network or on-premises location alone does not guarantee security, and public cloud does not automatically violate data residency requirements.

### Evaluate economics and operational readiness

| Factor | Cloud is often attractive when... | Self-managed infrastructure is often attractive when... |
| --- | --- | --- |
| Demand | Traffic varies significantly or growth is uncertain | Utilization is stable and sustained |
| Provisioning | Capacity is needed quickly | Procurement lead times are acceptable |
| Engineering | Managed services reduce operational work | Teams have the necessary operating skills and support |
| Latency | Cloud region and network meet service objectives | Processing must be close to local devices or datasets |
| Cost | Flexibility offsets usage charges | Fully loaded long-term costs are demonstrably lower |
| Customization | Standard services satisfy requirements | Specialized hardware or deep platform control is needed |
| Recovery | Regional services help implement a tested DR design | Independent facilities and recovery capacity are available |
| Exit strategy | Portability risk is acceptable or mitigated | Hardware lifecycle and facility dependency are acceptable |

```mermaid
flowchart TD
    A[Define workload and business requirements] --> B{Mandatory local or isolation requirement?}
    B -->|Yes| C[Evaluate local or approved dedicated infrastructure]
    B -->|No| D{Variable demand or rapid delivery needed?}
    D -->|Yes| E[Evaluate public cloud]
    D -->|No| F[Compare cloud and self-managed cost and skills]
    C --> G{Do different components need different environments?}
    E --> G
    F --> G
    G -->|Yes| H[Evaluate hybrid and integration overhead]
    G -->|No| I[Choose simplest qualifying architecture]
    H --> J[Test security, resilience, performance and cost]
    I --> J
    J --> K[Document decision and review periodically]
```

### Illustrative three-year total cost of ownership (TCO)

Assume two designs satisfy the same availability, capacity, security and recovery requirements. The following values are invented solely to demonstrate the calculation; they are not actual company costs, provider quotes or market rates. Amounts are in USD.

| Cost over 36 months | Cloud | Self-managed / colocation |
| --- | ---: | ---: |
| Initial setup and migration | 10,000 | 15,000 |
| Hardware purchase | 0 | 90,000 |
| Compute, storage and traffic charges | 180,000 | 0 |
| Facilities, power and connectivity | 0 | 45,000 |
| Operations staffing allocation | 60,000 | 90,000 |
| Backup, software and support | 24,000 | 30,000 |
| **Total** | **274,000** | **270,000** |

The difference is only $4,000 over three years in this hypothetical example. Higher staffing needs, extra hardware, cloud discounts, changing traffic patterns or migration costs could reverse the result. This simplified nominal calculation omits discounting, taxes, financing and residual hardware value. Include those, capacity headroom and disaster recovery costs in a real business case.

Measure cost per request, transaction, GB stored or customer served. Compare low, expected and peak demand scenarios and validate them with a representative test. Hybrid costs must include both environments and connectivity, duplicated tooling and cross-environment operations.

### Practical discussion scenario

A mature SaaS company has stable baseline traffic but unpredictable seasonal peaks. It already operates a data center and its public cloud bill is rising. Should it repatriate workloads?

1. Measure utilization, traffic shape, egress, cloud discounts and managed service dependencies.
2. Establish SLOs, security controls and recovery objectives for both designs.
3. Compare the cost of retaining cloud, optimizing cloud, self-managed infrastructure and a hybrid design.
4. Pilot the candidate approach and test failure recovery and rollback.
5. Choose based on measured outcomes, not the technology label.

Hybrid is an option, not an automatic compromise: cloud bursting requires compatible application design, spare connectivity, data synchronization and operational readiness.

**Discussion question:** If a stable workload is cheaper on dedicated hardware but the cloud enables faster feature delivery, how would you measure the value of each trade-off?


---

*Learning notes and conceptual examples. The architectures are illustrative, and no deployment or performance measurement is claimed. Update this document with your own verified lab results as you progress.*
