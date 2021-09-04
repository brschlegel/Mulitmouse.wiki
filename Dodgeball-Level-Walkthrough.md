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
    Scene* instructions = new Scene(standardGravity, "instructions");
    instructions->buildInstructionScene("DodgeBall", "In Dodgeball there is a red team and a blue team...","Dodgeball");
    scenes["instructions"] = instructions;