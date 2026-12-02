# Déploiement GitHub vers cPanel par SSH

Le workflow `.github/workflows/deploy-ssh.yml` remplace le déploiement FTP.
Chaque push sur `main` ou `dev` déclenche un déploiement. Dans GitHub,
créer les environnements **main** et **dev** sous **Settings > Environments**,
avec des dossiers et des bases distincts pour la production et le développement.

Avant chaque déploiement, y compris une simulation, le job `test` installe les
dépendances avec Python 3.12 et démarre une base MySQL 8.0 isolée dans GitHub
Actions. Il vérifie Django et l'absence de migrations manquantes, applique les
migrations sur cette base CI, génère les fichiers statiques et exécute toute la
suite avec `python manage.py test --noinput --verbosity 2`. Si une étape échoue,
le job de déploiement SSH est bloqué. Aucun secret de production n'est utilisé
pour ces tests.

Le job vérifie également la syntaxe de tous les fichiers Python livrés avec
`compileall`, puis analyse le code avec Ruff (règles `E9,F63,F7,F82`) pour
détecter notamment les noms non définis, les erreurs de portée et certaines
comparaisons incorrectes. `pip check` vérifie la cohérence des dépendances
installées. Ces contrôles bloquent aussi le déploiement en cas d'erreur ; ils
complètent les tests sans garantir l'absence de tout bug.

## Configuration par environnement

Ajouter ces secrets dans chaque environnement :

| Secret | Valeur |
|---|---|
| `SSH_HOST` | Nom du serveur SSH, sans préfixe ni port |
| `SSH_USER` | Utilisateur SSH cPanel |
| `SSH_PRIVATE_KEY` | Clé privée complète, dont la clé publique est autorisée dans cPanel |
| `SSH_PASSPHRASE` | Phrase secrète de la clé, facultative |
| `SSH_SERVER_DIR` | Chemin absolu terminé par `/`, par exemple `/home/severinz/cleango.severinzran.ci/` |
| `SSH_PYTHON` | Python du virtualenv cPanel, par exemple `/home/severinz/virtualenv/cleango.severinzran.ci/3.12/bin/python` |

Ajouter aussi ces variables :

| Variable | Valeur |
|---|---|
| `SSH_PORT` | Port SSH fourni par l'hébergeur ; défaut : `5022` |
| `SITE_URL` | URL publique HTTPS, par exemple `https://cleango.severinzran.ci` |

La clé du serveur est acceptée automatiquement à la première connexion avec
`StrictHostKeyChecking accept-new`, puis conservée pendant le job. Chaque
exécution utilise un nouveau fichier temporaire : l'identité du serveur n'est
pas vérifiée à l'avance ni mémorisée entre les exécutions. Aucun secret de clé
serveur n'est nécessaire.

## Préparer le serveur

Créer l'application Python dans cPanel comme décrit dans `CPANEL_DEPLOYMENT.md`.
Le dossier cible et le virtualenv doivent déjà exister. SSH et `rsync` doivent
être disponibles sur le serveur. Configurer les variables Django et MySQL dans
un fichier `.env` dans le dossier cible : les commandes SSH ne récupèrent pas
nécessairement les variables définies uniquement dans l'interface Passenger.

Le workflow transfère le code, installe les dépendances dans le virtualenv,
exécute `check`, `migrate --noinput`, `collectstatic --noinput`, puis actualise
`tmp/restart.txt` pour redémarrer Passenger. Il vérifie ensuite la réponse HTTP
du site ; cette vérification ne prouve pas à elle seule quel commit est servi.

Les fichiers `.env`, médias, bases SQLite, logs, `.htaccess` et virtualenv
existants sont conservés. Aucun fichier distant n'est supprimé par rsync.
Les migrations modifient la base : prévoir une sauvegarde avant un déploiement.

## Premier lancement

Dans **Actions > Déploiement SSH > Run workflow**, choisir la branche et laisser
`dry_run` activé pour vérifier la connexion et simuler le transfert. Cette
simulation ne valide pas les migrations ni l'installation des dépendances.
Relancer en décochant `dry_run` pour déployer réellement. Les push sur `main`
et `dev` exécutent directement le déploiement réel.
