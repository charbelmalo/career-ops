# Build and serve the career-ops web UI (Next.js App Router) for
# careers.charbelmalo.online.
#
# Homelab addition — kept on the 'digicharbel' fork branch (git merge
# upstream/main carries it forward). The career-ops checkout (the data the UI
# reads/writes: pipeline, cv, config, reports) is bind-mounted at /career-ops at
# runtime and shared with the host CLI, so CLI and web stay on the same files.
# Caddy fronts this service with basic_auth; it exposes no host port.

FROM node:22-bookworm-slim AS build
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY package.json package-lock.json ./
# Retry-hardened: the install registry can be flaky; don't fail the whole
# image build on a single transient fetch error.
RUN npm ci --no-audit --no-fund \
      --fetch-timeout=900000 --fetch-retries=5 --fetch-retry-maxtimeout=180000
COPY . .
RUN npm run build

FROM node:22-bookworm-slim AS run
WORKDIR /app
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    CAREER_OPS_ROOT=/career-ops
COPY --from=build /app/.next ./.next
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/public ./public
COPY --from=build /app/package.json ./package.json
COPY --from=build /app/next.config.mjs ./next.config.mjs
EXPOSE 3000
CMD ["node_modules/.bin/next", "start", "-p", "3000", "-H", "0.0.0.0"]
