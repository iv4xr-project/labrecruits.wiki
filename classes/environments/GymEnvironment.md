*class in `environments`*

## Description

The Gym implementation of JsonEnvironment using SocketEnvironment.
It is used by Agents to send commands and receive observations.

## Constructors
| Arguments | Description |
| ------ | ------ |
| ([EnvironmentConfig](../wiki/EnvironmentConfig) **config**) | Creates a new GymEnvironment, and configures it according to **config**. |
| () | A constructor for if the game is already running and configured. |

## Inherited Properties/Methods

Extends [SocketEnvironment](../wiki/SocketEnvironment).

## Properties
| Name | Type | Description | 
| ------ | ------ | ------ | 
| **pathFinder** | Pathfinder | The pathfinder used. |

## Methods
| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| moveToward | ([Beliefstate](../wiki/Beliefstate) **b**, Vec3 **target**) | [Observation](../wiki/Observation) | Calls moveToward with the same arguments, and false as 3rd argument. |
| moveToward | ([Beliefstate](../wiki/Beliefstate) **b**, Vec3 **target**, boolean **jump** | [Observation](../wiki/Observation) | Creates and sends a move toward [AgentCommand](../wiki/AgentCommand) for the agent in **b**, to move towards **target**. Returns a new observation of the agent in **b**. |
| doNothing | ([Beliefstate](../wiki/Beliefstate) **b**) | [Observation](../wiki/Observation) | Sends a do nothing [AgentCommand](../wiki/AgentCommand) for the agent in **b**, and returns its new observation. |
| interactWith | ([Beliefstate](../wiki/Beliefstate) **b**, String **target**) | [Observation](../wiki/Observation) | Sends an [AgentCommand](../wiki/AgentCommand) to interact with **target**, for the agent in **b**. Returns that agent's new observation. |
| startSimulation | () | Boolean | Presses the play button in the Unity lab program. Returns true if everything went successfully. |
| pauseSimulation | () | Boolean | Presses the pause button in the Unity lab program. Returns true if everything went successfully. |