FROM node:20-alpine

WORKDIR /app

# Dependencies pehle copy karo (cache ke liye)
COPY package*.json ./
RUN npm install

# Source copy karo
COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]