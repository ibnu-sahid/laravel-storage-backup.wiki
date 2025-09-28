## Sauvegarde simple

```bash
php artisan storage:backup
```

## Sauvegarder des dossiers spécifiques

```bash
php artisan storage:backup --folders=public --folders=app
```

## Spécifier le type de stockage

```bash
php artisan storage:backup --storage=s3
```

## Planifier une sauvegarde

```bash
php artisan storage:backup:schedule --frequency=daily --time=00:00
```

## Nettoyer les anciennes sauvegardes

```bash
php artisan storage:backup:clean --keep-last=10
```

## Suggestions de dossiers à sauvegarder

```bash
php artisan storage:backup --suggest
```