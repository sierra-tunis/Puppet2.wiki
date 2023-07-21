# Puppet 2 wiki


## ---TUTORIAL---
### Game Objects

The majority of game functionality is handled by the GameObject class. The default behavior for a game object is no behavior. Custom behavior can be added by inheriting the GameObject class and overriding virtual functions. Most of these virtual functions are private or protected and the game engine is responsible for calling them when appropriate. These virtual functions can also be thought of as callbacks, and are named as such, using the prefix “on” to indicate when the function is called. For example “onCollision” will be called when the game engine detects a collision. callbacks are triggered within GameObject::update meaning all of one objects callbacks are handled before moving to the next object. For example if you have 2 objects, A and B, and both have onKeyDown and onCollision functions. Object A’s key function will be called, then object A’s collision function, then object B’a key function, then B’s collision function.

GameObject has several built in fields and methods. Among the built in fields are several containers which control certain callbacks. For example collision_pairs_ is a list of all relevant collisions to check for. These containers can be publicly modified with functions containing the “add” prefix. Most fields can be accessed read only using “get” prefixed functions.

### Graphics
### Connectors, Constraints & Collisions
### Debug
### Other