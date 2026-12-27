# Spin The Wheel & Beerpong - Web Application

Interactive spin-the-wheel web application and Beerpong competition manager with React frontend and Node.js backend. Built for a group of friends on their phones: everything syncs live between devices.

## 🌟 Features

### 🎡 Spin The Wheel
- **Multiple wheels**, picked from chips at the top: create, rename, duplicate, delete (with undo).
- **Canvas wheel** with rim lights, a ticking pointer, sound, confetti and a random 4–9 s spin.
- **Weighted items**: give an item ×2…×5 the chance (its slice grows too).
- **Bulk paste** a list of items, or **fill the wheel with tonight's present players**.
- **Elimination mode** ("Afvalrace"): the winner leaves the wheel after each spin.
- **Party mode**: a fullscreen wheel for a TV or tablet.
- **History & leaderboard** per wheel.

### 🍺 Beerpong
- **Players** with emoji avatars and a presence switch. **Evenings**: start a new evening to reset presence and tonight's standings.
- **Standings** for players or duos, tonight or all-time, with **Elo ratings**, win streaks, and highlights (best duo, on fire). Tap a player for best partner and nemesis.
- **Play modes**
  - ⚡ **Quick match**: pick four players, or let the wheel **spin for teams**.
  - 👑 **Winner stays on**: a shared queue; the winner keeps the table, the loser goes to the back.
  - 🏆 **Tournament**: random duos from present players in a knock-out bracket (byes handled).
- **History** grouped per evening; matches can also be entered by hand. Ties are rejected and the winner is derived from the score.

### 📱 App
- Bottom tab bar on phones, two-column wheel page on desktop.
- **Live updates**: changes from other phones appear within ~4 seconds.
- **Optional PIN** for deleting and for starting a new evening.
- **Installable (PWA)**: add to home screen; the app shell works offline.
- **Daily database backups** (last 7 kept).

## 🛠 Tech Stack
- **Frontend**: React 18 (Create React App), plain CSS.
- **Backend**: Node.js, Express, SQLite (`better-sqlite3`).
- **Runtime**: Node.js 22 LTS.
- **Containerization**: Docker & Docker Compose; Kubernetes (k3s) with Argo CD for production.
- **CI/CD**: GitHub Actions → GHCR → Argo CD.

## 📁 Project Structure

```
spin-app/
├── frontend/
│   ├── public/                  # index.html, manifest.json, service-worker.js, icons
│   └── src/
│       ├── App.js               # Shell: header, navigation, PIN prompt, toasts
│       ├── api.js               # API base URL + PIN header
│       ├── hooks.js             # Live-update polling, app context
│       ├── components/
│       │   ├── WheelPage.js     # Wheel chips, editor, elimination, party mode
│       │   ├── SpinWheel.js     # Canvas wheel, weighted spin, sound
│       │   ├── ItemList.js      # Item editor (bulk paste, weights)
│       │   ├── BeerpongScoreboard.js  # Loads beerpong data, sub-tabs
│       │   └── beerpong/        # PlayTab, StandingsTab, PlayersTab, HistoryTab, TeamDraw, logic.js
│       ├── __tests__/           # Component and logic tests
│       └── testServer.js        # In-memory fake API used by the tests
├── backend/
│   ├── server.js                # Schema, migrations, API, Elo, backups
│   ├── test/api.test.js         # API tests (node:test)
│   ├── wheels.db                # SQLite database (live data, not for git)
│   └── backups/                 # Daily backups
├── k8s/
│   ├── app/                     # Manifests Argo CD syncs (namespace, PVC, deployments, ingress, network policies)
│   └── bootstrap/               # One-time: TLS issuer, Argo CD Application, data-migration pod
├── .github/workflows/deploy.yml # Test → build images → bump tags in k8s/app
├── docs/
│   ├── kubernetes.md            # Full deployment runbook
│   └── analysis/                # Code-grounded technical documentation
├── Dockerfile.frontend / Dockerfile.backend / docker-compose.yml
└── nginx.conf                   # Example reverse proxy
```

## 🚀 Getting Started

Three ways to run it:

| Option | Use for |
|--------|---------|
| [Kubernetes + Argo CD](#install-on-kubernetes-production) | Production at https://spin.tuanpham.nl, auto-deployed on every push to `main` |
| [Docker Compose](#using-docker-compose) | A single host |
| [Local development](#local-development-without-docker) | Working on the code |

### Install on Kubernetes (production)

```
push to main ─▶ GitHub Actions: test ─▶ build ghcr.io/atp-h/spin-app-{backend,frontend}:sha-<7>
                                     ─▶ commit the new tags to k8s/app/kustomization.yaml
Argo CD (in the cluster) ─▶ notices the commit (≈2-3 min) ─▶ rolls out the new version

Internet ─▶ Cloudflare ─▶ router :443 ─▶ Traefik (192.168.1.240) ─▶ /api → backend, / → frontend
```

**Requirements:** a cluster with Traefik, cert-manager and the `rook-ceph-block` storage class (the k3s homelab has all three). You also need `kubectl` and `helm` with cluster-admin access, and the domain `tuanpham.nl` on Cloudflare.

#### 1. Network and DNS (once, outside the cluster)
- Router: forward TCP **443** (and **80**, for the HTTPS redirect) to `192.168.1.240`.
- Cloudflare DNS: point `spin` at your public IP (proxied) and set SSL/TLS mode to **Full (strict)**.
- Cloudflare API token with **Zone → DNS → Edit** on `tuanpham.nl` (used for the Let's Encrypt certificate).

#### 2. Build the first images
Push to `main`. The **Test, build & deploy** workflow runs the tests, pushes both images to GHCR and commits the image tags.
Because the repository is public, the packages are public too, so the cluster pulls them without credentials. If they ever show as private (GitHub → Packages → Package settings), make them public or add an `imagePullSecret`.

#### 3. TLS certificate issuer
```bash
kubectl -n cert-manager create secret generic cloudflare-api-token --from-literal=api-token='<CLOUDFLARE_TOKEN>'
ACME_EMAIL='<your email>' envsubst < k8s/bootstrap/cluster-issuer.yaml | kubectl apply -f -
kubectl get clusterissuer letsencrypt-cloudflare          # READY should be True
```

#### 4. Argo CD
Already installed on the homelab cluster (chart 10.20.14, Argo CD v3.6.7). To install or upgrade it:
```bash
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm upgrade --install argocd argo/argo-cd --version 10.20.14 \
  -n argocd --create-namespace -f ~/homelab/helm/argocd/values.yaml
```
Open the UI:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8080:443    # https://localhost:8080, user admin
```

#### 5. Namespace, PIN and storage
```bash
kubectl apply -f k8s/app/namespace.yaml
kubectl -n spin-app create secret generic spin-app-secrets --from-literal=APP_PIN='<pin>'   # '' = no PIN
kubectl apply -f k8s/app/pvc.yaml
```

#### 6. Move the existing data (optional)
Skip this step to start with an empty database. To keep the data from a Docker Compose install:
```bash
# on the Docker host: stop the old backend so SQLite writes everything into wheels.db
docker compose stop backend
# copy backend/wheels.db to this machine, then:
kubectl apply -f k8s/bootstrap/migrate-pod.yaml
kubectl -n spin-app wait --for=condition=Ready pod/spin-migrate
kubectl cp ./wheels.db spin-app/spin-migrate:/data/wheels.db
kubectl -n spin-app delete pod spin-migrate
```

#### 7. Hand over to Argo CD
```bash
kubectl apply -f k8s/bootstrap/argocd-application.yaml
kubectl -n argocd get application spin-app -w                # wait for Synced / Healthy
```

#### 8. Check it works
```bash
kubectl -n spin-app get pods,ingress,certificate
curl -s https://spin.tuanpham.nl/api/version
```

**From then on:** push to `main` and the new version is live in ~5 minutes. To roll back, `git revert` the `deploy: spin-app sha-…` commit and push. See [docs/kubernetes.md](docs/kubernetes.md) for backups, logs and design notes.

### Using Docker Compose

1. Optionally create a `.env` file next to `docker-compose.yml`:
   ```bash
   APP_PIN=1234                       # PIN for deleting / starting a new evening (leave out for none)
   CORS_ORIGIN=https://your-domain.com # restrict API access to your site (leave out to allow all)
   ```
2. Build and start the containers:
   ```bash
   docker compose up --build -d
   ```
3. Open http://localhost in your browser (via the nginx config), or http://localhost:3000 directly.

> Installing the app on a phone (PWA) requires the site to be served over **HTTPS** (or `localhost`).

### Local Development (without Docker)

Requires Node.js 22.

```bash
npm run install:all
npm run dev          # backend on :5000, frontend on :3000
```

### Tests

```bash
cd backend && npm ci && npm test              # API tests on a throwaway database
cd frontend && npm ci && CI=true npm test     # component and logic tests
```

## ⚙️ Configuration (backend environment)

| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | `5000` | API port |
| `DB_PATH` | `backend/wheels.db` | SQLite file |
| `APP_PIN` | *(none)* | PIN for deletions and new evenings |
| `CORS_ORIGIN` | *(allow all)* | Comma-separated allowed origins |
| `BACKUP_DIR` | `<db dir>/backups` | Where daily backups go |
| `BACKUPS` | on | Set to `off` to disable backups |

## 🔌 API Endpoints

### Wheels & Spins
- `GET /api/wheels` · `POST /api/wheels` · `POST /api/wheels/:id/update` · `POST /api/wheels/:id/delete` 🔒
- Items are strings or `{ "label": "Pizza", "weight": 2 }` (weight 1–10).
- `POST /api/spins` · `GET /api/wheels/:id/history` · `GET /api/wheels/:id/leaderboard`

### Beerpong
- `GET /api/players`: players with `wins`, `played`, `tonight_wins`, `tonight_played`, `rating` (Elo), `streak`.
- `POST /api/players` · `POST /api/players/:id/toggle-presence` · `POST /api/players/:id/emoji` · `POST /api/players/:id/delete` 🔒
- `GET /api/players/:id/stats`: partners and opponents (head-to-head).
- `GET /api/teams` · `POST /api/teams` (find or create by name) · `POST /api/teams/:id/delete` 🔒 (also deletes its matches)
- `GET /api/matches` · `POST /api/matches` (winner derived from the score; ties rejected) · `POST /api/matches/:id/delete` 🔒
- `GET /api/sessions` · `POST /api/sessions` 🔒: start a new evening (marks everyone absent, clears queue/tournament).
- `GET /api/state/:key` · `PUT /api/state/:key`: shared `queue` and `tournament` documents.

### App
- `GET /api/version`: change counter for live updates.
- `GET /api/auth` · `POST /api/auth/check`: PIN status and check (send the PIN as `X-App-Pin`).

🔒 = requires the PIN when `APP_PIN` is set. Every `POST …/update` and `POST …/delete` route also exists as `PUT` / `DELETE`.

## 🛡 License
MIT
