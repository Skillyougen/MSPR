# Cartographie des sources MATCH DATA (première exploration)

> Établie à partir du dossier « Ressources apprenants » (archive OneDrive du 26/11/2026). Les chiffres viennent d'un premier profilage et sont à vérifier par les scripts du projet.

## Vue d'ensemble

| Source | Fichiers | Format | Volume | Identifiant | Responsable |
|---|---|---|---|---|---|
| S1 Référentiel partenaires | `match_s1_referentiel_partenaires.sqlite` | SQLite, tables `legacy_partners` et `legacy_contacts` | 500 partenaires, 500 contacts | `LEG-0001`… (identifiant hérité) | A |
| S2 Catalogues prestations | `..._2024.xlsx`, `..._2025.csv`, `match_s2_ajouts_prestations_2026.csv` | XLSX, CSV avec `;`, CSV avec `,` | environ 600, 900 et 650 lignes | `24-xxxxx`, `S25-xxxxx`, `NEW26-xxxxx` | A |
| S3 Portail partenaires | `serve_portail_rest.py` (port 8092), `.json` et `.ndjson` (traces) | API REST paginée (JSON) | 1 400 événements, 508 partenaires | `HAC-Pxxxx` (partenaire), `PORT-xxxxx` (prestation), `EVT-xxxxxx` | B |
| S4 Pages publiques | `serve_pages_http.py` (port 8082), zip de 360 pages | HTML | 360 pages, 50 à 100 à scraper | `partner_0001.html`… (**ce numéro ne correspond pas au partenaire**) | B |
| S5 Historique sollicitations | `spark_bigdata/` (Docker Compose, Spark 3.5.1), 12 fichiers `csv.gz`, échantillon de 10 000 lignes | Spark SQL, vue `candidate_interactions` | 180 000 interactions | `need_id`, `candidate_offering_ref`, `candidate_partner_ref` | A |

## 🔑 Découverte clé : la clé de rapprochement des partenaires

Les sources n'utilisent pas le même identifiant de partenaire :

| Source | Comment le partenaire est identifié |
|---|---|
| S1 | `LEG-0001`, mais `site_web` = `https://partner-0090.example.test` et `nom_commercial` = `Altis Care Lille 090` |
| S2 2024 | **Nom seulement** (colonne `partenaire` = `Senso Solutions Marseille 305`) |
| S2 2025 et 2026 | `HAC-P0008` (colonnes `partner_ref` et `partner`) |
| S3 | `partner.id` = `HAC-P0304` et `partner.name` = `Pulse Studio Perpignan 304` |
| S4 | `<h1>Altis Care Lille 450</h1>` dans le fichier `partner_0001.html` |

➡️ **Le numéro inclus dans le nom (ou dans l'URL du site web) est le pivot**. `Altis Care Lille 090`, `partner-0090` et `HAC-P0090` désignent le même partenaire. Proposition : identifiant consolidé = `HAC-Pxxxx`. On garde `LEG-xxxx`, le nom de fichier S4, etc. comme identifiants d'origine dans la table de traçabilité.

## S1, base SQLite

- `legacy_partners` : `legacy_partner_id, raison_sociale, nom_commercial, statut, ville, region, pays, domaines, site_web, date_creation, date_maj`
- `legacy_contacts` : `legacy_partner_id, nom_contact, email_contact, telephone_contact, fonction` (1 contact par ligne de partenaire)
- **Doublons** : 500 lignes pour **470 numéros de partenaire distincts**, donc 30 doublons (contacts potentiellement différents).
- **Statut hétérogène** : `ACTIF` (379), `INACTIF` (48), `PROSPECT` (40), `actif` (14), `A` (12), `ARCHIVE` (3), `I` (3), `actif ` (1, avec espace) → à normaliser en ACTIF, INACTIF, PROSPECT, ARCHIVE.
- **Pays** : `France` et `FR`.
- **Dates en plusieurs formats** : `11/19/2023` (mois/jour), `2022-09-05`, `04-05-25`, et des valeurs `NULL`.
- **Domaines** multivalués, séparés par ` | `.
- **RGPD** : nom, email, téléphone et fonction sont des données personnelles (fictives) → à minimiser, dans une table séparée et non exposées par l'API.

## S2, catalogues de prestations (3 schémas différents)

| 2024 (XLSX) | 2025 (CSV `;`) | 2026 (CSV `,`) |
|---|---|---|
| id_prestation | service_code | ref |
| partenaire (**nom**) | partner_ref (HAC-P) | partner (HAC-P) |
| intitule | service_name | offer |
| categorie | domain | theme |
| modalite | delivery | format |
| zone | territory | coverage |
| langues | language_codes | languages |
| capacite (`15-40`) | min_group / max_group | group_size (`1/50`, `20..120`) |
| tarif (`0.7k€ - 2.3k€`) | price_min / price_max (`450,00`) / currency | commercial_terms (`à partir de 450€`, `1.2k€ - 3.4k€`) |
| disponibilite (`OUI `, `non`, `sur demande`) | active (`yes`, `FALSE`) / lead_time | available_from |
| description | description_text | notes |
| maj | updated_at | — |

Problèmes : BOM UTF-8 dans le CSV 2025, prix en texte libre (`k€`, virgules, « à partir de »), langues dans des formats différents (`["es","fr"]`, `ES / Français`, `en,fr,nl`, `FR`), dates JJ/MM, MM/JJ et JJ-MM-AA mélangées, catégories proches (`Workshops` ≈ `Atelier collectif` ≈ `Ateliers collectifs`).

## S3, portail REST (port 8092)

- Routes : `GET /health`, `GET /api/v1/events?offset=&limit=&event_type=` (**pagination obligatoire, `limit` ≤ 200**), `GET /api/v1/services/{id}`, `GET /api/v1/partners/{id}/services`.
- Événements : `service.created` (449), `service.published` (471), `service.updated` (480) → il faut garder **le dernier état** de chaque `service.id` (trier par `received_at`).
- Objet `service` : `id, label, theme, summary, delivery{mode, territories[]}, languages[], capacity{min,max}, commercial{min_price, max_price, currency, unit}, availability{status}`. Des champs sont parfois absents (par exemple `delivery.mode` est absent 140 fois).
- 508 identifiants de partenaire, soit plus que les 470 de S1 : il y a des partenaires inconnus de S1, à signaler ou à créer selon une règle à décider.

## S4, pages HTML (port 8082)

- URL : `http://127.0.0.1:8082/partners/partner_0001.html` jusqu'à `partner_0360.html`.
- Structure stable : `<h1>` nom, section « À propos » (domaines), `<ul>` des prestations (`<strong>intitulé</strong> — thème — modalité`), `p.coverage` (zone), section « Langues », `footer` (date de mise à jour).
- Le partenaire se retrouve grâce au numéro dans le `<h1>`, pas grâce au nom du fichier.

## S5, Spark (hors base consolidée)

- Colonnes : `need_id, event_date, client_segment, theme_raw, brief_text, mode_required, region_required, language_required, group_size, budget_max_eur, lead_time_days, candidate_offering_ref, candidate_partner_ref, selected_flag, decision, reason_code, response_time_hours, channel, satisfaction_post_mission`.
- Démarrage : `docker compose up -d spark-master spark-worker spark-client`, puis `spark-sql -i /opt/spark/sql/00_register_source.sql -f <nos_requetes>.sql`.
- Requêtes suggérées : évolution du nombre de **besoins distincts** dans le temps, thèmes les plus sollicités, modalités les plus demandées, délai de réponse moyen par segment, taux de sélection par modalité. Bien distinguer **besoins** (`COUNT(DISTINCT need_id)`) et **interactions** (`COUNT(*)`).
- Le traitement doit se faire dans Spark : pandas sur l'échantillon ne suffit pas.

## Valeurs à harmoniser (table des équivalences de départ)

| Valeur cible | Variantes observées |
|---|---|
| `DISTANCIEL` | DIST, distanciel, à distance, remote, visio, online |
| `PRESENTIEL` | PRES, Presentiel, présentiel, sur site, on-site, onsite |
| `HYBRIDE` | HYB, hybrid, hybride, mixte |
| `FRANCE` (zone nationale) | France, FR, National, France entière, France métropolitaine |
| `fr`, `en`, `es`, `de`, `nl` | FR, Français, fr-FR, FR / EN, `["fr"]`… |
