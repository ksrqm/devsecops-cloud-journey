# DevSecOps & Cloud Engineering Journey

A 6-month, hands-on learning roadmap focused on designing, building, automating, and securing cloud-native infrastructure.

This repository documents my progress toward becoming a **DevSecOps / Cloud Engineer**, combining practical engineering projects with security-focused infrastructure development.

Rather than focusing solely on theory, each module is built around practical implementation: containerized applications, automated CI/CD pipelines, Infrastructure as Code (IaC), cloud infrastructure, security controls, and monitoring solutions.

The goal is to develop practical skills through building, breaking, securing, and improving real-world-inspired systems.

---

## Background & Technology Stack

### Current Foundations
- **Operating Systems:** Linux administration, Bash scripting
- **Programming & Automation:** Python
- **Networking:** TCP/IP, network fundamentals, Wireshark, Nmap
- **Cybersecurity:** Foundational security concepts and network security

### Certifications & Training
- Cisco CCNA – Introduction to Networks
- Cisco CyberOps Associate
- Cisco Ethical Hacker

### Target Technology Stack

| Domain | Technologies |
| :--- | :--- |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Orchestration | Kubernetes, Helm |
| Monitoring & Observability | Prometheus, Grafana |
| Security | Trivy, SAST, SCA, IAM |
| Scripting | Python, Bash |

---

## Learning Roadmap

The roadmap is divided into six modules, each focusing on a specific area of DevOps, Cloud Engineering, or DevSecOps.

Every module includes practical labs, implementation notes, configuration files, and a dedicated README documenting the objectives, challenges, and results.

| Month | Module | Focus Areas | Status |
| :--- | :--- | :--- | :---: |
| **01** | [01-docker-hardening](./01-docker-hardening) | Docker fundamentals, multi-stage builds, Docker Compose, non-root containers, image hardening | In Progress |
| **02** | [02-cicd-devsecops](./02-cicd-devsecops) | GitHub Actions, automated testing, SAST, SCA, Trivy vulnerability scanning | Planned |
| **03** | [03-aws-cloud-security](./03-aws-cloud-security) | AWS fundamentals, IAM least privilege, VPC isolation, EC2, RDS, S3 security | Planned |
| **04** | [04-iac-terraform-ansible](./04-iac-terraform-ansible) | Terraform modules, remote state, infrastructure provisioning, Ansible hardening | Planned |
| **05** | [05-kubernetes-helm](./05-kubernetes-helm) | Kubernetes architecture, deployments, Helm charts, Ingress, RBAC, NetworkPolicies | Planned |
| **06** | [06-observability-secops](./06-observability-secops) | Prometheus, Grafana, centralized logging, alerting, SIEM fundamentals | Planned |

### Additional Documentation

- [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) – A technical log of configuration issues, debugging processes, root causes, and implemented fixes.

---

## Engineering Log

A chronological record of development progress, practical milestones, and completed implementations.

| Date / Week | Focus Area | Key Deliverable / Milestone |
| :--- | :--- | :--- |
| **03.12.2026** | Repository Setup & Roadmap | Initialized repository structure and defined the 6-month DevSecOps learning roadmap. |
| **Week 01–02** | Docker & Hardening | Docker fundamentals, multi-stage builds, image optimization, and non-root container execution. |
| **Upcoming** | CI/CD & DevSecOps | Automated testing and security scanning pipelines. |

---

## Engineering Principles

Throughout this journey, I focus on:

- **Automation First** – eliminating repetitive manual processes through scripting and automation.
- **Security by Design** – integrating security practices throughout the development and deployment lifecycle.
- **Infrastructure as Code** – building reproducible, version-controlled infrastructure.
- **Practical Implementation** – prioritizing working solutions over purely theoretical exercises.
- **Continuous Improvement** – documenting problems, understanding root causes, and refining implementations.

---

*This repository is a living record of my engineering development, practical experiments, and progression toward DevSecOps and Cloud Engineering.*
