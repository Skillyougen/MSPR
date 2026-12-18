# Devoir NoSQL : dénormalisation et manipulation avec MongoDB

Rendu : `devoir_nosql_mongodb.ipynb` (les images sont intégrées au notebook).

| Fichier | Contenu |
|---|---|
| `devoir_nosql_mongodb.ipynb` | Le notebook exécuté : schéma, classes, insertion, CRUD, `$push`, `$inc` |
| `schema_denormalise.mmd` | Source Mermaid du schéma dénormalisé |
| `schema_denormalise.png` | Rendu du schéma |
| `capture_mongodb.png` | Capture `mongosh` des données après `insert_many` |

## Relancer

```bash
pip install pymongo jupyter
```

Démarrer un MongoDB local (par exemple `docker run -d -p 27017:27017 mongo:8`), puis :

```bash
jupyter nbconvert --to notebook --execute --inplace devoir_nosql_mongodb.ipynb
```

Une autre adresse se passe avec la variable `MONGO_URI`. Le notebook supprime et recrée
la base `jeu_multijoueur` à chaque exécution.
