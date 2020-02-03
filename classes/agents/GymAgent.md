*class in `agents`*

## Description

The gym agent, a different manner of representing an agent with connected information such as beliefstate etc. 

## Inherited Properties/Methods

Extends TestAgent.

## Constructors

| Arguments | Description |
| ------ | ------ |
| [BeliefState](BeliefState) **state** | Creates an agent without an id or role attached. |
| [BeliefState](BeliefState) **state**, String **id**, String **role** | Creates an agent with an id and role attached. |

## Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| success | () | boolean | This method returns true if the agent has successfully completed their goal, and false otherwise. |
| printStatus | () | void | This method prints the current status in regards to the completion of the agent's goals. | 
| refresh | () | void | Sends a "doNothing" command and waits for an observation. |
| getState | () | [BeliefState](BeliefState) | Returns the agent's [BeliefState](BeliefState). |
| env | () | [GymEnvironment](GymEnvironment) | Returns the environment in the agent's [BeliefState](BeliefState). |