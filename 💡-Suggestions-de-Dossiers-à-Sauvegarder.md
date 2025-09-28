Utilisez la commande :

```bash
php artisan storage:backup --suggest
```

Le système propose automatiquement des dossiers à sauvegarder selon :

- **Récence** : fichiers modifiés récemment
- **Taille** : dossiers volumineux
- **Types** : images, documents, médias, configs
- **Critiques** : logs, cache, uploads, framework
- **Motifs** : noms de dossiers courants (uploads, media, documents)
- **Permissions** : dossiers système ou modifiables
- **Métadonnées** : importance, accès, modification

Personnalisez ceci dans la config `suggestions` (voir [Configuration](./Configuration)).