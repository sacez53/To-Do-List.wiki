# Firebase

## Rôle de Firebase

Firebase Realtime Database sert à stocker et synchroniser les données de l’application en temps réel. Ce service est adapté aux applications collaboratives et conserve une copie locale pour continuer à fonctionner hors ligne. [web:11][web:12]

## Arborescence des données

```json
{
  "users": {
    "sacha": {
      "password": "<sha256_hash>",
      "todos": [
        {
          "id": 1711800000000,
          "text": "Livraison album client Dupont",
          "status": "inprogress",
          "priority": "high",
          "due": "2026-04-01",
          "notes": "Exporter en JPEG 72dpi pour le web",
          "created": "2026-03-30T17:00:00.000Z"
        }
      ]
    }
  }
}
```

## Règles de test

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

Attention : ces règles sont utiles pour le développement, mais elles doivent être restreintes avant une mise en production.