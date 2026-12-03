# Module 01: Containerization & Docker Hardening

Introduction to Docker, containerization, image building, and container security. This module starts from core fundamentals and gradually progresses toward building, optimizing, and hardening production-grade containerized applications.

**Status:** In Progress  
**Difficulty:** Beginner  
**Focus:** DevOps / DevSecOps Foundations

---

## 1. Learning Roadmap

- [ ] **Docker Fundamentals** – Understand containerization vs. virtualization, images, containers, Docker Engine, and container lifecycle.
- [ ] **Docker CLI** – Manage images, containers, logs, resource usage, and execute commands inside running containers.
- [ ] **Dockerfile** – Build custom application images and master core instructions (`FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `CMD`, `ENTRYPOINT`).
- [ ] **Volumes & Networking** – Configure port mapping, persistent storage (volumes & bind mounts), bridge networks, and inter-container communication.
- [ ] **Docker Compose** – Orchestrate a multi-container stack (Python API + PostgreSQL database) with healthchecks and environment variables.
- [ ] **Image Optimization** – Use lightweight base images (`slim` / `alpine`), `.dockerignore`, layer caching, and multi-stage builds to minimize image footprint.
- [ ] **Container Hardening** – Enforce non-root users, read-only root filesystems, dropped Linux capabilities (`cap_drop`), and restricted privilege escalation.
- [ ] **Vulnerability Scanning** – Scan images using **Trivy**, analyze CVE reports, and remediate high/critical vulnerabilities.

---

## 2. Engineering Log

A chronological record of concepts learned, labs built, and issues resolved.

| Date | Focus Area | Key Deliverable / Notes |
| :--- | :--- | :--- |
| **03.12.2026** | Module Setup & Learning Plan | Created `01-docker-hardening` directory structure and defined the Docker learning roadmap. |
| **Upcoming** | Docker Fundamentals & CLI | Containerization concepts, image lifecycle, and running basic containers via CLI. |

---

## 3. Directory Structure

```text
01-docker-hardening/
├── basics/              # Small CLI & Dockerfile experiments
├── project/             # Main multi-container Python API + PostgreSQL project
│   ├── app/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── docker-compose.yml
└── README.md            # Module roadmap, engineering log, and benchmarks
```

---



## 4. Results & Benchmarks

Comparison between the initial naive container build and the final hardened version.

| Metric | Initial Version | Final Version |
| :--- | :--- | :--- |
| **Image Size** | Not measured | Not measured |
| **Runtime User** | Not checked | Not checked |
| **High / Critical CVEs** | Not scanned | Not scanned |
| **Build Time** | Not measured | Not measured |