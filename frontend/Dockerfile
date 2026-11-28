# Imagen base de Node.js (Vite 8 requiere Node 22.12 o superior)
FROM node:22-alpine

WORKDIR /app

# Primero las dependencias para aprovechar la cache de capas
COPY package.json package-lock.json .npmrc ./
RUN npm ci

COPY . .

EXPOSE 5173

# --host 0.0.0.0: permite entrar desde el navegador de la computadora anfitriona
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173", "--strictPort"]
