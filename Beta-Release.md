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

## Target:

## Testing Procedure:

## Expected Outcome:

# Use Case 4: Win Condition

## Target:

## Testing Procedure:

## Expected Outcome: