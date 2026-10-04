# Icônes et ressources

English version: [Using Icons and Resources](Resources).

Le projet utilise le système de ressources Qt pour intégrer icônes et images dans l'application.

## Ressources Qt embarquées

Les icônes et images sont déclarées dans `mooring/resources/resources.qrc`, puis compilées dans l'application.

Modules Python générés :

- `mooring/resources/qrc_resources.py`

## Reconstruire les ressources

Commande recommandée :

```bash
task res
```

En manuel, utiliser le compilateur de ressources Qt6 / PySide6 de l'environnement Conda.

## Notes

- les icônes de l'application d'origine ont été restaurées et réutilisées dans l'UI V2 ;
- l'exécutable packagé embarque aussi l'icône applicative restaurée.
