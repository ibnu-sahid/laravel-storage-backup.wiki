# 🚀 Installation

Pour installer le package via Composer :

```bash
composer require ibnu-sahid/laravel-storage-backup
```

## Publication du fichier de configuration

Publiez le fichier de configuration pour personnaliser les options :

```bash
php artisan vendor:publish --provider="IbnuSahid\StorageBackup\StorageBackupServiceProvider" --tag="config"
```

Cela va créer un fichier de configuration `storage-backup.php` dans votre dossier `config/`.