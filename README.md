# Projet Tifosi

## 1. Créer la base et l’utilisateur

```sql
CREATE DATABASE tifosi CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

CREATE USER 'tifosi'@'localhost' IDENTIFIED BY 'motdepasse';
GRANT ALL PRIVILEGES ON tifosi.* TO 'tifosi'@'localhost';
FLUSH PRIVILEGES;
```

## 2. Importer la structure

Importer create_tifosi.sql dans phpMyAdmin.

## 3. Insérer les données test

Importer insert_tifosi.sql.

## Restaurer le backup (pour avoir la base complète)

Importer backup_tifosi.sql pour avoir la base complète avec données et structure.
