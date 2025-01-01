## Summary

Brom contains several `KinematicMotionPlanning` Productions. For each of these `Production`s, you can provide your favorite motion planning algorithm and the scene will automatically include your algorithm into the `Production` and simulate how that algorithm would perform in the scenario.

![A UR10e follows a kinematic motion plan in the Chemistry Lab production.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/productions/motion_planning/kinematic/Chem-Lab-Demo.gif)

## Example

TBD

## How it works?

In this section, we will first describe how a user should interact with the production (i.e., how you should work with each production). Then, we will describe what is happening internally with each production.

### How should _I_ use each `Production`?

The recommended method for using the motion planning scenes is to instantiate the `Production` and then insert your algorithm using the `easy_cast_and_build` method.

For example:
```python
production = ShelfPlanning1()

# Define your other stuff here...

# To build the production, we only need to provide a planning function
# (can come from anywhere, not just a BaseRRTPlanner object)
diagram, diagram_context = scene.easy_cast_and_build(
    plan_function,
    with_watcher=True,
)
```

The `plan_function` value is a function that:
- Receives as input
  - `q_start`: An initial joint configuration from which the plan must start,
  - `q_goal`: The goal joint configuration from which the robot must go, and
  - `collision_checking_algorithm`: The collision checking algorithm will be used as follows `collision_checking_algorithm(q)=in_collision_or_not`. It returns a boolean which describes whether or not a given configuration is in collision with the environment.
- Returns as output:
  - `plan`: A `networkx.Digraph` or `numpy` array (coming soon!) describing the sequence of configurations that will reach from start to goal.
  - `found_path`: A boolean describing whether or not a path was found between the two configurations.

You can make the `plan_function` using any library you want. It doesn't need to be made using `drake` components at all, if you don't want it to be. 😄 

The optional argument, `with_watcher`, is a flag which tells the system whether or not to add a `DiagramWatcher` to the `Production`. For more information about the `DiagramWatcher`, see [this page](https://github.com/kwesiRutledge/brom_drake-py/wiki/DiagramWatcher).

### What is going on under the hood?

TBD

## FAQs

> What is Kinematic Motion Planning?

When we use the phrase Kinematic Motion Planning in Brom, we refer to a form of motion planning where we only take into account the robot's kinematics/poses and do not consider its dynamics. This simplification makes it easier to define some of the algorithms in Drake, but it is not completely realistic.

In a real robot, you would need to define your own controller to track the joint positions that we are using in Drake.