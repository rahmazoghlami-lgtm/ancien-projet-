# Project notes

freecode reads this file before every change. Add anything it should always remember about this project.

## BioValoris Tunisie — notes projet
- App React/Vite + Express dans un seul dépôt ; en production Express sert `frontend/dist` (donc `STATIC_DIR=../frontend/dist`).
- Données générées par `backend/scripts/generer_donnees.mjs` ; toutes les valeurs sont des estimations marquées `potentiel_estime`.
- La liste `/api/gouvernorats` renvoie des lignes résumées (`potentiels`, `scores`, `priorites`) ; `format.valeur()` gère les deux formes.
- Lancer : `cd backend && PORT=3000 STATIC_DIR=../frontend/dist node server.js`.
- Tests : `cd backend && npm test` (33 tests) ; `cd frontend && bun run test` (22 tests). Ne pas lancer `bunx vitest` depuis la racine : le paquet n’y est pas résolu.
- Cache Bun non inscriptible par défaut : utiliser `BUN_INSTALL_CACHE_DIR=/tmp/bun-cache bun install`.
- Espace décideurs : SQLite `backend/data/biovaloris.sqlite` via `node:sqlite` (pas de dépendance native).
  Les contributions validées remplacent les estimations ; ne jamais supprimer l’historique sans confirmation.
- `ADMIN_TOKEN` protège les écritures quand il est défini ; sans lui, mode démonstration assumé.
- Après une mutation, `api` vide son cache et `App.charger()` recharge carte/KPI/sources.
- Modules v1.3 : `/gisements` (choroplèthe des déchets compostables) et `/formulateur` (calcul temps réel C/N, humidité, MS, densité, pH, CE + optimisation).
  Données dans `backend/data/waste_tunisia_db.json`, générées par `backend/scripts/generer_dechets.mjs` (21 matières, 6 familles, 24 gouvernorats).
  API : `/api/dechets`, `/api/dechets/matieres`, `/api/dechets/methodes`, `/api/dechets/:code`, POST `/api/dechets/formulation`, POST `/api/dechets/optimiser`.
  Ne jamais inventer un tonnage régional : tout dérive des productions `donnees_filieres.json` ou de la population INS avec un coefficient explicite et un niveau de fiabilité.
- L’optimisation résout un système 3×3 par déterminants (somme des parts, C/N 27,5, humidité 55 %), filtre les parts 3-80 %, pH 5-8,5, CE < 8, puis classe les triplets ; repli à 2 matières avec `exact: false`.
- Filtre famille de la carte : intensité de la famille sélectionnée sur les 24 gouvernorats (pas seulement les dominantes, sinon la carte se grise). En mode « dominant » + famille active, la coloration passe sur l’échelle de potentiel.
- Mobile : quand une fiche gisement est ouverte, `.carte-corps.fiche-ouverte` masque les contrôles Leaflet, la légende et la note carte, et remonte le panneau à z-index 1200 (sinon zoom et attribution OSM passent par-dessus). Barres de la fiche en `isAnimationActive={false}` pour éviter une capture pendant l’animation.
- Tests frontend des modules : `frontend/tests/dechets.test.jsx` mocke `services/api.js` et `CarteGisements` (Leaflet ne tourne pas sous jsdom) ; utiliser `fireEvent.change` pour les `input[type=range]`.
- Carte pédologique v1.4 : `backend/data/sols_tunisie.json` produite par `backend/scripts/recuperer_sols.mjs`
  (ISRIC SoilGrids 2.0, `soc`/`bdod`/`clay`/`phh2o`, 0-5/5-15/15-30 cm, 5-6 points par gouvernorat, 136 points).
  L’API renvoie 500 sur `oc` : utiliser `soc`. Ne jamais relancer une collecte complète sans raison (≈10 min, timeouts).
  Attention aux facteurs d’échelle : `soc` et `clay`/`phh2o` sont déjà divisés par `d_factor` (10) — ne pas rediviser.
- Score v1.4 : cinq critères (`gisement`, `faisabilite`, `demande`, `logistique`, `sol`) avec
  `PONDERATION_FILIERE` dans `services/scores.js` (compost 32/21/15/12/20, biochar 33/20/15/12/20, biogaz 38/24/18/14/6).
  `besoinCarbone(soc_pct)` mappe les classes de `meta.seuils_pct` vers 100/75/45/20/0. Le critère sol ne varie pas avec la saison.
  Régénérer `donnees_filieres.json` après toute modification (`node scripts/generer_donnees.mjs`).
- Onglet Carte, mobile : `Carte.jsx` ajoute aussi `fiche-ouverte` à `.carte-corps` (sinon zoom Leaflet et attribution passent sur le panneau) ; à ≤720 px les 5 couches passent sur deux lignes et `.carte-corps`/`.carte-zone` suivent le flux (hauteur auto, carte ≥58 vh) : sinon la barre d’outils repliée fait déborder la page.
- Onglet Carte : mode `filiere === "sol"` (SOC en % dans `valeurSaison`, besoin 0-100 dans `scoreSaison`, échelle `couleurSol`
  inversée rouge→vert). Le seuil des filtres porte sur le besoin, pas sur le taux. `Carte.jsx` ajoute SOC/stock/classe au CSV et au GeoJSON.
- Dimension saisonnière : `backend/services/saisons.js` répartit le gisement annuel (grignons 50 % hiver, paille 75 % été, noyaux 75 % automne), amortit le biochar de moitié, applique un facteur température au biogaz (0,92–1,06), puis recalcule scores et terciles par saison. La somme des 4 saisons est normalisée sur le potentiel annuel, y compris après validation.
- `?saison=hiver|printemps|ete|automne` sur `/api/filieres/:type`, `/api/priorites`, `/api/kpi` ; `/api/saisons` renvoie le profil national. La fiche `/api/gouvernorats/:code` expose `saisons`.
- Identité visuelle : fond blanc, titres verts (`#0b6b4f` / `#084c39`), texte et chiffres bleus (`#14395c` / `#1d5f8a`). Variables dans `frontend/src/index.css`.
- `tests/setup.js` fournit un `ResizeObserver` factice : Recharts en a besoin sous jsdom.
- Vérification visuelle locale : `/usr/bin/chromium-headless-shell` existe, pilotable avec Playwright (`/opt/freecode-tools/node_modules/playwright`). Contrôler `pageerror`/`console` + compter `.leaflet-overlay-pane path` (attendu : 24) et les tuiles chargées.
- Piège évité : après un refactor de `format.js`, une fonction supprimée (`valeur`) était encore appelée dans `CarteInteractive.jsx` ; le build passait mais la carte plantait à l’exécution. Vérifier les appels de fonctions, pas seulement les imports.
