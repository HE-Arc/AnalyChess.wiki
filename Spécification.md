# AnalyChess - Spécification

## Base de donéées



3 tables :
- users : contenant les utilisateurs et leurs informations
- games : contenant les références des fichiers pgn
- users_games : table liant users et games ( relation N-N entres les deux), représente les games de chaques users

![](https://i.imgur.com/T2LYmaU.png)

## Route

|ROUTE      | VERB | CRUD | DESC |
|-----------|------|------|------|
| /login | POST | ? |  Login route which will return a authentification token |
| /logout | POST | ? | Logout route for disconnect and delete the user token  |
| /api/user/id | GET | READ | Get the user info according to id | 
| /api/user | GET | READ |  Get all users info | 
| /api/user | POST | CREATE | Create an user |
| /api/user/id | PUT | UPDATE | Update the infos of an user according to id |
| /api/user/id | DELETE | DELETE | Delete the user according to id |
| /api/game/id | GET | READ | Get the game info according to id |
| /api/game | GET | READ |  Get all games' info |
| /api/game | POST | CREATE | Create a game |
| /api/game/id | PUT | UPDATE | Update the game info according to id |
| /api/game/id | DELETE | DELETE | Delete the game according to id | 
| /api/Je



