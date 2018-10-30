In closed loop control, the output of the **plant** is fed back through some sort of **sensor** and compared with a **reference signal** to generate an **error signal**. This error signal is then run through a control to generate the input to the plant.   

## PID Control 

#### Differentiator
The differentiator can be described by a transfer function $s$, which produces a 90 degree phase shift (sine to cos). This means that differentiators produce a prediction of the output with respect to the input. 


#### Integrator
The integrator can be described by a transfer function $\frac{1}{s}$, which produces a -90 degree phase shift (sine to -cos). This means that integrators produce a lag of the output with respect to the input. 

### Phase and Gain Margin
[Video Explanation](https://www.youtube.com/watch?v=ThoA4amCAX4)  

Phase and gain margin refer to the amount of change the gain or phase can undergo before a system becomes unstable. Instability for a closed loop system occurs when there is a phase of -180 degrees and a gain of 1. (-1 in z-plane) 

Closed Loop Gain $= \frac{G(s)}{1+G(s)}$ for a simple LTI feedback system.



