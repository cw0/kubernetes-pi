# Kubernetes PI lab

A learning cluster on four Raspberry Pi 5 boards (8 GB each). It runs k3s, PostgreSQL managed by CloudNativePG (CNPG), backups to Garage (a self-hosted S3-compatible store), monitoring and logs, Tailscale for remote access, Flux for GitOps, and a few apps, including a frontend and a boundary service that are built in their own repos.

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
- **Flux (GitOps):** Flux 2.10.2 watches `main` and applies everything under `clusters/lab/`. It also has image automation, which picks up new app images and commits the new tag back to git.
- **Operators:** sealed-secrets (`kube-system`), cert-manager (`cert-manager`), and CloudNativePG (`cnpg-system`), all installed as HelmReleases.
- **CloudNativePG:** cluster `lab-pg` (3 instances) in `databases`, barman-cloud plugin, scheduled daily backups.
- **Garage:** single instance on lab-4, bucket `cnpg-backups`.
- **Monitoring:** kube-prometheus-stack in `monitoring` (Prometheus, Grafana, Alertmanager). Alertmanager sends email through Gmail SMTP.
- **Logs:** Loki (single binary, 72h retention) with Grafana Alloy on each node, and a Loki data source in Grafana.
- **Remote access:** Tailscale operator, with HTTPS Ingresses for Grafana, Prometheus, Jupyter, pgAdmin, and the frontend, at `<name>.<tailnet>.ts.net`.
- **Apps:**
  - `frontend` (namespace `frontend`): the coin ticker React app, served by nginx.
  - `coinbase-feed` (namespace `coinbase-feed`): the boundary service. It's a barebones Go program for now.
  - `pgadmin` and `notebooks` (Jupyter).

## Repositories

- **`kubernetes-pi`** (this repo): cluster state. Flux applies it.
- **`coin-ticker-frontend`:** the Vite React TypeScript app. Each push to `main` builds an image for amd64 and arm64 and pushes it to `ghcr.io/cw0/coin-ticker-frontend`.
- **`coinbase-feed`:** the Go boundary service. It follows the same build-and-push pattern, to `ghcr.io/cw0/coinbase-feed`.

Both app repos are public, and so are their GHCR packages. The cluster pulls them without a pull secret, because nothing in the images is secret.

## Files

Everything under `clusters/lab/` is applied by Flux, which watches `main` and reconciles the cluster to match. Files outside that path are not applied.

- `clusters/lab/flux-system/`: Flux's own components and sync configuration, written by `flux bootstrap`
- `clusters/lab/sources/helm-repositories.yaml`: Helm repositories Flux pulls charts from
- `clusters/lab/operators/`: HelmReleases for sealed-secrets, cert-manager, and the CloudNativePG operator
- `clusters/lab/barman-plugin/manifest.yaml`: vendored Barman Cloud plugin v0.16.0 manifest
- `clusters/lab/databases/`: the `lab-pg` Cluster, its scheduled backup, Garage and its ObjectStore, the PodMonitor and alert rules, the LAN service, and their network policies (in `netpol/`)
- `clusters/lab/monitoring/`: HelmReleases for kube-prometheus-stack, Loki, and Alloy, plus the Loki data source
- `clusters/lab/tailscale/`: HelmRelease for the Tailscale operator
- `clusters/lab/ingress/`: Tailscale Ingresses (`ingress-https.yaml`) and the ClusterIP Services they use as backends (`tailnet-backends.yaml`)
- `clusters/lab/netpol/`: monitoring and tailnet network policies
- `clusters/lab/sealed/`: SealedSecrets for every app secret, safe to commit because they hold only ciphertext
- `clusters/lab/frontend/`: the frontend Deployment, LAN service, and network policy
- `clusters/lab/coinbase-feed/`: the boundary service Deployment
- `clusters/lab/image-automation/`: ImageRepository, ImagePolicy, and ImageUpdateAutomation for each app, which let Flux deploy new images
- `clusters/lab/pgadmin/`, `clusters/lab/notebooks/`: the pgAdmin and Jupyter apps

Not applied by Flux, on purpose:
- `lab-pg-restore.yaml` and `lab-pg-backup-plugin-test.yaml` (at the repo root): one-off restore and backup tests. Applying them automatically would create a scratch cluster or a manual backup.

## Secrets

App secrets are SealedSecrets committed under `clusters/lab/sealed/`. Each file holds only ciphertext, which only the cluster's sealed-secrets controller can decrypt. The controller's private key is never in git. It lives in the `kube-system` Secret `sealed-secrets-key*`, and a copy is kept off the cluster.

| Secret | Namespace | Sealed file |
|---|---|---|
| `alertmanager-config` | monitoring | `alertmanager-config.yaml` |
| `alertmanager-smtp` (Gmail app password) | monitoring | `alertmanager-smtp.yaml` |
| `grafana-admin` | monitoring | `grafana-admin.yaml` |
| `pgadmin-login` | pgadmin | `pgadmin-login.yaml` |
| `jupyter-token` | notebooks | `jupyter-token.yaml` |
| `operator-oauth` (Tailscale OAuth) | tailscale | `operator-oauth.yaml` |
| `tailscale-oauth-values` (Tailscale operator values) | tailscale | `tailscale-oauth-values.yaml` |
| `garage-config` (`garage.toml`) | garage | `garage-config.yaml` |
| `garage-s3` (Garage S3 key) | databases | `garage-s3.yaml` |

Not in git, and needed on a rebuild:

- **sealed-secrets private key:** the off-cluster backup of `sealed-secrets-key*`. Without it, the sealed files can't be decrypted, and each secret would need to be recreated by hand. Keep this copy somewhere private, not in the repo.
- **Flux Git deploy key:** the `flux-system` Secret in the cluster, created by `flux bootstrap`. Image automation needs its key to be read-write, so bootstrap must run with `--read-write-key`. The key lives on GitHub as a deploy key, not in this repo.
- **k3s join token:** `/var/lib/rancher/k3s/server/node-token` on lab-1. It's read when the cluster is built, so the token itself is never committed.
- **Tailscale login:** each node's `tailscale up` approval, made from your account. It's not stored in git.
- **Kubeconfig:** `/etc/rancher/k3s/k3s.yaml` on the servers. Copy it to the workstation rather than committing it.
- **Garage node ID and layout:** Garage's own state on its volume. It's recreated on a rebuild, not restored from git.
- **CloudNativePG generated secrets** (`lab-pg-app`, `lab-pg-ca`): the operator creates these itself, so nothing needs to be stored.

## Node settings (not managed by git)

These live on each Pi, so set them on every node during a rebuild:

- **Static address:** set in NetworkManager on the `ypsatlanta` Wi-Fi connection, with the node's address from the table above, gateway `10.0.0.1`, and the Xfinity DNS servers.
- **Tailscale:** install the client and run `tailscale up`, then approve the device.
- **k3s config:** `/etc/rancher/k3s/config.yaml` with the container log limits (`kubelet-arg`, 10Mi and 3 files). On the servers, also `tls-san` with the node's tailnet name.
- **Journal cap:** `/etc/systemd/journal.conf.d/size.conf` with `SystemMaxUse=200M` and `MaxRetentionSec=1week`.
- **Swap off:** remove the swap entry from `fstab`, and delete any swap file.
- **Unattended security upgrades,** with automatic reboot turned off.
- **SSH keys only,** with root login disabled and fail2ban on the sshd jail.

## Rebuild order

Flux manages everything under `clusters/lab/`, so after the nodes and k3s are up, a rebuild is mostly bootstrap plus a few checks.

1. **Prepare the nodes.** Set hostnames and `/etc/hosts`, apply the static addresses and node settings above, and install Tailscale on each node.
2. **Install k3s.** Start lab-1 as the first server with embedded etcd, join lab-2 and lab-3 as servers, and join lab-4 as an agent. Use the same node token for all of them.
3. **Bootstrap Flux.** Run `flux bootstrap github` against `kubernetes-pi` on `main`, with `--path=clusters/lab`, `--read-write-key`, and the image automation controllers. Provide the GitHub token in your own terminal, through `read -rs` or the `gh` login, not in chat.
4. **Restore the sealed-secrets key.** When the `sealed-secrets` HelmRelease creates its controller, restore the backed-up key Secret into `kube-system` and restart the controller. Then the SealedSecrets decrypt, which you can confirm with `kubectl get sealedsecrets -A` showing `SYNCED True`.
5. **Let Flux reconcile.** Operators (sealed-secrets, cert-manager, CloudNativePG), the Barman plugin, monitoring, the Tailscale operator, the apps, and the databases all come up from git. Check with `flux get kustomizations` and `flux get helmreleases -A`. The frontend and boundary service pull their images from GHCR, so they start without any extra setup.
6. **Set up Garage.** Once the `garage-0` pod is running, assign its layout (`garage status`, then `garage layout assign` and `garage layout apply`), create the `cnpg-backups` bucket, and create a key with access to it. Reseal the new key as `garage-s3` in `clusters/lab/sealed/`, commit, and let Flux apply it.
7. **Check Postgres.** A new `lab-pg` cluster starts empty. Restoring the data means recovering from the Garage backups with a separate recovery Cluster, such as `lab-pg-restore.yaml`, which stays out of the Flux path on purpose. Don't let Flux apply it.

## App delivery

Each app follows the same path from code to cluster:

1. You push to `main` in the app's repo.
2. GitHub Actions builds the image for amd64 and arm64 and pushes it to GHCR. Each image gets `sha-<commit>`, `latest`, and `ci-<run number>` tags.
3. Flux's image policy picks the newest `ci-N` tag. Every five minutes it checks GHCR, and when it finds a newer tag it commits the new image reference to `clusters/lab/` in this repo.
4. Flux applies that commit, and the Deployment rolls out the new image.

The commit messages from Flux read `Update image ...`. Those commits come from the `fluxcdbot` user.

To force a check without waiting:

```bash
flux reconcile image repository frontend -n flux-system
flux reconcile image update frontend -n flux-system
```

Use the app name in place of `frontend` for `coinbase-feed`.

The image-line markers need the full image reference, such as `image: ghcr.io/cw0/coin-ticker-frontend:ci-5 # {"$imagepolicy": "flux-system:frontend"}`. A tag-only marker makes Flux drop the registry path.

The automatic five-minute deploy is not yet confirmed end to end. The checks so far used forced reconciles.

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
- Flux: `flux get kustomizations`, `flux get helmreleases -A`, and `flux get images all -n flux-system`
- Apps: `kubectl get pods -n frontend` and `kubectl get pods -n coinbase-feed`
- Backups: `kubectl get backup -n databases` and the Alertmanager email for failed backups
- Logs: Grafana, Explore, Loki data source
- Alerts: `kubectl get prometheusrule -A` and the Alertmanager UI

See `TODO.md` in the project folder for the full plan and status. It is git-ignored.
