# Kubernetes deployment (spin.tuanpham.nl)

```
push to main ─▶ GitHub Actions: test ─▶ build + push ghcr.io/atp-h/spin-app-{backend,frontend}:sha-<7>
                                     ─▶ commit new tags to k8s/app/kustomization.yaml  [skip ci]
Argo CD (in cluster) ─ polls the repo (~3 min) ─▶ syncs k8s/app ─▶ rolling update

Internet ─▶ Cloudflare (proxied) ─▶ router :443 ─▶ Traefik 192.168.1.240 (MetalLB)
             ─▶ Ingress spin.tuanpham.nl:  /api ─▶ spin-backend:5000   / ─▶ spin-frontend:3000
TLS: cert-manager, Let's Encrypt via Cloudflare DNS-01 (secret spin-tuanpham-nl-tls)
```

| Path | What | Who applies it |
|------|------|----------------|
| `k8s/app/` | namespace, PVC (2Gi rook-ceph-block), backend (1 replica, Recreate), frontend (2 replicas), Ingress + HTTPS redirect, default-deny NetworkPolicies | Argo CD |
| `k8s/bootstrap/cluster-issuer.yaml` | Let's Encrypt ClusterIssuer (Cloudflare DNS-01) | you, once |
| `k8s/bootstrap/argocd-application.yaml` | Argo CD Application for `k8s/app` | you, once |
| `k8s/bootstrap/migrate-pod.yaml` | helper pod to copy an existing `wheels.db` into the volume | you, once |
| `.github/workflows/deploy.yml` | test → build → push → bump tags | GitHub |

Secrets are never in git. They are created by hand (steps 2 and 4).

## One-time setup

### 0. Outside the cluster
- **Router:** forward TCP 443 (and 80 for the redirect) to `192.168.1.240`.
- **Cloudflare DNS:** `spin` A/AAAA record → your public IP, proxied. SSL/TLS mode **Full (strict)**.
- **Cloudflare API token:** *Zone → DNS → Edit*, limited to zone `tuanpham.nl`.

### 1. First image build
Push the repo to `main`. The workflow builds `sha-<7>` images and commits the tags.
The packages inherit the public visibility of the repository, so no pull secret is needed (verified: anonymous pulls return 200). If they ever become private, make them public under Package settings or add an `imagePullSecret`.

### 2. TLS issuer
```bash
kubectl -n cert-manager create secret generic cloudflare-api-token --from-literal=api-token='<TOKEN>'
ACME_EMAIL='<your email>' envsubst < k8s/bootstrap/cluster-issuer.yaml | kubectl apply -f -
kubectl get clusterissuer letsencrypt-cloudflare      # READY True
```

### 3. Argo CD (installed 2026-12-27: chart 10.20.14, Argo CD v3.6.7)
Values live outside this repo in `~/homelab/helm/argocd/values.yaml` (no Dex, no notifications, resource limits).
```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm upgrade --install argocd argo/argo-cd --version 10.20.14 -n argocd --create-namespace -f ~/homelab/helm/argocd/values.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8080:443   # UI at https://localhost:8080 (admin)
```

### 4. Namespace, app secret, data migration
```bash
kubectl apply -f k8s/app/namespace.yaml
kubectl -n spin-app create secret generic spin-app-secrets --from-literal=APP_PIN='<pin, or empty to disable>'
kubectl apply -f k8s/app/pvc.yaml
```
To keep the existing data:
1. Stop the old docker-compose backend (`docker compose stop backend`). That checkpoints SQLite's WAL into `wheels.db`.
2. Copy `backend/wheels.db` from the Docker host to this machine.
3. Copy it into the volume:
```bash
kubectl apply -f k8s/bootstrap/migrate-pod.yaml
kubectl -n spin-app wait --for=condition=Ready pod/spin-migrate
kubectl cp ./wheels.db spin-app/spin-migrate:/data/wheels.db
kubectl -n spin-app exec spin-migrate -- ls -l /data
kubectl -n spin-app delete pod spin-migrate
```
Skip the copy to start with an empty database. The backend creates the schema on first start.

### 5. Hand over to Argo CD
```bash
kubectl apply -f k8s/bootstrap/argocd-application.yaml
kubectl -n argocd get application spin-app -w        # Synced / Healthy
```

## Verify
```bash
kubectl -n spin-app rollout status deploy/spin-backend
kubectl -n spin-app rollout status deploy/spin-frontend
kubectl -n spin-app get pods,ingress,certificate
curl -sI https://spin.tuanpham.nl | head -1
curl -s https://spin.tuanpham.nl/api/version
```

## Day to day
- **Deploy:** push to `main`. Live about 5 minutes later (CI build + Argo CD poll). Pushes that only touch `docs/`, `k8s/` or `*.md` skip the image build.
- **Roll back:** `git revert` the `deploy: spin-app sha-…` commit (or pin older tags in `k8s/app/kustomization.yaml`) and push. Argo CD will revert any manual `kubectl rollout undo`.
- **Backups:** the backend writes a daily copy to `/data/backups` on the same volume, keeping 7. For off-volume copies: `kubectl -n spin-app exec deploy/spin-backend -- ls /data/backups` and `kubectl cp` one out.
- **Logs:** `kubectl -n spin-app logs deploy/spin-backend`.

## Design notes
- **One backend replica, `Recreate`:** SQLite on a ReadWriteOnce volume allows a single writer.
- **Same-origin routing:** the frontend calls relative `/api/...` on any non-localhost host (`frontend/src/api.js`), so the backend needs no CORS setup.
- **Hardening:** non-root (uid 1000), read-only root filesystem, all capabilities dropped, no service-account token, Pod Security `restricted` on the namespace. Default-deny NetworkPolicy, with only Traefik allowed in and no egress at all.
- **The PVC and namespace carry `Prune=false,Delete=false`,** so deleting the Argo CD Application never deletes the database.
- **Known limitation:** the PIN lockout counts failures per `req.ip`, which inside the cluster is Traefik's address for every visitor (docs/analysis/06 D2).
