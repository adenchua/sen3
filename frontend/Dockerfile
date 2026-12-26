FROM node:26.15.1-alpine AS builder

WORKDIR /app/frontend

COPY ./frontend/package.json ./frontend/package-lock.json ./

RUN npm ci

COPY ./frontend .

RUN npm run build

FROM nginx:1.30.9-alpine

WORKDIR /app

# pick up security fixes newer than the base image. Packages are named explicitly because a
# blanket upgrade could replace the official nginx build with Alpine's own nginx package
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client zlib

COPY ./frontend/nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/frontend/dist /usr/share/nginx/html
