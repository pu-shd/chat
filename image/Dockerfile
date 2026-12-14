# pu-shd/chat Zulip image: upstream docker-zulip plus the few hooks the Azure
# vending needs. Everything else is configured through docker-zulip's own
# SETTING_* / CONFIG_* / SECRETS_* environment and /run/secrets/zulip__* files.
# Each department builds it into its own registry from the pinned commit
# (scripts/build-image.zsh, az acr build).
#
# The base is pinned by digest; bump it (and the tag) together when upgrading Zulip.
ARG ZULIP_IMAGE=ghcr.io/zulip/zulip-server:13.5-0@sha256:1c928100b3e7744ab34da01418dbf8529a2403188ad4d7e1c5bc20792cf95fa6
FROM ${ZULIP_IMAGE}
# The pu-shd/chat commit this image was built from (build-image.zsh passes it).
ARG CHAT_TEMPLATE_SHA=unknown

LABEL org.opencontainers.image.source="https://github.com/pu-shd/chat" \
      org.opencontainers.image.revision="${CHAT_TEMPLATE_SHA}" \
      org.opencontainers.image.description="Zulip for Azure Container Apps, vended by pu-shd/chat" \
      org.opencontainers.image.licenses="MIT"

COPY bin/ /usr/local/bin/
# Themes a chat.yml can select; served at /chat-theme/<name>/ (see chat-entrypoint).
COPY themes/ /usr/local/share/chat-themes/
RUN chmod 0755 /usr/local/bin/chat-* && rm -f /usr/local/share/chat-themes/README.md

# 80: Zulip (behind the Container Apps ingress). 8081: chat-entrypoint's internal
# /health-only listener for the -hc job (server.bicep maps 8080 to it).
EXPOSE 80 8081
ENTRYPOINT ["/usr/local/bin/chat-entrypoint"]
CMD ["app:run"]
