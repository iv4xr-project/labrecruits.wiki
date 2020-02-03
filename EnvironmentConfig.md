*class in `environments`*

## Description

Configurations that are used to pass settings to the lab environment.

## Constructors
| Arguments | Description |
| ------ | ------ |
| () | Creates a new EnvironmentConfig with default settings, and no level specified. |
| (String levelName) | Creates a new EnvironmentConfig with default settings, and loads the specified level. |
| (String levelName, String levelFolder) | Creates a new EnvironmentConfig with default settings, uses a level at the specified path, with the specified name. |

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| seed | int | A seed on which all random number generation is based. |
| level_path | String | The file path where the levels can be found. Empty by default. |
| level_name | String | The level file name, of a level located in the folder specified by level_path. Empty by default |
| agent_speed | float | How much an agent can move per tick. Movement multiplier. |
| npc_speed | float | How much an npc can move per tick. Movement multiplier. |
| jump_force | float | With how much force the agent can jump. |
| view_distance | float | The maximum range at which objects and navmesh indices are added to [Observations](../wiki/Observation). |
| light_intensity | float | Intensity of light. |
| add_links | ArrayList<Tuple<String, String>> | A list of links between buttons and doors that should be added. |
| remove_links | ArrayList<Tuple<String, String>> | A list of links between buttons and doors that will be removed after the added links are added. |

## Transient Properties

| Name | Type | Description | 
| ------ | ------ | ------ |
| host | String | The IP of the gym-hosting application ("localhost" by default).
| port | int | the port used to communicate with the gym-hosting application (8053 by default).

## Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| replaceSeed | (int **seed**) | EnvironmentConfig | Sets the seed of this EnvironmentConfig, and returns this. |
| replaceNPCMovementSpeed | (float **arg**) | EnvironmentConfig | Sets the npc_speed of this EnvironmentConfig, and returns this. |
| replaceAgentMovementSpeed | (float **arg**) | EnvironmentConfig | Sets the agent_speed of this EnvironmentConfig, and returns this. |
| replaceJumpForce | (float **arg**) | EnvironmentConfig | Sets the jump_force of this EnvironmentConfig, and returns this. |
| replaceAgentViewDistance | (float **arg**) | EnvironmentConfig | Sets the view_distance of this EnvironmentConfig, and returns this. |
| replaceLightIntensity | (float **arg**) | EnvironmentConfig | Sets the light_intensity of this EnvironmentConfig, and returns this. |
| addLink | (Tuple<String, String> **link**) | EnvironmentConfig | Adds a link to add_links and returns this. |
| addLinks | (Tuple<String, String> ... **link**) | EnvironmentConfig | Adds links to add_links and returns this. |
| removeLink | (Tuple<String, String> **link**) | EnvironmentConfig | Adds a link to remove_links and returns this. |
| removeLinks | (Tuple<String, String> ... **link**) | EnvironmentConfig | Adds links to remove_links and returns this. |