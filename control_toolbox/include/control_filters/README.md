# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [custom_validators.hpp](custom_validators.hpp) | gt_eq, but check only if the value is not NaN. | C++ standard/system library; `fmt` headers; `rclcpp` headers; `rsl` headers; 1 other declared imports/includes | [CMakeLists.txt](../../CMakeLists.txt) |
| [exponential_filter.hpp](exponential_filter.hpp) | A exponential filter class. | [filters.hpp](../control_toolbox/filters.hpp); C++ standard/system library; `control_toolbox` headers; `filters` headers | [exponential_filter.cpp](../../src/control_filters/exponential_filter.cpp) |
| [gravity_compensation.hpp](gravity_compensation.hpp) | Declares the gravity-compensation filter plugin. | C++ standard/system library; `control_toolbox` headers; `filters` headers; `geometry_msgs` headers; 1 other declared imports/includes | [gravity_compensation.cpp](../../src/control_filters/gravity_compensation.cpp) |
| [low_pass_filter.hpp](low_pass_filter.hpp) | A Low-pass filter class. | [control_toolbox/include/control_toolbox/low_pass_filter.hpp](../control_toolbox/low_pass_filter.hpp); C++ standard/system library; `control_toolbox` headers; `filters` headers; `geometry_msgs` headers | [low_pass_filter.cpp](../../src/control_filters/low_pass_filter.cpp) |
| [rate_limiter.hpp](rate_limiter.hpp) | Declares the rate-limiter filter plugin. | [control_toolbox/include/control_toolbox/rate_limiter.hpp](../control_toolbox/rate_limiter.hpp); C++ standard/system library; `Eigen` headers; `control_toolbox` headers; `filters` headers | [rate_limiter.cpp](../../src/control_filters/rate_limiter.cpp) |
