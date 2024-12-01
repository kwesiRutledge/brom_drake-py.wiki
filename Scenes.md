# Example Scenes

In case you want to "dive right in" to using scenes, we'll list a few here that you might find interesting/useful:
- [ShowMeThisModel Scene](https://github.com/kwesiRutledge/brom_drake-py/wiki/Scenes-%E2%80%90-ShowMeThisModel)
- [KinematicMotionPlanning Scenes](https://github.com/kwesiRutledge/brom_drake-py/wiki/Scenes-%E2%80%90-KinematicMotionPlanning)

Read below for more details on what a `Scene` is and why you might want to use it!

# What is a `Scene`?

### The short answer
A scene is a partially-built diagram in Drake. We include most of the hard/esoteric parts of the diagram into the scene for you, so that you only need to write the part of the simulation that you want to test. 

See [this example](https://github.com/kwesiRutledge/brom_drake-py/blob/main/examples/scenes/motion_planning/offline/shelf/shelf1.py) to learn how you can provide one algorithm to a specific Brom's scenes and how Brom will wrap a simulation around that algorithm.

### The long answer

Brom's `Scene`s were created after noticing a frustrating part of robot simulation:  In most cases, we start to use a robot simulation to test a *specific algorithm*.

For example, we might want to test a new motion planning algorithm. In order to test that algorithm, however, we are asked to build a ton of OTHER things in the simulated world, including:
- A robot model,
- A set of objects to populate the world,
- A joint controllers, and
- A finite state machine to start and begin tracking the motion plan.

Brom's `Scene`s attempt to solve this problem. For the motion planning scenes, they will:
- Pre-populate the world with a robot and several objects,
- Introduce a reasonable tracking controller for you to use, and
- Build in a simple finite state machine to direct the system.

To give you a taste of what a Scene can be, we will list a few examples.