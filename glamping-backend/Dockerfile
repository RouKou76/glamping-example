FROM node:22-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends build-essential python3 ca-certificates \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /app/glamping-backend

COPY glamping-backend/package.json glamping-backend/package-lock.json ./
RUN npm ci

COPY glamping-backend/ ./
# prisma/seed.ts читает ../../scripts/transfers-seed.json относительно prisma/
COPY scripts/ /app/scripts/

RUN npx prisma generate && npm run build

COPY glamping-backend/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

EXPOSE 3000
ENTRYPOINT ["docker-entrypoint.sh"]
