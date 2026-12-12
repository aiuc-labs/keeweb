# syntax=docker/dockerfile:1

ARG NODE_VERSION=18
ARG GIT_SHA=unknown

FROM node:${NODE_VERSION}-bookworm-slim AS build

# FROM 之前声明的 ARG 在 RUN 中不可见，需在阶段内重新声明
ARG GIT_SHA

ENV PUPPETEER_SKIP_DOWNLOAD=1 \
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
# 只跑构建任务链，跳过 eslint：1.19.0 的 lint 配置引用了缺失的 prettier 配置，
# 与镜像产物无关，lint 交给 CI 单独把关。
# 容器内没有 .git，显式传 commit sha，避免 grunt 因取不到 sha 告警而中止。
RUN npx grunt --commit-sha=${GIT_SHA} clean copy:html copy:icons copy:wallpapers copy:manifest htmlinkrel:images webpack:app inline htmlinkrel:assets htmlmin csp-hashes copy:content-dist string-replace:service-worker string-replace:update-manifest copy:dist-icons copy:dist-wallpapers copy:dist-manifest


FROM nginx:1.27-alpine

ENV TZ=Asia/Shanghai

COPY docker/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist/ /usr/share/nginx/html/

EXPOSE 8080
