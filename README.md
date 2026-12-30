# Valentin Avdonin

DevOps & SRE engineer. I work with Linux, Terraform, Ansible, Kubernetes, CI/CD, and Prometheus/Grafana.

Site: [qwertqaze102-prog.github.io](https://qwertqaze102-prog.github.io) · Telegram: [@valentin_06](https://t.me/valentin_06) · Email: [vavdonin.84@mail.ru](mailto:vavdonin.84@mail.ru) / [valentinavdonin531@gmail.com](mailto:valentinavdonin531@gmail.com)

---

### Platform repositories

| Repository | What it does | CI |
| :--- | :--- | :---: |
| [k8s-platform-blueprint](https://github.com/qwertqaze102-prog/k8s-platform-blueprint) | End-to-end K8s blueprint: cluster setup (`kind`/`kubeadm`), Deploy/Svc/Ingress, Helm + ConfigMap/Secret, GitLab CI/CD, Prometheus/Grafana, Argo CD, pod diagnostics ([RU](https://github.com/qwertqaze102-prog/k8s-platform-blueprint/blob/main/README.ru.md)) | [![ci](https://github.com/qwertqaze102-prog/k8s-platform-blueprint/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/k8s-platform-blueprint/actions/workflows/ci.yml) |
| [opsforge](https://github.com/qwertqaze102-prog/opsforge) | Internal ops service (Flask API, Redis worker, audit log, `/metrics`, Docker Compose) | [![ci](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/opsforge/actions/workflows/ci.yml) |
| [platform-gitops](https://github.com/qwertqaze102-prog/platform-gitops) | Multi-env Kubernetes repo (`dev` → `stage` → `prod`) with Kustomize + `kubeconform` | [![validate](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml/badge.svg)](https://github.com/qwertqaze102-prog/platform-gitops/actions/workflows/validate.yml) |
| [infra-control-plane](https://github.com/qwertqaze102-prog/infra-control-plane) | Terraform modules (`dev`/`prod`) and Ansible hardening roles (`ssh`, `docker`, `node_exporter`) | [![ci](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/infra-control-plane/actions/workflows/ci.yml) |
| [aws-platform-infra](https://github.com/qwertqaze102-prog/aws-platform-infra) | AWS Terraform baseline: multi-AZ VPC, EKS 1.31 (KMS, IMDSv2), Multi-AZ RDS PostgreSQL, immutable ECR, S3+DynamoDB state, keyless GitHub Actions OIDC | [![ci](https://github.com/qwertqaze102-prog/aws-platform-infra/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/aws-platform-infra/actions/workflows/ci.yml) |
| [observability-suite](https://github.com/qwertqaze102-prog/observability-suite) | Prometheus, Alertmanager, Loki, Promtail, Blackbox, Grafana, unit-tested alert rules + runbook | [![ci](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/observability-suite/actions/workflows/ci.yml) |
| [pipeline-platform](https://github.com/qwertqaze102-prog/pipeline-platform) | Reusable CI/CD templates for GitHub Actions, GitLab CI, and Jenkins | [![ci](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml) |

### On-call & tooling

| Repository | What it does | CI |
| :--- | :--- | :---: |
| [k8s-debug-kit](https://github.com/qwertqaze102-prog/k8s-debug-kit) | `kdiag.sh` incident bundle script + offline K8s manifest checker | [![ci](https://github.com/qwertqaze102-prog/k8s-debug-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/k8s-debug-kit/actions/workflows/ci.yml) |
| [pg-backup-ops](https://github.com/qwertqaze102-prog/pg-backup-ops) | Zero-dependency PostgreSQL backup, SHA-256 verification, and rotation CLI | [![ci](https://github.com/qwertqaze102-prog/pg-backup-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pg-backup-ops/actions/workflows/ci.yml) |
| [nginx-slo-exporter](https://github.com/qwertqaze102-prog/nginx-slo-exporter) | Zero-dependency Prometheus exporter for Nginx JSON logs + burn-rate alerts | [![ci](https://github.com/qwertqaze102-prog/nginx-slo-exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/nginx-slo-exporter/actions/workflows/ci.yml) |
| [helm-app-starter](https://github.com/qwertqaze102-prog/helm-app-starter) | Hardened Helm v3 chart (JSON Schema, PDB, HPA, NetworkPolicy, non-root FS) | [![ci](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/helm-app-starter/actions/workflows/ci.yml) |
| [ci-security-baseline](https://github.com/qwertqaze102-prog/ci-security-baseline) | Reusable DevSecOps workflow (Gitleaks, Hadolint, non-root check, Trivy) | [![ci](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/ci-security-baseline/actions/workflows/ci.yml) |
| [incident-postmortems-lab](https://github.com/qwertqaze102-prog/incident-postmortems-lab) | Error budget CLI, blameless postmortem template, SEV-2 example, latency runbook | [![ci](https://github.com/qwertqaze102-prog/incident-postmortems-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/incident-postmortems-lab/actions/workflows/ci.yml) |

Full index: [devops-portfolio-hub](https://github.com/qwertqaze102-prog/devops-portfolio-hub).

### Stack

`Linux` · `AWS` · `Terraform` · `Ansible` · `Docker` · `Kubernetes` · `Kustomize` · `Argo CD` · `GitHub Actions` · `GitLab CI` · `Jenkins` · `Prometheus` · `Alertmanager` · `Loki` · `Grafana` · `PostgreSQL` · `Nginx` · `Python` · `Bash` · `PowerShell`
