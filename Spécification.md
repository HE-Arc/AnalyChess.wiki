# AnalyChess - Spécification

## Base de donéées



3 tables :
- users : contenant les utilisateurs et leurs informations
- games : contenant les références des fichiers pgn
- users_games : table liant users et games ( relation N-N entres les deux), représente les games de chaques users

![](https://i.imgur.com/T2LYmaU.png)

## Route

