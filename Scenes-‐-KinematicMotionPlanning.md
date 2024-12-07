## Summary

Brom contains several `KinematicMotionPlanning` scenes. For each of these scenes, you can provide your favorite motion planning algorithm and the scene will automatically include your algorithm into the scene and simulate how that algorithm would perform in the scenario.

![A UR10e follows a kinematic motion plan in the Chemistry Lab scene.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/scenes/motion_planning/kinematic/Chem-Lab-Demo.gif)

## Example

TBD

## How it works?

In this section, we will first describe how a user should interact with the scene (i.e., how you should work with each scene). Then, we will describe what is happening internally with each scene.

### How you should use each scene?

The recommended method for using the motion planning scenes is to instantiate the scene and then insert your algorithm using the `easy_cast_and_build` method.

For example:
```python
scene = ShelfPlanningScene()

# Define your other stuff here...

# To build the scene, we only need to provide a planning function
# (can come from anywhere, not just a BaseRRTPlanner object)
diagram, diagram_context = scene.easy_cast_and_build(
    plan_function,
    with_watcher=True,
)
```

The `plan_function` variable is a function that:
- Receives as input
  - `q_start`: An initial joint configuration from which the plan must start.

### What is going on under the hood?

TBD

## FAQs

> What is Kinematic Motion Planning?

When we use the phrase Kinematic Motion Planning in Brom, we refer to a form of motion planning where we only take into account the robot's kinematics/poses and do not consider its dynamics. This simplification makes it easier to define some of the algorithms in Drake, but it is not completely realistic.

In a real robot, you would need to define your own controller to track the joint positions that we are using in Drake.