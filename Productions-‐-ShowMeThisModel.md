Short Description | Showing Just The Model | Showing the Model's Collision Geometry
:-------------------------:|:-------------------------:|:-------------------------:
Easily "show" a robot or model in your Drake simulation using the `ShowMeThisModel` production! | ![Brom's ShowMeThisModel production shows a UR10e easily.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/productions/debug/show_me_this_model/show_me1.png) | ![Brom's ShowMeThisModel `Production` shows the collision geometry for a UR10e robot model.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/productions/debug/show_me_this_model/collision_geometries1.png)

This is a special scene that can be used for visualizing robots for you. You might find it helpful when debugging new robot models.

The value proposition for this scene goes like this: Give the scene,
1. your robot model and
2. a desirable joint positions for the model,
And it will give you an easy way to show that model in the Drake simulator.

## How it works?

The suggested method for using the `ShowMeThisModel` function is via a convenience function: `show_me_this_model_in_sim` (details on how to import this are shown below).

One example usage that we include in a later example is this one:
```
scene, diagram, diagram_context, simulator = show_me_this_model_in_sim(
    new_urdf_path,
    desired_joint_positions=[0.0, 0.0, -np.pi/4.0, 0.0, 0.0, 0.0],
    time_step=time_step,
)
```

In the above segment, we see a couple of things:
- The required inputs to the function are:
  - path_to_model: A string describing the location of your robot.
  - desired_joint_positions: A list describing what position you want each joint to be in.
- One of the outputs of this function is a `Simulator` object, which is the exact simulator that you should run if you want to see your model.

There are other things to note, as well, but we'll save that for a discussion of the advanced features of this method.

## Example

```
from brom_drake import robots
from brom_drake.all import drakeify_my_urdf
from brom_drake.scenes.debug import show_me_this_model_in_sim

# Setup
urdf_file_path = str(
    impresources.files(robots) / "models/ur/ur10e.urdf"
)

# Convert the URDF
new_urdf_path = drakeify_my_urdf(
    urdf_file_path,
    overwrite_old_logs=True,
    log_file_name="drakeify-my-urdf1.log",
)

# Visualize the URDF using the "show-me-this-model" feature
time_step = 1e-3
scene, diagram, diagram_context, simulator = show_me_this_model_in_sim(
    new_urdf_path,
    desired_joint_positions=[0.0, 0.0, -np.pi/4.0, 0.0, 0.0, 0.0],
    time_step=time_step,
)

# Set up simulation
simulator.set_target_realtime_rate(1.0)
simulator.set_publish_every_time_step(False)

# Run simulation
simulator.Initialize()
simulator.AdvanceTo(15.0)
```