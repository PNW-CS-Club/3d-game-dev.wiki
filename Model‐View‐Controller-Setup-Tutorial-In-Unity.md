## What is the Model-View-Controller Setup

Model–view–controller (MVC) is a software architectural pattern commonly used for developing that divides the related program logic into three interconnected elements. These elements are:

* The model, the internal representations of information:

  * The model is a class representing the data portion of your object. This could be a player, inventory or an entire level.
* The view, the interface that presents information to and accepts it from the user
  * The view is a class representing the viewing portion tied to the model.
* The controller, the software linking the two.
  * The controller is a class that binds together both the Model and View. Controllers keep both Model and View in sync as well as drive interaction. The controller can listen for events from either partner and update accordingly.

Traditionally used for desktop graphical user interfaces, this pattern became popular for designing web applications. Popular programming languages have MVC frameworks that facilitate the implementation of the pattern.

## This is a Unity tutorial that includes the use of the Model-View-Controller setup, but also includes others.

https://learn.unity.com/tutorial/build-a-modular-codebase-with-mvc-and-mvp-programming-patterns-1?uv=6&projectId=67bc8deaedbc2a23a7389cab#

## This is more of an example of design patterns using the MVC concept with examples of code in C#.

https://riptutorial.com/unity3d/example/32513/model-view-controller--mvc--design-pattern