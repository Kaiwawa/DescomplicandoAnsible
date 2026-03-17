FROM ubuntu:24.04

ARG INSTALL_ANSIBLE=false

USER root
RUN set -eux; \
    apt update; \
    apt upgrade -y; \
    apt install -y \
      ssh \
      vim \
      iputils-ping \
      software-properties-common; \
      python3; \
    if [ "$INSTALL_ANSIBLE" = "true" ]; then \
      add-apt-repository --yes --update ppa:ansible/ansible; \
      apt install -y ansible; \
    fi;