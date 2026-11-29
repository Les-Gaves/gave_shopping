# gave_shopping

Flutter Web e-commerce frontend for **GAVE** (white-water sports equipment: kayaks, rafts, canoes, safety gear), served in production by **Nginx** on **Google Cloud Run** (`europe-west9`).

- **Public URL**: https://gave-shopping.cloud.run (Cloud Run: https://gave-frontend-190425491239.europe-west9.run.app)
- **Backend API**: `gave_backend` (Express + Prisma + PostgreSQL)

## Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.12.0`)
- Chrome (for local Web development)
- Docker (optional, to test the production Nginx container locally)

## Local Development

Install dependencies and launch on Chrome:

```bash
flutter pub get
flutter run -d chrome
```

By default, the app connects to `http://localhost:3000`. To point to a deployed backend locally:

```bash
flutter run -d chrome --dart-define=API_URL=https://gave-backend-190425491239.europe-west9.run.app
```

## Runtime Configuration (`API_URL`)

In production, the Flutter bundle does not hardcode the backend URL:
1. Nginx renders `nginx.conf` from `/etc/nginx/templates/default.conf.template` at container startup, replacing `${API_URL}` with the Cloud Run environment variable `API_URL`.
2. Nginx exposes `/config.json` (`Cache-Control: no-cache`) returning `{"apiUrl":"..."}`.
3. `ApiConfig.load()` reads `/config.json` before `runApp()`.

## Testing & Analysis

```bash
flutter analyze
flutter test
```

## Docker Build (Local)

```bash
docker build -t gave-frontend .
docker run -p 8080:8080 -e API_URL=http://localhost:3000 gave-frontend
```

Then open http://localhost:8080.

## Deployment (CI/CD)

Every push to `main` triggers **Cloud Build** (`cloudbuild.yaml`):
1. Multi-stage `docker build` (`ghcr.io/cirruslabs/flutter:stable` → `nginx:alpine`), tagged with `$COMMIT_SHA` and `latest`.
2. Push to Artifact Registry (`europe-west9-docker.pkg.dev/$PROJECT_ID/gave-repo/frontend`).
3. Deploy to **Cloud Run** (`gave-frontend`, region `europe-west9`) with `API_URL` injected via `--update-env-vars`.

## Scalability & Caching Settings

| Setting | Value |
|---|---|
| Region | `europe-west9` (Paris) |
| Concurrency (`--concurrency`) | 80 requests / instance |
| Min / Max instances | 0 (scale-to-zero) / 5 |
| CPU / Memory | 1 vCPU / 512 MiB (`--cpu-throttling`) |
| Nginx compression | `gzip on` (HTML, CSS, JS, JSON, XML) |
| Nginx caching | `no-store`/`no-cache` on `index.html` & unhashed Flutter scripts; `1y immutable` on static assets |
