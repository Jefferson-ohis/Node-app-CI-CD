FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npc ci --production
COPY . . 
EXPOSE 3000
CMD [ "node", "app.js"]
