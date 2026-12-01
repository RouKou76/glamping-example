FROM node:22-bookworm-slim AS build

WORKDIR /app/glamping-frontend

COPY glamping-frontend/package.json glamping-frontend/package-lock.json ./
COPY glamping-frontend/tsconfig.json glamping-frontend/vitest.config.ts ./
COPY glamping-frontend/packages ./packages
COPY glamping-frontend/apps ./apps

RUN npm ci
RUN npm run build

FROM nginx:1.27-alpine

COPY nginx/demo.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/glamping-frontend/apps/guest/dist /usr/share/nginx/html/guest
COPY --from=build /app/glamping-frontend/apps/admin/dist /usr/share/nginx/html/admin

EXPOSE 80
