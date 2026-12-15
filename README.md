# Plan de classe

Petite application web (une seule page HTML, sans installation ni connexion) pour créer et gérer ses plans de classe.

## Ce que l'on peut faire

- **Importer une liste d'élèves** depuis un fichier CSV (exporté depuis Pronote ou un tableur).
- **Placer les élèves** sur une grille de places, à la souris.
- **Placement aléatoire** en un clic.
- **Ajouter / retirer des élèves**, gérer une zone d'élèves non placés (réserve).
- **Ajouter des notes** sur les élèves (remarques, besoins particuliers…).
- **Sauvegarder / recharger** le plan au format JSON (sauvegarde locale dans le navigateur incluse).
- **Imprimer** le plan en A4 paysage, pour l'afficher ou le glisser dans le cahier de textes.
- **Mode clair / sombre**, zoom, dessin libre sur le plan.

## Utilisation

1. Télécharger le fichier [`index.html`](index.html) (bouton **Code → Download ZIP** ou clic droit sur le fichier → *Raw* → enregistrer).
2. L'ouvrir en double-cliquant dessus : il fonctionne dans n'importe quel navigateur (Chrome, Firefox, Edge…), y compris sur le poste du lycée.
3. Importer son fichier CSV d'élèves, placer les élèves, puis **Sauvegarder (JSON)** pour conserver le plan.

Aucune donnée n'est envoyée sur Internet : tout reste dans le navigateur de l'ordinateur utilisé. Pensez à exporter le plan en JSON pour le retrouver sur un autre poste.

## Format du CSV

Un simple fichier CSV avec les en-têtes (l'ordre des colonnes n'a pas d'importance) :

```csv
Nom,Prénom
DUPONT,Alice
MARTIN,Léo
```

## Matériel

Un navigateur web récent, rien d'autre. Pas d'installation, pas de compte, pas d'accès Internet.
