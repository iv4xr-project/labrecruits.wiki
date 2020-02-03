*class in `world`*

## Description
Observations are returned from the Lab environment every time an agent performs an [AgentCommand](../wiki/AgentCommand). They contain all information available to the respective agent at a time.

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| tick | int | The game tick the world was on when this observation was made. |
| agentID | String | The ID of the agent to which this observation belongs to. |
| agentPosition | Vec3 | The position of the agent. |
| velocity | Vec3 | The velocity of the agent. |
| entities | List<Entity> | A list of all entities by the agent this tick (decoration marked objects are excluded). |
| navMeshIndices | int[] | An array containing all indices of vertices seen by the agent this tick. |
| didNothing | boolean | Whether or not the agent did nothing as last action. |