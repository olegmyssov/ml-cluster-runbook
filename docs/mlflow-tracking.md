# Self-hosted MLflow tracking server (systemd, SELinux-safe)

A single self-hosted [MLflow](https://mlflow.org) server gives every experiment a home:
metrics, params, and run comparison in one place — the visibility half of the platform.

## Install (out of `/home`, for SELinux)

Same SELinux lesson as the Ray doc: build the env in a **system path** so `systemd` can
exec it. Use the host's system Python so the venv has no dependency back into `/home`.

```bash
sudo /usr/bin/python3 -m venv /opt/mlflow
sudo /opt/mlflow/bin/pip install --upgrade pip
sudo /opt/mlflow/bin/pip install mlflow

# writable data dir owned by the service user
sudo mkdir -p /var/lib/mlflow/artifacts
sudo chown -R <svcuser>:<svcuser> /var/lib/mlflow

# relabel for SELinux hosts
sudo semanage fcontext -a -t bin_t "/opt/mlflow(/.*)?"
sudo restorecon -RF /opt/mlflow
```

## systemd unit

`/etc/systemd/system/mlflow.service`:

```ini
[Unit]
Description=MLflow tracking server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<svcuser>
Environment=HOME=/home/<svcuser>
Environment=PATH=/opt/mlflow/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/opt/mlflow/bin/mlflow server \
  --host 0.0.0.0 --port 5000 \
  --backend-store-uri sqlite:////var/lib/mlflow/mlflow.db \
  --artifacts-destination /var/lib/mlflow/artifacts
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mlflow
```

Reachable at `http://HEAD_LAN_IP:5000`. For a pilot, the SQLite backend + local
artifact dir is fine; move to Postgres + object storage if it grows.

## Logging from a training job

Minimal instrumentation (most frameworks also have autologging):

```python
import mlflow
mlflow.set_tracking_uri("http://HEAD_LAN_IP:5000")
mlflow.set_experiment("nllb-finetune")
with mlflow.start_run(run_name="run-001"):
    mlflow.log_params({"lr": 2e-5, "epochs": 3})
    # ... training loop ...
    mlflow.log_metric("bleu", score)
```

Keeping instrumentation to a couple of lines (or autolog) matters: the whole point is
low friction for engineers who won't adopt anything fiddly.
