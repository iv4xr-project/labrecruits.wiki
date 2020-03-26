# Lab Recruits

<img src="uploads/images/logo.png" width="80">

**Lab Recruits** is a 3D computer game intended for testing AI. It is work in progress as we work on adding more game features. Currently it does not have an explicit game purpose, although it is usable. With available features now, it is possible to define mazes with moving parts (doors) and the goal of the game could be to reach a certain end-room. A distinctive feature of Lab Recruits is an ASCII-based level definition that allows AI researchers to define their own AI challenge.

<img src="uploads/images/LRSS1.png">

<img src="uploads/images/LRSS2.png">

* You can create a level like the one shown in the screenshot above. Currently you can place buttons/switches and doors. Doors block access, and buttons can open (or close) them. They can be in many-to-many relation to build a pretty challenging level.

* A level can be defined with a CSV file which can be loaded into the game. An example is shown below.

  <img src="uploads/images/LRleveldef.png" width="80%">

More on defining a level: [here](tutorials/Defining-a-level)

* You can play/explore a level manually. Control: use wasd for movement, and mouse to move around our camera (the angle of your view towards the game). Use the mouse's scroll wheel to bring the camera closer or move it away (zooming in/out). The default view is 3rd person. Use the 'r' key to toggle to the 1st person view. To interact with a button, use 'e'. You have to be close enough to interact.

* **Programmatically controlling player characters.** To connect your AI to control Lab Recruits player characters you need to use the java library from a sister project [iv4xrDemo](https://github.com/iv4xr-project/iv4xrDemo). This library will provide an interface.


#### Binary download

| Platform | installer | ZIP-file |
| ------ | ------ | ------ |
| Windows 64-bit | [LabRecruits_x64_1.0_setup.exe](uploads/game/LabRecruits_x64_1.0_setup.exe) | [LabRecruits_x64_1.0.zip](uploads/game/LabRecruits_x64_1.0.zip) |
| Windows 32-bit | [LabRecruits_x86_1.0_setup.exe](uploads/game/LabRecruits_x86_1.0_setup.exe) | [LabRecruits_x86_1.0.zip](uploads/game/LabRecruits_x86_1.0.zip) |
| MacOS | | [LabRecruits_OSX_1.0.zip](uploads/game/LabRecruits_OSX_1.0.zip) |


#### Contributors

Adam Smits, August van Casteren, Bram Smit, Frank Hoogmoed, Jacco van Mourik, Jesse van de Berg, Maurin Voshol, Menno Klunder, Stijn Hinlopen, Tom Tanis, Quinto Veldhuyzen, Sophie Meester.
