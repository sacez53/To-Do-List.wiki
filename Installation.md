# Installation

## Prérequis

- Un navigateur moderne.
- Un projet Firebase Realtime Database.
- Optionnel : Live Server pour le développement local.

## Cloner le projet

```bash
git clone https://github.com/sacez53/To-Do-List
cd To-Do-List
```

## Configurer Firebase

Édite `config.json` avec l’URL de ta base Firebase :

```json
{
  "firebaseUrl": "https://ton-projet-default-rtdb.europe-west1.firebasedatabase.app/"
}
```

## Lancer le projet

Ouvre `index.html` dans ton navigateur ou utilise Live Server dans VS Code.

## Mode hors ligne

Si Firebase n’est pas configuré, l’application peut fonctionner en mode local grâce à `localStorage`.