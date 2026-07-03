# ml-cluster-runbook

A sanitized, reusable runbook for standing up a small on-prem **multi-node GPU cluster**
for an NLP / machine-translation research lab: distributed compute, experiment tracking,
and a plan for multi-tenant job scheduling.

This repo documents *how* and *why*, with the hard-won gotchas spelled out. It contains
**no secrets, no real hostnames, and no real IP addresses** — every environment-specific
value is a placeholder you substitute for your own.

## Why this exists

A handful of engineers (and occasional students) share a few GPU boxes and work
ad-hoc: some launch Python scripts by hand over SSH, some run things in an IDE, and
nobody can see who is using which GPU. The goal is a **single, low-friction way to
launch work** with **visibility** and **fair GPU sharing**, without forcing everyone to
learn a heavyweight tool overnight.

## Placeholder conventions

| Placeholder | Meaning | Example |
|---|---|---|
| `HEAD_LAN_IP` | LAN IP of the coordinator/head node | `10.10.0.10` |
| `WORKER_LAN_IP` | LAN IP of a GPU worker | `10.10.0.11` |
| `LAN_CIDR` | the private lab network | `10.10.0.0/24` |
| `HEAD_MESH_IP` | mesh/overlay IP of the head (e.g. Tailscale) | `100.x.x.x` |
| `<svcuser>` | the OS user the service runs as | `labuser` |
| `<env-path>` | path to the project's Python env | `/opt/ray-env` |

## Cluster shape (roles, not real hosts)

- **head-node** — cluster coordinator + dashboards (no GPU required). Runs on Fedora here.
- **gpu-worker** — contributes GPUs to the pool.
- **train-node** — the box where model fine-tuning code and datasets live.
- **prod-serving** — runs the production inference pipeline; kept **out** of the shared
  scheduler so experiments never contend with production.

All boxes sit on one private LAN and are also joined to a WireGuard-based mesh
(e.g. Tailscale) for remote admin. **Cluster traffic uses the LAN, not the mesh** —
see the gotchas.

## Contents

- [docs/ray-on-systemd.md](docs/ray-on-systemd.md) — a Ray cluster (head + workers) as
  boot-persistent `systemd` services, incl. the **Fedora SELinux** and **Python
  version-match** gotchas that cost real debugging time.
- [docs/mlflow-tracking.md](docs/mlflow-tracking.md) — a self-hosted MLflow tracking
  server as a `systemd` service on an SELinux-enforcing host.
- [docs/compute-platform-plan.md](docs/compute-platform-plan.md) — the requirements we
  pinned down and an honest **Slurm vs Nomad vs Ray** evaluation + pilot plan.
- [systemd/](systemd/) — reference unit files (sanitized).

## Status

Working today: Ray cluster (head + worker) under systemd, MLflow tracking server.
Next: pilot a multi-tenant scheduler (Slurm vs Nomad vs Ray) on a real fine-tune job.

## License

MIT — see [LICENSE](LICENSE).
