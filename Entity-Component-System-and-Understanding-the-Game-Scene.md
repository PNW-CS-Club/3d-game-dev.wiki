# Entity Component System
Our project will be using Unity's ECS. Watch this video for a quick explanation:
[Entity Component System Overview in 7 Minutes](https://youtu.be/2rW7ALyHaas?si=B5jHIexBCqYRrJxd)

In summary, an entity such as a player has components that are attached to the entity. 
* These components represent features such as position, rotation, physics, etc. 
* Components can be mixed and matched to create unique entities. 
* Components are strictly for holding data, they have no methods
* Methods are stored in systems and can access or modify data in components
* Systems iterate through entities with their required component and perform their functionality based on the data stored in the component

This architecture makes components small. The data needed to move an object becomes position, direction, and speed. This is much smaller than attaching the [Transform](https://docs.unity3d.com/6000.2/Documentation/ScriptReference/Transform.html) class to an object that needs to move.

Create generic systems that can be used by entities with the appropriate components.

# The Game Scene
The **GameScene** is a foundational container for game content including managers, global systems, and initial game state.  
The environment cannot be modified from the **GameScene**.  
Clicking on an object in the scene will give the inspector comment: "This Entity only exists at runtime".  
This is because all of the objects are in the **GameSubScene**.  
At runtime, the **GameSubScene** asset will be converted into an entity-only representation for use in the Entity Component System (ECS). This process is also called [**Entity Baking**](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/baking-overview.html).  

**Entity Baking**: a process in Unity that transforms GameObject data in the Unity Editor (authoring data) into entities written to entity scenes (runtime data)

## Modifying the Environment
The **GameSubScene** has an _Environment_Prefab_ containing many of the basic terrain prefabs found in _Assets > Prefabs > Environment_.  
If changes are made to the sub scene, reload the main scene or weird behavior may occur.