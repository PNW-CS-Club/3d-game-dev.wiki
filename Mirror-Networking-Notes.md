Mirror Docs: https://mirror-networking.gitbook.io/docs/manual/general

## General Networking Info
Networked objects are those which move or change during gameplay.  
A networked game object has a _Network Identity_ component.  
The _Network Identity_ component is the starting point for synchronization and allows the Network Manager to sync the creation and destruction of the game object. _Network Identity_ does not specify which properties should be synchronized.  
Examples of properties that could be synchronized:
* Position and rotation of moving objects
* Animation state of an animated game object
* The value of a variable, time left in the game, and player stamina

## General Mirror Info
Mirror uses server authority - single game instance that is defined as the server. Server is responsible for running the main simulation and managing all aspects of running the networked game. 


## [Non-Player GameObjects](https://mirror-networking.gitbook.io/docs/manual/guides/gameobjects)
The synchronized creation and destruction of networked game objects is managed by the _NetworkManager_ and is known as spawning.  
The _Network Transform_ component should be used to sync position and rotation of game objects.  
The _Network Animator_ component should be used to sync the animation of game objects.  
To sync other properties of networked game objects use scripting. 

## [Player Game Objects](https://mirror-networking.gitbook.io/docs/manual/guides/gameobjects/player-gameobjects)
Mirror handles player game objects differently to non-player game objects. 
Unity associates one player game object for each person playing the game, and routes networking commands to that individual game object. A player cannot invoke a command on another player's game object, only their own. 

The NetworkBehaviour class has a property called _isLocalPlayer_. On each client's player game object, Mirror sets that property to true on the NetworkedBehavior script, and invokes the OnStartLocalPlayer() callback. Only the player game object that is "yours" has the _isLocalPlayer_ flag set. 
Usually, you should set this flag in script to determine whether to process input, whether to make the camera track the game object, or do any other client-side things that should only occur for the player belonging to that client.

Player game objects represent the player on the server
* Have the ability to run commands from the player's client
  - These commands are secure client-to-server remote procedure calls (RPCs)

In this server-authoritative system other non-player server-side game objects cannot receive commands directly from client-side game objects. By routing all incoming commands from users through the player game object, we can ensure that these messages come from the right place, the right client, and can be handled in a central location.

The Network Manager adds a player every time a client connects to the server. 
* Automatic player creation can be disabled by unticking the Auto Create Player checkbox on the Network Manager component

## [Custom Character Spawning](https://mirror-networking.gitbook.io/docs/manual/guides/gameobjects/custom-character-spawning)
For character customization like picking colors or clothes.  
By default Mirror will instantiate the player for us which prevents customization.  

### Ready State
In addition to players, client connections also have a "ready" state.  

The host sends clients that are ready information about spawned game objects and state sync updates.  
When a client connects to the server it is not ready and will not be sent these updates.  

While in the non-ready state the client can do things that don't require real-time interactions, such as loading scenes, or customizing settings.  
When a client finishes its pre-game work, and all its assets are loaded, it can call `NetworkClient.Ready` to enter the "ready" state.  
Adding a player with `NetworkServer.AddPlayerForConnection` also puts the client into the ready state if it is not already in that state.  

Clients can send and receive network messages without being ready, which also means they can do so without an active player game object.  
A client at a menu or selection screen can connect to the game and interact with it, even without a player game object.

### Switching Players
Use `NetworkServer.ReplacePlayerForConnection` to replace the player game object for a connection.
* useful for restricting commands that players can issue at certain times, like in a pregame room screen.
* Takes the same arguments as `AddPlayerForConnection` but allows there to already be a player for that connection.  

The old player game object does not have to be destroyed.  
The `NetworkRoomManager` uses this technique to switch from the `NetworkRoomPlayer` game object to a game play player game object when all the players in the room are ready.  

Can also use `ReplacePlayerForConnection` to respawn a player or change the object that represents the player. 
* In some cases, it is better to disable a game object and reset its game attributes on respawn.  

If the player game object for a connection is destroyed, then that client cannot execute commands but they can still send network messages.  
To use `ReplacePlayerForConnection` you must have the `NetworkConnection` game object for the player's client to establish the relationship between the game object and the client. This is usually the property `connectionToClient` on the `NetworkBehavior` class, but if the old player has already been destroyed, it might not be readily available.

To find connections:
* If using `NetworkRoomManager`: Room players are available in `roomSlots`
* `NetworkServer` has lists of `connections`