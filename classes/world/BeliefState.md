*class in `world`*

## Description

Stores agent knowledge of the agent itself, the entities it has observed, what parts of the world map have been explored and its current movement goals. A beliefstate builds up beliefs based on [Observations](../wiki/Observation) which contain information about which entities and navmesh indices were seen.

## Inherited Properties/Methods

Extends StateWithMessenger.

## Constructors
| Arguments | Description |
| ------ | ------ |
| () | Creates an empty beliefstate. |
| (String **id**, [GymEnvironment](../wiki/GymEnvironment) **env**) | Creates a new beliefstate with a specified agent ID, and sets the environment to **env**. |

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| id | String | The ID of the agent to which this beliefstate belongs to. | 
| position | Vec3 | The agent's current position. |
| velocity | Vec3 | The agent's current velocity. |
| mentalMap | [MentalMap](../wiki/MentalMap) | The agent's MentalMap. |
| lastUpdated | int | The last tick in which this beliefstate was updated. |
| didNothingPreviousTurn | boolean | Whether the last turn the agent made was a doNothing [AgentCommand](../wiki/AgentCommand) | 
| blockedNodes | HashSet<Integer> | Keeps track of which nodes are blocked and should not be used for pathfinding. |
| receivedPing | Boolean | Whether the agent has an unhandled ping. |

## Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| navigateForce | (Vec3 **goal**) | Vec3[] | Invokes the [MentalMap](../wiki/MentalMap) **mentalMap** to find a path. |
| navigate | (Vec3 **goal**) | Vec3[] | Invokes the [MentalMap](../wiki/MentalMap) **mentalMap** to find a path, unless it already has a path towards it. |
| getGoalLocation | () | Vec3 | Gets the goal location of the agent. |
| getNextWayPoint | () | Vec3 | Gets the next waypoint coordinate from the calculated path. |
| markObservation | ([Observation](../wiki/Observation) **observation**) | void | Update the agent's belief state with new information from the environment, contained in **observation**. |
| getUnknownNeighbourClosestTo | (Vec3 **startPosition**, Vec3 **targetPosition**) | Vec3 | Uses [**mentalMap**](../wiki/MentalMap)'s getUnknownNeighbourClosestTo function to find the closest unknown node from **startPosition**. |
| canInteract | (String **id**) | boolean | Returns whether or not the agent can interact with the object known as **id**. |
| entityIsUpToDate | (String **id**) | boolean | Returns whether the entity specified by **id** was updated along with the lastUpdated property |
| withinRange | (Vec3 **destination**) | boolean | Returns whether or not **destination** has been reached by checking if the distance from the agent is within a range of 0.4 |
| withinRange | (String **id**) | boolean | Returns whether or not the object specified by **id** has been reached by checking if the distance from the agent is within a range of 0.4 |
| toString | () | String | Creates a String to represent this BeliefState, and returns it. Handy for debugging. |
| env | () | GymEnvironment | Calls super.env, super being APLIB's [SimpleState](http://www.staff.science.uu.nl/~prase101/research/projects/iv4xr/aplib/apidocs/nl/uu/cs/aplib/mainConcepts/SimpleState.html), and casts it to a GymEnvironment, and returns it. |
| setEnvironment | (Environment **e**) | BeliefState | Calls super.setEnvironment(**e**), super being APLIB's [SimpleState](http://www.staff.science.uu.nl/~prase101/research/projects/iv4xr/aplib/apidocs/nl/uu/cs/aplib/mainConcepts/SimpleState.html), sets mentalMap to a new [MentalMap](../wiki/MentalMap), with **e**'s pathfinder, and returns this. |
| updateState | () | void | Calls super.updateState, super being APLIB's [SimpleState](http://www.staff.science.uu.nl/~prase101/research/projects/iv4xr/aplib/apidocs/nl/uu/cs/aplib/mainConcepts/SimpleState.html). |
| getAllEntities |
| getAllDynamicEntities |
| getAllInteractiveEntities |
| getNodesBlockedByEntity |
| entityExists | 
| dynamicEntityExists |
| interactiveEntityExists |
| getEntity |
| getInteractiveEntity |
| getDynamicEntity |
| evaluateEntity |
| evaluateInteractiveEntity |
| evaluateDynamicEntity |
