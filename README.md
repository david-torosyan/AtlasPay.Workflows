# AtlasPay.Workflows

# Push
```
git add .
git commit -m "Improve deployment verification"

git tag -a v1.0.1 -m "Release v1.0.1"

git push origin main --follow-tags
``` 

AtlasPay repositories call these reusable GitHub Actions workflows through `workflow_call`.
The calling job selects a workflow revision with `uses`, passes inputs through `with`, and supplies credentials through `secrets`.
The caller controls when to build, publish images, and update the GitOps repository.

## [.NET build](.github/workflows/dotnet10-build.yaml)

Checks that the solution builds with the SDK pinned in the caller's `global.json` before packaging it.

- **Required inputs** — `application-name` labels the job and `solution-file` points to the solution.
- **Optional input** — `build-configuration` defaults to `Release`.
- **Workflow checks** — Zizmor scans the caller's GitHub Actions workflows for medium or higher severity findings.
- **Dependency checks** — NuGet audits direct and transitive packages during restore.
  Warnings `NU1900`, `NU1903`, `NU1904`, and `NU1905` fail the restore.
- **Build** — Runs `dotnet build` with the selected configuration and `--no-restore`.
- **Result** — Job status and build logs only. No tests run or artifacts are uploaded.

## [Node.js build](.github/workflows/node-build.yaml)

Checks that the frontend builds from its committed lockfile with the selected Node.js version.

- **Required inputs** — `application-name` labels the job and `node-version` selects the runtime.
- **Optional input** — `working-directory` defaults to `.` and must contain `package.json` and `package-lock.json`.
- **Workflow checks** — Zizmor scans the caller's GitHub Actions workflows for medium or higher severity findings.
- **Dependency checks** — Runs `npm ci --no-audit`, then `npm audit --audit-level=high`.
  High and critical vulnerabilities fail the audit.
- **Build** — Runs the project's `npm run build` script in the selected directory.
- **Result** — Job status and logs only. The workflow uploads no build artifacts.

## [Docker publish](.github/workflows/docker-publish.yaml)

Builds and scans a container image so the caller can verify a change before publishing it to Docker Hub.

- **Required inputs** — `dockerfile-location` selects the Dockerfile. The build context is the repository root.
  `registry-username` and `image-name` identify the Docker Hub repository.
- **Optional input** — `publish-image` defaults to `false`. Set it to `true` and supply the `DOCKERHUB_TOKEN` secret to push.
- **Build** — Builds for `linux/amd64`, tags the image with `sha-<full-commit-sha>`, and loads it locally.
- **Checks** — Inspects the image and runs Trivy. Any critical vulnerability fails the scan, even without a fix.
- **Output** — After pushing, the workflow verifies and returns the registry digest as `digest`.
  A caller can read it with `needs.<job-id>.outputs.digest`. It is empty when publishing is disabled.

## [GitOps delivery](.github/workflows/gitops-delivery.yaml)

Pins Helm values to published image digests so the deployment configuration identifies the exact images to run.

- **Required inputs** — `project-name` labels the job and commit. `repository-owner` and `repository-name` select the GitOps repository.
  `file-location` points to the tracked values file, such as `charts/finance/values.yaml`.
- **Authentication** — Requires the `gitops-app-client-id` input and `GITOPS_APP_PRIVATE_KEY` secret.
  The GitHub App needs permission to write repository contents.
- **Image updates** — `image-updates` is a required JSON string containing a nonempty array of objects.
  Each object pairs a `path` such as `.api.image.digest` with the Docker workflow's `digest`.
- **Checks** — Validates dotted paths ending in `.digest`, requires `sha256:` followed by 64 lowercase hex digits,
  and confirms Git tracks the target file before editing it with `yq`.
- **Result** — Pushes a commit only when values change. An unchanged file succeeds without a commit.
  The workflow has no named outputs and does not apply changes directly to a cluster.

## [Kubernetes validation](.github/workflows/kubernetes-validate.yaml)

Catches rendering errors and schema violations against the target Kubernetes version before deployment.

- **Required inputs** — `path` selects the source, `format` selects how to process it, and `kubernetes-version` selects the schema version.
- **Optional Helm inputs** — `release-name` and `namespace` each default to `atlaspay`.
- **`helm`** — Runs strict Helm linting and renders the chart, including custom resource definitions.
- **`kustomize`** — Runs `kubectl kustomize` on the selected directory.
- **`raw`** — Validates the supplied manifests directly. Unsupported formats fail.
- **Checks** — Rejects empty rendered output and runs Kubeconform in strict mode using Kubernetes and Datree CRD schemas.
- **Result** — Job status and a validation summary in the logs. No manifests are deployed or uploaded.
