We will give a walktrough on how to make and run multiple agents. For this we will follow the colorswitch agent example which will only move to a single button.

## How to make the agents
The agents are build on top of the [iv4xr aplib library](https://github.com/iv4xr-project/aplib). First of we need to define an environment.

### Define the agents
#### Define the environment
We will define the [environment](GymEnvironment). The following piece of code will load the CLRSWTCH level and turn on debug instruments.
```java
var gym = (GymEnvironment) new GymEnvironment(new EnvironmentConfig("CLRSWTCH"))
                                 .registerInstrumenter(new JsonLoggerInstrument())
                                 .turnOnDebugInstrumentation();
```

#### Define the first agent
Now we will make a [belief state](BeliefState). This beliefstate will contain all knowledge available to the agent.
```java
BeliefState state = new BeliefState().setEnvironment(gym);
```

Secondly we need make the [agent](GymAgent). We will give the agent its id and its role.
```java
GymAgent agent = new GymAgent(state, "0", "");
```

#### Define the purpose of the first agent

Now we need to give our agent purpose in BDI terms, we will give the agent a desire and an intent on how to satisfy that desire. We want our agent to activate button CB3 to turn on the colorscreen with the color red. After this is done the agent should send an message to the other agent to signal that it has activated the button. To do this we will use some of the predefined goals and their [tactics](TacticsFactory) from the [goalFactory](GoalFactory)

```java
//move to the red button and interact with it
GoalStructure g1 = GoalStructureFactory.reachAndInteract("CB3");
//send a ping to the other agent
GoalStructure g2 = GoalStructureFactory.sendPing("0", "1");
```

To finish of the first agent we need to bind the goal structures to the agent. Since we want to use the goals sequentially we will bind them using [SEQ](http://www.staff.science.uu.nl/~prase101/research/projects/iv4xr/aplib/apidocs/nl/uu/cs/aplib/AplibEDSL.html#SEQ(nl.uu.cs.aplib.mainConcepts.GoalStructure...)).

```java
//set the goals
agent.setGoal(SEQ(g1, g2));
```

#### Define the second agent
We will define the [agent](GymAgent) in a way similar to the first agent using the same [gym environment](GymEnvironment).
```java
BeliefState state = new BeliefState().setEnvironment(gym);
GymAgent agent = new GymAgent(state, "1", "");
```

#### Define the purpose of the second agent
We want our second agent to wait for the ping of the first agent. After this event it should check if the color screen turn red. We do this by defining a goal to wait for the ping.
```java
//wait for the ping to check the color screen
TestGoal t1 = new TestGoal("Wait for ping").toSolve((BeliefState b) -> {
    if(b.receivedPing){
        b.receivedPing = false; //reset the ping
        return true;
    }
    return false;
}).withTactic(
    TacticsFactory.receivePing()
);

```

On completion of this goal it should inspect the state of the colorscreen to see if it is red by the use of an [oracle](https://github.com/iv4xr-project/aplib/blob/master/src/main/java/eu/iv4xr/framework/mainConcepts/TestGoal.java). Then we will set this goal as the goal of the agent.

```java
String info = "Check if the color screen is red";
var g1 = t1.oracle(agent, (BeliefState b) -> assertTrue_("", info,
    b.getInteractiveEntityByName("CS1") != null && b.getInteractiveEntityByName("CS1").entity.tag.equals("CS 1 0 0")
)).lift();

//set the goals
agent.setGoal(SEQ(g1));
```

Last to make sure that we can read the result of this agent we need to add a [test data collector](https://github.com/iv4xr-project/aplib/blob/master/src/main/java/eu/iv4xr/framework/mainConcepts/TestDataCollector.java).

```java
var dataCollector = new TestDataCollector();
agent.setTestDataCollector(dataCollector);
```

## Setup

Now that the first two [agents](GymAgent) are done we need to add a [communication node](https://github.com/iv4xr-project/aplib/blob/master/src/main/java/nl/uu/cs/aplib/multiAgentSupport/ComNode.java) to allow for communication. Furthermore we will add the agents to a list for ease of use and register each agent to the communication node.

```java
//Create a communication node
ComNode communication = new ComNode();
//Store and register the agents
QArrayList<GymAgent> agents = new QArrayList<>(new GymAgent[] {
        (GymAgent)createButtonPressAgent(gym).registerTo(communication), //The first agent
        (GymAgent)createColorScreenCheckAgent(gym).registerTo(communication) //The second agent
});
```

We can now start the simulation in the Lab Recruits environment.

```java
// press play in Unity
if (! gym.startSimulation())
    throw new InterruptedException("Unity refuses to start the Simulation!");
```

Now we need to update each of the agents every certain amount of time, we do this as long as the agent is not yet done.

```java
int tick = 0;
// run the agent until it solves its goal:
while (!agents.allTrue(GymAgent::success)){

    System.out.println(PrintColor.GREEN("TICK " + tick + ":"));

    // only updates in progress
    for(var agent : agents.where(agent -> !agent.success())){
        agent.update();
        if(agent.success()){
            agent.printStatus();
        }
    }
    Thread.sleep(30);
    tick++;
}
```

After the run we can inspect the oracle of the second agent to inspect if the environment was correct.
```java
//check that no verdict failed
assertEquals(0, agents.get(1).getTestDataCollector().getNumberOfFailVerdictsSeen());

//check if all verdicts succeeded
assertEquals(1, agents.get(1).getTestDataCollector().getNumberOfPassVerdictsSeen());
```