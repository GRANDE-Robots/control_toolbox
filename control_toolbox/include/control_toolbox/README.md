# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [dither.hpp](dither.hpp) | Gives white noise at specified amplitude. | C++ standard/system library; `rcutils` headers | [CHANGELOG.rst](../../CHANGELOG.rst); [dither.cpp](../../src/dither.cpp) |
| [filter_traits.hpp](filter_traits.hpp) | Declares filter traits types or operations. | C++ standard/system library; `Eigen` headers; `fmt` headers; `geometry_msgs` headers | [control_toolbox/include/control_toolbox/low_pass_filter.hpp](low_pass_filter.hpp) |
| [filters.hpp](filters.hpp) | Declares filters types or operations. | C++ standard/system library | [exponential_filter.hpp](../control_filters/exponential_filter.hpp) |
| [limited_proxy.hpp](limited_proxy.hpp) | Declares limited proxy types or operations. | None | [limited_proxy.cpp](../../src/limited_proxy.cpp) |
| [low_pass_filter.hpp](low_pass_filter.hpp) | A Low-pass filter class. | [filter_traits.hpp](filter_traits.hpp); C++ standard/system library; `geometry_msgs` headers | [control_toolbox/include/control_filters/low_pass_filter.hpp](../control_filters/low_pass_filter.hpp) |
| [pid.hpp](pid.hpp) | Declares PID control and its antiwindup strategies. | C++ standard/system library; `fmt` headers; `rclcpp` headers; `realtime_tools` headers | [pid_ros.hpp](pid_ros.hpp); [pid.cpp](../../src/pid.cpp) |
| [pid_ros.hpp](pid_ros.hpp) | Wraps PID control with ROS parameter and state interfaces. | [pid.hpp](pid.hpp); C++ standard/system library; `control_msgs` headers; `rclcpp` headers; `realtime_tools` headers | [pid_ros.cpp](../../src/pid_ros.cpp) |
| [rate_limiter.hpp](rate_limiter.hpp) | Limits values and their first and second derivatives. | C++ standard/system library | [control_toolbox/include/control_filters/rate_limiter.hpp](../control_filters/rate_limiter.hpp) |
| [sine_sweep.hpp](sine_sweep.hpp) | Generates a sine sweep for frequency analysis of a joint. | `rclcpp` headers | [sine_sweep.cpp](../../src/sine_sweep.cpp) |
| [sinusoid.hpp](sinusoid.hpp) | Computes a sinusoid and its time derivatives. | None | [sinusoid.cpp](../../src/sinusoid.cpp) |
