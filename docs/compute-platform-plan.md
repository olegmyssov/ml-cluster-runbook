# Compute platform: requirements & scheduler evaluation

Before picking a tool, we pinned down what the platform actually has to do. Tool choice
is downstream of requirements — not the other way around.

## Requirements

| # | Requirement | Decision |
|---|---|---|
| 1 | Primary goal | One unified way to launch jobs + visibility of who runs what, where |
| 2 | **Binding constraint** | **Low adoption friction** — some users won't learn a heavy tool quickly. Every choice is judged by "will the reluctant user actually use it." |
| 3 | Workloads | A mix: batch (training/eval) **and** interactive (notebook/IDE on GPU). Hybrid handling. |
| 4 | Node pool | Heterogeneous and growing (mixed GPUs; weaker lab machines join later) |
| 5 | Environments | Project env + code from git — **not** a Docker image per user |
| 6 | Multi-tenancy | **Soft** priority: core work gets a guaranteed quota; side jobs use leftovers; no preemption/killing |
| 7 | Users | Core engineers + occasional lower-priority side projects (e.g. student work) |
| 8 | Interface | CLI first (a thin `run-job` wrapper), web later |
| 9 | Results | Experiment tracking built in (self-hosted MLflow) |
| 10 | Approach | Pilot and compare before committing |

## Honest evaluation

Requirements 5, 6, and 7 are the deciding ones, and they point somewhere less obvious
than "use the thing we already have."

- **Nomad + device plugin** — a strong general orchestrator, but its native unit is a
  **container**. Requirement 5 rules that out (git + project env, no per-user images).
  Running plain scripts via `raw_exec` fights its grain, and HCL job specs add friction
  (req 2). No built-in experiment tracking. → not the primary tool.

- **Ray** — a distributed-compute framework, **not** a multi-tenant scheduler. No native
  cross-user quotas/priorities (req 6); interactive isn't its model (req 3). Great when a
  job is genuinely one distributed computation (Train/Tune/Serve). → keep it, but not as
  the scheduler.

- **Slurm** — purpose-built for exactly this: a shared GPU cluster, many users,
  partitions/QOS with **soft quotas and priorities** (req 6), GPU allocation via GRES on
  heterogeneous nodes (req 4), plain scripts in a conda/venv from git — **no containers**
  (req 5), interactive via `srun --pty` / notebook-on-Slurm (req 3), and mixed
  researchers/students sharing GPUs by priority is its canonical use case (req 7).
  `sbatch` wraps cleanly into a `run-job` CLI (req 8). → best fit on the requirements.
  Cost: admin setup learning curve; raw `sbatch` needs a friendly wrapper + templates.

**Reconciliation:** Slurm as the base scheduler; run **Ray as a Slurm job** when someone
needs distributed compute (Slurm allocates nodes → a Ray cluster comes up inside the
allocation). Experiment tracking (MLflow) is orthogonal to the scheduler.

## Pilot plan (compare on one real job)

Same task through each tool, scored against the requirements — not "which is most
powerful." The reference job is a typical long fine-tune.

### Scorecard

| Criterion (→ req) | Test | "Pass" |
|---|---|---|
| Adoption friction (2,8) ⭐ | Hand a one-page cheatsheet to a non-expert; have them submit | Submits solo, ≤10 min |
| Env from git (5) | "repo+branch → run in project env" | No image build, ≤2 steps |
| Soft quota (6,7) | Run a "side" job + a core job together | Core gets its reserved GPU; side not killed |
| Heterogeneous / add-a-node (4) | Add a weaker GPU node | In the pool in minutes |
| Interactive (3) | Grab an interactive GPU session | Allocated, visible |
| Tracking (9) | Metrics land in MLflow | Run visible & comparable |
| Ops burden | — | Setup/maintenance sustainable, low bus-factor |

### Sequencing (time-boxed)

1. Shared harness once: self-hosted MLflow + the reference job (repo, branch, env,
   metric logging).
2. **Ray** — run the reference job (already stood up) → fill the scorecard.
3. **Slurm** — 2 nodes, a `core` partition with a quota + a low-priority `side` partition
   → run → scorecard.
4. **Nomad** — `raw_exec` on the same nodes → run → scorecard.
5. Compare → decide.

### Notes
- Adoption friction is best measured with a real non-expert user following only the
  written cheatsheet. Until one is available, use a proxy: count the new
  commands/concepts a newcomer meets, and cold-follow the doc yourself.
- Getting each project's code into git is a prerequisite for the "code from git" flow —
  and is itself part of de-chaosing the team.
