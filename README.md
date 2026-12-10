# BioValoris Tunisie

Plateforme cartographique du potentiel de valorisation des déchets agricoles des 24
gouvernorats tunisiens, selon trois filières : **compost**, **biochar** et **biogaz**.
Chaque territoire reçoit un score de priorité multicritère et une recommandation de filière,
recalculés pour l’année ou pour l’une des quatre **saisons** (hiver, printemps, été, automne).
Un cinquième critère, le **besoin en carbone organique du sol**, relie la carte pédologique
(SoilGrids 2.0) au choix de filière.
Depuis la version 1.3, deux modules complètent l’analyse : une **carte des gisements
compostables** (21 matières, 6 familles, profil mensuel) et un **formulateur de compost**
qui calcule en temps réel C/N, humidité, matière sèche, densité, pH et conductivité.
Interface blanche, titres verts, données bleues.

> Toutes les valeurs sont des **estimations calculées** à partir de séries nationales et de
> coefficients publiés. Elles ne remplacent pas un inventaire de terrain ONAGRI/CRDA.
> Chaque chiffre est traçable dans `backend/data/sources.json`.

## Aperçu

| Page | Contenu |
|---|---|
| Accueil | synthèse nationale, trois filières, classement des territoires |
| Carte | choroplèthe Leaflet, couche **Sol & carbone** (carbone organique 0-30 cm), filtre saisonnier, filtres, fiche latérale, exports |
| Gisements | choroplèthe des déchets compostables, filtres par famille, coloration dominant / potentiel / équilibre C/N, fiche latérale, export CSV |
| Formulateur | sélection du gouvernorat et des matières locales, parts ajustables, calcul temps réel, diagnostic, optimisation C/N et humidité |
| Tableau de bord | KPI et Top 5 saisonniers, matrice gouvernorat × filière, profil national par saison, radar comparatif |
| Données | espace décideurs : saisie, import CSV, validation, journal |
| Méthode & sources | formules, pondérations, limites, bibliographie, versions |

## Stack

- **Frontend** : React 18 + Vite 6, Tailwind CSS 4, Leaflet / react-leaflet, Recharts.
- **Backend** : Node.js + Express 4, Swagger UI sur `/api-docs`.
- **Données** : JSON + GeoJSON (24 contours geoBoundaries, licence ODbL). Le schéma est
  compatible PostgreSQL/PostGIS : une table `gouvernorats` avec une colonne `geom`
  peut remplacer les fichiers sans changer l'API.

## Installation

```bash
# dépendances
cd backend && bun install
cd ../frontend && bun install

# développement (deux terminaux)
cd backend && node --watch server.js        # API sur :3001
cd frontend && bun run dev                  # Vite sur :5173, proxy /api
```

En production, Express sert le build React sur une seule origine :

```bash
cd frontend && bun run build
cd ../backend && PORT=3000 STATIC_DIR=../frontend/dist node server.js
```

Ouvrir <http://localhost:3000>. Documentation interactive : <http://localhost:3000/api-docs>.

### Variables d'environnement

Copier `backend/.env.example` et `frontend/.env.example`.

| Variable | Rôle | Défaut |
|---|---|---|
| `PORT` | port Express | `3001` |
| `STATIC_DIR` | build frontend à servir | `../frontend/dist` |
| `CORS_ORIGIN` | origines autorisées (liste séparée par virgules) | toutes |
| `DATABASE_URL` | PostgreSQL/PostGIS optionnel | vide |

## API

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/gouvernorats` | 24 gouvernorats résumés (`q`, `region`, `priorite`) |
| GET | `/api/gouvernorats/:code` | fiche complète (`TN-61`) |
| GET | `/api/gouvernorats/geojson` | contours des 24 gouvernorats |
| GET | `/api/saisons` | profil national par saison + méthode |
| GET | `/api/dechets` | gisements compostables des 24 gouvernorats, familles, matières, totaux |
| GET | `/api/dechets/matieres` | catalogue physico-chimique (C, N, C/N, humidité, densité, pH, CE) |
| GET | `/api/dechets/methodes` | coefficient, méthode, fiabilité et sources de chaque matière |
| GET | `/api/dechets/:code` | fiche d’un gouvernorat : répartition, bilan C/N, profil mensuel, matières |
| POST | `/api/dechets/formulation` | bilan d’un mélange `{ code, parts: [{ id, pct }], tonnage }` + diagnostic |
| POST | `/api/dechets/optimiser` | proposition atteignant C/N 25-30 et 50-60 % d’humidité |
| GET | `/api/filieres/:type` | `compost`, `biochar` ou `biogaz` + min/max (`?saison=`) |
| GET | `/api/priorites` | classement (`filiere`, `limit`, `?saison=`) |
| GET | `/api/sources` | bibliographie |
| GET | `/api/kpi` | totaux nationaux par filière (`?saison=`) |
| GET | `/api/contributions` | journal des données proposées / validées + statistiques |
| POST | `/api/contributions` | proposer une donnée (`code`, `filiere`, `potentiel`, `source_titre`, `auteur`…) |
| POST | `/api/contributions/import` | import en lot `{ lignes: [...] }` (1 à 200 lignes) |
| PATCH | `/api/contributions/:id` | passer en `valide` ou `rejete` |
| DELETE | `/api/contributions/:id` | supprimer une entrée |
| GET | `/api/sante` | état du service |

Les routes `filieres`, `priorites` et `kpi` acceptent `?saison=hiver|printemps|ete|automne`
(ou `annuel`, valeur par défaut). Une saison inconnue renvoie `400`.

Erreurs : `400` pour une entrée invalide, `404` pour une ressource inconnue, `500` sinon.

## Carte pédologique et critère carbone

`backend/data/sols_tunisie.json` est produite par `backend/scripts/recuperer_sols.mjs` :

```bash
node backend/scripts/recuperer_sols.mjs   # ISRIC SoilGrids 2.0, ~10 min
```

Le script échantillonne 5 à 6 points par gouvernorat (propriétés `soc`, `bdod`, `clay`,
`phh2o`, profondeurs 0-5, 5-15 et 15-30 cm), calcule le SOC moyen, le stock en t C/ha et
la texture, puis écrit les classes et le besoin d’amendement. Moyenne nationale : **1,50 %**
de carbone organique sur 0-30 cm (0,38 % à Tataouine, 3,11 % à Tunis).

Le score de priorité comporte désormais cinq critères, avec une pondération par filière :

| Critère | Compost | Biochar | Biogaz |
|---|---|---|---|
| Gisement | 32 % | 33 % | 38 % |
| Faisabilité | 21 % | 20 % | 24 % |
| Demande | 15 % | 15 % | 18 % |
| Logistique | 12 % | 12 % | 14 % |
| Besoin en carbone du sol | 20 % | 20 % | 6 % |

Dans l’onglet **Carte**, le mode « Sol & carbone » affiche le SOC du rouge (sol carencé)
au vert (sol riche) ; la fiche latérale et les exports CSV/GeoJSON incluent le taux, le stock
et le besoin. Sources : S23 (SoilGrids), S26 (Poggio et al. 2021), S27 (Soil Atlas of Africa),
S28 (cartes CRDA).

## Gisements compostables et formulateur

`backend/data/waste_tunisia_db.json` est produite par `backend/scripts/generer_dechets.mjs` :

```bash
node backend/scripts/generer_dechets.mjs
```

Aucune statistique régionale officielle n’est inventée. Les tonnages sont dérivés des
productions déjà documentées (`donnees_filieres.json`, FAOSTAT/ONAGRI) et de la population
(INS) par des coefficients explicites, stockés avec chaque matière :

| Exemple | Coefficient | Fiabilité |
|---|---|---|
| Grignons bruts | 0,35 × production d’olives | Estimation dérivée |
| Bois de taille olivier | 0,30 t/t d’olives | Estimation dérivée |
| Margines | 0,55 m³/t d’olives (1,03 t/m³) | Littérature scientifique |
| Fumiers / fientes | clé régionale appliquée aux déjections | Estimation dérivée |
| FODM | 0,55 kg/hab/j × 60 % fermentescible | Officiel (ratio ANGed) |
| Boues de STEP | 18 kg/hab/an déshydratées | Officiel (ratio ONAS) |

Chaque matière porte un profil physico-chimique issu de la littérature tunisienne et
méditerranéenne (S3-S17, S24-S25), une saisonnalité mensuelle et ses risques d’usage.
Le niveau de fiabilité et la méthode sont consultables dans la fiche du gouvernorat, via
`/api/dechets/methodes` et sur la page Méthode & sources.

Le calcul du mélange se fait sur matière fraîche : `C/N = Σ(part·MS·C) / Σ(part·MS·N)`
et `humidité = Σ(part·humidité)`. L’optimisation résout un système 3×3 (somme des parts,
C/N cible 27,5, humidité cible 55 %) sur les triplets de matières locales ; à défaut de
solution exacte, elle renvoie le meilleur compromis à deux matières.

## Dimension saisonnière

Les gisements agricoles ne sont pas disponibles uniformément dans l’année. Chaque potentiel
saisonnier est la part du gisement annuel disponible pendant la saison (grignons 50 % en hiver,
paille 75 % en été, noyaux 75 % en automne, etc.). Le biochar est amorti de moitié vers la moyenne
annuelle, car la matière peut être stockée ; le biogaz suit la température (0,92 à 1,06). Les
critères faisabilité / demande / logistique sont ajustés, puis le score 40/25/20/15 et les
priorités par terciles sont recalculés pour chaque saison.

Ces parts sont des **hypothèses méthodologiques** fondées sur les calendriers de récolte
tunisiens, pas des mesures de terrain. La somme des quatre saisons est normalisée sur le
potentiel annuel affiché, y compris après validation d’une contribution.

## Espace décideurs

Un décideur peut remplacer une estimation par une donnée de terrain sourcée :

1. **Saisie** : gouvernorat, filière, potentiel annuel (t/an ou MWh/an), année, titre de source,
   URL/DOI, auteur et commentaire. Un import CSV est aussi disponible
   (`code;filiere;potentiel;annee;source_titre;source_url;auteur`).
2. **Proposition** : la valeur est enregistrée dans SQLite (`backend/data/biovaloris.sqlite`)
   mais ne modifie pas la carte.
3. **Validation** : la valeur remplace la référence pour ce couple gouvernorat × filière ;
   les scores, priorités et KPI sont recalculés avec la pondération 40/25/20/15.
   La référence et la source validée restent visibles dans la fiche.
4. **Traçabilité** : toutes les entrées restent dans le journal ; une suppression est confirmée.

En production, définir `ADMIN_TOKEN` : les écritures exigent alors l’en-tête `x-admin-token`.
Sans cette variable, l’application fonctionne en mode démonstration (écriture ouverte), ce que
l’interface indique explicitement. Ce jeton partagé est un garde-fou simple, pas une gestion
multi-utilisateurs : pour un usage institutionnel, ajouter une authentification et des rôles.

## Données

`backend/scripts/generer_donnees.mjs` reconstruit `donnees_filieres.json` :

```bash
node backend/scripts/generer_donnees.mjs
```

Le script documente les coefficients, donc toute modification de méthode est relue et
versionnée. Chaque fiche contient `potentiel_estime: true`, `criteres`, `priorite`,
`contraintes` et `sources`.

## Tests

```bash
cd backend && npm test                  # node:test — 36 tests API, calculs, sols et saisons
cd frontend && bun run test             # Vitest + Testing Library — 23 tests
```

Les rapports JUnit sont écrits dans `test-results/`. La suite backend couvre le cycle complet
proposition → validation → recalcul → rejet sur une base SQLite temporaire, ainsi que la base
des 24 gouvernorats, le carbone organique, la formulation, l’optimisation et ses cas d’erreur (36 tests) ; la suite
frontend couvre le formatage, les valeurs saisonnières, la légende, les filtres, la fiche
gisements, la couche sol et les métriques du formulateur (23 tests).

## Accessibilité et performance

- Contrastes AA sur les textes, focus visible, `aria-label` sur les contrôles de carte.
- Navigation clavier des onglets et boutons ; alternatives textuelles aux graphiques.
- Carte chargée uniquement sur `/carte`, découpage des lots Leaflet / Recharts / export.
- Cache mémoire des réponses API et cache HTTP d'un jour sur le GeoJSON.

## Déploiement

- **Vercel** : build `frontend`, sortie `dist` ; les routes `/api` doivent pointer vers le
  backend (rewrites) ou être déployées comme fonctions.
- **Railway / Render** : service Node `backend`, variable `STATIC_DIR` vers le build
  frontend, ou deux services séparés avec `CORS_ORIGIN` défini.
- Le backend n'a pas d'état : les JSON sont relus au démarrage.

## Structure

```text
backend/
  server.js, app.js
  routes/{gouvernorats,filieres,priorites,sources,contributions,saisons,dechets}.js
  services/{donnees,scores,contributions,saisons,dechets}.js
  data/{gouvernorats.geojson,donnees_filieres.json,sources.json,waste_tunisia_db.json,sols_tunisie.json}
  scripts/{generer_donnees,generer_dechets,recuperer_sols}.mjs
  tests/{api,contributions,dechets}.test.js
frontend/
  src/components/{CarteInteractive,FicheGouvernorat,Filtres,Legende,Bibliographie,CarteGisements,FicheGisement}.jsx
  src/pages/{Accueil,Carte,Dashboard,Donnees,APropos,Gisements,Formulateur}.jsx
  src/services/api.js, src/utils/format.js
  tests/{donnees,interface,dechets}.test.jsx
docs/{METHODOLOGIE.md,GUIDE_UTILISATEUR.md}
```

## Sources principales

FAOSTAT (S1), ONAGRI (S2), Anvari et al. 2024 (S3), Bensidhom et al. 2018 (S4),
Hachicha et al. 2006 (S5), Marks et al. 2020 (S6), Chniguir et al. 2025 (S7),
ANGed (S24) et ONAS (S25) pour les ratios urbains, SoilGrids (S23, S26),
Soil Atlas of Africa (S27) et CRDA (S28) pour le carbone organique des sols.
Liste complète et vérifiée dans `sources.json` et sur la page Méthode.
