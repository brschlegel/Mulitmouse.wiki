# Level
Levels are the minigame itself. Every minigame is its own class, inheriting level. Levels typically contain an instruction scene, main(game) scene, and a game over scene. Levels have an init function for initialization and an update function called every frame
# Scene
Scenes are a grouping of things on the screen, think scenes from unity. Scenes have an init delegate, ShapeStorage (list of objects), list of functimers, and a UIManager
# ShapeStorage
Place where objects are stored, also handles creating the objects themselves.
# MouseManager
Singleton that handles all the mice. Also stores them. This class handles deactivating, hiding and freezing mice, as well as teams
# FuncTimer
FuncTimers are an object that will call a function repeatedly with a linear delay
# Structure
Not sure if this is going to be a one-off feature, but there is support for making a complex RectBarrier in a spreadsheet and then loading it in. See the maze level for an example
