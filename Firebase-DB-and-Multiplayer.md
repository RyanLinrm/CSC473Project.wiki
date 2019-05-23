# How we use the Firebase DB for the Multiplayer

The main multiplayer for this game is through the google firebase realtime database. For the reason why we used it it is in another page in this wiki [here](https://github.com/RyanLinrm/CSC473Project/wiki/Why-firebase%3F) .

The main logic for the game is contained in the PlaySceneMultiplayer.js class in the project.

The game uses the firebase realtime database which has properties that correspond to the objects in the game. 

For example each game is associated with a gameroomID which is the basis of the main game room. In each game room then we have other nested properties such as "Players" and "Towers" every player in the game is another object in "Players" in the database and each tower is contained in "Towers". 

So when each player is in the game the logic in PlaySceneMultiplayer creates event listeners which get called whenever properties in the actual database get changed. For example if the x property of a player gets changed then in PlaySceneMultiplayer.js every player that corresponds to the id that changed is moved to the associated x value. 

Every player updates the database with their movement, health and attacking ability. Then when this gets updated it then gets displayed on every players screen. 

Other properties such as if the game is going if a tower still exists is also kept track and synchronized using this database. 
