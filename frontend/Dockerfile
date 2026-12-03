FROM node:22-alpine
RUN apk add --no-cache git
RUN git clone https://github.com/Allelore05/SSS2026.git /src
WORKDIR /src/app

COPY package*.json ./
RUN npm ci
COPY . .

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]
