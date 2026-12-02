# test-box

A centralized hub-and-spoke CI/CD infrastructure project that runs containerized linting and tests, publishes multi-architecture images to GitHub Container Registry (GHCR), and deploys applications to an Oracle Linux server with zero-downtime Blue/Green switching.

Instead of writing and maintaining separate CI/CD pipelines across every project, `test-box` acts as a central hub. Application repositories (spokes) only need a minimal trigger workflow and a `Dockerfile` (plus an optional `compose.yml`). All pipeline and deployment logic lives here.

![Test-Box Pipeline](media/Test-Box_Pipeline.png)

## Where to Find Everything

| File / Directory | Purpose |
| :--- | :--- |
| [`.github/workflows/central-test.yml`](.github/workflows/central-test.yml) | Central reusable GitHub Actions workflow (`lint`, `test`, `publish`, `deploy`) called by spoke repositories |
| [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml) | One-time server setup playbook for a spoke app (directories, `firewalld`, Nginx `proxy_gateway`, optional MariaDB, and Blue/Green ports) |
| [`playbooks/deploy-app.yaml`](playbooks/deploy-app.yaml) | Deployment playbook run by CD to pull the new image, boot the staging slot, run smoke tests, switch Nginx traffic, and roll back on failure |
| [`0-update-security.yaml`](0-update-security.yaml) | Playbook that updates system packages on target Linux hosts |
| [`1-setup-test-box.yaml`](1-setup-test-box.yaml) | Base host setup playbook that installs Docker and required CLI utilities |
| [`hosts.example.yaml`](hosts.example.yaml) | Example Ansible inventory template (`hosts.yaml` is gitignored) |
| [`secrets.template.yaml`](secrets.template.yaml) | Template for host provisioning variables (`secrets.yaml` is gitignored) |
| [`repositories.template.yml`](repositories.template.yml) | Template listing repository names for host setup playbooks |


## Repository Code and Where to Find It

| File / Directory | Purpose |
| :--- | :--- |
| [`.github/workflows/central-test.yml`](.github/workflows/central-test.yml) | Central reusable workflow (`lint`, `test`, `publish`, `deploy`) called by spoke repositories |
| [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml) | Day 0 Ansible playbook that provisions server directories, firewall rules, the `proxy_gateway` Nginx container, optional MariaDB, and per-app Blue/Green ports |
| [`playbooks/deploy-app.yaml`](playbooks/deploy-app.yaml) | Day 2 Ansible playbook run by CD to pull the new image, boot the staging slot, run HTTP smoke tests, flip the Nginx upstream link, and stop the previous slot (with automatic rollback on failure) |
| [`0-update-security.yaml`](0-update-security.yaml) | Updates packages on target Linux hosts |
| [`1-setup-test-box.yaml`](1-setup-test-box.yaml) | Installs Docker and provisions optional self-hosted GitHub Actions runners from [`repositories.yml`](repositories.template.yml) |
| [`hosts.example.yaml`](hosts.example.yaml) | Example Ansible inventory template (`hosts.yaml` is gitignored) |
| [`secrets.template.yaml`](secrets.template.yaml) | Template for runner registration secrets (`secrets.yaml` is gitignored) |
| [`repositories.template.yml`](repositories.template.yml) | Template listing spoke repositories for self-hosted runner provisioning |

- **The Hub (`test-box`):** Contains the reusable GitHub Actions workflow (`.github/workflows/central-test.yml`) and the Ansible playbooks used to provision and deploy to the server.
- **The Deployment Server (Oracle Linux VM):** An Oracle Linux instance running Docker, a shared `proxy_gateway` Nginx container on port 80, optional persistent MariaDB containers, and Blue/Green application slots bound to `127.0.0.1`.
- **The Spokes (Application Repositories):** Application repositories containing application code, a `Dockerfile` (and optional `compose.yml`), and a trigger workflow that calls the central pipeline.

## Workflows Overview

### Central Reusable Pipeline ([`central-test.yml`](.github/workflows/central-test.yml))

- All lint and test suites run inside ephemeral Docker containers (`docker run --rm` or `docker compose up --abort-on-container-exit`) and clean up images (`lint-${{ github.sha }}`, `test-${{ github.sha }}`) and volumes afterward.
- Application slots only expose ports on localhost (`127.0.0.1`); public HTTP traffic enters only through `proxy_gateway` on port 80.
- Deployment credentials (`DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `GHCR_PULL_TOKEN`) are injected per run from GitHub Environment secrets and never stored in repositories.

1. **`lint`** *(optional via `enable_lint: true`)*: Builds the spoke container or Docker Compose stack with `LINT=true` and fails on non-zero exit codes.
2. **`test`**: Builds the spoke container or Docker Compose stack with `TEST=true` and reports the exit code of `test_service` (default `app`).
3. **`publish`**: Runs on pushes to `release`, `release/*` (and `main`/`master` unless `release_only: true`). Uses QEMU and Docker Buildx to build and push `linux/amd64` and `linux/arm64` images to GHCR (`ghcr.io/<owner>/<repo>`).
4. **`deploy`** *(optional via `enable_deploy: true`)*: Runs after `publish` succeeds on release branches. Injects GitHub Secrets (`DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, optional `GHCR_PULL_TOKEN`) and runs [`playbooks/deploy-app.yaml`](playbooks/deploy-app.yaml).

### Deployment Strategy (Single-Host Blue/Green)

Before provisioning the server, ensure you have:

- An Oracle Linux 9 instance (x86_64 or ARM64 Ampere A1) with Docker, Docker Compose, and SSH access.
- Ansible installed on your local machine (or WSL).

## Server Setup
- Each app runs two candidate slots on loopback ports (`blue_port` and `green_port`, defaulting to `8081` and `8082`) behind a shared `proxy_gateway` Nginx container listening on port 80.
- Persistent databases (optional MariaDB via `enable_db`) stay running in a named Docker volume while `deploy-app.yaml` cycles only the inactive app slot (`--no-deps`), runs smoke tests against `health_endpoint`, updates the `upstream.conf` symlink, and reloads Nginx.

## Quick Start

### 1. Provision a New Application on the Server (Day 0)

Copy [`hosts.example.yaml`](hosts.example.yaml) to `hosts.yaml`, set your target server details, and run [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml):

```bash
cp hosts.example.yaml hosts.yaml
```

Edit `hosts.yaml` with your server IP, SSH user (default for Oracle Linux is `opc`), and SSH private key path.

### 2. Update Host Packages

Update packages on the server before deploying applications:

```bash
ansible-playbook -i hosts.yaml 0-update-security.yaml
```

## Connecting an Application Repository

To connect a new or existing repository to the `test-box` system:

### 1. Provision the Server for the Application

If the repository will deploy to your server, run [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml) once for that application:

```bash
ansible-playbook -i hosts.yaml playbooks/setup-project.yaml \
  -e "app_name=REPOSITORY_NAME server_domain=app.example.com container_port=8080 blue_port=8081 green_port=8082"
```

- Pass `-e "enable_db=false"` if the application does not need a local MariaDB database.
- Use unique `blue_port` and `green_port` values for each app sharing the same server.
- Add `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, and (for private GHCR images) `GHCR_PULL_TOKEN` to the repository's GitHub Environment (`staging` by default).

### 2. Add the Spoke Trigger Workflow

In your application repository, create `.github/workflows/test-box.yml`:
ansible-playbook -i hosts.yaml playbooks/setup-project.yaml \
  -e "app_name=my-app server_domain=app.example.com container_port=8080 blue_port=8081 green_port=8082"
```

Pass `-e "enable_db=false"` if the application does not need a local MariaDB container.

### 2. Add the Spoke Workflow to Your Application Repository

Create `.github/workflows/test-box.yml` in the spoke repository:

```yaml
name: Test-Box

on:
  push:
    branches: [master, main, dev, release, "release/**"]
  pull_request:
    branches: [master, main, dev, release, "release/**"]
    types: ["opened", "reopened", "synchronize"]

jobs:
  Call-Test-Box:
    permissions:
      contents: read
      packages: write
    uses: ACCOUNT_NAME/test-box/.github/workflows/central-test.yml@master
    with:
      enable_lint: true
      enable_deploy: true
      release_only: false
      app_name: "my-app"
      server_domain: "app.example.com"
      container_port: "8080"
      health_endpoint: "/"
      test_service: "app"
    secrets: inherit
```

Set `enable_deploy: false` if the repository only needs linting, testing, and GHCR publishing. Set `release_only: true` to publish and deploy only from `release` or `release/**` branches.

### 3. Add a Dockerfile

In the root of your application repository, create a `Dockerfile` that handles `LINT="true"`, `TEST="true"`, and normal startup:

```dockerfile
FROM python:3.12-slim

WORKDIR /opt/app

COPY . .

RUN pip install --no-cache-dir pytest ruff

ENV TEST="false"
ENV LINT="false"

CMD if [ "$LINT" = "true" ]; then ruff check --select E4,E7,E9,F .; elif [ "$TEST" = "true" ]; then python -m pytest; else python app.py; fi
```

### 3. Configure Spoke `Dockerfile` and Secrets

1. GitHub triggers the spoke workflow, which calls `.github/workflows/central-test.yml`.
2. If `enable_lint` is `true`, the pipeline builds the container (or Compose stack) and runs with `LINT=true`.
3. The pipeline runs the test suite with `TEST=true` and reports the exit code of `test_service`.
4. On pushes to release branches (`release`, `release/**`, and `main`/`master` unless `release_only: true`), it builds and pushes multi-architecture images (`linux/amd64`, `linux/arm64`) to GHCR.
5. If `enable_deploy` is `true`, it runs `playbooks/deploy-app.yaml` to start the candidate container, run HTTP smoke tests against `health_endpoint`, flip Nginx traffic, and stop the previous slot (rolling back automatically if smoke tests fail).
