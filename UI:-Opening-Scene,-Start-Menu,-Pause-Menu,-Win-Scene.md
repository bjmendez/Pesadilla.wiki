# Opening Scene:
Title Scene with title and flashing text prompting user to "press space to continue". When space is pressed it will load the start menu.
###  Scripts dealing with the opening scene:
**1. Start Screen Controller Script:** checks for space bar to be pressed, then it will load the start menu scene.

**2. Flashing Text Script:** Loops while changing the alpha (transparency) of any attacked text, it waits a given time frame before flipping it from either 0 or 1 (0 = transparent, 1 = opaque)
***
# Start Menu/Scene:
Basic menu containing buttons to start the game, view controls, change settings, or quit the game. Also, has added text effects (described below) to enhance the feel of the game.
### Scripts dealing with the start menu:
**1. Selected Text Script:** when the cursor highlights over a button the text flashes quickly. This occurs when the alpha is set to 0 (transparent) for an allotted time and then resets to 1 (visible/opaque)

**2. Main Menu Script:** loads the game when start button is pressed, and ends game when quit button is pressed.

 **Start Button:** when pressed loads the game
 
**Controls Button:** When pressed sets the controls panel active and deactivates the start menu (used On Click() to activate and deactivate the varying menu)
    This panel shows all of the controls needed to play the game

 **Settings Button:**
      Sets the settings panel as active (uses the same functionality as the controls button)

 **Quit Button:** when pressed ends the game.
***
# Pause Menu:
When escape is pressed, the pause menu appears, and allows the player to either resume the game or quit the game.
### Script dealing with pause menu:
**Pause Menu Script:** If the game is not already paused and escape is pressed then we pause the game, setting our static isPaused variable to true. In our Player script, if isPaused is true then our player cannot move. In addition, we set Time.timeScale = 0, which stops all animation of enemies and any other animated objects.


**Esc Key:** When escape is pressed our pause menu is set to active and we stop all animations of objects.

**Resume Button:**  when pressed (using OnClick()) it deactivates the pause menu, starts animations.

 **Quit Button:** when pressed quits the application

# Win Screen:
### Script dealing with "You Win Screen":
**Player Script:** levelTracker variable, when player reaches a certain level our win scene is triggered!


Very simple implementation.  When the levelTracker variable within our Player class reaches a value which is higher than the final level, we trigger our 'You Win!' scene.  Pressing space bar will return the user to the Start Menu scene.
