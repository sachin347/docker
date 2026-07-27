FROM node:14

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

VOLUME [ "/temp" ]
EXPOSE 90

CMD [ "npm", "start" ]