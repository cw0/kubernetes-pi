# Kubernetes PI lab

A k3s cluster on four Raspberry Pi 5 boards (8 GB each) running PostgreSQL with CloudNativePG (CNPG). Backups go to Garage, a self-hosted S3-compatible store that runs in the cluster.

## Nodes

| Node  | Role                   |
|-------|------------------------|
| lab-1 | k3s server, admin node |
| lab-2 | k3s server             |
| lab-3 | k3s server             |
| lab-4 | k3s agent, runs Garage |

## Files

- `garage.yaml`: Garage StatefulSet and Service (namespace `garage`), pinned to lab-4
- `lab-pg.yaml`: CNPG `Cluster` `lab-pg`, 3 instances, backups to Garage
- `lab-pg-scheduled-backup.yaml`: daily backup at 03:00
- `lab-pg-backup-test.yaml`, `lab-pg-backup-2.yaml`: manual `Backup` examples
- `lab-pg-restore.yaml`: restore test into a scratch cluster

## Not in this repo

Keep these out of git. Each one is either a secret or a value that has to be recreated on a rebuild:

- `garage.toml`: stored as the `garage-config` secret in namespace `garage`
- The `garage-s3` secret in namespace `databases`: holds the Garage access key
- `/root/k3s-token` on lab-1: the k3s join token
- `/etc/rancher/k3s/k3s.yaml`: the kubeconfig
- The Garage node ID and layout: get the ID with `garage status` after a rebuild

## Rebuild order

1. Set hostnames, static addresses, and `/etc/hosts` on all four nodes. Turn swap off and enable the memory cgroup.
2. Install k3s: servers lab-1 to lab-3 with the token file, and the lab-4 agent.
3. Install the CNPG operator with Helm into `cnpg-system`.
4. Create namespace `garage` and the `garage-config` secret, then apply `garage.yaml`.
5. Assign the Garage layout, create the `cnpg-backups` bucket, and create a key with bucket access.
6. Create the `garage-s3` secret in namespace `databases`.
7. Apply `lab-pg.yaml` and `lab-pg-scheduled-backup.yaml`.

## Backups

- Bucket `cnpg-backups`, path `lab-pg`, with a 7-day retention policy.
- Garage runs with `replication_factor = 1`, so backup data lives on lab-4's disk. An offsite copy is planned.
- Restore tested into `lab-pg-restore`.
- Uses CNPG's native `barmanObjectStore`, which is deprecated. Migrate to the Barman Cloud Plugin before upgrading CNPG to 1.32.

See `TODO.md` in the project folder for the full plan and status.
