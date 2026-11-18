# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [control_filters/](control_filters/README.md) | Indexes this maintained subfolder. | None | Developers |
| [dither.cpp](dither.cpp) | Implements dither operations. | [dither.hpp](../include/control_toolbox/dither.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
| [limited_proxy.cpp](limited_proxy.cpp) | Implements limited proxy operations. | [limited_proxy.hpp](../include/control_toolbox/limited_proxy.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
| [pid.cpp](pid.cpp) | Implements pid operations. | [pid.hpp](../include/control_toolbox/pid.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
| [pid_ros.cpp](pid_ros.cpp) | Implements pid ros operations. | [pid_ros.hpp](../include/control_toolbox/pid_ros.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
| [sine_sweep.cpp](sine_sweep.cpp) | Implements sine sweep operations. | [sine_sweep.hpp](../include/control_toolbox/sine_sweep.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
| [sinusoid.cpp](sinusoid.cpp) | Implements sinusoid operations. | [sinusoid.hpp](../include/control_toolbox/sinusoid.hpp); C++ standard/system library | [CMakeLists.txt](../CMakeLists.txt) |
