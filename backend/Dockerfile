# Stage 1: Build
FROM node:24-alpine AS builder

WORKDIR /app

# Install production dependencies
COPY package.json package-lock.json ./

RUN npm ci --omit=dev

# Copy source code
COPY . .

# Stage 2: Production
FROM node:24-alpine

# Patch OS-level Alpine vulnerabilities (libcrypto3, libssl3, etc.)
RUN apk update && apk upgrade --no-cache

# 2. Remove unused npm/npx/corepack CLIs from runtime image (eliminates bundled tar CVEs)
RUN rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /usr/local/bin/corepack
           
WORKDIR /app

# Create non-root user
RUN addgroup -S -g 10001 appgroup && \
    adduser -S -u 10001 -G appgroup appuser

# Copy application
COPY --from=builder --chown=10001:10001 /app/node_modules ./node_modules

COPY --from=builder --chown=10001:10001 /app/src ./src

COPY --from=builder --chown=10001:10001 /app/package.json ./package.json

# Environment variables
ENV NODE_ENV=production

EXPOSE 5001

USER 10001

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD ["node", "-e", "require('http').get('http://127.0.0.1:5001/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]

# Start application
CMD ["node", "src/index.js"]
