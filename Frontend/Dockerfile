FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci || npm install
COPY . .
# The CRA ESLint plugin fails with newer dependency versions; linting is not needed for the build.
ENV DISABLE_ESLINT_PLUGIN=true
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
