# Lab Recruits

<img src="uploads/images/logo.png" width="80">

**Lab Recruits** is a 3D computer game intended for testing AI. It is work in progress as we work on adding more game features. Currently it does not have an explicit game purpose, although it is usable. With available features now, it is possible to define mazes with moving parts (doors) and the goal of the game could be to reach a certain end-room. A distinctive feature of Lab Recruits is an ASCII-based level definition that allows AI researchers to define their own AI challenge.

<img src="uploads/images/LRSS1.png">

<img src="uploads/images/LRSS3.png">

You can create a level like the one shown in the screenshots above. Currently you can place buttons/switches and doors. Doors block access, and buttons can open (or close) them. They can be in many-to-many relation to build a pretty challenging level.

### Gameplay

After the game is launched, you can load a level-file. This will load a level to play.

Player character(s) have health (100 points). A level may contain hazards (fire). You can walk through fire, but this will hurt your character.

Visiting a button for the first time is awarded some small point. Turning a button on for the first time is also awarded. A level may have goal flags, which can be seen as objectives for the player. "Touching" these objectives award a lots of points.

### Game control (as a human player)

* Direction: use wasd keys.
* 'e' key: interact with a game-object (currently button).
* 'r' key: toggles between the 3rd person view (default) and the 1st person view.
* Camera control:
   * In 1st person view: use the mouse to move around your viewing camera (the angle of your view towards the game).
   * In 3rd person view: move the mouse while holding its right button to move around your viewing camera.
   * Zooming: use the mouse's scroll wheel to bring the camera closer or move it away (zooming in/out).
* Switching between characters. A level can create multiple characters that the player can control. When played by human, the game does not support multi-playing (multiple humans playing the same level). Instead, the single player can control all the characters, but one at a time.
Available characters are shown in the top-right of the playing window. Click one of them to switch focus to the corresponding character (from this point on you would control this character, until you switch to another).   


### Creating a level

A level can be defined with a CSV file which can be loaded into the game. An example is shown below.

  <img src="uploads/images/LRleveldef.png" width="80%">

More on defining a level: [here](Defining-a-level)


### Programmatically controlling player characters

There is a set of Java classes that will allow you to programmatically control player characters, hence allowing you to test your AI through this interface. Currently this interface is still located in a sister project; I will separate it for modularity. TODO :)

For now, to connect your AI to control Lab Recruits player characters you need to use the java library from a sister project [iv4xrDemo](https://github.com/iv4xr-project/iv4xrDemo). This library will provide an interface.

**Light intensity control** The light intensity can also be controlled from the Java-side, e.g. to create/simulate a darker play.

#### Binary download

No longer provided. Build it from Unity :)

#### Contributors

Original: Adam Smits, August van Casteren, Bram Smit, Frank Hoogmoed, Jacco van Mourik, Jesse van de Berg, Maurin Voshol, Menno Klunder, Stijn Hinlopen, Tom Tanis, Quinto Veldhuyzen, Sophie Meester. Later: Naraenda Prasetya, Wishnu Prasetya.
