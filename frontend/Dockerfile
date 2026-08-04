# syntax=docker/dockerfile:1

# ---------- Build Stage ----------
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependency files first
COPY package*.json ./

# Install dependencies into a persistent npm cache mount, so packages
# survive across builds even if this layer's Docker cache is invalidated
RUN --mount=type=cache,target=/root/.npm \
    npm ci

# Copy source
COPY . .

# Build Angular
RUN npm run build

# ---------- Runtime Stage ----------
FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist/frontend/browser /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
