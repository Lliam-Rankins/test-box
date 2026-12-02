# test-box

A centralized CI/CD infrastructure project that runs tests for multiple application repositories on a self-hosted Oracle Linux runner using ephemeral Docker containers.

Instead of writing and maintaining separate CI pipelines and runner configurations across every project, `test-box` acts as a central hub. Application repositories (spokes) only need a minimal trigger workflow and a Dockerfile. All build, execution, and cleanup logic lives here.

![Test-Box Pipeline](media/Test-Box_Pipeline.png)

## Where to Find Everything

| File / Directory | Purpose |
| :--- | :--- |
| [`.github/workflows/central-test.yml`](.github/workflows/central-test.yml) | Central reusable GitHub Actions workflow (`lint`, `test`, `publish`, `deploy`) called by spoke repositories |
| [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml) | One-time server setup playbook for a spoke app (directories, firewall, Nginx `proxy_gateway`, optional MariaDB, and Blue/Green ports) |
| [`playbooks/deploy-app.yaml`](playbooks/deploy-app.yaml) | Deployment playbook run by CD to pull the new image, boot the staging slot, run smoke tests, switch Nginx traffic, and roll back on failure |
| [`0-update-security.yaml`](0-update-security.yaml) | Playbook that updates system packages on target Linux hosts |
| [`1-setup-test-box.yaml`](1-setup-test-box.yaml) | Playbook that installs Docker and deploys optional self-hosted GitHub Actions runners |
| [`hosts.example.yaml`](hosts.example.yaml) | Example Ansible inventory template (`hosts.yaml` is gitignored) |
| [`secrets.template.yaml`](secrets.template.yaml) | Template for runner registration secrets (`secrets.yaml` is gitignored) |
| [`repositories.template.yml`](repositories.template.yml) | Template listing spoke repositories for self-hosted runner provisioning |

## Architecture

This project uses a hub-and-spoke model:

- **The Hub (`test-box`):** Contains the reusable GitHub Actions workflow (`.github/workflows/central-test.yml`) and the Ansible playbooks used to provision the execution node.
- **The Execution Node (Oracle Linux VM):** An Oracle Linux instance running Docker and self-hosted GitHub Actions Runner services managed by systemd.
- **The Spokes (Application Repositories):** Standard application repositories that contain only application code, a `Dockerfile`, and a trigger workflow that calls the central test workflow.

### Security and Isolation

- All test suites run inside ephemeral Docker containers (`docker run --rm`). Application code never runs directly on the host operating system.
- Docker images are tagged with the caller repository's commit SHA (`test-box-${{ github.sha }}`) and removed immediately after the test run finishes (`docker rmi`).
- Runner services run under the `docker` user group to allow container execution without requiring `sudo`.

## Requirements

Before provisioning the runner, ensure you have:

- An Oracle Linux 9 instance (x86_64 or ARM64 Ampere A1) with SSH access.
- Ansible installed on your local machine.
- The `monolithprojects.github_actions_runner` Ansible role installed locally:
    ```bash
    ansible-galaxy install monolithprojects.github_actions_runner
    ```
- A GitHub Personal Access Token (PAT) with `Administration: Read and Write` permissions for all repositories where runners will be registered.

## Repository Setup

### 1. Configure Inventory

Copy the example inventory file and add your server details:

```bash
cp hosts.example.yaml hosts.yaml
```

Edit `hosts.yaml` with your server IP, SSH user (default for Oracle Linux is `opc`), and SSH private key path.

### 2. Configure Secrets

Copy the secrets template:

```bash
cp secrets.template.yaml secrets.yaml
```

Edit `secrets.yaml` with your GitHub account name and Personal Access Token:

```yaml
access_token: "YOUR_GITHUB_PAT"
github_account: "ACCOUNT_NAME"
```

You can optionally encrypt this file using Ansible Vault:

```bash
ansible-vault encrypt secrets.yaml
```

### 3. Configure Target Repositories

Edit `repositories.yml` to list the repositories that should have runners deployed on this machine:

```yaml
repositories:
    - "REPOSITORY_NAME"
    - "REPOSITORY_NAME"
    - "REPOSITORY_NAME"
```

### 4. Run the Provisioning Playbooks

First, update the host packages:

```bash
ansible-playbook -i hosts.yaml 0-update-security.yaml
```

Next, install Docker, configure user permissions, and deploy the runner services:

```bash
ansible-playbook -i hosts.yaml 1-setup-test-box.yaml
```

Each repository listed in `repositories.yml` will get an isolated runner instance deployed under `/opt/actions-runner/<repo-name>` with its own systemd service.

## Connecting an Application Repository

To connect a new or existing repository to the test-box system:

### 1. Provision the Server for the Application

If the repository will deploy to your server, run [`playbooks/setup-project.yaml`](playbooks/setup-project.yaml) once for that application:

```bash
ansible-playbook -i hosts.yaml playbooks/setup-project.yaml \
  -e "app_name=REPOSITORY_NAME server_domain=app.example.com container_port=8080 blue_port=8081 green_port=8082"
```

- Pass `-e "enable_db=false"` if the application does not need a local MariaDB database.
- Use unique `blue_port` and `green_port` values for each app sharing the same server.
- Add `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, and (for private images) `GHCR_PULL_TOKEN` to the repository's GitHub Environment (`staging` by default).
- If using self-hosted runners instead of `ubuntu-latest`, also add the repository to `repositories.yml` and run `1-setup-test-box.yaml`.

### 2. Add the Spoke Trigger Workflow

In your application repository, create `.github/workflows/test-box.yml`:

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
      app_name: "REPOSITORY_NAME"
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

CMD if [ "$LINT" = "true" ]; then ruff check .; elif [ "$TEST" = "true" ]; then python -m pytest; else python app.py; fi
```

When code is pushed or a pull request is opened in the application repository:

1. GitHub triggers the spoke workflow, which calls `.github/workflows/central-test.yml`.
2. If `enable_lint` is `true`, the pipeline builds the container (or Compose stack) and runs with `LINT=true`.
3. The pipeline runs the test suite with `TEST=true` and reports the exit code of `test_service`.
4. On pushes to release branches (`release`, `release/**`, and `main`/`master` unless `release_only: true`), it builds and pushes multi-architecture images (`linux/amd64`, `linux/arm64`) to GHCR.
5. If `enable_deploy` is `true`, it runs `playbooks/deploy-app.yaml` to start the candidate container, run smoke tests against `health_endpoint`, flip Nginx traffic, and stop the previous slot.
