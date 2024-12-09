Short Description | Figure
:-------------------------:|:-------------------------:
Easily "watch" all of the systems in your Drake simulation using the `DiagramWatcher`! | ![Brom creates helpful figures for you to help debug your Drake simulations in an example.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/BromWatcher0.gif)

# Summary

The `DiagramWatcher` is a class that can be used to easily log and plot data in a Drake simulation.

# Example Usage

A full example is listed in this example, but an example snippet is:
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

That's it! Whenever the program ends, the DiagramWatcher will create figures for all of the logged data that it kept track of. It will only track outputs in the diagram that have `VectorValued` ports. To learn more about this type, read about [PortDataTypes](https://drake.mit.edu/pydrake/pydrake.systems.framework.html?highlight=vectorvalued#pydrake.systems.framework.PortDataType) and OutputPort data in Drake's documentation.

# Documentation

## `add_watcher_and_build`

```python
def add_watcher_and_build(
    builder: DiagramBuilder,
    targets: PotentialTargetTypes = None,
    data_dir: str = "./brom/watcher_plots",
    plot_arrangement: PortFigureArrangement = PortFigureArrangement.OnePlotPerPort,
    figure_naming_convention: FigureNamingConvention = FigureNamingConvention.kFlat,
    file_format: str = "png",
) -> Tuple[DiagramWatcher, Diagram, Context]:
```

### Arguments

- `builder`: This `DiagramBuilder` object should contain your diagrams elements. Critically, do not have run `builder.Build()` before running this function.
- `targets`: This is a list of the systems that you would like to "watch."
- `data_dir`: The directory that you would like to save all of the data plots in.
- `plot_arrangement`: This is an enum which describes how the plots are organized in each of the figures. If you choose `PortFigureArrangement.OnePlotPerPort`, then the figure will create a single figure containing ALL dimensions of the VectorValued port. If you choose `PortFigureArrangement.OnePlotPerDim`, then the watcher will save a single figure for each dimension of each port that the `DiagramWatcher` finds.
- `figure_naming_convention`: This is an enum which describes how the plots will be saved in the `data_dir`. If you choose `FigureNamingConvention.kFlat`, then each figure will be saved in the `data_dir` with a name that describes what it is plotting. If you choose `FigureNamingConvention.kHierarchical`, then the watcher will create a sequence of folders which will organize the plots into directories with descriptive names.
- `file_format`: This string will allow you to save figures as `png` or `svg` format.

## `DiagramWatcher`

You can construct a `DiagramWatcher` directly by calling the constructor:

```
DiagramWatcher(
    subject: DiagramBuilder,
    targets: List[DiagramTarget] = None,
    plot_dir: str = "./brom/watcher_plots",
    port_watcher_options: PortWatcherOptions = PortWatcherOptions(),
):
```