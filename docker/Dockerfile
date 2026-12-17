# Define build arguments for versioning, defaulting to safe fallbacks
ARG RELEASE_VERSION=1.7.6
ARG GIT_COMMIT=dev

# Build the manager binary
FROM golang:1.27.5-alpine3.25 AS builder

# Re-declare ARGs to make them available in this build stage
ARG RELEASE_VERSION
ARG GIT_COMMIT

# Install minimal build deps
RUN apk add --no-cache git

WORKDIR /workspace

# Clone & build MinIO Object Browser
RUN git clone --depth=1 --branch v1.7.6 https://github.com/OpenMaxIO/openmaxio-object-browser.git

RUN cd openmaxio-object-browser && \
    sed -i 's/{name:"OpenID",id:"openID",path:E.zZ.IDP_OPENID_CONFIGURATIONS,icon:(0,d.jsx)(m.fiF,{})},//g' ./web-app/build/static/js/main.45669c2e.js && \
    go mod edit -go=1.27 -toolchain=go1.27.5 \
      -require=github.com/prometheus/prometheus@v0.313.0-rc.1 \
      -require=golang.org/x/net@v0.65.0 \
      -require=golang.org/x/crypto@v0.57.0 \
      -require=github.com/golang-jwt/jwt/v4@v4.5.2 \
      -require=golang.org/x/oauth2@v0.37.0 \
      -require=google.golang.org/grpc@v1.84.0 \
      -require=github.com/go-openapi/spec@v1.0.1 \
      -require=github.com/go-openapi/validate@v1.0.0 \
      -require=github.com/klauspost/compress@v1.21.0 \
      -require=github.com/go-openapi/swag@v0.29.2 && \
    go mod tidy && \
    go mod download && \
    CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -a -ldflags "-X github.com/minio/console/pkg.Version=${RELEASE_VERSION} -X github.com/minio/console/pkg.ReleaseTag=${RELEASE_VERSION} -X github.com/minio/console/pkg.CommitID=${GIT_COMMIT} -X github.com/minio/console/pkg.ShortCommitID=${GIT_COMMIT}" -o console ./cmd/console

FROM alpine:3.25.0

WORKDIR /usr/local/bin

COPY --from=builder --chown=1000 /workspace/openmaxio-object-browser/console .

# Avoiding vulnerabilities
RUN set -x \
    && apk add --upgrade --no-cache apk-tools

# Upgrade all tools to avoid vulnerabilities
RUN set -x && apk upgrade --no-cache --available

ENTRYPOINT ["/usr/local/bin/console"]
