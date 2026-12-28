FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

ARG VITE_API_URL=/api
ENV VITE_API_URL=$VITE_API_URL

COPY . .
RUN npm run build

FROM nginx:alpine
# Defaults for Docker Compose; hosting platforms override them with service variables.
# PORT: port nginx listens on. API_UPSTREAM: backend address that /api is passed to.
# NGINX_ENTRYPOINT_LOCAL_RESOLVERS: lets the image fill in NGINX_LOCAL_RESOLVERS from /etc/resolv.conf.
ENV PORT=80 \
    API_UPSTREAM=http://backend:8080 \
    NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]