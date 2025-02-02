Short Description | Figure
:-------------------------:|:-------------------------:
Easily "watch" all of the systems in your Drake simulation using the `DiagramWatcher`! | ![Brom creates helpful figures for you to help debug your Drake simulations in an example.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/BromWatcher0.gif)

# Summary

The `DiagramWatcher` is a class that can be used to easily log and plot data in a Drake simulation.

# Example Usage

A full example is shown in the `examples/watcher` directory of the repository, but a partial example snippet is:
```python
def main():

    # Building Diagram
    time_step = 1e-3
    builder = DiagramBuilder()

    # Add your systems here...

    # Add Watcher and Build
    watcher, diagram, diagram_context = add_watcher_and_build(
        builder,
        plot_arrangement=PortFigureArrangement.OnePlotPerDim,
        figure_naming_convention=FigureNamingConvention.kHierarchical,
        file_format="svg",
    )
```

That's it! Whenever the program ends, the DiagramWatcher will:
- Save the raw data of the signals produced by your simulation over time in the `DiagramWatcher`'s `raw_data` directory, and
- Plot the signal data in figures,
for all of the signals that the DiagramWatcher can find*.

*By "all of the signals that the `DiagramWatcher` can find", we do not mean all of the signals in your simulation. The `DiagramWatcher` will only log signals in the diagram that:
- Come from `VectorValue` output ports, or
- Come from `AbstractValue` output ports whose underlying type is `RigidTransform`.

To learn more about this type, read about [PortDataTypes](https://drake.mit.edu/pydrake/pydrake.systems.framework.html?highlight=vectorvalued#pydrake.systems.framework.PortDataType) and OutputPort data in Drake's documentation.

### Easily Log Your Diagram's Signals (Under Construction)

It is recommended that you use the convenience function `add_watcher_and_build` to add a `DiagramWatcher` to your diagram.

```python
# Drake imports
from pydrake.all import (
    DiagramBuilder, Simulator,
)
# All your other imports

from brom_drake.all import add_watcher_and_build

# Create a diagram builder
builder = DiagramBuilder()

# Add and connect your systems...

# Add the watcher and build the diagram
watcher, diagram, diagram_context = add_watcher_and_build(builder)

# Set up simulation
simulator = Simulator(diagram, diagram_context)
simulator.set_target_realtime_rate(1.0)
simulator.set_publish_every_time_step(False)

# Run simulation
simulator.Initialize()
simulator.AdvanceTo(15.0)

```


What will happen whenever you use this function is that:
- The `DiagramWatcher` will be created.
  - It will search through all systems that the `DiagramBuilder` has added.
  - For each system, the watcher will add a `VectorLogger` to each output port that is a `kVectorValued` port.
  - The `DiagramWatcher` will connect all loggers to all targeted ports (in the above case, we will target all available output ports).
- After the simulation is run and the script completes, the watcher will save all data traces for each port in `.png` files. These plots will be in a new `.brom` directory.

### Watching Specific systems

If you only want to watch a specific system, then you can do so by passing in information to the "targets" argument:
```python
watcher, _, _ = add_watcher_and_build(
  builder,
  targets=[
    ("system_name", "port_name"),
    "system_name2",
  ],
)
```
The above code tells the watcher to watch the port named `port_name` on the system named `system_name`.
(If you don't know your system's name in Drake, then you can usually find it by using the `get_name()` method.)

# Documentation

## `add_watcher_and_build`

```python
def add_watcher_and_build(
    builder: DiagramBuilder,
    targets: PotentialTargetTypes = None,
    watcher_dir: str = "./brom/watcher",
    plot_arrangement: PortFigureArrangement = PortFigureArrangement.OnePlotPerPort,
    figure_naming_convention: FigureNamingConvention = FigureNamingConvention.kFlat,
    file_format: str = "png",
) -> Tuple[DiagramWatcher, Diagram, Context]:
```

### Arguments

- `builder`: This `DiagramBuilder` object should contain your diagrams elements. Critically, do not have run `builder.Build()` before running this function.
- `targets`: This is a list of the systems that you would like to "watch."
- `watcher_dir`: The directory that you would like to save all of the watcher's outputs in.
- `plot_arrangement`: This is an enum which describes how the plots are organized in each of the figures. If you choose `PortFigureArrangement.OnePlotPerPort`, then the figure will create a single figure containing ALL dimensions of the VectorValued port. If you choose `PortFigureArrangement.OnePlotPerDim`, then the watcher will save a single figure for each dimension of each port that the `DiagramWatcher` finds.
- `figure_naming_convention`: This is an enum which describes how the plots will be saved in the `data_dir`. If you choose `FigureNamingConvention.kFlat`, then each figure will be saved in the `data_dir` with a name that describes what it is plotting. If you choose `FigureNamingConvention.kHierarchical`, then the watcher will create a sequence of folders which will organize the plots into directories with descriptive names.
- `file_format`: This string will allow you to save figures as `png` or `svg` format.



## `DiagramWatcher`

You can construct a `DiagramWatcher` directly by calling the constructor:

```
DiagramWatcher(
    subject: DiagramBuilder,
    targets: List[DiagramTarget] = None,
    port_watcher_options: PortWatcherOptions = PortWatcherOptions(),
):
```

### Arguments

- `subject`: The "subject" is the `DiagramBuilder` which should contain ALL of your simulation's components. It MUST NOT be built yet. This is because the `DiagramWatcher` will add logging systems and connections to those loggers in order to complete its goals.
- `targets`: The list of systems to monitor in the diagram. See the definition of the `DiagramTarget` in `brom_drake` to understand the many ways that it can be defined.
- `port_watcher_options`: Some helpful fields in the `PortWatcherOptions` object are:
  - `base_directory`: The directory where all watcher outputs are stored. Usually, this is `./brom/watcher`.
  - `plotting`: A `PortWatcherPlotterOptions` object which you can use to define (i) how plots are organized in the watcher directory (e.g., you can use `FigureNamingConvention` to tell the system to save the plots in a hierarchical manner with `figure_naming_convention=FigureNamingConvention.kHierarchical`), (ii) the arrangement of each plot (e.g., you can save a single plot for each DIMENSION of the output port with `plot_arrangement=PortFigureArrangement.OnePlotPerDim`, etc.