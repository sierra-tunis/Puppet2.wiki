# Puppet 2 wiki


## ---TUTORIAL---
### Game Objects

The majority of game functionality is handled by the GameObject class. The default behavior for a game object is no behavior. Custom behavior can be added by inheriting the GameObject class and overriding virtual functions. Most of these virtual functions are private or protected and the game engine is responsible for calling them when appropriate. These virtual functions can also be thought of as callbacks, and are named as such, using the prefix “on” to indicate when the function is called. For example “onCollision” will be called when the game engine detects a collision. callbacks are triggered within GameObject::update meaning all of one objects callbacks are handled before moving to the next object. For example if you have 2 objects, A and B, and both have onKeyDown and onCollision functions. Object A’s key function will be called, then object A’s collision function, then object B’a key function, then B’s collision function.

GameObject has several built in fields and methods. Among the built in fields are several containers which control certain callbacks. For example collision_pairs_ is a list of all relevant collisions to check for. These containers can be publicly modified with functions containing the “add” prefix. Most fields can be accessed read only using “get” prefixed functions.

### Graphics
### Connectors, Constraints & Collisions

Puppet comes with several classes which handle complex interactions and behaviors commonly required for game development. 

Connectors:
Connectors are used to physically attach one game object to another. Connectors can also have a state dependent offset from the base of the connector to the end. Puppet defines multiple types of connectors, but as most classes, they can be easily user defined by inheriting the ConnectorConstraint class. RotationJoint, PrismaticJoint, BallJoint, and OffsetConnector are self explanatory connectors. ConnectorChain is a variadic template class which defines a chain of connectors and, using templating, does not use memory to store the chain order (i.e. it is stored as a tuple of ConnectorConstraint references).

Constraints:
MotionConstraint is a class which handles constraints on a GameObject’s movement. Currently the only included MotionConstraint is NoCollideConstraint. Constraints can be defined by inheritance but only one function is strictly necessary to override, BreaksConstraint. This function must return true when a movement from old_tform to new_tform breaks the constraint and false otherwise. GameObjects have a motion constraint container and will trigger callbacks when they are broken (note it is possible to create. These callbacks are named using the prefix “onInvalid…”. Default game object.

Collisions:
Collisions are generally defined on a two argument template format, where the first argument is a “primary surface” and the second argument is the “secondary surface.” Concepts are used to enforce valid template arguments as not all surface types have defined collision checking with all other surface types. (e.g. a generic surface<3> cannot be collision checked with an ellipse, but can be collision checked with a mesh). 

### Debug
### Other