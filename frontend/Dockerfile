FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm AS development

WORKDIR /app

RUN corepack enable && corepack prepare pnpm@latest --activate

COPY package.json pnpm-lock.yaml ./

RUN pnpm i

# Copies everything into the container (use .dockerignore as necessary)
COPY . .

EXPOSE 4200

# Used for CONTAINER commands
CMD ["pnpm", "start", "--host", "0.0.0.0"]