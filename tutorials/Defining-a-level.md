# __Defining a level__

Levels in the Lab Recruits environment are specified using comma-seperated *.csv* files. These can be generated from any spreadsheet program. In this folder you will find some example levels. 

![Example file in a spreadsheet with conditional formatting](https://git.science.uu.nl/muscleai/aigym-iv4xr/raw/Develop/Unity/AIGym/Assets/Resources/Levels/example.png "Example level in a spreadsheet with conditional formatting")

## Specification

A level file consists of two elements, the interaction table, and the floors. A level is meant to specify the locations of grid objects with optional parameters and an interaction table that specifies relations between objects. The layout of a level file is as follows:

```txt
Interaction table
<NewLine>
Floor 0
<NewLine>
Floor 1
<NewLine>
Floor 2
...
<NewLine>
Floor n
```

#### Interaction table
The first sheet should specifiy the interaction table. The interaction table specifies for each sensor, which actuators are activated when it is pressed. A new line first specifies the sensor, followed by any number of actuators:

```
[sensor1],[actuator1],[actuator2], ...
[sensor2],[actuator2],[actuator4], ...
```

For example:

```
button0,door0,door1,door2
button1,door1
```

Furthermore, NPC walk patterns are also be specified in the interaction table:

```
[npc1],[g1],[g2], ...
[npc2],[g4],[g3], ...
```

Here, npcN refers to an object with a npc tag, and gN the waypoints of the walk pattern.

### Floors

A grid cell can contain multiple objects, each with multiple optional parameters. Below is a list of all object symbols that can be interpreted as objects.


#### Fixed placeables
| Placeable | Symbol | 
| :---   |    :---   |
| Wall   | w         |
| Floor  | f         |
| Ramp   | r         |

#### Interactive/dynamic placeables
| Placeable | Symbol       |
| :---         | :---      |
|Character     | a         |
| Door         | d         |
| Button       | b         |
| Colorbutton  | cb        |
| Colorscreen  | cs        |
| NPC          | npc       |
| NPC waypoint | ng        |

#### Decoration placeables
| Placeable | Symbol                        | 
| :---                          |    :---   |
| Bookcase                      | bc        |
| Table                         | t         |
| Furniture                     | p         |
| Desk                          | p2        |
| Desk Chair                    | c         |
| Ceiling (with lamp)           | cl        |
| Ceiling (with exit sign)      | ce        |
| Wall (with fire extinguisher) | wf        |

An object definition should be immediately followed by the following parameters:

| Seperator |    Values    | Description  | 
| :---      |    :---      | :---         |
|  ^        | Alphanumeric | ID, must be unique* |
|  >        | {n,e,s,w}    | Rotation in four directions     |
|  #        |    rgb(a)    | Hexadecimal color, optional transparency value |

*IDs cannot have the same name as an placeable object, i.e. "w", "f", "cb", etc.

Parameters are parsed in order from the end backwards.

It is suggested to use Excel to edit the files.
**Example**: an environment (image below):
```txt
w,w,w
w,f:b^button0,w
w,f:a^agent0,w
w,f:d>s^door0,w
w,f:g^flag0,w
w,w,w
```
[IMAGE TO BE ADDED]
