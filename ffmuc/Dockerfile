# ffmuc patched Mattermost server image
#
# Base: official mattermost/mattermost-team-edition:12.2.1 (distroless).
# Change: only /mattermost/bin/mattermost is replaced with a binary compiled
# from this repository's ffmuc/ branch, where the free edition's hard-coded
# user limits (200/250) are disabled in server/channels/app/limits.go. Webapp
# assets, config defaults, i18n and prepackaged plugins come unchanged from
# the official image.
#
# AGPL: the modified source for the replaced binary is published in this
# repository's ffmuc/ branch:
# https://github.com/freifunkMUC/mattermost/tree/ffmuc
ARG GO_IMAGE=golang:1.27.5-bookworm

FROM ${GO_IMAGE} AS builder
ARG BUILD_NUMBER=12.2.1-ffmuc.1
ARG BUILD_HASH=unknown
WORKDIR /src
COPY server/ server/
RUN cd server \
 && go work init \
 && go work use . ./public \
 && CGO_ENABLED=0 go build -trimpath \
      -ldflags "-X github.com/mattermost/mattermost/server/public/model.BuildNumber=${BUILD_NUMBER} \
                -X github.com/mattermost/mattermost/server/public/model.BuildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
                -X github.com/mattermost/mattermost/server/public/model.BuildHash=${BUILD_HASH} \
                -X github.com/mattermost/mattermost/server/public/model.BuildHashEnterprise= \
                -X github.com/mattermost/mattermost/server/public/model.BuildEnterpriseReady=false" \
      -o /out/mattermost ./cmd/mattermost

FROM mattermost/mattermost-team-edition:12.2.1@sha256:a622768eb335d90f323f1be9358f62eaa642b0483daf25012bf9a9c1e0c7d956
# Swap in the patched server binary; everything else stays official.
COPY --from=builder --chown=2000:2000 /out/mattermost /mattermost/bin/mattermost
