# Authentification

## Principe

Chaque utilisateur possède son propre compte et ses propres tâches. Les données sont isolées par utilisateur pour éviter tout mélange entre les comptes.

## Inscription

- Nom d’utilisateur entre 3 et 20 caractères.
- Mot de passe d’au moins 5 caractères.

## Sécurité

Le mot de passe est hashé en SHA-256 côté client avant stockage. La Web Crypto API fournit les primitives nécessaires au hachage côté navigateur. [web:16]

## Session

La session est conservée dans `sessionStorage` et expire à la fermeture du navigateur.

## Structure de stockage

Les données utilisateur sont enregistrées sous :

```txt
/users/{username}/
```