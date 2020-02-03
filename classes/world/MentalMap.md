*class in `world`*

## Description
Used to store an agent's current knowledge of the world and form it into a mental map.

## Constructors
| Arguments | Description |
| ------ | ------ |
| ([Pathfinder](../wiki/Pathfinder) **p**) | Creates a new MentalMap with **p** as its [Pathfinder](../wiki/Pathfinder), all vertices from the navmesh will be set to unseen. |

## Properties
| Name | Type | Description | 
| ------ | ------ | ------ |
| **pathFinder** | [Pathfinder](../wiki/Pathfinder) | Stores the navmesh and its composed graph. |

## Methods
| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| applyPath | (Vec3 **goal**, Vec3[] **path**) | void | Sets the path for the agent to follow. |
| navigateForce | (Vec3 **from**, Vec3 **goal**, HashSet<Integer> **blockedNodes**) | Vec3[] | Invokes the **pathFinder** to try to compute a path with the current seen nodes. |
| navigate | (Vec3 **from**, Vec3 **goal**, HashSet<Integer> **blockedNodes**) | Vec3[] | Invokes the **pathFinder**, only if the goal is different from the previous goal. |
| getGoalLocation | () | Vec3 | Gets the current goal location of the agent. |
| updateCurrentWayPoint | (Vec3 **position**) | boolean | If the current waypoint has been reached, updates it to the next waypoint. |
| updateKnownVertices | (int[] **visibleNodes**) | void | Marks every node in **visibleNodes** as seen, thus usable, in the navmesh. |
| getUnkownNeighbours | (Vec3 **from**, HashSet<Integer> **blockedNodes**) | HashMap<Integer, Integer> | Returns all unknown nodes that are directly reachable from **from**. |
| getNextWayPoint | () | Vec3 | Returns the first waypoint on the agent's path. |
| getKnownVerticesById | () | Integer[] | Returns an array containing the ID's of all vertices that are known by the agent within this MentalMap. |
| getKnownVertices | () | boolean[] | Returns knownVertices. Which is a boolean array marking every vertex within the navmesh as either known (true) or unknown (false). |