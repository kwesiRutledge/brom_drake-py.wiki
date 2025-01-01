![A UR10e follows a kinematic motion plan in the Chemistry Lab Production.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/productions/motion_planning/kinematic/Chem-Lab-Demo.gif)

# Example Productions

In case you want to "dive right in" to using `Production`s, we'll list a few here that you might find interesting/useful:
- [ShowMeThisModel Production](https://github.com/kwesiRutledge/brom_drake-py/wiki/Productions-%E2%80%90-ShowMeThisModel)
- [KinematicMotionPlanning Production](https://github.com/kwesiRutledge/brom_drake-py/wiki/Productions-%E2%80%90-KinematicMotionPlanning)

Read below for more details on what a `Scene` is and why you might want to use it!

# What is a `Production`?

### The short answer
A `Production` is meant to evoke the language of the theatre. You can add a cast to your production (most cast members will not need to be specified). The only cast member you need to add is the **algorithm you want to test**.

Once you add this cast member (and the supporting cast), then simulate the scene (using Drake's normal `Simulator` object) and enjoy the show!

### The long answer

Brom's `Production`s were created after noticing a frustrating part of robot simulation:  In most cases, we start to use a robot simulation to test a *specific algorithm*.

For example, we might want to test a new motion planning algorithm. In order to test that algorithm, however, we are asked to build a ton of OTHER things in the simulated world, including:
- A robot model,
- A set of objects to populate the world,
- A joint controller, and
- A finite state machine to start and begin tracking the motion plan.

Brom's `Production`s attempt to solve this problem. For example, the motion planning productions can:
- Pre-populate the world with a robot and several objects/obstacles,
- Introduce a reasonable tracking controller for you to use, and
- Build in a simple finite state machine to direct the system.

Then the `Production` will wait for you to add your planning algorithm using the `fill_role` method. From there, you can simulate the scene!

In more concrete terms, by doing the following operations you can simulate the scene:
1. Create your Production (e.g., `production = ChemLab1()`)
2. Add the supporting cast (e.g., `production.add_supporting_cast()`)
3. Add YOUR roles (e.g., use `production.add_main_cast()` or `production.fill_role()`)
4. Build the production (e.g., use `self.build_production()`)
5. Create a Drake simulator for the production (e.g., use `simulator = Simulator(diagram, diagram_context)`)
6. Use your own approach to run the simulator (one way is to use `simulator.AdvanceTo(desired_end_time)`)

To give you a taste of what a`Production` can be, we include many examples for how to use the scenes in the [examples](https://github.com/kwesiRutledge/brom_drake-py/tree/main/examples) directory.

# Types of Productions

There are several "types" of productions. The "type" of productions usually just corresponds to the base class that the scene is based on.

For example, `ShelfPlanning1` is based on the `KinematicMotionPlanningProduction` class. You can verify this by looking at the code:
```python
class ShelfPlanning1(KinematicMotionPlanningProduction):
    def __init__( ... ):

```

Importantly: **For ALL productions of a given type, you can provide the same component/algorithm and it should produce a reasonable simulation.** This is the power of organizing the `Production`s into different "types." 

For example, **you can use the same RRT-planner block in ALL motion planning `Production`s** and it should (eventually) solve your planning problem without having to rewrite any of your code.

# Making Your Own `Production`

`Production`s were designed with the open source community in mind. We welcome anyone to build their own `Production` for their own purposes.

If you are interested in doing so, then find the `Production` that seems most like what you want to do (for example, the `ShelfPlanning1`). 

In Brom's source code, you should be able to see the base class that it uses for its definition. For `ShelfPlanning1`, this base class is the `KinematicMotionPlanningProduction`. Within this base class, you will typically find a number of methods that contain a line with `NotImplementedError`. These functions are meant for you to define for your own `Production` when creating a new one.

Another rule of thumb that you can use when creating your own `Production` is the following: Look at how the code is organized for Brom's built-in `Production`s and copy that structure as much as possible to get your own desired results.

(To be improved later...)