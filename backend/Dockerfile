FROM node:26.15.1-alpine AS builder

WORKDIR /app/backend

COPY ./backend/package.json ./backend/package-lock.json ./

RUN npm ci

COPY ./backend .

RUN npm run build && npm prune --omit=dev

FROM node:26.15.1-alpine

WORKDIR /app/backend

# upgrade OS packages to pick up security fixes newer than the base image
# need curl command for healthcheck
# npm is not needed at runtime and bundles its own vulnerable dependencies
RUN apk upgrade --no-cache && \
    apk add --no-cache curl && \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

COPY --from=builder /app/backend/package.json ./
COPY --from=builder /app/backend/node_modules ./node_modules
COPY --from=builder /app/backend/dist ./dist

CMD ["node", "./dist/index.js"]
