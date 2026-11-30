# Control filters

Implement filter plugins for control purposes as [ros/filters](https://github.com/ros/filters)

## Available filters

* Gravity Compensation: implements a gravity compensation algorithm, removing the gravity component from the incoming data (Wrench).
* Low Pass: implements a low-pass filter based on a time-invariant [Infinite Impulse Response (IIR) filter](https://en.wikipedia.org/wiki/Infinite_impulse_response), for different data types (doubles or wrench).
* Exponential Filter: Exponential filter for double data type.


## Gravity compensation filter

Subtract the weight of a known payload and the torque it exerts about the sensor origin. A missing tf2 transform makes the update fail.

### GC: Required parameters

| Parameter | Meaning |
| --- | --- |
| `world_frame`, `CoG.force` | Frame and updatable gravity-force vector $g_w$ (N). Gravity may point along any axis. |
| `sensor_frame`, `CoG.pos` | Computation frame and vector $p_s$ (m) from its origin to the payload's center of gravity. |

### GC: Algorithm

```mermaid
flowchart TD
    I["Input wrench, e.g. at the sensor flange"] --> W["Transform force and torque to the sensor frame"]
    G["Gravity force in the world frame"] --> R["Rotate the force into the sensor frame"]
    W --> S["Subtract payload force and its torque about the sensor origin"]
    R --> S
    S --> O["Transform the corrected wrench to the output frame"]
```

In the sensor frame, let $f_s$ and $\tau_s$ be the measured force and torque. The world-to-sensor rotation $R_{sw}$ gives

$$
g_s=R_{sw}g_w,\qquad f_c=f_s-g_s,\qquad \tau_c=\tau_s-p_s\times g_s.
$$

The two wrench transforms account for offsets between origins, such as flange to sensor base. Gravity uses rotation alone. The output defaults to the input frame unless another frame (such as the gripper center) is supplied.

## Low Pass filter

This filter implements a low-pass filter in the form of an [IIR filter](https://en.wikipedia.org/wiki/Infinite_impulse_response), applied to a `data_in` (double or wrench).
The feedforward and feedback coefficients of the IIR filter are computed from the low-pass filter parameters.

### LPF: Required parameters

* sampling frequency as `sf`
* damping frequency as `df`
* damping intensity as `di`

### LPF: Algorithm

Given

* above-required parameters,  `sf`, `df`, `di`
* `data_in`, a double or wrench `x`

Compute `data_out`, the filtered output `y(n)` with equation:

y(n) = b x(n-1) + a y(n-1)

with

* a the feedbackward coefficient such that a = exp( -1/sf (2 pi df) / (10^(di/-10)) )
* b the feedforward coefficient such that b = 1 - a


## Exponential filter

### EF: Required parameters
* `alpha`: the exponential decay factor

### EF: Algorithm

  smoothed_value  = alpha * current_value + (1 - alpha) * last_smoothed_value;
