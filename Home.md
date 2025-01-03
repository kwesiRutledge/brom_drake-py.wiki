Brom is a helper library for the Drake robotics simulation and verification toolbox.

This Wiki is meant to explain all of the features of Brom in a way that is more detailed and useful than what we can show in a single README.
The maintainers have an idea of what is "detailed and useful", but we may miss something! Please file an issue on this GitHub repository if you think anything could use an explanation that is not currently explained!

# Some of Brom's features:

Feature                    |  Code | Results
:-------------------------:|:-------------------------:|:-------------------------:
[The Diagram Watcher](https://github.com/kwesiRutledge/brom_drake-py/wiki/DiagramWatcher) (the `DiagramWatcher` will log + plot all output ports of your `Diagram` automatically) |`add_watcher_and_build()`| ![Creation of Brom Directory](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/BromWatcher0.gif)
The Drake-ify feature (converts your URDF file into a form that Drake can consume) | `drakeify_my_urdf()` | ![Drakeify Example](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/BromDrakeifyURDF0.gif)
[Productions](https://github.com/kwesiRutledge/brom_drake-py/wiki/Productions) (Productions are partially filled Diagrams that you can use to test your algorithms) | `from brom_drake.productions import X` | ![A UR10e follows a kinematic motion plan in the Chemistry Lab Production.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/productions/motion_planning/kinematic/Chem-Lab-Demo.gif)

Documentation for each of these features will be made for each of these features along with anything else you ask us about!