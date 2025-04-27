# Importing
```python
from brom_drake.all import drakeify_my_urdf
```

# Function
```python
def drakeify_my_urdf(
    urdf_file_path: Union[str, Path],
    overwrite_old_logs: bool = False,
    overwrite_old_models: bool = False,
    log_file_name: str = "conversion.log",
    collision_mesh_replacement_strategy: MeshReplacementStrategy = MeshReplacementStrategy.kWithObj,
    replace_colors_with: Union[None, List[float]] = None,
) -> Path:
```
This method internally creates a `DrakeReadyURDFConverter` object and then uses it to transform your given URDF into a form that Drake can handle.

## Arguments
- `urdf_file_path` (Either `str` or `pathlib.Path`)
  - The path to the `.urdf` file that you would like to load into Drake.
- `overwrite_old_logs` (`bool`, optional)
  - This flag tells the `DrakeReadyURDFConverter` whether or not it should delete any older logs that it finds when doing conversion. You may have older logs if you are converting multiple models in the same script.
  - By default, the converter will create logs in the `brom` directory in your working directory.
- `log_file_name` (`str`, optional)
  - The name of the file where we will store all log messages created while converting your model.
- `collision_mesh_replacement_strategy` (`MeshReplacementStrategy`, optional)
  - This input tells the system what to do with every mesh that it finds in the `.urdf`. 
  - By default, it replaces all meshes that it finds (e.g., `.dae`, `.stl` files) that it finds with `.obj` files.
- `replace_colors_with` (`List[float]`, optional)
  - This input tells the converter to replace all colors in the `.urdf` with the RGBA value defined in the input.
  - By default, this value is `None` and it will not modify any of the colors in the models.
  