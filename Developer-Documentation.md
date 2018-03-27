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

