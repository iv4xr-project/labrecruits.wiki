*class in `agents.tactics`*

## Description

This static class will serve as a factory capable of generating tactics which can be used for goals.

Example:

```java
var moveTactic = TacticsFactory.move(new Vec3(0, 0, 0)); 
goal = goal.withTactic(moveTactic);
```

## Static Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| move | ([Vec3](Vec3) **destination**) | [Tactic](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return a tactic in which the agent will move to a given known position, only enabled if the agent knows its own position. |
| move | (String **objectId**) | [Tactic](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return a tactic in which the agent will move towards an object with a given id. This action is only enabled if the object with this id is present in the belief state. |  
| interact | (String **objectId**) | [Tactic](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method sends an interact command only if the agent is close enough. | 
| observe | ( ) | [Tactic](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return an observe tactic which will do nothing but receive an observation and update the agent. | 
| explore | ( ) | [Tactic](https://github.com/iv4xr-project/aplib/tree/master/src/main/java/nl/uu/cs/aplib/mainConcepts) | This method will return a tactic in which the agent will explore the world. | 
