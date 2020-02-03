*class in `agents.commands`*

## Description

This class does not have a constructor. Use the static methods to generate a valid [AgentCommand](../../agents/commands/AgentCommand).

Example:

```java
String agentId = "agent0";
var command = AgentCommand.doNothing(agentId);
```

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| agentId | String | The Id of the agent that invokes the action. | 
| targetId | String | The Id of the target of the action (in most cases this id is equal to the agentId). | 
| cmd | [AgentCommandType](../../agents/commands/AgentCommandType) | Enum that describes the concrete action performed by the agent. | 
| arg | Object | Required argument that is used to perform the defined [AgentCommandType](../../agents/commands/AgentCommandType). In the case of [doNothing](../../agents/commands/AgentCommand#Static-Methods) this argument is `null` and in the case of [moveToward](../../agents/commands/AgentCommand#Static-Methods) this argument is a [Vec3](../../util/Vec3). | 

## Static Methods

| Name | Arguments | Return Type| Description |
| ------ | ------ | ------ | ------ |
| doNothing | (String **agentId**) |[AgentCommand](../../agents/commands/AgentCommand) | This method takes an **agentId** and creates an [AgentCommand](../../agents/commands/AgentCommand) that will make the agent do nothing. This command is often used to just observe the environment. |
| moveToward | (String **agentId**, [Vec3](../../util/Vec3) **destination**) | [AgentCommand](../../agents/commands/AgentCommand) | This method takes an **agentId** and a **destination** and creates an [AgentCommand](../../agents/commands/AgentCommand) that will make the agent do one step in the direction of that **destination**. This command is used to move the agent around. | 
| interact | (String **agentId**, String **targetId**) | [AgentCommand](../../agents/commands/AgentCommand) | This method takes an **agentId** and a **targetId** and creates an [AgentCommand](../../agents/commands/AgentCommand) that will make the agent trigger that target. This command could be used to press a button. | 
