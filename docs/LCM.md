# LCM: k3s upgrade runbook (kates1/2/3)

Scope: patch and minor upgrades with the playbooks in this repo, plus the Rook chart bump and the final kernel reboot. The cluster is a three-node HA embedded-etcd k3s cluster with Rook-Ceph. Current k3s: `v1.35.0+k3s1`. Target: `v1.37.4+k3s1` (latest 1.37 patch at time of review), then the pending kernel reboot. Upgrade one Kubernetes minor per window and pin every version.

## 1. Path

| # | Step | Version | When |
|---|---|---|---|
| 1 | k3s patch | `v1.35.0+k3s1` -> `v1.35.12+k3s1` | first window |
| 2 | Rook chart | `v1.19.0` -> `v1.19.12` -> `v1.20.11` -> `v1.21.4` | after step 1, before step 3 |
| 3 | k3s minor | `v1.35.12+k3s1` -> `v1.36.8+k3s1` | after step 2 |
| 4 | k3s minor | `v1.36.8+k3s1` -> `v1.37.4+k3s1` | after step 3 |
| 5 | kernel reboot | `6.8.0-149` -> `6.8.0-155` | after step 4 |
| 6 | future minor | `v1.37.4+k3s1` -> next stable | repeat |

Rules:

- One Kubernetes minor per window. Never jump `1.35` -> `1.37`.
- Rook must be at least `v1.20.x` before 1.36. Rook v1.19 supports Kubernetes 1.30-1.35 only; Rook 1.20 supports 1.31-1.37; Rook 1.21 supports 1.32-1.37.
- Do not combine the Rook bump, a k3s minor, and the reboot in one window.
- Pin `k3s_version` in the inventory. Never use the `stable` channel.
- Every window gets its own etcd snapshots and health gate.
- Versions were rechecked on 2026-12-18. If a newer patch exists on execution day, use the latest patch of the same minor (do not substitute a newer minor).

### Cluster facts

| | kates1 | kates2 | kates3 |
|---|---|---|---|
| IP / ssh port | 95.217.88.156 / 2849 | 95.217.145.242 / 2849 | 95.216.73.32 / 2849 |
| Role | etcd + control-plane, mon, mgr, **2x MDS**, 2 OSD | etcd + control-plane, mon, mgr, **RGW**, 2 OSD | etcd + control-plane, mon, 2 OSD |
| Root disk free | 17G (65% used) | 16G (67% used) | 18G (62% used) |
| Running kernel | 6.8.0-149-generic | 6.8.0-149-generic | 6.8.0-149-generic |

Observed 2026-12-18. All three have `6.8.0-155-generic` installed and `/var/run/reboot-required` set. Both MDS daemons are on kates1 and the only RGW is on kates2, so draining/rebooting kates1 takes CephFS down and draining/rebooting kates2 takes S3 down. kates3 holds neither. (Recheck placement before the reboot window; Rook may reschedule daemons.)

## 2. Before every window

### 2.1 Run the repo playbook, not the installed collection

`ansible-galaxy collection list` shows `k3s.orchestration 1.1.1`; that is not this branch. Do not run `k3s.orchestration.upgrade`.

```bash
cd k3s-ansible && git checkout opencommit
source ./ipaddresses.sh
export OPENCOMMIT_TOKEN=...
export ANSIBLE_CONFIG=$PWD/ansible.opencommit.cfg
ansible-galaxy collection install -r collections/requirements.yml
ansible -i inventory server -m ping
ansible-playbook playbooks/upgrade.yml -i inventory --syntax-check
```

You are prompted for the sudo password once per `ansible-playbook` run.

### 2.2 Inventory must contain

```yaml
    k3s_version: v1.35.12+k3s1   # the target for this window
    k3s_server_config_mode: "0600"
    server_config_yaml: |
      flannel-arg:
        - "mtu=1450"
      disable:
        - servicelb
```

The role rewrites `/etc/rancher/k3s/config.yaml` completely. Without `server_config_yaml`, the live `mtu=1450` is lost and `servicelb` is no longer disabled (k3s would start its built-in ServiceLB again). Without `0600`, the token is written world-readable.

Expected result: kates1 gets `token`, `tls-san`, `cluster-init`, `flannel-arg`, `disable`; kates2/3 get `token`, `tls-san`, `server: https://95.217.88.156:6443`, `flannel-arg`, `disable`.

### 2.3 Token hash

```bash
printf %s "$OPENCOMMIT_TOKEN" | shasum -a 256
ssh -t kates1 'sudo sed -n "s/^K3S_TOKEN=//p" /etc/systemd/system/k3s.service.env | tr -d "\n" | sha256sum'
```

The two hashes must be identical. The real token is in `/etc/systemd/system/k3s.service.env` or `/var/lib/rancher/k3s/server/token` (the part after the last `:`). Do not proceed if they differ.

### 2.4 Baseline gate

On kates1 as `bs`, run `export KUBECONFIG=$HOME/.kube/config`. Plain `kubectl` tries `/etc/rancher/k3s/k3s.yaml` and fails with permission denied.

Baseline observed 2026-12-18 (recheck before the window):

| Check | Expected / observed |
|---|---|
| Nodes | 3x Ready on `v1.35.0+k3s1` |
| Non-Running pods | none expected; on 2026-12-18 two `Error` pods in `renovate-operator` (`patchbot-...`, likely failed Renovate jobs). Delete them or treat them as a known exception |
| etcd voters | kates1/2/3 all `True` |
| Rook operator | `docker.io/rook/ceph:v1.19.0` |
| Ceph | `HEALTH_OK`, 433/433 PGs `active+clean`, 6/6 OSD up/in, 3 mons in quorum |
| MDS | 1 active + 1 hot standby-replay, both on kates1 |
| RGW | 1 daemon, on kates2 |
| ArgoCD | all applications `Synced`/`Healthy` |

After the Rook bump, the operator image changes to the chart version you deployed; keep the rest of the baseline. Reconfirm MDS/RGW placement before the reboot window (Rook may reschedule them).

```bash
kubectl get nodes -o wide
kubectl get pods -A | grep -vE 'Running|Completed'
kubectl get pdb -A
kubectl get nodes -l node-role.kubernetes.io/etcd=true \
  -o jsonpath='{range .items[*]}{.metadata.name}={.status.conditions[?(@.type=="EtcdIsVoter")].status}{"\n"}{end}'
kubectl -n rook-ceph get cephcluster
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
```

Gate: `HEALTH_OK` (or only a known, understood warning). No mon low-space, no OSD down, no PG degraded, 3 mons in quorum, 6 OSD up/in. Any new warning means stop.

If a mon reports low space, clean up before the window:

```bash
ssh -t kates1 'sudo apt-get clean; sudo journalctl --vacuum-size=500M; du -xh / --max-depth=2 2>/dev/null | sort -rh | head -15'
```

Find the usage before deleting anything. Do not remove the running kernel.

### 2.5 Disk, GitHub and snapshots

```bash
for h in kates1 kates2 kates3; do ssh $h 'df -h /; df -i /'; done
for h in kates1 kates2 kates3; do
  ssh $h 'curl -sIL -m 20 https://github.com/k3s-io/k3s/releases/download/v1.35.12%2Bk3s1/k3s | grep -m1 HTTP'
done
for h in kates1 kates2 kates3; do
  ssh -t $h 'sudo k3s etcd-snapshot save --name pre-v1.35.12 && sudo k3s etcd-snapshot ls | tail -5'
done
```

Substitute the target version in the GitHub URL and snapshot name for later windows. Free space if a node is over about 85%. Snapshots land in `/var/lib/rancher/k3s/server/db/snapshots`; copy one off-node. Etcd snapshots do not contain Ceph data.

### 2.6 What the playbook does

- `playbooks/upgrade.yml` runs servers with `serial: 1`. For each node it stops k3s, rewrites `config.yaml`, runs the install script for the target version, and restarts k3s.
- There is no health gate and no drain. `KillMode=process` keeps containerd shims and pods running while k3s restarts.
- Never run it against all nodes at once. Use `--limit`, one node at a time, and gate by hand (section 4).
- The role will not downgrade. It only acts when the installed version is `<=` `k3s_version`.
- `--check` is not a useful preview; the config write is skipped in check mode.

### 2.7 Announce the window

Users should expect brief API, CephFS and S3 blips, but no data loss.

## 3. Rook chart bump

**When: after `v1.35.12+k3s1`, before `v1.36.8+k3s1`.**

In the infra repo, bump the Rook Helm chart in this order (use the latest patch in each line on execution day):

| Step | Chart version | Note |
|---|---|---|
| 1 | `v1.19.12` | latest 1.19 patch |
| 2 | `v1.20.11` | latest 1.20 patch; supports Kubernetes 1.31-1.37; minimum line for 1.36 |
| 3 | `v1.21.4` | current line; supports Kubernetes 1.32-1.37 |

Rook v1.19 supports Kubernetes 1.30-1.35 only. 1.36 and 1.37 need at least Rook 1.20.x. Do not start the 1.36 upgrade until the Rook rollout is healthy. Follow the Rook release/upgrade notes for chart-specific changes (CRDs, CSI operator resources, and any key-rotation/CVE guidance called out by the target release). Rook 1.21 requires Ceph msgrv2 by default, but `rook-ceph-cluster-values.yaml` already sets `network.connections.requireMsgr2: false`, so nothing changes unless you remove that line (kernel 5.11+ required; nodes are on 6.8.x). This is separate from `playbooks/upgrade.yml`, which only upgrades k3s.

### 3.1 Helm upgrade procedure

Rook was installed with Helm as two releases in namespace `rook-ceph`: the operator (`rook-ceph`, values `rook-ceph-values.yaml` in the repo root) and the cluster (`rook-ceph-cluster`, values `rook-ceph-cluster-values.yaml` in the repo root). Upgrade both, operator first, once per chart version in the table above (`v1.19.12`, then `v1.20.11`, then `v1.21.4`). Both charts must be on the same version. Read the release notes of the target version first.

**Fix the values files before the first bump.** Both files are full copies of the 1.19.0 chart defaults, so `-f` freezes every default at 1.19.0:

- `rook-ceph-values.yaml` pins `image.tag: v1.19.0` and the `tag:` of `csi.cephcsi`, `csi.registrar`, `csi.provisioner`, `csi.snapshotter`, `csi.attacher`, `csi.resizer` and `csi.csiAddons`. Delete these `tag:` lines (keep `repository`). Otherwise `helm upgrade` succeeds but the operator stays on `v1.19.0` and CSI stays on the old images.
- `rook-ceph-cluster-values.yaml` has `toolbox.enabled: false`, but this runbook uses `deploy/rook-ceph-tools`. Check who owns it: `kubectl -n rook-ceph get deploy rook-ceph-tools -L app.kubernetes.io/managed-by`. If it says `Helm`, set `toolbox.enabled: true` first, or the upgrade deletes the toolbox. If not, leave it.
- Check that the files match what is deployed: `helm get values -n rook-ceph rook-ceph` and `helm get values -n rook-ceph rook-ceph-cluster`. Then diff each file against `helm show values rook-release/<chart> --version $ROOK_VERSION` for new keys.
- Optional for the window: set `cephClusterSpec.upgradeOSDRequiresHealthyPGs: true` so OSD restarts wait for clean PGs.

```bash
# Helm client must be installed (helm version); refresh the repo
helm repo update rook-release
helm search repo rook-release/rook-ceph --versions | head

# Set per step; keep the same version for operator and cluster
export ROOK_VERSION=v1.19.12

# 1. Operator (preview first with: helm diff upgrade ... or helm upgrade --dry-run ...)
helm upgrade --namespace rook-ceph rook-ceph rook-release/rook-ceph \
  --version $ROOK_VERSION -f rook-ceph-values.yaml
kubectl -n rook-ceph rollout status deploy/rook-ceph-operator
kubectl -n rook-ceph get deploy rook-ceph-operator -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'  # must show $ROOK_VERSION

# 2. Cluster (only after the operator is Running and Ceph is HEALTH_OK)
helm upgrade --namespace rook-ceph rook-ceph-cluster rook-release/rook-ceph-cluster \
  --version $ROOK_VERSION --set operatorNamespace=rook-ceph \
  -f rook-ceph-cluster-values.yaml
```

Gate before the next chart version (the operator rolls mons, mgrs, OSDs, MDS and RGW one by one; wait for it to finish):

```bash
kubectl -n rook-ceph get cephcluster                       # Phase Ready, Ceph version as expected
kubectl -n rook-ceph get deploy -l rook_cluster=rook-ceph -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels.rook-version}{"\n"}{end}'
kubectl -n rook-ceph get pods | grep -vE 'Running|Completed'
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
```

- All Rook-managed deployments must report the new `rook-version` and Ceph must be `HEALTH_OK` with all PGs `active+clean` before the next step.
- If a new chart needs new values keys, add them to the two files in the repo root and commit them with the bump.
- Helm does not upgrade CRDs on `helm upgrade` for most charts. Check the release notes; the `rook-ceph` chart installs CRDs unless `crds.enabled: false` is set in its values.
- Do not skip a minor line (`1.19` -> `1.21`). Do not roll back the Rook chart across a minor; fix forward.
- If Rook is managed by ArgoCD instead of the CLI, bump the chart `targetRevision` in the infra repo, not with `helm upgrade`, so the app stays `Synced`.

### 3.2 Expected downtime

No outage is expected, only short blips. Checked against `rook-ceph-cluster-values.yaml`:

- **No Ceph upgrade.** The Ceph image is pinned (`cephImage.tag: v19.2.3`), so the bump only relabels and rolls the Rook daemons. Confirm in the release notes that each Rook line supports Ceph 19.2.3; do not change the Ceph image in the same window.
- **S3: blip.** `gateway.instances: 1`, so the RGW restart (seconds to about 2 minutes) takes S3 down. Set `instances: 2` beforehand if that is not acceptable.
- **CephFS: blip.** `activeCount: 1` with `activeStandby: true`; the failover stalls CephFS for seconds to tens of seconds.
- **RBD, mons, mgr, OSDs: none expected.** 3 mons, 2 mgrs, 3x replicated pools; OSDs restart one at a time. Short PG peering warnings are normal.
- **CSI:** existing mounts keep working; provisioning and attach are briefly delayed during the operator rollout.
- `skipUpgradeChecks: false` and `continueUpgradeAfterChecksEvenIfNotHealthy: false` are set: Rook pauses instead of pushing on. Keep them.

## 4. Upgrade loop (repeat for every k3s window)

### 4.1 Set the version

Edit `inventory/k3s-ansible.yml` with the target for this window, then check the syntax:

```bash
source ./ipaddresses.sh
export OPENCOMMIT_TOKEN=...
export ANSIBLE_CONFIG=$PWD/ansible.opencommit.cfg
export KUBECONFIG=$HOME/.kube/config
ansible-playbook playbooks/upgrade.yml -i inventory --syntax-check
```

### 4.2 Roll one node at a time

Order: **kates2, kates3, kates1.** kates1 is last because it is the API endpoint the others join through and your kubeconfig points at it.

```bash
# optional insurance; unset at the end
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd set noout
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd set nobackfill
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd set norebalance

ansible-playbook playbooks/upgrade.yml -i inventory --limit kates2
# gate
ansible-playbook playbooks/upgrade.yml -i inventory --limit kates3
# gate
ansible-playbook playbooks/upgrade.yml -i inventory --limit kates1
# gate
```

### 4.3 Gate after each node

All of this must be green before touching the next node:

```bash
ssh <n> 'k3s --version | head -1; systemctl is-active k3s'
ssh -t <n> 'sudo cat /etc/rancher/k3s/config.yaml | sed -E "s/(token:).*/\1 <redacted>/"; sudo stat -c "%a %n" /etc/rancher/k3s/config.yaml'
ssh <n> 'ip -o link show flannel.1 | grep -o "mtu [0-9]*"'

kubectl get nodes -o wide
kubectl get nodes -l node-role.kubernetes.io/etcd=true \
  -o jsonpath='{range .items[*]}{.metadata.name}={.status.conditions[?(@.type=="EtcdIsVoter")].status}{"\n"}{end}'
kubectl get pods -A | grep -vE 'Running|Completed'
kubectl -n argocd get applications
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
```

Expected:

- `k3s --version` shows the target version and `systemctl is-active k3s` says `active`.
- `config.yaml` has `flannel-arg` with `mtu=1450` and `disable: [servicelb]`, mode `600`.
- `flannel.1` reports `mtu 1450`.
- The node is `Ready` on the target version; the other two are unchanged.
- All etcd voters are `True`.
- No pods outside `Running`/`Completed`.
- All ArgoCD applications are `Synced`/`Healthy`.
- Ceph is `HEALTH_OK` (or only a known, understood warning); all PGs `active+clean`, 3 mons in quorum, 6 OSD up/in.

Wait for PGs to return to `active+clean` before the next node. Budget roughly 15-30 minutes per node for a minor bump, longer for the 1.37 etcd hop.

**Stop and do not proceed** if the node is not `Ready` after about 5 minutes, an etcd member is not a voter, an OSD is down, `config.yaml` is missing `flannel-arg` or `disable: servicelb`, an ArgoCD app is `Degraded`, or Ceph shows a new warning. See section 7.

### 4.4 Finish the window

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd unset noout
kubectl get nodes -o wide
```

Smoke-test RBD, CephFS and S3, then commit the inventory change. Do not commit a token.

## 5. Concrete windows

| Window | From | To | Inventory | Note |
|---|---|---|---|---|
| 1 | `v1.35.0+k3s1` | `v1.35.12+k3s1` | `k3s_version: v1.35.12+k3s1` | patch (latest 1.35.x confirmed 2026-12-18) |
| — | Rook `v1.19.0` | `v1.21.4` (via `v1.19.12`, `v1.20.11`) | infra repo chart | section 3 |
| 2 | `v1.35.12+k3s1` | `v1.36.8+k3s1` | `k3s_version: v1.36.8+k3s1` | minor; containerd moves from 2.1 to 2.3 (`v1.36.8` ships 2.3.8; `v1.36.0` shipped 2.2.3) |
| 3 | `v1.36.8+k3s1` | `v1.37.4+k3s1` | `k3s_version: v1.37.4+k3s1` | minor; includes etcd `3.6` -> `3.7` (`v1.36.8` ships 3.6.17, `v1.37.4` ships 3.7.4) |

Window 3 is the etcd `3.6` -> `3.7` hop. Take fresh snapshots on all three nodes, keep the etcd-voter gate strict, and do not move to the next node while a member is still a learner.

Versions were rechecked on 2026-12-18. If a newer patch exists on execution day, substitute the latest patch of the same minor; do not substitute a newer minor.

## 6. Final reboot pass

Do this after `v1.37.4+k3s1` (or the latest 1.37 patch used). One node at a time:

1. `ceph osd set noout`.
2. `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`. Rook PDBs may block this by design. Four app PDBs allow **0** disruptions and will hang the drain: `forgejo/forgejo-db-primary`, `offen/offen-db-primary`, `docs-staging/docs-website-staging-static-site`, `stichting-staging/stichting-website-staging-static-site`. Plan around them; do not use `--disable-eviction`. As observed 2026-12-18, kates1 holds both MDS (CephFS impact) and kates2 holds the only RGW (S3 impact); kates3 holds neither. Recheck placement before the window.
3. `ansible-playbook playbooks/reboot.yml -i inventory --limit <node>`.
4. Wait for Ready and the Ceph baseline, then `kubectl uncordon <node>`.
5. Next node. `ceph osd unset noout` at the end.

After the pass:

```bash
for h in kates1 kates2 kates3; do
  ssh $h 'uname -r; test -f /var/run/reboot-required && echo "reboot still required" || echo "reboot clear"'
done
```

All three should report `6.8.0-155-generic` (or the pending kernel at execution time) and `reboot clear`. Then clean up on each node:

```bash
# only after confirming uname -r is the new kernel
for h in kates1 kates2 kates3; do
  ssh -t $h 'sudo apt-get autoremove --purge -y && sudo apt-get clean && sudo journalctl --vacuum-size=500M'
done
```

## 7. Rollback / when it goes wrong

- **Node won't start.** Read the logs: `ssh <n> 'journalctl -u k3s -n 100 --no-pager'`. Likely causes are a bad `config.yaml`, a full disk or MTU.
- **Bad config.** Fix `/etc/rancher/k3s/config.yaml` by hand (token, `tls-san`, `server: https://95.217.88.156:6443` on kates2/3, `flannel-arg`, `disable: [servicelb]`), then `sudo systemctl restart k3s`.
- **Need to downgrade.** Same minor only. The role will not do it:
  ```bash
  ssh -t <n> 'sudo INSTALL_K3S_VERSION=<previous> INSTALL_K3S_SKIP_START=true /usr/local/bin/k3s-install.sh && sudo systemctl restart k3s'
  ```
- **etcd lost quorum or is corrupted.** Restore the pre-window snapshot with `k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>` on one node, then rejoin the others. This is a last resort. After etcd 3.7, a binary downgrade to 3.6 is not a supported rollback path.
- **Ceph warning.** Stop and keep Ceph untouched. Do not remove OSDs or mons.

## 8. Future minors (1.38+)

Check the next version:

```bash
curl -sS https://update.k3s.io/v1-release/channels \
  | jq -r '.data[] | select(.id=="v1.38") | .latest'
```

Before starting, check the Rook support matrix at https://rook.io/docs/rook/latest-release/Getting-Started/Prerequisites/prerequisites/. If Rook does not list the target minor as supported, bump Rook first, then repeat sections 2 and 4 for k3s and schedule the reboot pass (section 6) when needed. Pin `k3s_version`; do one minor per window.

## 9. Checklist

- [ ] `v1.35.12+k3s1`: pre-flight, token hash, inventory MTU/`0600`, baseline, snapshots, kates2 -> kates3 -> kates1 gates, commit
- [ ] Rook chart `v1.19.12` -> `v1.20.11` -> `v1.21.4`, rollout healthy (check release notes / CRD+CSI operator steps)
- [ ] `v1.36.8+k3s1`: pre-flight, baseline, snapshots, kates2 -> kates3 -> kates1 gates, commit
- [ ] `v1.37.4+k3s1`: pre-flight, fresh snapshots (etcd `3.6` -> `3.7`), kates2 -> kates3 -> kates1 gates, commit
- [ ] `noout` unset, RBD/CephFS/S3 smoke tests passed
- [ ] Reboot pass done; `uname -r` is `6.8.0-155-generic` (or pending kernel at execution time); `/var/run/reboot-required` is gone
- [ ] Old kernels and disk cleaned up
- [ ] Next minor: Rook support checked first
