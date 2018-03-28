# Developer Documentation

## Unity basics

If you're new to unity and you don't know anything then the place to start is this tutorial by unity developer 
[Unity tutorial](https://www.youtube.com/watch?v=Fdcnt2-Jf4w)

This will show you all the basics and everything else you will need to be able to contribute to our project.

If you're curious about the randomly generated levels then take a look at this video which is where we based our algorithm off of. 


[Randomly generated levels](https://www.youtube.com/watch?v=wnoLaui3uO4&t=362s)

## Overview of folder structure
Starting things off all our actual code is contained in Pesadilla/Assets/Pesadilla_data

### Animation
The Animation folder holds all the animations for our game which includes players and enemies. Within the Animation folder, there are two more folders, namely the animations folder, and the Animator Controllers folder. The animations folder holds all the actual animations of our players and enemies such as walking, attacking, and dying. The Animator controllers folder holds the controller that controls all those animations.

### Fonts
As the folder name suggests it holds some fonts we used for the game

### Prefabs
The way unity works is that all objects used in the game are made into 'prefabs'. A prefab is an object that you can attach colliders, animations, and code too. For example, you can have a player prefab that has a script attached to it that controls its animations. This folder holds all our prefabs that we use repeatedly throughout our game. 

###  Scenes

The scene folder contains all the scenes of our game. A scene in unity can be any number of things. For example, we have boss rooms and those are a scene. Another example is our start menu which also a scene.

### Scripts

The scripts folder is where all of our code is stored. Every single of C# file in our game can be found here

### Sprites

The sprites folder holds all the sprites that we use for our game. 


## Code structure

### GameManager, BoardCreator, Room, Corridor 

First, we have a GameManager file that all it does start when the game starts and then calls the boardcreator to setup.

So the board creator class takes in variables for room number, width, height and corridor width, and height. According to the room number passed in it will create that number of room classes and then it will create one less than that number of corridors. The code starts by putting making a X by Y map which in our case is currently 150 x 150. 

Then when it's starting to make rooms it will make the first room roughly in the middle and then for the next rooms it randomly chooses a direction and puts corridor in that direction and then puts a room at the end of the corridor and it continues this process until the room number is satisfied. 

After the first room is plopped down then the player is spawned in the middle of the first room. After the first room when the other rooms are being made, we have a random number generator and every time a tile is placed for a room we give it a chance to spawn an enemy on top of it.

### Player
The code for player is located in Player.cs. The player moves based on WASD input. 

A lot of the player code is dealing with the animations in the various directions. Such as when Pressing the A key make sure the player is actually moving and play the walking left animation and sets the direction of player as left. That repeated for all the other directions. When a key is let up, say the 'A' key, the code checks that the player is not moving and plays the left idle animation and also sets the direction of player as left.

More interesting is when the player presses the left mouse button which is the attack button. When pressed it stops the player from moving and plays the attack animation in whatever direction the player is facing. It then looks for any enemies that within roughly 2 blocks of that direction and deals damage to that enemy. 

Lastly, the player checks for any triggers which in this case is the exit. When the player touches the exit if its a level it takes you to the boss room and if its a boss room it takes you to the next level. If its the last level then it displays a 'you win' screen when you go through the boss room.