![Orzujon Ahrorov — Platform engineering, reliability, AI infrastructure](assets/profile-banner.svg)

<p align="center">
  <a href="https://github.com/orzujon/sentinel-ai-platform">Explore Sentinel</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/orzujona/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:ahrorovor@gmail.com">Get in touch</a>
</p>

## Hi, I’m Orzu.

I’m a **platform engineer and Certified Kubernetes Administrator** with a background in financial-services infrastructure. My work spans Kubernetes, OpenShift, Cloud Foundry, operational automation and incident diagnosis.

I like following a system all the way through: the machine, the cluster, the deployment, and what happens when someone actually uses it. My current focus is building the infrastructure that AI workloads need to run well.

## The flagship build → Sentinel

**[Sentinel AI Platform](https://github.com/orzujon/sentinel-ai-platform)** brings four connected engineering projects into one lab:

**Provision VMs → Prepare Linux → Build Kubernetes → Run platform services**

PowerShell provisions Hyper-V guests and verifies their identities. Ansible configures Ubuntu and bootstraps Kubernetes. Terraform manages observability, GPU tooling, vLLM model serving and Holmes investigation services across two independent clusters.

| Explore a layer | Follow the work |
| --- | --- |
| **Machines & trust** | [Hyper-V provisioning and SSH identity](https://github.com/orzujon/sentinel-ai-platform/tree/main/infrastructure/hyperv) |
| **Linux & Kubernetes** | [Ansible preparation, bootstrap and network tests](https://github.com/orzujon/sentinel-ai-platform/tree/main/infrastructure/ansible) |
| **Platform & AI** | [Terraform, Datadog, NVIDIA, vLLM and Holmes](https://github.com/orzujon/sentinel-ai-platform/tree/main/infrastructure/terraform) |

[See the two-cluster architecture →](https://github.com/orzujon/sentinel-ai-platform#the-architecture)

## Tools for the person on call

**[KubeMedic](https://github.com/orzujon/kubemedic)** · A Python CLI for read-only Kubernetes pod diagnostics. Inspect failures, collect evidence and identify the next investigation step.

**[OpsField](https://github.com/orzujon/platform-troubleshooting-hub)** · An interactive troubleshooting workbench for Linux, networking and Kubernetes, with decision trees, runbooks and incident practice. [Open the workbench →](https://orzujon.github.io/platform-troubleshooting-hub/)

## Experience behind the builds

- **Platform operations:** OpenShift and Cloud Foundry environments, including an OpenShift 3-to-4 migration programme.
- **Automation:** Ruby and Concourse workflows connecting operational requests to tested tasks.
- **Incident diagnosis:** tracing application and routing failures through logs, deployment state and monitoring.
- **Teamwork:** helping junior engineers investigate problems and build sound operational habits.

## On the workbench next

**Shared GPU workloads** — measuring how multiple workloads can use the same GPU effectively.

**aorzu.com** — a planned interactive tour of the AI infrastructure, its build process and engineering decisions.

---

**Let’s build dependable platforms.** Open to Platform Engineering, SRE and AI Infrastructure roles in the UK and internationally.

[LinkedIn](https://www.linkedin.com/in/orzujona/) · [Email](mailto:ahrorovor@gmail.com) · [More projects](https://github.com/orzujon?tab=repositories)
