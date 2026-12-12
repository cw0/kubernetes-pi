# Kubernetes cluster with CloudNativePG PostgreSQL: todo

Status key: [x] done and confirmed, [~] instructed or partly done, not yet confirmed, [ ] not started.

Updated from the earlier Pi setup conversation. The hardware is four Raspberry Pi 5 Model B boards (8 GB, aarch64), not the older Pis from the first draft, and the distribution is k3s.

Cluster layout: lab-1, lab-2, lab-3 are control-plane nodes with embedded etcd. lab-4 is a worker. Addresses are <lan-ip-lab-1> (lab-1), <lan-ip-lab-2> (lab-2), <lan-ip-lab-3> (lab-3), and <lan-ip-lab-4> (lab-4).

## Phase 1: Plan and prerequisites
- [x] Decide where the cluster runs: four Pi 5s on the <lan-subnet> LAN
- [x] Decide the Kubernetes distribution: k3s, three servers plus one worker
- [x] Note CPU, RAM, and storage: 8 GB RAM per node. All four OS disks are 476.7 GB SD cards, so SSD upgrades are still needed
- [x] Choose a storage class: `local-path` (ships with k3s), confirmed in use by the lab-pg PVCs
- [x] Install `kubectl` on the admin node: works on lab-1 through the k3s symlink, with `~/.kube/config`
- [x] Install Helm on lab-1: the CNPG operator was installed with it
- [x] `kubectl cnpg` plugin installed on lab-1 from the CloudNativePG release

## Phase 2: Cluster setup
- [x] Prepare nodes: hostnames set, swap off, and memory cgroup enabled on all four nodes
- [ ] Move all four nodes to wired Ethernet. All four are on Wi-Fi with `eth0` DOWN. Plan: a DHCP reservation for each Pi's `eth0` MAC at its current address, then plug in the cable and disable Wi-Fi
- [ ] Replace the SD cards with SSDs for the OS and data, one node at a time, starting with lab-pg's nodes
- [x] Remove leftover Docker bridges (`docker0`, `docker_gwbridge`) on lab-1, lab-3, and lab-4
- [x] Static addresses: the router's admin page doesn't offer reservations, so each Pi's Wi-Fi connection (`<ssid>`) is set to a manual address: lab-1 <lan-ip-lab-1>, lab-2 <lan-ip-lab-2>, lab-3 <lan-ip-lab-3>, lab-4 <lan-ip-lab-4>, with gateway <lan-gateway> and Xfinity DNS. All four are `Ready`, and Postgres is healthy. Caveat: the addresses sit inside the router's DHCP pool, so a conflict is possible if another device takes one
- [x] Install the control plane and join the workers
- [x] Confirm all four nodes are `Ready` (verified on lab-1)
- [x] Quorum: three etcd members on lab-1, lab-2, and lab-3
- [x] CNI: k3s default (Flannel), working because the nodes are Ready
- [x] Storage provisioner: `local-path` PVCs for lab-pg-1, lab-pg-2, and lab-pg-3 are all `Bound`, 20Gi each
- [x] Ingress or load balancer: the exposure plan is settled. Remote access goes through Tailscale Ingresses with HTTPS (`ingress-https.yaml`). LAN access uses LoadBalancer services for Postgres, Grafana, Prometheus, and Jupyter. Traefik stays on its default ports
- [x] Remove stale token copies: `/root/k3s-token` is present only on lab-1, confirmed on all four nodes
- [x] Rotate the k3s join token after it was pasted into chat. The old cluster was uninstalled and rebuilt with a new token

## Phase 3: Install CloudNativePG
- [x] Install the CNPG operator into `cnpg-system` with Helm
- [x] Confirm the operator pod is `Running` (`cnpg-cloudnative-pg-794486c67f-mn5xb`, 1/1)
- [x] Verify the CRDs exist with `kubectl get crd | grep cnpg`: 11 CNPG CRDs present, including `clusters`, `backups`, and `scheduledbackups`
- [x] Prometheus and CNPG metrics: `lab-pg` is scraped by a PodMonitor, and kube-prometheus-stack runs in `monitoring`. Grafana is on LAN port 3000, and Prometheus is on LAN port 9090

## Phase 4: Deploy a PostgreSQL cluster
- [x] Create the `databases` namespace
- [x] Apply the `Cluster` manifest (`lab-pg`, 3 instances, 20Gi on `local-path`). It's on lab-1 as `lab-pg.yaml`, and it should be in `~/dev/kubernetes-pi`
- [x] Cluster is healthy: 3 of 3 instances ready, "Cluster in healthy state", primary `lab-pg-2`
- [x] Instances are on different nodes: lab-pg-1 on lab-2, lab-pg-2 on lab-4, lab-pg-3 on lab-3
- [x] Read the generated `study` password from the `lab-pg-app` secret. It's used for laptop logins, and it stays out of chat and git
- [x] Check replication: lab-pg-1 and lab-pg-3 are both `streaming` from primary lab-pg-2 (async)
- [x] Test connectivity from inside the cluster: `lab-pg-rw` returns `f` (primary), `lab-pg-ro` returns `t` (standby)

## Phase 5: Backups and recovery
- [x] Choose the object store: Garage running in the cluster for local backups. The offsite copy is in Phase 7
- [x] Confirm Garage works with CNPG's barman-cloud before relying on it: manual backup `lab-pg-manual-1` completed, and the bucket holds 2 objects (34.5 MB)
- [x] Configure WAL archiving and base backups in the `Cluster` spec: `isWALArchiver: true` under `plugins`, with base backups from the `lab-pg-daily` ScheduledBackup
- [x] Create a `ScheduledBackup` resource: `lab-pg-daily`, runs at 03:00 daily
- [x] Migrate backups from native `barmanObjectStore` to the Barman Cloud Plugin. Done on the live cluster: cert-manager installed, plugin v0.16.0 in `cnpg-system`, `ObjectStore` `garage-store` created, `lab-pg` switched to `plugins` with `spec.backup` removed, daily schedule set to method `plugin`, and test backup `lab-pg-plugin-1` completed. Operator is 1.30.2, so the 1.32 removal is still ahead
- [x] Update the repo to match the live cluster: `lab-pg.yaml` (no `backup` block, `plugins` added), `lab-pg-scheduled-backup.yaml` (method `plugin`), and `garage-objectstore.yaml`. Pushed as commit `56a3d6e`
- [x] Update `lab-pg-restore.yaml` to the plugin method and re-run the restore test. Restore from the plugin backup returned the `restore_test` row, and the scratch cluster was deleted
- [x] Add the `backup` block from the `kubectl patch` to `lab-pg.yaml` so the git repo matches the cluster
- [x] Run a manual backup and confirm it appears in the bucket
- [x] Restore into a scratch cluster and check the data: `lab-pg-restore` was created from the backup, the `restore_test` row was present, and the scratch cluster was deleted
- [x] Rotate the Garage backup key. The old key `<retired-key-id>` was printed in chat and is retired. New key created, bucket access re-granted, `garage-s3` secret recreated, and manual backup `lab-pg-manual-3` run to confirm
- [x] Back up the setup itself: manifests committed to a git repo on lab-1 (`~/dev/kubernetes-pi`), with `.gitignore` excluding `garage.toml`, backups, and key files. Pushed to a public GitHub repo, `kubernetes-pi`
- [x] Record the steps that can't be stored in git (for example the node IDs and the Garage layout) in the repo's README, so a rebuild is repeatable

## Phase 6: Operations and hardening
- [x] Failover test: done earlier by deleting `lab-pg-1` and checking that a replica was promoted (reported by you, timing not recorded)
- [x] Node failure test on lab-4 (worker, clean `shutdown`). The node went `NotReady` within about a minute. CNPG promoted `lab-pg-1` on lab-2 and the cluster stayed available. `lab-pg-2` rejoined as a standby after returning, with no data loss in the status check. Garage was down while lab-4 was off and came back on its own. WAL archiving recovered, and the next scheduled backup covers the gap. Note: `kubectl cnpg status` hangs while a node is down, so use plain `kubectl` checks in that window
- [x] Disable swap on all four nodes permanently: swap is off, `fstab` has no swap entry, `dphys-swapfile` is removed, and the leftover `/var/swap` file is deleted on all four nodes
- [x] Enable unattended security upgrades on all four nodes: package installed, periodic updates on, automatic reboot off, and daily timer scheduled on every node
- [x] Restrict SSH to keys only on all four nodes: password and keyboard-interactive login off, root login off, and fail2ban active with the sshd jail on the systemd backend
- [x] Monitoring and alerts. Metrics: kube-prometheus-stack with a PodMonitor for `lab-pg` and the `lab-pg-alerts` rules (instance down, replication lag, backup failed, no recent backup, WAL archiving failing, volume almost full). Logs: Loki with Alloy on each node (HelmReleases and the Loki data source in `clusters/lab/monitoring/`). Alerts: Alertmanager emails through Gmail SMTP, with Secrets `alertmanager-config` and `alertmanager-smtp` (sealed in `clusters/lab/sealed/`, referenced from the kube-prometheus-stack HelmRelease). Watchdog goes to a null receiver. Node log limits are set on all four Pis. Still unproven: a real rule firing end to end, since only the test alert has been sent
- [x] Commit and push the monitoring files: `lab-pg-podmonitor.yaml` and `lab-pg-alerts.yaml` (now under `clusters/lab/databases/`)
- [x] NetworkPolicies to restrict pod-to-pod traffic. Enforcement verified in a throwaway namespace. `databases` has ingress, egress, and default deny, applied one step at a time with the cluster healthy and a backup to Garage completing after each step. `garage` ingress is limited to `lab-pg`. `monitoring` has ingress rules for Grafana and Prometheus, and Prometheus egress stays open because it must scrape every namespace. Lesson: node-originated and LoadBalancer traffic reaches pods from each node's `10.42.N.0` (flannel) and `10.42.N.1` (cni0) addresses, not LAN addresses, so rules need both. Alertmanager is not restricted yet
- [x] Keep credentials out of plain manifests: all eight hand-made app Secrets are SealedSecrets, now in `clusters/lab/sealed/` (controller 2.22.0 in `kube-system`)
  - Done: the Tailscale operator's OAuth values now come from the sealed `tailscale-oauth-values` secret through its HelmRelease
  - Caveat: the controller's private key lives only in the off-cluster backup, so keep that copy safe
- [x] LAN access to lab-pg: `lab-pg-lan` LoadBalancer service on port 5432 (follows the primary), with `pg_hba` allowing only `<lan-subnet>` and `10.42.0.0/16` over TLS with scram-sha-256, and unencrypted connections rejected. Verified from another machine on the LAN: `sslmode=require` connects, `sslmode=disable` is refused
- [x] Commit and push `lab-pg.yaml` and `lab-pg-lan-service.yaml` to the repo
- [x] Remote access from outside the house through Tailscale (a VPN), not an open port 5432. Decided: no port forwarding on the router.
  - Phase 1 (abandoned): subnet router on lab-1 advertising `<lan-subnet>`. Traffic reached lab-1 over the tailnet but was dropped in lab-1's host firewall (k3s's kube-router rules in the FORWARD chain), and I didn't find a clean fix. Route removed.
  - Phase 2 (done for Grafana): Tailscale Kubernetes operator 1.106.4 in `tailscale` namespace. Grafana is exposed as `grafana` on the tailnet through `netpol/grafana-tailnet.yaml`, and the phone reaches it.
  - HTTPS: Grafana, Prometheus, the frontend (previously the website), Jupyter, and pgAdmin are served at `https://<name>.<tailnet>.ts.net` through Tailscale Ingresses (`ingress-https.yaml`). The old HTTP tailnet services were removed. The ACL allows `tcp:443` on `tag:k8s`
  - pgAdmin runs in the cluster (`pgadmin.yaml`) with a preconfigured `lab-pg` server, reachable only over the tailnet
  - Earlier exposure (superseded by the HTTPS Ingresses): plain HTTP tailnet Services on 9090, 8080, and 8888, now removed. The Ingresses point at ClusterIP backends. Full MagicDNS names work on the phone. Short names are unreliable on iOS, so use the full name
  - ACL tightened: our devices reach each other, and `autogroup:member` reaches only `tag:k8s` on ports 3000, 8080, 8888, and 9090. The ACL text lives in the admin console, not the repo
  - Jupyter over HTTPS works from the phone. The tailnet manifests are committed (`netpol/tailnet-expose.yaml`, `netpol/notebook-tailnet.yaml`)
  - Caveat: `lab-1.local` is mDNS and won't resolve off the LAN, so kubeconfig and psql need an IP or a tailnet name when remote
- [x] Copy the kubeconfig to the WSL laptop, with the server set to `https://lab-1.local:6443`. `kubectl` installed from the official release with a checksum check. `kubectl get nodes` and `cluster-info` work from the laptop. lab-1 keeps no copy of the laptop file
- [x] Document the setup and the recovery steps: `README.md` covers the components, tracked files, secrets kept outside git, node settings, rebuild order, and recovery. Pushed as `04600fb`. The rebuild steps haven't been run on a clean node yet

## Phase 6b: GitOps with Flux
- [x] Install the Flux CLI (2.10.2) on WSL, in `~/.local/bin`, and pass `flux check --pre`
- [x] Bootstrap Flux against `kubernetes-pi` on `main`, with the path `clusters/lab` and the image automation controllers installed
- [x] Move the website into `clusters/lab/website/` (later renamed to `clusters/lab/frontend/`, namespace `frontend`), applied by Flux with no restarts
- [x] Move the sealed secrets, pgAdmin, and Jupyter into `clusters/lab/`, applied by Flux with no restarts
- [x] Move the Tailscale Ingresses (`ingress-https.yaml`) into `clusters/lab/ingress/`, applied by Flux and still serving the five tailnet hosts
- [x] Move the non-database `netpol/` policies into `clusters/lab/netpol/`. The database policies move in the databases step
- [x] Convert kube-prometheus-stack, Loki, and Alloy into `HelmRelease` objects in `clusters/lab/monitoring/`, using the live merged values. Adopted with no pod recreation
- [x] Convert the Tailscale operator into a `HelmRelease` (`clusters/lab/tailscale/tailscale-operator.yaml`). Its OAuth values are in the sealed `tailscale-oauth-values` secret and come in through `valuesFrom`, so no credentials are committed
- [ ] Question for later: why the Helm releases became HelmReleases, and how to do this by hand. Cover what a manual `helm upgrade` would look like, and the GitOps best practices for Helm
- [x] Convert sealed-secrets, cert-manager, and CloudNativePG into `HelmRelease` objects in `clusters/lab/operators/`. Charts pinned to the installed versions, with no pod recreation and CRDs and the sealed key intact
- [x] Barman Cloud plugin v0.16.0: vendored into `clusters/lab/barman-plugin/manifest.yaml`. The live cluster matched the upstream manifest exactly, so the pod, CRDs, and ObjectStore were not recreated. Upgrades mean replacing that file with the new release manifest
- [x] Deleted the stale root value files (`monitoring-values.yaml`, `loki-values.yaml`, `alloy-values.yaml`, `grafana-lan-values.yaml`, `prometheus-lan-values.yaml`) now that the HelmReleases hold their values
- [x] Move the databases and Garage into `clusters/lab/databases/`: the Cluster, scheduled backup, ObjectStore, PodMonitor and alerts, LAN service, Garage, and their network policies. Each matched the live cluster, and the pods, Postgres, and WAL archiving were unchanged afterward. Manual restore and backup test files stay out of the Flux path
- [x] Update README.md's file list, since the manifests moved under `clusters/lab/` (commit `8808dfb`)
- [x] Image automation for both apps: Flux reads the `ci-N` tags from GHCR and writes the chosen image back to git. This needs a read-write deploy key, so bootstrap uses `--read-write-key`. Tested end to end on the frontend (`ci-5`) and the boundary service (`ci-3`), with forced rescans. The five-minute automatic interval is not yet confirmed
- [ ] GitHub commit status: a Flux `Provider` (type `github`) and `Alert` that post each reconcile result to the commit, with its token sealed

## Phase 7: Offsite backups (late stage)
- [ ] Choose the external provider: AWS S3, Backblaze B2, or Cloudflare R2
- [ ] Create a dedicated bucket and a least-privilege IAM user or API key that can only write to that bucket
- [ ] Add the external target to the `Cluster` backup config alongside Garage
- [ ] Copy one backup offsite and confirm it appears in the provider's console
- [ ] Restore from the offsite copy into a scratch cluster
- [ ] Set a lifecycle or retention rule and document the cost

## Phase 8: App delivery (CI/CD)
- [x] Frontend repo `cw0/coin-ticker-frontend` (public): Vite React TypeScript starter, Dockerfile on `node:24-alpine` and nginx-unprivileged on port 8080
- [x] Frontend image: GitHub Actions builds `linux/amd64` and `linux/arm64` on each push to `main`, pushed to `ghcr.io/cw0/coin-ticker-frontend` with `sha-<commit>`, `latest`, and `ci-<run number>` tags. The GHCR package is public
- [x] Frontend deployed in the `frontend` namespace, served on LAN port 8081 and at `frontend.<tailnet>.ts.net`. The old website namespace and its placeholder ConfigMap are removed
- [x] Boundary repo `cw0/coinbase-feed` (public): barebones Go module (`github.com/cw0/coinbase-feed`) that starts and waits for a shutdown signal. The Coinbase feed logic is not written yet
- [x] Boundary image: distroless non-root image, built for amd64 and arm64 with the same workflow pattern, pushed to `ghcr.io/cw0/coinbase-feed`. The GHCR package is public
- [x] Boundary deployed in the `coinbase-feed` namespace (numeric UID 65532, required by `runAsNonRoot`)
- [ ] Confirm the five-minute automatic image check deploys a push without a manual reconcile
- [ ] Neither app has tests or lint in CI yet

## Done outside the original plan
- [x] Decommissioned the older Pis (armv6l boards)
- [x] Removed Docker from lab-1
- [x] Cleared the stale Docker Swarm state on lab-1 with `docker swarm leave --force`. Other nodes are not confirmed clean
- [x] Installed k3s on lab-1, lab-2, lab-3 (servers) and lab-4 (agent)
- [x] Garage deployed in the `garage` namespace as the backup target for `lab-pg`, pinned to lab-4 with a 50Gi `local-path` volume
- [x] JupyterLab in the `notebooks` namespace, with a LoadBalancer on port 8888, a token secret, and a NetworkPolicy. Juno Connect on the phone is confirmed working
- [x] Created the private `cw0/jupyter-notebooks` repo (local clone at `~/dev/jupyter-notebooks`), with a README, `.gitignore`, and an `nbstripout` filter in `.gitattributes`. Commit `be8170e`
- [ ] Clone `jupyter-notebooks` into `/home/jovyan/work` from a Jupyter terminal, entering the GitHub token by hand. Git may be missing from the `base-notebook` image; if so, add it to the image
- [ ] Install `nbstripout` and run `nbstripout --install` in each clone of `jupyter-notebooks`

## Open questions
- Answered: every OS disk is an SD card. SSD replacement is a planned hardware item
- Answered: all four are on Wi-Fi. The Ethernet move is a planned hardware item
- Answered: Docker is uninstalled on all four nodes, and its leftover bridges are removed, so no Swarm can be active
- Answered: the Xfinity gateway doesn't offer DHCP reservations, so the Pis use static addresses instead
- Answered: lab-pg-1's pod was recreated by the earlier failover test, which explains its younger age than its PVC

## Next step
- Trigger a real rule end to end (for example, scale a test deployment or pause backups briefly) to confirm an email arrives for a rule, not just the test alert
- Confirm the automatic image check deploys a new build without a manual reconcile (see Phase 8)
- Hardware when ready: Ethernet move and SSD replacement

## Phase 9: Streaming pipeline (later)
- [ ] Kafka on the cluster with the Strimzi operator, sized for the 8 GB Pis (single broker first)
- [ ] Boundary service publishes Coinbase market data to a Kafka topic (depends on the feed logic in `coinbase-feed`)
- [ ] Debezium CDC from `lab-pg` into Kafka
- [ ] Flink job that reads the Kafka topics and writes results (Flink has to fit the Pi memory budget)
- [ ] dbt transformations on the processed data
- [ ] Iceberg as the storage format, after the Flink and dbt steps work
- [ ] Monitoring for Kafka and Flink added to Grafana, with the same ServiceMonitor and alert pattern as `lab-pg`
- Memory budget (estimates, not measured; re-measure once the boundary service publishes real traffic):
  - Kafka single broker in KRaft mode: about 1–1.5 GB. Set the JVM heap explicitly, for example 512m–1g
  - Strimzi cluster and entity operators: about 300–400 MB
  - Flink with one JobManager and one TaskManager: about 1.5–2.5 GB. Shrink the TaskManager to about 1 GB process memory for small windowed aggregations
  - dbt: about 300–500 MB while a run is active. Run it as a CronJob
  - Query engine for Iceberg and dbt (DuckDB, Trino, or Spark): not chosen yet. DuckDB is the lightest; Trino or Spark would take several GB
  - Total without the query engine: about 3–5 GB across the cluster. About 32 GB total, about 11 GB in use now
- Placement: pin Kafka and Flink to lab-3 and lab-4 so lab-1 (already at 47% memory, and it runs Prometheus) doesn't fill up
- Storage: SD cards wear under continuous writes from Kafka logs and Flink checkpoints. Plan the SSD replacement before the pipeline runs long-term. Flink checkpoints go to Garage (S3), not local disk
- Data volume estimate: 100 messages per second at about 250 bytes each is about 2 GB a day. Actual rate depends on the Coinbase channels and products subscribed

## Cleanup later (Windows Docker)
- [ ] Delete the backups made while fixing Docker Desktop: `C:\Users\<user>\AppData\Local\Docker\run.stale-backup` and `C:\Users\<user>\AppData\Local\docker-secrets-engine.stale-backup`
- [ ] Remove leftover Docker folders that couldn't be deleted (they need admin rights): `C:\ProgramData\DockerDesktop` and `C:\Program Files\Docker` if still present
- [ ] Check `C:\Users\<user>\AppData\Local\Docker` for any remaining stale sockets
