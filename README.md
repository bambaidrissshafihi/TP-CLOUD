# TP-CLOUD — Introduction au Cloud Computing

Dépôt de mes travaux pratiques du cours d'**Introduction au Cloud Computing** (Licence 3 RIST).

**Auteur :** BAMBA Idriss — travail individuel

---

## TP 3 — Application multi-services avec Docker Compose

Une application composée de trois services, chacun dans son conteneur, décrite par un seul fichier `docker-compose.yml` :

| Service | Image | Rôle | Port publié |
|---|---|---|---|
| `api` | construite depuis `TP3/api` | API Flask : reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| `db` | `postgres:17` | Données structurées (table `fichiers`) | aucun |
| `minio` | `cgr.dev/chainguard/minio` | Stockage objet compatible S3 (bucket `fichiers`) | 9001 (console) |

**Règle d'or :** la base garde la clé du fichier, le stockage objet garde le fichier.

### Livrables

- **Compte rendu :** [`TP4/TP3.pdf`](TP4/TP3.pdf) (version Markdown : [`TP4/TP3.md`](TP4/TP3.md))
- **Vidéo de démonstration (15 min max) :** [LIEN-YOUTUBE](LIEN-YOUTUBE)
- **Code :** [`TP3/docker-compose.yml`](TP3/docker-compose.yml) et [`TP3/api/`](TP3/api)

### Ce que démontre le TP

- Lancement de toute l'application avec une seule commande (`docker compose up -d`).
- Réseau privé créé par Compose : les services se trouvent par leur nom (`db`, `minio`), et la base n'est pas publiée.
- Persistance des données grâce aux volumes : différence entre `docker compose down` et `docker compose down -v`.
- Stockage objet : le fichier est envoyé dans MinIO (API S3), sa clé est enregistrée dans PostgreSQL.
- Gestion des secrets : mots de passe sortis du Compose et placés dans un fichier `.env` non versionné.

### Lancer l'application

**Prérequis :** Docker et Docker Compose.

1. Aller dans le dossier du TP :
   ```bash
   cd TP3
   ```
2. Créer un fichier `.env` à côté de `docker-compose.yml` (il n'est pas versionné, c'est volontaire). Valeurs d'exemple pour le TP, à changer pour tout autre usage :
   ```
   POSTGRES_PASSWORD=app_mdp
   MINIO_ROOT_PASSWORD=tp3-secret-123
   ```
3. Démarrer :
   ```bash
   docker compose up -d --build
   docker compose ps
   ```
   Attendre environ 30 secondes que la base soit `healthy`.
4. Vérifier :
   ```bash
   curl -s http://localhost:5000          # informations sur l'API
   curl -s http://localhost:5000/sante    # {"base":"ok","stockage":"ok"}
   ```
5. Arrêter, en gardant les données :
   ```bash
   docker compose down
   ```

> ⚠️ `docker compose down -v` supprime aussi les volumes, donc la base et les fichiers.

### Routes de l'API

| Méthode et route | Rôle |
|---|---|
| `GET /` | Informations sur l'API (version 2.0) |
| `GET /sante` | Vérifie la base et le stockage |
| `POST /fichiers` | Reçoit un fichier (champ `fichier`), l'écrit dans le bucket, enregistre sa clé en base |
| `GET /fichiers` | Liste les fichiers déposés |
| `GET /fichiers/<id>` | Renvoie le contenu du fichier, lu dans le bucket |

Exemple :

```bash
curl -F "fichier=@photo.jpg" http://localhost:5000/fichiers
```

La console MinIO est accessible sur http://localhost:9001 (identifiant `tp3admin`, mot de passe : valeur de `MINIO_ROOT_PASSWORD`).

### Structure

```
TP3/
├── docker-compose.yml   # les trois services, le réseau, les volumes
├── api/                 # code de l'API (app.py, Dockerfile, requirements.txt)
├── TP3.pdf              # compte rendu
├── TP3.md               # compte rendu (Markdown)
└── images/              # captures d'écran du compte rendu
.gitignore               # exclut le fichier .env
```

---

## Autres travaux

Les comptes rendus des TP 1 et 2 se trouvent à la racine du dépôt : `TP1.pdf` et `TP2.pdf`.

## Remarque

Le fichier `.env` n'est **pas** versionné : il est listé dans `.gitignore` pour ne pas publier de mots de passe.
