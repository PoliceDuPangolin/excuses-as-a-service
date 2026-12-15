# Réponses — Excuses-as-a-Service

## TP 1 — Conteneurs

### 1. Couches et cache
Les instructions `FROM`, `WORKDIR`, `COPY package*.json ./` et `RUN npm ci` changent rarement. Le code copié avec `COPY . .` et sa compilation changent plus souvent. Copier les fichiers de dépendances en premier permet de garder l'installation en cache quand seul le code change. Les métadonnées `GIT_SHA` et `BUILD_DATE` sont placées après les étapes coûteuses pour éviter d'invalider leur cache.

### 2. .dockerignore
Sans ce fichier, des fichiers inutiles ou sensibles pourraient être envoyés dans le contexte de build et copiés par `COPY . .` : `.env`, `.git`, `node_modules`, `dist` ou `coverage`. Cela peut alourdir le build, introduire des dépendances incompatibles et exposer des secrets. Le build régénère lui-même les dépendances et le code compilé.

### 3. Image et conteneur
Une image est un modèle contenant les fichiers et l'environnement nécessaires à l'application. Un conteneur est une instance de cette image. Un conteneur arrêté conserve normalement sa couche d'écriture et peut être redémarré. Avec `--rm`, il est supprimé automatiquement à son arrêt. L'image reste disponible.

### 4. npm ci et npm install
`npm ci` installe les versions verrouillées dans `package-lock.json`, sans modifier le lockfile, et échoue si celui-ci ne correspond pas à `package.json`. Ce dernier peut définir des plages de versions. Le lockfile fixe aussi les dépendances transitives, ce qui rend l'installation plus reproductible.

### 5. Taille de l'image
Une image volumineuse prend plus de place et peut ralentir son envoi vers GHCR et son téléchargement par Render. Le multi-stage permet de conserver uniquement le code compilé et les dépendances de production, installées avec `npm ci --omit=dev`.

### 6. localhost
Dans le conteneur de l'application, `localhost` désigne ce conteneur et non celui de PostgreSQL. Sur le réseau `excuses-net`, il faut utiliser `db:5432`, car Docker permet de résoudre le nom du conteneur. Depuis la machine hôte, `localhost` fonctionne si le port de PostgreSQL est publié sur l'hôte.

## TP 2 — Pipeline CI/CD

### 1. checkout et setup-node
`actions/checkout` récupère le code du dépôt sur le runner, notamment `package.json` et `package-lock.json`, nécessaires à `npm ci`. `actions/setup-node` prépare la version de Node demandée (24 dans le TP). Sans cette action, Node peut déjà être présent sur le runner, mais sa version n'est plus explicitement garantie par le workflow.

### 2. sha-… et latest
Un tag `sha-…` associe une image à un commit précis, à condition de ne pas réutiliser ce tag pour une autre image. `latest` peut pointer vers une version différente au fil des publications. Pour revenir en arrière, on peut appeler le deploy hook Render avec le tag d'une ancienne image encore disponible, puis vérifier `/version`.

### 3. GITHUB_TOKEN et PAT
`GITHUB_TOKEN` est fourni automatiquement par GitHub Actions pour le job. Sa durée de vie est limitée et ses permissions peuvent être restreintes, par exemple `contents: read` et `packages: write`. Un PAT est créé manuellement et peut avoir une durée de vie et des droits plus étendus. Le jeton automatique évite de gérer un PAT personnel pour publier l'image dans ce pipeline, sous réserve que le dépôt ait accès au paquet GHCR.

### 4. Secrets et variables
`RENDER_DEPLOY_HOOK` est un secret car son URL permet de déclencher un déploiement. `APP_URL` est une variable car elle contient l'adresse publique de l'application. Si le hook fuite, il faut le régénérer dans Render et mettre à jour le secret GitHub. Le webhook Discord doit également rester secret.

### 5. CI, livraison et déploiement continus
La CI vérifie automatiquement le code avec le lint, la compilation et les tests. La livraison continue prépare une version déployable, mais le passage en production peut nécessiter une validation manuelle. Le déploiement continu met automatiquement en production les changements validés. Le pipeline prévu dans le TP fait du déploiement continu après un push sur `main` et la réussite des tests : `test → image → deploy`.

### 6. if: failure()
Le job `notify-ko` dépend de `test`, `image` et `deploy`. La condition `if: failure()` au niveau du job lui permet de démarrer lorsqu'un job dont il dépend échoue. Si cette condition était uniquement dans un step, le job pourrait être ignoré avant même que le step soit évalué. Un job ignoré sur une pull request n'est pas à lui seul un échec.
