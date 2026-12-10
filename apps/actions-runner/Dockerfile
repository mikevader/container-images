# GitHub Actions runner for Actions Runner Controller (ARC), approximating GitHub's
# hosted ubuntu-26.04 image: act-26.04 tools + the runner binary. No Docker daemon.
FROM ghcr.io/catthehacker/ubuntu:act-26.04@sha256:236e7ea23d16ad5a5cff06d8092a0586eba4e99c6dd75b4ca825ac843e9ad554

ARG VERSION
ARG TARGETARCH

USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008
RUN \
  apt-get -qq update \
  && apt-get -qq install -y --no-install-recommends \
    build-essential \
    gh \
    libffi-dev \
    libyaml-dev \
    pipx \
    python3-venv \
    rsync \
    shellcheck \
    xz-utils \
  && useradd --create-home --uid 1001 --user-group --shell /bin/bash runner \
  && usermod -aG sudo,docker runner \
  && echo 'runner ALL=(ALL:ALL) NOPASSWD:ALL' > /etc/sudoers.d/runner \
  && chmod 0440 /etc/sudoers.d/runner \
  && sed -i -e 's/^USER=.*/USER=runner/' -e 's/^RUNNER_USER=.*/RUNNER_USER=runner/' /etc/environment \
  && chown -R runner:runner /opt/hostedtoolcache

WORKDIR /home/runner

# installdependencies.sh installs the .NET dependencies (libicu, ...) with apt
RUN \
  case "${TARGETARCH}" in amd64) arch=x64 ;; *) arch="${TARGETARCH}" ;; esac \
  && curl -fsSL "https://github.com/actions/runner/releases/download/v${VERSION}/actions-runner-linux-${arch}-${VERSION}.tar.gz" \
    | tar -xz \
  && ./bin/installdependencies.sh \
  && chown -R runner:runner /home/runner \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

ENV \
  HOME=/home/runner \
  USER=runner \
  RUNNER_USER=runner \
  RUNNER_MANUALLY_TRAP_SIG=1 \
  ACTIONS_RUNNER_PRINT_LOG_TO_STDOUT=1

USER runner

# ARC overrides this with /home/runner/run.sh; idling by default lets goss test the image
CMD ["sleep", "infinity"]

LABEL org.opencontainers.image.source="https://github.com/mikevader/container-images"
