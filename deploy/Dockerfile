FROM node:22-alpine

WORKDIR /app
ENV NODE_ENV=production

COPY package.json ./
COPY src ./src

USER node
EXPOSE 8790

CMD ["node", "src/server.mjs", "--mode", "hub"]
