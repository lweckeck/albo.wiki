A classifier consists of a [pickled](https://docs.python.org/2/library/pickle.html) and gzipped [scikit-learn](http://scikit-learn.org)-classifier, along with a python module for configuration.

The configuration module is structured as follows.

| Variable  | Type | Comment |
| ------------- | ------------- |-------|
| `sequences`  | `list` of `str`  | Identifiers for all required sequences|
| `pixel_spacing`  | `list` of `float`  | 3-dim. target pixel spacing for corregistration preprocessing step|
| `registration_base` | `str` | One of the `sequences` that is resampled to `pixel_spacing`, all other sequences are then registered to it |
| `skullstripping_base` | `str` | One of the `sequences` which is skullstripped, all other sequences are masked accordingly |
| `tasks` | `list` | List of metadata correction tasks, usually empty |
| `intensity_models` | `dict` of `str`->`str` | For each `sequence`, the **absolute** path to a pickled intensity model file (Tip: use `os.path.join(os.path.dirname(__file__), <relpath>)` for a path relative to the configuration module)|
| `classifier_file` | `str` | **Absolute** path to the classifier file |
| `features` | `list` of `(str, function, dict, bool)` | List of features to extract, each specified by sequence, feature extraction function, keyword args dictionary, and a boolean value indicating whether to pass the voxelspacing |