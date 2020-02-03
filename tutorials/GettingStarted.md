## TestServer
**Optional**: If you do not want to open the game manually, it is also possible to run the game from within the java code. This will come in handy when you plan to run a lot of tests. You do not need to link the GymEnvironment with the server within your code in any way, as it will automatically connect through the socket.
Make sure to create the GymEnvironment after setting up the server.

##### Installation folder:
* Windows: ```\Program Files\MuscleAI\LabRecruits.exe```
* MacOS : ```/Applications/LabRecruits.app```
```java
// Create the server
LabRecruitsTestServer server = new LabRecruitsTestServer(true); // use graphics
```

##### Redirect the path:
It is also possible to redirect the path while creating the server.
```java
// Create the server
LabRecruitsTestServer server = new LabRecruitsTestServer(
		true,	// use graphics
		System.getProperty("user.home") + "/Documents/LabRecruits.exe" // redirect
);
```

```java
GymEnvironment env = new GymEnvironment();

// Start the server (let's say that the level directory holds a CSV called "myLevel.csv")
boolean useGraphics = true;
server.start("myLevel", useGraphics);

// .. TESTS

// close the server
server.close();
```
A nice way to use the server would be to control the server with use of the @Before and @After annotation:
```java
private static LabRecruitsTestServer server;

@BeforeAll
static void start() {
	server = new LabRecruitsTestServer(
		true,	// use graphics
		System.getProperty("user.home") + "/Documents/LabRecruits.exe" // redirect
	);
	// the server runs on a seperate thread, so wait for the game to fully load
	server.waitForGameToLoad();
}

@AfterAll
static void close() {
	server.close();
}

@Test
public void myLevelTest() {
	GymEnvironment gym = ..

	// .. TESTS

}
```

## GymEnvironment
Setting up an enviroment that can be attached to an agent.
```java
// Set up the environment
GymEnvironment env = new GymEnvironment();

// Optional: The JsonLogger will write all commands sent to the environment to the console
env.registerInstrumenter(new JsonLoggerInstrument()).turnOnDebugInstrumentation();
```
**Example:** using the moveToward method from GymEnvironment.
```java
Vec3 destination = new Vec3(0, 0, 0);
Tactic move = action("Move")
	.do1((BeliefState belief) -> {
			// invoke a move that returns an observation
			Observation obs = belief.env().move(belief, destination); 
			// Mark the observation to update the belief of the agent
			belief.markObservation(obs);
			return belief;
		 }).lift();
```

## GymEnvironmentConfig
Create a configuration object that will be send to the game.

A GymEnvironment without a configuration (env1) will use the level currently loaded in the game. An environment configuration wthout a specified level will also
```java
// uses the currently loaded file in game
GymEnvironment env1 = new GymEnvironment(); 
// also uses the currently loaded file in game but replaces the seed
GymEnvironment env2 = new GymEnvironment(new EnvironmentConfiguration().replaceSeed(5)); 
// uses test.csv
GymEnvironment env2 = new GymEnvironment(new EnvironmentConfiguration("test"));
 // uses test.csv from another folder
GymEnvironment env2 = new GymEnvironment(new EnvironmentConfiguration("test", "/documents/levels/"));
```

## BeliefState
```java
// Create a new state with an ID and attach the GymEnvironment
// This ID will be linked to the ID in the CSV file
BeliefState state = new BeliefState("agent0", env);

// Create the agent
BasicAgent agent = new BasicAgent();
// The agent must specifically have an instance of BeliefState to navigate itself through the environment
agent.attachState(state);

// Simply create a goal by using the GoalStructureFactory
//
GoalStructure goal = GoalStructureFactory.reachPosition(new Vec3(1, 2, 3));
agent.setGoal(goal);
```

## More..
Let's create a world by [defining a level](Defining-a-level)!
