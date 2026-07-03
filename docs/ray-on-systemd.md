# Ray cluster as boot-persistent systemd services

Goal: a two-node (or more) [Ray](https://docs.ray.io) cluster that survives reboots,
with the head on a coordinator box and GPU workers joining over the LAN.

Versions used here: **Ray 2.56.0**, **Python 3.12** (see the version-match gotcha —
this matters more than you'd think).

## TL;DR topology

```
head-node  (HEAD_LAN_IP)   ─ ray head, GCS :6379, dashboard :8265
gpu-worker (WORKER_LAN_IP) ─ ray worker, joins HEAD_LAN_IP:6379
```

## Manual bring-up (do this first, before systemd)

Head:

```bash
ray start --head \
  --node-ip-address=HEAD_LAN_IP \
  --port=6379 \
  --dashboard-host=0.0.0.0 \
  --disable-usage-stats
```

Worker:

```bash
ray start \
  --address=HEAD_LAN_IP:6379 \
  --node-ip-address=WORKER_LAN_IP \
  --disable-usage-stats
```

Verify from the head:

```bash
ray status                 # should list all nodes, 0 failures
```

## Gotchas (each of these bit us)

### 1. Python must match to the *patch* version
Ray refuses a worker whose Python differs even in the patch component:

```
RuntimeError: Version mismatch: The cluster was started with:
    Ray: 2.56.0   Python: 3.12.13
This process ... was started with:
    Ray: 2.56.0   Python: 3.12.3
```

Make every node byte-identical: same Ray version **and** same `major.minor.micro`
Python. Building each env with a pinned interpreter is the reliable fix:

```bash
# with uv
uv python install 3.12.13
uv venv --python 3.12.13 <env-path>
uv pip install --python <env-path>/bin/python "ray[default]==2.56.0"

# or with conda
conda create -y --prefix <env-path> python=3.12.13
<env-path>/bin/pip install "ray[default]==2.56.0"
```

### 2. Advertise the LAN IP, not the mesh IP
If your nodes are on a WireGuard mesh (Tailscale/…) **and** a LAN, advertise the
**LAN** address (`--node-ip-address=…_LAN_IP`). Mesh traffic may relay through a
DERP/relay server (hundreds of ms); the LAN is ~1 ms. Advertising the mesh IP is a
classic "the head never got a working address" failure.

### 3. Firewall
Ray uses the GCS port (6379), the dashboard (8265), the client port (10001), and a
range of high worker ports. On Fedora Workstation the default `firewalld` zone already
opens `1025-65535/tcp+udp`, so nothing extra is needed. On a locked-down host, allow
those ports **from `LAN_CIDR`** (add the LAN as a trusted source rather than poking
individual holes).

### 4. GPUs already in use
Ray advertises all GPUs it sees. If a node also runs other GPU work (e.g. a production
model), a Ray task that requests a full GPU can OOM against it. Steer heavy GPU tasks to
idle nodes, or start the worker with a reduced `--num-gpus`.

## systemd units

Run Ray under `systemd` with `ray start … --block` (foreground/supervised),
`Type=simple`, and `Restart=always` so a worker keeps retrying until the head is back
after a reboot. Reference units: [`systemd/ray-head.service`](../systemd/ray-head.service),
[`systemd/ray-worker.service`](../systemd/ray-worker.service).

```bash
sudo systemctl enable --now ray-head     # on the head
sudo systemctl enable --now ray-worker   # on each worker
```

### 5. SELinux (Fedora) — the one that really cost time
On an SELinux-enforcing host, a `systemd` service **cannot execute a binary that lives
under `/home`** (`user_home_t`), nor traverse a `0700` home dir (`user_home_dir_t`).
A unit whose `ExecStart` points into a home directory fails with:

```
ray-head.service: Failed at step EXEC ... Permission denied
status=203/EXEC
```

…even though the same user can run the binary by hand. The fix is to move the
environment **out of home into a system path** and relabel it:

```bash
# clone/build the env into /opt (example: conda --clone)
sudo conda create --prefix /opt/ray-env --clone <home-env> -y

# relabel so systemd (init_t) may exec it
sudo semanage fcontext -a -t bin_t "/opt/ray-env(/.*)?"
sudo restorecon -RF /opt/ray-env
```

Then point the unit's `ExecStart`/`PATH` at `/opt/ray-env/bin`. Hosts without SELinux
(e.g. stock Ubuntu) run fine straight from `/home`.

**Rule of thumb:** on SELinux hosts, don't `ExecStart` from `/home` — put the
binary/env in `/opt` or `/usr/local` and relabel `bin_t`.

## Dashboard

With `--dashboard-host=0.0.0.0` the dashboard is at `http://HEAD_LAN_IP:8265`
(or via the mesh at `http://HEAD_MESH_IP:8265`). Note: the dashboard has **no built-in
auth** and its port also serves the **Jobs API** (which can execute code). On an
untrusted network, bind it to the mesh interface or put it behind an SSH tunnel /
firewall rule.

## Where Ray fits (and where it doesn't)

Ray is a distributed-compute framework, not a multi-tenant scheduler — it has no native
cross-user quotas/priorities. For a shared lab cluster it's best used *for genuinely
distributed jobs* (Ray Train/Tune/Serve), ideally launched **inside** a higher-level
scheduler allocation. See [compute-platform-plan.md](compute-platform-plan.md).
