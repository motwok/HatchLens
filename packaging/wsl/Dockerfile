# SPDX-License-Identifier: AGPL-3.0-or-later
# Root file system of the temporary WSL distribution of hatchlens-host
# enable-quota. Build: docker buildx build -o type=tar,dest=hatchlens-wsl.tar packaging/wsl
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache e2fsprogs e2fsprogs-extra
