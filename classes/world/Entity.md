*class in `world`*

## Description

A representation of a game object in the Unity Lab.

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ |
| type | [EntityType](../wiki/EntityType) | The type of entity. |
| tag | String | The tag the object has within the Unity Lab. |
| id | String | The object identifier. |
| position | Vec3 | The position of this object. |
| lastUpdated | int | The tick in which this object was last updated. |
| property | String | Any additional information, such as a colorScreen's color. |

## Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| update | (Entity **e**) | boolean | update references rather than overwrite them, because there are a lot of lists that just contain references. |