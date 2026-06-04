FROM nginx:1.27-alpine

COPY . /usr/share/nginx/html/

RUN rm -rf /usr/share/nginx/html/tests \
           /usr/share/nginx/html/node_modules \
           /usr/share/nginx/html/Dockerfile \
           /usr/share/nginx/html/.dockerignore \
           /usr/share/nginx/html/playwright.config.js

EXPOSE 80
