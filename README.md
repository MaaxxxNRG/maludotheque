# Ma ludothèque

Une bibliothèque en ligne pour ranger, trier et retrouver ses jeux de société : par genre, nombre de joueurs, durée ou place dans l'étagère.

**Site : https://maaxxxnrg.github.io/maludotheque/**

## Comment c'est rangé

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'application, sans dépendance ni installation |
| `jeux.json` | La liste des jeux, un par ligne |
| `images/` | Les couvertures |

## Ajouter ou modifier un jeu

**Depuis le site :** les changements restent dans le navigateur utilisé. Le bouton « Sauvegarder », en bas de page, télécharge un fichier à charger sur un autre appareil.

**Pour tout le monde :** modifier `jeux.json` et déposer la couverture dans `images/`. Le champ `place` va de 0 (en haut à gauche) à 8 (en bas à droite).

## Tester sur son ordinateur

```
python3 -m http.server
```

Puis ouvrir http://localhost:8000.

Les couvertures appartiennent à leurs éditeurs.
