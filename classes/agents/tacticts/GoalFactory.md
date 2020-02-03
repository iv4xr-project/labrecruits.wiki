*class in `commands.tactics`*

## Description

This static class will serve as a factory capable of generating goal structures which can be used by the agent.
These simple goals are created with help of [TacticsFactory](../../agents/tacticts/TacticsFactory).

Example:

```java
var goal = GoalFactory.reachPosition(new Vec3(0, 0, 0));
```

## Static Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| observePosition | ( ) | [GoalStructure](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will construct a goal structure in which the agent tries to figure out his position. |
| reachPosition | ([Vec3](../classes/Vec3) **destination**) | [GoalStructure](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will construct a goal structure in which the agent will move to a known position. |
| reachPositions | ([Vec3](../classes/Vec3) ...**destinations**) | [GoalStructure](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return a goal structure in which the agent will sequentially move along the goal positions. | 
| reachObject | (String **objectId**) | [GoalStructure](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will construct a goal structure in which the agent will move to a object with the given id. |
| reachObjects | (String ...**objectIds**) | [GoalStructure](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return a goal structure in which the agent will sequentially move along the goal id's. |
