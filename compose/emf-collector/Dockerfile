FROM node:lts-alpine@sha256:0b8e30cad39525bc7475b098af04fae90f37a981945a51bc129288087ec9129f

WORKDIR /app
COPY package.json package-lock.json .
RUN npm ci --omit=dev --ignore-scripts
COPY index.js .

USER node
CMD ["node", "index.js"]
