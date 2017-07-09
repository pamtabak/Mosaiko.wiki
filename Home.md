# Welcome to the Mosaiko wiki!

Developers: Eric Reis Figueiredo, Isadora Robinault, Pamela Tabak e Vinícius Campos

### Progress
First Week: March 24th to March 31th
* Ideas: think about the scene and make the player walk through it.
* Developed: Created a simple scenario, with a player on it. The player can walk through the scenario (keys WSAD), it can move the camera on all directions (using it`s mouse). The player has a gun and can shoot at anything (but nothing happens yet). Also, we have already implemented the network usage, ie, two players can already be on the same game! 

Second Week: April 1st to April 7th
* Ideas: think about the grid that will split the scenario (the floor, walls (?)); think about objects around the scenario and how they will appear, also trying to get into an agreement about the dimensions of the game and the grids. Focus on how the grids are gonna appear, in a way that it will be possible to know exactly the one that was hit and paint it (and only paint that one)
* Developed: Merged the scenario (made using Blender) with the game is being developed on Unity. Now the player is inside our scenario, with it's obstacles. The "walk" sound is only being played if the player is running, so the other players can have some kind of knowledge to it's location. The grid is still to be developed.
* Images:

[[https://github.com/pamtabak/Mosaiko/blob/master/images/connection-hud-01.PNG|alt=connection-hud-01]]

[[https://github.com/pamtabak/Mosaiko/blob/master/images/ingame-overview-01.PNG|alt=ingame-overview-01]]

Third Week: April 7th to April 14th
* Developed: Created one cell grid and colored it, then added texture to it (in order to add a border to the grid cell). After that was working, divided the whole ground into grids and started to light them up!
* To Do Next: Make the shooting and coloring mechanics work when having more than a player (ie, make it appears on both screens). Divide the objects into grids, in order to make it possible to color them.
* Images:
[[https://github.com/pamtabak/Mosaiko/blob/master/images/PaintedGround.PNG|alt=paintedgame-overview-01]]

Fourth Week: April 15th to April 23th
* Developed: Made the painting mechanic in the network, so all players can see each other's movements and what grids that they've hit. We've also added a timer to the game.
* To Do: Make each team paint in it's own color (right now, everyone is shooting red). Also, improve timer added and make game end when it finishes.

Fifth Week: April 24th to April 30th
* Developed: We started to create the player's design.
* Images:
[[https://github.com/pamtabak/Mosaiko/blob/master/images/photo4909148401468286896.jpg]]

Sixth Week: May 1st to May 6th
* Developed: Added different colors to each team, started to animate the player.
* To Do: Fix bugs associated with the multiple computers playing: only the server is able to see all user interactions. Other players are only able to see what they are painting and the score is not being updated.

Seventh Week: May 7th to May 13th
* Developed: Fixed network bug, so now all players can see the actions made by others, like shooting.
We also started to animate the 3d version of the player, that was done using Blender.

* Images
[[https://github.com/pamtabak/Mosaiko/blob/master/images/playerAnimated.jpg]]

Eight Week: May 14 to May 20th
* We tried to animate the player using Blender + Unity, but things didn't work as it should, so we are still studying about it. We also fixed a bug that was going on with the clock.

Ninth Week: May 21 to May 27th
* Developed: We created a "game over" scene, telling the player if he won, lost or if it was a tie. We also added the concept of ammo, so now the player can't shoot all he wants (we are still going to implement a way to reload).

Final Month (May 28th to June 22sd)

* User can`t shoot all he wants, he has a limit now, associated with his ammo. Every 30 seconds, some ammo appears on the game, and the player who gets it first increases its ammo (if not already full).

* User's animation: it's working when player is walking (but not moonwalking).

* We've added a lobby! The game only starts when all players are already waiting, so the game starts at the same time for everyone:
[[https://github.com/pamtabak/Mosaiko/blob/master/images/lobby1.jpg]]
[[https://github.com/pamtabak/Mosaiko/blob/master/images/lobby2.jpg]]

* Song "Crazy Frog" was added to the game.

* We've implemented a new game scenario: [[https://github.com/pamtabak/Mosaiko/blob/master/images/new_scene.png]]

### Game Trailer:
https://youtu.be/y-cHMjIlwMI

### Important links: 
- Merry Fragmas: https://unity3d.com/pt/learn/tutorials/topics/multiplayer-networking/merry-fragmas-30-multiplayer-fps-foundation
- Unity live-training: https://unity3d.com/pt/learn/live-training