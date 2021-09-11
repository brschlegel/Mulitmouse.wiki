# Dodgeball Level
In this document we are going to do a quick guide to how its worked out in code. The level is complicated enough to show off some of the more difficult portions of the code, but simple enough that it shouldn't be too bad to understand

## Creating the Class and header file
Each level is its own class, inheriting from the base Level class. This gives you an update function, an init funciton, and a dictionary for scenes.
Declare these under public, and if you are going to want to use any objects outside of the constructor(Checking something in update for win conditions, initializing something, etc), then its nice to just name a pointer for it.
    <pre><code>Goal* runner; 
    MouseCage* leftCage;
    MouseCage* rightCage;</code></pre>
## Constructor
This is where the meat of the game development happens believe it or not. Most object have specific behaviors, so just setting them up and running works for alot of things
### Instructions Scene 
    Scene* instructions = new Scene(standardGravity, "instructions"); //new scene
    instructions->buildInstructionScene("DodgeBall", "In Dodgeball there is a red team and a blue team...","Dodgeball"); //Helper method
    scenes["instructions"] = instructions; //set scene into level
First we create the scene, giving it a normal gravity and a name. Then, because instructions scenes are pretty typical, we have a helper method for building them. Give it a Title, a descritption, and the filename of an image saved in images, then boom you are all set
### Construction Main Scene 
The main scene is the game scene, where all the action happens
    <pre><code>leftCage = main->shapes->buildCage(-7, 0, 4, 9, Color::getGreen());
    rightCage = main->shapes->buildCage(7, 0, 4, 9, Color::getBlue());
    runner = main->shapes->buildGoal(0, 0, .25, .25, Color::getBlue(), "Runner");</code></pre>
Here we assign the fields we declared in the header file. Remember, objects are stored by scene, so access shapes from the main scene
     <pre><code>main->frameScene();
    main->keyboardFunc = DodgeBallRunner;</code></pre>
Here we see another helper method. `FrameScene()` puts a border of RectBarriers around the outside of a scene. We also see assignment of the keyboard function. That keyboard function is stored in KeyboardFunction.cpp, and is used when you want to pick up keyboard input. In this case, that's the runner.
	 <pre><code>FuncTimer* spawnBall = new FuncTimer(5, -4, 10);
	spawnBall->del.BindLambda(\[main\]()
		{
			    main->shapes->AddBox(-6, 3, 1, Color::getRed(), .5, .5);
			    main->shapes->AddBox(6, 3, 1, Color::getBlue(), .5, .5);
		});
	spawnBall->callFunc();
	main->funcTimers.push_back(spawnBall);</code></pre>
Here we create a FuncTimer to start after 1 second, then repeat every 5 seconds. Then we assign the delegate to a lambda function. Lambda functions are tricky, and I don't even fully understand them. As a general rule, add the scene as the argument as that will likely be what you are changing in that function. We then call the function so that each side starts with a ball.
	<pre><code>main->initDel.BindLambda([this]()
		{
			leftCage->init();
			rightCage->init();
		});</code></pre>
Here we set the main scenes init function to make sure the cages are initialized before this runs. (We dont call this in the level init because that would set the mouse bounds in the instructions scene).
<pre><code>   scenes["main"] = main;
	currentScene = scenes["instructions"];</code></pre>
Here we assign the main scene to the level and set the first scene to instructions
<pre><code>   Scene* gameOver = new Scene(standardGravity, "gameOver");
	gameOver->buildGameOverScene("haha u lost");
	scenes["gameOver"] = gameOver;</pre></code>
Here very similarly to the instructions scene we set up the gameover scene
## Update
<pre><code>	Level::update();
	if (runner->score > 0)
	{
		MouseManager::getInstance()->resetBounds();
		currentScene = scenes["gameOver"];
	}</pre></code>
NOTE: Very important to call `Level::update()` so that you don't override the base functionality. After that its just a very simple check to see if anyone has hit the runner, if they have then switch scene to gameover
## Init
<pre><code>for (int i = 0; i < MouseManager::getInstance()->teams[0].size(); i++)
	{
		rightCage->AddMouse(MouseManager::getInstance()->teams[0][i]);
	}
	
	for (int i = 0; i < MouseManager::getInstance()->teams[1].size(); i++)
	{
		leftCage->AddMouse(MouseManager::getInstance()->teams[1][i]);
	}
	</code></pre> Both cages are given their mice
# Linking level to rest of game
First you need to add the name to the LevelName enum in GameObject.h. 
<pre><code>	LevelButton* dodgeball = main->shapes->buildLevelButton(-3, 4, 1.5f, .5f, Color::getRed(), LevelName::Dodgeball);
	activationConditions[dodgeball] = -2;
	main->ui.buildLabelInTrigger("Dodgeball", dodgeball);</code></pre>
 After that create a level button in LevelSelect's main scene. Activate conditions are a bit weird, but its about the number of mice needed to play the minigame. A negative signifies that its actually about teams, so -2 means that you need atleast 2 mice but you could have more, like 4. A 2, such as for pong, means the game is good for 2 players.
<br>
Include the header file of your class in LevelManager.h, then add this case to the switch statement in change level
<pre><code>case LevelName::Dodgeball:
		currentLevel = new DodgeballLevel();
		break;</code></pre>


