# Dockerfile: builds the website (React) as a container image: Node builds
# the static files, nginx serves them.
#
# Build only for now (build-frontend.yml): the live site is still the same
# build uploaded to S3 and served by CloudFront (deploy-frontend.yml).
# Base images are pinned by digest, like backend/Dockerfile.

FROM node:25-alpine@sha256:bdf2cca6fe3dabd014ea60163eca3f0f7015fbd5c7ee1b0e9ccb4ced6eb02ef4 AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG VITE_API_BASE_URL=/api/v1
RUN npm run build

FROM nginx:1.31-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
COPY --from=build /app/dist /usr/share/nginx/html
