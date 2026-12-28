<p align="center">
  <img src="./assets/banner.svg" alt="Valentin Avdonin — DevOps / SRE / Platform Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://qwertqaze102-prog.github.io"><img src="https://img.shields.io/badge/Site-qwertqaze102--prog.github.io-0f172a?style=flat-square&logo=githubpages&logoColor=10b981" alt="Portfolio Site"/></a>
  <a href="mailto:vavdonin.84@mail.ru"><img src="https://img.shields.io/badge/Email-vavdonin.84%40mail.ru-0f172a?style=flat-square&logo=maildotru&logoColor=38bdf8" alt="Email"/></a>
  <a href="https://github.com/qwertqaze102-prog/devops-portfolio-hub"><img src="https://img.shields.io/badge/Portfolio-devops--portfolio--hub-0f172a?style=flat-square&logo=github&logoColor=white" alt="Portfolio Hub"/></a>
  <img src="https://img.shields.io/badge/Focus-DevOps%20%7C%20SRE%20%7C%20Platform-10b981?style=flat-square" alt="Focus"/>
</p>

I design and operate production infrastructure end-to-end: immutable provisioning, reusable delivery pipelines, multi-environment GitOps, internal tooling, and metrics/logs/alerting stacks backed by runbooks.

---

### Platform Map

<p align="center">
  <img src="./assets/platform-map.svg" alt="End-to-end platform architecture connecting all five flagship repositories" width="100%" />
</p>

---

### Flagship Projects

| Repository | Scope | CI | License |
| :--- | :--- | :---: | :---: |
| **[opsforge](https://github.com/qwertqaze102-prog/opsforge)** | Internal ops platform: Flask REST API + UI, Redis worker jobs, SQLite audit log, health checks, Prometheus `/metrics`, Docker Compose | [![ci](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml) | MIT |
| **[platform-gitops](https://github.com/qwertqaze102-prog/platform-gitops)** | Multi-env GitOps monorepo (`dev` → `stage` → `prod`) with Kustomize overlays, Argo CD root app, NetworkPolicies, and rollback docs | [![validate](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml/badge.svg)](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml) | MIT |
| **[infra-control-plane](https://github.com/qwertqaze102-prog/infra-control-plane)** | Terraform modules (`network`, `compute`, `firewall`) for `dev`/`prod` + Ansible bootstrap & hardening roles (`ssh`, `docker`, `node_exporter`) | [![ci](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml) | MIT |
| **[observability-suite](https://github.com/qwertqaze102-prog/observability-suite)** | Prometheus, Alertmanager, Loki, Promtail, Blackbox Exporter, Grafana dashboards-as-code, custom Python exporter, and TargetDown runbook | [![ci](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml) | MIT |
| **[pipeline-platform](https://github.com/qwertqaze102-prog/pipeline-platform)** | Reusable CI/CD templates for containerized services across GitHub Actions, GitLab CI, and Jenkins declarative pipelines | [![ci](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml) | MIT |

Looking for a single index? Start at **[devops-portfolio-hub](https://github.com/qwertqaze102-prog/devops-portfolio-hub)**.

---

### Core Stack

| Domain | Technologies |
| :--- | :--- |
| **Infrastructure & OS** | Linux, Terraform, Ansible, Nginx, UFW / Fail2ban, Cloud-init |
| **Containers & GitOps** | Docker, Docker Compose, Kubernetes, Kustomize, Argo CD |
| **CI/CD & Automation** | GitHub Actions, GitLab CI, Jenkins, Git |
| **Observability & SRE** | Prometheus, Alertmanager, Grafana, Loki, Promtail, Blackbox Exporter, Zabbix |
| **Code & Scripting** | Python (Flask, pytest), Bash, PowerShell, YAML, HCL |

---

### Engineering Principles

- **Repeatable by default** — infrastructure, dashboards, and delivery flows live in version control with automated validation.
- **Progressive promotion** — changes move `dev` → `stage` → `prod` through Git with fast revert-based rollback.
- **Observable services** — metrics, logs, blackbox probes, and alert rules ship alongside runbooks.
- **Least-privilege baselines** — non-root containers, read-only root filesystems, dropped capabilities, and hardened SSH/firewall defaults.

---

### Contact

- **Email:** [vavdonin.84@mail.ru](mailto:vavdonin.84@mail.ru)
- **GitHub:** [github.com/qwertqaze102-prog](https://github.com/qwertqaze102-prog)
