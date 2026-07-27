FROM node:14

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

VOLUME [ "/temp" ]
EXPOSE 100

CMD [ "npm", "start" ]