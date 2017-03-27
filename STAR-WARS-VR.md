Welcome to the StarWarsGVR wiki (If anyone from Disney asks, it's actually Ster Wers, a spinoff parody of the popular franchise)!

## Game Context
This game is inspired by the scene in Episode IV: A New Hope when the heroes are fleeing the Death Star. While being chased by Imperial TIE fighters, Luke Skywalker and Han Solo man the turrets on the Millenium Falcon and destroy the fighters. The player plays as one of the heroes on a turret of the Millenium Falcon and must destroy 20 TIE fighters before their health runs out.  

## Project Goal
This is the final project for my senior AP Computer Science course. All that was required was to make a 3D virtual reality environment for use with Google's Cardboard or any other goggles that use the a mobile phone. I decided to be a little ambitious and try to make an actual game out of the project and not just a static environment so I made this game inspired by one of my favorite franchises. This was my first time using Unity ever so I apologize if some of the methods used were not conventional. I figure that because I finished it for class but my inexperience with Unity stopped me from making a really polished game, I would put it up on GitHub and let the community take my ground work and make something amazing.

## Compatibility 
This is a Unity game designed to be played with Google's Cardboard VR but will work with other VR goggles as long as they utilize a phone as the screen. 


# Things To Improve
There are quite a few things that a more experienced Unity developer could improve to really make the game more immersive and enjoyable.

### Turret Windows
The player is supposed to be in the turret of the Millenium Falcon but I could not find any 3D models with an interior cockpit for the turrets. Because of that I took a TIE fighter model and removed the wings to leave just the cockpit, then placed the camera inside that. Because the models are not meant to be viewed from the inside, the windows can look a bit strange. Nearly every friend that has played the game has thought there was a crack in the screen when they were really just looking at the cockpit. Adding some glass elements or a more detailed interior would really help with immersion. Plus in the film there is a visible cannon that extrudes from the ship so adding that sort of model could be really cool.

### Cutscenes
An opening cutscene or a failure-state cutscene could be really cool to see and I left a Millenium Falcon model in the project in the event that anyone would like to do that.

### Restarting the Game
For some reason the game acts strangely when trying to restart from within the environment. The amount of enemies that spawn may be wrong and not everything works properly. Initially to restart the game the player had to shoot the restart button but as of now I have the shooting mechanic disabled when the game is over so you can't even restart the game. To let the player shoot after the game is over simply remove the line of code in the _Shooting_ script that checks for the endgame state.

### Enemy Firing Mechanics
I had a lot of trouble getting the enemies to actually fire at the player when in attack mode and my eventual solution is less than perfect. Essentially I just have the lasers spawn at a certain point in front of the enemy TIE fighter and move towards a point directly in front of the player. All the lasers fire to the same spot regardless of the angle or position that the TIE fighter is coming in at. Because all the lasers go to the same spot, all the TIE fighters shoot only one laser as opposed to the dual lasers that is commonly seen in the films and similar to how the player fires. Fixing the enemy firing mechanic to allow for dual lasers would be truer to the films.

### Score Mechanic
Every time the player destroys an enemy one point should be added to the score in the top left corner of the screen and the majority of time that works as intended but sometimes one kill counts as two or three and I cannot figure out why that happens.

### Damage Explosions
When the enemy fires a laser at the player a random number calculator creates a probability that one of the bullet damages the player. If the laser "hits" the player there should be an explosion which is very similar to the explosion seen when an enemy is destroyed, just a little smaller and more red. This explosion, like the enemy explosions should disappear after a few seconds so it's not just lingering in the environment and perhaps making the game lag but sometimes the explosion game object isn't destroyed. The enemy explosions disappear as intended but not the player explosions for some reason.

### Enemy Flight Mechanics
The enemy flight mechanics are overly simplistic and I would love to see a more advanced AI for the enemies. Right now they simply choose a random set of coordinates within a certain limit and then move towards those coordinates. Because of that the flight paths are very unrealistic and end up being a straight line with abrupt changes in direction when a new coordinate is chosen. If anyone knows how to implement A* AI or anything else to make better flight mechanics I think that would greatly improve the game.

### Player Movement
As of right now, the player is stationary and doesn't move at all. Technically the player is supposed to be in the Millenium Falcon which wouldn't just be sitting there doing nothing so adding player movement could make the game more interesting. Because the game is designed for VR with Google Cardboard, there is only one button so the player wouldn't be able to control the movement but I think putting the player on a rail that flies them around the map would be really cool. WARNING: If you do this you NEED to change the enemy shooting mechanics to predict the path of the player and fire ahead of them. Basically if you start moving the player you need to change all the enemy AI mechanics. While that would be a lot of work I think it would add a lot to the game. 
