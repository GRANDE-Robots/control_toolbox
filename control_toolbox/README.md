# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [CHANGELOG.rst](CHANGELOG.rst) | Records release changes and contributor history. | None | None |
| [CMakeLists.txt](CMakeLists.txt) | Configures this folder's build, installation or validation targets. | CMake | [.pre-commit-config.yaml](../.pre-commit-config.yaml); [CHANGELOG.rst](CHANGELOG.rst) |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [control_filters.xml](control_filters.xml) | Registers the declared plugin classes and libraries. | None | [CMakeLists.txt](CMakeLists.txt) |
| [doc/](doc/README.md) | Indexes this maintained subfolder. | None | Developers |
| [include/](include/README.md) | Indexes this maintained subfolder. | None | Developers |
| [package.xml](package.xml) | Declares control_toolbox's ROS package identity and dependencies. | `ament_cmake`; `control_msgs`; `eigen`; `filters`; 11 other declared imports/includes | [rosdoc2.yml](../.github/workflows/rosdoc2.yml); [CHANGELOG.rst](CHANGELOG.rst) |
| [src/](src/README.md) | Indexes this maintained subfolder. | None | Developers |
