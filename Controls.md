In closed loop control, the output of the **plant** is fed back through some sort of **sensor** and compared with a **reference signal** to generate an **error signal**. This error signal is then run through a control to generate the input to the plant.   

### Root Locus
[Root Locus Video](https://www.youtube.com/watch?v=eTVddYCeiKI&index=22&list=PLUMWjy5jgHK1NC52DXXrriwihVrYZKqjk)  

The **root locus method** is a technique for understanding the effect of a changing parameter in the transfer function on the system behavior. In the s-plane, the **damping ratio** is constant for lines radiating from the origin to the left (counter clockwise), $\zeta = cos(\phi)$. You can think of a transfer function for a spring mass damper system: $\frac{1}{s^2 + bs + 1}$, where $b$ is your damping coefficient. Increasing b from 0 to 2 will move the poles of the system from $\pm j$ to a $-1, -1$, from the imaginary to the real axis. It will do so around a constant radius curve, which represents the changing damping ratio. Normal rlocus plots will show the effect of changing system feedback gain on the poles and damping. In order to test any parameter's effects, you have to rewrite the characteristic equation: 

For $G(s) = \frac{1}{s^3 + 4s^2 + ks + 1}$:  

$s^3 + 4s^2 + ks + 1 = s^3 + 4s^2 + 1 + ks = 1 + k\frac{s}{s^3 + 4s^2 + 1}$, where you now have a new $G(s)$ for the closed loop feedback gain equation: $\frac{G(s)}{1+kG(s)}$ 

The closed loop poles will travel to the zeros of G(s) as k increases from 0 to infinity. If a pole doesn't have a zero, it goes to infinity, if there are too many zeros, the pole comes from infinity. 

The Damping Ratio $\zeta$ describes how rapidly oscillations in a perturbed system decay. It is the same as the $\zeta$ that determines if a system is underdamped, critically damped, etc. Critical Damping means that the poles lie on the real axis (i.e. no imaginary poles, damping ratio = 1). The damping ratio can be easily converted from a percent overshoot ($PO$) with this equation: $\zeta = \frac{|\ln(\frac{PO}{100})|}{\sqrt{\pi^2 + \ln^2(\frac{PO}{100})}}$. Note that the natural frequency $\omega_0$ does not impact the percent overshoot. It only moves the poles farther from the origin along a straight line. 

Equation of second order system: $\frac{\omega_n^2}{s^2 + 2\zeta \omega_n + \omega_n^2}$ The design requirements presented here only really work for a second order system (partially why we divide things into second-order sections (SOS)). 

### Nyquist Stability
A transfer function provides a mapping from the s plane to another plane (w). When you take a closed contour of points in the s domain, it also forms a closed contour in the w domain. The point in the w-domain has magnitude proportional to the magnitude of the zeros divided by the magnitude of the poles, and phase equal to the phase of the zeros minus the phase of the poles. Thus, when you map a contour around a set of poles and zeroes, you can tell the distribution of poles and zeros within based on the number of clockwise (zeros) or counterclockwise (poles) turns around the origin. 

This can be done for the entire right half plane in order to determine stability. Because the contour from infinity on the imaginary axis to infinity on the real axis maps to a single point, one only has to map the imaginary ($s = j\omega$) axis. To do this, you really only need 4 points:
1. Where $\omega = 0$ (start)
2. Where $\omega = \infty$ (midpoint)
3. Real axis intercept in w-plane
4. Imaginary axis intercept in w-plane 

Note: All physically realizable systems are either **strictly proper** (higher order denominator than numerator) or **proper** (same). A not proper system cannot be appropriately mapped to the w plane in the same manner. 

## PID Control 

#### Differentiator
The differentiator can be described by a transfer function $s$, which produces a 90 degree phase shift (sine to cos). This means that differentiators produce a prediction of the output with respect to the input. 


#### Integrator
The integrator can be described by a transfer function $\frac{1}{s}$, which produces a -90 degree phase shift (sine to -cos). This means that integrators produce a lag of the output with respect to the input. 

### Phase and Gain Margin
[Video Explanation](https://www.youtube.com/watch?v=ThoA4amCAX4)  

Phase and gain margin refer to the amount of change the gain or phase can undergo before a system becomes unstable. Instability for a closed loop system occurs when there is a phase of -180 degrees and a gain of 1. (-1 in z-plane) 

Closed Loop Gain $= \frac{G(s)}{1+G(s)}$ for a simple LTI feedback system.



