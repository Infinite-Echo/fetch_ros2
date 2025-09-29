ARG BASE_IMAGE=osrf/ros:jazzy-desktop-full
FROM ${BASE_IMAGE}

# DEVCONTAINER SPECIFIC
ARG USERNAME=USERNAME
ARG USER_UID=1000
ARG USER_GID=$USER_UID

# Make user/group creation tolerant of preexisting GID 1000
RUN set -e; \
    # If a user with this UID exists, remove it (find by UID, not name)
    if getent passwd "$USER_UID" >/dev/null; then \
      userdel -r -f "$(getent passwd "$USER_UID" | cut -d: -f1)" || true; \
    fi; \
    # Create the group only if the GID doesn't already exist (Jetson image has it)
    if ! getent group "$USER_GID" >/dev/null; then \
      groupadd -g "$USER_GID" "$USERNAME"; \
    fi; \
    # Create the user bound to that UID/GID
    useradd -m -u "$USER_UID" -g "$USER_GID" "$USERNAME"; \
    apt-get update && apt-get install -y sudo; \
    echo "$USERNAME ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/"$USERNAME"; \
    chmod 0440 /etc/sudoers.d/"$USERNAME"

SHELL [ "/bin/bash" , "-c" ]

# Optimize apt caching
# Basically we are disabling docker-clean to make repetitive image building faster, 
#   packages should still be removed when docker is pruned
RUN mv /etc/apt/apt.conf.d/docker-clean /etc/apt/ && \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' \
    > /etc/apt/apt.conf.d/keep-cache && \
    apt-get update

# Install bootstrap tools
RUN --mount=type=cache,sharing=locked,target=/var/cache/apt \
    apt-get install -y --no-install-recommends \
    cmake \
    git \
    python3 \
    sudo \
    wget \
    python3-pip \
    python3-venv \
    lsb-release \
    gnupg \
    curl \
    vim \
    net-tools \
    nano 

RUN --mount=type=cache,sharing=locked,target=/var/cache/apt \
    apt-get update && apt-get install -y \
    mesa-utils

ENV SHELL=/bin/bash

USER $USERNAME

CMD ["/bin/bash"]