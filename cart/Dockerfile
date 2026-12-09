FROM node:24.23.0
#create /app directory and move inside /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV REDIS_HOST:"redis" \
    CATALOGUE_HOST:"catalogue" \
    CATALOGUE_PORT:"8080"
CMD ["node","server.js"]