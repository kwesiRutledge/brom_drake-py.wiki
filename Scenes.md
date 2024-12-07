![A UR10e follows a kinematic motion plan in the Chemistry Lab scene.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/scenes/motion_planning/kinematic/Chem-Lab-Demo.gif)

# Example Scenes

In case you want to "dive right in" to using scenes, we'll list a few here that you might find interesting/useful:
- [ShowMeThisModel Scene](https://github.com/kwesiRutledge/brom_drake-py/wiki/Scenes-%E2%80%90-ShowMeThisModel)
- [KinematicMotionPlanning Scenes](https://github.com/kwesiRutledge/brom_drake-py/wiki/Scenes-%E2%80%90-KinematicMotionPlanning)

Read below for more details on what a `Scene` is and why you might want to use it!

# What is a `Scene`?

### The short answer
A scene is a partially-built diagram in Drake. We include most of the hard/esoteric parts of the diagram into the scene for you, so that you only need to write the part of the simulation that you want to test. 

Consider [this example](https://github.com/kwesiRutledge/brom_drake-py/blob/main/examples/scenes/motion_planning/offline/shelf/shelf1.py) of how to use a scene. For this type of scene (a `KinematicMotionPlanning` scene), you only need to provide a motion planning algorithm to the scene and it will populate your simulation with:
- A robot,
- Obstacles,
- Start and end poses,
- Simple Kinematic Control Algorithms,
- And more...

But you don't need to worry about that. Just provide your planning algorithm! :)

### The long answer

Brom's `Scene`s were created after noticing a frustrating part of robot simulation:  In most cases, we start to use a robot simulation to test a *specific algorithm*.

For example, we might want to test a new motion planning algorithm. In order to test that algorithm, however, we are asked to build a ton of OTHER things in the simulated world, including:
- A robot model,
- A set of objects to populate the world,
- A joint controller, and
- A finite state machine to start and begin tracking the motion plan.

Brom's `Scene`s attempt to solve this problem. For the motion planning scenes, they will:
- Pre-populate the world with a robot and several objects,
- Introduce a reasonable tracking controller for you to use, and
- Build in a simple finite state machine to direct the system.

To give you a taste of what a Scene can be, we include many examples for how to use the scenes in the `examples` directory.

# Types of Scenes

There are several "types" of scenes. The "type" of scene usually just corresponds to the base class that the scene is based on.

For example, the `ShelfPlanningScene` is based on the `KinematicMotionPlanningScene` class. You can verify this by looking at the code:
```python
class ShelfPlanningScene(KinematicMotionPlanningScene):
    def __init__( ... ):

```

For ALL scenes of a given type, you can provide the same component/algorithm and it should produce a reasonable simulation. This is the power of organizing the simulations into different "types." 

For example, you can use the same RRT-planner block in ALL motion planning scenes and it should (eventually) solve your planning problem without having to rewrite any of your code.

# Making Your Own Scene

Scenes were designed with the open source community in mind. We welcome anyone to build their own scene for their own purposes.

If you are interested in doing so, then find the scene that seems most like what you want to do (e.g., the `ShelfPlanningScene`). 

In Brom's source code, you should be able to see the base class that it uses for its definition. For the `ShelfPlanningScene`, this base class is the `KinematicMotionPlanningScene`. Within this base class, you will typically find a number of methods that contain a line with `NotImplementedError`. These functions are meant for you to define for your own scene when creating a new one.

Another rule of thumb that you can use when creating your own scene is the following: Look at how the code is organized for Brom's built-in scenes and copy that structure as much as possible to get your own desired results.

(To be improved later...)