# syntax=docker/dockerfile:1

ARG NODE_VERSION=20

FROM node:${NODE_VERSION}-bookworm-slim AS build

ENV NODE_OPTIONS=--openssl-legacy-provider \
    PUPPETEER_SKIP_DOWNLOAD=1 \
    PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=1 \
    ELECTRON_SKIP_BINARY_DOWNLOAD=1 \
    npm_config_audit=false \
    npm_config_fund=false

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git python3 make g++ \
    && rm -rf /var/lib/apt/lists/*

# package-lock.json 中部分依赖写成 git+ssh://git@github.com/...，构建环境没有 SSH 私钥，
# 统一改写成 HTTPS 后再安装
RUN git config --system url."https://github.com/".insteadOf "ssh://git@github.com/" \
    && git config --system --add url."https://github.com/".insteadOf "git@github.com:" \
    && git config --system --add url."https://github.com/".insteadOf "git+ssh://git@github.com/"

WORKDIR /src

COPY package.json package-lock.json ./
RUN npm ci --omit=optional --ignore-scripts

COPY . .
RUN npx grunt


FROM nginx:1.27-alpine

ENV TZ=Asia/Shanghai

COPY docker/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist/ /usr/share/nginx/html/

EXPOSE 8080
