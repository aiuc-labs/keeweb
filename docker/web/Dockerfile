# syntax=docker/dockerfile:1

ARG NODE_VERSION=18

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
# 只跑构建任务链，跳过 eslint：1.19.0 的 lint 配置引用了缺失的 prettier 配置，
# 与镜像产物无关，lint 交给 CI 单独把关。
# --force：容器内没有 .git 元数据，grunt 取 commit sha 会告警并中止，该告警不影响产物。
RUN npx grunt --force clean copy:html copy:icons copy:wallpapers copy:manifest htmlinkrel:images webpack:app inline htmlinkrel:assets htmlmin csp-hashes copy:content-dist string-replace:service-worker string-replace:update-manifest copy:dist-icons copy:dist-wallpapers copy:dist-manifest


FROM nginx:1.27-alpine

ENV TZ=Asia/Shanghai

COPY docker/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist/ /usr/share/nginx/html/

EXPOSE 8080
