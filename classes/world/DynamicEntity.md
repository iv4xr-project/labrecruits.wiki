*class in `world`*

## Description

This class represents a dynamic object in the world.

## Inherited Properties/Methods

Extends [Entity](Entity).

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| velocity | Vec3 | The velocity of the entity. | 

## Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| update | (Entity **e**) | boolean | Updates the position of the entity. |
| toString | () | String | This method returns the DynamicEntity as a string in the format "[{type}, {tag}({id}), pos:{position}, property:{property}]", where property may be omitted if property is an empty string. | 
| equals | Object **other** | boolean | This method takes an Object **other** and returns true if other equals this DynamicEntity, and otherwise returns false. |