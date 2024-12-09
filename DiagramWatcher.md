Short Description | Figure
:-------------------------:|:-------------------------:
Easily "watch" all of the systems in your Drake simulation using the `DiagramWatcher`! | ![Brom creates helpful figures for you to help debug your Drake simulations in an example.](https://github.com/kwesiRutledge/brom_drake-py/blob/main/promo/BromWatcher0.gif)

# Summary

The `DiagramWatcher` is a class that can be used to easily log and plot data in a Drake simulation.

# Example Usage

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
- `plot_arrangement`: This is an enum which describes how the plots are organized in each of the figures.

We suggest that you use the following convenience method to add a `DiagramWatcher` to your diagram: `add_watcher_and_build`.

## Advanced Usage

You can construct a `DiagramWatcher` directly by calling the constructor:

```
DiagramWatcher(
    subject: DiagramBuilder,
    targets: List[DiagramTarget] = None,
    plot_dir: str = DEFAULT_PLOT_DIR,
    port_watcher_options: PortWatcherOptions = PortWatcherOptions(),
):
```