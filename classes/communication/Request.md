*class in `communication`*

# Request\<T\>

## Description

This class assures that the response from the [SocketEnvironment](SocketEnvironment) is of type \<T\>. The request is send by the [SocketEnvironment](../../references/environments/SocketEnvironment) in the method [getResponse](../../references/environments/SocketEnvironment#methods).

Example:

```java
GymEnvironment env = ...; // is a SocketEnvironment
Request req = Request.disconnect(); // standard disconnect request
boolean success = socketEnvironment.getResponse(req); // a Request always expects a response
```

## Properties

| Name | Type | Description | 
| ------ | ------ | ------ | 
| cmd | [RequestType](RequestType) | Type of the request. | 
| arg  | Object | Required object needed for this request. |  

## Static Methods

| Name | Arguments | Return Type | Description |
| ------ | ------ | ------ | ------ |
| gymEnvironmentInitialisation | ( ) | Request\<[GymInitialisation](../environments/GymEnvironment)\> | ... | 
| command | (AgentCommand **cmd**) | Request\<[Observation](../world/Observation)\> | This method takes an AgentCommand (which holds an action and agentId) and creates a request that results in an [Observation](../world/Observation). |
| pauseSimulation | ( ) | Request\<boolean\> | .. | 
| startSimulation | ( ) | Request\<boolean\> | .. | 
| pauseSimulation | ( ) | Request\<boolean\> | .. | 
| disconnect | ( ) | Request\<boolean\> | .. | 
