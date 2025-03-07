## Importing

```
from brom_drake.productions import ShowMeThisModel
```

## Arguments
```
ShowMeThisModel(
    path_to_model: str,
    with_these_joint_positions: List[float] = None,
    base_link_name: str = None,
    time_step: float = 1e-3,
    meshcat_port_number: int = 7001, # Usually turn off for CI (i.e., make it None)
    show_collision_geometries: bool = False,
):
```

* `path_to_model` (str)
    * The path to the model (e.g., `.urdf`, `.sdf`) file that we want to load into Drake.
* `with_these_joint_positions`: (List[float], optional)
    * The joint positions for ALL free joints in the robot. 
    * Assume that the base link of the robot will be welded to the world and so there will be no extra degrees of freedom besides the ones in the model.
    * By default, this will choose all zero values for the joint positions.
* `base_link_name` (str)
    * The name of the base link in the model file.
    * By default, this will search through the model and assume that the first link that is found is the "base" link. May fail if using a `.sdf` file.
* `time_step` (float)
    * The time step used in the dynamics update of the plant in this `Production`.
    * This should not be important.
    * By default, this is `1e-3`.
* `meshcat_port_number` (int)
    * The port number that Meshcat will use when visualizing this `Production`.
    * By default, this is `7001`.
* `show_collision_geometries` (bool)
    * Whether or not to show the `collision` volumes in Meshcat.
    * By default, this value is false. This means that we show the visual geometries in the Meshcat window.



