FROM node:24.23.0-alphine3.24 AS builder
#create /app directory and move inside /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install

FROM node:24.23.0-alphine3.24
WORKDIR /app
COPY --from=builder /app /app
EXPOSE 8080
CMD ["node","server.js"]






















# FROM node:24.23.0
# #create /app directory and move inside /app
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node","server.js"]