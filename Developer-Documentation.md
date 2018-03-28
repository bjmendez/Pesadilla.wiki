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

The player also keeps track of its health through a  health variable which is displayed as a white bar in the top left corner of the screen. When the method TakeDamage() is called it lowers the players health and reduces the white health bar. If health reaches 0 the Game Over Scene is triggered.

Lastly, the player checks for any triggers which in this case is the exit. When the player touches the exit if its a level it takes you to the boss room and if its a boss room it takes you to the next level. If its the last level then it displays a 'you win' screen when you go through the boss room.


### Enemy1 Spawns
As of Alpha release there is only one standard enemy type in Pesadilla, referenced as 'Enemy1' aka the Skeletons.  Skeletons are spawned in semi-randomly via our BoardCreator script.  We create a variable of type GameObject called 'enemy'.  We create a Vector3 called 'enemyPos' which references the position in the Game World that the enemies will be spawned in.  We then instantiate our enemies by calling the 'Instantiate' method, referencing our 'GameObject enemy' and our 'Vector3 enemyPos', as well as by passing in our 'Enemy1' Prefab within the Unity editor.

### Enemy1 Movement
Our Skeletons run a straight forward "follow AI" where by when the Player comes within a certain distance of the Enemy, the Enemy will aggro the Player and begin to follow him around, trying to hit the player to take his health away.  We have a number of variables which allow us to modify the enemy within the editor for balance purposes.  These include enemySpeed (how fast the enemy moves), enemyDistance (how close the enemy will get to the player), aggroDistance (minimum distance between the player and the enemy that the enemy will begin to follow the player), and enemyHealth (how many hits the enemy can take before dying).  We store a reference to the Player's position which is of type Transform called 'target'.  Our 'Update' method (Update is called every frame within Unity), checks if the Player is within the aggroDistance of the enemy, and if they enemy is within the enemyDistance of the player.  If both of these conditions pass, we call the 'MoveTowards' method from the Unity library, which moves the enemy in the direction of the player.

### Enemy1 Attack/Death
We have two methods, CheckDead and TakeDamage.  CheckDead checks if enemyHealth is <= 0 and if so, destroys the gameObject that is a reference to Enemy1, effectively allowing the player to kill the enemy.  TakeDamage decrements enemyHealth based on the damage applied, and calls CheckDead to see if the hit the enemy took should kill it or not.  Within our Update method we check if the Player's Attack Collider (hurtbox) has overlapped with the enemy's Box Collider (hitbox).  If so, the enemy will take damage.  The FireRate and nextFire variables are used to ensure the player can only take additional damage after a set period of time.  This ensures the enemy will not just destroy the player's health by having the player take damage on every frame.

### Enemy1 Animations
We use triggers to set the animation the enemy should be using based on the direction they're moving.  To accomplish this, we have implemented a method called enemyDirection, which runs multiple checks to see which direction the enemy should be facing, based on the difference between the Enemy and the Player's x/y coordinates.  For example, if the enemy is moving left and down, but moving more down than left, we return the number '2' for 'down'.  Within our 'Update' method, we have a variable 'enemyAnimator' which calls the 'enemyDirection' method, and stores the value received.  We then check which integer value has been returned (1 for left, 2 for down, 3 for right, and 4 for up) and call an Animator Trigger on our 'animator' variable which stores a reference to the Animator Controller of our enemy, and reference whichever animation should be running based on the enemy's movement.

### Enemy2/Projectile
Enemy2 is still currently in production.  Enemy2 is an agile, projectile based enemy type which shoots projectiles at the player while attempting to avoid the player getting close to them.  We have a separate class for Projectile which handles the Projectile object.  Our variables for Enemy2 include enemySpeed (how fast the enemy moves), stoppingDistance (how close the enemy gets to the player), retreatDistance (how close the player gets to the enemy before the enemy starts to retreat, aggroDistance (distance between enemy and player where enemy will aggro player), enemyHealth (enemy's health), timeBetweenShots and startTimeBetween shots (handle how frequently the enemy will shoot projectiles).  We use the same follow AI for Enemy2 as we did for Enemy1, with some slight modifications so the enemy functions differently.  The primary differences stem from the stoppingDistance/retreatDistance variables.  The Enemy2 class also instantiates the Projectile. The Projectile class fires a projectile object based on the player's position.  The projectile is destroyed when it reaches this position.


## Opening Scene:
Title Scene with title and flashing text prompting user to "press space to continue". When space is pressed it will load the start menu.
###  Scripts dealing with the opening scene:
**1. Start Screen Controller Script:** checks for space bar to be pressed, then it will load the start menu scene.

**2. Flashing Text Script:** Loops while changing the alpha (transparency) of any attacked text, it waits a given time frame before flipping it from either 0 or 1 (0 = transparent, 1 = opaque)
***
## Start Menu/Scene:
Basic menu containing buttons to start the game, view controls, change settings, or quit the game. Also, has added text effects (described below) to enhance the feel of the game.
### Scripts dealing with the start menu:
**1. Selected Text Script:** when the cursor highlights over a button the text flashes quickly. This occurs when the alpha is set to 0 (transparent) for an allotted time and then resets to 1 (visible/opaque)

**2. Main Menu Script:** loads the game when start button is pressed, and ends game when quit button is pressed.

**UI Elements:**

 * **Start Button:** when pressed loads the game
 
* **Controls Button:** When pressed sets the controls panel active and deactivates the start menu (used On Click() to activate and deactivate the varying menu)
    This panel shows all of the controls needed to play the game

 * **Settings Button:**
      Sets the settings panel as active (uses the same functionality as the controls button)

 * **Quit Button:** when pressed ends the game.
***
## Pause Menu:
When escape is pressed, the pause menu appears, and allows the player to either resume the game or quit the game.
### Script dealing with pause menu:
**Pause Menu Script:** If the game is not already paused and escape is pressed then we pause the game, setting our static isPaused variable to true. In our Player script, if isPaused is true then our player cannot move. In addition, we set Time.timeScale = 0, which stops all animation of enemies and any other animated objects.


**Esc Key:** When escape is pressed our pause menu is set to active and we stop all animations of objects.

**UI Elements:**

* **Resume Button:**  when pressed (using OnClick()) it deactivates the pause menu, starts animations.

* **Quit Button:** when pressed quits the application

## Win Screen:
### Script dealing with "You Win Screen":
**Player Script:** levelTracker variable, when player reaches a certain level our win scene is triggered!


Very simple implementation.  When the levelTracker variable within our Player class reaches a value which is higher than the final level, we trigger our 'You Win!' scene.  Pressing space bar will return the user to the Start Menu scene.

## Game Over Screen:
### Script dealing with "Game Over Screen":
**Player Script:** method CheckDead(), checks if player is out of health, if so, triggering Game Over Scene.

Very Similar to Win Screen. When the health variable within our player class reaches 0 a method CheckDead() is triggered, loading the Game Over Scene. Pressing space bar will return the user to the main menu.

## Boss
The boss is created in the BoardCreator.cs file and managed in Boss1.cs. The GameObject boss1 on line 28 in BoardCreator.cs is linked to the Boss1 Prefab in the inspector pane in Unity. The instantiate() function, a function that is part of the Unity Object class, uses this argument “boss1” to create the GameObject, a position – in this case “BossPos” created a couple of lines before – and a Quaternion. This Boss GameObject has the Boss1.cs as a component, in this case Boss1.cs manages the Boss GameObject. The Boss1 class in Boss1.cs first creates a couple of varialbes to hold: The Boss’s health, boss’s attack, position of the Player that its trying to attack and a few more. The start() function is the first thing to run when the script is ran by Unity, as a result the first thing the Boss GameObject does is find the Player its trying to attack (line 25), and the Boss’s animator, controls the animations the Boss displays. The NornalizeVext() function takes a Vector3 as an argument and returns a unit vector of the same type, it will be used when the boss is trying to find what direction it should take. The update() function updates, at every frame, the position of the Player, the direction the Boss should take and the animation the boss should display. The OnCollisionEnter2D() handles the instance when the Boss and the Player collide, and reduces the health of the Player. TakeDamage() and CheckDead() are borrowed from Player.cs, simply updates the Health status of the Boss and checks if its dead.

