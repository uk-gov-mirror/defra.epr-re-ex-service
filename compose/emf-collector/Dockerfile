FROM node:lts-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33

WORKDIR /app
COPY package.json package-lock.json .
RUN npm ci --omit=dev --ignore-scripts
COPY index.js .

USER node
CMD ["node", "index.js"]
