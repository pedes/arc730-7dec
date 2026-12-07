# ADR-001: Use Standalone Mule Runtime (Hybrid, Runtime Manager-managed) Instead of Anypoint Runtime Fabric

| Field | Value |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-07 |
| **Deciders** | Integration Architecture, Infrastructure/Platform Ops, Security, Enterprise Architecture |
| **Scope** | Deployment model for Mule 4 applications on customer-controlled infrastructure |

> **Assumptions.** Environment details were not available, so the drivers below are the ones that most commonly justify Standalone. Check each one against reality. If a driver is false, the decision weakens (see *Revisit Triggers*).

---

## 1. Context

We need to deploy Mule 4 applications (APIs and integrations) on infrastructure we control. The reasons are on-prem connectivity, data residency and latency to systems of record. The control plane stays Anypoint Platform (Runtime Manager, API Manager, Exchange, Monitoring).

Two self-hosted options were evaluated:

1. **Standalone Mule runtime.** Mule EE is installed on VMs or bare metal and registered with Runtime Manager through the Runtime Manager agent. It can be run as individual servers, server groups or a Mule cluster.
2. **Anypoint Runtime Fabric (RTF).** Mule runtimes run as containers on Kubernetes (EKS, AKS, GKE, OpenShift or self-managed). An RTF agent and ingress are managed through Runtime Manager.

(CloudHub 1.0 and CloudHub 2.0 were excluded up front because of the connectivity and residency constraints.)

## 2. Decision Drivers

| # | Driver | Weight |
|---|---|---|
| D1 | The organisation has no production-grade Kubernetes platform or SRE capacity, and the Mule team shouldn't have to own one | High |
| D2 | Proximity to on-prem systems (DB, MQ, mainframe, SFTP, legacy SOAP) with predictable low latency and static network paths | High |
| D3 | Existing VM operations tooling (Ansible/Puppet, CMDB, patching, backup, monitoring, change management) | High |
| D4 | Mule features that depend on clustering: shared VM queues, shared Object Store, primary-node-only polling and schedulers | Medium |
| D5 | Regulatory or audit requirement for a fixed, auditable host-level footprint (OS hardening baselines, HSM, local key stores) | Medium |
| D6 | Moderate application count and predictable load, so there is no need for bin-packing or elastic scaling | Medium |
| D7 | Time-to-value and delivery risk for the first release | High |
| D8 | Total cost of ownership over 3 years | Medium |

## 3. Options Considered

### Option A: Standalone Mule runtime (chosen)
Mule EE on hardened Linux VMs, managed through Runtime Manager (hybrid). Dev and Test run on single servers or server groups. Production runs as a Mule cluster per site, fronted by an external load balancer.

### Option B: Runtime Fabric on self-managed Kubernetes (rejected for now)
A container-based model with per-app isolation and rolling deployments, but it requires a Kubernetes platform.

### Option C: Runtime Fabric on VMs/bare metal appliance (rejected)
This variant relies on an appliance-style distribution that carries its own lifecycle risk. Verify MuleSoft's current support and deprecation notices before considering it.

## 4. Decision

**We will deploy Mule applications on Standalone Mule runtime servers, managed through Anypoint Runtime Manager (hybrid), with clustered production nodes and an external load balancer.**

RTF remains a future option. The decision is revisited when the triggers in section 8 are met. Applications are built to be **runtime-portable** (see section 7) so that migration is a redeployment, not a rewrite.

## 5. Pros and Cons

### 5.1 Pros of Standalone (why we choose it)

| Pro | Detail |
|---|---|
| **No Kubernetes dependency (D1)** | There is no cluster to build, secure, upgrade or staff. This removes the largest source of delivery and operating risk. |
| **Fits existing operating model (D3)** | It uses the existing VM provisioning, patching, backup, monitoring and ITSM processes. Operations teams already know how to run it. |
| **Native Mule clustering (D4)** | Cluster nodes share VM queues and Object Store state, and only one node runs sources such as schedulers and pollers. Apps that rely on these semantics port with no redesign. |
| **Network determinism (D2)** | Fixed hosts and IPs make firewall rules, allow-lists, mTLS and DB/MQ ACLs simple and auditable. There are no overlay-network or ingress surprises. |
| **Host-level control (D5)** | We control OS hardening (CIS), local key stores, HSM integration, disk encryption and log retention, which makes audit evidence straightforward. |
| **Faster first delivery (D7)** | Install, register and deploy takes days. A Kubernetes platform plus RTF onboarding takes months. |
| **Predictable licensing and capacity (D6/D8)** | vCores are allocated per runtime or app, and capacity planning is static and easy to explain to finance. |
| **Simple troubleshooting** | Mule logs and thread dumps are on the box, and there are no pod restarts or evictions to confuse root cause analysis. |
| **Full Runtime Manager visibility** | The Runtime Manager agent gives deployment, monitoring, alerts and API Manager policy enforcement from the same control plane as RTF or CloudHub. |

### 5.2 Cons of Standalone (what we accept)

| Con | Detail | Mitigation |
|---|---|---|
| **Customer owns OS and runtime patching** | Mule runtime and JVM upgrades are manual rollouts per node. | Automate with Ansible and rolling cluster upgrades. Keep a patch calendar aligned to the MuleSoft release cadence. |
| **Weaker app isolation** | Multiple apps share a JVM, so a noisy neighbour or memory leak can affect others. | Use server groups and dedicated runtimes for critical or heavy APIs. Set per-app limits and have the standard design review check resource use. |
| **Coarse, manual scaling** | Capacity comes from adding VMs or nodes, not from replicas in seconds. | Size to the peak plus headroom and pre-provision a warm spare node. Use predictive capacity reviews. |
| **No built-in zero-downtime rolling deploys per app** | The cluster supports rolling restarts but it is less granular than Kubernetes. | Rolling node-by-node deploys behind the load balancer with health checks and connection draining. |
| **HA and DR are our design** | Clusters need low-latency, same-network nodes and cannot stretch across data centres. | Run independent clusters per site behind a global load balancer, with an active/active or active/passive pattern and replicated configuration. |
| **Cluster size limits** | A cluster is capped at a small node count (documented as 8 at the time of writing, so verify). | Segment by domain or criticality into multiple clusters. |
| **Infrastructure over-provisioning** | VMs are sized for peak and sit under-used, so utilisation is lower than with container bin-packing. | Right-size with Monitoring data and revisit the footprint annually. |
| **Less cloud-native alignment** | The model doesn't match the target direction if the enterprise is standardising on Kubernetes. | Keep apps container-ready, avoid host-specific coupling, and set an explicit revisit trigger. |
| **Environment drift risk** | Hand-built servers drift without discipline. | Treat servers as code (images, config management) and run drift detection. |

### 5.3 What RTF would give us that we are forgoing

Container-level isolation per app, replica-based scaling, rolling updates and rollbacks, better resource bin-packing, per-app runtime version pinning, and alignment with an enterprise Kubernetes strategy. We accept these trade-offs because the drivers in section 2 (especially D1, D3 and D7) outweigh them today.

## 6. Consequences

### Positive
- Lowest-risk, fastest path to production, using skills and tooling we already have.
- Mule semantics (cluster-shared state and primary-node sources) work as documented, so there are fewer behavioural surprises.
- Simple, auditable network and security posture.

### Negative
- Higher day-2 operational effort per node (patching, capacity, DR failover runbooks).
- Capacity changes are slower and lumpier.
- Utilisation is lower than a well-run Kubernetes platform.
- Potential future migration cost if the enterprise standardises on Kubernetes.

### Implications by domain

| Domain | Implication |
|---|---|
| **Operations** | A runbook set is needed for install, upgrade, node replacement, cluster re-join and failover. Define ownership between the Mule platform team and infrastructure ops. |
| **Infrastructure** | Standard hardened Linux image, dedicated service account, JVM sizing standards and per-environment network zones. |
| **HA / DR** | Production cluster with 2 or more nodes per site, an external load balancer with health checks and connection draining, and a second site for DR. Recovery objectives (RTO/RPO) must be set explicitly. |
| **CI/CD** | Mule Maven Plugin or the Anypoint CLI/Platform APIs deploy to Runtime Manager target servers, server groups or clusters. Pipelines promote the same artifact across environments. |
| **Observability** | Anypoint Monitoring through the agent, plus forwarding logs and metrics to the enterprise stack (Splunk, ELK or Datadog). Alerts cover heap, thread pool, CPU and queue depth. |
| **Security** | CIS-hardened OS, TLS everywhere, secure properties and secrets via vault, restricted outbound to the control plane only, and API Manager policies enforced in the runtime. |
| **Licensing / Cost** | vCores are allocated per runtime or app, and the license footprint is tracked per server group. Infrastructure CAPEX/OPEX is ours, with no Kubernetes platform cost. |
| **Team / Skills** | Linux, JVM tuning and Mule clustering skills are needed. No Kubernetes expertise is required. |
| **Governance** | Apps follow a runtime-portability standard. Isolation, sizing and criticality tiering is a mandatory design-review item. |

## 7. Guardrails to Preserve Optionality (keeps migration cheap)

1. **No host-specific coupling:** externalise configuration through properties, with no hard-coded paths or hostnames.
2. **Stateless by default:** avoid relying on local disk, and treat cluster-shared VM queues and Object Store as an explicit, documented design choice.
3. **12-factor configuration** and secrets from a vault.
4. **Build once, deploy anywhere:** the same artifact runs on Standalone and RTF.
5. **Don't rely on primary-node-only behaviour without a documented alternative** (for example, idempotent processing or an external scheduler), because replica-based runtimes handle sources differently.
6. **Tag apps with criticality tier** and keep isolation boundaries explicit, so they can be regrouped.

## 8. Revisit Triggers

Reopen this ADR if any of the following becomes true:
- The enterprise Kubernetes platform becomes production-ready with a funded platform team and a mandate to host middleware.
- The application count or load growth makes VM sprawl and utilisation unacceptable, or elastic scaling becomes a requirement.
- Patching and upgrade effort exceeds an agreed operational threshold.
- Per-app isolation incidents (noisy neighbour) recur despite server-group segmentation.
- MuleSoft announces a licensing, feature or lifecycle change that favours or penalises either model.
- On-prem dependencies are retired and workloads can move to CloudHub 2.0.

## 9. Anticipated Objections and Rebuttals (the defence)

| Objection | Response |
|---|---|
| *"Standalone is legacy; everything is going to containers."* | Standalone is fully supported and managed through the same Anypoint control plane. Choosing it avoids funding a Kubernetes platform just to host a modest number of APIs. The guardrails in section 7 keep the path to RTF open. |
| *"No auto-scaling means outages under load."* | Workloads are predictable (D6). We size for peak with headroom and a warm spare. Elasticity has a cost that we're choosing not to pay yet. |
| *"Poor isolation between apps."* | Server groups and dedicated runtimes for critical APIs give isolation at the VM level. Container isolation isn't needed for every API. |
| *"More operational toil."* | Real, but offset by automation and the use of existing operations processes. The alternative is a new Kubernetes operating model, which carries more toil and more risk. |
| *"RTF gives zero-downtime deploys."* | A clustered Standalone with a load balancer and connection draining gives zero-downtime rolling deploys at the node level, which is sufficient for our SLAs. |
| *"We'll have to migrate later."* | Possibly, and the cost is bounded because apps are portable by design. Migrating later, with a mature Kubernetes platform in place, is lower risk than adopting RTF now. |

## 10. Open Items to Validate Before Approval

- [ ] Confirm D1 to D8 against actual organisational facts, especially Kubernetes readiness and the existing VM operating model.
- [ ] Confirm current vCore entitlement, and whether it differs between deployment models in our contract.
- [ ] Confirm the current maximum cluster size, cluster network requirements and the supported Mule runtime and JVM matrix in the MuleSoft docs.
- [ ] Verify the RTF feature differences that affect our apps (VM queues, Object Store, schedulers and primary-node behaviour across replicas), and the lifecycle status of RTF on VMs/bare metal.
- [ ] Define RTO/RPO per tier and agree the DR topology.
- [ ] Agree the patching cadence and ownership split between the Mule team and infrastructure ops.
