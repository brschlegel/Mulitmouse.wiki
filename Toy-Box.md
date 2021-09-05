# The Toy Box
These are your tools for making new minigames as it currently stands

## Box
The box is a physics object that can be picked up and tossed by mice. Used in Dodgeball and Juggling as balls, but also used in Pong as paddles and the pong balls. This is your physics object, you can modify boxes after the fact to ignore gravity, increase their mass

## RectBarrier
Physics object that doesn't move. This is your wall. Used in everything but juggling. 

## MouseCage
A MouseCage is a rectangle that takes a mouse or team of mice and restricts them to that area. NOTE: You must call init on the cages, as well as add their mice before the scene containing them starts

## Goal 
A goal is an object that deletes Boxes and keeps track of how many objects it deletes. So obviously used in Pong as the goals, also used in Juggling to determine when a box falls. Can be a general collision tracker, used as the runner in the dodgeball game to end the game when the runner gets hit.

## COMBox
Center of Mass box is a box that stays in the center of mass between how ever many mice are assigned to it. Teams must be set before scene is updated for the first time. Players can click increase their influence


## FuncTimers 
FuncTimers repeatedly call a function after a delay described linearlly. For example, Juggling spawns a new ball after 2 seconds in then every 5 seconds. Another functimer then drops the ball, set for after 3 seconds and then every 5 seconds.
