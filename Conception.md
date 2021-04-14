# AnalyChess - Conception

## Technologies utilisées

- Django
- Vue
- Mysql

## Implémentation du jeu d'échec

- Implémentation des règles
  - Déplacement
  - Prise ( + en passant)
  - Roque
  - Promotion
  - Echéc
  - Mat
  - Pat

- Représentation de la partie sous forme d'abre ou un coup mène à un fils

## Lecture / Ecriture des pgn

- Génération de l'arbre de la partie à partir du pgn et vice-versa

## Analyse de la partie

- Flèche d'une case à une autre
- Colorier une case
- Texte de description sur les coups
- Symbole pour indication de coups (?!, ??, !, !!, ...)

## Maquettes

- Page de connexion / inscription
- Page Home (liste des parties + créer une nouvelle partie)
- Page d'analyse

## Persistance des données

- Mise en place d'une base de données pour sauvegarder les comptes utilisateurs et leurs parties
- Sauvegarde des parties dans un fichier pgn
- Sauvegarde de l'analyse dans un json, lié à la partie

## Maquette

[maquette](https://imgur.com/AE3yR5g)