# moltbot deploy toolchain
#
# Everything a moltbot env repo (aehrt55/moltbot-env, marxbiotech/mb-moltbot-env)
# needs to run `helmfile sync` against EKS, baked into one image so a deploy
# never downloads tools at deploy time. Consumers pull it by digest through the
# ap-east-2 ECR pull-through cache (prefix `ghcr`), falling back to ghcr.io,
# so a GitHub Releases or GHCR outage does not block a deploy once the digest
# is cached.
#
# Every download is verified at build time: release checksums pinned below,
# and the Helm plugins against committed signing keys (keys/). Bumping a tool
# means changing its version AND both checksums in the same commit.

FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

ARG TARGETARCH

# Helm 4: plugins install into $HELM_DATA_HOME/plugins and load from
# $HELM_PLUGINS, which defaults to the same place. Keep HELM_PLUGINS unset.
# Data (plugins) lives in the image; cache and config go to /tmp so the image
# works under any uid (`docker run -u "$(id -u)"` keeps workspace files owned
# by the caller).
ENV HELM_DATA_HOME=/opt/helm/data \
    HELM_CACHE_HOME=/tmp/helm/cache \
    HELM_CONFIG_HOME=/tmp/helm/config

ARG HELM_VERSION=4.3.1
ARG HELM_SHA256_AMD64=0403a88ae20913d11b10a2467b50087721fea7581736da6b9d3992f5357fe54b
ARG HELM_SHA256_ARM64=8cf8f66ecbc252ac8f7f06cca68aba88508ddfde3a6a34feb1678ad1694b4f88

ARG HELMFILE_VERSION=1.8.2
ARG HELMFILE_SHA256_AMD64=f179485c5bb9f8e20fbd8ea16d8807915988aba4d60131ee864fb3232452716e
ARG HELMFILE_SHA256_ARM64=9163f0d7ad088d243d7305ba09c3465aac02dfebd658d46c62dbdaa11c224b16

ARG KUSTOMIZE_VERSION=5.8.1
ARG KUSTOMIZE_SHA256_AMD64=029a7f0f4e1932c52a0476cf02a0fd855c0bb85694b82c338fc648dcb53a819d
ARG KUSTOMIZE_SHA256_ARM64=0953ea3e476f66d6ddfcd911d750f5167b9365aa9491b2326398e289fef2c142

ARG SOPS_VERSION=3.12.2
ARG SOPS_SHA256_AMD64=14e2e1ba3bef31e74b70cf0b674f6443c80f6c5f3df15d05ffc57c34851b4998
ARG SOPS_SHA256_ARM64=f66de6f528dca946e910d74fa36a62a7714c11d0db16bd3c9bd8acf73b66704b

ARG AGE_VERSION=1.2.1
ARG AGE_SHA256_AMD64=7df45a6cc87d4da11cc03a539a7470c15b1041ab2b396af088fe9990f7c79d50
ARG AGE_SHA256_ARM64=57fd79a7ece5fe501f351b9dd51a82fbee1ea8db65a8839db17f5c080245e99f

# Match the EKS control plane minor (tpe-production runs v1.36).
ARG KUBECTL_VERSION=1.36.5
ARG KUBECTL_SHA256_AMD64=33bc88a24c3b09cf55bfd59e6ca977881b61fc3f25ab65bc80c65b430248648e
ARG KUBECTL_SHA256_ARM64=88fc1aca8fd0c1b44fe379f67c39bd6858bdfc50241dc55775f84d0f5b31da3a

# The kubeconfig from `aws eks update-kubeconfig` execs `aws eks get-token`.
ARG AWSCLI_VERSION=2.41.2
ARG AWSCLI_SHA256_AMD64=2db6f80635cf554a506f3b3c1d070937b87526193fb37e0ac80c8705398219da
ARG AWSCLI_SHA256_ARM64=710601ab1a7d15622416e3a6c238dc04a58cce6d920cae3307dbe4667d4f96bb

ARG HELM_SECRETS_VERSION=4.7.10
ARG HELM_DIFF_VERSION=3.15.15
ARG HELM_DIFF_SHA256_AMD64=504e99410611daa70702362e1b10dc74929df8a912cb3f6b5d21d1ee9d0cb7d9
ARG HELM_DIFF_SHA256_ARM64=fc046bf3c3f63a435741fe8c37a9d740dfa17ea7f5f0c2a9da2c0222bb4384e6

COPY keys/ /opt/deploy-tools/keys/

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl unzip git jq make gettext-base \
 && rm -rf /var/lib/apt/lists/*

RUN case "$TARGETARCH" in \
      amd64) arch=amd64; awsarch=x86_64; sfx=AMD64 ;; \
      arm64) arch=arm64; awsarch=aarch64; sfx=ARM64 ;; \
      *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;; \
    esac; \
    sha() { local v="$1_SHA256_${sfx}"; echo "${!v}"; }; \
    fetch() { curl -fsSL --retry 3 -o "$2" "$1"; echo "$3  $2" | sha256sum -c -; }; \
    t=$(mktemp -d); cd "$t"; \
    fetch "https://get.helm.sh/helm-v${HELM_VERSION}-linux-${arch}.tar.gz" helm.tgz "$(sha HELM)"; \
    tar xzf helm.tgz; install -m 0755 "linux-${arch}/helm" /usr/local/bin/helm; \
    fetch "https://github.com/helmfile/helmfile/releases/download/v${HELMFILE_VERSION}/helmfile_${HELMFILE_VERSION}_linux_${arch}.tar.gz" helmfile.tgz "$(sha HELMFILE)"; \
    tar xzf helmfile.tgz helmfile; install -m 0755 helmfile /usr/local/bin/helmfile; \
    fetch "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/kustomize_v${KUSTOMIZE_VERSION}_linux_${arch}.tar.gz" kustomize.tgz "$(sha KUSTOMIZE)"; \
    tar xzf kustomize.tgz kustomize; install -m 0755 kustomize /usr/local/bin/kustomize; \
    fetch "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.${arch}" sops "$(sha SOPS)"; \
    install -m 0755 sops /usr/local/bin/sops; \
    fetch "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-${arch}.tar.gz" age.tgz "$(sha AGE)"; \
    tar xzf age.tgz; install -m 0755 age/age age/age-keygen /usr/local/bin/; \
    fetch "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${arch}/kubectl" kubectl "$(sha KUBECTL)"; \
    install -m 0755 kubectl /usr/local/bin/kubectl; \
    fetch "https://awscli.amazonaws.com/awscli-exe-linux-${awsarch}-${AWSCLI_VERSION}.zip" awscli.zip "$(sha AWSCLI)"; \
    unzip -q awscli.zip; ./aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli; \
    cd /; rm -rf "$t"

# Helm 4 verifies each plugin tarball's .prov against a keyring; the keys are
# committed (keys/) rather than fetched, so a swapped key upstream cannot vouch
# for a swapped release. helm-secrets is three plugins under Helm 4.
#
# helm-diff is a legacy-format plugin, and the provenance Helm reports for it
# is not a check this build can assert on. So its tarball is also pinned by
# sha256 (matching upstream's helm-diff_<ver>_checksums.txt) and installed
# from the verified local file, with its .prov alongside for the keyring check.
RUN case "$TARGETARCH" in \
      amd64) arch=amd64; diffsha=$HELM_DIFF_SHA256_AMD64 ;; \
      arm64) arch=arm64; diffsha=$HELM_DIFF_SHA256_ARM64 ;; \
    esac; \
    for p in secrets secrets-getter secrets-post-renderer; do \
      helm plugin install --keyring /opt/deploy-tools/keys/helm-secrets.asc \
        "https://github.com/jkroepke/helm-secrets/releases/download/v${HELM_SECRETS_VERSION}/${p}-${HELM_SECRETS_VERSION}.tgz"; \
    done; \
    t=$(mktemp -d); \
    url="https://github.com/databus23/helm-diff/releases/download/v${HELM_DIFF_VERSION}/diff-${HELM_DIFF_VERSION}-linux-${arch}.tgz"; \
    curl -fsSL --retry 3 -o "$t/diff-${HELM_DIFF_VERSION}.tgz" "$url"; \
    curl -fsSL --retry 3 -o "$t/diff-${HELM_DIFF_VERSION}.tgz.prov" "$url.prov"; \
    echo "${diffsha}  $t/diff-${HELM_DIFF_VERSION}.tgz" | sha256sum -c -; \
    helm plugin install --keyring /opt/deploy-tools/keys/helm-diff.asc "$t/diff-${HELM_DIFF_VERSION}.tgz"; \
    rm -rf "$t"; \
    chmod -R a+rX "$HELM_DATA_HOME"; \
    rm -rf /tmp/helm

# Fail the build if any tool is missing, or a helm-secrets plugin did not
# install signed. helm-diff's integrity comes from the sha256 check above, so
# here only its presence is asserted.
RUN helm version --short \
 && helmfile --version \
 && kustomize version \
 && sops --version --disable-version-check \
 && age --version \
 && kubectl version --client \
 && aws --version \
 && helm plugin list \
 && test "$(helm plugin list | awk 'NR>1 && $1 ~ /^secrets/ && $5=="signed"' | wc -l)" -eq 3 \
 && helm plugin list | awk 'NR>1 && $1=="diff"' | grep -q . \
 && rm -rf /tmp/helm

LABEL org.opencontainers.image.source="https://github.com/marxbiotech/create-moltbot-env" \
      org.opencontainers.image.description="Pinned, verified helm/helmfile/helm-secrets/sops toolchain for moltbot env repo deploys" \
      org.opencontainers.image.licenses="MIT"

WORKDIR /work
