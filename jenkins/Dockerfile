
FROM jenkins/jenkins:lts-jdk21

USER root

# ==========================================
# 기본 유틸리티 설치
# ==========================================
RUN apt-get update && apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    git \
    jq \
    && rm -rf /var/lib/apt/lists/*

# ==========================================
# Docker 공식 Repository 등록
# ==========================================
RUN install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg \
    -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc

RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
    > /etc/apt/sources.list.d/docker.list

# ==========================================
# Docker CLI 및 Compose 설치
# ==========================================
RUN apt-get update && apt-get install -y \
    docker-ce-cli \
    docker-buildx-plugin \
    docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

# ==========================================
# Jenkins Plugin 설치
# ==========================================
USER jenkins

RUN jenkins-plugin-cli --plugins \
    workflow-aggregator \
    pipeline-stage-view \
    git \
    github \
    github-branch-source \
    credentials-binding \
    docker-workflow \
    ws-cleanup \
    timestamper

EXPOSE 8080
EXPOSE 50000
