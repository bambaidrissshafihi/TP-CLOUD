# TP 3 — Application multi-services avec Docker Compose

**Introduction au Cloud Computing — Licence 3 RIST / BDGL — Séance 4**

| Auteur | BAMBA Idriss (travail individuel) |
|---|---|
| Spécialité | RIST |
| Date | 22 novembre 2026 |
| Sujet | TP 3 — Application multi-services avec Docker Compose (API + PostgreSQL + MinIO) |
| Environnement | VM ubuntu-srv (VirtualBox, 3 Go de RAM), Docker et Docker Compose |


## Objectif et architecture

L'application est composée de trois services, chacun dans son conteneur, reliés par un réseau privé créé par Compose : une **API Flask** (port 5000), une base **PostgreSQL 17** (données structurées) et un stockage objet **MinIO** compatible S3 (fichiers). Règle d'or du cours : la base garde la clé du fichier, le stockage objet garde le fichier.

| Service | Image | Rôle | Port publié |
|---|---|---|---|
| api | construite depuis ./api | Reçoit les requêtes, écrit en base et dans le stockage | 5000 |
| db | postgres:17 | Données structurées (table fichiers) | aucun |
| minio | cgr.dev/chainguard/minio | Stockage objet S3 (bucket fichiers) | 9001 (console) |


## Partie 0 — Préparer la VM

La VM a été éteinte pour passer à 3 Go de RAM, puis les redirections de ports de l'API et de la console MinIO ont été ajoutées (PowerShell sur l'hôte). Les conteneurs du TP 2 ont ensuite été supprimés et les images récupérées dans la VM.

```bash
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
ssh -p 2222 etudiant@127.0.0.1
```

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

Le premier pull de l'image MinIO a échoué (**connection refused** vers cgr.dev, problème réseau passager) ; il a réussi au second essai.

![Partie 0 — pull de postgres:17 réussi, pull de cgr.dev/chainguard/minio refusé (connection refused).](images/p0_pull_echec.jpg)

*Partie 0 — pull de postgres:17 réussi, pull de cgr.dev/chainguard/minio refusé (connection refused).*

![Partie 0 — second essai : l'image MinIO de Chainguard est téléchargée.](images/p0_pull_ok.jpg)

*Partie 0 — second essai : l'image MinIO de Chainguard est téléchargée.*

![Partie 0 — règles de redirection VirtualBox : api (5000), minio (9001), ssh (2222), web (8080).](images/p0_nat.jpg)

*Partie 0 — règles de redirection VirtualBox : api (5000), minio (9001), ssh (2222), web (8080).*


## Partie 1 — Décrire et lancer l'application


### 1.1 Fichier Compose

Les fichiers du TP (docker-compose.yml et dossier api/ en version 2.0) ont été copiés de Windows vers la VM avec scp, puis le nom a été renseigné dans la variable BINOME (valeur **BAMBA**). Le fichier a été validé avec `docker compose config -q` (aucun message).

```bash
scp -P 2222 -r tp3\docker-compose.yml tp3\api etudiant@127.0.0.1:~/tp3/   # depuis Windows
sed -i 's/VOS-NOMS/BAMBA/' docker-compose.yml
docker compose config -q
```


### 1.2 Lancement et observation

Le premier `docker compose up -d --build` a échoué à cause de la connexion de la VM (voir « Difficultés rencontrées »). Après correction, le build a réussi : réseau `tp3_default`, volumes `tp3_db-data` et `tp3_minio-data`, conteneurs `tp3-minio-1`, `tp3-db-1` (Healthy) et `tp3-api-1`.

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
docker compose logs api | head -n 5
curl -s http://localhost:5000          # {"binome":"BAMBA","message":"API fil rouge","version":"2.0"}
curl -s http://localhost:5000/sante    # {"base":"ok","stockage":"ok"}
```

![Partie 1 — build réussi : réseau, volumes et trois conteneurs créés (db « Healthy »).](images/p1_build_ok.jpg)

*Partie 1 — build réussi : réseau, volumes et trois conteneurs créés (db « Healthy »).*

![Partie 1 — docker compose ps, journaux, et réponses de l'API (« / » et « /sante »).](images/p1_ps.jpg)

*Partie 1 — docker compose ps, journaux, et réponses de l'API (« / » et « /sante »).*


### 1.3 Réseau et noms de services

```bash
docker network ls | grep tp3
docker network inspect tp3_default \
  --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
docker compose exec db psql -U app -d app -c "SELECT version();"
```

![Partie 1 — réseau tp3_default, résolution des noms, nc sur 5432 refusé, version de PostgreSQL.](images/p1_reseau.jpg)

*Partie 1 — réseau tp3_default, résolution des noms, nc sur 5432 refusé, version de PostgreSQL.*

La console MinIO (http://127.0.0.1:9001, identifiant tp3admin) s'affiche en navigation privée ; le bucket **fichiers** a été créé automatiquement par l'API au démarrage.

![Partie 1 — console MinIO en navigation privée : bucket « fichiers » créé par l'API, encore vide.](images/p1_console.jpg)

*Partie 1 — console MinIO en navigation privée : bucket « fichiers » créé par l'API, encore vide.*


### Réponses aux questions de la partie 1

**Q. Quels sont les noms des trois conteneurs ? D'où vient le préfixe tp3 ?**

Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le préfixe `tp3` est le **nom du projet Compose**, qui reprend par défaut le nom du dossier (~/tp3). Le suffixe `-1` est le numéro de réplique du service. Le même préfixe se retrouve dans le réseau `tp3_default` et dans les volumes `tp3_db-data` et `tp3_minio-data`.

**Q. Quelles adresses IP sur le réseau tp3_default ? À quelle adresse db se résout-il depuis l'API ?**

Sur le réseau 172.18.0.0/16 : `tp3-minio-1` = 172.18.0.2, `tp3-db-1` = 172.18.0.3, `tp3-api-1` = 172.18.0.4. Depuis l'API, `db` se résout en **172.18.0.3** et `minio` en 172.18.0.2. Le DNS interne de Docker associe le nom du service à son IP, c'est pourquoi `DATABASE_URL` contient `@db:5432` et non une adresse.

**Q. Le port 5432 est-il joignable depuis la VM ? Pourquoi ? Est-ce un bon choix de sécurité ?**

Non : `nc -zv localhost 5432` répond « Connection refused ». Le service db n'a pas de ligne `ports:`, donc le port n'est pas publié sur la VM (docker compose ps affiche seulement 5432/tcp). La base n'est joignable que depuis le réseau privé de Compose, par exemple par l'API. C'est un bon choix de sécurité : une base exposée serait attaquable de l'extérieur. C'est le même principe qu'un **sous-réseau privé dans un VPC** : la base reste dans le privé, seuls l'API (5000) et la console MinIO (9001) sont exposés.

**Q. À quoi servent le healthcheck de db et la condition service_healthy ?**

Le healthcheck exécute `pg_isready` toutes les 5 s pour vérifier que PostgreSQL accepte réellement des connexions. `condition: service_healthy` fait attendre cet état à Compose avant de démarrer l'API. Sans eux, l'API démarrerait dès que le conteneur db est lancé, alors que PostgreSQL met quelques secondes à s'initialiser : la connexion échouerait (connection refused) et l'API pourrait s'arrêter.


## Partie 2 — Vérifier la persistance

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

![Partie 2 — table test, down, volumes conservés, up, lecture de la table, emplacement du volume.](images/p2_a.jpg)

*Partie 2 — table test, down, volumes conservés, up, lecture de la table, emplacement du volume.*

![Partie 2 — occupation des volumes, down -v, up, la table test n'existe plus.](images/p2_b.jpg)

*Partie 2 — occupation des volumes, down -v, up, la table test n'existe plus.*


### Réponses aux questions de la partie 2

**Q. Tableau down / down -v**

Voir le tableau ci-dessous, établi d'après les sorties.

|  | docker compose down | docker compose down -v |
|---|---|---|
| Conteneurs | Supprimés (Removed) | Supprimés |
| Réseau tp3_default | Supprimé | Supprimé |
| Volumes | Conservés : tp3_db-data et tp3_minio-data listés | Supprimés (Volume … Removed) |
| Ligne « bonjour TP3 » | Toujours présente après up -d | Perdue : relation "test" does not exist |

**Q. Où se trouvent physiquement les données de PostgreSQL ? Équivalent cloud d'un volume attaché à un serveur ?**

Sur le disque de la VM, dans `/var/lib/docker/volumes/tp3_db-data/_data` (47 Mo d'après `du`, 48,49 Mo d'après `docker system df`). Le conteneur ne fait que monter ce dossier dans `/var/lib/postgresql/data`, ce qui explique que les données survivent à sa suppression. L'équivalent cloud est le **stockage bloc** : AWS EBS ou Azure Managed Disks.

**Q. Pourquoi ne jamais lancer down -v en production sans sauvegarde ?**

Parce que `down -v` supprime définitivement les volumes, donc la base et les fichiers : la table test a disparu et rien ne permet de la récupérer. En production ces données sont celles des utilisateurs ; il faut une sauvegarde avant toute opération destructrice.


## Partie 3 — Brancher l'API sur la base et le stockage

L'API version 2.0 garde le **fichier** dans le bucket MinIO et sa **description** (nom, clé, taille, date) dans PostgreSQL. Elle crée la table `fichiers` et le bucket au démarrage (fonction `initialiser`, avec nouvelles tentatives). Le code est dans `api/app.py`.

| Méthode et route | Rôle |
|---|---|
| GET / | Informations sur l'API (version 2.0) |
| GET /sante | Vérifie la base et le stockage |
| POST /fichiers | Reçoit un fichier (champ fichier), l'écrit dans le bucket, enregistre sa clé en base |
| GET /fichiers | Liste les fichiers déposés, depuis la base |
| GET /fichiers/<id> | Renvoie le contenu du fichier, lu dans le bucket |

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers     # erreur volontaire
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

![Partie 3 — dépôt de deux fichiers, liste, lecture, erreur volontaire, contenu de la table fichiers.](images/p3_curl.jpg)

*Partie 3 — dépôt de deux fichiers, liste, lecture, erreur volontaire, contenu de la table fichiers.*

Le dépôt de la photo depuis Windows a d'abord échoué (`curl: (26)`) car le fichier était stocké dans OneDrive sans être téléchargé sur le disque. Il a été copié localement avant l'envoi :

```bash
Copy-Item "C:\Users\Bamba\OneDrive\Pictures\Saved Pictures\<image>.jpg" "C:\Users\Bamba\photo.jpg"
curl.exe -F "fichier=@C:\Users\Bamba\photo.jpg" http://127.0.0.1:5000/fichiers
```

![Partie 3 — dépôt de la photo depuis Windows (échecs d'abord, puis réussite après copie locale).](images/p3_photo_ps.jpg)

*Partie 3 — dépôt de la photo depuis Windows (échecs d'abord, puis réussite après copie locale).*

![Partie 3 — http://127.0.0.1:5000/fichiers/3 : la photo est servie par l'API depuis le bucket.](images/p3_photo_nav.jpg)

*Partie 3 — http://127.0.0.1:5000/fichiers/3 : la photo est servie par l'API depuis le bucket.*

![Partie 3 — console MinIO : le bucket « fichiers » contient les 3 objets (130,8 Kio).](images/p3_minio.jpg)

*Partie 3 — console MinIO : le bucket « fichiers » contient les 3 objets (130,8 Kio).*

![Partie 3 — table fichiers : 3 lignes, dont photo.jpg (133 922 octets).](images/p3_select.jpg)

*Partie 3 — table fichiers : 3 lignes, dont photo.jpg (133 922 octets).*

| id | nom | clé (en base et dans le bucket) | taille (octets) |
|---|---|---|---|
| 1 | releve.txt | b7feccdb8a55487a9c79f2112c1265d6-releve.txt | 24 |
| 2 | hostname | b64d4fe74b5e48b6bb8ba8d8f4ecc241-hostname | 11 |
| 3 | photo.jpg | 98c1bdeeb6854e91a468cd50756c2dc9-photo.jpg | 133 922 |


### Réponses aux questions de la partie 3

**Q. Pourquoi l'API ajoute-t-elle un uuid4 devant le nom du fichier ?**

La clé d'un objet doit être unique dans le bucket. Si deux étudiants déposaient chacun un fichier `photo.jpg`, le second dépôt **remplacerait** le premier, car on remplace un objet, on ne le modifie pas. La première photo serait perdue et les deux lignes de la base pointeraient vers la même image. L'uuid garantit une clé unique même pour des noms identiques.

**Q. Que trouve-t-on dans PostgreSQL et dans MinIO pour un même fichier ? Pourquoi ne pas stocker le fichier dans la base ?**

PostgreSQL contient la **description** (id, nom, clé, taille, date) ; MinIO contient le **contenu** du fichier, rangé sous cette clé. Stocker les fichiers dans la base la ferait grossir, ralentirait les requêtes et les sauvegardes, et coûterait plus cher. Le stockage objet est conçu pour les gros fichiers : durable, peu coûteux et accessible par HTTP.

**Q. Quelles lignes changer pour utiliser Amazon S3 au lieu de MinIO ? Et dans le Compose ?**

Dans le code, seul le client change : `boto3.client("s3", endpoint_url=..., ...)` doit viser AWS (on retire `endpoint_url` ou on le remplace par l'adresse S3) et `region_name="us-east-1"` doit correspondre à la région du bucket. Les appels `put_object` et `get_object` restent identiques. Dans le Compose, on supprime le service minio et son volume, on met `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` et `S3_BUCKET` aux valeurs AWS (en pratique un rôle IAM plutôt que des clés).

**Q. Pourquoi l'API attend-elle la base et le stockage au démarrage, même avec depends_on ?**

`depends_on` ne garantit que le démarrage des conteneurs, pas la disponibilité des services (pour MinIO la condition est seulement `service_started`). La fonction `initialiser()` réessaie jusqu'à 30 fois, toutes les 2 s, ce qui rend l'API robuste face aux démarrages lents et aux pannes partielles, un des défauts classiques des architectures en microservices.


## Partie 4 — Sortir les secrets et nettoyer

Les mots de passe ont été déplacés dans un fichier `.env` (droits 600, exclu de Git), lu automatiquement par Compose. Dans docker-compose.yml, `app_mdp` est devenu `${POSTGRES_PASSWORD}` et `tp3-secret-123` est devenu `${MINIO_ROOT_PASSWORD}`, à deux endroits chacun.

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore
sed -i 's/app_mdp/${POSTGRES_PASSWORD}/g; s/tp3-secret-123/${MINIO_ROOT_PASSWORD}/g' docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
docker compose down
docker volume ls | grep tp3
```

![Partie 4 — .env (droits 600), Compose avec ${...}, config, /sante, down avec volumes conservés.](images/p4.jpg)

*Partie 4 — .env (droits 600), Compose avec ${...}, config, /sante, down avec volumes conservés.*

Les valeurs de `.env` sont les mêmes qu'avant : PostgreSQL ne lit POSTGRES_PASSWORD qu'à la création du volume. L'application a été arrêtée avec `down` (sans -v) : les volumes `tp3_db-data` et `tp3_minio-data` sont conservés pour la séance 6.


### Réponses aux questions de la partie 4

**Q. Que montre docker compose config à la place de ${POSTGRES_PASSWORD} ? Le secret a-t-il disparu de la machine ?**

Il affiche les **valeurs réelles** (app_mdp, tp3-secret-123) : Compose lit `.env` et substitue les variables. Le secret n'a donc pas disparu de la machine, il a seulement quitté le fichier versionné. Il reste dans `.env` (protégé par chmod 600) et dans l'environnement des conteneurs. Le gain est qu'il ne partira pas sur GitHub, puisque `.env` est dans `.gitignore`.

**Q. Deux solutions plus sûres qu'un fichier .env pour gérer des secrets dans le cloud**

1) Un **coffre à secrets managé** (AWS Secrets Manager, Azure Key Vault) : secrets chiffrés, accès journalisés, renouvellement possible. 2) Une **identité attribuée au service** (rôle IAM AWS, identité managée Azure) : l'application accède à S3 ou à la base sans stocker de clé du tout.


## Difficultés rencontrées

| Symptôme | Cause probable | Solution appliquée |
|---|---|---|
| pull de cgr.dev/chainguard/minio : connection refused | Réseau instable, registre injoignable à cet instant | Nouvel essai : l'image est téléchargée |
| Build : lookup auth.docker.io on 127.0.0.53:53 … connection refused | Résolveur DNS de la VM (systemd-resolved) bloqué | sudo systemctl restart systemd-resolved ; getent hosts auth.docker.io |
| Build : i/o timeout vers auth.docker.io | Connexion Internet de la VM intermittente | docker pull python:3.12-slim en boucle (5 essais), puis nouveau build |
| Console MinIO : page qui charge sans réponse | Navigateur ordinaire (extension ou cache) ; curl renvoyait HTTP 200 | Fenêtre de navigation privée |
| curl: (26) Failed to open/read local data | Image dans OneDrive, non téléchargée sur le disque | Copy-Item vers C:\Users\Bamba\photo.jpg |
| BINOME resté à « VOS-NOMS » | sed lancé avec le texte d'exemple | sed -i 's/VOS-NOMS/BAMBA/' docker-compose.yml |

![Partie 1 — échec du build : le résolveur DNS 127.0.0.53 refuse les connexions.](images/p1_dns.jpg)

*Partie 1 — échec du build : le résolveur DNS 127.0.0.53 refuse les connexions.*

![Partie 1 — après redémarrage de systemd-resolved, auth.docker.io se résout.](images/p1_dns_ok.jpg)

*Partie 1 — après redémarrage de systemd-resolved, auth.docker.io se résout.*

![Partie 1 — nouvel échec : i/o timeout vers auth.docker.io (connexion instable).](images/p1_timeout.jpg)

*Partie 1 — nouvel échec : i/o timeout vers auth.docker.io (connexion instable).*

![Partie 1 — diagnostic de la console MinIO : l'API et le port 9001 répondent depuis Windows.](images/p1_curl_console.jpg)

*Partie 1 — diagnostic de la console MinIO : l'API et le port 9001 répondent depuis Windows.*


## Contenu du dépôt Git

Fichiers déposés : `TP3.md` (ce compte rendu) et son export PDF, `docker-compose.yml`, `.gitignore` et le dossier `api/` (app.py, Dockerfile, requirements.txt, .dockerignore). Le fichier `.env` n'est **pas** versionné.

![Dépôt — récupération de docker-compose.yml, .gitignore et api/ sur Windows (sans .env).](images/depot.jpg)

*Dépôt — récupération de docker-compose.yml, .gitignore et api/ sur Windows (sans .env).*


## Conclusion

Le TP a permis d'assembler trois services (API, base de données, stockage objet) avec un seul fichier Compose, de comprendre le réseau privé et la résolution par nom, de prouver la persistance grâce aux volumes, et de séparer les données (base) des fichiers (stockage objet S3). Ces mêmes principes se retrouvent dans le cloud public : sous-réseau privé pour la base (séance 6), base managée et Amazon S3 à la place de MinIO (séance 7), coffre à secrets (séance 8).
