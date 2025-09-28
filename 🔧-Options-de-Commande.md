## Commande `storage:backup`

| Option        | Description                                            |
| ------------- | ------------------------------------------------------ |
| `--folders`   | Liste des dossiers à sauvegarder                       |
| `--storage`   | Type de stockage à utiliser (local, s3, ftp, sftp, gcs, azure) |
| `--schedule`  | Activer la planification                               |
| `--frequency` | Fréquence de sauvegarde (hourly, daily, weekly, monthly) |
| `--time`      | Heure d'exécution                                      |
| `--day`       | Jour pour les sauvegardes hebdo/mensuelles             |
| `--keep-last` | Nombre de sauvegardes à conserver                      |
| `--keep-days` | Nombre de jours de conservation                        |
| `--keep-size` | Taille maximale des sauvegardes à conserver            |
| `--suggest`   | Afficher des suggestions de dossiers                   |

## Commande `storage:backup:schedule`

Voir [Planification et Nettoyage](./Planification-et-Nettoyage).

## Commande `storage:backup:clean`

| Option        | Description                                            |
| ------------- | ------------------------------------------------------ |
| `--keep-last` | Nombre de sauvegardes à conserver                      |
| `--keep-days` | Nombre de jours de conservation                        |
| `--keep-size` | Taille maximale des sauvegardes à conserver            |
| `--storage`   | Type de stockage à utiliser                            |