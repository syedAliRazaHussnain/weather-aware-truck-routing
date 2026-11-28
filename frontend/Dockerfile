# The web image, built in two stages:
#   build - installs packages and builds the static site with Vite (Node is only used here)
#   serve - nginx serves the built files and passes /api to the API container
#
#   docker build -t truck-web .

FROM node:24-alpine AS build
WORKDIR /app
# Copy only the package files first, so code changes don't reinstall every package.
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Empty by default: the browser calls /api on the same address and nginx passes it on.
# Set it only to point this build at an API somewhere else.
ARG VITE_API_URL=""
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build


FROM nginx:1.29-alpine AS serve
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
