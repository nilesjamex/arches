# Builds the Vue app, then serves it with Caddy, which also proxies /api to Django.
# Built and run by ../docker-compose.yml; the Caddyfile is mounted from the repo root.

FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Public Mapbox token, baked into the JS bundle at build time.
ARG VITE_MAPBOX_TOKEN=""
ENV VITE_MAPBOX_TOKEN=$VITE_MAPBOX_TOKEN
RUN npm run build

FROM caddy:2.10-alpine
COPY --from=build /app/dist /srv
