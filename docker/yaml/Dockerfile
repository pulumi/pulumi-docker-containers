# syntax = docker/dockerfile:experimental@sha256:600e5c62eedff338b3f7a0850beb7c05866e0ef27b2d2e8c02aa468e78496ff5
FROM debian:trixie-slim AS builder
ARG PULUMI_VERSION
RUN apt-get update -y && \
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://get.pulumi.com/ | bash -s -- --version $PULUMI_VERSION

FROM debian:trixie-slim
LABEL org.opencontainers.image.description="Pulumi CLI container for YAML"
WORKDIR /pulumi/projects

RUN apt-get update -y && \
    DEBIAN_FRONTEND=noninteractive apt-get upgrade -y && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
    curl \
    git \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /root/.pulumi/bin/pulumi /pulumi/bin/pulumi
ENV PATH "/pulumi/bin:${PATH}"

# YAML is not bundled with the CLI. Keep its plugin cache in the final image.
RUN pulumi plugin install language yaml

CMD ["pulumi"]
