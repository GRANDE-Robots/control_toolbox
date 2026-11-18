# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [exponential_filter.cpp](exponential_filter.cpp) | Implements exponential filter operations. | [exponential_filter.hpp](../../include/control_filters/exponential_filter.hpp); `pluginlib` headers | [CMakeLists.txt](../../CMakeLists.txt) |
| [exponential_filter_parameters.yaml](exponential_filter_parameters.yaml) | Declares exponential filter parameters parameter or configuration values. | None | [CMakeLists.txt](../../CMakeLists.txt) |
| [gravity_compensation.cpp](gravity_compensation.cpp) | Implements gravity compensation operations. | [gravity_compensation.hpp](../../include/control_filters/gravity_compensation.hpp); `geometry_msgs` headers; `pluginlib` headers; `tf2_geometry_msgs` headers; `tf2` headers | [CMakeLists.txt](../../CMakeLists.txt) |
| [gravity_compensation_filter_parameters.yaml](gravity_compensation_filter_parameters.yaml) | Declares gravity compensation filter parameters parameter or configuration values. | None | [CMakeLists.txt](../../CMakeLists.txt) |
| [low_pass_filter.cpp](low_pass_filter.cpp) | Implements low pass filter operations. | [control_toolbox/include/control_filters/low_pass_filter.hpp](../../include/control_filters/low_pass_filter.hpp); `pluginlib` headers | [CMakeLists.txt](../../CMakeLists.txt) |
| [low_pass_filter_parameters.yaml](low_pass_filter_parameters.yaml) | Declares low pass filter parameters parameter or configuration values. | None | [CMakeLists.txt](../../CMakeLists.txt) |
| [rate_limiter.cpp](rate_limiter.cpp) | Implements rate limiter operations. | [control_toolbox/include/control_filters/rate_limiter.hpp](../../include/control_filters/rate_limiter.hpp); `pluginlib` headers | [CMakeLists.txt](../../CMakeLists.txt) |
| [rate_limiter_parameters.yaml](rate_limiter_parameters.yaml) | Declares rate limiter parameters parameter or configuration values. | None | [CMakeLists.txt](../../CMakeLists.txt) |
