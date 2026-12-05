# Cloud-Native Kubernetes & Observability Lab (`k3s` + Calico + Prometheus/Grafana)

A local cloud-native infrastructure lab on Linux (`k3s`) demonstrating CNI networking with **Calico**, **zero-trust NetworkPolicies**, **Prometheus/Grafana observability**, and packet-level root-cause troubleshooting.

## Architecture
- **Cluster:** Lightweight Kubernetes (`k3s`) provisioned with Flannel disabled (`--flannel-backend=none`)
- **CNI & Security:** Project Calico (VXLAN overlay + host `cali*` veth routing) enforcing ingress `NetworkPolicy` isolation
- **Workloads (`telco-app` namespace):**
  - `api-gateway`: 2-replica NGINX deployment exposed via NodePort (`30080`) with HTTP liveness probes
  - `redis-cache`: Single-replica Redis backend restricted strictly to `app=gateway` ingress on TCP `6379`
- **Observability (`monitoring` namespace):** `kube-prometheus-stack` deployed via Helm (`NodePort 30300`)

## Repository Structure
```text
k8s-telco-observability-lab/
├── manifests/
│    ├── app.yaml
⌂    └── network-policy.yaml
├── logs/
┈    ☜── calico-host-routing.txt
│    └── tcpdump-blocked-6379.txt
├── screenshots/
└── README.md
```

## Fault-Injection & Troubleshooting
1. **Zero-Trust NetworkPolicy Verification:** Verified that an unlabeled `rogue-pod` running `nc -zv redis-svc 6379` times out while `app=gateway` pods can reach Redis; inspected `cali*` veth interfaces, `vxlan.calico` (`MTU 1450`), `/32` host routes, and `tcpdump` packet captures.
2. **RollingUpdate Image-Pull Failure & Rollback:** Simulated `ErrImagePull`/`ImagePullBackOff` on `redis-cache`, inspected events via `kubectl describe pod`, and rolled back cleanly to `redis:7-alpine`.
