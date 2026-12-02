# test-box

A centralized hub-and-spoke CI/CD infrastructure repository. Application repositories (spokes) trigger a single reusable GitHub Actions workflow in `test-box` to run containerized linting and tests, publish multi-architecture Docker images to GitHub Container Registry (GHCR), and deploy updates using zero-downtime Blue/Green switching.

![Test-Box Pipeline](media/Test-Box_Pipeline.png)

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

## Workflows Overview

### Central Reusable Pipeline ([`central-test.yml`](.github/workflows/central-test.yml))

1. **`lint`** *(optional via `enable_lint: true`)*: Builds the spoke container or Docker Compose stack with `LINT=true` and fails on non-zero exit codes.
2. **`test`**: Builds the spoke container or Docker Compose stack with `TEST=true` and reports the exit code of `test_service` (default `app`).
3. **`publish`**: Runs on pushes to `release`, `release/*` (and `main`/`master` unless `release_only: true`). Uses QEMU and Docker Buildx to build and push `linux/amd64` and `linux/arm64` images to GHCR (`ghcr.io/<owner>/<repo>`).
4. **`deploy`** *(optional via `enable_deploy: true`)*: Runs after `publish` succeeds on release branches. Injects GitHub Secrets (`DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, optional `GHCR_PULL_TOKEN`) and runs [`playbooks/deploy-app.yaml`](playbooks/deploy-app.yaml).

### Deployment Strategy (Single-Host Blue/Green)

- Each app runs two candidate slots on loopback ports (`blue_port` and `green_port`, defaulting to `8081` and `8082`) behind a shared `proxy_gateway` Nginx container listening on port 80.
- Persistent databases (optional MariaDB via `enable_db`) stay running in a named Docker volume while `deploy-app.yaml` cycles only the inactive app slot (`--no-deps`), runs smoke tests against `health_endpoint`, updates the `upstream.conf` symlink, and reloads Nginx.

## Quick Start

### 1. Provision a New Application on the Server (Day 0)

Copy [`hosts.example.yaml`](hosts.example.yaml) to `hosts.yaml`, set your target server details, and run [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml):

```bash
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
    branches: [main, master, dev, release, "release/**"]
  pull_request:
    branches: [main, master, dev, release, "release/**"]
    types: ["opened", "reopened", "synchronize"]

jobs:
  Call-Test-Box:
    permissions:
      contents: read
      packages: write
    uses: Lliam-Rankins/test-box/.github/workflows/central-test.yml@master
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

Set `enable_deploy: false` if a repository only needs `lint`, `test`, and GHCR publishing.

### 3. Configure Spoke `Dockerfile` and Secrets

- Your spoke `Dockerfile` should check `LINT="true"` and `TEST="true"` environment variables to run linting, tests, or the production command.
- For deployments, add `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, and (for private GHCR packages) `GHCR_PULL_TOKEN` to the repository's GitHub Environment (`staging` by default).
