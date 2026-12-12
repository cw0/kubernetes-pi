# Kubernetes PI lab

A learning cluster on four Raspberry Pi 5 boards (8 GB each). It runs k3s, PostgreSQL managed by CloudNativePG (CNPG), backups to Garage (a self-hosted S3-compatible store), monitoring and logs, Tailscale for remote access, and a few sample apps.

Nothing secret is stored in this repo. Passwords, keys, and addresses live in Kubernetes Secrets or on the nodes, and this README says where each one goes.

## Nodes

| Node  | Role                                  |
|-------|---------------------------------------|
| lab-1 | k3s server, admin node (kubectl, Helm) |
| lab-2 | k3s server                            |
| lab-3 | k3s server                            |
| lab-4 | k3s agent, runs Garage                |

lab-1 to lab-3 form the embedded-etcd control plane. Each node has a static address on the home LAN, set in NetworkManager. The Pis use Wi-Fi, and the connection is set to manual addressing with the router as gateway.

## Components

- **k3s:** Flannel networking, kube-router NetworkPolicy enforcement, bundled Traefik (ports 80/443), servicelb for LoadBalancer services, and the `local-path` storage class.
- **CloudNativePG:** operator in `cnpg-system`, cluster `lab-pg` (3 instances), barman-cloud plugin, scheduled daily backups.
- **Garage:** single instance on lab-4, bucket `cnpg-backups`.
- **Monitoring:** kube-prometheus-stack in `monitoring` (Prometheus, Grafana, Alertmanager). Alertmanager sends email through Gmail SMTP.
- **Logs:** Loki (single binary, 72h retention) with Grafana Alloy on each node, and a Loki data source in Grafana.
- **Remote access:** Tailscale operator, with HTTPS Ingresses for Grafana, Prometheus, Jupyter, the website, and pgAdmin.
- **Apps:** pgAdmin (`pgadmin`), Jupyter (`notebooks`), and a static website (`website`).

## Files

Everything under `clusters/lab/` is applied by Flux, which watches `main` and reconciles the cluster to match. Files outside that path are not applied.

- `clusters/lab/flux-system/`: Flux's own components and sync configuration, written by `flux bootstrap`
- `clusters/lab/sources/helm-repositories.yaml`: Helm repositories Flux pulls charts from
- `clusters/lab/operators/`: HelmReleases for sealed-secrets, cert-manager, and the CloudNativePG operator
- `clusters/lab/barman-plugin/manifest.yaml`: vendored Barman Cloud plugin v0.16.0 manifest
- `clusters/lab/databases/`: the `lab-pg` Cluster, its scheduled backup, Garage and its ObjectStore, the PodMonitor and alert rules, the LAN service, and their network policies (in `netpol/`)
- `clusters/lab/monitoring/`: HelmReleases for kube-prometheus-stack, Loki, and Alloy, plus the Loki data source
- `clusters/lab/tailscale/`: HelmRelease for the Tailscale operator
- `clusters/lab/ingress/ingress-https.yaml`: Tailscale Ingresses for Grafana, Prometheus, Jupyter, pgAdmin, and the website
- `clusters/lab/netpol/`: monitoring and tailnet network policies
- `clusters/lab/sealed/`: SealedSecrets for every app secret, safe to commit because they hold only ciphertext
- `clusters/lab/pgadmin/`, `clusters/lab/notebooks/`, `clusters/lab/website/`: the apps

Not applied by Flux, on purpose:
- `lab-pg-restore.yaml` and `lab-pg-backup-plugin-test.yaml` (at the repo root): one-off restore and backup tests. Applying them automatically would create a scratch cluster or a manual backup.

## Not in this repo

Keep these out of git. Each one is either a secret or a value that must be recreated on a rebuild:

| What | Where it lives | How to recreate it |
|---|---|---|
| Garage config | Secret `garage-config`, namespace `garage` | Create from your local `garage.toml` (git-ignored) |
| Garage S3 key | Secret `garage-s3`, namespace `databases` | Create after the Garage layout and key exist |
| Alertmanager config | Secret `alertmanager-config`, namespace `monitoring` | Write the Alertmanager YAML with the SMTP settings, then create the Secret from it |
| Gmail app password | Secret `alertmanager-smtp`, namespace `monitoring`, key `password` | Create a Gmail app password and store it in the Secret |
| Grafana admin login | Secret `grafana-admin`, namespace `monitoring` | Keys `admin-user` and `admin-password` |
| pgAdmin login | Secret `pgadmin-login`, namespace `pgadmin` | Keys `email` and `password` |
| Tailscale OAuth client | Tailscale admin console, then the operator's install | Create it in the admin console, and keep the values out of git |
| k3s join token | `/root/k3s-token` on lab-1 | Read from `/var/lib/rancher/k3s/server/node-token` |
| Kubeconfig | `/etc/rancher/k3s/k3s.yaml` | Copy it to the workstation and point the server at lab-1 |
| Garage node ID and layout | Garage's own state | Get the ID with `garage status` after a rebuild |

## Node settings (not managed by git)

These live on each Pi, so set them on every node during a rebuild:

- **Journal cap:** `/etc/systemd/journal.conf.d/size.conf` with `SystemMaxUse=200M` and `MaxRetentionSec=1week`.
- **Container log limits:** `/etc/rancher/k3s/config.yaml` with `kubelet-arg` set to `container-log-max-size=10Mi` and `container-log-max-files=3`.
- **Swap off:** remove the swap entry from `fstab`, and delete any swap file.
- **Unattended security upgrades,** with automatic reboot turned off.
- **SSH keys only,** with root login disabled and fail2ban on the sshd jail.

## Rebuild order

1. Set hostnames, static addresses, and `/etc/hosts` on all four nodes. Turn swap off, enable the memory cgroup, and apply the node settings above.
2. Install k3s: servers lab-1 to lab-3 with the token, and the lab-4 agent.
3. Install the CNPG operator with Helm into `cnpg-system`.
4. Create namespace `garage` and the `garage-config` secret, then apply `garage.yaml`.
5. Assign the Garage layout, create the `cnpg-backups` bucket, and create a key with bucket access.
6. Create the `garage-s3` secret in namespace `databases`.
7. Apply `lab-pg.yaml`, `garage-objectstore.yaml`, and `lab-pg-scheduled-backup.yaml`.
8. Apply the NetworkPolicies in `netpol/`, one set at a time. Confirm the cluster stays healthy and a backup completes after each step.
9. Install kube-prometheus-stack, Loki, and Alloy with their values files, then apply `loki-datasource.yaml`.
10. Create the Alertmanager and Grafana Secrets, then `helm upgrade` kube-prometheus-stack with `monitoring-values.yaml`.
11. Install the Tailscale operator, then apply `ingress-https.yaml` and the `*-tailnet.yaml` services.
12. Apply `pgadmin.yaml`, `notebooks.yaml`, and `website.yaml`.

## Backups

- Bucket `cnpg-backups`, path `lab-pg`, with a 7-day retention policy.
- Backups use the barman-cloud plugin and an `ObjectStore`.
- Garage runs with `replication_factor = 1`, so backup data lives on lab-4's disk. An offsite copy is planned.
- Restore was tested into `lab-pg-restore`.

## Recovery

### Node failure

Tested on lab-4 with a clean `shutdown`:

- The node went `NotReady` within about a minute.
- CNPG promoted a replica on another node, and the database stayed available.
- The old primary rejoined as a standby once the node returned, and replication resumed.
- Garage was unavailable while lab-4 was off, and it recovered on its own.
- WAL archiving recovered after the node came back.

While a node is down, `kubectl cnpg status` can hang, because the plugin tries every instance. Use plain `kubectl` checks in that window:

```bash
kubectl get nodes
kubectl get cluster lab-pg -n databases
kubectl get pods -n databases -o wide
```

After the node returns, confirm all three instances are ready and streaming:

```bash
kubectl cnpg status lab-pg -n databases
```

### Garage is a single point of failure

Garage is pinned to lab-4 with one replica, so backups stop while lab-4 is down. Postgres keeps running, but WAL archiving pauses until Garage returns.

### Replacing a failed node

1. Rebuild the OS and the node settings listed above.
2. Join it to k3s with the token, and check that it shows `Ready`.
3. If it was a Postgres node, CNPG rebuilds the replica automatically. Check with `kubectl cnpg status`.
4. If it was lab-4, restore Garage's layout and the `garage-s3` key, then confirm the next backup completes.

## Operations checks

- Cluster health: `kubectl get nodes` and `kubectl cnpg status lab-pg -n databases`
- Backups: `kubectl get backup -n databases` and the Alertmanager email for failed backups
- Logs: Grafana, Explore, Loki data source
- Alerts: `kubectl get prometheusrule -A` and the Alertmanager UI

See `TODO.md` in the project folder for the full plan and status. It is git-ignored.
