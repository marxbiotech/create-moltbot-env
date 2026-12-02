# moltbot-deploy-tools

This image holds the pinned and verified toolchain that moltbot env repos use to deploy. With it, `helmfile sync` never downloads a tool at deploy time.

| Tool | Version | Verified by |
|---|---|---|
| helm | 4.3.1 | release sha256 |
| helmfile | 1.8.2 | release sha256 |
| helm-secrets (`secrets`, `secrets-getter`, `secrets-post-renderer`) | 4.7.10 | `.prov` against `keys/helm-secrets.asc` |
| helm-diff | 3.15.15 | release sha256, plus `.prov` against `keys/helm-diff.asc` |
| kustomize | 5.8.1 | release sha256 |
| sops | 3.12.2 | release sha256 |
| age | 1.2.1 | sha256 |
| kubectl | 1.36.5 | release sha256 |
| aws CLI v2 | 2.41.2 | sha256 |

The image is multi-arch (`linux/amd64` and `linux/arm64`) and runs as any uid. Helm's cache and config live under `/tmp`. Plugins are baked into `$HELM_DATA_HOME=/opt/helm/data`; leave `HELM_PLUGINS` unset.

## Publishing

`.github/workflows/deploy-tools-image.yml` builds the image on every pull request that touches this directory, without pushing. On `main`, it pushes `ghcr.io/marxbiotech/moltbot-deploy-tools:sha-<commit>` and `:latest`, and writes the digest to the run summary.

Nothing consumes `latest`. Env repos pin the image by digest.

## Consuming

Env repos pull the image through the ap-east-2 ECR pull-through cache:

```
851725427880.dkr.ecr.ap-east-2.amazonaws.com/ghcr/marxbiotech/moltbot-deploy-tools@sha256:<digest>
```

If that pull fails, they fall back to `ghcr.io/marxbiotech/moltbot-deploy-tools@sha256:<digest>` with a warning.

A digest serves deploys during a GHCR outage only after it has been pulled through ECR once. The cache then keeps serving the last cached image when it cannot reach upstream. When you bump the digest in an env repo, warm the cache before relying on it.

## Bumping a tool

Change the version and both architecture checksums in `Dockerfile` in the same commit. Take each checksum from the tool's own release checksum file. If the tool publishes none, as with age and the AWS CLI, compute it from the release artifact.
