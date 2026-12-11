FROM registry.hub.docker.com/library/python:3.15.2-alpine3.23@sha256:32f06114a111c2467804d06194c5584f16804a78cfaf427fb1fcbb0b3391d0f1

# TODO renovate
ENV CLUSTERCTL_VERSION=1.9.1
ENV HCLOUD_VERSION=1.50.0

RUN mkdir /build && \
    apk add --no-cache \
      bash=5.3.3-r1 \
      curl=8.23.0-r0 \
      helm=3.19.0-r7 \
      kubectl=1.34.2-r6 \
      kustomize=5.7.1-r9 \
      yq=4.49.2-r6 \
      jq=1.8.2-r0 \
      age=1.2.1-r15 \
      sed=4.9-r2 \
      opentofu=1.10.6-r8 \
      && \
    rm -rf /var/cache/apk/* && \
    # https://cluster-api.sigs.k8s.io/user/quick-start#install-clusterctl
    curl -L https://github.com/kubernetes-sigs/cluster-api/releases/download/v${CLUSTERCTL_VERSION}/clusterctl-linux-amd64 -o clusterctl && \
      chmod +x clusterctl && \
      mv clusterctl /usr/local/bin/clusterctl && \
    # https://github.com/hetznercloud/cli
    curl -L https://github.com/hetznercloud/cli/releases/download/v${HCLOUD_VERSION}/hcloud-linux-amd64.tar.gz -o hcloud-linux-amd64.tar.gz && \
    mkdir -p /tmp/hcloud-linux-amd64 && \
    tar -xzf hcloud-linux-amd64.tar.gz -C /tmp/hcloud-linux-amd64 && \
    mv /tmp/hcloud-linux-amd64/hcloud /usr/local/bin/hcloud && \
    rm -rf hcloud-linux-amd64.tar.gz /tmp/hcloud-linux-amd64

WORKDIR /build

ENTRYPOINT [""]
