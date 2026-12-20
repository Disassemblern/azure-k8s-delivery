# azure-k8s-delivery

[![app](https://github.com/Disassemblern/azure-k8s-delivery/actions/workflows/app.yml/badge.svg)](https://github.com/Disassemblern/azure-k8s-delivery/actions/workflows/app.yml)
[![terraform](https://github.com/Disassemblern/azure-k8s-delivery/actions/workflows/terraform.yml/badge.svg)](https://github.com/Disassemblern/azure-k8s-delivery/actions/workflows/terraform.yml)

Two delivery pipelines in one repo:

1. **App to Kubernetes:** a reusable GitHub Actions template lints, tests, builds and scans a Go service image, and CI deploys it to a Kubernetes cluster (kind).
2. **Infrastructure on Azure:** Terraform deploys a static website to Azure Storage. CI runs fmt, validate and plan, and logs into Azure through OIDC, so the repo stores no cloud credentials.

**Live site:** https://stsite58c3220a.z1.web.core.windows.net/

## App pipeline

```mermaid
flowchart LR
  subgraph T[ci-template.yml - reusable, workflow_call]
    Lint[golangci-lint + hadolint] --> Build
    Test[go test -race] --> Build[docker build]
    Build --> Scan[Trivy scan<br/>fails on fixable HIGH/CRITICAL]
  end
  PR[PR or push to main] --> T
  Scan -->|image.tar artifact| Kind[kind cluster]
  Kind --> Rollout[kubectl apply + rollout status]
  Rollout --> Smoke[curl /healthz]
```

- **Reusable template:** [ci-template.yml](.github/workflows/ci-template.yml) is called with `workflow_call` and takes two inputs, the source directory and the image name. Any Go service with a Dockerfile can reuse it. [app.yml](.github/workflows/app.yml) is the caller.
- **Vulnerability scan:** Trivy scans the built image before anything uses it. A fixable HIGH or CRITICAL finding fails the run, so the image never reaches the cluster.
- **Minimal image:** a static Go binary on distroless, about 3.4 MB, with no shell or package manager. It runs as UID 65532.
- **Deploy to kind:** the scanned image is loaded into a fresh kind cluster, deployed with [k8s/app.yaml](k8s/app.yaml), and smoke-tested through the Service. Pods run non-root, with a read-only root filesystem, all capabilities dropped and readiness/liveness probes.
- **Pinned actions:** third-party actions are pinned to commit SHAs.

## Infrastructure pipeline

```mermaid
flowchart LR
  PR[Pull request] --> Plan[fmt / checkov / validate / plan]
  Plan --> Comment[Plan posted as PR comment]
  PR -->|merge| Main[push to main]
  Main --> Gate{production environment<br/>manual approval}
  Gate --> Apply[terraform apply]
  Apply --> Azure[(Azure: RG + Storage static website)]
  Cron[Daily schedule] --> Drift[plan -detailed-exitcode]
  Drift -->|changes found| Issue[Drift detected issue]
  Plan -. OIDC token .-> Entra[Entra ID federated credential]
  Apply -. OIDC token .-> Entra
  Drift -. OIDC token .-> Entra
```

- **No secrets in CI:** GitHub issues a short-lived OIDC token, and Entra ID exchanges it for an Azure access token. The federated credentials trust only this repo's `pull_request` events, its `production` environment and its `main` branch (used by the drift check). They are pinned to the repo's numeric owner and repo IDs, so a re-created repo with the same name gets no access.
- **Remote state:** an Azure Storage backend with blob versioning and lease-based locking.
- **Security scan:** Checkov scans `infra/` on every PR. A failing check blocks the merge. Each skipped check has its reason written next to it in [main.tf](infra/main.tf).
- **Gated applies:** every push to `main` that changes `infra/` or the workflow waits for approval in the `production` environment.
- **Drift detection:** a daily plan opens a `Drift detected` issue when Azure no longer matches the code, and closes the issue once they match again.
- **Teardown:** run the terraform workflow manually with `destroy` checked.
- **Cost:** about $0. It uses one LRS storage account for the site and one for state.

## Layout

```
app/                              Go service, its test and Dockerfile
k8s/app.yaml                      Deployment + Service
infra/                            Terraform: resource group, storage account, static website
bootstrap/bootstrap.sh            one-time Azure setup: state storage, OIDC identity, GitHub secrets
.github/workflows/ci-template.yml reusable: lint, test, image build, vulnerability scan
.github/workflows/app.yml         calls the template, deploys to kind
.github/workflows/terraform.yml   PR plan + gated apply
.github/workflows/drift.yml       daily drift check
```

## Reproduce

App pipeline: no setup. Fork the repo and open a PR.

Infrastructure pipeline: requires the Azure CLI, the GitHub CLI and Terraform 1.17.

```sh
az login
gh auth login
./bootstrap/bootstrap.sh     # prints the local init command at the end
```

Then open a PR. The plan is posted as a comment on it. Merge the PR and approve the deployment to apply. The website URL appears in the job summary.
