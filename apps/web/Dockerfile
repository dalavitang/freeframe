FROM node:20-alpine
ARG NPM_REGISTRY=https://mirrors.cernet.edu.cn/npm/
ENV npm_config_registry=$NPM_REGISTRY \
    COREPACK_NPM_REGISTRY=$NPM_REGISTRY

RUN corepack enable && corepack prepare pnpm@10.15.0 --activate

WORKDIR /app

# Copy package files
COPY package.json pnpm-lock.yaml ./

# Install dependencies
RUN pnpm install

# Copy the rest of the app
COPY . .

# Expose port
EXPOSE 3000

# Start in dev mode
CMD ["pnpm", "dev"]
