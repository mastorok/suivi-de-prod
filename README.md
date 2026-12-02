# Suivi de prod

Un outil de suivi de production simple et épuré, dans l'esprit de Jira ou Notion, qui tient dans **une seule page HTML**. Pas de compte, pas de serveur, rien à installer : on ouvre la page et on suit ses tâches.

![Vue liste](docs/apercu-liste.png)

![Vue tableau, mode sombre](docs/apercu-tableau.png)

## Ce qu'il fait

- **Projets multiples** : chaque projet a son préfixe et ses tâches numérotées (`DICE-1`, `DICE-2`…).
- **Statuts colorés** : RTK, NEED REVIEW, WIP, TO DO, DONE, WILL NOT FIX, CANCELED. Chaque tâche porte un contour animé à la couleur de son statut.
- **Statuts personnalisables** : nom, couleur (palette ou roue des couleurs), ordre, et façon de compter dans la progression.
- **Filtres combinables** : statut, catégorie, étape, priorité et recherche. Quatre tris : ordre du plan, priorité, statut, récentes.
- **Deux vues** : liste, ou tableau avec une colonne par statut (cliquer-glisser pour défiler à la souris).
- **Images** : colle une image dans la fiche d'une tâche ; la première apparaît en vignette.
- **Barre d'avancement** du projet.
- **Mode clair / sombre** avec l'interrupteur en haut à droite.
- Pensé pour le téléphone autant que pour l'ordinateur.

## Utilisation

1. Télécharge `index.html` et ouvre-le dans ton navigateur, ou active **GitHub Pages** sur ton fork (Settings → Pages → branche `main`, dossier racine) pour l'avoir à une adresse web.
2. Crée ton premier projet, puis ajoute des tâches avec le champ du haut.
3. Sur iPhone ou iPad : dans Safari, Partager → « Sur l'écran d'accueil » pour l'ouvrir comme une app.

Pour voir un exemple rempli : ouvre la page, clique sur « Importer un fichier » et choisis [`docs/exemple.json`](docs/exemple.json).

## Où sont mes données ?

Tout reste **dans ton navigateur** (localStorage pour les tâches, IndexedDB pour les images). Rien n'est envoyé nulle part.

- Chaque navigateur et chaque appareil a sa propre copie.
- Vider les données du site efface tes tâches : pense à **Réglages → Exporter tout** de temps en temps.
- **Importer** ajoute les tâches d'un fichier exporté à celles déjà présentes. C'est aussi le moyen le plus simple de passer un tableau à quelqu'un.

La page charge React et les polices depuis des CDN publics (jsDelivr, Google Fonts) ; il faut donc une connexion au premier chargement.

## Personnaliser

Tout est dans `index.html` :

- les statuts par défaut : `DEFAULT_STATUSES` ;
- la palette proposée pour les nouveaux statuts : `PALETTE` ;
- les couleurs de l'interface : les variables CSS du bloc `:root` en haut du fichier.

## Licence

MIT, voir [LICENSE](LICENSE).
