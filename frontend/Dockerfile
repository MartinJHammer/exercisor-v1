FROM node:lts-alpine3.23

WORKDIR /app

RUN npm install -g pnpm

RUN corepack enable && corepack prepare pnpm@latest --activate

COPY package.json pnpm-lock.yaml ./

RUN pnpm i

# Copies everything into the container (use .dockerignore as necessary)
COPY . .

EXPOSE 4200

# Used for CONTAINER commands
CMD ["pnpm", "start", "--host", "0.0.0.0"]