## Planification

Exemple :

```bash
php artisan storage:backup:schedule --frequency=daily --time=00:00
```

**Options disponibles :**

- `--folders` : Dossiers à sauvegarder
- `--storage` : Type de stockage
- `--frequency` : Fréquence (hourly, daily, weekly, monthly)
- `--time` : Heure d'exécution
- `--day` : Jour pour weekly/monthly
- `--keep-last`, `--keep-days`, `--keep-size`

## Nettoyage

Exemple :

```bash
php artisan storage:backup:clean --keep-last=10
```

**Options disponibles :**

- `--keep-last`
- `--keep-days`
- `--keep-size`
- `--storage`