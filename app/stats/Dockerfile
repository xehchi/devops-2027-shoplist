# ShopList stats - Node.js
FROM node:24-alpine

WORKDIR /app

# No npm install: the stats service has no external packages
COPY package.json .
COPY server.js .

EXPOSE 3000

CMD ["node", "server.js"]
