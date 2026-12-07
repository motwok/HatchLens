# SPDX-License-Identifier: AGPL-3.0-or-later
# Root file system of the temporary WSL distribution of hatchlens-host
# enable-quota. Build: docker buildx build -o type=tar,dest=hatchlens-wsl.tar packaging/wsl
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache e2fsprogs e2fsprogs-extra
