# --- Étape 1 : dépendances de production seulement ---
FROM node:26.15.0-alpine3.25 AS dependances
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-fund --no-audit

# --- Étape 2 : exécution avec l'utilisateur « node » fourni par l'image ---
FROM node:26.15.0-alpine3.25
# npm ne sert plus à l'exécution, et c'est lui qui embarque les failles HIGH trouvées par Trivy
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx
WORKDIR /app
COPY --from=dependances /app/node_modules ./node_modules
COPY package.json *.js ./
COPY public ./public
USER node
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "--require", "./telemetrie.js", "serveur.js"]
