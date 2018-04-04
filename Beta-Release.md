# Use Case 1: Killing an enemy
* As a player of Pesadilla, I will be able to get my player in range of an enemy by moving the player with WASD.  Once in range of an enemy, I will be able to left-click to attack enemies and lower their health, so long as my player sprite is facing the enemy, and the attack animation is close enough to damage the enemy.  When I have attacked the enemy enough, the enemy will die and the enemy sprite will disappear.

## Target:
* The Target is to test the ability for the player-controlled sprite of Pesadilla to be able to attack and kill enemies within the game world effectively.

## Testing Procedure:
* When within the game world of Pesadilla, use the WASD keys on your keyboard to move the player sprite, and locate enemies.
* When an enemy is found, move your player character up to the enemy so that the two sprites are almost touching.  Make sure the player is facing in the direction of the enemy.
* Use left-click to attack.  Attack multiple times to lower the enemies health to 0, thus killing the enemy.

## Expected Outcome:
* After following the testing procedure, the enemy sprite should have disappeared, and the player can then move on.

# Use Case 2: Player being killed by an enemy
* As a player of Pesadilla, my player-controlled character will be able to be killed by AI controlled enemies.  My player-controlled character has a health bar which is visible to the player, and the player-controlled character can lose health when attacked by enemies.  When the player-controlled character's health bar reaches zero, the player dies, and a "Game Over" screen is displayed.

## Target:
* The target is to be able to test for the ability of the player-controlled character to be able to interact with AI controlled enemy characters wherein the enemy characters have the ability to kill the player-controlled character.

## Testing Procedure:
* When within the game world of Pesadilla, use the WASD keys on your keyboard to move the player sprite, and locate enemies.
* When an enemy is found, move your player character towards the enemy.  Continue to move your player character toward the enemy so as to ensure the enemy hitbox is overlapping with the player hurtbox, thus causing the player character to take damage.
* Continue this process until the health bar in top left of the screen is depleted.

## Expected Outcome:
* The player-controlled character will "die", and the game will display a "Game Over" screen to the player.

# Use Case 3: Going through a door puts you into a new level
* As a player of Pesadilla, I will be able to navigate through the procedurally generated levels by using WASD to control the movement of the player character.  Each floor will contain a door sprite, when the player-controlled character sprite overlaps with the door sprite, the player will be placed in a new room.  If the player was on a floor, the door will take them to a boss room, if the player was in a boss room, the door will take them to a newly generated floor.

# Use Case 4: Win Condition
* As a player of Pesadilla, I will be able to beat the game and receive a "You Win!" screen on my display.  To accomplish this, I will move my character through a series of floors.  Each floor will have a door that will take me to a boss room and each boss room will have a door that takes me to a new floor.  For the Beta release.  After progressing through 3 floors and 3 boss rooms, I will see a "You win!" screen on my display.