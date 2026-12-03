# DevSecOps & Cloud Engineering Journey

A 6-month (supposedly) hands-on engineering roadmap focused on building, automating, and securing cloud-native infrastructure. This repository documents practical labs, Infrastructure as Code (IaC) templates, CI/CD security pipelines, and production-grade configurations bridging **DevOps / Cloud Engineering** and **SecOps / Cloud Security**.

---

## Background & Baseline Stack

* **Core Foundations:** Linux administration, Bash scripting, Python automation, TCP/IP networking, traffic analysis (Wireshark, Nmap).
* **Certifications (Current):** Cisco CCNA (Intro to Networks), Cisco CyberOps Associate, Cisco Ethical Hacker.
* **Target Stack:** Docker, GitHub Actions, AWS, Terraform, Ansible, Kubernetes, Helm, Prometheus, Grafana, Trivy.

---

## Roadmap & Repository Structure

Each directory contains self-contained lab files, architecture notes, and a dedicated `README.md` with module-specific tasks.

| Month | Module & Directory | Focus Areas (DevOps + SecOps) | Status |
| :--- | :--- | :--- | :--- |
| **01** | [`01-docker-hardening`](./01-docker-hardening) | Multi-stage builds, Docker Compose, non-root containers, image minimization | In Progress |
| **02** | [`02-cicd-devsecops`](./02-cicd-devsecops) | GitHub Actions, automated testing, SAST/SCA, Trivy vulnerability scanning | Planned |
| **03** | [`03-aws-cloud-security`](./03-aws-cloud-security) | IAM least-privilege, VPC network isolation, EC2, RDS, S3 security | Planned |
| **04** | [`04-iac-terraform-ansible`](./04-iac-terraform-ansible) | Terraform modules & state management, Ansible server hardening | Planned |
| **05** | [`05-kubernetes-helm`](./05-kubernetes-helm) | K8s architecture, Helm charts, Ingress, RBAC, NetworkPolicies | Planned |
| **06** | [`06-observability-secops`](./06-observability-secops) | Prometheus & Grafana monitoring, centralized logging, SIEM basics | Planned |

* Additional documentation: [`TROUBLESHOOTING.md`](./TROUBLESHOOTING.md) — log of real configuration issues, root causes, and fixes encountered during labs.

---

## Weekly Engineering Log

| Week | Focus Area | Key Deliverable / Milestone |
| :--- | :--- | :--- |
| **03.12.2026** | Repository setup & Docker basics | Initialized monorepo structure and containerized first Python service |
| **Week 02** | *Upcoming* | *Multi-stage builds & container hardening* |
