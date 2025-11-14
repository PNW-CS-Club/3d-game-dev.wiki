## Agenda
### Previous Meeting Discussion
* Reviewed the character controller
* Went over how to refine a material
* Went over how get a texture from sites and use them in material creation
  * Sites are pinned in the discord
* Went over maze generation code
### This Meeting Discussion
* Went over new textures
* Went over the current character controller
* Went over collision on the player character aka capsule as well as how the player sees the character model in first person
* Went over how to edit colliders
* Need to create a mesh/collider that stops the player from falling down when standing stationary on stairs
  * Possibly make it kinematic which stops the object from using Unity's physics engine and allows you to use your own, which could be helpful to put our own collider on it for custom physics
* Went over the maze generation algorithm
  * May shift over to doing a few predetermined chunks of the maze and use an algorithm to choose which one to use
* Decided to do level design on a linear path but with the function of using an algorithm to put predefined level chunks together so not every play through by a player is the same
  * Hallways in between for transition between chunks
* Gas should be making players move forward with some type of audible alarm signaling to the player how long they have left


## Action Items
* Everyone should continue working on what they were already working on plus start working on at least one level. It doesn't have to be fully finished and furnished including textures, but at least something.
* Need to look at AI pathing
* Can make the UI for the Start Menu, just not the functionality
Work on the camera for players and how they see each other in game
* Start developing some items in blender, things like keys for the maze gates