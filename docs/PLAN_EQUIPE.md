# MSPR TPRE612 — MATCH DATA : plan de travail du binôme

> Bloc 1 « Construire le socle de données » — RNCP 37827 Développeur en IA
> Préparation : 21 h · Soutenance : 20 min de présentation + 30 min d'entretien avec le jury

## 1. Le projet en une phrase

Construire un **pipeline reproductible** qui prend 5 sources de données hétérogènes (partenaires et prestations de HealthAI Coach), les **collecte**, les **nettoie**, les **consolide** dans une **base de données conforme au RGPD**, puis les **expose via une API REST**.

```
SOURCES → COLLECTE → TRANSFORMATION → STOCKAGE → INTERROGATION → EXPOSITION VIA API
```

À ne pas faire : un moteur de matching, du ML, un score, un front-end, du MLOps, l'authentification avancée, ou l'intégration de l'historique Spark dans la base (§16).

## 2. Les sources

| # | Source | Format | Ce qu'il faut faire | Compétence |
|---|--------|--------|---------------------|------------|
| S1 | `match_s1_referentiel_partenaires.sqlite` | SQLite (400 à 500 partenaires) | Requêtes SQL d'extraction et d'exploration | A1C2, A1C1 |
| S2 | `match_s2_catalogue_prestations_2024.xlsx`, `_2025.csv`, `match_s2_ajouts_prestations_2026.csv` | Tableur et CSV (environ 2 600 prestations) | Chargement automatisé, colonnes et prix hétérogènes | A1C1, A1C3 |
| S3 | Service REST local paginé | JSON/NDJSON | Client HTTP avec pagination et gestion d'erreurs | A1C1 |
| S4 | 360 pages HTML sur un serveur local | HTML | Scraping automatisé de 50 à 100 pages | A1C1 |
| S5 | Historique de 180 000 sollicitations | Apache Spark SQL (Docker, 4 Go de RAM) | Script d'extraction et 2 à 3 requêtes Spark SQL significatives, **sans** les intégrer à la base | A1C1, A1C2 |

Pièges prévus dans les données : doublons exacts ou proches, valeurs manquantes, dates et montants dans plusieurs formats, codes géographiques hétérogènes (FR, France, National…), modalités (remote, visio, online…), langues (FR, fr-FR, Français), catégories historiques, HTML dans les descriptions, enregistrements invalides.

## 3. Les compétences évaluées (le plus important)

| Compétence | Coefficient | Ce qu'elle exige concrètement |
|---|---|---|
| **A1C1** Extraction automatisée (web service, scraping, fichiers, base, big data) | **4** | Scripts relançables pour les 5 sources |
| **A1C2** Requêtes SQL (SGBD et big data) | 3 | Requêtes sur SQLite et 2 à 3 requêtes Spark SQL |
| **A1C3** Agrégation, nettoyage, homogénéisation | 2 | Règles de nettoyage, déduplication, consolidation tracée |
| **A1C4** Base de données conforme RGPD (MCD, MPD, import) | 3 | Modèle conceptuel et physique, script d'import, minimisation des contacts |
| **A1C5** API REST | **4** | API documentée (OpenAPI), pagination, filtres, codes HTTP, tests |

⚠️ Règles éliminatoires : une note ≤ 7/20 sur **une** compétence, ou deux notes entre 7,1 et 11/20, entraîne l'échec, même avec une bonne moyenne. Il faut donc **couvrir les 5 compétences**. Et **chacun** doit pouvoir expliquer tout le flux au jury (§18).

## 4. Répartition des rôles

Le principe : chacun est **propriétaire** d'une moitié, mais **relit et comprend** celle de l'autre. Les deux parts sont équilibrées en coefficients (A1C1, la plus lourde, est partagée).

### 👤 Personne A — « Collecte et transformation »

| Tâche | Livrable | Compétence |
|---|---|---|
| Cartographie de S1 et S2 (schémas, volumes, identifiants, limites) | Section du L4 | A1C1 |
| Requêtes SQL d'exploration et d'extraction sur SQLite (S1) | `sql/` + script d'extraction | A1C2 |
| Chargement automatisé des catalogues XLSX et CSV (S2) | `src/extract/catalogues.py` | A1C1 |
| Lancement de l'environnement Spark, script d'extraction automatisé et 3 requêtes Spark SQL commentées (S5) | `spark/` | A1C1, A1C2 |
| **Règles de nettoyage et normalisation** : prix, dates, pays, modalités, langues, catégories, suppression du HTML | `src/transform/` | A1C3 |
| **Déduplication et consolidation** des partenaires et prestations, avec traçabilité vers les sources | `src/transform/consolidate.py` | A1C3 |
| Rapport des anomalies résiduelles | Section du L4 | A1C3 |

### 👤 Personne B — « Stockage et exposition »

| Tâche | Livrable | Compétence |
|---|---|---|
| Cartographie de S3 et S4 | Section du L4 | A1C1 |
| Client de l'API REST partenaires (pagination, reprises, erreurs explicites) | `src/extract/api_partenaires.py` | A1C1 |
| Scraping de 50 à 100 pages HTML | `src/extract/scraper.py` | A1C1 |
| **MCD et MPD** : partenaire, prestation, contact séparé, table de traçabilité des sources | `docs/modele/` | A1C4 |
| **Analyse RGPD** : champs de contact conservés ou écartés, minimisation, durée de conservation | Section du L4 | A1C4 |
| Script de création de la base et d'import programmé | `src/load/` | A1C4 |
| **API REST** (par exemple FastAPI) : partenaire et prestation par identifiant, prestations d'un partenaire, listes paginées, filtres (catégorie, modalité, zone, langue, statut), traçabilité | `api/` | A1C5 |
| OpenAPI, tests automatisés (cas nominaux et erreurs 404 et 422), recommandations de sécurité (authentification, limitation de débit, journalisation) | `tests/`, L3 | A1C5 |

### 🤝 À faire ensemble

- **Séance 1** : lire le sujet, explorer les 5 sources, se mettre d'accord sur le **schéma cible consolidé** (le « contrat » entre la transformation de A et la base de B) et sur la table des équivalences (FR = France = National…).
- Monter le dépôt Git : arborescence, `requirements.txt`, `.gitignore` (aucun secret), une branche par fonctionnalité et une relecture croisée de chaque merge.
- Contrôles qualité reproductibles (unicité, prestations orphelines, formats, valeurs autorisées) : `src/quality/checks.py`.
- Script unique de bout en bout (`make all` ou `python run_pipeline.py`) et **README** (L1).
- **L4**, le dossier de synthèse, et les **slides**.
- **Deux répétitions** de la soutenance, où chacun présente aussi la partie de l'autre.

## 5. Planning sur 21 heures

| Bloc | Personne A | Personne B | Ensemble |
|---|---|---|---|
| **H0 à H3** | Exploration de S1, S2 et S5 | Exploration de S3 et S4 | Schéma cible, équivalences, dépôt Git |
| **H3 à H8** | Extraction de S1 (SQL) et de S2, lancement de Spark | Client API pour S3, scraper pour S4, brouillon du MCD | Point de synchronisation à H8 |
| **H8 à H13** | Nettoyage, normalisation, déduplication | MPD, création de la base, script d'import | Branchement de la sortie de A sur l'import de B |
| **H13 à H17** | Requêtes Spark SQL, anomalies résiduelles | API REST, OpenAPI, tests | Contrôles qualité |
| **H17 à H19** | README, section « transformations » du L4 | Section « modèle, RGPD et API » du L4 | Test de reconstruction sur un clone vierge du dépôt |
| **H19 à H21** | — | — | Slides, démo de bout en bout, 2 répétitions croisées |

## 6. Déroulé de la soutenance (20 minutes)

1. Contexte et choix de traitement (A, 2 min)
2. Cartographie des sources (A et B, 3 min)
3. Démo de la collecte et de la consolidation (A, 4 min)
4. Modèle de données et RGPD (B, 3 min)
5. Base et requêtes significatives, dont Spark (A, 2 min)
6. API REST en direct dans Swagger (B, 3 min)
7. Contrôles qualité, anomalies résiduelles, limites et suite (B, 3 min)

## 7. Points de vigilance

- **Reproductibilité** : n'importe qui doit pouvoir reconstruire la base depuis zéro avec le README.
- **Ne jamais inventer de valeur** : une valeur absente reste `NULL` (dans la base comme dans l'API).
- **Traçabilité** : chaque enregistrement consolidé garde sa source et son identifiant d'origine.
- **Justifier chaque choix** : SGBD, règles de dédoublonnage, priorité entre sources, données RGPD conservées. Le jury interroge sur le « pourquoi ».
- L'IA générative est autorisée, mais **tout code doit être compris** et explicable (§19).
- Historique Git propre, avec des commits des deux personnes : il sert de preuve de la gestion de projet.
